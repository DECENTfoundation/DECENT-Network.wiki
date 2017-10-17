# How to build and use account_creator and account_generator

 ## account_creator

 This tool is being used to create accounts in decentgo.com project.

 ## account_generator

 This tool is being used to generate accounts for `test-net`.

 ```sh
 ./account_generator \ 
     --password=unlock_my_wallet \
     --registrar="userid_registrar" \
     --referrer="userid_referrer" \
     --transfer-amount=1000 \
     --testnet=2
 ```

 Example:
 
 ```sh
 ./programs/account_generator/account_generator \
     --password=1 \
     --registrar="1.2.27" \
     --referrer="1.2.27" \
     --transfer-amount=1000 \
     --testnet=2
 ```
 
 Also, it is possible to add `--skip` attribute (for example `–skip=2000`).
