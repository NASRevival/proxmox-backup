# PBS build profiles

Use one checkout. Ordinary PBS builds use the upstream sources. The
configuration step creates a new directory without touching that checkout.
No board option is needed for x86-64. Upstream recognition of aarch64 and
riscv64 is unchanged. This Docker recipe targets an x86-64 host.

| Selection | Source and compiler settings |
|---|---|
| No options | Original amd64 PBS, unmodified Cargo dependencies |
| CARGO_BUILD_TARGET=arm-unknown-linux-gnueabihf or CONFIG_ARM32=1 | ARM hard-float compatibility and two dependency patches |
| CARGO_BUILD_TARGET=armv5te-unknown-linux-gnueabi or CONFIG_ARMEL=1 | ARMv5TE soft-float, ARM32 compatibility and portable 64-bit counters |
| CONFIG_DS213J=1 | Implies ARM32, adds the verified pull optimization and Cortex-A9 / VFPv3-D16 flags |

Contradictory settings fail. Configure a new directory when changing profiles.
The ARM mapping in pbs-buildcfg uses the same Cargo architecture probe as
upstream ARM64 and checks the exact target triple to select the Debian library path.
The DS213j and armel profiles are mutually exclusive.

From the project root choose **one** configuration per output directory.

```bash
lab/arm-build/configure build/native
CONFIG_ARM32=1 lab/arm-build/configure build/arm32
CONFIG_ARMEL=1 lab/arm-build/configure build/armel
CONFIG_DS213J=1 lab/arm-build/configure build/ds213j
```

For a native toolchain with the matching Debian Rust sources, Rust target,
ARM linker and development packages installed, use the configured tree
and run lab/arm-build/cargo. Alternatively, from the Git checkout run
`make CONFIG_ARM32=1` or `make CONFIG_DS213J=1`,
or select `make CONFIG_ARMEL=1`. These commands
export the current commit into a temporary directory and retain binaries
under target/profile-*. With no options, make uses the upstream rules.

