# How to Make a SubApp for Stratos 

## The Idea

First create an issue on the Github repository containing an idea for a subapp for Stratos (also create a post on Steem in the #stratos-grant tag if you want to receive payment for the idea in SRTS once the mainnet is launched). This can start as nothing but a simple idea, but over time we can keep discussing it to the point that we have a layout of each operation and it's function. Then you or someone else can start working on it as a subapp.

## Development

Development requires a few prerequisites: an understanding of nodejs, Steem, and [steem-state](https://github.com/nicholas-2/steem-state).

You'll need to come up with an name for the subapp, something like token or dex to use as the module name in the codebase. Then you can create a folder in src/apps with that name. index.js is where the actual app will be. A template index.js would be

```
const matcher = require('match-schema');
const schemas = require('./schemas');

function app(processor, getState, setState, prefix) {
  return processor
}

function cli(input, getState) {
}

function api(app, getState) {
  return app
}

module.exports = {
  app: app,
  cli: cli,
  api: api
}
```

The subapp index.js exposes 3 functions for the main parts of the app: the DApp itself, the command line interface, and the REST API setup. You will also notice that it requires `match-schema` and a `schemas.js` file. These are simply an easier way to check whether a transaction is valid. If these aren't used you can sometimes end up with huge if statements like this one (this is just for a token!):

`if(json.to && typeof json.to === 'string' && typeof json.amount === 'number' && (json.amount | 0) === json.amount && json.amount >= 0 && state.balances[from] && state.balances[from] >= json.amount) {`

The `match-schema` package is easy to learn, just look at https://github.com/nicholas-2/match-schema.

Look in the token app for examples of all of these functions as well as the match-schema package in action in a basic subapp. Also join the [discord](https://discord.gg/HBGZw8d). You'll see in the token and DEX that all CLI commands, API addresses, and operation ids are prefixed with the subapp id; this is useful for organization and clarity.


## Testing

Development should be accompanied by testing of the project through Mocha and Chai in the /tests/ folder. We have designed a basic steem-state dummy to be used for testing that allows testers to trigger 'transactions' in the app and get the results. You can read the token tests to see how it works, and again I highly recommend that you join the [discord](https://discord.gg/HBGZw8d).

## Pull Request

Create a pull request of your work linking to the issue where it was decided to develop further. Create a post on Steem with the #stratos-grant to accompany the pull request and you can receive payment in SRTS once the mainnet is launched.
