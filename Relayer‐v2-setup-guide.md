Setup guide for using relayer v2

## Details:

Please follow the instruction below for using cluster relayer v2.

- [ ]  Install relayer
- [ ]  Generate cluster key
- [ ]  Update aggregation and connection config


### Install relayer

Docker [setup guide](https://github.com/icon-project/relayer-docker?tab=readme-ov-file#installation-and-usage)

Install the [crly](https://github.com/icon-project/relayer-docker?tab=readme-ov-file#managing-the-services) utility script using this guide.

### Generate cluster key

Execute the following script to generate cluster key.


```bash
## generate and encrypt cluster key
./crly keystore gen-cluster-key

## get cluster key
./crly keystore get-cluster-key
```

### Add aggregation/connection contract addresses

Add new config option `aggregation` contract address on the icon chain and update the connection contract address.

Example: 

```yaml
icon:
    type: icon
    value:
      rpc-url: https://ctz.so...
      start-height: 0
      address: hxaf688a477c64bcef43f3f89392e8f5ded719f5f7 
      contracts:
        aggregation: cxb2f67b60ef68f8f239d247e1f23412c0685d4b9b
        ^^^
        connection: cxdbfb9d63e84e6ad6ab301a2f2ef6b6e6e9227cbe
      finality-block: 0
      nid: 0x1.icon
      decimals: 18
      disabled: false
      cluster-mode: true
      step-min: 0
      step-limit: 5000000
      step-adjustment: 50
```

For non-icon chains:

```yaml
avax:
    type: evm
    value:
      rpc-url: https://...
      start-height: 0
      address:  ## not required for follower/signer
      contracts:
        connection: cxdbfb9d63e84e6ad6ab301a2f2ef6b6e6e9227cbe
      finality-block: 0
      nid: 0x1.icon
      decimals: 18
      disabled: true  ### for follower mode
                ^^^
      cluster-mode: true
      step-min: 0
      step-limit: 5000000
      step-adjustment: 50
```

After config modification restart the relayer and verify the connection.

`./crly restart relayer`
