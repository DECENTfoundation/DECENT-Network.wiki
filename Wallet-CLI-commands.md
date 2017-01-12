## set_key_label

These methods are used for stealth transfers This method can be used to set the label for a
                        public key
                    

                        

**Returns:**

true if the label was set, otherwise false

* * *


## get_key_label

                        

> **Todo**: add description

                        

**Returns:**



* * *


## create_blind_account

Generates a new blind account for the given brain key and assigns it the given label.

                        

**Parameters:**

* **label**: 

* **brain_key**: 

**Returns:**



* * *


## get_blind_balances

                        

**Returns:**

the total balance of all blinded commitments that can be claimed by the given account
                                key or label
                            

* * *


## get_blind_accounts

                        

> **Todo**: add description

                        

**Returns:**

all blind accounts

* * *


## get_my_blind_accounts

                        

> **Todo**: add description

                        

**Returns:**

all blind accounts for which this wallet has the private key

* * *


## get_public_key

                        

> **Todo**: add description

                        

**Parameters:**

* **label**: 

**Returns:**

the public key associated with the given label

* * *


## info

                        

> **Todo**: add description

* * *


## about
Returns info such as client version, git version of graphene/fc, version of boost, openssl.
                        

**Returns:**

compile time info and client and dependencies versions

* * *


## get_block

                        

**Parameters:**

* **num**: 

**Returns:**



* * *


## get_account_count
Returns the number of accounts registered on the blockchain
                        

**Returns:**

the number of registered accounts

* * *


## list_my_accounts
Lists all accounts controlled by this wallet. This returns a list of the full account objects
                        for all accounts whose private keys we possess.
                        

**Returns:**

a list of account objects

* * *


## list_accounts

Lists all accounts registered in the blockchain. This returns a list of all account names and
                        their account ids, sorted by account name.
                    
Use the 

                        

**Parameters:**

* **lowerbound**: the name of the first account to return. If the named account does not exist,
                                        the list will start at the account that comes after lowerbound
                                        
                                    

* **limit**: the maximum number of accounts to return (max: 1000)

**Returns:**

a list of accounts mapping account names to account ids

* * *


## list_account_balances
List the balances of an account. Each account can have multiple balances, one for each type of
                        asset owned by that account. The returned list will only contain assets for which the account
                        has a nonzero balance
                        

**Parameters:**

* **id**: the name or id of the account whose balances you want

**Returns:**

a list of the given account's balances

* * *


## list_assets

Lists all assets registered on the blockchain.
To list all assets, pass the empty string 

                        

**Parameters:**

* **lowerbound**: the symbol of the first asset to include in the list.

* **limit**: the maximum number of assets to return (max: 100)

**Returns:**

the list of asset objects, ordered by symbol

* * *


## get_account_history

Returns the most recent operations on the named account.

This returns a list of operation history objects, which describe activity on the account.
                    

                        

**Parameters:**

* **name**: the name or id of the account

* **limit**: the number of entries to return (starting from the most recent) (max 100)
                                    

**Returns:**

a list of operation_history_objects
                            

* * *


## get_market_history

                        

> **Todo**: add description

                        

**Parameters:**

* **symbol**: 

* **symbol2**: 

* **bucket**: 

**Returns:**



* * *


## get_limit_orders

                        

> **Todo**: add description

                        

**Parameters:**

* **a**: 

* **b**: 

* **limit**: 

**Returns:**



* * *


## get_call_orders

                        

> **Todo**: add description

                        

**Parameters:**

* **a**: 

* **limit**: 

**Returns:**



* * *


## get_settle_orders

                        

> **Todo**: add description

                        

**Parameters:**

* **a**: 

* **limit**: 

**Returns:**



* * *


## get_global_properties
Returns the block chain's slowly-changing settings. This object contains all of the
                        properties of the blockchain that are fixed or that change only once per maintenance interval
                        (daily) such as the current list of witnesses, committee_members, block interval, etc.
                        

**Returns:**

the global properties

**See Also**

* * *


## get_dynamic_global_properties
Returns the block chain's rapidly-changing properties. The returned object contains
                        information that changes every block interval such as the head block number, the next witness,
                        etc.
                        

**Returns:**

the dynamic global properties

**See Also**

* * *


## get_account

Returns information about the given account.

                        

**Parameters:**

* **account_name_or_id**: the name or id of the account to provide information about

**Returns:**

the public account data stored in the blockchain

* * *


## get_asset
Returns information about the given asset.
                        

**Parameters:**

* **asset_name_or_id**: the symbol or id of the asset in question

**Returns:**

the information about the asset stored in the block chain

* * *


