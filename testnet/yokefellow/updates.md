# 📬 Updates

##

{% hint style="success" %}
### After update you can check prevotes/precommits status
{% endhint %}

```shell
FOLDER=.evmd

# find out RPC port
echo -e "\033[0;32m$(grep -A 3 "\[rpc\]" ~/$FOLDER/config/config.toml | egrep -o ":[0-9]+")\033[0m"

PORT=<enter_your_port>

curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].prevotes_bit_array' && \
curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].precommits_bit_array'
```



{% hint style="warning" %}
Updates are available for information. Boot via State sync or Snapshot to avoid installing all updates. In this case, you must use the actual version of the binary file and genesis
{% endhint %}

## UPD 🕊 on v1.0.0-testnet.maintenance.1&#x20;

## Update Height: 20000

```shell
cd $HOME/YokefellowChain/build

wget -O yokefellow-linux-amd64.tar.gz "https://github.com/Jhinjuju-Yokefellow/YokefellowChain/releases/download/v1.0.0-testnet.maintenance.1/yokefellow-testnet-maintenance-v1-linux-amd64.tar.gz"

echo "2a8a85c009999275dcaf7e993b08015f60356483f58cf5456b7bb7d73d907960  yokefellow-linux-amd64.tar.gz" | sha256sum -c - && \
tar -xzf yokefellow-linux-amd64.tar.gz && \
mv yokefellow-testnet-maintenance-v1-linux-amd64/evmd yokefellowd && \
chmod 700 yokefellowd

sha256sum yokefellowd
# 9dec9655be3ecb7c39c9ad261a38123b70d4ed093783d13bdadaad1d0ef5967e

./yokefellowd version --long

# AFTER THE APPROVED UPGRADE HEIGHT!!!
systemctl stop yokefellowd
mv $HOME/YokefellowChain/build/yokefellowd $HOME/go/bin/yokefellowd
yokefellowd version --long

systemctl restart yokefellowd && journalctl -u yokefellowd -f -o cat
```
