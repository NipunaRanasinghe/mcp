# ClusterFuzzLite builds the fuzz targets in fuzz/ in this image.
FROM gcr.io/oss-fuzz-base/base-builder-rust:v1@sha256:6f8e76ed447d22b110c981db608e20d9cd4d3a805d4276f356d28f8462314164
# The image's nightly is older than the server's minimum Rust version.
ENV RUSTUP_TOOLCHAIN=nightly-2026-09-23
RUN rustup toolchain install "$RUSTUP_TOOLCHAIN" --profile minimal
COPY . $SRC/mcp
WORKDIR $SRC/mcp
COPY .clusterfuzzlite/build.sh $SRC/