## get_bitasset_data
Returns the BitAsset-specific data for a given asset. Market-issued assets's behavior are
                        determined both by their "BitAsset Data" and their basic asset data, as returned by
                        

**Parameters:**

* **asset_name_or_id**: the symbol or id of the BitAsset in question

**Returns:**

the BitAsset-specific data for this asset

* * *


## get_account_id
Lookup the id of a named account.
                        

**Parameters:**

* **account_name_or_id**: the name of the account to look up

**Returns:**

the id of the named account

* * *


## get_object

Returns the blockchain object corresponding to the given id.
This generic function can be used to retrieve any object from the blockchain that is assigned
                        an ID. Certain types of objects have specialized convenience functions to return their objects
                        

                        

**Parameters:**

* **id**: the id of the object to return

**Returns:**

the requested object

* * *


## get_private_key

Get the WIF private key corresponding to a public key. The private key must already be in the
                        wallet.
                    

                        

**Parameters:**

* **pubkey**: 

**Returns:**



* * *


## begin_builder_transaction

                        

> **Todo**: add description

`

* * *


## add_operation_to_builder_transaction

* * *


## replace_operation_in_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

* **operation_index**: 

* **new_op**: 

* * *


## set_fees_on_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

* **fee_asset**: 

**Returns:**



* * *


## preview_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

**Returns:**



* * *


## sign_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **transaction_handle**: 

* **broadcast**: 

**Returns:**



* * *


## propose_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

* **expiration**: 

* **review_period_seconds**: 

* **broadcast**: 

**Returns:**



* * *


## propose_builder_transaction2

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

* **account_name_or_id**: 

* **expiration**: 

* **review_period_seconds**: 

* **broadcast**: 

**Returns:**



* * *


## remove_builder_transaction

                        

> **Todo**: add description

                        

**Parameters:**

* **handle**: 

* * *


## is_new

Checks whether the wallet has just been created and has not yet had a password set.
Calling 

**Returns:**

true if the wallet is new

* * *


## is_locked

Checks whether the wallet is locked (is unable to use its private keys).
This state can be changed by calling
                        

**Returns:**

true if the wallet is locked

* * *


## lock

Locks the wallet immediately.

* * *


## unlock

Unlocks the wallet.
The wallet remain unlocked until the 

**Parameters:**

* **password**: the password previously set with
                                        
                                            set_password()
                                            
                                        
                                    

* * *


## set_password

Sets a new password on the wallet.

The wallet must be either 'new' or 'unlocked' to execute this command.
                    

* * *


## dump_private_keys

Dumps all private keys owned by the wallet.
The keys are printed in WIF format. You can import these keys into another wallet using
                        

**Returns:**

a map containing the private keys, indexed by their public key

* * *


## help

Returns a list of all commands supported by the wallet API.
This lists each command, along with its arguments and return types. For more detailed help on
                        a single command, use 

                        

**Returns:**

a multi-line string suitable for displaying on a terminal

* * *


## gethelp
Returns detailed help on a single API command.
                        

**Parameters:**

* **method**: the name of the API command you want help with

**Returns:**

a multi-line string suitable for displaying on a terminal

* * *


## load_wallet_file

Loads a specified Graphene wallet.

The current wallet is closed before the new wallet is loaded.

                        

**Parameters:**

* **wallet_filename**: the filename of the wallet JSON file to load. If 
                                        wallet_filename
                                     is empty, it reloads the existing wallet file
                                    

**Returns:**

true if the specified wallet is loaded

* * *


## save_wallet_file

Saves the current wallet to the given filename.

                        

**Parameters:**

* **wallet_filename**: the filename of the new wallet JSON file to create or overwrite. If 
                                        wallet_filename
                                     is empty, save to the current filename.
                                    

* * *


## suggest_brain_key
Suggests a safe brain key to use for creating your account.
                        

**Returns:**

a suggested brain_key

* * *


## serialize_transaction

Converts a signed_transaction in JSON form to its binary representation.

TODO: I don't see a broadcast_transaction() function, do we need one?

                        

**Parameters:**

* **tx**: the transaction to serialize

**Returns:**

the binary form of the transaction. It will not be hex encoded, this returns a raw
                                string that may have null characters embedded in it
                            

* * *


## import_key

Imports the private key for an existing account.

The private key must match either an owner key or an active key for the named account.

                        

**Parameters:**

* **account_name_or_id**: the account owning the key

* **wif_key**: the private key in WIF format

**Returns:**

true if the key was imported

**See Also**
* [dump_private_keys](#dump_private_keys)

* * *


## import_accounts

                        

**Parameters:**

* **filename**: 

* **password**: 

**Returns:**



* * *


## import_account_keys

                        

**Parameters:**

* **filename**: 

* **password**: 

* **src_account_name**: 

* **dest_account_name**: 

**Returns:**



* * *


## normalize_brain_key

Transforms a brain key to reduce the chance of errors when re-entering the key from memory.
                    
This takes a user-supplied brain key and normalizes it into the form used for generating
                        private keys. In particular, this upper-cases all ASCII characters and collapses multiple spaces
                        into one.
                        

**Parameters:**

* **s**: the brain key as supplied by the user

**Returns:**

the brain key in its normalized form

* * *


## register_account

Registers a third party's account on the blockckain.

This function is used to register an account for which you do not own the private keys. When
                        acting as a registrar, an end user will generate their own private keys and send you the public
                        keys. The registrar will use this function to register the account on behalf of the end user.
                    

                        

**Parameters:**

* **name**: the name of the account, must be unique on the blockchain. Shorter names are
                                        more expensive to register; the rules are still in flux, but in general names of
                                        more than 8 characters with at least one digit will be cheap.
                                    

* **owner**: the owner key for the new account

* **active**: the active key for the new account

* **registrar_account**: the account which will pay the fee to register the user

* **referrer_account**: the account who is acting as a referrer, and may receive a portion of the user's
                                        transaction fees. This can be the same as the registrar_account if there is no
                                        referrer.
                                    

* **referrer_percent**: the percentage (0 - 100) of the new user's transaction fees not claimed
                                        by the blockchain that will be distributed to the referrer; the rest will be
                                        sent to the registrar. Will be multiplied by GRAPHENE_1_PERCENT when
                                        constructing the transaction.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction registering the account

**See Also**
* [create_account_with_brain_key](#create_account_with_brain_key)

* * *


## create_account_with_brain_key

Creates a new account and registers it on the blockchain.

                        

> **Todo**: why no referrer_percent here?

                        

**Parameters:**

* **brain_key**: the brain key used for generating the account's private keys

* **account_name**: the name of the account, must be unique on the blockchain. Shorter names are
                                        more expensive to register; the rules are still in flux, but in general names of
                                        more than 8 characters with at least one digit will be cheap.
                                    

* **registrar_account**: the account which will pay the fee to register the user

* **referrer_account**: the account who is acting as a referrer, and may receive a portion of the user's
                                        transaction fees. This can be the same as the registrar_account if there is no
                                        referrer.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction registering the account

**See Also**
* [suggest_brain_key](#suggest_brain_key)
* [register_account](#register_account)

* * *


## transfer
Transfer an amount from one account to another.
                        

**Parameters:**

* **from**: the name or id of the account sending the funds

* **to**: the name or id of the account receiving the funds

* **amount**: the amount to send (in nominal units
                                        
                                        to send half of a BTS, specify 0.5)
                                    

* **asset_symbol**: the symbol or id of the asset to send

* **memo**: a memo to attach to the transaction. The memo will be encrypted in the
                                        transaction and readable for the receiver. There is no length limit other than
                                        the limit imposed by maximum transaction size, but transaction increase with
                                        transaction size
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction transferring funds

* * *


## transfer2

This method works just like transfer, except it always broadcasts and returns the transaction
                        ID along with the signed transaction.
                    

* * *


## get_transaction_id

This method is used to convert a JSON transaction to its transactin ID.

                        

**Parameters:**

* **trx**: 

**Returns:**



* * *


## blind_history

                        

**Parameters:**

* **key_or_account**: 

**Returns:**

all blind receipts to/form a particular account

* * *


## receive_blind_transfer

Given a confirmation receipt, this method will parse it for a blinded balance and confirm that
                        it exists in the blockchain. If it exists then it will report the amount received and who sent
                        it.
                    

                        

**Parameters:**

* **opt_from**: - if not empty and the sender is a unknown public key, then the unknown public
                                        key will be given the label opt_from
                                    

* **confirmation_receipt**: - a base58 encoded stealth confirmation

* * *


## transfer_to_blind

Transfers a public balance from to one or more blinded balances using a stealth transfer.
                    

                        

**Parameters:**

* **from_account_id_or_name**: 

* **asset_symbol**: 

* **to_amounts**: 

* **broadcast**: 

**Returns:**



* * *


## transfer_from_blind

Transfers funds from a set of blinded balances to a public account balance.

                        

**Parameters:**

* **from_blind_account_key_or_label**: 

* **to_account_id_or_name**: 

* **amount**: 

* **asset_symbol**: 

* **broadcast**: 

**Returns:**



* * *


## blind_transfer

Used to transfer from one set of blinded balances to another

                        

**Parameters:**

* **from_key_or_label**: 

* **to_key_or_label**: 

* **amount**: 

* **symbol**: 

* **broadcast**: 

**Returns:**



* * *


## sell_asset

Place a limit order attempting to sell one asset for another.

Buying and selling are the same operation on Graphene; if you want to buy BTS with USD, you
                        should sell USD for BTS.
                    
The blockchain will attempt to sell the 

In addition to the transaction fees, market fees will apply as specified by the issuer of both
                        the selling asset and the receiving asset as a percentage of the amount exchanged.
                    

If either the selling asset or the receiving asset is whitelist restricted, the order will
                        only be created if the seller is on the whitelist of the restricted asset type.
                    

Market orders are matched in the order they are included in the block chain.

                        

> **Todo**: Allow order expiration to be set here. Document default/max expiration time

                        

**Parameters:**

* **seller_account**: the account providing the asset being sold, and which will receive the
                                        proceeds of the sale.
                                    

* **amount_to_sell**: the amount of the asset being sold to sell (in nominal units)

* **symbol_to_sell**: the name or id of the asset to sell

* **min_to_receive**: the minimum amount you are willing to receive in return for selling the entire
                                        amount_to_sell
                                    

* **symbol_to_receive**: the name or id of the asset you wish to receive

* **timeout_sec**: if the order does not fill immediately, this is the length of time the order
                                        will remain on the order books before it is cancelled and the un-spent funds are
                                        returned to the seller's account
                                    

* **fill_or_kill**: if true, the order will only be included in the blockchain if it is filled
                                        immediately; if false, an open order will be left on the books to fill any
                                        amount that cannot be filled immediately.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction selling the funds

* * *


## sell

Place a limit order attempting to sell one asset for another.

This API call abstracts away some of the details of the sell_asset call to be more user
                        friendly. All orders placed with sell never timeout and will not be killed if they cannot be
                        filled immediately. If you wish for one of these parameters to be different, then sell_asset
                        should be used instead.
                    

                        

**Parameters:**

* **seller_account**: the account providing the asset being sold, and which will receive the
                                        processed of the sale.
                                    

* **base**: The name or id of the asset to sell.

* **quote**: The name or id of the asset to recieve.

* **rate**: The rate in base:quote at which you want to sell.

* **amount**: The amount of base you want to sell.

* **broadcast**: true to broadcast the transaction on the network.

**Returns:**

The signed transaction selling the funds.

* * *


## buy

Place a limit order attempting to buy one asset with another.

This API call abstracts away some of the details of the sell_asset call to be more user
                        friendly. All orders placed with buy never timeout and will not be killed if they cannot be
                        filled immediately. If you wish for one of these parameters to be different, then sell_asset
                        should be used instead.
                    

                        

**Parameters:**

* **buyer_account**: The account buying the asset for another asset.

* **base**: The name or id of the asset to buy.

* **quote**: The name or id of the assest being offered as payment.

* **rate**: The rate in base:quote at which you want to buy.

* **amount**: the amount of base you want to buy.

* **broadcast**: true to broadcast the transaction on the network.

* **The**: signed transaction selling the funds.

* * *


## borrow_asset

Borrow an asset or update the debt/collateral ratio for the loan.
This is the first step in shorting an asset. Call
                        

                        

**Parameters:**

* **borrower_name**: the name or id of the account associated with the transaction.

* **amount_to_borrow**: the amount of the asset being borrowed. Make this value negative to pay back
                                        debt.
                                    

* **asset_symbol**: the symbol or id of the asset being borrowed.

* **amount_of_collateral**: the amount of the backing asset to add to your collateral position. Make this
                                        negative to claim back some of your collateral. The backing asset is defined in
                                        the bitasset_options for the asset being
                                        borrowed.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction borrowing the asset

* * *


## cancel_order

Cancel an existing order

                        

**Parameters:**

* **order_id**: the id of order to be cancelled

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction canceling the order

* * *


## create_asset

Creates a new user-issued or market-issued asset.
Many options can be changed later using
                        

Right now this function is difficult to use because you must provide raw JSON data structures
                        for the options objects, and those include prices and asset ids.
                    

                        

**Parameters:**

* **issuer**: the name or id of the account who will pay the fee and become the issuer of
                                        the new asset. This can be updated later
                                    

* **symbol**: the ticker symbol of the new asset

* **precision**: the number of digits of precision to the right of the decimal point, must be
                                        less than or equal to 12
                                    

* **common**: asset options required for all new assets. Note that core_exchange_rate
                                        technically needs to store the asset ID of this new asset. Since this ID is not
                                        known at the time this operation is created, create this price as though the new
                                        asset has instance ID 1, and the chain will overwrite it with the new asset's
                                        ID.
                                    

* **bitasset_opts**: options specific to BitAssets. This may be null unless the 
                                        market_issued
                                     flag is set in common.flags
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction creating a new asset

* * *


## issue_asset

Issue new shares of an asset.

                        

**Parameters:**

* **to_account**: the name or id of the account to receive the new shares

* **amount**: the amount to issue, in nominal units

* **symbol**: the ticker symbol of the asset to issue

* **memo**: a memo to include in the transaction, readable by the recipient

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction issuing the new shares

* * *


## update_asset

Update the core options on an asset. There are a number of options which all assets in the
                        network use. These options are enumerated in the asset_object::asset_options struct. This
                        command is used to update these options for an existing asset.
                    

                        

**Parameters:**

* **symbol**: the name or id of the asset to update

* **new_issuer**: if changing the asset's issuer, the name or id of the new issuer. null if
                                        you wish to remain the issuer of the asset
                                    

* **new_options**: the new asset_options object, which will entirely replace the existing
                                        options.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction updating the asset

* * *


## update_bitasset

Update the options specific to a BitAsset.

BitAssets have some options which are not relevant to other asset types. This operation is
                        used to update those options an an existing BitAsset.
                    

                        

**Parameters:**

* **symbol**: the name or id of the asset to update, which must be a market-issued asset
                                    

* **new_options**: the new bitasset_options object, which will entirely replace the existing
                                        options.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction updating the bitasset

**See Also**
* [update_asset](#update_asset)

* * *


## update_asset_feed_producers

Update the set of feed-producing accounts for a BitAsset.
BitAssets have price feeds selected by taking the median values of recommendations from a set
                        of feed producers. This command is used to specify which accounts may produce feeds for a given
                        BitAsset.
                        

**Parameters:**

* **symbol**: the name or id of the asset to update

* **new_feed_producers**: a list of account names or ids which are authorized to produce feeds for the
                                        asset. this list will completely replace the existing list
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction updating the bitasset's feed producers

* * *


## publish_asset_feed

Publishes a price feed for the named asset.

Price feed providers use this command to publish their price feeds for market-issued assets. A
                        price feed is used to tune the market for a particular market-issued asset. For each value in
                        the feed, the median across all committee_member feeds for that asset is calculated and the
                        market for the asset is configured with the median of that value.
                    

The feed object in this command contains three prices: a call price limit, a short price
                        limit, and a settlement price. The call limit price is structured as (collateral asset) / (debt
                        asset) and the short limit price is structured as (asset for sale) / (collateral asset). Note
                        that the asset IDs are opposite to eachother, so if we're publishing a feed for USD, the
                        call limit price will be CORE/USD and the short limit price will be USD/CORE. The settlement
                        price may be flipped either direction, as long as it is a ratio between the market-issued asset
                        and its collateral.
                    

                        

**Parameters:**

* **publishing_account**: the account publishing the price feed

* **symbol**: the name or id of the asset whose feed we're publishing

* **feed**: the price_feed object containing the three prices making up the feed

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction updating the price feed for the given asset

* * *


## fund_asset_fee_pool

Pay into the fee pool for the given asset.

User-issued assets can optionally have a pool of the core asset which is automatically used to
                        pay transaction fees for any transaction using that asset (using the asset's core exchange
                        rate).
                    

This command allows anyone to deposit the core asset into this fee pool.

                        

**Parameters:**

* **from**: the name or id of the account sending the core asset

* **symbol**: the name or id of the asset whose fee pool you wish to fund

* **amount**: the amount of the core asset to deposit

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction funding the fee pool

* * *


## reserve_asset

Burns the given user-issued asset.
This command burns the user-issued asset to reduce the amount in circulation.
                        

**Parameters:**

* **from**: the account containing the asset you wish to burn

* **amount**: the amount to burn, in nominal units

* **symbol**: the name or id of the asset to burn

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction burning the asset

* * *


## global_settle_asset

Forces a global settling of the given asset (black swan or prediction markets).

In order to use this operation, asset_to_settle must have the global_settle flag set

When this operation is executed all balances are converted into the backing asset at the
                        settle_price and all open margin positions are called at the settle price. If this asset is used
                        as backing for other bitassets, those bitassets will be force settled at their current feed
                        price.
                    

                        

**Parameters:**

* **symbol**: the name or id of the asset to force settlement on

* **settle_price**: the price at which to settle

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction settling the named asset

* * *


## settle_asset

Schedules a market-issued asset for automatic settlement.

Holders of market-issued assests may request a forced settlement for some amount of their
                        asset. This means that the specified sum will be locked by the chain and held for the settlement
                        period, after which time the chain will choose a margin posision holder and buy the settled
                        asset using the margin's collateral. The price of this sale will be based on the feed price
                        for the market-issued asset being settled. The exact settlement price will be the feed price at
                        the time of settlement with an offset in favor of the margin position, where the offset is a
                        blockchain parameter set in the global_property_object.
                    

                        

**Parameters:**

* **account_to_settle**: the name or id of the account owning the asset

* **amount_to_settle**: the amount of the named asset to schedule for settlement

* **symbol**: the name or id of the asset to settlement on

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction settling the named asset

* * *


## whitelist_account

Whitelist and blacklist accounts, primarily for transacting in whitelisted assets.

Accounts can freely specify opinions about other accounts, in the form of either whitelisting
                        or blacklisting them. This information is used in chain validation only to determine whether an
                        account is authorized to transact in an asset type which enforces a whitelist, but third parties
                        can use this information for other uses as well, as long as it does not conflict with the use of
                        whitelisted assets.
                    

An asset which enforces a whitelist specifies a list of accounts to maintain its whitelist,
                        and a list of accounts to maintain its blacklist. In order for a given account A to hold and
                        transact in a whitelisted asset S, A must be whitelisted by at least one of S's
                        whitelist_authorities and blacklisted by none of S's blacklist_authorities. If A receives a
                        balance of S, and is later removed from the whitelist(s) which allowed it to hold S, or added to
                        any blacklist S specifies as authoritative, A's balance of S will be frozen until A's
                        authorization is reinstated.
                    

                        

**Parameters:**

* **authorizing_account**: the account who is doing the whitelisting

* **account_to_list**: the account being whitelisted

* **new_listing_status**: the new whitelisting status

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction changing the whitelisting status

* * *


## create_committee_member

Creates a committee_member object owned by the given account.

An account can have at most one committee_member object.

                        

**Parameters:**

* **owner_account**: the name or id of the account which is creating the committee_member

* **url**: a URL to include in the committee_member record in the blockchain. Clients may
                                        display this when showing a list of committee_members. May be blank.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction registering a committee_member

* * *


## list_witnesses

Lists all witnesses registered in the blockchain. This returns a list of all account names
                        that own witnesses, and the associated witness id, sorted by name. This lists witnesses whether
                        they are currently voted in or not.
                    
Use the 

                        

**Parameters:**

* **lowerbound**: the name of the first witness to return. If the named witness does not exist,
                                        the list will start at the witness that comes after lowerbound
                                        
                                    

* **limit**: the maximum number of witnesss to return (max: 1000)

**Returns:**

a list of witnesss mapping witness names to witness ids

* * *


## list_committee_members

Lists all committee_members registered in the blockchain. This returns a list of all account
                        names that own committee_members, and the associated committee_member id, sorted by name. This
                        lists committee_members whether they are currently voted in or not.
                    
Use the 

                        

**Parameters:**

* **lowerbound**: the name of the first committee_member to return. If the named
                                        committee_member does not exist, the list will start at the committee_member
                                        that comes after lowerbound
                                    

* **limit**: the maximum number of committee_members to return (max: 1000)

**Returns:**

a list of committee_members mapping committee_member names to committee_member ids
                            

* * *


## get_witness
Returns information about the given witness.
                        

**Parameters:**

* **owner_account**: the name or id of the witness account owner, or the id of the witness

**Returns:**

the information about the witness stored in the block chain

* * *


## get_committee_member
Returns information about the given committee_member.
                        

**Parameters:**

* **owner_account**: the name or id of the committee_member account owner, or the id of the
                                        committee_member
                                    

**Returns:**

the information about the committee_member stored in the block chain

* * *


## create_witness

Creates a witness object owned by the given account.

An account can have at most one witness object.

                        

**Parameters:**

* **owner_account**: the name or id of the account which is creating the witness

* **url**: a URL to include in the witness record in the blockchain. Clients may display
                                        this when showing a list of witnesses. May be blank.
                                    

* **broadcast**: true to broadcast the transaction on the network

**Returns:**

the signed transaction registering a witness

* * *


## update_witness

Update a witness object owned by the given account.

                        

**Parameters:**

* **witness**: The name of the witness's owner account. Also accepts the ID of the owner
                                        account or the ID of the witness.
                                    

* **url**: Same as for create_witness. The empty string makes it remain the same.

* **block_signing_key**: The new block signing public key. The empty string makes it remain the same.
                                    

* **broadcast**: true if you wish to broadcast the transaction.

* * *


## get_vesting_balances

Get information about a vesting balance object.

                        

**Parameters:**

* **account_name**: An account name, account ID, or vesting balance object ID.

* * *


## withdraw_vesting

Withdraw a vesting balance.

                        

**Parameters:**

* **witness_name**: The account name of the witness, also accepts account ID or vesting balance ID
                                        type.
                                    

* **amount**: The amount to withdraw.

* **asset_symbol**: The symbol of the asset to withdraw.

* **broadcast**: true if you wish to broadcast the transaction

* * *


## vote_for_committee_member

Vote for a given committee_member.

An account can publish a list of all committee_memberes they approve of. This command allows
                        you to add or remove committee_memberes from this list. Each account's vote is weighted
                        according to the number of shares of the core asset owned by that account at the time the votes
                        are tallied.
                    

                        

**Parameters:**

* **voting_account**: the name or id of the account who is voting with their shares

* **committee_member**: the name or id of the committee_member' owner account

* **approve**: true if you wish to vote in favor of that committee_member, false to remove
                                        your vote in favor of that committee_member
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed transaction changing your vote for the given committee_member

* * *


## vote_for_witness

Vote for a given witness.

An account can publish a list of all witnesses they approve of. This command allows you to add
                        or remove witnesses from this list. Each account's vote is weighted according to the number
                        of shares of the core asset owned by that account at the time the votes are tallied.
                    

                        

**Parameters:**

* **voting_account**: the name or id of the account who is voting with their shares

* **witness**: the name or id of the witness' owner account

* **approve**: true if you wish to vote in favor of that witness, false to remove your vote
                                        in favor of that witness
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed transaction changing your vote for the given witness

* * *


## set_voting_proxy

Set the voting proxy for an account.

If a user does not wish to take an active part in voting, they can choose to allow another
                        account to vote their stake.
                    

Setting a vote proxy does not remove your previous votes from the blockchain, they remain
                        there but are ignored. If you later null out your vote proxy, your previous votes will take
                        effect again.
                    

This setting can be changed at any time.

                        

**Parameters:**

* **account_to_modify**: the name or id of the account to update

* **voting_account**: the name or id of an account authorized to vote account_to_modify's
                                        shares, or null to vote your own shares
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed transaction changing your vote proxy settings

* * *


## set_desired_witness_and_committee_member_count

Set your vote for the number of witnesses and committee_members in the system.

Each account can voice their opinion on how many committee_members and how many witnesses
                        there should be in the active committee_member/active witness list. These are independent of
                        each other. You must vote your approval of at least as many committee_members or witnesses as
                        you claim there should be (you can't say that there should be 20 committee_members but only
                        vote for 10).
                    

There are maximum values for each set in the blockchain parameters (currently defaulting to
                        1001).
                    

This setting can be changed at any time. If your account has a voting proxy set, your
                        preferences will be ignored.
                    

                        

**Parameters:**

* **account_to_modify**: the name or id of the account to update

* **number_of_committee_members**: the number

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed transaction changing your vote proxy settings

* * *


## sign_transaction

Signs a transaction.
Given a fully-formed transaction that is only lacking signatures, this signs the transaction
                        with the necessary keys and optionally broadcasts the transaction
                        

**Parameters:**

* **tx**: the unsigned transaction

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed version of the transaction

* * *


## get_prototype_operation

Returns an uninitialized object representing a given blockchain operation.

This returns a default-initialized object of the given type; it can be used during early
                        development of the wallet when we don't yet have custom commands for creating all of the
                        operations the blockchain supports.
                    
Any operation the blockchain supports can be created using the transaction builder's
                        

                        

**Parameters:**

* **operation_type**: the type of operation to return, must be one of the operations defined in 
                                        graphene/chain/operations.hpp
                                     (e.g., "global_parameters_update_operation")
                                    

**Returns:**

a default-constructed operation of the given type

* * *


## propose_parameter_change

Creates a transaction to propose a parameter change.

Multiple parameters can be specified if an atomic change is desired.

                        

**Parameters:**

* **proposing_account**: The account paying the fee to propose the tx

* **expiration_time**: Timestamp specifying when the proposal will either take effect or expire.
                                    

* **changed_values**: The values to change; all other chain parameters are filled in with default
                                        values
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed version of the transaction

* * *


## propose_fee_change

Propose a fee change.

                        

**Parameters:**

* **proposing_account**: The account paying the fee to propose the tx

* **expiration_time**: Timestamp specifying when the proposal will either take effect or expire.
                                    

* **changed_values**: Map of operation type to new fee. Operations may be specified by name or ID.
                                        The "scale" key changes the scale. All other operations will maintain
                                        current values.
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed version of the transaction

* * *


## approve_proposal

Approve or disapprove a proposal.

                        

**Parameters:**

* **fee_paying_account**: The account paying the fee for the op.

* **proposal_id**: The proposal to modify.

* **delta**: Members contain approvals to create or remove. In JSON you can leave empty
                                        members undefined.
                                    

* **broadcast**: true if you wish to broadcast the transaction

**Returns:**

the signed version of the transaction

* * *


## get_order_book

                        

> **Todo**: add description

                        

**Parameters:**

* **base**: 

* **quote**: 

* **limit**: 

**Returns:**



* * *


## dbg_make_uia

                        

> **Todo**: add description

                        

**Parameters:**

* **creator**: 

* **symbol**: 

* * *


## dbg_make_mia

                        

> **Todo**: add description

                        

**Parameters:**

* **creator**: 

* **symbol**: 

* * *


## dbg_push_blocks

                        

> **Todo**: add description

                        

**Parameters:**

* **src_filename**: 

* **count**: 

* * *


## dbg_generate_blocks

                        

> **Todo**: add description

                        

**Parameters:**

* **debug_wif_key**: 

* **count**: 

* * *


## dbg_stream_json_objects

                        

> **Todo**: add description

                        

**Parameters:**

* **filename**: 

* * *


## dbg_update_object

                        

> **Todo**: add description

                        

**Parameters:**

* **update**: 

* * *


## flood_network

                        

> **Todo**: add description

                        

**Parameters:**

* **prefix**: 

* **number_of_transactions**: 

* * *


## network_add_nodes

                        

> **Todo**: add description

                        

**Parameters:**

* **nodes**: 

* * *


## network_get_connected_peers

                        

> **Todo**: add description

                        

**Returns:**



* * *


## submit_content

                        

> **Todo**: add description

                        

**Parameters:**

* **author**: 

* **URI**: 

* **price_asset_name**: 

* **price_amount**: 

* **size**: 

* **hash**: 

* **seeders**: 

* **quorum**: 

* **expiration**: 

* **publishing_fee_asset**: 

* **publishing_fee_amount**: 

* **synopsis**: 

* **secret**: 

* **broadcast**: 

**Returns:**



* * *


## request_to_buy

                        

> **Todo**: add description

                        

**Parameters:**

* **consumer**: 

* **URI**: 

* **price_asset_name**: 

* **price_amount**: 

* **pubKey**: 

* **broadcast**: 

**Returns:**



* * *


## leave_rating

                        

> **Todo**: add description

                        

**Parameters:**

* **consumer**: 

* **URI**: 

* **rating**: 

* **broadcast**: 

**Returns:**



* * *


## ready_to_publish

                        

> **Todo**: add description

                        

**Parameters:**

* **seeder**: 

* **space**: 

* **price_per_MByte**: 

* **pubKey**: 

* **broadcast**: 

**Returns:**



* * *


## proof_of_custody

                        

> **Todo**: add description

                        

**Parameters:**

* **seeder**: 

* **URI**: 

* **proof**: 

* **broadcast**: 

**Returns:**



* * *


## deliver_keys

                        

> **Todo**: add description

                        

**Parameters:**

* **seeder**: 

* **privKey**: 

* **buying**: 

* **broadcast**: 

**Returns:**



* * *


## generate_el_gamal_keys

                        

> **Todo**: add description

                        

**Returns:**



* * *


## get_open_buyings

                        

**Returns:**

The buying_objects

* * *


## get_open_buyings_by_URI

                        

**Parameters:**

* **URI**: URI of the buyings to retrieve

**Returns:**

The buyings corresponding to the provided URI

* * *


## get_open_buyings_by_consumer

                        

**Parameters:**

* **consumer**: Consumer of the buyings to retrieve

**Returns:**

The buyings corresponding to the provided consumer

* * *


## get_buying_history_object

                        

**Parameters:**

* **buying**: Buying to retrieve

**Returns:**

The buying_history_object corresponding to the provided "buying", or null if
                                no matching object was found
                            

* * *


## get_content

                        

**Parameters:**

* **URI**: URI of the content to retrieve

**Returns:**

The content corresponding to the provided URI, or null if no matching content was
                                found
                            

* * *


## list_content_by_author

                        

**Parameters:**

* **author**: Author of the contents to retrieve

**Returns:**

The contents corresponding to the provided author

* * *


## list_content

                        

**Parameters:**

* **URI_begin**: Lower bound of URI strings to retrieve

* **count**: Maximum number of contents to fetch (must not exceed 100)

**Returns:**

The contents found

* * *


## list_content_by_bought

                        

**Parameters:**

* **count**: Maximum number of contents to retrieve

**Returns:**

The contents found

* * *


## list_publishers_by_price

                        

**Parameters:**

* **count**: Maximum number of contents to retrieve

**Returns:**

The contents found

* * *


## get_content_ratings

                        

**Parameters:**

* **URI**: URI of the content ratings to retrieve

**Returns:**

The ratings of the content

* * *