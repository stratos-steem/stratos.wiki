# Node Owner's Guide

## How to Run a Node

### 1.
Download the latest release or if you want to run an unstable development testnet version clone the Github repository, then do `npm install` inside the folder.

### 2.
Configure environment variables.

Environment variables actually don't *have* to be configured to get a functional mainnet node but you may want to configure them to make the node fit your use.

`STREAM_MODE` - Whether to stream blocks using the latest block or latest irreversible block. The latest block will mean that transactions are processed instantly, while with irreversible blocks transactions are processed about a minute later but have a higher security. Can be either `irreversible` or `latest`, default is `irreversible`.

`RPC_ENDPOINT` - The address of the RPC endpoint to use to get blockchain data. Look at https://developers.steem.io/quickstart/#quickstart-steemd-nodes to see a list of Steemd nodes you can use. Alternatively you could set this to be your own local node. Default is https://api.steemit.com.

`NETWORK_ID` - The ID of the network to use. Default is 0 which is the mainnet, anything with network ID 2+ are considered testnets. Note that this can also be a string instead of an integer if you wish.

`ACCOUNT` - The account username to use to create transactions in the CLI (without the @ sign). Does not have to be defined if the CLI is not being used.

`KEY` - The private posting key of user `ACCOUNT` to use to create transactions in the CLI. Similar idea to the account, only has to be defined if the CLI is being used.

`PORT` - The port to bind the REST API to.

`NOSYNC` - If this is `true` then the node will not attempt to sync with the rest of the network and ignore all transactions it missed. This is perfect if you are not trying to make consensus and are in a testing environment where you want to get the node set up quick. But DO NOT use this on the mainnet or for anything other than testing.

`DB_HOST` - The host name of the database if using PostgreSQL (if using local database, do not set this).

`DB_USER` - The username of the login for the database if using PostgreSQL (if using local database, do not set this).

`DB_PASS` - The password of the login for the database if using PostgreSQL (if using local database, do not set this).

`DB_NAME` - The name of the database if using PostgreSQL (if using local database, do not set this).

`LOG_QUERIES` - If set to true, will log all queries sent to the database. Good for debugging.

### 3.

Set up state file. You have two choices here: either replay the entire history of the Stratos DApp for security or receive a recent state file from one of the [Public Nodes](https://github.com/stratos-steem/stratos/wiki/Public-Nodes). If you want to replay the history, skip this step, but if you want to start at the current state then go to /state on one of the Public Nodes on the network ID you will be running your node using or get that state from someone on the discord, etc. Copy that state into a file state.json in the stratos-steem directory (which contains package.json). 

### 4.

Run `npm start`. Running `npm start` will start the node and REST API.

## Updating

When a new release is created, you will usually have a few days before the version update occurs. Use those days to download the new release (preserving the current state file) and restart your node. Then it will update automatically once it reaches a certain block.

## Tips

* Watch for releases in the Github repository so you will be notified when the node is updated.
