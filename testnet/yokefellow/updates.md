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

## UPD 🕊 on v1.0.0-testnet.combined.1

## Update Height: 23000

```shell
cd $HOME/YokefellowChain/build

wget -O yokefellow-linux-amd64.tar.gz "https://github.com/Jhinjuju-Yokefellow/YokefellowChain/releases/download/v1.0.0-testnet.combined.1/yokefellow-testnet-combined-v1-linux-amd64.tar.gz" && \
echo "230f53111185b95708aa327f7ed7811f1ea494f3a93d196df9da85a41fd16a94  yokefellow-linux-amd64.tar.gz" | sha256sum -c - && \
tar -xzf yokefellow-linux-amd64.tar.gz && \
echo "4b8a6ec63051e7ef58c938c580ce3402da202efdedb4c35359d2821097607581  yokefellow-testnet-combined-v1-linux-amd64/evmd" | sha256sum -c - && \
mv yokefellow-testnet-combined-v1-linux-amd64/evmd yokefellowd && \
chmod 700 yokefellowd

sha256sum yokefellowd
# 4b8a6ec63051e7ef58c938c580ce3402da202efdedb4c35359d2821097607581

./yokefellowd version --long

# AFTER THE APPROVED UPGRADE HEIGHT 23000!!!
systemctl stop yokefellowd
mv $HOME/YokefellowChain/build/yokefellowd $HOME/go/bin/yokefellowd
yokefellowd version --long

systemctl restart yokefellowd && journalctl -u yokefellowd -f -o cat
```
