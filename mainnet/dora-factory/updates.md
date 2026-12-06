# 📬 Updates

##

{% hint style="success" %}
### After update you can check prevotes/precommits status
{% endhint %}

```shell
FOLDER=.dora

# find out RPC port
echo -e "\033[0;32m$(grep -A 3 "\[rpc\]" ~/$FOLDER/config/config.toml | egrep -o ":[0-9]+")\033[0m"

PORT=<enter_your_port>

curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].prevotes_bit_array' && \
curl -s localhost:$PORT/consensus_state | jq '.result.round_state.height_vote_set[0].precommits_bit_array'
```

{% hint style="warning" %}
Updates are available for information. Boot via State sync or Snapshot to avoid installing all updates. In this case, you must use the actual version of the binary file and genesis
{% endhint %}



## UPD 🕊 on 0.4.1 (Update Height: 6308000)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
git checkout 0.4.1
make build
$HOME/doravota/build/dorad version --long
# version: 0.4.1
# commit: ""

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on 0.4.2 (Update Height: 8818888)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
git checkout 0.4.2
make build
$HOME/doravota/build/dorad version --long
# version: 0.4.2
# commit: ""

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on 0.4.3 (Update Height: 10200000)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
git checkout 0.4.3
make build
$HOME/doravota/build/dorad version --long
# version: 0.4.3
# commit: ""

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on 0.5.0 (Update Height: 17520000)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
#git checkout 0.5.0
#make build

mkdir -p $HOME/doravota/build
wget -O $HOME/doravota/build/dorad "https://df-node-dump.s3.ap-southeast-1.amazonaws.com/vota/0.5.0/dorad-0.5.0-linux-amd64"
chmod +x $HOME/doravota/build/dorad

$HOME/doravota/build/dorad version --long
# version: 0.5.0
# commit: 8a4313d2b338eb5e5090dd5cdfe5b0f54203c426

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on v1.0.0 (Update Height: 17762000)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
git checkout v1.0.0
make build

$HOME/doravota/build/dorad version --long
# version: 1.0.0
# commit: ""

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on v1.0.1 (Update Height: 18052800)

```shell
cd
rm -rf doravota
git clone https://github.com/DoraFactory/doravota && cd doravota
git checkout v1.0.1
make build

$HOME/doravota/build/dorad version --long
# version: 1.0.1
# commit: ""

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on v1.1.1 (Update Height: 18223900)

```shell
cd $HOME/doravota/build/
curl -fL -o dorad-v1.1.1-linux-amd64 \
  https://github.com/DoraFactory/doravota/releases/download/v1.1.1-binaries/dorad-v1.1.1-linux-amd64 &&
echo 'ae25afbece7953b8e988316e1536f800819f12b66c9ec4ac25b9bf9b9341b9fe  dorad-v1.1.1-linux-amd64' | sha256sum -c - &&
chmod +x dorad-v1.1.1-linux-amd64 &&
./dorad-v1.1.1-linux-amd64 version --long 2>&1 | grep -E '^(version|commit):'

#dorad-v1.1.1-linux-amd64: OK
#commit: 2b2cc79a339f82d0351fed125bcdbdbc65f75f9e
#version: v1.1.1


# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad-v1.1.1-linux-amd64 $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```

## UPD 🕊 on v1.2.0 (Update Height: 18600000)

```shell
cd $HOME/doravota/build/
curl -fL -o dorad "https://github.com/DoraFactory/doravota/releases/download/v1.2.0-binaries/dorad-v1.2.0-linux-amd64"
chmod +x dorad
$HOME/doravota/build/dorad version --long 2>&1 | grep -E '^(version|commit):'
#version: v1.2.0
#commit: 2fb75305255738820f2fe723a2cb5e65d806a201

# AFTER THE NETWORK IS STOPPED ON THE REQUIRED BLOCK!!!
systemctl stop dorad
mv $HOME/doravota/build/dorad $(which dorad)
dorad version --long | grep -e version -e commit
# 

systemctl restart dorad && journalctl -u dorad -f -o cat
```
