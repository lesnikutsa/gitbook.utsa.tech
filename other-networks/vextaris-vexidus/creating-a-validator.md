# 📡 Creating a validator

### Install CLI

```bash
(
set -e
cd "$HOME/.vexidus/downloads"

curl -fsSLO https://vextaris.io/releases/vexidus
curl -fsSLO https://vextaris.io/releases/vexidus.sha256

sha256sum -c vexidus.sha256
install -m 755 vexidus "$HOME/.local/bin/vexidus"
)
```

### Get the wallet address

The wallet address is derived from the validator key

```bash
"$HOME/.local/bin/vexidus" wallet address --key-file "$HOME/.vexidus/validator.key"

ME=$("$HOME/.local/bin/vexidus" wallet address \
  --key-file "$HOME/.vexidus/validator.key" | awk '/Address \(hex/ {print $NF}')
echo "$ME"
```

### Check synchronization

```bash
LOCAL=$(curl -fsS --max-time 10 http://127.0.0.1:29933 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"vex_getNetworkStats","params":[],"id":1}' | jq -er '.result.blockHeight') &&
NETWORK=$(curl -fsS --max-time 10 https://testnet.vextaris.io \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"vex_getNetworkStats","params":[],"id":1}' | jq -er '.result.blockHeight') &&
echo "Local height: $LOCAL | Network height: $NETWORK"
```

### Request testnet tokens

Contact [**validators@vexidus.com**](mailto:validators@vexidus.com) and provide your public staking address, validator public key if requested, server location, current block height, running binary SHA256 and whether you use VexVisor. Never send the private key

To get the running binary SHA256:

```bash
sha256sum /proc/$(pgrep -x vexidus-node | head -1)/exe
```

Registration requires **1,001 testnet VXS** (1,000 stake + 1 for fees). Check the local wallet balance after the tokens arrive:

```bash
"$HOME/.local/bin/vexidus" --rpc http://127.0.0.1:29933 token balance "$ME" VXS
# Expected raw balance: at least 1001000000000
```

### Register the validator

Only after full synchronization, sufficient balance and team approval if required, add `--auto-stake` and restart once

```bash
UNIT=/etc/systemd/system/vexidus-validator.service

cp -a "$UNIT" "$UNIT.bak.$(date +%Y%m%d-%H%M%S)" && \
sed -i 's/^\([[:space:]]*--metrics-port 29100\)$/\1 --auto-stake/' "$UNIT" && \
grep -n -- '--auto-stake' "$UNIT" && \
systemd-analyze verify "$UNIT" && \
systemctl daemon-reload && \
systemctl restart vexidus-validator.service
```

### Check validator status

```bash
curl -fsS http://127.0.0.1:29933 \
  -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"vex_getValidator\",\"params\":[\"$ME\"],\"id\":1}" | jq
```

Wait for `state: Active`, `is_active: true`, `jailed: false`. `PendingActive` means registration is awaiting activation. Find the returned `Vx...` address in [VexScan](https://vexscan.io/validators)

