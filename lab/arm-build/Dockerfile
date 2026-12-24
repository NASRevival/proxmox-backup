FROM debian:13-slim AS toolchain
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl pkg-config \
 && rm -rf /var/lib/apt/lists/*
ENV RUSTUP_HOME=/opt/rustup CARGO_HOME=/opt/cargo
ENV PATH="/opt/cargo/bin:$PATH"
ARG RUST_VERSION=1.94.1
RUN curl -fsSLo /tmp/rustup-init https://static.rust-lang.org/rustup/dist/x86_64-unknown-linux-gnu/rustup-init \
 && chmod 0755 /tmp/rustup-init \
 && /tmp/rustup-init -y --no-modify-path --profile minimal --default-toolchain "$RUST_VERSION" \
 && rm /tmp/rustup-init
FROM toolchain AS amd64
RUN curl -fsSLo /usr/share/keyrings/proxmox-release-trixie.gpg https://enterprise.proxmox.com/debian/proxmox-release-trixie.gpg \
 && echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/proxmox-release-trixie.gpg] https://download.proxmox.com/debian/devel trixie main' > /etc/apt/sources.list.d/proxmox-devel.list
COPY debian/control /build/debian/control
WORKDIR /build
RUN apt-get update \
 && apt-get -y --no-install-recommends -P nodoc build-dep .
WORKDIR /src
ENTRYPOINT ["cargo"]

FROM amd64 AS cross
RUN rustup target add arm-unknown-linux-gnueabihf && dpkg --add-architecture armhf && apt-get update && apt-get install -y --no-install-recommends gcc-arm-linux-gnueabihf libc6-dev-armhf-cross qemu-user libssl-dev:armhf libacl1-dev:armhf \
      libudev-dev:armhf libfuse3-dev:armhf liblzma-dev:armhf libzstd-dev:armhf \
      libsystemd-dev:armhf libsgutils2-dev:armhf libpam0g-dev:armhf libapt-pkg-dev:armhf \
 && rm -rf /var/lib/apt/lists/*
ENV PKG_CONFIG_ALLOW_CROSS=1
ENV PKG_CONFIG_LIBDIR=/usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig

RUN apt-get update \
 && apt-get install -y --no-remove --no-install-recommends nettle-dev:armhf libcrypt-dev:armhf uuid-dev:armhf libbz2-dev:armhf g++-arm-linux-gnueabihf \
 && rm -rf /var/lib/apt/lists/*

ENV PKG_CONFIG_LIBDIR=
ENV HOST_PKG_CONFIG_LIBDIR=/usr/lib/x86_64-linux-gnu/pkgconfig:/usr/share/pkgconfig
ENV PKG_CONFIG_LIBDIR_arm_unknown_linux_gnueabihf=/usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig
COPY lab/arm-build/patches/ /opt/dependency-patches/
RUN set -eu; for crate in proxmox-sys-1.0.6 proxmox-apt-history-0.1.2; do \
      cp -a "/usr/share/cargo/registry/$crate" "/opt/$crate"; \
      patch -d "/opt/$crate" -p1 < "/opt/dependency-patches/$crate.patch"; \
    done
WORKDIR /src
ENTRYPOINT ["cargo", "--config", "patch.crates-io.proxmox-sys.path=\"/opt/proxmox-sys-1.0.6\"", "--config", "patch.crates-io.proxmox-apt-history.path=\"/opt/proxmox-apt-history-0.1.2\""]

# An unqualified docker build always selects upstream PBS.
FROM amd64 AS default-build
