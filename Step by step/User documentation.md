# End User

## Decent daemon

 The role of the decent daemon is to broadcast transactions, download blocks
 and optionally sign them.

```
 $ ~/dev/DECENTfoundation/DECENT-Network-build/artifacts/prefix/bin/decentd –rpc-endpoint 127.0.0.1:8090 –enable-stale-production -w '"1.4.0"'
```
## Starting DECENT

 In the commands below, change
 `~/dev/DECENTfoundation/DECENT-Network-build/artifacts/prefix`
 to `~/dev/DECENTfoundation/DECENT-Network-prefix` or to any other install
 location, that you specified during initial configuration.

 On the first run `decentd` will create `.decentin` the home directory,
 if it doesn't exist already.

```
 $ ~/dev/DECENTfoundation/DECENT-Network-build/artifacts/prefix/bin/decentd
```

 Then, in a separate console, start the command-line wallet by executing:

```
 $ cd ~/dev/DECENTfoundation/DECENT-Network-working-dir
 $ ~/dev/DECENTfoundation/DECENT-Network-build/artifacts/prefix/bin/cli_wallet
```

 To set your initial password to `mypassword`, execute:

```
 >>> set_password mypassword>>> unlock mypassword
```

 To import your account keys, execute:

```
 >>> import_key [name] [private_wif_key]
```

## Create Account

### Via DECENT GO service

 DECENT GO service offers free signup by entering email and password. Fee is
 paid by Master Account owned by DECENT Foundation (this serves as a network
 protection). GO Master account gets DCTs from the Foundation account. Fee is
 0,005 DCT per account and fees are going back to the network pool. During
 registration process, user has to accept the Privacy policy & Terms of use
 and he/she needs to confirm provided email address by opening unique link
 which arrives in his/her mailbox. DECENT Network account is created right
 after successful confirmation.

 By signing in, the following options are available:

 1. Generate and save your recovery phrase (you will need to do this in order to get the key pair used
    in other steps below).
 2. Save your password hint.
 3. Skip and do it later.
 
 Password requirements:

 * A minimum of 8 characters
 * An UPPERCASE letter
 * A lowercase letter
 * A number or symbol

### Via CLI

 The CLI wallet interface for DECENT network also offers the possibility of
 creating user account independently of the centralized DECENT GO service.
 But it has a catch, it is only possible to be created by knowing someone who
 is already an existing user and is able to pay the fee for creation of the
 account. This condition is mandatory and the payment is 0,005 DCT.

```
 register_account "new_account_name" public-key-owner public-key-active "my_account_name" true
```

 API details for registering a third party’s account:

```
 signed_transaction graphene::wallet::wallet_api::register_account(string name, public_key_type owner, public_key_type active, string registrar_account, bool broadcast = false)
```

 This function is used to register an account for which you do not own the
 private keys. When acting as a registrar, an end user will generate their
 own private keys and send you the public keys. The registrar will use this
 function to register the account on behalf of the end user.

#### Return

 The signed transaction registering the account.

#### Parameters

 * *name:* the name of the account, must be unique on the blockchain.
   Shorter names are more expensive to register. The rules are still in flux,
   but in general names of more than 8 characters with at least one digit will
   be cheap.
 * *owner:* the owner key for the new account.
 * *active:* the active key for the new account, can be the same as the owner key.
 * *registrar_account:* the account which will pay the fee to register the user.
 * *broadcast:* true to broadcast the transaction on the network.

```
 signed_transaction create_account_with_brain_key(string brain_key, string account_name, string registrar_account, bool broadcast = false)
```

 Creates a new account and registers it on the blockchain.

#### Return

 The signed transaction registering the account.

#### Parameters

 * *brain_key:* the brain key used for generating the account’s private keys.
 * *account_name:* the name of the account, must be unique on the blockchain.
   Shorter names are more expensive to register. The rules are still in flux,
   but in general names of more than 8 characters with at least one digit will
   be cheap.
 * *registrar_account:* the account which will pay the fee to register the user.
 * *broadcast:* true to broadcast the transaction on the network.

