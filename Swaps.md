The ability to swap from one token to another.

Submit a `swap` transaction to another token for a specific price. 

POST ??? /NAMESPACE/swap

```jsonc
{
  "amount": 1,
  "to": "/NAMESPACE/{other_token}",
  "limit": 100, // of the other token. or perhaps the rate, like if this were USDC to GO, this would be 100 per amount
}
```
