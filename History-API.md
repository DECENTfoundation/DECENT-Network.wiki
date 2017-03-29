# History API

* [get_account_history](#get_account_history)
* [get_relative_account_history](#get_relative_account_history)

## get_account_history
Get operations relevant to the specificed account.




**Parameters:**

* **account**: The account whose history should be queried 
* **stop**: ID of the earliest operation to retrieve 
* **limit**: Maximum number of operations to retrieve (must not exceed 100) 
* **start**: ID of the most recent operation to retrieve 

**Returns:**
A list of operations performed by account, ordered from most recent to oldest. 

* * *
## get_relative_account_history

Get operations relevant to the specified account referenced by an event numbering specific to the account. The current number of operations for the account can be found in the account statistics (or use 0 for start).



**Parameters:**

* **account**: The account whose history should be queried 
* **stop**: Sequence number of earliest operation. 0 is default and will query 'limit' number of operations. 
* **limit**: Maximum number of operations to retrieve (must not exceed 100) 
* **start**: Sequence number of the most recent operation to retrieve. 0 is default, which will start querying from the most recent operation. 

**Returns:**
A list of operations performed by account, ordered from most recent to oldest. 

* * *