# ⚙️ Useful commands

Service

```bash
# Status
systemctl status vexidus-validator.service --no-pager

# Logs
journalctl -u vexidus-validator.service -n 100 --no-pager -o cat
```

```bash
journalctl -u vexidus-validator.service -f -o cat
```

```bash
# Restart only when required
systemctl restart vexidus-validator.service
```

Wallet address and balance

```bash
ME=$("$HOME/.local/bin/vexidus" wallet address \
  --key-file "$HOME/.vexidus/validator.key" | awk '/Address \(hex/ {print $NF}')
echo "$ME"

"$HOME/.local/bin/vexidus" --rpc https://testnet.vextaris.io token balance "$ME" VXS
```

Set validator metadata

```bash
ME=$($HOME/.local/bin/vexidus wallet address \
  --key-file $HOME/.vexidus/validator.key | awk '/Address \(hex/ {print $NF}')

vexidus --rpc http://127.0.0.1:29933 \
  --key $HOME/.vexidus/validator.key \
  stake set-metadata \
  --from "$ME" \
  --name "YOUR_MONIKER" \
  --description "YOUR_DESCRIPTION" \
  --website "https://your-website.com"
```

Local network statistics

```bash
curl -fsS http://127.0.0.1:29933 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"vex_getNetworkStats","params":[],"id":1}' | jq
```

Compare local and network height

```bash
for RPC in http://127.0.0.1:29933 https://testnet.vextaris.io; do
    echo "$RPC"
    curl -fsS --max-time 10 "$RPC" -H 'Content-Type: application/json' \
      -d '{"jsonrpc":"2.0","method":"vex_getNetworkStats","params":[],"id":1}' | jq -r '.result.blockHeight'
done
```

Check validator status and missed blocks

```bash
curl -fsS https://testnet.vextaris.io \
  -H 'Content-Type: application/json' \
  -d "{\"jsonrpc\":\"2.0\",\"method\":\"vex_getValidator\",\"params\":[\"$ME\"],\"id\":1}" | jq
```

Delete node

```bash
systemctl disable --now vexidus-validator.service && \
rm -f /etc/systemd/system/vexidus-validator.service && \
systemctl daemon-reload && \
rm -rf "$HOME/.vexidus" && \
rm -f "$HOME/.local/bin/vexidus" "$HOME/.local/bin/vexidus-node"
```