!!!!!! TODO:
- AKO ZNOVU NASTAVIT HESLO
- ROVNAKE KLUCE => OWNER = ACTIVE 
- AKO SPRAVIT TRANSAKCIU

# Seeder

## Initiation

 Find the `IPFS` binary, and `“cd”` to the directory, where it is located.
 If you are running IPFS binary for the first time, initialize IPFS local
 configuration by executing the command:

```
 ./ipfs init
```

 * optionally start the “screen”, so ipfs keeps running when terminal is closed.
 * start ipfs daemon manually

```
 ./ipfs daemon
```

 * locate `decentd` binary and `“cd”` to the directory, where it is located.
 * optionally start the “screen”, so `decentd` keeps running when terminal
   is closed.
 * start `decentd` by command:

```
 ./decentd --rpc-endpoint=127.0.0.1:8091
```

 * `cd` to the binary dir and start `cli_wallet` in other terminal:

```
 ./cli_wallet -s ws://127.0.0.1:8091
```

 * in the wallet, generate your unique content (el-gamal) key and retrieve
   your account information:

```
 locked>>> generate_el_gamal_keys
 generate_el_gamal_keys
 {
   "private_key": "9929825202538904525106109715118390731307867060424773269806671642582808014388431220063738899822276719239811537373767212483489421362837444007489350876354517.",
   "public_key": "3648917272837948840111820214699156582057756326092170692394831096647015694006097575449253578125567465803655043496246107225444630380402263661429117826904742."
 }
 locked>>> get_account_id decentuser0985
 get_account_id decentuser0985
```

 * you will see, e.g.:
```
 "1.2.1009"
```

## Start seeding plugin

Seeding plugin is responsible for automatic announcing of seeder's capability,
downloading and seeding content and distributing keys. In order to enable it,
follow next steps. There are two options how to achieve it.

### Option 1: Start seeding plugin directly in decent daemon by setting specific parameters

 * Close the `cli_wallet` and `decentd` binaries and then run `decentd` binary
   with the following arguments:

```
 --seeding-price - how much will be received for each MB of shared data every day, in Decent
 --free-space - space allocated for seeding
 --seeder - your account ID, retrieved in previous step
 --seeder-private-key - the private key of your account (private_wif_key)
 --content-private-key - the el-gamal private key generated in the previous step
 --packages-path - the path to the folder in which you will hold packages
 --rpc-endpoint=127.0.0.1:8091 - optionally specify new listening endpoint, so it will not interfere with gui application
```

 * Example:

```
 ./decentd —seeding-price=5 —free-space=10000 —seeder=1.2.147 —seeder-private-key=5KWqD3VgtamUrq1sM6tK4hBQvJrJHqBsHTJonoJ5TXrsSejWPoH —content-private-key=8350062629259001565868362551941857436696436206897745031831346012489628303440637181214912450434908814625379986214241979043322759883531042603154115677476020 —packages-path=./existing_folder_created_for_packages –rpc-endpoint=127.0.0.1:8091
```

*Notes:*
Be aware of the following:
- `[account-id]` is ID of your account,
- `[private_wif_key]` is corresponding active key,
- `[el_gamal_private_key]` is the generated El-Gamal key,
- `[path]` is a filesystem location with at least `[space]` Megabytes available
- `[price]` is publishing price per MB per day, in Decent.

### Option 2: Start seeding plugin via cli_wallet

 * Execute these commands in the terminal, where `cli_wallet` is running:

```
 import_key type_your_username type_your_private_key
```

 * Please note, that the command above should be used only if your private key
   has not been imported yet. Insert the parameters in the following order
   and fill them with the data:

```
 seeding_startup seeder content-private-key seeder-private-key free-space seeding-price packages-path
```

 * Example:

