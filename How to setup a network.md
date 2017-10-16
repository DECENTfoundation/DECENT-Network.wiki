# How to setup a network

 The network consists of nodes, decent daemons that interact with each other
 using p2p connectivity.
 The network has a special node, a decent daemon, configured so that it
 generates blocks and keeps the network running, this document describes
 how to do the configuration.
 This special node is called *seed node*.

 ## Config.ini

 We can start by running decentd simply to create the default
 configuration in `~/.decent`.
 Then we can delete all the contents of `~/.decent`,
 except `~/.decent/data/decentd/config.ini` file.
 To prepare the `config.ini` we need to:

 1. Set `seed-node = 127.0.0.1:40000` entry.
 2. Set `" p2p-endpoint = 0.0.0.0:40000 "`. Here we specify the port
    that the other nodes will use to connect to the seed node, which in turn
    will be configured as `"seed-node = 192.168.1.1:40000"` for those nodes.
 3. There is a default generated configuration for private key, we need
    to change it as below. This seems to be hardcoded key in c++ code,
    required to start a new chain.
    ```cpp
    private-key = ["DCT82MTCQVa9TDFmz3ZwaLzsFAmCLoJzrtFugpF72vsbuE1CpCwKy","5JuJbrKZgAATcouJnwpaxPbHMAMDXSgUpQSfxTXzkSUuf cnpTUa"].
    ```
    The key is actually used by default generated genesis.json file, as the key of
    init accounts. Also `"decent"` account has the same key.
 4. Add witness ids, in the section `" ID of witness controlled by this node "`.
    Add 11 entries. Not sure what this means.
    `miner-id = "1.4.1" miner-id = "1.4.2" ... miner-id = "1.4.10" miner-id = "1.4.11"`
 5. Set `enable-stale-production = true`.

 Create genesis file for the testnet with following command
 `./decentd --create-genesis-json ~/genesis-test.json`.
 This will create a genesis file, that lists initial miner accounts, with
 corresponding public keys. This is the key that has to be specified
 in `config.ini`.
 The default generated genesis file defines the following account - decent
 `5JuJbrKZgAATcouJnwpaxPbHMAMDXSgUpQSfxTXzkSUufcnpTUa`

 ## Start the network

 Simply run the decent daemon.
 
 ```sh
 ./decentd --genesis-json ~/genesis-test.json
 ```
 
 This greets with big title, telling that it is starting a new chain.
 On the successful start we see lines such as following:
 
 ```
 “ Generated block #100 with timestamp 2017-05-25T13:36:05 at ... .”
 ```
 
 Seed node decent daemon throws some red errors from time to time, but mostly 
 it's temporary.
 
 ```
 " not producing blocks because node didn’t wake up within 500ms of the slot time ".
 ```

 It sometimes hangs up in ntp on this initial start - if there is no progress
 in like minute or two kill and start again.

 ## Testing

 Start other node (decentd) on the network, configure " ", where 192.168.1.1
 is the IP address of the host running `seed-node = 192.168.1.1:40000`
 the seed node and 40000 is the port that seed node is listening to.
 It's configured with " ". p2p-endpoint
 Start `cli_wallet`, run the command `" "`, it should be around now. `head_block_time`

 ## Up and running

 Right after the network is started we have a network with a single account.
 ```
 decent, 5JuJbrKZgAATcouJnwpaxPbHMAMDXSgUpQSfxTXzkSUufcnpTUa
 ```

 ## Decentdev accounts

 We need to create decentdev accounts manually, by reusing brain keys.

 ```
 vazgen { "brain_priv_key": "UPSPEED RANULAR FILICAL HAZELLY ADZER TUCHUN YARD ATHYMIA NUNLIKE RIDABLE SUETY GEO LENO CORONER GOSLING JUSSORY", "wif_priv_key": "5JtYrTZfPBWGyfnezUJigid5FxohxWibjGihJuPEz1TKVzruYKM", "pub_key": "DCT5qbepojx4qATs12JT1e42Auhq457gaHSrZX2AJrmw3zBu9TUvy" }
 
 hayk { "brain_priv_key": "LIMNITE MIND UNNETHE TRUNCH MOROCCO SERIOUS RELAST UPCROWD PUSTULE FICELLE RISTORI UNLEASH BOAR UNFILED CITHARA BEDAY", "wif_priv_key": "5JRPoVy5ZUX4ZxDyec78Hb7GV1424XnoD3yDKEYTWMqS4JBMB9q", "pub_key": "DCT5w8Hrt92G7hZmZJgMSeZGtW3tQQj8fqsJmrtffnrHyWNY7To7y" }
 
 tigran { "brain_priv_key": "PEPFUL SOREMA VANED HASHER ODACOID TERNERY LOGGIN OMBER MYIASIS POLDAVY BOKARD PODGER REEDEN WIGLIKE FLOOR MALEASE", "wif_priv_key": "5HvAYgTAmKBi5E5BxkS63Kvn1GpSDHW5M4Fd3sbY5N2szZxQKWJ", "pub_key": "DCT56sztaewkFEpoHGpAza4XmyNjxGPcJrXpowm3owHrGyABKH8Ni" }
 
 davit { "brain_priv_key": "RUPA AUTECY INEQUAL AGOGIC NEWSMAN GODET BIRMA FLOC GROPER POTTAGY ROED ACERB BORNING THOW UKE ALTAITE", "wif_priv_key": "5JFu59eMF4AQdx11QhrPchBTdF3WEp7HyMgUxRhmTEW491ofwMT", "pub_key": "DCT5iY4Hdj9oaJY6vGqRSMc2vqyKzrocN4o5ze8BrYBsaQC3CeAjw" }
 
 denis { "brain_priv_key": "STRIVER OGREISM QUISCOS FEDDAN CASSENA BAYBOLT FRAME QUASKY STIR NABAK STYLUS MADWORT TONTINE CORDAGE SADDLER GEBANG", "wif_priv_key": "5KbpFoPWgcsA1MMgnSzxq61GyRoGxCxwXr922HPj7L2Xev7RCob", "pub_key": "DCT6Ria6ZVFHNfFVrh8wBUcDubjRQ2k3UEe4bMnrPsrsaGyKPKkiF" }
 
 peto { "brain_priv_key": "COGHLE GARFISH BENTHOS NARROWY KARRI SAA SAINT GLUTTER BHABAR YEO CHIHFU MUMP JAUNTIE WANED TOCOME CRUOR", "wif_priv_key": "5HuMLNqNsXK27brvpcybYeN4mEWMRKeAPdbgYogrnynEPkspxYD", "pub_key": "DCT666cjm5BGaHeZtsEjy4AUJC4QjMPHv9vtW1LKgGfE2enr1Xicc" }
 ```

 ## Seeder

 The seed node can act as a seeder simultaneously.
 Before the daemon is configured as a seeder, we need to start it and connect to
 it with a cli_wallet. In case the decentd roc-endpoint is configured for
 a non default listening port, `cli_wallet` accepts an argument specifying
 that port `./cli_wallet -sws://127.0.0.1:8091`.
 
 The `cli_wallet` is the only needed to get the account id and the private key
 to be used for seeder configuration.

 ```
 generate_el_gamal_keys { "private_key": "9929825208538904525106109715118390731307867060424773269806671642582808014388431220063738899822276719239811537 373767212483489421362837444007489350876354517." "public_key": "3648917272837948840111820914699156582057756326092170692394831096647015694006097575449253578125567465803655043 496246107225444630380402263661429117826904742." } locked >>> get_account_id decentuser0985 get_account_id decentuser0985 "1.2.1009"
 ```

 Now, we are almost ready to start decent daemon that will serve as a seeder,
 so we need to close the `cli_wallet` and the currently running decent daemon
 instance. But before we start decent daemon again we need to start ipfs
 daemon manually.
 
 ```sh
 ipfs init
 ipfs daemon
 ```
 
 Finally, the decent daemon starts with the following arguments.
 
 ```
 --seeding-price - how much will be received for each MB of shared data every day, in satoshi (1DCT=100000000 satoshi)
 --free-space - space allocated for seeding in MB
 --seeder - your account ID, retrieved above
 --seeder-private-key - your account private key
 --content-private-key - the private key generated above
 --enable-stale-production
 ```

 The example is below.

 ```sh
 ./decentd \
     --seeding-price=1 \
     --free-space=1024 \
     --seeder="1.2.15" \
     --genesis-json ~/genesis-test.json \
     --content-private-key="99198252025389045251061097151183907313078670604247732698066716425828080143884312200637388998 22276719239811537373767212483489421362837444007489350876354517." \ --seeder-private-key="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
     --packages-path = ~/.decent/packages
 ```
