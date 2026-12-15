# Docker CLI source image
FROM docker:cli AS docker-cli

# Jenkins LTS with Java 21
FROM jenkins/jenkins:lts-jdk21

USER root

# Install Python, Git and required utilities
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3 \
    python3-venv \
    python3-pip \
    git \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Copy Docker CLI from the official Docker CLI image
COPY --from=docker-cli /usr/local/bin/docker /usr/local/bin/docker

# Return to the non-root Jenkins user
USER jenkins
