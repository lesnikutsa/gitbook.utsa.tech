# 🧠 LLM & API configuration

### Get your API keys

* Conduit: [RPC keys](https://app.conduit.xyz/rpc-keys). The key is required for the Clarke WebSocket. Do not put it in the URL.
* Gemini: [Google AI Studio](https://aistudio.google.com/apikey). Use a supported model/provider configuration with sufficient quota
* A second independent supported provider is recommended. Consult [GenVM configuration](https://docs.genlayer.com/validators/genvm-configuration) for available backends and partner credits; check that each configured key is actually used by the bundled LLM configuration

LLM APIs process prompts; WebDriver fetches web content. Changing the AI model does not fix a browser navigation timeout. A remote LLM provider may charge for usage; monitor quotas and costs

### Create the private environment file

```bash
cd /opt/genlayer-node/v0.6.1
# Create a new private file without truncating an existing file.
touch .env
chown root:root .env
chmod 600 .env
nano .env
```

Enter your own values. The keystore password is exactly the password used when exporting the operator key. Do not leave example values or enable unsupported providers. Use a strong password that can be represented safely in a systemd EnvironmentFile; do not insert shell commands

```bash
GENLAYERNODE_PASSWORD="REPLACE_WITH_OPERATOR_KEYSTORE_PASSWORD"
GENLAYERNODE_ROLLUP_GENLAYERCHAINRPCKEY="REPLACE_WITH_CONDUIT_KEY"
GEMINIKEY="REPLACE_WITH_GEMINI_KEY"
# Add another supported provider, for example:
# HEURISTKEY="REPLACE_WITH_HEURIST_KEY"
WEBDRIVER_PORT=127.0.0.1:4444
NETWORK_NAME=clarke
```

The default GenVM LLM configuration reads `GEMINIKEY`; a second backend must be enabled and checked, not just assigned an unused key. Keep the supplied LLM configuration unless official instructions require changes

### Optional: WebDriver resource metrics

The bundled read-only Docker proxy is optional for a native node. To enable it, first start it and verify that the published port is loopback-only:

```bash
cd /opt/genlayer-node/v0.6.1
docker compose up -d docker-socket-proxy
docker port genlayer-node-docker-proxy
```

If it listens on any public interface, stop it immediately and correct the mapping. Add the following line to `.env` only if the proxy is running and bound to `127.0.0.1`:

```bash
DOCKER_HOST=tcp://127.0.0.1:2375
```

Do not export this variable in your interactive Docker shell. Never expose port 2375 or give the node access to the raw Docker socket. Skip this entire optional step if you do not need browser resource metrics

### Run doctor before starting

This runs the diagnostic as the same unprivileged user and with the same private environment used by the future service

```bash
systemd-run --wait --pipe --collect \
  -p User=genlayer \
  -p WorkingDirectory=/opt/genlayer-node/v0.6.1 \
  -p EnvironmentFile=/opt/genlayer-node/v0.6.1/.env \
  /opt/genlayer-node/v0.6.1/bin/genlayernode doctor
```

Resolve failed configuration, chain, key, GenVM, LLM or WebDriver checks before starting. Some checks depend on a running node; read the actual reason. Do not bypass a manifest or key error

### Create a systemd service

Before starting, verify that your firewall already blocks unsolicited public inbound access to ports 9151, 9153, 9155, 4444 and internal GenVM listeners. No public validator port is needed for this RPC-based setup

```bash
tee /etc/systemd/system/genlayer.service > /dev/null <<'EOF'
[Unit]
Description=GenLayer Clarke Validator
Wants=network-online.target
After=network-online.target docker.service
Requires=docker.service

[Service]
User=genlayer
Group=genlayer
WorkingDirectory=/opt/genlayer-node/v0.6.1
EnvironmentFile=/opt/genlayer-node/v0.6.1/.env
ExecStart=/opt/genlayer-node/v0.6.1/bin/genlayernode run -c /opt/genlayer-node/v0.6.1/configs/node/config.yaml
Restart=on-failure
RestartSec=10
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now genlayer
journalctl -u genlayer -f -o cat
```
