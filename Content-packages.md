Each content has to be delivered in standard package. There are two package formats supported.

## Option 1 - universal digital data delivery

The package consist of one root directory, which contains two files and one sub directory:

`<packagename>` - the root directory  
` \- content.zip.aes` - the encrypted package content  
` \- content.cus` - custody signatures  
` \- Samples` - directory that can contain free samples of the content. This directory is optional

`content.zip.aes`
This file is aes encrypted zip file, containing all content data. The internal structure is application specific, can be single file as well as rich directory structure. It is mandatory in the package. 

`content.cus `
This file is created from <packagename>.zip.aes file with custodyutils library. Contains short signatures required for proof of retrievability. It is mandatory in the package.

`Samples`
This directory contain samples of the content. Exact format is application specific, can be single file as well as rich directory structure. It is optional in the package. The existence of the samples is reflected in the content_submit operation.
The GUI wallet will use the following files in the samples directory:
`front.jpg`
`back.jpg`
`screen-XX.jpg`
`sample.pdf`
This information, if downloaded, can be displayed by the wallet in the detailed content listing. 



### Package name
Package name is the RIPEMD160 hash of the content.zip.aes file. 

## Option 2 - online media delivery
This format is optimized for online delivery, on trusted seed nodes, therefore custody signatures file is not included.
The package consist one root directory, which contains two files and one sub directory:

`<packagename>` - the root directory  
` \- content.<track#>.<suffix>.aes` files - the encrypted package content  
` \- Samples` - directory that can contain free samples of the content. This directory is optional

`content.<track#>.<suffix>.aes`
This file is aes encrypted content file, e.g. `movie.mp4`. When multiple files are used, they are named using schema `content.<track#>.<suffix>.aes`, e.g. `content.1.mp4.aes` or `content.6.mp3.aes`. At least one file is required in the package. The content file can be streamable, what shall be indicated in the metadata (synopsis). 

`Samples`
This directory contain samples of the content. Exact format is application specific, can be single file as well as rich directory structure. It is optional in the package. The existence of the samples is reflected in the content_submit operation.
