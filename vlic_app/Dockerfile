# Build instructions
# Single architecture (current platform):
#   docker build -t gixxi/vlic_app:v6 .
#
# Multi-architecture (amd64 + arm64):
#   docker buildx create --use --name multiarch-builder  # First time only
#   docker buildx build --platform linux/amd64,linux/arm64 -t gixxi/vlic_app:v6 --push .
#
# Or for local testing without push:
#   docker buildx build --platform linux/amd64,linux/arm64 -t gixxi/vlic_app:v6 --load .
# Test:
#   docker run -it gixxi/vlic_app:v6 bash

FROM gixxi/vlic_base:v5
LABEL maintainer="Christian Meichsner <christian.meichsner@live.com>"

##########################################
# LaTeX and utilities
##########################################

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      texlive \
      texlive-latex-base \
      texlive-latex-extra \
      lftp && \
    rm -rf /var/lib/apt/lists/*

##########################################
# Data volume for RocksDB persistence
##########################################

RUN mkdir -p /data
VOLUME ["/data"]

##########################################
# Startup Configuration
##########################################

ENV LEIN_ROOT=1