```
 seeding_startup 1.2.1009 8350062629259001565868362551941857436696436206897745031831346012489628303440637181214912450434908814625379986214241979043322759883531042603154115677476020 5KWqD3VgtamUrq1sM6tK4hBQvJrJHqBsHTJonoJ5TXrsSejWPoH 10000 5 ./existing_folder_created_for_packages
```

### Finalization

 * Wait until the node is selected for seeding
 * Please note that authors prefer seeders with a higher rating
 * The rating is used as a reliability metric and is derived from various
   seeding statistics
 * In regular intervals there will be performed proof-of-custody
   by DECENT network which validates promoted values against
   reality: free size, etc.

# Miner

## Initiation

 To become a miner you need to set some parameters in your `decentd` and `cli_wallet`. To do so, follow next steps. First, prepare your account name and private key, you will use them.
 
 * Start the local node by running:

```
 ./decentd --rpc-endpoint 127.0.0.1:8090
```

 * Start `cli_wallet`, set the password and import the key when running for
 the first time (if you set your account via Decent GO service):

```
 ./cli_wallet -s ws://127.0.0.1:8090
 new>>> set_password <password>
 null
 locked>>> unlock <password>
 null
 unlocked>>> import_key <accountname> <private-key>
 true
```

 * Create miner object with the following prompt:
 
```
 unlocked >>> create_miner <accountname> "url-to-proposal" true
```

 where `"url-to-proposal"` is a url of a web page with your intentions, info about
 your system, …, it may be blank, but, please, take in your mind this is the way how you present yourself to the community.

```
 {
   "ref_block_num": 8335,
   "ref_block_prefix": 760912907,
   "expiration": "2017-05-24T11:45:45",
   "operations": [[
       12,{
         "fee": {
           "amount": "5000000000",
           "asset_id": "1.3.0"
         },
         "miner_account": "1.2.16",
         "url": "decentdev-ejossev",
         "block_signing_key": "DCT7RZAJu7fLM5RS6GujZ8b9EjE3KLUzrXmAAi6QaUeiZTGHEVQXp"
       }
     ]
   ],
   "extensions": [],
   "signatures": [   "20038dc5a699b030204ec3f70150d13c6a7b8a2ecb96aeddfe0927a4969e26ab1818b17f149a5e4def18653626db3cf53b9bfe570adb257455b62c1207da29dacf"
  ]
 }
```

* Check the ID and signing key:

```
 unlocked>>> get_miner <accountname>
 {
   "id": "1.4.xx",
   "miner_account": "1.2.16",
   "last_aslot": 0,
   "signing_key": "DCT7RZAJu7fLM5RS6GujZ8b9EjE3KLUzrXmAAi6QaUeiZTGHEVQXp",
   "vote_id": "0:11",
   "total_votes": 0,
   "url": "some-url",
   "total_missed": 0,
   "last_confirmed_block_num": 0
 }
```

* Now, your miner object is ready.

## Start a miner node

 To make all previous settings run and use them in real, you need to start a miner. To do so, continue with one of the options.

 ### Option 1: Start a miner node in cmd

 * Shut down the wallet `(ctrl-d)`
 * Shut down decentd `(ctrl-c)`
 * Re-launch the miner, now mentioning the new miner 1.4.xx and its keypair:

```
 ./decentd --rpc-endpoint 127.0.0.1:8090 --miner-id "1.4.xx" --private-key
 ["DCT7RZAJu7fLM5RS6GujZ8b9EjE3KLUzrXmAAi6QaUeiZTGHEVQXp", "<private-key>"]
```

### Option 2: Start a miner node in config.ini file

 * Add this line into your `config.ini`:

```
 miner-id = "1.4.xx"
 private-key = ["DCT7RZAJu7fLM5RS6GujZ8b9EjE3KLUzrXmAAi6QaUeiZTGHEVQXp", "<private-key>"]
```
