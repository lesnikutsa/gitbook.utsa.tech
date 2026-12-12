# 📡 Creating a validator

### Registration and testnet tokens

Before creating a validator, register on the official GenLayer Portal:

[https://portal.genlayer.foundation/](https://portal.genlayer.foundation/)

1. Select the Validator path and complete your operator profile.
2. Create a private Telegram group and add the Deckard GenLayer Agent using the link provided in the Portal.
3. Generate a binding code in the Portal.
4. Send the following command to your Telegram group:

`/bind YOUR_CODE`

5. Follow the onboarding instructions provided by Deckard and link your owner wallet

#### Getting testnet GEN

Official faucet:

[https://testnet-faucet.genlayer.foundation/](https://testnet-faucet.genlayer.foundation/)

The public faucet provides a limited amount of GEN for testing and gas fees. To obtain the additional GEN required for validator staking, follow the official validator onboarding process through Deckard.

You will also need to configure centralized Grafana monitoring and verify that your node is running correctly.

Never share your private keys, seed phrases or keystore passwords with anyone, including Telegram bots

### Understand the three addresses

| Address          | Purpose                                                                         |
| ---------------- | ------------------------------------------------------------------------------- |
| Owner            | Controls stake and validator management. Keep this key off the server.          |
| Operator         | Signs validator duties and pays gas. Its encrypted keystore goes on the server. |
| Validator Wallet | Public contract address identifying your validator.                             |

### Install GenLayer CLI

Run this section on a trusted workstation with Node.js 20+ (22 recommended), not on the validator server. Obtain Node.js from [nodejs.org](https://nodejs.org/en/download). Use the CLI release that supports Clarke and v0.6 staking (check the official setup guide; v0.40.1+ is the current documented baseline)

```bash
node --version
npm install -g genlayer@latest
genlayer --version
genlayer network list
genlayer network set testnet-clarke
genlayer network info
genlayer staking epoch-info --network testnet-clarke
```

Verify `testnet-clarke`, Chain ID 4221 and the Clarke deployment (AddressManager `0xA79dA7c238905fD0F10298cD579B0733ad1B1d0E`). If Clarke is missing or the staking read fails, stop and update the CLI according to official instructions

### Register a validator

Get test GEN through the official network channels. Check the current self-stake minimum with `epoch-info`; 42,000 GEN is the documented protocol default, not a promise of the current minimum. Keep extra GEN for gas in both the owner and operator accounts. Delegation does not replace required self-stake

```bash
genlayer staking wizard --network testnet-clarke
```

Follow the prompts: select the owner, choose Clarke, select the funding source, create an operator and export its encrypted keystore, enter stake, verify the transaction and set a public moniker. Confirm all addresses and amounts before signing. If you have an existing registered Clarke validator, skip creating a new one and use its existing operator keystore

```bash
genlayer staking validator-info 0xYOUR_VALIDATOR_WALLET --network testnet-clarke
genlayer staking validators --network testnet-clarke
```

Registration is not the same as active status. Check activation and priming as well

### Save separately in your private notebook

* Public owner, operator and Validator Wallet addresses
* Owner recovery secret in an encrypted offline backup (never on the server)
* Encrypted operator keystore and its passphrase, stored separately
* Node directory, service name and network deployment details

Never paste private keys or passwords into chat, screenshots or shell commands

### Install the operator key

Securely transfer the exported encrypted file to the server using your existing SSH/SFTP account. From your root shell, move it into `/root/operator-keystore.json` (or use its actual private path in the command below). Never enable root SSH just for this transfer, and never upload the owner key. On the server as root:

```bash
cd /opt/genlayer-node/v0.6.1
install -d -m 700 -o genlayer -g genlayer data/node/keystore
# Replace the source filename with your exported operator keystore.
# Stop if operator.json already exists: never overwrite it by accident.
if [ ! -e data/node/keystore/operator.json ]; then
  install -m 600 -o genlayer -g genlayer /root/operator-keystore.json data/node/keystore/operator.json
else
  echo "Operator keystore already exists. Stop and verify it."
fi
```

Check the installation succeeded. Keep the encrypted original offline; remove any unnecessary server-side transfer copy only after verifying the backup and node key. Do not run two nodes with the same operator

### Set validator addresses

```bash
nano /opt/genlayer-node/v0.6.1/configs/node/config.yaml
```

Edit these fields inside the existing `node` section (merge, do not duplicate or replace unrelated fields). Replace both placeholders with your own public addresses

```bash
node:
  mode: "validator"
  network: "clarke"
  validatorWalletAddress: "0xYOUR_VALIDATOR_WALLET"
  operatorAddress: "0xYOUR_OPERATOR_ADDRESS"
  rpc:
    host: "127.0.0.1"
    port: 9151
```

