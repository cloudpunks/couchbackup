FROM ghcr.io/cloudpunks/alpine:3.24@sha256:87f765f830a35d0161b89035eb6254e20bb2da74cec97c2db31b10aea56b10b6
ENTRYPOINT [""]

# renovate: datasource=npm depName=@cloudant/couchbackup
ENV COUCHBACKUP_VERSION=2.11.21

RUN apk update && \
  apk upgrade && \
  apk add nodejs npm git jq curl && \
  npm install --global \
    @cloudant/couchbackup@${COUCHBACKUP_VERSION} && \
  rm -rf /var/cache/apk/*
