## Genesis

* There is one genesis transaction that all transactions lead back to. This transaction also issues the initial EPIC tokens that are required for transaction fees.
* The genesis is also the origin of the `epic` [namespace](namespaces).

## Metadata

There are two things that require metadata:

* Namespaces - these are all the separate chains representing different tokens. The metadata would include the type (eg: fungible tokens), any admin users that have special roles such as being able to mint, etc. See [namespaces](namespaces)
* Users - these are for each user/company/organization. This would contain public keys (addresses) and other information. See [identity](identity)

## Namespace Chains

* Each user has a separate chain in each namespace. This allows for massive parallelization and an easy way to shard data on both the namespace level and the user level within each shard.
* Each chain is a linked list of transactions.

## Transactions

```jsonc
{
    "transaction": {
        // todo
        "amount": "1.23",
        "from": "fromuser",
        "to": "touser",
        "memo": "note about transaction", // this can be used for many things, but easy example is an invoice number to apply this to an invoice or an account number to credit a crypto exchange account for instance   
    }
}
```

