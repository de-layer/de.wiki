# Introduction

This guide will explain how to install and run the De Layer execution client on the Daozang testnet.

**This guide is tested on Linux Ubuntu 22.04, but it should work on other distributions.** Windows support is not currently planned. If you want to run the node, consider [installing WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

# Dependencies

As with [go-ethereum](https://github.com/ethereum/go-ethereum), building the De Layer execution client requires go v1.21 or later and a C compiler.

You can install those by running:

```bash
sudo apt update
sudo apt install build-essential git-core wget
wget https://go.dev/dl/go1.21.9.linux-amd64.tar.gz
rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.21.9.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```

Now, you are all set to build and install the node software.

# Building the execution client

First, clone the repository:

```bash
git clone https://github.com/de-layer/de.git
```

Then, build the node:

```bash
cd de
make geth
```

If the build process finishes successfully, the binary will be available in `./build/bin/geth`.

# Running

You should now be ready to run the node. You will need to create a datadir - a separate directory where all blockchain information will be stored. Then, you will be able to launch the node and wait for it to download all chain data.

To connect your node to the network, run:

```bash
mkdir chain-data
./build/bin/geth --datadir chain-data --daozang
```

Once you see:

```
INFO [04-25|02:11:19.321] Block synchronisation started
```

in the terminal, that means your node is ready to sync up to the chain. At this point, your node will be fully synchronised once it reaches the latest block - you can check the current block number using the [Daozang Explorer](https://daozang-explorer.delayer.network/) - look at the Latest Blocks window.

# Considerations

Make sure that the computer where you will be running the node has post 30303 open and accessible from the Internet. This will ensure that your node contributes to the chain and will allow us to check your activity for the mainnet airdrop.