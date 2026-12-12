# 🛡️ Monitoring & Security

### Check the node

```bash
curl -sS --max-time 20 http://127.0.0.1:9153/health | jq
curl -fsS http://127.0.0.1:9153/balance | jq
curl -fsS http://127.0.0.1:9153/metrics | grep '^genlayer_node_blocks_behind'
ss -lntp
```

The ops API is local to this guide. A healthy HTTP response alone is not proof of active consensus participation. Inspect `status`, `conditions`, `validator_address`, sync lag and operator balance. The public validator state comes from the blockchain

| Condition                    | What to check                       |
| ---------------------------- | ----------------------------------- |
| chain.rpc / chain.websocket  | Chain RPC and Conduit key           |
| chain.sync                   | Progress and block lag              |
| consensus.stake              | Required self-stake                 |
| consensus.operator\_funds    | Operator gas balance                |
| consensus.prime              | Priming status                      |
| consensus.ban                | Validator penalties                 |
| genvm.llm                    | LLM availability, credits and quota |
| genvm.web / webdriver.render | Web module and browser render       |
| node.disk                    | Free disk space                     |

### GenLayer Foundation — Grafana monitoring

Centralized monitoring is an important part of the Clarke validator onboarding process. It allows the GenLayer team to verify your node's uptime, synchronization, health and performance.

To configure monitoring:

1. Open your private Telegram group connected to Deckard
2. Ask Deckard to provide the Grafana monitoring credentials and configuration instructions
3. If requested, provide only your public encryption key to receive the credentials securely
4. Configure Grafana Alloy using the credentials provided by Deckard
5. Set the network name to `clarke` and use your own validator name and Validator Wallet address
6. Verify that both metrics and logs are successfully delivered to the Foundation's monitoring system
7. Ask Deckard to verify your node and request the additional testnet GEN required for validator staking

Use the following command in your Telegram group to check your validator status:

`/status`

Official monitoring guide:

[https://docs.genlayer.com/validators/monitoring](https://docs.genlayer.com/validators/monitoring)

**Important:** Keep your Grafana credentials private. Do not expose the metrics endpoint, Alloy interface or WebDriver to the public internet

### Logs and WebDriver

```bash
systemctl status genlayer --no-pager
journalctl -u genlayer -n 100 --no-pager -o cat
journalctl -u genlayer -f -o cat

docker inspect --format '{{.State.Health.Status}}' genlayer-node-webdriver
docker logs --since 30m genlayer-node-webdriver
docker stats --no-stream genlayer-node-webdriver
```

A planned Chromium rotation is not a crash. Repeated navigation timeouts or failed healthchecks require investigation

```bash
curl -sS --max-time 20 http://127.0.0.1:9153/health | jq '.conditions["webdriver.render"]'
curl -sS --max-time 20 http://127.0.0.1:9153/health | jq '.conditions["genvm.llm"]'
curl -o /dev/null -sS --max-time 15 -w 'HTTP %{http_code} | %{time_total}s\n' \
  https://test-server.genlayer.com/static/genvm/hello.html
docker logs --since 30m genlayer-node-webdriver
```

The test server response via curl only tests HTTP connectivity; it does not test Chromium rendering. Compare actual render probes before blaming the external site or WebDriver. Do not change Gemini keys to fix an isolated render failure

### Security

Keep owner keys offline, `.env` readable only by root, operator keystore encrypted, and public RPC/admin/ops ports blocked unless explicitly needed. Check firewall state manually (`ufw status verbose` on UFW hosts); Docker-published ports can bypass ordinary UFW rules, so bind WebDriver and proxy to loopback. Do not post unredacted logs or run multiple nodes with the same operator

### Network monitoring

[UTSA Explorer](https://explorer.utsa.tech) provides Clarke network statistics, validator status, consensus history and staking/reward analytics. [Analytics dashboard](https://explorer.utsa.tech/networks/genlayer-clarke-testnet/analytics)

Official [monitoring documentation](https://docs.genlayer.com/validators/monitoring)

