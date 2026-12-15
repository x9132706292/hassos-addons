FROM taoziyoyo2566/xray-docker:latest

USER root
RUN apk add --no-cache --no-scripts jq
COPY run.sh /run.sh
RUN chmod 755 /run.sh

USER 10000
ENTRYPOINT ["/run.sh"]
