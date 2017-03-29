# Network broadcast API

* [broadcast_transaction](#broadcast_transaction)
* [broadcast_transaction_with_callback](#broadcast_transaction_with_callback)
* [on_applied_block](#on_applied_block)

## broadcast_transaction
Broadcast a transaction to the network.
The transaction will be checked for validity in the local database prior to broadcasting. If it fails to apply locally, an error will be thrown and the transaction will not be broadcast.



**Parameters:**

* **trx**: The transaction to broadcast

**Returns:**


* * *
## broadcast_transaction_with_callback
This version of broadcast transaction registers a callback method that will be called when the transaction is included into a block. The callback method includes the transaction id, block number, and transaction number in the block.




**Parameters:**

* **cb**: Callback function 
* **trx**: 

**Returns:**


* * *
## on_applied_block
Not reflected, thus not accessible to API clients.
This function is registered to receive the applied_block signal from the chain database when a block is received. It then dispatches callbacks to clients who have requested to be notified when a particular txid is included in a block.



**Parameters:**

* **b**: The signed block 

**Returns:**


* * *