For Docker, clone [backup-builder](https://github.com/NASRevival/backup-builder)
beside this checkout. From the root of this Git checkout run

```bash
../backup-builder/build build/ds213j
../backup-builder/build build/ds213j test --release -p pbs-datastore --lib fixed_index::tests::test_grow_to_multiples_of_chunk_size
```

The runner delegates to lab/arm-build/cargo in the configured tree.
The remaining cargo examples below assume that tree and a prepared
toolchain. For Docker, replace lab/arm-build/cargo with the path to the
backup-builder/build runner followed by the configured directory.

The wrapper uses the configured target and supplies the offline flag.
Executables are in target/arm-lab/<target>/release. To run the regression
checks from the original checkout use lab/arm-build/test-profiles.

The DS213j has VFPv3-D16. The generic hard-float Rust runtime supports its 16 registers. Application crates still target ARMv7 with explicit D16 flags. The armv7 Rust 1.94.1 runtime uses d16 in the __aeabi_ul2d conversion helper and traps on this CPU. The DS213j system test disables NEON and VFP-D32 in QEMU to exercise both PBS daemons on that profile.

The test writes a real fixed index with logical offsets beyond 4 GiB. Cargo runs the resulting ARM test executable via QEMU user-mode emulation. The compiled binaries appear under `target/arm-lab/arm-unknown-linux-gnueabihf/release/`. For a system integration test, use the separate Debian VM and the synthetic PBS source.

## ARMv5TE soft-float

The armel profile applies the common ARM32 changes in a fresh export.
It then selects `arm-linux-gnueabi` and uses `portable-atomic` for 64-bit
counters in PBS, pbs-client and proxmox-s3-client. The build uses the GNU
EABI cross compiler and optimization level 2. Keep the Linux ARM kuser
helpers enabled (version 5 or later) for shared 64-bit atomics.
The builder runs the test with an emulated ARM926 CPU.

```bash
CONFIG_ARMEL=1 lab/arm-build/configure build/armel
../backup-builder/build build/armel
../backup-builder/build build/armel test --release -p pbs-datastore --lib fixed_index::tests::test_grow_to_multiples_of_chunk_size
```

The armel dependency patches expect proxmox-sys 1.0.6,
proxmox-apt-history 0.1.2 and proxmox-s3-client 1.4.3. The tested
portable-atomic version is 1.10.0. See the [HS-210 build guide](https://github.com/NASRevival/hs210/tree/main/pbs)
for the web interface, termproxy and packaging.

## DS213j hardware measurements

OpenWrt selects Cortex-A9 tuning and VFPv3-D16 for the mvebu subtarget containing the DS213j. The physical core is a Marvell PJ4B.

- [OpenWrt CPU profile](https://github.com/openwrt/openwrt/blob/main/target/linux/mvebu/cortexa9/target.mk)
- [OpenWrt device definition](https://github.com/openwrt/openwrt/blob/main/target/linux/mvebu/image/cortexa9.mk)

The table reports median encoded MiB/s across three interleaved passes on the physical NAS. Each pass fetched the same 20 distinct chunks through TLS with four requests in flight and checked their CRC and unencrypted content digest. Each pass read 28,284,278 encoded bytes representing 56,028,665 logical bytes. Timing excludes datastore writes.

| Release build | ChaCha20-Poly1305 (MiB/s) |
| --- | ---: |
| Cortex-A9 tuning, Thumb-2 O3 | 5.43 |
| Cortex-A9 tuning, O3 ThinLTO | 5.41 |
| Cortex-A9 tuning, size | 4.97 |
| ARMv7-D16, O3 | 4.84 |
| Cortex-A9 tuning, O3 | 4.78 |

On the generic release build, AES-256-GCM reached 3.55 MiB/s, AES-128-GCM 3.72 MiB/s and ChaCha20-Poly1305 5.42 MiB/s. With the selected build, reusing the download buffer achieved 5.00 MiB/s and copying it achieved 4.66 MiB/s. The DS213j proxy sets its preferred TLS 1.3 suite for outgoing remote PBS connections through a systemd drop-in.

To repeat the verified download, build the example in the same Docker environment. Run it on the target as the PBS service account using a configured remote and an unencrypted dynamic archive containing at least 20 distinct chunks. Set `PBS_REMOTE_TLS13_CIPHERSUITES` in the benchmark process to match the proxy.

```sh
lab/arm-build/cargo build --release --example verified-pull-speed
# On the NAS, using the resulting ARM executable
sudo -u backup env PBS_REMOTE_TLS13_CIPHERSUITES=TLS_CHACHA20_POLY1305_SHA256 ./verified-pull-speed REMOTE STORE SNAPSHOT ARCHIVE.didx
```

### Overlapping jobs on armhf

A scheduled job uses a nonblocking lock so that an earlier pull can keep
running on a single executor thread. Timed locks elsewhere must use the libc
binding that matches the target's time ABI. Build the contention probe with
`lab/arm-build/cargo build --release --example arm-lock-timeout`.
In a temporary writable directory on the NAS, run the resulting executable
under `timeout 5s`. It checks immediate rejection, interruption after 250 ms
and reacquisition when the first holder exits its critical section.

## Web console and CPU wait accounting

Build the upstream terminal proxy for the same CPU profile. The PBS API
invokes /usr/bin/termproxy and validates a short-lived console ticket
against the local API. Keep TCP 82 private.

```sh
git clone https://git.proxmox.com/git/pve-xtermjs.git target/pve-xtermjs
git -C target/pve-xtermjs checkout --detach 57c1ad7c6937b7a6e42733c4938330866c36ba5c
lab/arm-build/cargo termproxy build --release
install -m 755 target/arm-lab/arm-unknown-linux-gnueabihf/release/proxmox-termproxy \
  target/arm-lab/termproxy
lab/arm-build/cargo build --release --example arm-iowait
```

Install the ARM termproxy executable as /usr/bin/termproxy alongside
the rebuilt PBS daemons. Run the arm-iowait example on the board. It
compares four consecutive intervals against the raw tick deltas from
/proc/stat. The libc binding must return a C long on both armhf and amd64.
Historical RRD samples retain their original values.
