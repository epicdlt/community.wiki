## Tokens/currency

* Requires a map of address => number
* Ability to transfer tokens: subtract from address A, add to address B
* Ability to mint/burn
* Ability to pause/unpause
* Allowance capabilities (is this really required?)

## Exchanges

Centralized exchanges can do their thing the same way they do now. People deposit tokens into them and hope they can get them back. 

Decentralized DEX contract:

* Sellers put orders into a market at a price, eg: BTC-GO POST /c/ADDRESS/sell market:BTC-GO, amount:100, token:X (these are actually sent from person's account to this contract).
* Buyers can place buy orders into a market at a price. POST /c/ADDRESS/buy
* Each time a seller puts some onto the market, the chain automatically finds buy orders to match and processes the transaction.
* Users can cancel transactions at any time, in which case the order is removed and the amount is sent back to the user (as a new transaction), maybe minus fees. 
* Each market could be it's own branch so each market can run in parallel.
* Fees should be able to be taken by contract provider (reject txes that don't include a proper fee?). Eg: if fee is 0.1% and person is selling 100 X, then the fee needs to be 1 X. Reject otherwise. 

Whether in a dark pool or not, they do the same thing. 

## NFTs

* Owner address to set of token ids
* Token id mapping to owner
* Ability to transfer tokens: change token ID owner, remove token id from owner set, add to new owner set

## Proof of things

* Take hash of any data, submit it to blockchain for timestamp
* No changes I guess? Maybe to keep a history you'd keep uploading new hashes

## DNS / Naming service

* Name -> data
* This could probably just be the namespace thing, /ABC/ -> some data. /ABC/something -> different data
  * data: `{"host": "1.2.3.4"}`
* CNAMES: /ABC/aaa -> `{"cname": "/ABC/bbb"}` 
* That data is changeable by the owner of the namespace.

## Decentralized identity / verifiable credentials

* Same as DNS thing?  Just different data. All based on namespaces
* `/ABC/did1` -> `{"publickeys": [ list of crypto material, just like did spec ]}`

## Supply chain

* Similar to proof of things, keeping a log/history of data
* This could also just be hashes linking to other data stored elsewhere (or as part of the system but they pay extra)

## Contracts calling other contracts

* Decentralized exchange: transfer tokens into another contract, that contract is the new owner I believe and in that contract it can do other stuff, then transfer tokens in the original contract when sold/withdrawn. 
* DeFi lending: deposit like an exchange. They use an Oracle for pricing I believe. Withdraw when ready. Borrow is also another sort of withdraw of the underlying assets. 

So it seems contracts are mostly just like any user, but they have strict rules (code). The logic can probably be fairly complex so may need more than just simple data operations, we may need code it seems.
 