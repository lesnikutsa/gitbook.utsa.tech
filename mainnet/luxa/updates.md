# 📬 Updates

##

{% hint style="success" %}
### After update you can check prevotes/precommits status
{% endhint %}

```shell
FOLDER=.luxa

# find out RPC port
echo -e "\033[0;32m$(grep -A 3 "\[rpc\]" ~/$FOLDER/config/config.toml | egrep -o ":[0-9]+")\033[0m"

PORT=<enter_your_port>

curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].prevotes_bit_array' && \
curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].precommits_bit_array'
```



{% hint style="warning" %}
Updates are available for information. Boot via State sync or Snapshot to avoid installing all updates. In this case, you must use the actual version of the binary file and genesis
{% endhint %}

## UPD 🕊 on v2.0.0 (Update Height: 720000)

```shell
cd $HOME/luxa-chain
mkdir -p $HOME/luxa-chain/build
mkdir -p $HOME/.luxa/lib/v2.0.0

git fetch --all --tags
git checkout v2.0.0
go version
# не ниже 1.25.0

CGO_ENABLED=1 GOTOOLCHAIN=local \
GOBIN="$HOME/luxa-chain/build" \
make install VERSION=v2.0.0

cp "$(go list -m -f '{{.Dir}}' github.com/CosmWasm/wasmvm/v2)/internal/api/libwasmvm.x86_64.so" \
$HOME/.luxa/lib/v2.0.0/
sha256sum $HOME/.luxa/lib/v2.0.0/libwasmvm.x86_64.so
# bfd7157b96028037eb1bdf82b2b7cbf4ebd38a5ab6b1336f0d35c73cf569c783

LD_LIBRARY_PATH="$HOME/.luxa/lib/v2.0.0" \
$HOME/luxa-chain/build/luxad version --long | grep -e version -e commit
# version: v2.0.0
# commit: be7020e20dac15a893445b51dd1747c4f9380bec

# AFTER STOPPING THE NETWORK ON THE REQUIRED BLOCK!!!
systemctl stop luxad
mv $HOME/luxa-chain/build/luxad $HOME/go/bin/luxad
luxad version --long | grep -e version -e commit
#

sed -i.bak '/^\[Service\]$/a Environment="LD_LIBRARY_PATH=/root/.luxa/lib/v2.0.0"' /etc/systemd/system/luxad.service
systemctl daemon-reload

systemctl restart luxad && journalctl -u luxad -f -o cat
```

