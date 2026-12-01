# Jenkins with JDK 21, Git and the Docker CLI (the pipeline builds Docker images through the host's Docker socket).
FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends docker-cli git \
 && rm -rf /var/lib/apt/lists/*
USER jenkins
