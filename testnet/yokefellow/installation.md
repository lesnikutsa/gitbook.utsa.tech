# 💻 Installation

## Server preparation

```shell
apt update && apt upgrade -y
```

```shell
apt install curl build-essential git wget jq make gcc tmux htop nvme-cli pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip python3 protobuf-compiler -y
```

#### File2Ban

```bash
apt install fail2ban -y && \
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local && \
nano /etc/fail2ban/jail.local
# Uncomment and add your IP: ignoreip = 127.0.0.1/8 ::1 <ip>
systemctl restart fail2ban

systemctl status fail2ban
fail2ban-client status
fail2ban-client status sshd
# logs
tail /var/log/fail2ban.log
```

#### Install GO

```shell
ver="1.26.10" && \
wget "https://golang.org/dl/go$ver.linux-amd64.tar.gz" && \
sudo rm -rf /usr/local/go && \
sudo tar -C /usr/local -xzf "go$ver.linux-amd64.tar.gz" && \
rm "go$ver.linux-amd64.tar.gz" && \
echo "export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.bash_profile && \
source $HOME/.bash_profile && \
go version
```

## Node installation

```shell
mkdir -p $HOME/go/bin $HOME/YokefellowChain/build
cd $HOME/YokefellowChain/build

wget -O yokefellow-linux-amd64.tar.gz "https://github.com/Jhinjuju-Yokefellow/YokefellowChain/releases/download/v1.0.0-testnet.maintenance.1/yokefellow-testnet-maintenance-v1-linux-amd64.tar.gz"

echo "2a8a85c009999275dcaf7e993b08015f60356483f58cf5456b7bb7d73d907960  yokefellow-linux-amd64.tar.gz" | sha256sum -c - && \
tar -xzf yokefellow-linux-amd64.tar.gz

echo "9dec9655be3ecb7c39c9ad261a38123b70d4ed093783d13bdadaad1d0ef5967e  yokefellow-testnet-maintenance-v1-linux-amd64/evmd" | sha256sum -c - && \
mv yokefellow-testnet-maintenance-v1-linux-amd64/evmd $HOME/go/bin/yokefellowd && \
chmod 700 $HOME/go/bin/yokefellowd

yokefellowd version --long
# version: b700a9e
# commit: b700a9e3c674efde774304da7528bc75c6652582 
```

#### We initialize the node to create the necessary configuration files

```shell
yokefellowd init UTSA_guide --chain-id yokefellow-testnet-2
```

#### Download Genesis

```shell
wget -O $HOME/.evmd/config/genesis.json "https://raw.githubusercontent.com/Jhinjuju-Yokefellow/YokefellowChain/241ff7c4266a61536fbb6051a2d5fcc1123aece3/rehearsal/yokefellow-testnet-2/genesis.json"

sha256sum ~/.evmd/config/genesis.json
#59704af44b8d33eb2ae6aeddde91282dc4ea78cc8f8e2be0ceb8ea5e507764fd
```

#### At this stage, we can download the address book

```shell
#wget -O $HOME/.evmd/config/addrbook.json "https://share103.utsa.tech/yokefellow/addrbook.json"
```

#### Set up node configuration

```shell
sed -i.bak -e "s/^chain-id *=.*/chain-id = \"yokefellow-testnet-2\"/;" ~/.evmd/config/client.toml
sed -i.bak -e "s/^keyring-backend *=.*/keyring-backend = \"os\"/;" ~/.evmd/config/client.toml
sed -i.bak -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"100000000000yoke\"/;" ~/.evmd/config/app.toml
external_address=$(wget -qO- eth0.me)
sed -i.bak -e "s/^external_address *=.*/external_address = \"$external_address:26656\"/" $HOME/.evmd/config/config.toml
peers="b3760016d48480c8c3193bb78b3dfd8988df9da3@162.220.162.178:27356,818904f9e4108eabbbf58569163aadcaa0e7edd2@88.198.46.55:27356,1d5fe8784b28bd0deb0cccbd884a0cc598cbaf6c@14.233.231.95:26656,f17dbd776a62d2d891eabc07b9c83338cad96449@169.58.28.70:26656,90c3961508a9fc61c760f31ed09123ea3e7bd523@65.109.36.231:26656,2df06adb2747eb282b5f71ee4d38101638145c9b@65.21.135.111:27356,266c6827a6c6e9f70985cd578ac50fa7a66020fa@93.159.130.37:27356,2344cc160e5252ddd2bad13651db912d01dc2975@188.68.36.11:25656,b7286367f9cd40e7b2728a46f4361636611802cf@113.23.72.252:46656,82c07702d8b10c4767a130e2906cdee6914840b8@167.86.99.250:27356,e37f870d406260b94b0d468564566e0afac1a23f@65.108.70.106:26456,663cdf52b0728b4ae4da5aa84d668a778307b29b@46.4.81.116:26656,645afedc741228767b02eb7f7df0503dd006a920@65.108.135.44:27356,f7c9ef88e7dba198aeec636cd9b249fc2c9e3b99@94.72.119.17:26756"
sed -i.bak -e "s/^persistent_peers *=.*/persistent_peers = \"$peers\"/" $HOME/.evmd/config/config.toml
seeds=""
sed -i.bak -e "s/^seeds =.*/seeds = \"$seeds\"/" $HOME/.evmd/config/config.toml
sed -i 's/^filter_peers *=.*/filter_peers = true/' $HOME/.evmd/config/config.toml
sed -i '/^\[mempool\]/,/^\[/ s/^type *=.*/type = "app"/' $HOME/.evmd/config/config.toml
```

#### (OPTIONAL) Set up pruning

```shell
pruning="custom"
pruning_keep_recent="1000"
pruning_interval="100"
sed -i -e "s/^pruning *=.*/pruning = \"$pruning\"/" $HOME/.evmd/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"$pruning_keep_recent\"/" $HOME/.evmd/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"$pruning_interval\"/" $HOME/.evmd/config/app.toml
```

#### (OPTIONAL) Set up indexer

```shell
indexer="null"
sed -i -e "s/^indexer *=.*/indexer = \"$indexer\"/" $HOME/.evmd/config/config.toml
```

#### (OPTIONAL) Enable/Disable Snapshots

```shell
snapshot_interval=1000
sed -i.bak -e "s/^snapshot-interval *=.*/snapshot-interval = \"$snapshot_interval\"/" ~/.evmd/config/app.toml
```

#### Create a service file

```shell
tee /etc/systemd/system/yokefellowd.service > /dev/null <<EOF
[Unit]
Description=yokefellowd
After=network-online.target

[Service]
User=$USER
WorkingDirectory=$HOME
ExecStart=$(which yokefellowd) start --home $HOME/.evmd
Restart=on-failure
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
```

```shell
systemctl daemon-reload
systemctl enable yokefellowd
systemctl restart yokefellowd && journalctl -u yokefellowd -f -o cat
```

{% hint style="info" %}
**If peers do not cling for a long time or you see&#x20;**<mark style="color:blue;">**errors error: wrong Block.Header.AppHash**</mark>**, you need to use State sync or boot from a Snapshot**
{% endhint %}

{% hint style="info" %}
To view useful commands, go to [Useful commands](https://utsa.gitbook.io/services/cosmos-wiki/useful-commands)

To create a validator, go to [Creating / Editing a Validator](https://utsa.gitbook.io/services/cosmos-wiki/creating-editing-a-validator)
{% endhint %}
