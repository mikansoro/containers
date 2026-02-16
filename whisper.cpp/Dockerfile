ARG UBUNTU_VERSION=24.04
# This needs to generally match the container host's environment.
ARG CUDA_VERSION=13.0.0
# Target the CUDA build image
ARG BASE_CUDA_DEV_CONTAINER=nvidia/cuda:${CUDA_VERSION}-devel-ubuntu${UBUNTU_VERSION}
# Target the CUDA runtime image
ARG BASE_CUDA_RUN_CONTAINER=nvidia/cuda:${CUDA_VERSION}-runtime-ubuntu${UBUNTU_VERSION}

FROM ${BASE_CUDA_DEV_CONTAINER} AS build
WORKDIR /app

# see https://github.com/ggml-org/llama.cpp/issues/5860#issuecomment-1988857249 for info
# on alternate values for CUDA_DOCKER_ARCH
ARG CUDA_DOCKER_ARCH=all
ENV CUDA_DOCKER_ARCH=${CUDA_DOCKER_ARCH}
ENV GGML_CUDA=1

RUN apt-get update && \
    apt-get install -y build-essential libsdl2-dev wget cmake git \
    && rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

ENV CUDA_MAIN_VERSION=13.0
ENV LD_LIBRARY_PATH=/usr/local/cuda-${CUDA_MAIN_VERSION}/compat:$LD_LIBRARY_PATH

ARG WHISPER_VSN=v1.8.2
RUN wget https://github.com/ggerganov/whisper.cpp/archive/refs/tags/${WHISPER_VSN}.tar.gz && \
    tar --extract --strip-components=1 --gunzip --file ${WHISPER_VSN}.tar.gz && \
    rm -f ${WHISPER_VSN}.tar.gz && \
    perl -i -pe 's/-I\$\(CUDA_PATH\)\/targets\/\$\(UNAME_M\)-linux\/include//' Makefile && \
    perl -i -pe 's/-L\$\(CUDA_PATH\)\/targets\/\$\(UNAME_M\)-linux\/lib//' Makefile && \
    perl -i -pe 's/\.\/main -h/ldd \.\/main/' Makefile && \
    rm -f samples/*.wav
RUN cmake -B build -DGGML_CUDA=1 -DCMAKE_CUDA_ARCHITECTURES=86 && \
    GGML_CUDA=1 cmake --build build -j --config Release

FROM ${BASE_CUDA_RUN_CONTAINER} AS runtime
# NOTE: disable LD_LIBRARY_PATH as it causes issues with detecting gpu runtime in podman
#ENV CUDA_MAIN_VERSION=13.0
#ENV LD_LIBRARY_PATH=/usr/local/cuda-${CUDA_MAIN_VERSION}/compat:$LD_LIBRARY_PATH
WORKDIR /app

RUN apt-get update && \
  apt-get install -y curl ffmpeg vim wget bc \
  && rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

COPY --from=build /app /app
ENV PATH=/opt/bin:/app/build/bin:$PATH
ENTRYPOINT [ "bash", "-c" ]

#FROM ${BASE_CUDA_RUN_CONTAINER} AS server
#WORKDIR /app
#
#RUN apt-get update && \
#  apt-get install -y curl ffmpeg wget \
#  && rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*
#
#COPY --from=build /app /app
#EXPOSE 8080
#ENTRYPOINT [ "/app/build/bin/whisper-server", "-m", "/models/ggml-medium.bin", "-l", "auto", "-p", "4", "-pc", "-pp", "--convert", "--port", "8080", "--host", "0.0.0.0" ]
