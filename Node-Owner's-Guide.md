# Node Owner's Guide

## How to Run a Node

### 1.
Download the latest release or if you want to run an unstable development testnet version clone the Github repository.

### 2.
Configure environment variables.

Environment variables actually don't *have* to be configured to get a functional mainnet node but you may want to configure them to make the node fit your use.

`STREAM_MODE` - Whether to stream blocks using the latest block or latest irreversible block. The latest block will mean that transactions are processed instantly, while with irreversible blocks transactions are processed about a minute later but have a higher security. Can be either `irreversible` or `latest`, default is `irreversible`.

`RPC_ENDPOINT` - The address of the RPC endpoint to use to get blockchain data. Look at https://developers.steem.io/quickstart/#quickstart-steemd-nodes to see a list of Steemd nodes you can use. Alternatively you could set this to be your own local node. Default is https://api.steemit.com.

`SAVE_STATE_HISTORY` - Whether or not to save the history of the state. If this is `true`, then saves the state in a file called `states/state{blocknum}.json` every 8 hours. Can be `true` or `false`. Default is `false`.

`NETWORK_ID` - The ID of the network to use. Default is 0 which is the mainnet, anything with network ID 2+ are considered testnets. Note that this can also be a string instead of an integer if you wish.

`ACCOUNT` - The account username to use to create transactions in the CLI (without the @ sign). Does not have to be defined if the CLI is not being used.

`KEY` - The private posting key of user `ACCOUNT` to use to create transactions in the CLI. Similar idea to the account, only has to be defined if the CLI is being used.

### 3.

## Tips

* Watch for releases in the Github repository so you will be notified when the code is updated.
