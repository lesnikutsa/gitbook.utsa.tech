# 📡 Creating a validator

{% hint style="info" %}
**Important:** please create a wallet after the node is fully synchronized and top it up using a method convenient for you
{% endhint %}

#### Create a wallet

```shell
# create wallet
yokefellowd keys add <name_wallet> --algo eth_secp256k1 --coin-type 60

# restore wallet (insert seed after command)
yokefellowd keys add <name_wallet> --recover --algo eth_secp256k1 --coin-type 60

# check balance
yokefellowd q bank balances <address>
```

{% hint style="danger" %}
**Important:** please save your seed phrase in a safe place
{% endhint %}

#### Creating a validator

```shell
# get the pubkey
yokefellowd comet show-validator
#

# create validator.json
nano $HOME/.evmd/validator.json

{
  "pubkey": {"@type":"/cosmos.crypto.ed25519.PubKey","key":"<from: yokefellowd comet show-validator>"},
  "amount": "200000000000000000000yoke",
  "moniker": "UTSA-guide",
  "identity": "",
  "website": "",
  "security": "",
  "details": "",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
  
  # send transaction
yokefellowd tx staking create-validator $HOME/.evmd/validator.json --from <wallet_name> --chain-id yokefellow-testnet-2 --gas auto --gas-adjustment 1.3 --gas-prices 100000000000yoke -y
```

{% hint style="danger" %}
**Important:** please save your priv\_validator\_key
{% endhint %}
