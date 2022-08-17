Tokens provide ERC20 like tokens. 

## Create token

POST /ns

```json
{
  "type": "token",
  "name": "BTC",
  "metadata": {
    "full_name": "Bitcoin"
  }
}
```

* type lets epic know what type of namespace this is

## Owner 

* initial owner is the key that it was deployed with
* minting always occurs at the genesis so total supply is always up to date and always accessible
* the owner can mint tokens:

POST /ns/{name}

```json
{
  "aciton": "mint",
  "amount": "100",
  "to": "0x123"
}
```

## Burning

POST /ns/{name}

```json
{
  "action": "burn",
  "amount": "100",
}
```

This would reduce users balance and reduce total supply.

## Transfer

POST /NAMESPACE/BTC/transfer

`transfer`, `mint`, etc are reserved names for the token type.  

```json
{
  "amount": "1",
  "to": "0xABC"
}
```

* amount to transfer
* to is recipient

After a transfer, the state at GET /ns/BTC/a/0xABC will look like this:

```json
{
  "balance": "1",
  "cid": "content hash of the transaction"
}
```

## Traversing data

* Using the cid, anybody can follow transactions back to the token genesis (initial POST above). 
* If you see all the owners transactions, you could get their latest transactions too and follow them back to get the entire history of this token. 
