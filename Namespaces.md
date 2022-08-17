TODO: add subspaces, like GitHub's ORG/REPO structure. Then you could have things like "treeder/something" and have much more namespace opportunities. Or art collection could be "collection/piece1". 

This gives smart contracts a nice URL and a new chain/tree. Every contract is a brand new tree that can run in parallel with all other contracts.

For instance, let's take a token for example:

```
/ns/USDC
```

The data structure under a token in current blockchain is:

```
balances = map[address]number (number always a decimal)
```

There can be a roles map too where people can perform different operations. Every contract can have a roles map.

```
roles = map[address]role
```

funcs:

```
/mint only owners roles, add to balances map, add to total supply
/burn, anyone subtract from balances map, only from sender address, subtract from total supply
/transfer, subtract then add, only subtract from sender address
```

For exchange approvals, maybe not required but can we do it? 

approvals map[address] map[address]number

## Data model

Now how would it actually work for state:

Each regular field a column in database, eg: total supply. Or just a json object with all fields stored in kv. eg: /ns/USDC/ could return totalSupply:123, symbol: USDC, etc. That's just a single state object (immutable) on the contract address.

The maps work differently, each key references another state. 

eg: /ns/USDC/balances/ADDRESS is a lookup on the key: /USDC/balances/ADDRESS

There is no actual map object in the contract, you need to know the address.

The address state would show balance and point to latest transaction.

All addresses and things could be indexed by traversing back from most recent ns transaction. This would mean keeping track of the latest NS transaction which could slow things down. That would mean chain instead of a tree for the contract, which may be fine.

NFTs would be similar:

```
tokens = map[string]address - nft id to owner 
```

Mint adds a token to that map.
