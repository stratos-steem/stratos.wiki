Distributes grants over time to n (currently 3) granters which are voted on by the community

## Operations

`become_granter` - Become a granter.

`stop_granter` - Stop being a granter.

`granter_vote` - Vote for the array of granters provided, max 3.

## CLI Commands

`become_granter` - Broadcasts same operation

`stop_granter` - Broadcasts same operation

`granter_vote [granter] ...` - Votes for all granters provided, seperated by spaces.


## API

`/grant-voting/granters` - get all granters

`/grant-voting/@[username]` - get granter votes of user [username].

