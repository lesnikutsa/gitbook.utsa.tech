# 💻 Installation

{% hint style="warning" %}
Important: Default deployment via docker-compose is extremely insecure, so ensure that only you can access your wallet at http://wallet.localhost/

If you leave ports open, anyone can access your wallet with your IP address. Please create an auth token or close the ports in Docker!
{% endhint %}

## Server preparation

```shell
apt update && apt upgrade -y
```

```shell
apt update && apt upgrade -y
apt install curl build-essential git wget jq make gcc nano tmux htop nvme-cli pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip ca-certificates python3 musl patchelf docker.io docker-compose-v2 -y
systemctl enable --now docker
python3 --version
docker compose version
```

## Installing

Use an existing Docker installation if the server already has one; do not mix Docker package sources. Keep your existing SSH and firewall configuration. Ensure unsolicited public inbound connections to node and internal service ports are blocked by the host or provider firewall before starting the node

### Create a service user

```bash
id genlayer >/dev/null 2>&1 || useradd --system --create-home --shell /bin/bash genlayer
mkdir -p /opt/genlayer-node
cd /opt/genlayer-node
```

The service user does not need root privileges or Docker group membership

### Install Cosign

Cosign checks the release signature. If already installed, skip the download. See the [Sigstore installation instructions](https://docs.sigstore.dev/cosign/system_config/installation/) for the current trusted package options

```bash
curl -fL https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 -o /tmp/cosign-linux-amd64 && \
install -m 755 /tmp/cosign-linux-amd64 /usr/local/bin/cosign
cosign version
```

### Download the node

Use the approved release only. If any file is unavailable, stop and check the official changelog

```bash
cd /opt/genlayer-node
version=v0.6.1
base=https://storage.googleapis.com/gh-af/genlayer-node/bin/amd64/$version
wget "$base/genlayer-node-linux-amd64-$version.tar.gz" \
     "$base/genlayer-node_${version}_SHA256SUMS" \
     "$base/genlayer-node_${version}_SHA256SUMS.sigstore.json"
```

### Verify the release

```bash
cd /opt/genlayer-node
version=v0.6.1
cosign verify-blob \
  --bundle "genlayer-node_${version}_SHA256SUMS.sigstore.json" \
  --certificate-identity-regexp '^https://github\.com/genlayerlabs/genlayer-node/\.github/workflows/release-package\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  "genlayer-node_${version}_SHA256SUMS" && \
sha256sum -c "genlayer-node_${version}_SHA256SUMS" --ignore-missing
```

Both signature and checksum must pass, including the archive marked OK. Do not extract if verification fails

### Extract and prepare GenVM

```bash
cd /opt/genlayer-node
mkdir -p /opt/genlayer-node/v0.6.1
tar -xzf genlayer-node-linux-amd64-v0.6.1.tar.gz \
  -C /opt/genlayer-node/v0.6.1 --strip-components=1
cd /opt/genlayer-node/v0.6.1
chown -R genlayer:genlayer /opt/genlayer-node/v0.6.1
runuser -u genlayer -- python3 ./opt/genvm/current/bin/setup.py
./bin/genlayernode --help
```

GenVM is bundled with the release. Its setup script prepares the execution environment. Do not continue if setup fails. Keep the release's GenVM path and defaults

### Configure Clarke

```bash
cd /opt/genlayer-node/v0.6.1
curl -fsSL https://docs.genlayer.com/validators/clarke.protocol-manifest.json \
  -o configs/node/protocol-manifest.json
cp -n configs/node/config.yaml configs/node/config.yaml.original
nano configs/node/config.yaml
```

Replace the existing `rollup` and `consensus` sections; do not append duplicate YAML keys

```bash
rollup:
  genlayerchainrpcurl: "https://rpc.testnet-chain.genlayer.com/"
  genlayerchainwebsocketurl: "wss://rpc.testnet-chain.genlayer.com/"
  provider: "conduit"

consensus:
  consensusaddress: "0xA79dA7c238905fD0F10298cD579B0733ad1B1d0E"
  chainid: "4221"
  manifestpath: "configs/node/protocol-manifest.json"
  genesis: 713692
```

Within the existing `node` section set `network: "clarke"`. Do not replace the rest of the section. The wallet fields will be completed on the next page. Keep `datadir: "./data/node"` and the existing GenVM manager configuration

### Start WebDriver

The release includes the Compose file. Only start the browser service, not the containerized validator. Keep its port on localhost

```bash
cd /opt/genlayer-node/v0.6.1
WEBDRIVER_PORT=127.0.0.1:4444 docker compose up -d webdriver-container

docker ps --filter name=genlayer-node-webdriver
docker port genlayer-node-webdriver
curl -fsS --max-time 15 'http://127.0.0.1:4444/healthcheck?mode=text&url=https%3A%2F%2Ftest-server.genlayer.com%2Fstatic%2Fgenvm%2Fhello.html'
```

Check that `docker port` shows `127.0.0.1:4444`, not `0.0.0.0:4444`. If it does not, stop the browser and correct the Compose port mapping before proceeding. The health endpoint should return HTTP 200

```bash
grep -n webdriver_host opt/genvm/current/config/genvm-module-web.yaml
```

The native GenVM web module should point to `http://localhost:4444` (or `http://127.0.0.1:4444`). Keep its default URL safety rules. Do not copy the Docker-only web configuration over it.
