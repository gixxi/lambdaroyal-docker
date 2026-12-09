FROM debian:trixie
LABEL maintainer="Christian Meichsner <christian.meichsner@live.com>"

# Build instructions
# Single architecture (current platform):
#   docker build -t gixxi/vlic_base:v5 .
#
# Multi-architecture (amd64 + arm64):
#   docker buildx create --use --name multiarch-builder  # First time only
#   docker buildx build --platform linux/amd64,linux/arm64 -t gixxi/vlic_base:v5 --push .
#
# Or for local testing without push:
#   docker buildx build --platform linux/amd64,linux/arm64 -t gixxi/vlic_base:v5 --load .
# Test:
#   docker run -it gixxi/vlic_base:v5 bash
# where: 
#   amd64: docker run -it --rm --platform linux/amd64 gixxi/vlic_base:v5 bash
#   arm64: docker run -it --rm --platform linux/arm64 gixxi/vlic_base:v5 bash


# Install utilities
RUN echo 'LANG="en_US.UTF-8"' > /etc/default/locale && \
    apt-get update && \
    apt-get install -y \
    build-essential \
    curl \
    wget \
    git \
    unzip \
    vim \
    emacs \
    pwgen

#Install OpenJDK 25
RUN \
        ARCH=$(dpkg --print-architecture) && \
        if [ "$ARCH" = "amd64" ]; then \
            JDK_ARCH="x64"; \
        elif [ "$ARCH" = "arm64" ]; then \
            JDK_ARCH="aarch64"; \
        else \
            JDK_ARCH="x64"; \
        fi && \
        wget -q -O /tmp/jdk25.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/linux/${JDK_ARCH}/jdk/hotspot/normal/eclipse" && \
        tar -xzf /tmp/jdk25.tar.gz -C /opt && \
        rm /tmp/jdk25.tar.gz && \
        mv /opt/jdk-* /opt/jdk25 && \
        update-alternatives --install /usr/bin/java java /opt/jdk25/bin/java 200 && \
        update-alternatives --install /usr/bin/javac javac /opt/jdk25/bin/javac 200

#Install Leinigen
RUN \
	mkdir -p /usr/local/bin && \
	wget https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein -O /usr/local/bin/lein && \
	chmod a+x /usr/local/bin/lein && \
	LEIN_ROOT=1 /usr/local/bin/lein
