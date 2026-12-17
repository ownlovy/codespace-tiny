FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates openjdk-17-jdk-headless wget unzip libpulse0 libgl1 && apt-get clean && rm -rf /var/lib/apt/lists/*
RUN echo "PS1='\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]# '" >> /root/.bashrc
