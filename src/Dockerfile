FROM debian:trixie AS base

ARG WASI_SDK_VERSION=35
ARG BINARYEN_VERSION=134.a

ARG WASI_SDK_CHECKSUM=sha256:92848e3c1e3ba924d88489232ab916af7e7ff143ae9dd5f0e437ee0ba4e88d72
ARG BINARYEN_CHECKSUM=sha256:1d36402f83ccef82f7d53ed5cc4a1f55b73b4e9e141e469397cdcdc33d46f6dd

ARG WASI_SDK_URL=https://github.com/WebAssembly/wasi-sdk/releases/download/wasi-sdk-${WASI_SDK_VERSION}/wasi-sdk-${WASI_SDK_VERSION}.0-x86_64-linux.tar.gz
ARG BINARYEN_URL=https://github.com/WebAssembly/binaryen/releases/download/version_${BINARYEN_VERSION}/binaryen-version_${BINARYEN_VERSION}-x86_64-linux.tar.gz

FROM base AS wasi-sdk
ADD --checksum=${WASI_SDK_CHECKSUM} ${WASI_SDK_URL} ./wasi-sdk.tar.gz
RUN mkdir /opt/wasi-sdk && tar -C /opt/wasi-sdk --strip-components=1 -xf /wasi-sdk.tar.gz

FROM base AS binaryen
ADD --checksum=${BINARYEN_CHECKSUM} ${BINARYEN_URL} ./binaryen.tar.gz
RUN mkdir /opt/binaryen && tar -C /opt/binaryen --strip-components=1 -xf binaryen.tar.gz

FROM golang:1.26-trixie AS wasm2go
#RUN GOPROXY=direct GONOSUMDB=github.com/ncruces/wasm2go GIT_CONFIG_COUNT=0 GIT_CONFIG_KEY_0=url.https://github.com/pgaskin/wasm2go.insteadOf GIT_CONFIG_VALUE_0=https://github.com/ncruces/wasm2go \
RUN GOBIN=/ go install -trimpath -v github.com/ncruces/wasm2go@3f786deabfbf0c1ac34ee5308df96532874bb239

FROM rust:1.100.1-trixie AS rust-base
RUN rustup target add wasm32-wasip1
COPY --link --from=wasi-sdk /opt /opt
COPY --link --from=binaryen /opt /opt
ENV PATH="/opt/wasi-sdk/bin:/opt/binaryen/bin:$PATH"

FROM rust-base AS build

WORKDIR /build
COPY --link Cargo.toml Cargo.lock /build/
COPY --link src /build/src

ENV RUSTFLAGS="-C target-feature=+bulk-memory,+mutable-globals,+sign-ext,+nontrapping-fptoint"
RUN cargo build --release --target wasm32-wasip1 --locked

RUN wasm-opt -g target/wasm32-wasip1/release/lightningcss_shim.wasm -o lightningcss.opt.wasm -Oz \
 --enable-bulk-memory --enable-mutable-globals --enable-sign-ext --enable-nontrapping-float-to-int \
 --strip-debug --strip-dwarf

COPY --link --from=wasm2go /wasm2go /usr/local/bin/
RUN mkdir -p internal
RUN wasm2go -embed -pkg lightningcss_wasm -o internal/lightningcss.go lightningcss.opt.wasm

FROM scratch
COPY --link --from=build /build/internal/ /internal/
