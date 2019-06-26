# Account

Interacting with ADAMANT accounts.

## Get Account Information from Address
### Endpoint Format
GET /api/accounts?address={address}

{address} - ADAMANT address

### Description

### Example
http://endless.adamant.im/api/accounts?address=U777355171330060015

### Answer example
`"success":true,"nodeTimestamp":57206567,"account":{"address":"U777355171330060015","unconfirmedBalance":"4379089959566","balance":"4379089959566","publicKey":"a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34","unconfirmedSignature":0,"secondSignature":0,"secondPublicKey":null,"multisignatures":[],"u_multisignatures":[]}`

## Get Account Information
### Endpoint Format
POST /api/accounts/open 

body:
{ "secret": "secret key of account" }

### Description

### Example
http://endless.adamant.im/api/accounts/open
body
{
secret = shift credit run sea order flower tribe invest march govern blanket absorb
}

### Answer example
`"success":true,"nodeTimestamp":57206533,"account":{"address":"U17503614588421099901","unconfirmedBalance":"9900000","balance":"9900000","publicKey":"d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b","unconfirmedSignature":0,"secondSignature":0,"secondPublicKey":null,"multisignatures":null,"u_multisignatures":null}`

## Get Account Balance
### Endpoint Format
GET /api/accounts/getBalance?address={address}
{address} - ADAMANT address

### Description

### Example
http://endless.adamant.im/api/accounts/getBalance?address=U777355171330060015

### Answer example
`success":true,"nodeTimestamp":57206449,"balance":"4379089959566","unconfirmedBalance":"4379089959566`

## Get Account Public Key
### Endpoint Format
GET /api/accounts/getPublicKey?address={address}
{address} - ADAMANT address

### Description

### Example
http://endless.adamant.im/api/accounts/getPublicKey?address=U777355171330060015

### Answer example
`"success":true,"nodeTimestamp":57206705,"publicKey":"a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34"`

## Generate Public Key
### Endpoint Format
POST /api/accounts/generatePublicKey	
body:
{ "secret": "secret key of account" }

### Description

### Example
http://endless.adamant.im/api/accounts/getPublicKey?address=U777355171330060015
body
{
secret = shift credit run sea order flower tribe invest march govern blanket absorb
}
### Answer example
`"success":true,"nodeTimestamp":57206834,"publicKey":"d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b"`

## Get Vote Data Of An Account	
### Endpoint Format
GET /api/accounts/delegates?address={address}

### Description

### Example
http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015

### Answer example
`"success":true,"nodeTimestamp":57206914,"delegates":[{"username":"million","address":"U777355171330060015","publicKey":"a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34","vote":"164061313276223","votesWeight":"37535372230943","producedblocks":98840,"missedblocks":291,"rate":82,"rank":82,"approval":0.37,"productivity":99.71}]`

* _**## Vote Delegates**_ !!!!НЕПОНЯТНО	
### Endpoint Format
PUT /api/accounts/delegates

### Description

### Example

### Answer example
``
# Blocks

## Get Blocks	
### Endpoint Format
GET /api/blocks

### Description

### Example
http://endless.adamant.im/api/blocks

### Answer example
`"success":true,"nodeTimestamp":57207145,"blocks":[{"id":"14783013287707559382","version":0,"timestamp":57207145,"height":9978145,"previousBlock":"17949007041508534651","numberOfTransactions":0,"totalAmount":0,"totalFee":0,"reward":45000000,"payloadLength":0,"payloadHash":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","generatorPublicKey":"cc1ca549413b942029c4742a6e6ed69767c325f8d989f7e4b71ad82a164c2ada","generatorId":"U1467838112172792705","blockSignature":"ef2799f7d56d585c2bb1a7006614f60be3f91cc62557e9a798d16cdb4df32b43cf13e10dc3ae18ecac55c5e35b3ecaa500dc9ddbc6e57fb681f9391073c98405","confirmations":1,"totalForged":"45000000"},{"id":"17949007041508534651","version":0,"timestamp":57207140,"height":9978144,"previousBlock":"14447531306664390379","numberOfTransactions":0,"totalAmount":0,"totalFee":0,"reward":45000000,"payloadLength":0,"payloadHash":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","generatorPublicKey":"464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f","generatorId":"U13474064063586865273","blockSignature":"b6be713a5e619204c68d7a1ae69219d0f81a025c866fb5e0e6a2b3d4cab54bfc3397204ff628f0d5a03e278533f16bf9eda90fe6d49d6d229cfadad693185d06","confirmations":2,"totalForged":"45000000"},....`

## Get Block by Id	
### Endpoint Format
GET /api/blocks/get?id={id}

### Description

### Example
http://endless.adamant.im/api/blocks/get?id=17949007041508534651

### Answer example
`"success":true,"nodeTimestamp":57207240,"block":{"id":"17949007041508534651","version":0,"timestamp":57207140,"height":9978144,"previousBlock":"14447531306664390379","numberOfTransactions":0,"totalAmount":0,"totalFee":0,"reward":45000000,"payloadLength":0,"payloadHash":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","generatorPublicKey":"464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f","generatorId":"U13474064063586865273","blockSignature":"b6be713a5e619204c68d7a1ae69219d0f81a025c866fb5e0e6a2b3d4cab54bfc3397204ff628f0d5a03e278533f16bf9eda90fe6d49d6d229cfadad693185d06","confirmations":20,"totalForged":"45000000"}`

## Get Block by Id	
### Endpoint Format
GET /api/blocks/get?id={id}

### Description

### Example
http://endless.adamant.im/api/blocks/get?id=17949007041508534651

### Answer example
`"success":true,"nodeTimestamp":57207240,"block":{"id":"17949007041508534651","version":0,"timestamp":57207140,"height":9978144,"previousBlock":"14447531306664390379","numberOfTransactions":0,"totalAmount":0,"totalFee":0,"reward":45000000,"payloadLength":0,"payloadHash":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","generatorPublicKey":"464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f","generatorId":"U13474064063586865273","blockSignature":"b6be713a5e619204c68d7a1ae69219d0f81a025c866fb5e0e6a2b3d4cab54bfc3397204ff628f0d5a03e278533f16bf9eda90fe6d49d6d229cfadad693185d06","confirmations":20,"totalForged":"45000000"}`