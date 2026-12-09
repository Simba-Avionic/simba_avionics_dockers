FROM ubuntu:24.04

# Ustawienia środowiska
ARG RUNNER_VERSION=2.331.0
ARG BAZELISK_VERSION=1.28.1
# Set by BuildKit per target platform (amd64 / arm64).
ARG TARGETARCH

# 2. Przypisujemy ARG do ENV, aby były dostępne wewnątrz kontenera (np. dla skryptów)
ENV DEBIAN_FRONTEND=noninteractive
ENV RUNNER_VERSION=${RUNNER_VERSION}
ENV BAZELISK_VERSION=${BAZELISK_VERSION}
ENV RUNNER_ALLOW_RUNASROOT=1
ENV PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        sudo \
        jq \
        build-essential \
        libssl-dev \
        libffi-dev \
        python3 \
        python3-pip \
        python3-venv \
        cpplint \
        software-properties-common \
        lcov \
        chrpath \
        cpio \
        debianutils \
        diffstat \
        file \
        gawk \
        gcc \
        iputils-ping \
        libacl1 \
        locales \
        python3-git \
        python3-jinja2 \
        python3-pexpect \
        python3-subunit \
        socat \
        texinfo \
        unzip \
        wget \
        xz-utils \
        zstd \
        lz4 \
        bc \
        bison \
        flex && \
    add-apt-repository ppa:dotnet/backports && \
    apt-get update && \
    apt-get install -y --no-install-recommends dotnet-sdk-6.0 && \
    locale-gen en_US.UTF-8 && \
    update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN curl -fsSL "https://github.com/bazelbuild/bazelisk/releases/download/v${BAZELISK_VERSION}/bazelisk-linux-${TARGETARCH:-amd64}" -o /usr/local/bin/bazel && \
    chmod +x /usr/local/bin/bazel

RUN useradd -m runner && mkdir -p /actions-runner && chown runner:runner /actions-runner
WORKDIR /actions-runner

# The runner names its amd64 build "x64".
RUN case "${TARGETARCH:-amd64}" in amd64) RUNNER_ARCH=x64 ;; *) RUNNER_ARCH="${TARGETARCH}" ;; esac && \
    curl -fsSL -o actions-runner.tar.gz \
    "https://github.com/actions/runner/releases/download/v${RUNNER_VERSION}/actions-runner-linux-${RUNNER_ARCH}-${RUNNER_VERSION}.tar.gz" && \
    tar xzf actions-runner.tar.gz && \
    rm actions-runner.tar.gz

COPY start.sh /start.sh
RUN chmod +x /start.sh

# Persistent bazel/pip cache (volume in docker-compose.yml); must exist owned by runner.
RUN mkdir -p /home/runner/.cache && chown runner:runner /home/runner/.cache

USER runner
ENTRYPOINT ["/start.sh"]