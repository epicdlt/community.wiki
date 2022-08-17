Initial thoughts:

* Per tx fee for writes
* No tx fees for reads

## Cost

Fees should cover the cost of the network. Servers + storage. Look at how much cloud storage costs and how big a transaction is in bytes. 

Maybe cost per byte of storage? Storage on 50 nodes so * 50.

How do you share the fees with all the nodes?

* The node that gets the transaction keeps the fee?
* Fees go into a pool and get shared evenly by all nodes?

## Token to use for payments

If we want it to be based on USD prices, the network token could be a stablecoin itself. Or like chainswap, backed by USDC or something. To buy tokens, they send USDC and get new tokens. 

Or we use an Oracle to update the prices. That might be more annoying though since it would fluctuate all the time. 
