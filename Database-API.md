# Database API

* [cancel_all_subscriptions](#cancel_all_subscriptions)
* [get_24_volume](#get_24_volume)
* [get_account_balances](#get_account_balances)
* [get_account_by_name](#get_account_by_name)
* [get_account_count](#get_account_count)
* [get_account_references](#get_account_references)
* [get_accounts](#get_accounts)
* [get_assets](#get_assets)
* [get_block](#get_block)
* [get_block_header](#get_block_header)
* [get_buying_by_consumer_URI](#get_buying_by_consumer_URI)
* [get_buying_history_objects_by_consumer](#get_buying_history_objects_by_consumer)
* [get_buying_objects_by_consumer](#get_buying_objects_by_consumer)
* [get_chain_id](#get_chain_id)
* [get_chain_properties](#get_chain_properties)
* [get_config](#get_config)
* [get_content](#get_content)
* [get_content_ratings](#get_content_ratings)
* [get_dynamic_global_properties](#get_dynamic_global_properties)
* [get_full_accounts](#get_full_accounts)
* [get_global_properties](#get_global_properties)
* [get_key_references](#get_key_references)
* [get_limit_orders](#get_limit_orders)
* [get_named_account_balances](#get_named_account_balances)
* [get_objects](#get_objects)
* [get_open_buyings](#get_open_buyings)
* [get_open_buyings_by_URI](#get_open_buyings_by_URI)
* [get_open_buyings_by_consumer](#get_open_buyings_by_consumer)
* [get_order_book](#get_order_book)
* [get_order_book](#get_order_book)
* [get_potential_signatures](#get_potential_signatures)
* [get_proposed_transactions](#get_proposed_transactions)
* [get_rating_by_consumer_URI](#get_rating_by_consumer_URI)
* [get_real_supply](#get_real_supply)
* [get_recent_transaction_by_id](#get_recent_transaction_by_id)
* [get_required_fees](#get_required_fees)
* [get_required_signatures](#get_required_signatures)
* [get_seeder](#get_seeder)
* [get_ticker](#get_ticker)
* [get_trade_history](#get_trade_history)
* [get_transaction](#get_transaction)
* [get_transaction_hex](#get_transaction_hex)
* [get_vesting_balances](#get_vesting_balances)
* [get_witness_by_account](#get_witness_by_account)
* [get_witness_count](#get_witness_count)
* [get_witnesses](#get_witnesses)
* [list_assets](#list_assets)
* [list_content](#list_content)
* [list_content_by_author](#list_content_by_author)
* [list_content_by_bought](#list_content_by_bought)
* [list_publishers_by_price](#list_publishers_by_price)
* [list_seeders_by_upload](#list_seeders_by_upload)
* [lookup_account_names](#lookup_account_names)
* [lookup_accounts](#lookup_accounts)
* [lookup_asset_symbols](#lookup_asset_symbols)
* [lookup_vote_ids](#lookup_vote_ids)
* [lookup_witness_accounts](#lookup_witness_accounts)
* [search_accounts](#search_accounts)
* [search_content](#search_content)
* [search_user_content](#search_user_content)
* [set_block_applied_callback](#set_block_applied_callback)
* [set_pending_transaction_callback](#set_pending_transaction_callback)
* [set_subscribe_callback](#set_subscribe_callback)
* [subscribe_to_market](#subscribe_to_market)
* [unsubscribe_from_market](#unsubscribe_from_market)
* [validate_transaction](#validate_transaction)
* [verify_account_authority](#verify_account_authority)
* [verify_authority](#verify_authority)

## cancel_all_subscriptions
Stop receiving any notifications

This unsubscribes from all subscribed markets and objects.





**Returns:**


* * *
## get_24_volume
Returns the 24 hour volume for the market assetA:assetB.




**Parameters:**

* **base**: String name of the first asset 
* **quote**: String name of the second asset 

**Returns:**
The market volume over the past 24 hours 

* * *
## get_account_balances
Get an account's balances in various assets.




**Parameters:**

* **id**: ID of the account to get balances for 
* **assets**: IDs of the assets to get balances of; if empty, get all assets account has a balance in 

**Returns:**
Balances of the account 

* * *
## get_account_by_name
Get an account by name.




**Parameters:**

* **name**: Name of the account to retrieve 

**Returns:**
The account_object corresponding to the provided name, or null if no matching content was found 

* * *
## get_account_count
Get the total number of accounts registered with the blockchain.





**Returns:**


* * *
## get_account_references
Get all accounts that refer to the account id in their owner or active authorities.




**Parameters:**

* **account_id**: 

**Returns:**
List of account IDs 

* * *
## get_accounts
Get a list of accounts by ID.
This function has semantics identical to [get_objects](#get_objects)



**Parameters:**

* **account_ids**: IDs of the accounts to retrieve 

**Returns:**
The accounts corresponding to the provided IDs

* * *
## get_assets
Get a list of assets by ID.
This function has semantics identical to [get_objects](#get_objects)



**Parameters:**

* **asset_ids**: IDs of the assets to retrieve 

**Returns:**
The assets corresponding to the provided IDs

* * *
## get_block
Retrieve a full, signed block.




**Parameters:**

* **block_num**: Height of the block to be returned 

**Returns:**
the referenced block, or null if no matching block was found 

* * *
## get_block_header
Retrieve a block header.




**Parameters:**

* **block_num**: Height of the block whose header should be returned 

**Returns:**
header of the referenced block, or null if no matching block was found 

* * *
## get_buying_by_consumer_URI
Get buying (open or history) by consumer and URI.




**Parameters:**

* **consumer**: Consumer of the buying to retrieve 
* **URI**: URI of the buying to retrieve 

**Returns:**
Buying object corresponding to the provided consumer and URI 

* * *
## get_buying_history_objects_by_consumer
Get history buying objects by consumer.




**Parameters:**

* **consumer**: Consumer of the history buyings to retrieve 

**Returns:**
History buying objects corresponding to the provided consumer 

* * *
## get_buying_objects_by_consumer
Get buying objects (open or history) by consumer.




**Parameters:**

* **consumer**: Consumer of the buyings to retrieve 

**Returns:**
Buying objects corresponding to the provided consumer 

* * *
## get_chain_id
Get the chain ID.





**Returns:**


* * *
## get_chain_properties
Retrieve the chain_property_object associated with the chain.





**Returns:**


* * *
## get_config
Retrieve compile-time constants.





**Returns:**


* * *
## get_content
Get a content by URI.




**Parameters:**

* **URI**: URI of the content to retrieve 

**Returns:**
The content corresponding to the provided URI, or null if no matching content was found 

* * *
## get_content_ratings
Get a list of content ratings corresponding to the provided URI.




**Parameters:**

* **URI**: URI of the content ratings to retrieve 

**Returns:**
The ratings of the content 

* * *
## get_dynamic_global_properties
Retrieve the current dynamic_global_property_object.





**Returns:**


* * *
## get_full_accounts
Fetch all objects relevant to the specified accounts and subscribe to updates.
This function fetches all relevant objects for the given accounts, and subscribes to updates to the given accounts. If any of the strings in names_or_ids cannot be tied to an account, that input will be ignored. All other accounts will be retrieved and subscribed.



**Parameters:**

* **subscribe**: true to subscribe to updates 
* **names_or_ids**: Each item must be the name or ID of an account to retrieve 

**Returns:**
Map of string from names_or_ids to the corresponding account

* * *
## get_global_properties
Retrieve the current global_property_object.





**Returns:**


* * *
## get_key_references
Get all accounts that refer to the key in their owner or active authorities.




**Parameters:**

* **key**: List of public keys 

**Returns:**
List of lists of account IDs. One list of account IDs per public key 

* * *
## get_limit_orders
Get limit orders in a given market.




**Parameters:**

* **base**: ID of asset being sold 
* **quote**: ID of asset being purchased 
* **limit**: Maximum number of orders to retrieve 

**Returns:**
The limit orders, ordered from least price to greatest 

* * *
## get_named_account_balances
Semantically equivalent to [get_account_balances](#get_account_balances), but takes a name instead of an ID.




**Parameters:**

* **name**: of the account to get balances for  IDs of the assets to get balances of; if empty, get all assets account has a balance in 

**Returns:**


* * *
## get_objects
Get the objects corresponding to the provided IDs.
If any of the provided IDs does not map to an object, a null variant is returned in its position.



**Parameters:**

* **ids**: IDs of the objects to retrieve 

**Returns:**
The objects retrieved, in the order they are mentioned in ids

* * *
## get_open_buyings
Get a list of open buyings.





**Returns:**
The buying_objects 

* * *
## get_open_buyings_by_URI
Get a list of open buyings by URI.




**Parameters:**

* **URI**: URI of the buyings to retrieve 

**Returns:**
The buyings corresponding to the provided URI 

* * *
## get_open_buyings_by_consumer
Get a list of open buyings by consumer.




**Parameters:**

* **consumer**: Consumer of the buyings to retrieve 

**Returns:**
The buyings corresponding to the provided consumer 

* * *
## get_order_book
Returns the order book for the market base:quote.




**Parameters:**

* **base**: String name of the first asset 
* **quote**: String name of the second asset 
* **limit**: Depth of the order book. Up to depth of each asks and bids, capped at 50. Prioritizes most moderate of each 

**Returns:**
Order book of the market 

* * *
## get_order_book
Returns the order book for the market base:quote.




**Parameters:**

* **base**: String name of the first asset 
* **quote**: String name of the second asset 
* **limit**: Depth of the order book. Up to depth of each asks and bids, capped at 50. Prioritizes most moderate of each 

**Returns:**
Order book of the market 

* * *
## get_potential_signatures
This method will return the set of all public keys that could possibly sign for a given transaction. This call can be used by wallets to filter their set of public keys to just the relevant subset prior to calling [get_required_signatures](#get_required_signatures) to get the minimum subset.




**Parameters:**

* **trx**: 

**Returns:**


* * *
## get_proposed_transactions
Get the set of proposed transactions relevant to the specified account id.




**Parameters:**

* **id**: The account ID 

**Returns:**
Set of proposed transactions 

* * *
## get_rating_by_consumer_URI
Get rating given by the consumer to the content specified by it's URI.




**Parameters:**

* **consumer**: Consumer giving the rating 
* **URI**: Rated content 

**Returns:**
Rating, if given 

* * *
## get_real_supply
Return current core asset supply.





**Returns:**
current supply 

* * *
## get_recent_transaction_by_id
If the transaction has not expired, this method will return the transaction for the given ID or it will return NULL if it is not known. Just because it is not known does not mean it wasn't included in the blockchain.




**Parameters:**

* **id**: ID of the transaction to retrieve 

**Returns:**


* * *
## get_required_fees
For each operation calculate the required fee in the specified asset type. If the asset type does not have a valid core_exchange_rate.




**Parameters:**

* **ops**: The set of operations 
* **id**: The asset ID 

**Returns:**


* * *
## get_required_signatures
This API will take a partially signed transaction and a set of public keys that the owner has the ability to sign for and return the minimal subset of public keys that should add signatures to the transaction.




**Parameters:**

* **trx**: 
* **available_keys**: Set of available public keys 

**Returns:**


* * *
## get_seeder
Get a seeder by ID.




**Parameters:**

* **ID**: ID of the seeder to retrieve 

**Returns:**
The seeder corresponding to the provided ID, or null if no matching content was found 

* * *
## get_ticker
Returns the ticker for the market assetA:assetB.




**Parameters:**

* **base**: String name of the first asset 
* **quote**: String name of the second asset 

**Returns:**
The market ticker for the past 24 hours. 

* * *
## get_trade_history
Returns recent trades for the market assetA:assetB Note: Currentlt, timezone offsets are not supported. The time must be UTC.




**Parameters:**

* **base**: String name of the first asset 
* **quote**: String name of the second asset 
* **start**: Start time as a UNIX timestamp 
* **stop**: Stop time as a UNIX timestamp 
* **limit**: Number of trasactions to retrieve, capped at 100 

**Returns:**
Recent transactions in the market 

* * *
## get_transaction
used to fetch an individual transaction.




**Parameters:**

* **block_num**: id of the block 
* **trx_in_block**: Specifies the position of the transaction within the block 

**Returns:**


* * *
## get_transaction_hex
Get a hexdump of the serialized binary form of a transaction.




**Parameters:**

* **trx**: 

**Returns:**


* * *
## get_vesting_balances
Get information about a vesting balance object.




**Parameters:**

* **account_id**: An account ID. 

**Returns:**


* * *
## get_witness_by_account
Get the witness owned by a given account.




**Parameters:**

* **account**: The ID of the account whose witness should be retrieved 

**Returns:**
The witness object, or null if the account does not have a witness 

* * *
## get_witness_count
Get the total number of witnesses registered with the blockchain.





**Returns:**


* * *
## get_witnesses
Get a list of witnesses by ID.
This function has semantics identical to [get_objects](#get_objects)



**Parameters:**

* **witness_ids**: IDs of the witnesses to retrieve 

**Returns:**
The witnesses corresponding to the provided IDs

* * *
## list_assets
Get assets alphabetically by symbol name.




**Parameters:**

* **lower_bound_symbol**: Lower bound of symbol names to retrieve 
* **limit**: Maximum number of assets to fetch (must not exceed 100) 

**Returns:**
The assets found 

* * *
## list_content
Get a list of contents ordered alphabetically by URI strings.




**Parameters:**

* **URI_begin**: Lower bound of URI strings to retrieve 
* **count**: Maximum number of contents to fetch (must not exceed 100) 

**Returns:**
The contents found 

* * *
## list_content_by_author
Get a list of contents by author.




**Parameters:**

* **author**: Author of the contents to retrieve 

**Returns:**
The contents corresponding to the provided author 

* * *
## list_content_by_bought
Get a list of contents by times bought, in decreasing order.




**Parameters:**

* **count**: Maximum number of contents to retrieve 

**Returns:**
The contents found 

* * *
## list_publishers_by_price
Get a list of seeders by price, in increasing order.




**Parameters:**

* **count**: Maximum number of seeders to retrieve 

**Returns:**
The seeders found 

* * *
## list_seeders_by_upload
Get a list of seeders by total upload, in decreasing order.




**Parameters:**

* **count**: Maximum number of seeders to retrieve 

**Returns:**
The seeders found 

* * *
## lookup_account_names
Get a list of accounts by name.
This function has semantics identical to [get_objects](#get_objects)



**Parameters:**

* **account_names**: Names of the accounts to retrieve 

**Returns:**
The accounts holding the provided names

* * *
## lookup_accounts
Get names and IDs for registered accounts.




**Parameters:**

* **lower_bound_name**: Lower bound of the first name to return 
* **limit**: Maximum number of results to return  must not exceed 1000 

**Returns:**
Map of account names to corresponding IDs 

* * *
## lookup_asset_symbols
Get a list of assets by symbol.
This function has semantics identical to [get_objects](#get_objects)



**Parameters:**

* **symbols_or_ids**: Symbols or stringified IDs of the assets to retrieve 

**Returns:**
The assets corresponding to the provided symbols or IDs

* * *
## lookup_vote_ids
Given a set of votes, return the objects they are voting for.




**Parameters:**

* **votes**: Set of votes The results will be in the same order as the votes. Null will be returned for any vote ids that are not found. 

**Returns:**


* * *
## lookup_witness_accounts
Get names and IDs for registered witnesses.




**Parameters:**

* **lower_bound_name**: Lower bound of the first name to return 
* **limit**: Maximum number of results to return  must not exceed 1000 

**Returns:**
Map of witness names to corresponding IDs 

* * *
## search_accounts
Get names and IDs for registered accounts that match search term.




**Parameters:**

* **search_term**: will try to partially match account name or id 
* **limit**: Maximum number of results to return  must not exceed 1000 

**Returns:**
Map of account names to corresponding IDs 

* * *
## search_content
Search for term in contents (author, title and description)




**Parameters:**

* **term**: Search term 
* **count**: Maximum number of contents to fetch (must not exceed 100) 

**Returns:**
The contents found 

* * *
## search_user_content
Search for term in contents (author, title and description)




**Parameters:**

* **term**: Search term 
* **count**: Maximum number of contents to fetch (must not exceed 100) 

**Returns:**
The contents found 

* * *
## set_block_applied_callback





**Parameters:**

* **cb**: 

**Returns:**


* * *
## set_pending_transaction_callback





**Parameters:**

* **cb**: 

**Returns:**


* * *
## set_subscribe_callback





**Parameters:**

* **cb**: 
* **clear_filter**: 

**Returns:**


* * *
## subscribe_to_market
Subscribe to updates to a given market.




**Parameters:**

* **callback**: Callback function 
* **base**: First asset ID 
* **quote**: Second asset ID 

**Returns:**


* * *
## unsubscribe_from_market
Unsubscribe from updates to a given market.




**Parameters:**

* **base**: First asset ID 
* **quote**: Second asset ID 

**Returns:**


* * *
## validate_transaction
Validates a transaction against the current state without broadcasting it on the network.




**Parameters:**

* **trx**: 

**Returns:**


* * *
## verify_account_authority





**Parameters:**

* **name_or_id**: The name or id of the account 
* **signers**: Set of public keys 

**Returns:**
true if the signers have enough authority to authorize an account

* * *
## verify_authority





**Parameters:**

* **trx**: 

**Returns:**
true if the trx has all of the required signatures, otherwise throws an exception

* * *
