# 📬 Updates

## soon

{% hint style="success" %}
### After update you can check prevotes/precommits status
{% endhint %}

#### UPD 🕊 00417a1be97b9a311d9669ae7aa9585b277ee594

**Height: 113000**

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch origin
git checkout 00417a1be97b9a311d9669ae7aa9585b277ee594

make -C gno.land install.gnoland install.gnokey

gnoland version
# gnoland version: HEAD.3436+00417a1be

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```

#### UPD 🕊 e75fef82c02876a4df92ad6e325c5479b9532168

**Height: 162200**

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch origin
git checkout e75fef82c02876a4df92ad6e325c5479b9532168

make -C gno.land install.gnoland install.gnokey

gnoland version
# gnoland version: HEAD.3444+e75fef82c

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```

#### UPD 🕊 v1.7.0

**Height:** **1183200**

<pre class="language-shell"><code class="lang-shell">systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.7.0

<strong>git rev-parse HEAD
</strong>#e4c2e7d9fe0f6f7aeeda54885ca1fe5cea991319

make -C gno.land install.gnoland install.gnokey

gnoland version
# gnoland version: v1.7.0

systemctl restart gnoland &#x26;&#x26; journalctl -u gnoland -f -o cat
</code></pre>

#### UPD 🕊 v1.7.1

**Height:**&#x20;

<pre class="language-shell"><code class="lang-shell">systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.7.1

<strong>git rev-parse HEAD
</strong>#83431a7f0261882541a8a8dcf1643e6f246bbbe5

VERSION=v1.7.1 make -C gno.land install.gnoland install.gnokey

gnoland version
gnokey version
# gnoland version: v1.7.1

systemctl restart gnoland &#x26;&#x26; journalctl -u gnoland -f -o cat
</code></pre>

#### UPD 🕊 v1.8.0

**Height:** **1651500**

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.8.0

git rev-parse HEAD
#fc79041f4cd1a7b3ed4b316dc5ac14162eb78730

VERSION=v1.8.0 make -C gno.land install.gnoland install.gnokey

gnoland version
gnokey version
# gnoland version: v1.8.0

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```

#### UPD 🕊 v1.8.1

**Height:**&#x20;

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.8.1

git rev-parse HEAD
#296f29ac3a70e2110bdc84c0975aa43625b31132

VERSION=v1.8.1 make -C gno.land install.gnoland install.gnokey

gnoland version
gnokey version
# gnoland version: v1.8.1

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```

#### UPD 🕊 v1.9.0

**Height:** **2300800**

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.9.0

git rev-parse HEAD
#fc88fda087bf7cc548bf725bde006feff7643ce9

VERSION=v1.9.0 make -C gno.land install.gnoland install.gnokey

gnoland version
gnokey version
# gnoland version: v1.9.0

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```

#### UPD 🕊 v1.10.0

**Height:** 2546700

```shell
systemctl stop gnoland

cd $HOME/gno
git fetch --all --tags
git checkout v1.10.0

git rev-parse HEAD
#0b32dcfaf72d7bd000599e5d4461e1c4c082ccde

VERSION=v1.10.0 make -C gno.land install.gnoland install.gnokey

gnoland version
gnokey version
# gnoland version: v1.10.0

systemctl restart gnoland && journalctl -u gnoland -f -o cat
```
