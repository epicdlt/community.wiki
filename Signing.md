# Signing, JWS, server wrapping

A user transaction can just be the action with the signature in a JWS, eg, a transfer:

```jsonc
{
  "namespace": "BTC",
  "action": "transfer",
  "args": {
    "to": "0xABC",
    "amount": "1",
  },
  "iat": 1234, // timestamp https://tools.ietf.org/html/rfc7519#section-4.1
}
```

That would be signed by the sender and sent in either in a "jws" field containing the entire JWS, or detached with the above body and the header and signature using [JWS detached](https://medium.com/swlh/json-web-signature-jws-and-jws-detached-for-a-five-year-old-88729b7b1a68). 

## Multi-sig wallets

A user may setup a multi-sig wallet with a set of public keys and requires x/n signatures. A signed transaction is simply a JWS with multiple signatures, unlike Ethereum where each person has to submit it on chain, this can be done offline and submitted as a single transaction. 

## The server receives it and...

After validating it's OK, the server would add required fields such as the previous transaction ID.

The server then wraps the senders JWS in another JWS signed by the server. The payload would be:

```json
{
  "from": "0xSENDER_ADDRESS",
  "tx": {SENDER_JWS},
  "previous_tx": "CID",
}
```

This wrapped transaction is hashed and this hash is the official transaction ID going forward. This ID is then set as the "latest" transaction for the user's address. This address -> latest ID mapping is all that is needed for consensus.

## Adding the tx to the recipients chain

We've already added the transaction to the senders chain, but we do not have this added to the recipients chain.

We can make a couple of assumptions for the use cases we have so far:

* the recipient is always an addition, never a subtraction, so we do not need to check balances or anything to ensure the tx can happen.

Requirements:

* this needs to be atomic with adding to the senders chain

TODO: do we wrap it again with the recipients previous_tx ID and update the recipients "latest" transaction. 
