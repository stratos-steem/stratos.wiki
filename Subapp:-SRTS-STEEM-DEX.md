This subapp allows users to exchange SRTS for STEEM through a half-DEX. There are no buy orders, only sell orders that can be filled by other users (buying). Each user has an array of sell orders; sell orders are identified by their seller username and id.

## Operations

`dex_sell_order` - Create a sell order for [stratos] mSRTS and [steem] mSteem

`dex_cancel_sell` - Cancel your sell order of id [id]. 

`transfer` - Fill a sell order of user [to]. Transfer must be in the form `!stratos_[insert network id here]_dex_buy [id]` where [id] is the id of the order to fill.

## CLI Commands

`dex` - Print out open sell orders in DEX in a human readable fashion. For computer-readable see API.

`dex_sell_order [stratos] [steem]` - Create a sell order for [stratos] mSRTS and [steem] mSTEEM.

`dex_cancel_sell [id]` - Cancel your sell order of id [id]

## API

`/dex/orders` - Gets a dictionary of arrays of open sell orders by user.