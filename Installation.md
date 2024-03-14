In this section, we will go through the installation process of Centralized Relay.

## Prerequisites

1. **Go Language**: [optional] Version 1.21.0 or higher. Make sure to have Go properly installed and configured on your system.
  For detailed installation instructions, please visit the [Go Installation Guide](https://go.dev/doc/install).
2. **GNU Make**: This is an essential build automation tool used to compile and build the project from source files.

3. **Docker**: This is an essential containerization tool used to run e2e tests.
  To install Docker on your system, refer to the [Docker Official Website](https://www.docker.com/).

  For information about the e2e tests, refer to the [e2e tests](<https://github.com/icon-project/centralized-relay/tree/main/test>) section.

4. **GIT**: This is an essential version control tool used to clone the project from the repository.
  To install GIT on your system, refer to the [GIT Official Website](https://git-scm.com/).

5. **wget**: This is an essential tool used to download the binaries from the release.
  To install wget on your system, refer to the [wget Official Website](https://www.gnu.org/software/wget/).

6. **tar**: This is an essential tool used to extract the project from the tarball.
  To install tar on your system, refer to the [tar Official Website](https://www.gnu.org/software/tar/).

7. **aws-cli**: This is an essential tool used to configure the AWS KMS with relayer.
  To install aws-cli on your system, refer to the [aws-cli Official Website](https://aws.amazon.com/cli/).

8. **Contracts**: Relayer uses xcall and bridge connection contracts with xcall.
   Resources for the deploying contracts can be found [Resource](Resources)

## Installation

1. Prepare the environment

| CPU | RAM | Storage |
| --- | --- | ------- |
| 2 vCPUs | 4 GB | * GB |

**Note:** The above configuration is recommended for the production environment.

Relay has been tested on the following operating systems:

- Ubuntu 22.04 and later
- MacOS 16.0 and later
- Amazon Linux 2
- Arch Linux

For installation you can either clone the repo and install or download the binaries:

1. Build the project from source.

    ```shell
    git clone https://github.com/icon-project/centralized-relay.git
    cd centralized-relay
    make install
    ```

    **Note**: The above command will build the project and install the binary in the `$GOPATH/bin` directory.

    Add the go binary path to the system environment variable.

    ```shell
    export PATH=$PATH:$GOPATH/bin
    ```

    Make it permanent by adding the above command to the `.bashrc` file.

    ```zsh
    echo "export PATH=$PATH:$GOPATH/bin" >> ~/.bashrc ## for bash
    echo "export PATH=$PATH:$GOPATH/bin" >> ~/.zshrc ## for zsh
    ```

    Verify the installation and explore all the commands, sub commands and their usages.

    ```shell
    centralized-relay --version
    ```

2. Download binaries from [releases page](<https://github.com/icon-project/centralized-relay/tags>).

    ```shell
    ## for version v0.0.1-alpha4

    wget https://github.com/icon-project/centralized-relay/releases/download/v0.0.1-alpha4/centralised-relay_0.0.1-alpha4_linux_amd64.tar.gz
    tar -xvf centralized-relay_0.0.1-alpha4_linux_amd64.tar.gz
    ```

    Verify the installation and explore all the commands, sub commands and their usages.

    ```shell
    ./centralized-relay --version
    ```

## Configuration

1. Move binaries to `/usr/local/bin` directory.

    ```shell
    sudo mv centralized-relay /usr/local/bin/crly ## rename centralized-relay binary to something shorter
    ```

2. Create systemd configuration

      ```shell
      sudo nano /etc/systemd/system/centralized-relay.service
      ```

      ```shell
      [Unit]
      Description=Centralized Relay
      After=network.target

      [Service]
      Type=simple
      Environment=AWS_REGION=us-east-1
      User=ec2-user # change the user you want to run using
      ExecStart=/usr/local/bin/centralized-relay start
      Restart=on-failure

      [Install]
      WantedBy=multi-user.target
      ```

3. Create configuration file

    ```shell
    centralized-relay config init
    ```

4. Add chains to configuration file

    ```shell
    centralized-relay chains add --file <chain-config-file-path>
    ```

    Example chains config file should look like this:

    ICON:

    ```json
    {
      "type": "icon",
      "value": {
        "rpc-url": "https://lisbon.net.solidwallet.io/api/v3/",
        "keystore": "",
        "start-height": 0,
        "contract-address":"cxb2b31a5252bfcc9be29441c626b8b918d578a58b",
        "network-id":3,
        "nid": "0x2.icon" // this nid value should configured as same as on the contracts
      }
    }
    ```

    EVM:

    ```json
    {
    "type": "evm",
    "value": {
        "rpc-url":"https://rpc-mumbai.maticvigil.com",
        "verifier-rpc-url":"",
        "start-height": 0,
        "keystore": "",
        "password": "secret",
        "gas-price":10056,
        "gas-limit": 200000,
        "contract-address": "0x2500986cCD5e804B206925780e66628e88fE49f3",
        "concurrency": 3,
        "nid": "0x13881.mumbai"
      }
    }
    ```

5. Verify the configuration

    ```shell
    centralized-relay chains list
    ```

6. Configure key store

More information about configuring keystore is here: [Keystore](Keystore)

7. Configure the relay to run as a service

    ```shell
    sudo systemctl daemon-reload
    ```

    ```
    sudo systemctl --now enable centralized-relay
    ```
