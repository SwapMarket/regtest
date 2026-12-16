# Bitcoin Core from the official release tarball, linux/amd64 only.
# Build with: docker buildx build --platform linux/amd64 .

ARG UBUNTU_VERSION=24.04

FROM --platform=linux/amd64 ubuntu:${UBUNTU_VERSION} AS builder
ARG BITCOIN_CORE_VERSION=31.3
# sha256 of bitcoin-${BITCOIN_CORE_VERSION}-x86_64-linux-gnu.tar.gz, from
# https://bitcoincore.org/bin/bitcoin-core-${BITCOIN_CORE_VERSION}/SHA256SUMS
# after checking SHA256SUMS.asc against the keys in bitcoin-core/guix.sigs.
# Update this whenever BITCOIN_CORE_VERSION changes.
ARG BITCOIN_CORE_SHA256=864a06a5106e437a1b87b3c048cd7f14ee6140555262aae9d0e9e3b7bea87568

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /core
RUN curl -fsSL -o core.tar.gz \
      "https://bitcoincore.org/bin/bitcoin-core-${BITCOIN_CORE_VERSION}/bitcoin-${BITCOIN_CORE_VERSION}-x86_64-linux-gnu.tar.gz" && \
    echo "${BITCOIN_CORE_SHA256}  core.tar.gz" | sha256sum -c - && \
    tar -xzf core.tar.gz --strip-components=1 && rm core.tar.gz

FROM --platform=linux/amd64 ubuntu:${UBUNTU_VERSION}

# The release binaries only need glibc. The `bitcoin` wrapper finds
# bitcoin-node at ../libexec relative to itself.
COPY --from=builder /core/bin/bitcoind /core/bin/bitcoin-cli /core/bin/bitcoin \
     /core/bin/bitcoin-tx /core/bin/bitcoin-util /core/bin/bitcoin-wallet /usr/bin/
COPY --from=builder /core/libexec/bitcoin-node /usr/libexec/bitcoin-node

EXPOSE 18332 18333 18443 18444

ENTRYPOINT ["bitcoind"]
