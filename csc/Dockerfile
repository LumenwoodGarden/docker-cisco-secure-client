FROM debian:trixie-20261218-slim

ARG CSC_VERSION

RUN --mount=type=bind,source=vendor,target=/mnt/vendor,readonly \
  apt-get update && \
  apt-get install -y --no-install-recommends \
  ca-certificates \
  proot \
  net-tools=2.10-1.3 \
  iptables=1.8.11-2 \
  "/mnt/vendor/cisco-secure-client-vpn_${CSC_VERSION}_amd64.deb" && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*

ENV CSC_LOGGING_OUTPUT=STDOUT

COPY csc-entry.sh /csc-entry.sh
RUN chmod +x /csc-entry.sh


ENTRYPOINT ["/csc-entry.sh"]
