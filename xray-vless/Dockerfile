FROM taoziyoyo2566/xray-docker:latest

USER root
RUN apk add --no-cache --no-scripts jq \
    && mkdir -p /etc/xray/conf.d \
    && chown -R 10000:10000 /etc/xray
COPY run.sh /run.sh
RUN chmod 755 /run.sh

ENTRYPOINT ["/run.sh"]
