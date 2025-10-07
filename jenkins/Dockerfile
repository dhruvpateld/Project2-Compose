FROM jenkins/jenkins:lts-jdk11
USER root
RUN apt-get update && \
    apt-get install -y docker.io git && \
    rm -rf /var/lib/apt/lists/*
RUN mkdir -p /var/jenkins_home/workspace && chown -R jenkins:jenkins /var/jenkins_home
USER jenkins

