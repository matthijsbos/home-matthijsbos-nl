FROM mcr.microsoft.com/devcontainers/python:3.11-trixie

ARG SOPS_VERSION=v3.13.3
ARG AGE_VERSION=v1.4.0

ENV PYTHONWARNINGS="ignore:DSA is deprecated:UserWarning"

# Install basic system dependencies and download tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    openssh-client \
    sshpass \
    git \
    ca-certificates \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install sops and age binaries for the current architecture
RUN ARCH=$(dpkg --print-architecture) \
    && curl -fsSL "https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.linux.${ARCH}" \
       -o /usr/local/bin/sops \
    && chmod +x /usr/local/bin/sops \
    && case "${ARCH}" in \
         amd64) AGE_ARCH="amd64" ;; \
         arm64) AGE_ARCH="arm64" ;; \
         *) echo "Unsupported arch: ${ARCH}" && exit 1 ;; \
       esac \
    && curl -fsSL "https://github.com/FiloSottile/age/releases/download/${AGE_VERSION}/age-${AGE_VERSION}-linux-${AGE_ARCH}.tar.gz" \
       | tar -xz -C /tmp \
    && mv "/tmp/age/age" "/tmp/age/age-keygen" /usr/local/bin/ \
    && chmod +x /usr/local/bin/age /usr/local/bin/age-keygen \
    && rm -rf /tmp/age

# Install Ansible, community.sops, and quality-of-life tools
RUN pip install --no-cache-dir --break-system-packages \
    ansible \
    ansible-lint \
    argcomplete \
    pihole6api \
    && ansible-galaxy collection install community.sops

# Enable autocomplete for ansible commands
RUN activate-global-python-argcomplete