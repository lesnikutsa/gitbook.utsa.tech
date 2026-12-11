# ⚙️ Useful commands

### Manage the node and browser

```bash
systemctl status genlayer --no-pager
journalctl -u genlayer -f -o cat
systemctl restart genlayer
systemctl stop genlayer
systemctl start genlayer

docker ps --filter name=genlayer-node-webdriver
docker logs -f genlayer-node-webdriver
# Restart the browser only when needed:
docker restart genlayer-node-webdriver
```

### Node health and balance

```bash
curl -sS --max-time 20 http://127.0.0.1:9153/health | jq
curl -fsS http://127.0.0.1:9153/balance | jq
curl -fsS http://127.0.0.1:9153/metrics | grep '^genlayer_node_blocks_behind'
ss -lntp
```

### Staking commands

```bash
genlayer staking validator-info 0xYOUR_VALIDATOR_WALLET --network testnet-clarke
genlayer staking validators --network testnet-clarke
```

```bash
genlayer staking epoch-info --network testnet-clarke
genlayer staking active-validators --network testnet-clarke
genlayer staking validator-history 0xYOUR_VALIDATOR_WALLET --network testnet-clarke
```

Do not manually submit priming or staking transactions just because a warning appears. Check the operator balance and logs first. Staking changes require the appropriate owner/vesting account; refer to the [staking guide](https://docs.genlayer.com/developers/staking-guide)

