FROM mcr.microsoft.com/devcontainers/python:3.11-bullseye

# Fix expired Yarn repository key by stripping it out
RUN rm -f /etc/apt/sources.list.d/yarn.list

# Install basic system dependencies
RUN apt-get update && apt-get install -y \
    openssh-client \
    sshpass \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install Ansible and quality-of-life tools
RUN pip install --no-cache-dir \
    ansible \
    ansible-lint \
    argcomplete

# Enable autocomplete for ansible commands
RUN activate-global-python-argcomplete