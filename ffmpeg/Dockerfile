# WASM build of the latest FFmpeg release for WebM → H.264/AAC MP4.
# Built for speed: -O3, WASM SIMD autovectorization (-msimd128) and a
# pthread-enabled x264 so the encoder can use several threads at runtime.

FROM emscripten/emsdk:6.0.7 AS builder

ENV INSTALL_DIR=/opt
ENV FFMPEG_VERSION=n9.0.1
ENV CFLAGS="-I${INSTALL_DIR}/include -pthread -O3 -msimd128"
ENV CXXFLAGS="${CFLAGS}"
ENV LDFLAGS="-L${INSTALL_DIR}/lib -pthread"
ENV EM_PKG_CONFIG_PATH=${INSTALL_DIR}/lib/pkgconfig
ENV PKG_CONFIG_PATH=${EM_PKG_CONFIG_PATH}

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      pkg-config autoconf automake libtool git yasm nasm ca-certificates gzip && \
    rm -rf /var/lib/apt/lists/*

# --- x264 (8-bit 4:2:0 only; no CLI; pthreads for frame-threaded encode) ---
WORKDIR /src/x264
# The fork's x264_cpu_num_processors() includes <emscripten/threading.h>
# inside the function body; current Emscripten headers define inline
# functions, which C forbids there. Hoist the include to file scope.
RUN git clone --depth 1 https://github.com/ffmpegwasm/x264.git . && \
    sed -i '/^[[:space:]]*#include <emscripten\/threading.h>$/d' common/cpu.c && \
    sed -i '0,/^#include "base.h"$/s//#include "base.h"\n#include <emscripten\/threading.h>/' common/cpu.c && \
    grep -q '^#include <emscripten/threading.h>$' common/cpu.c && \
    emconfigure ./configure \
      --prefix=${INSTALL_DIR} \
      --host=x86-gnu \
      --enable-static \
      --disable-cli \
      --disable-asm \
      --disable-opencl \
      --disable-interlaced \
      --bit-depth=8 \
      --chroma-format=420 \
      --extra-cflags="${CFLAGS}" && \
    emmake make install-lib-static -j$(nproc)

# --- FFmpeg: disable everything, then enable only WebM→MP4 pieces ---
WORKDIR /src/ffmpeg
RUN git clone --depth 1 --branch ${FFMPEG_VERSION} https://github.com/FFmpeg/FFmpeg.git .

RUN emconfigure ./configure \
      --prefix=${INSTALL_DIR} \
      --target-os=none \
      --arch=x86_32 \
      --enable-cross-compile \
      --disable-asm \
      --disable-programs \
      --disable-doc \
      --disable-debug \
      --disable-runtime-cpudetect \
      --disable-autodetect \
      --disable-network \
      --enable-pthreads \
      --disable-w32threads \
      --disable-os2threads \
      --disable-avdevice \
      --disable-swscale-alpha \
      --nm=emnm \
      --ar=emar \
      --ranlib=emranlib \
      --cc=emcc \
      --cxx=em++ \
      --objcc=emcc \
      --dep-cc=emcc \
      --extra-cflags="${CFLAGS}" \
      --extra-cxxflags="${CXXFLAGS}" \
      --extra-ldflags="${LDFLAGS}" \
      --disable-everything \
      --enable-gpl \
      --enable-libx264 \
      --enable-avcodec \
      --enable-avformat \
      --enable-avfilter \
      --enable-swscale \
      --enable-swresample \
      --enable-protocol=file \
      --enable-demuxer=matroska \
      --enable-muxer=mp4 \
      --enable-parser=vp8,vp9,h264,opus,aac \
      --enable-bsf=aac_adtstoasc,extract_extradata,vp9_superframe_split \
      --enable-decoder=vp8,vp9,h264,opus,aac \
      --enable-encoder=libx264,aac \
      --enable-filter=scale,fps,format,null,aresample,aformat,anull && \
    emmake make -j$(nproc)

# Build fftools resource objects (graph HTML/CSS) the same way the FFmpeg
# Makefile does when linking the ffmpeg CLI.
RUN emmake make -j$(nproc) \
      ffbuild/bin2c \
      fftools/resources/graph.html.o \
      fftools/resources/graph.css.o \
      fftools/resources/resman.o

# --- Link WASM (fftools set from FFmpeg n9 fftools/Makefile) ---
# No SDL (headless). -O3 + SIMD for speed; fixed memory (pthread cannot grow).
# FFmpeg's CLI pipeline still uses pthreads for demux/decode/filter/mux even
# alongside the encoder. Every thread must come from the preloaded pool,
# because callMain() runs synchronously and cannot wait for a new Worker to
# start. Budget: ~8 for the FFmpeg pipeline plus up to 4 x264 frame threads
# and its lookahead thread (see MAX_ENCODE_THREADS in transcode-worker.js).
# Fail explicitly if the pool is exhausted rather than deadlocking.
RUN mkdir -p /src/dist && \
    emcc ${LDFLAGS} -O3 -flto -msimd128 -pthread \
      -I. -I./fftools -I./compat/stdbit -I${INSTALL_DIR}/include \
      -L${INSTALL_DIR}/lib \
      -Llibavcodec -Llibavfilter -Llibavformat -Llibavutil -Llibswresample -Llibswscale \
      -Wno-deprecated-declarations \
      fftools/cmdutils.c \
      fftools/ffmpeg.c \
      fftools/ffmpeg_dec.c \
      fftools/ffmpeg_demux.c \
      fftools/ffmpeg_enc.c \
      fftools/ffmpeg_filter.c \
      fftools/ffmpeg_hw.c \
      fftools/ffmpeg_mux.c \
      fftools/ffmpeg_mux_init.c \
      fftools/ffmpeg_opt.c \
      fftools/ffmpeg_sched.c \
      fftools/opt_common.c \
      fftools/sync_queue.c \
      fftools/thread_queue.c \
      fftools/graph/graphprint.c \
      fftools/textformat/avtextformat.c \
      fftools/textformat/tf_compact.c \
      fftools/textformat/tf_default.c \
      fftools/textformat/tf_flat.c \
      fftools/textformat/tf_ini.c \
      fftools/textformat/tf_json.c \
      fftools/textformat/tf_mermaid.c \
      fftools/textformat/tf_xml.c \
      fftools/textformat/tw_avio.c \
      fftools/textformat/tw_buffer.c \
      fftools/textformat/tw_stdout.c \
      fftools/resources/resman.o \
      fftools/resources/graph.html.o \
      fftools/resources/graph.css.o \
      -lavfilter -lavformat -lavcodec -lswresample -lswscale -lavutil -lx264 -lm \
      -s PTHREAD_POOL_SIZE=16 \
      -s PTHREAD_POOL_SIZE_STRICT=2 \
      -s ENVIRONMENT=worker \
      -s WASM_BIGINT=1 \
      -s STACK_SIZE=2MB \
      -s MODULARIZE=1 \
      -s INITIAL_MEMORY=512MB \
      -s ALLOW_MEMORY_GROWTH=0 \
      -s ASSERTIONS=0 \
      -s EXPORT_NAME=createFFmpegCore \
      -s INVOKE_RUN=0 \
      -s EXPORTED_FUNCTIONS='["_main"]' \
      -s EXPORTED_RUNTIME_METHODS='["FS","callMain"]' \
      -o /src/dist/ffmpeg-to_mp4.js

FROM scratch AS export
COPY --from=builder /src/dist/ /
