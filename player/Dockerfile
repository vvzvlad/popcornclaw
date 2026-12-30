# The player: mpv-android 2026-09-17 at the exact dependency commits its release notes list, with our patches.
# Unsigned universal APK (armeabi-v7a and arm64-v8a) in /out/mpv.apk: the Makefile signs it with the release key.
FROM ubuntu:24.04 AS deps
ENV DEBIAN_FRONTEND=noninteractive
# meson 1.13.1 writes an empty -rpath on libmpv's link line and the linker takes the next option for its value.
RUN apt-get update && apt-get install -y --no-install-recommends \
      openjdk-21-jdk-headless autoconf automake autopoint pkg-config libtool ninja-build nasm gperf \
      python3-pip python3-setuptools python3-jinja2 unzip wget git curl ca-certificates \
      make gcc g++ xz-utils bzip2 patch file cmake \
    && pip3 install --break-system-packages meson==1.12.1 \
    && rm -rf /var/lib/apt/lists/*

RUN printf '%s\n' '#!/bin/sh -e' \
      '# fetch-at <dir> <url> <commit>: a shallow checkout of one commit with its submodules' \
      'git init -q "$1"; cd "$1"; git fetch -q --depth 1 "$2" "$3"; git checkout -q FETCH_HEAD' \
      'git submodule update -q --init --recursive --depth 1' > /usr/local/bin/fetch-at \
    && chmod +x /usr/local/bin/fetch-at

RUN fetch-at /src https://github.com/mpv-android/mpv-android fdf74f6830c47dbaa8a22ac79726e8303f1db5af
WORKDIR /src/buildscripts
ENV IN_CI=1
RUN ./include/download-sdk.sh >/dev/null
RUN fetch-at deps/dav1d https://github.com/videolan/dav1d 362bc1138228390a0a521ecf3af18b23c6afeb9e \
    && fetch-at deps/ffmpeg https://github.com/FFmpeg/FFmpeg 094a2f8a2a5e7fa64736e067de224ce28fdf5979 \
    && fetch-at deps/fontconfig https://gitlab.freedesktop.org/fontconfig/fontconfig 0f236723a3c26bd9745e32ba2b3ee21e5f809295 \
    && fetch-at deps/libass https://github.com/libass/libass b2fe9d8770678a7b5271387d38c20657ebf3429a \
    && fetch-at deps/libplacebo https://github.com/haasn/libplacebo 3330a515d62139259c26239014f286e233bd3a5c \
    && fetch-at deps/mpv https://github.com/mpv-player/mpv 0b7ed670f7c353dd3dd4f8ae0fc788a181a15aa6 \
    && ./include/download-deps.sh
RUN ./buildall.sh --arch armv7l --only-deps mpv
RUN ./buildall.sh --arch arm64 --only-deps mpv

FROM deps
COPY *.patch /patches/
RUN git -C deps/mpv apply /patches/mpv-subtitle-layer.patch /patches/mpv-matroska-profile.patch \
    && git -C /src apply /patches/mpv-android.patch
RUN ./buildall.sh --arch armv7l -n mpv && ./buildall.sh --arch arm64 -n mpv
RUN ./buildall.sh -n mpv-android \
    && install -D ../app/build/outputs/apk/default/release/app-default-release-unsigned.apk /out/mpv.apk
