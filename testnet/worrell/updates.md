# 📬 Updates

##

{% hint style="success" %}
### After update you can check prevotes/precommits status
{% endhint %}

```shell
FOLDER=.worrell

# find out RPC port
echo -e "\033[0;32m$(grep -A 3 "\[rpc\]" ~/$FOLDER/config/config.toml | egrep -o ":[0-9]+")\033[0m"

PORT=<enter_your_port>

curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].prevotes_bit_array' && \
curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].precommits_bit_array'
```



{% hint style="warning" %}
Updates are available for information. Boot via State sync or Snapshot to avoid installing all updates. In this case, you must use the actual version of the binary file and genesis
{% endhint %}

## UPD 🕊 on v0.2.1 (Update Height: 534400)

```shell
mkdir -p $HOME/worrell/build
cd $HOME/worrell/build
wget https://github.com/worrellchain/worrell/releases/download/v0.2.1/v0.2.1_linux_amd64.tar.gz
sha256sum $HOME/worrell/build/v0.2.1_linux_amd64.tar.gz
#3c6102d7c6da9fe7fe6606e66035c55458d5318619bd3994c84b2b208706ce68

tar -xzf v0.2.1_linux_amd64.tar.gz
rm v0.2.1_linux_amd64.tar.gz

$HOME/worrell/build/worrelld version --long | grep -e version -e commit
# version: v0.2.1
# commit: e2af4dc8e1c66d21cc5525af34cd8f22b6f63eb6

# AFTER STOPPING THE NETWORK ON THE REQUIRED BLOCK!!!
systemctl stop worrelld
mv $HOME/worrell/build/worrelld $HOME/go/bin/worrelld
worrelld version --long | grep -e version -e commit
#

systemctl restart worrelld && journalctl -u worrelld -f -o cat
```
