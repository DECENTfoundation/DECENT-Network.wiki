# Wallet CLI commands
* * *

### `list_my_accounts`

Lists all accounts controlled by this wallet. This returns a list of the full account objects for all accounts whose private keys we possess.
                

**Returns:**

a list of account objects 
* * *

### `import_key`

Imports the private key for an existing account.

The private key must match either an owner key or an active key for the named account.
                    

**Parameters:**

**`account_name_or_id`**: the account owning the key 

**`wif_key`**: the private key in WIF format 

**Returns:**

true if the key was imported 

**See Also**