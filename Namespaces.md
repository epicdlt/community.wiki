TODO: add subspaces, like GitHub's ORG/REPO structure. Then you could have things like "treeder/something" and have much more namespace opportunities. Or art collection could be "collection/piece1". 

This gives smart contracts a nice URL and a new chain/tree. Every contract is a brand new tree that can run in parallel with all other contracts.

## Fungible Token Example

For instance, let's take a token for example:

```
/ns/USDC
```

The data structure under an ERC20 token is:

```
balances = map[address]number (number always a decimal)
```

There can be a roles map too where people can perform different operations. Every contract can have a roles map.

```
roles = map[address]role
```

Functions:

```
/mint only owners roles, add to balances map, add to total supply
/burn, anyone subtract from balances map, only from sender address, subtract from total supply
/transfer, subtract then add, only subtract from sender address
```

## Data model

```jsonc
{
    "namespace": {
        "name": "btc",
        "totalSupply": "21000000",
        "roles": {"admin": ["user": "@coolguy"]}, // OR flipped like:
        "users": [{"user": "@coolguy", role:"admin"}] // todo: decide on one or the other 
    }
}
```

NFTs would be similar:

```
tokens = map[string]address - nft id to owner 
```

Mint adds a token to that map.
