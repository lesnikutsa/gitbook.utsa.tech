# Worrell

## Links

* **Web**: [https://worrellchain.com/#features](https://worrellchain.com/#features)
* **Discord**:&#x20;
* **Github**: [https://github.com/worrellchain/worrell](https://github.com/worrellchain/worrell)

## **Details**

* **Network Chain ID**: worrell-testnet-2
* **Binary**: worrelld
* **Denom**: uworrell
* **Working directory**: .worrell

## Public services

* **Guide (RU)**: [https://teletype.in/@lesnik13utsa/5gAx-5RmEOD](https://teletype.in/@lesnik13utsa/5gAx-5RmEOD)
* **RPC**:&#x20;
* **API**:&#x20;
* **Explorer UTSA**: [https://explorer.utsa.tech/networks/worrell-testnet](https://explorer.utsa.tech/networks/worrell-testnet)
* **Docs:** [https://explorer.utsa.tech/networks/worrell-testnet](https://explorer.utsa.tech/networks/warrell-testnet)



## Peering

You can use peer **UTSA** for fast connection or state sync

```shell
peers=""
sed -i.bak -e "s/^persistent_peers *=.*/persistent_peers = \"$peers\"/" $HOME/.worrell/config/config.toml
```

The address book is updated once an hour. You can use it for quick launch

```shell
#wget -O $HOME/.worrell/config/addrbook.json "https://share103.utsa.tech/worrell/addrbook.json"
```

