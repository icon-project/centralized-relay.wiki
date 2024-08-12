Given that all the contracts are deployed, follow the instructions below in sequence:
1. Add the configuration file.
2. Import the keystore.
3. Finally, start the relayer.

## Chain Configuration

A sample configuration for SUI can be found [https://github.com/icon-project/centralized-relay/blob/feature/sui-integration/example/configs/sui.json here]. Some important points to consider in the configuration are as follows:

1. In the `xcall-package-ids` field, if the xcall package has been upgraded, you will also need to include the old package ID in this list. The order of package IDs should be in descending order, from the latest to the oldest.
2. Dapp configuration is needed only for the relayer that also functions as an executor. For a relayer that is not intended to act as an executor, the configuration for `dapp-package-id` and `dapp-modules` is not required.
3. The `start-tx-digest` is the digest from which the relayer starts querying for events. If you need to start the relayer from a specific tx-digest, this field is useful. However, if you want the relayer to start querying events from the last saved tx-digest in the database, this field must be left empty.
4. The `address` field represents the relayer's wallet address. This address needs to be set as an admin in the connection module of the SUI xcall package.

The configuration for SUI can either be added manually by editing the config file directly or by using the following command:
* `centralized-relay chains add --file <path_to_config_file.json> <chain_name>`

## Keystore Setup
You need to import a relayer keystore from the SUI wallet private key. This can be done using the following command:
* `centralized-relay keystore import --chain <nid> --keystore <path_to_sui_private_key_file> --password <password>`. The list of private keys for SUI can be found in this path: `~/.sui/sui_config/sui.keystore` on the machine where SUI is installed. The relayer uses only the first private key when importing, so it is necessary to place the private key you intend to import at the first index in the `sui.keystore` file. The `password` is not required for the SUI keystore, so the password can be left empty, but the flag is still required.
