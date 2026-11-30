# Vanilla pi-coding-agent image, without any language-specific tools.
# Used as a base for language-specific images.
FROM debian:sid-slim AS pi-agent

# tools
RUN apt-get update && \
  DEBIAN_FRONTEND=noninteractive \
  apt-get install -y --no-install-recommends \
    git curl ca-certificates dnsutils \
    ripgrep fd-find \
    libatomic1 && \
  ln -s /bin/fdfind /bin/fd && \
  rm -rf /var/lib/apt/lists/*

# pi-coding-agent
ARG VERSION=0.31.0
ARG CHECKSUM=sha256:309640a9970124e50d18dc81e2dae8c8d5af1cd5bd4a94de111fd93974590167
ADD --checksum=${CHECKSUM} https://github.com/earendil-works/pi/releases/download/v${VERSION}/pi-linux-x64.tar.gz /opt/

RUN mkdir /opt/pi-coding-agent && \
  tar xvf /opt/pi-linux-x64.tar.gz -C /opt/pi-coding-agent/ --strip-components=1 && \
  ln -s /opt/pi-coding-agent/pi /usr/bin/pi && \
  rm /opt/pi-linux-x64.tar.gz

ENV PI_SKIP_VERSION_CHECK=1

RUN mkdir /root/.pi
VOLUME [ "/root/.pi" ]

# Agent configuration
COPY pi/agent/ /root/.pi/agent/

WORKDIR /root
ENTRYPOINT ["/usr/bin/pi"]

# Golang agent
FROM pi-agent AS go-agent

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends golang && \
  rm -rf /var/lib/apt/lists/*

ARG GOLANGCI_LINT_VERSION=2.13
COPY --from=golangci/golangci-lint:v${GOLANGCI_LINT_VERSION}-alpine /usr/bin/golangci-lint /bin/

# Python agent
FROM pi-agent AS python-agent

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y python3 python3-dev python3-pip && \
  rm -rf /var/lib/apt/lists/*

ARG UV_VERSION=0.12
COPY --from=ghcr.io/astral-sh/uv:${UV_VERSION} /uv /uvx /bin/

# Node agent
FROM pi-agent AS node-agent

ARG NODE_VERSION=24
COPY --from=node:${NODE_VERSION}-trixie-slim /usr/local/bin /usr/local/bin
COPY --from=node:${NODE_VERSION}-trixie-slim /usr/local/lib /usr/local/lib

# Dart agent
FROM pi-agent AS dart-agent

ARG DART_VERSION=3.12.2
COPY --from=dart:${DART_VERSION}-sdk /usr/lib/dart /usr/lib/dart

ENV PATH="/usr/lib/dart/bin:$PATH"

# Terraform agent
FROM pi-agent AS tofu-agent

ARG TOFU_VERSION=1.12
COPY --from=ghcr.io/opentofu/opentofu:${TOFU_VERSION}-minimal /usr/local/bin/tofu /usr/local/bin/tofu

ARG TFLINT_VERSION=0.64.0
COPY --from=ghcr.io/terraform-linters/tflint:v${TFLINT_VERSION} /usr/local/bin/tflint /usr/local/bin/tflint
