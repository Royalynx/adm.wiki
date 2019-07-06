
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
POST http://endless.adamant.im/api/accounts/delegates/?address=

body
{
secret = shift credit run sea order flower tribe invest march govern blanket absorzb
}

### Answer example
```
"success":true,"nodeTimestamp":57206533,"account":{"address":"U17503614588421099901","unconfirmedBalance":"9900000","balance":"9900000","publicKey":"d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b","unconfirmedSignature":0,"secondSignature":0,"secondPublicKey":null,"multisignatures":null,"u_multisignatures":null}`
```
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

## Get Blockchain Fee	
### Endpoint Format
GET /api/blocks/get?id={id}

### Description

### Example
http://endless.adamant.im/api/blocks/getFee

### Answer example
`{"success":true,"nodeTimestamp":57421596,"fee":50000000}`

## Get Blockchain Fees Schedule	
### Endpoint Format
GET /api/blocks/getFees

### Description

### Example
http://endless.adamant.im/api/blocks/getFees

### Answer example
`{"success":true,"nodeTimestamp":57421656,"fees":{"send":50000000,"vote":5000000000,"secondsignature":500000000,"delegate":300000000000,"multisignature":500000000,"dapp":2500000000,"old_chat_message":500000,"chat_message":100000,"state_store":100000,"profile_update":5000000,"avatar_upload":10000000}}`

## Get Blockchain Reward Schedule	
### Endpoint Format
GET /api/blocks/getReward	

### Description

### Example
http://endless.adamant.im/api/blocks/getFees

### Answer example
`{"success":true,"nodeTimestamp":57421785,"reward":45000000}`

## Get Total Supply of Lisk Tokens (LSK)	
### Endpoint Format
GET /api/blocks/getSupply

### Description

### Example
http://endless.adamant.im/api/blocks/getSupply

### Answer example
`{"success":true,"nodeTimestamp":57421818,"supply":10192444460000000}`

## Get Blockchain Height	
### Endpoint Format
GET /api/blocks/getHeight

### Description

### Example
http://endless.adamant.im/api/blocks/getHeight

### Answer example
`{"success":true,"nodeTimestamp":57802965,"height":10096917}`

## Get Status of Height, Fee, Milestone, Blockreward and Supply	
### Endpoint Format
GET /api/blocks/getStatus

### Description

### Example
http://endless.adamant.im/api/blocks/getStatus

### Answer example
`{"success":true,"nodeTimestamp":57803194,"broadhash":"4df0bd9e12dfcc56a677b1905c2587de77da119a4c1bfc3b0ac5f2d4644dab94","epoch":"2017-09-02T17:00:00.000Z","height":10096962,"fee":50000000,"milestone":1,"nethash":"bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64","reward":45000000,"supply":10195863335000000}`

## Get Blockchain Nethash
### Endpoint Format
GET /api/blocks/getNethash

### Description

### Example
http://endless.adamant.im/api/blocks/getNethash

### Answer example
`{"success":true,"nodeTimestamp":57803271,"nethash":"bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64"}`

## Get Blockchain Milestone
### Endpoint Format
GET /api/blocks/getMilestone

### Description

### Example
http://endless.adamant.im/api/blocks/getMilestone

### Answer example
`{"success":true,"nodeTimestamp":57803322,"milestone":1}`

## dapps!!!!!!!!!!!!!!!

# Delegates

## Get Delegates
### Endpoint Format
GET /api/delegates 

### Description

### Example
http://endless.adamant.im/api/delegates

### Answer example
`{"success":true,"nodeTimestamp":57803507,"delegates":[{"username":"windows","address":"U1467838112172792705","publicKey":"cc1ca549413b942029c4742a6e6ed69767c325f8d989f7e4b71ad82a164c2ada","vote":"244369366221305","votesWeight":"95971749431146","producedblocks":41144,"missedblocks":458,"rate":1,"rank":1,"approval":0.94,"productivity":98.9},{"username":"safe","address":"U11788972648641670458","publicKey":"7f4697859d3ff3a0196d1092b525a6565f427361406182d6a1f7500f16371a60","vote":"120058529568152","votesWeight":"78367611174451","producedblocks":53030,"missedblocks":39,"rate":2,"rank":2,"approval":0.77,"productivity":99.93},{"username":"athene","address":"U13475604477140514168","publicKey":"e50a0a71f878399c6a14734a759865c521fbafc90ab1f429b1adcabdbf781362","vote":"303327393765701","votesWeight":"69566671792160","producedblocks":57050,"missedblocks":121,"rate":3,"rank":3,"approval":0.68,"productivity":99.79},...`

## Search for Delegates by Username or Part of Username	
### Endpoint Format
GET /api/delegates/search?q={searcCriteria}

### Description

### Example
http://endless.adamant.im/api/delegates/search?q=
Parameters:
q = lyn

### Answer example
`{"success":true,"nodeTimestamp":57803847,"delegates":[{"rank":90,"username":"lynx","address":"U11651572364276578835","publicKey":"ef5e78a3d02e6d82f4ac0c5b8923c1b86185bd17c27c9ac027c20ec62db79a84","vote":"165797091775573","votesWeight":"36998545194578","producedblocks":23778,"missedblocks":81,"approval":1.63,"productivity":99.66,"voters_cnt":12,"register_timestamp":45523238}]}`

## Get Delegates Count
### Endpoint Format
GET /api/delegates/count

### Description

### Example
http://endless.adamant.im/api/delegates/count

### Answer example
`{"success":true,"nodeTimestamp":57804130,"count":254}`

## Get Votes of an Account
### Endpoint Format
GET /api/accounts/delegates/?address={address}

### Description

### Example
http://endless.adamant.im/api/accounts/delegates/?address=U777355171330060015

### Answer example
`{"success":true,"nodeTimestamp":57804471,"delegates":[{"username":"million","address":"U777355171330060015","publicKey":"a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34","vote":"164221631035705","votesWeight":"37589774632580","producedblocks":100020,"missedblocks":295,"rate":85,"rank":85,"approval":0.37,"productivity":99.71}]}`

## Get Voters
### Endpoint Format
GET /api/delegates/voters?publicKey={publicKey}

### Description

### Example
http://endless.adamant.im/api/delegates/voters?publicKey=

Parameters:
publicKey = a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34

### Answer example
`{"success":true,"nodeTimestamp":57804792,"accounts":[{"username":"leg","address":"U12609717384103730908","publicKey":"559418798f67a81b7f893aa8eab1218b9838a6b0bcd2bc8968c6d490ae0d5d77","balance":"506697"},{"username":"thunder","address":"U3247657843720097949","publicKey":"fc7151dcc08bda712c075fbfc524e10828bbbaad56ac4001cd3f5a9b93b2ea27","balance":"507872"},{"username":"hurry","address":"U219166606399485280","publicKey":"9b23f859c4b259e13643f6dfb398435b3d0f753fe4f6cde7266179caec0c9d47","balance":"1583333"},{"username":"point","address":"U13975696065699999144","publicKey":"702cdecddd7c95ad28189dad705d3521c84496055e96c32c87926217c970c437","balance":"1665937"},`

## Enable Forging on Delegate
### Endpoint Format
POST /api/delegates/forging/enable

Parameters:
secret = delegat's secret

### Description

### Example
http://endless.adamant.im/api/delegates/forging/enable

Parameters:
secret= !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

### Answer example
`!!!!!!!!!!!!!!!!!!!!!!!,`

## Disable Forging on Delegate	
### Endpoint Format
POST /api/delegates/forging/disable

Parameters:
secret = delegat's secret

### Description

### Example
http://endless.adamant.im/api/delegates/forging/disable

Parameters:
secret = !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

### Answer example
`!!!!!!!!!!!!!!!!!!!!!!!,`

## Get Forged Amount by Account	
### Endpoint Format
GET /api/delegates/forging/getForgedByAccount?generatorPublicKey={generatorPublicKey}

Parameters:
generatorPublicKey = !!!!

### Description

### Example
http://endless.adamant.im/api/delegates/forging/getForgedByAccount?generatorPublicKey=

Parameters:
generatorPublicKey = 464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f

### Answer example
`{"success":true,"nodeTimestamp":57805414,"fees":"406760119998","rewards":"2765440000000","forged":"3172200119998"}`

## Get Next Forgers
### Endpoint Format
GET /api/delegates/getNextForgers

### Description

### Example
http://endless.adamant.im/api/delegates/getNextForgers

### Answer example
`{"success":true,"nodeTimestamp":57805522,"currentBlock":10097422,"currentBlockSlot":11561104,"currentSlot":11561104,"delegates":["cecf5cfcfbbd735d93fa131f1435a4c7a762a2edb9208d1c66935f646df52924","c0c580c3fb89409f32181fef58935f286f0c1bbf61bd727084ed915b3a4bc95b","605104b21243c75ff43a5329f4ff12138049918d7dad0b159fbcc4ee787824e9","ba2144a120cd97042e421b1ef1a06e6d086f54bfadc63abe6042a0bda1014942","668230127c3aac2e9830f4ac5d54b70d25a7fddf5581b99d38b9cccc1e19fc64","bf4925b8d4236cedb81600a9707c10dda077d10127441643c18d3d1a1ee974b0","4470f11bae27852c148cac25abec1afa82e3dbb10d40b0b7d1e13b6f3ed1ec1b","a7d6eae83e6c2fd5abe2dd4d702b60593227745c20e653987a7c9357283baf2b","d7965c9c6aed5af6ce4f63732f7a21881c2e5e00c0a76f7c504436efb6bb531f","6b2a10001e5cb2ccde96a475c2aea8b0e5be3834bff5b92218ed717e117d07ab"]}`

# Loader

## Get Loading Status
### Endpoint Format
GET /api/loader/status

### Description

### Example
http://endless.adamant.im/api/loader/status

### Answer example
`{"success":true,"nodeTimestamp":57805703,"loaded":true,"now":9978114,"blocksCount":0}`

## Get Synchronization Status
### Endpoint Format
GET /api/loader/status/sync

### Description

### Example
http://endless.adamant.im/api/loader/status/sync

### Answer example
`{"success":true,"nodeTimestamp":57805769,"syncing":false,"blocks":0,"height":10097470,"broadhash":"618c95203334d0b56a008f42ac3cf06dd9a4b3e35e2d77f1c1e7f800715d1f10","consensus":93.02}`

## Get Block Receipt Status	
### Endpoint Format
GET /api/loader/status/ping

### Description

### Example
http://endless.adamant.im/api/loader/status/ping

### Answer example
`{"success":true}`

# Multisignatures!!!!!!!!!!!!!!!!!!!!!!

# Peers

## Get Peers List	
### Endpoint Format
GET /api/peers

### Description

### Example
http://endless.adamant.im/api/peers

### Answer example
`{"success":true,"nodeTimestamp":57806057,"peers":[{"ip":"194.99.21.161","port":36666,"state":2,"os":"linux4.4.0-124-generic","version":"0.4.0","dappid":null,"broadhash":"905dc11b1870832f944b3d6d4c28df693d7e0fe6f2a912d98c47d69ccfd67533","height":10097524,"clock":null,"updated":1562177649965,"nonce":"cjDZpkjQyw6WkB5K"},{"ip":"128.199.82.15","port":36666,"state":2,"os":"linux4.15.0-51-generic","version":"0.5.2","dappid":null,"broadhash":"9cf5ccc134768e460bde21e0c88e2577e1746c53847ca99b7779dfc585424f59","height":10097525,"clock":null,"updated":1562177651582,"nonce":"3I3z1Zyubl8eehFG"},....`

## Get Peer	
### Endpoint Format
GET api/peers/get?ip={ip}&port={port}

### Description

### Example
http://endless.adamant.im/api/peers/get?ip={ip}&port={port}

Parameters:
ip = 194.99.21.161
port = 36666

### Answer example
`{"success":true,"nodeTimestamp":57806271,"peer":{"ip":"194.99.21.161","port":36666,"state":2,"os":"linux4.4.0-124-generic","version":"0.4.0","dappid":null,"broadhash":"0cd20acb1b20a7d6f9682bdfd380520c4db8fbbfe2aaa0cfd67da2d0d1cc76ac","height":10097569,"clock":null,"updated":1562177871319,"nonce":"cjDZpkjQyw6WkB5K"}}`

## Get Peer Version/Build Time	
### Endpoint Format
GET /api/peers/version

### Description

### Example
http://endless.adamant.im/api/peers/version

### Answer example
`{"success":true,"nodeTimestamp":57806410,"build":"","commit":"b07aaf9580dffb5cc95cc65f303f6f1e5fca7d9c","version":"0.5.2"}`

# Signatures

## Get Signature Fees	
### Endpoint Format
GET /api/signatures/fee

### Description

### Example
http://endless.adamant.im/api/signatures/fee

### Answer example
`{"success":true,"nodeTimestamp":57806565,"fee":500000000}`

## Add Second Passphrase !!!!!!!!!!!!!!!!!!!!!!!!	
### Endpoint Format
PUT /api/signatures

### Description

### Example

### Answer example
``
# Transactions

## Get List of Transactions	
### Endpoint Format
GET /api/transactions

### Description

### Example
http://endless.adamant.im/api/transactions

### Answer example
`{"success":true,"nodeTimestamp":57806800,"transactions":[{"id":"12154642911137703318","height":3245671,"blockId":"13885000778367150465","type":8,"timestamp":23284514,"senderPublicKey":"cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6","senderId":"U15423595369615486571","recipientId":"U12777528161244463452","recipientPublicKey":"738a15db24bd055d65a449dee27508708a2c6b8457c3033fb5f389ac0e3b4c9e","amount":0,"fee":100000,"signature":"8c846fbd41b84635283096bb5833745886760776a433bb050505aaf045efb0f97ce69cd9f108dc4e58392bb507848e1e75d6ea203e7c7904881c44d0f61e2901","signatures":[],"confirmations":6852003,"asset":{}},{"id":"5362251992539658442","height":3245671,"blockId":"13885000778367150465","type":8,"timestamp":23284514,"senderPublicKey":"1e214309cc659646ecf1d90fa37be23fe76854a76e3b4da9e4d6b65a718baf8b","senderId":"U7047165086065693428","recipientId":"U471508471603300989","recipientPublicKey":"30ec2627dda47d0681027c5a2f2e1f409fe7dd10fe2f5f29be32c9630ad5c081","amount":0,"fee":100000,"signature":"4cd8c58df1a0ec8b7fd88c7278407a501aa44a8a7e51e8409c1b6be66ff05c2e58483d5419be58d05223556df944ea0a35e674d8bbed805d91dbb5b0a3fa7e04","signatures":[],"confirmations":6852003,"asset":{}},`

## Get List of Transactions	
### Endpoint Format
PUT /api/transactions

Parameters:
recipientId= 
amount = 
secret = 

### Description

### Example
PUT /api/transactions

Parameters:
recipientId= U12777528161244463452
amount = 1
secret = shift credit run sea order flower tribe invest march govern blanket absorzb

### Answer example !!!!!!!!!!!!!!!!!!
``

## Get Transaction		
### Endpoint Format
GET api/transactions/get?id={id}

### Description

### Example
http://endless.adamant.im/api/transactions/get?id=12154642911137703318

### Answer example !!!!!!!!!!!!!!!!!!
`{"success":true,"nodeTimestamp":57807480,"transaction":{"id":"12154642911137703318","height":3245671,"blockId":"13885000778367150465","type":8,"timestamp":23284514,"senderPublicKey":"cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6","senderId":"U15423595369615486571","recipientId":"U12777528161244463452","recipientPublicKey":"738a15db24bd055d65a449dee27508708a2c6b8457c3033fb5f389ac0e3b4c9e","amount":0,"fee":100000,"signature":"8c846fbd41b84635283096bb5833745886760776a433bb050505aaf045efb0f97ce69cd9f108dc4e58392bb507848e1e75d6ea203e7c7904881c44d0f61e2901","signatures":[],"confirmations":6852138,"asset":{}}}`

## Get Specific Unprocessed Transaction		
### Endpoint Format
GET /api/transactions/queued/get?id={id}

### Description

### Example
http://endless.adamant.im/api/transactions/queued/get?id=12154642911137703318

### Answer example !!!!!!!!!!!!!!!!!!
`{"success":false,"nodeTimestamp":57807578,"error":"Transaction not found"}`

## Get Unprocessed Transactions !!!!!!!!!!!!!!!!!!1		
### Endpoint Format
GET /api/transactions/unconfirmed

### Description

### Example
http://endless.adamant.im/api/transactions/unconfirmed

### Answer example !!!!!!!!!!!!!!!!!!
`{"success":false,"nodeTimestamp":57807578,"error":"Transaction not found"}`

## Get Unprocessed Transactions !!!!!!!!!!!!!!!!!!1		
### Endpoint Format
GET /api/transactions/unconfirmed

### Description

### Example
http://endless.adamant.im/api/transactions/unconfirmed

### Answer example !!!!!!!!!!!!!!!!!!
`{"success":false,"nodeTimestamp":57807578,"error":"Transaction not found"}`

# States

## !!!!	
### Endpoint Format
GET /api/states/get?id=

### Description

### Example
http://endless.adamant.im/api/states/get?id=

### Answer example
``