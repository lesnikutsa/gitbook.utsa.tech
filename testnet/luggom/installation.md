# 💻 Installation

## Server preparation

```shell
apt update && apt upgrade -y
```

```shell
apt install curl iptables build-essential git wget jq make gcc nano tmux htop nvme-cli pkg-config libssl-dev libleveldb-dev tar clang bsdmainutils ncdu unzip libleveldb-dev -y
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
ver="1.23.12"
wget "https://golang.org/dl/go$ver.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$ver.linux-amd64.tar.gz"
rm "go$ver.linux-amd64.tar.gz"
echo "export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
go version
```

## Node installation

```shell
git clone https://github.com/Luggom/Luggom_testnet0A.git $HOME/Luggom
cd $HOME/Luggom

wget https://github.com/Luggom/Luggom_testnet0A/releases/download/testnet0a-final-1/luggomd-0a-r5.tar.gz
tar -xzf luggomd-0a-r5.tar.gz luggomd
sha256sum luggomd
# f31c6fbad782edba1ba8cdedc3cc22061ad2beba275978bf81f300ac9a241c14

chmod +x luggomd
mv luggomd $HOME/go/bin/

luggomd version --long
```

#### We initialize the node to create the necessary configuration files

```shell
luggomd init UTSA_guide --chain-id luggom-testnet0a
```

#### Download Genesis

```shell
wget -O $HOME/.luggom/config/genesis.json "https://github.com/Luggom/Luggom_testnet0A/releases/download/testnet0a-final-1/genesis.json"

sha256sum ~/.luggom/config/genesis.json
#ac71cf7ed0e13ca362ebf1d63d4dcbc3e70a6b93ae39d5bb01e05a86bbe5c64b
```

#### At this stage, we can download the address book

<pre class="language-shell"><code class="lang-shell"><strong>#wget -O $HOME/.luggom/config/addrbook.json "https://share103.utsa.tech/luggom/addrbook.json"
</strong></code></pre>

#### Set up node configuration

```shell
sed -i.bak -e "s/^chain-id *=.*/chain-id = \"luggom-testnet0a\"/;" ~/.luggom/config/client.toml
sed -i.bak -e "s/^keyring-backend *=.*/keyring-backend = \"os\"/;" ~/.luggom/config/client.toml
sed -i.bak -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"1uluggom\"/;" ~/.luggom/config/app.toml
external_address=$(wget -qO- eth0.me)
sed -i.bak -e "s/^external_address *=.*/external_address = \"$external_address:26656\"/" $HOME/.luggom/config/config.toml
peers="1530baa7b3a07e0cab8dc81c9c08fccc51a47471@62.146.183.122:26656,fe916a088ca2a5dc8193a73362545e915a471c55@192.168.2.244:26656,59078bfe531e91a286c533becccd7c64331a4ea6@65.108.229.19:26656,9fc59941ca96128890d7daf4b3c6d1275fa10d02@95.216.102.253:26656,5cb0e89a7478a8ac20c02dec1351b3ba5a455581@65.108.70.106:26606,6fc6df16aec87e4bc61c26caa96893f2b2125189@95.217.43.94:23656"
sed -i.bak -e "s/^persistent_peers *=.*/persistent_peers = \"$peers\"/" $HOME/.luggom/config/config.toml
seeds=""
sed -i.bak -e "s/^seeds =.*/seeds = \"$seeds\"/" $HOME/.luggom/config/config.toml
sed -i -e "s/^filter_peers *=.*/filter_peers = \"true\"/" $HOME/.luggom/config/config.toml
```

#### (OPTIONAL) Set up pruning

```shell
pruning="custom"
pruning_keep_recent="1000"
pruning_interval="100"
sed -i -e "s/^pruning *=.*/pruning = \"$pruning\"/" $HOME/.luggom/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"$pruning_keep_recent\"/" $HOME/.luggom/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"$pruning_interval\"/" $HOME/.luggom/config/app.toml
```

#### (OPTIONAL) Set up indexer

```shell
indexer="null"
sed -i -e "s/^indexer *=.*/indexer = \"$indexer\"/" $HOME/.luggom/config/config.toml
```

#### (OPTIONAL) Enable/Disable Snapshots

```shell
snapshot_interval=1000
sed -i.bak -e "s/^snapshot-interval *=.*/snapshot-interval = \"$snapshot_interval\"/" ~/.luggom/config/app.toml
```

#### Create a service file

```shell
tee /etc/systemd/system/luggomd.service > /dev/null <<EOF
[Unit]
Description=luggomd
After=network-online.target

[Service]
User=$USER
ExecStart=$(which luggomd) start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
```

```shell
systemctl daemon-reload
systemctl enable luggomd
systemctl restart luggomd && journalctl -u luggomd -f -o cat
```

{% hint style="info" %}
**If peers do not cling for a long time or you see&#x20;**<mark style="color:blue;">**errors error: wrong Block.Header.AppHash**</mark>**, you need to use State sync or boot from a Snapshot**
{% endhint %}

{% hint style="info" %}
To view useful commands, go to [Useful commands](https://utsa.gitbook.io/services/cosmos-wiki/useful-commands)

To create a validator, go to [Creating / Editing a Validator](https://utsa.gitbook.io/services/cosmos-wiki/creating-editing-a-validator)
{% endhint %}
