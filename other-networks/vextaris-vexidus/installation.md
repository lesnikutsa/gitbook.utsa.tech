# 💻 Installation

{% hint style="warning" %}
Recommended server: Ubuntu 24.04 LTS (x86\_64), 8+ CPU cores / 16 threads, 16 GB+ RAM, 500 GB NVMe, static public IPv4 and low-latency connection
{% endhint %}

## Server preparation

```shell
apt update && apt install -y curl jq openssl ca-certificates file python3 zstd tmux
```

```shell
ufw allow 29946/udp
```

### Node installation

Create directories

```bash
mkdir -p "$HOME/.vexidus"/{data,tools,vexvisor/current,downloads}
mkdir -p "$HOME/.local/bin"
chmod 700 "$HOME/.vexidus"
```

#### Download and install the binaries

Use the latest official flag set. Run this block only on a fresh node

```bash
(
set -e
set -o pipefail
cd "$HOME/.vexidus/downloads"
URL=https://vextaris.io/releases

curl -fsSLO "$URL/vexidus-node"
curl -fsSLO "$URL/vexvisor.sh"
curl -fsSLO "$URL/SHA256SUMS"
curl -fsSLO "$URL/validator-flags.txt"

grep -E '[[:space:]]\*?(\./)?vexidus-node$' SHA256SUMS | sha256sum -c -
grep -E '[[:space:]]\*?(\./)?vexvisor\.sh$' SHA256SUMS | sha256sum -c -

# Check that the network flags match this binary
test "$(sha256sum vexidus-node | awk '{print $1}')" = "$(awk '$2=="binary" {print $3; exit}' validator-flags.txt)" || { echo "Flag set does not match binary"; exit 1; }

install -m 755 vexidus-node "$HOME/.vexidus/vexvisor/current/vexidus-node"
install -m 755 vexvisor.sh "$HOME/.vexidus/tools/vexvisor.sh"
ln -sfn "$HOME/.vexidus/vexvisor/current/vexidus-node" "$HOME/.local/bin/vexidus-node"
cp validator-flags.txt "$HOME/.vexidus/"
)
```

Continue only after successful checksum checks

#### Generate the validator key

For a new validator only. Do not overwrite or regenerate an existing key

```bash
(
umask 077
set -C
openssl rand -hex 32 > "$HOME/.vexidus/validator.key"
) && chmod 600 "$HOME/.vexidus/validator.key"
```

{% hint style="warning" %}
**Save this key offline before continuing. Never share it or run the same validator key on two nodes at once**
{% endhint %}

#### Create a service file

```bash
MY_IP=$(curl -4 -fsS --max-time 10 https://ifconfig.me/ip)
echo "$MY_IP"
```

```bash
(
set -e
set -o pipefail
cd "$HOME/.vexidus"
test ! -e /etc/systemd/system/vexidus-validator.service
test -n "$MY_IP"
grep -q '^--snapshot-url[[:space:]]' validator-flags.txt

{
cat <<EOF
[Unit]
Description=Vextaris Validator Node
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=$HOME/.vexidus
ExecStart=$HOME/.vexidus/tools/vexvisor.sh \\
    --data-dir $HOME/.vexidus/data \\
    --rpc-port 29933 \\
    --p2p-port 29946 \\
    --validator-key $HOME/.vexidus/validator.key \\
    --external-addr /ip4/${MY_IP}/udp/29946/quic-v1 \\
EOF

grep '^--' validator-flags.txt | sed 's/^/    /; s/$/ \\/'

cat <<EOF
    --metrics \\
    --metrics-port 29100

Restart=always
RestartSec=5
LimitNOFILE=1048576
Environment=RUST_LOG=info

NoNewPrivileges=true
PrivateTmp=true
PrivateDevices=true
ProtectSystem=strict
ProtectHome=tmpfs
BindPaths=$HOME/.vexidus
ReadWritePaths=$HOME/.vexidus
ProtectKernelTunables=true
ProtectControlGroups=true
CapabilityBoundingSet=
UMask=0077

[Install]
WantedBy=multi-user.target
EOF
} > /etc/systemd/system/vexidus-validator.service

systemd-analyze verify /etc/systemd/system/vexidus-validator.service
systemctl daemon-reload
)
```

```bash
systemctl enable vexidus-validator
systemctl restart vexidus-validator && journalctl -u vexidus-validator -f -o cat
```

The node downloads the official snapshot and then catches up with the network. Do not enable auto-stake yet

