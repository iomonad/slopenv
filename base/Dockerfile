FROM alpine:3.24.3@sha256:be2656061b536c1883c4034790e21d0a09c5aaaf51968b89368a3c0371ea2c9a

# Inherited by every agent image, so `slopenv -p` can still recognise its own
# leftovers once a rebuild has stripped their name
LABEL io.slopenv.image="true"

RUN apk add --no-cache \
    tini \
    libstdc++ libgcc \
    ripgrep \
    bash \
    curl \
    jq \
    mise \
    git \
    github-cli

RUN adduser -D -h /workspace -s /bin/bash marvin
USER marvin
WORKDIR /workspace

ENV LANG=C.UTF-8 \
    TERM=xterm-256color \
    HOME=/workspace

# mise installs whatever toolchain the agent wants, under a top-level dir so
# the launcher can bind-mount it without spawning root-owned parents
ENV MISE_DATA_DIR=/workspace/.mise \
    MISE_YES=1 \
    MISE_TRUSTED_CONFIG_PATHS=/workspace
ENV PATH="/workspace/.mise/shims:$PATH"
