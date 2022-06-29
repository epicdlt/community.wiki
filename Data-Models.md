Objects:

* Transaction
    * Contains information about a single transaction
* Account
    * Contains metadata about a particular account, such as the human friendly name, who can sign, etc.
* Server Transaction
    * Server takes the incoming transaction, adds some extra data such as the previous transaction ID (ie: the chain) then signs it

### Transaction

```go
type Transaction struct {
	// Inputs:
	From   string          `json:"from"`
	To     string          `json:"to"`
	Amount decimal.Decimal `json:"amount"`
	// Fee in EPIC. A transaction must include a fee. It can be in a wrapped transaction.
	Fee decimal.Decimal `json:"fee"`
	
        // StateID is a CID to the state data at the time of this transaction
	StateID string `json:"stateID"`

        // PreviousID is the previous transaction ID in the chain
	PreviousID string `json:"previousID"`
}
```

