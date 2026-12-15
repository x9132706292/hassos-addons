FROM taoziyoyo2566/xray-docker:latest
USER root
RUN apt-get update && apt-get install -y \
    jq \
    && rm -rf /var/lib/apt/lists/*
COPY run.sh /run.sh
RUN chmod +x /run.sh
USER 10000
CMD ["/run.sh"]
