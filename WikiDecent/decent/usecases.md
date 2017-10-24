# Use Cases

![DECENT flow Diagram](DECENT-flow-diagram.jpg)

## Publishing

Publishing is a process when the new content is stored in the network and
information about it is spread among the community. The detailed process is
as follows:

1. Author creates content in the form of computer files and selects two integers
`n` and `m` such that `n>m>2`.

2. Author’s application generates unique AES key and encrypts part of the content
that is not “free to read”.

3. Author’s application selects distribution protocol - currently bittorrent with
distributed tracker is the only supported protocol, but more are in roadmap - and
creates distribution package containing the free to read and encrypted content.

4. Author’s application splits the encryption key into `n` shares, such that `m`
shares are required to retrieve the key. 

5. Author’s application finds n suitable publishers. One of the possibilities
is to utilize DHT Kademlia network and crawl the network for nodes that are
ready to store content of given size while minimizing  the distance between
the torrent info hash and node IDs. 

6. Author’s application encrypts the `n` shares created in step 4 with public
keys of the `n` publishers, assigning one share to one publisher. 

7. Author’s application instructs publishers’ nodes to download the content
and at the same time.

8. Author’s application generates the content submit transaction.
The transaction will contain all content metadata, such as title,
synopsis or tags, and network relevant data such as validity, price,
list of publishers, and list of shares encrypted for each selected publisher. 

9. The publishing fee is deducted from author’s account. This fee is used
to pay publishers for providing storage. It also acts as anti-spam prevention.
Publishing large amount of content will soon become expensive.

10. The publishers, will download the content and issue proof-of-retrievability
transaction to confirm the content has been successfully published.

## Buying

Buying is the process when the consumer decides to buy published content. It has
form of a contract, starting with promise-to-pay, and ended with payment from the
consumer to the author when the publisher was provably delivered the content. The
detailed procedure is as follows:

1. The consumer selects content she wishes to buy and her application downloads
the distribution package using the chosen protocol, i.e. forming the magnet link
using the info hash and download using bittorrent with distributed tracker. 

2. The consumer’s application generates request-to-buy transaction. This transaction
will effectively block the required amount of tokens from her account.

3. The publishers’ nodes see the request-to-buy in the blockchain. They will decrypt
the respective share (from the  content_submit transaction) with their private key,
and encrypt it again with consumer’s public key.

4. The publishers’ nodes will generate delivery keys transaction, containing
the share encrypted with consumer’s key and proof-of-delivery. 

5. When there are enough shares delivered through blockchain:

    a. the miner will pay to the author from the reserved amount, and assign
    part of the newly generated tokens to the publishers for providing the keys; and

    b. the consumer will decrypt the shares with her private key,
    reconstruct the decryption key and decrypt the content. 

6. Finally, the consumer can rate the content, by submitting rating transaction
into the blockchain. These transactions can be collected by different rating and classification engines and used to generate various recommendation for
the consumers.

## Mining

When the miner generates the block using PoS, she will: 

1. Verify all transactions, including proof-of-retrievability and
proof-of-delivery. 

2. Distribute payments to the author (see buying process).

3. From the publishing fee distribute payments to the publishers
based on the stored content( the proof-of-retrievability).

4. From the newly generated tokens distribute payments to the publishers
based on the delivered keys (see buying process).

5. Keep part of the distributed tokens to herself.

