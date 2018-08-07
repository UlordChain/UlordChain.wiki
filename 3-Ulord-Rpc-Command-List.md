# Ulord Command Guide
注意列示命令的地址不是正确的\
命令参数说明：\
addresses:值为钱包地址\
txid:交易编号\
index:第index笔输出


### **== Claimtrie ==**
abandonclaim "txid" "ulordaddress" "amount"\
abandonsupport "txid" "ulordaddress" "amount"\
claimname "name" "value" amount\
getclaimbyid\
getclaimsforname\
getclaimsfortx\
getclaimsintrie\
getclaimtrie\
getnameproof\
gettotalclaimednames\
gettotalclaims\
gettotalvalueofclaims\
getvalueforname "name"\
listnameclaims includesuppports activeonly minconf\
supportclaim "name" "claimid" "amount"\
updateclaim "txid" "value" amount

***



### **== Addressindex ==**
1. getaddressbalance 获取指定地址余额

`$ ./ulord-cli getaddressbalance '{"addresses": ["XwnLY9Tf7Zsef8gMGL2fhWA9ZmMjt4KPwg"]}'`

2. getaddressdeltas 获取指定地址的备份地址

`$ ./ulord-cli getaddressdeltas '{"addresses": ["XwnLY9Tf7Zsef8gMGL2fhWA9ZmMjt4KPwg"]}'`

3. getaddressmempool 获取指定地址在内存池信息

`$ ./ulord-cli getaddressmempool '{"addresses": ["XwnLY9Tf7Zsef8gMGL2fhWA9ZmMjt4KPwg"]}'`

4. getaddresstxids 获取指定地址交易id

`$ ./ulord-cli getaddresstxids '{"addresses": ["XwnLY9Tf7Zsef8gMGL2fhWA9ZmMjt4KPwg"]}'`

5. getaddressutxos 获取指定地址未花费交易id

`$ ./ulord-cli getaddressutxos '{"addresses": ["XwnLY9Tf7Zsef8gMGL2fhWA9ZmMjt4KPwg"]}'`


***


### **== Blockchain ==**
1. getbestblockhash 获取最长链的哈希	

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getbestblockhash\
00001665474fee06ccc7d478d9f3a675cb4c179d9b2f979c2cf1d1da6d074bdd` 

2. getblock "hash" ( verbose )	获取有关链进度的详细信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblock 00001665474fee06ccc7d478d9f3a675cb4c179d9b2f979c2cf1d1da6d074bdd`\
`{`\
  `"hash": "00001665474fee06ccc7d478d9f3a675cb4c179d9b2f979c2cf1d1da6d074bdd",`\
  `"confirmations": 1,`\
  `"size": 242,`\
  `"height": 33494,`\
  `"version": 536870912,`\
  `"merkleroot": "90af41582cdc051a9ddcf9f691a7b461c60e335d7a3cf44cb06faf17d09d6839",`\
  `"nameclaimroot": "0000000000000000000000000000000000000000000000000000000000000000",`\
  `"tx": [`\
    `"90af41582cdc051a9ddcf9f691a7b461c60e335d7a3cf44cb06faf17d09d6839"`\
  `],`\
  `"time": 1532744254,`\
  `"mediantime": 1532742822,`\
  `"nonce": "000051c15701fd05960041afa4f16e9c211c47e744c9ec61578cd6d04bb56d31",`\
  `"bits": "1e1b00ef",`\
  `"difficulty": 0.0001446541801175446,`\
  `"chainwork": "0000000000000000000000000000000000000000000000000000000200e7650a",`\
  `"previousblockhash": "00000c9ae18f1014fe6ed360873ab04a9e0b309fe2f07f6941f00a6141dc0b70"`\
`}`


3. getblockchaininfo 获取区块的信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockchaininfo`\
`{`\
  `"chain": "test",`\
  `"blocks": 33494,`\
  `"headers": 33494,`\
  `"bestblockhash": "00001665474fee06ccc7d478d9f3a675cb4c179d9b2f979c2cf1d1da6d074bdd",`\
  `"difficulty": 0.0001446541801175446,`\
  `"mediantime": 1532742822,`\
  `"verificationprogress": 1,`\
  `"chainwork": "0000000000000000000000000000000000000000000000000000000200e7650a",`\
  `"pruned": false,`\
  `"softforks": [`\
    `{`\
      `"id": "bip34",`

4. getblockcount 获得区块高度,即总的区块数

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockcount`\
`33494`

5. getblockhash index 获取某区块的哈希

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockhash 1`\
`0008c57c07d2ebc9ad93cb09b3bbd954f89fe197935a8442d858547e2981fbae`

6. getblockhashes timestamp lowtimestamp 获取时间戳内区块数哈希

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockhashes 1530844335 1530840335`

7. getblockheader "hash" ( verbose ) 获取块头

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockheader 00000d9ea5844233df87b3ee981b3db67dfc3dea78b8e46f9a67d36fcb4c9669`

8. getblockheaders "hash" ( count verbose ) 获取所有块头

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblockheaders 000000011226a8c93dbaad4f18be11e8f198167fd73a50b876247f4ee100635b 6`

9. getchaintips ( count branchlen ) 获取块树中所有已知提示的信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getchaintips`

10. getdifficulty	获取区块的难度，以最小难度的倍数返回工作证明的难度

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getdifficulty`\
`0.0001446541801175446`

11. getmempoolinfo 获取内存池活动状态的详细信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getmempoolinfo`\
`{`\
  `"size": 3,`\
  `"bytes": 677,`\
  `"usage": 3184,`\
  `"maxmempool": 300000000,`\
  `"mempoolminfee": 0.00000000`\
`}`

12. getrawmempool ( verbose ) 获取内存池原始交易

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getrawmempool`\
`[`\
  `"2be0e488bd22b65a6c9f05635ed886cdf4d2bf3a81d207cdf3c29c28e7772820", `\
  `"dde4776439bb25e5b8fe244438a0f9ec652c42d699f0e9bd5f85f1600193715c", `\
  `"35e6eaeb5f0e44b80334a988407529fb19a9742f18cca2d73b13ca1f6831bd62"`\
`]`

13. getspentinfo 获取交易信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getspentinfo '{"txid":"0437cd7f8525ceed2324359c2d0ba26006d92d856a9c20fa0241106ee5a597c9", "index": 0}'`

14. gettxout "txid" "index" ( includemempool ) 查看txid这笔交易index输出的信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli gettxout d1babac0912189f72905a39e3f0528ee693cd3bc1f5636f2762c9dedb7c7215f 1`

15. gettxoutproof ["txid",...] ( blockhash ) 返回一个十六进制编码证明，“txid”包含在一个块中

（NOTE: By default this function only works sometimes. This is when there is anunspent output in the utxo for this transaction. To make it always work,you need to maintain a transaction index, using the -txindex command line option or specify the block in which the transaction is included in manually）

16. gettxoutsetinfo 返回关于未用空的交易输出集的统计信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli gettxoutsetinfo`\
`{`\
  `"height": 33494,`\
  `"bestblock": "00001665474fee06ccc7d478d9f3a675cb4c179d9b2f979c2cf1d1da6d074bdd",`\
  `"transactions": 47545,`\
  `"txouts": 106123,`\
  `"bytes_serialized": 4474498,`\
  `"hash_serialized": "c13a080852c41efa36bf23a303aa48b50ef0cc1814e1b56f8204c42bd26e815f",`\
  `"total_amount": 305180774.42597480`\
`}`

17. verifychain ( checklevel numblocks ) 验证区块

`wdb@ulord:~/UlordChain/src$ ./ulord-cli verifychain`\
`true`

18. verifytxoutproof "proof" 验证交易打包是否进入块

***




### **== Control ==**
1. debug 
(0|1|addrman|alert|bench|coindb|db|lock|rand|rpc|selectcoins|mempool|mempoolrej|net|proxy|prune|http|libevent|tor|zmq|dash|privatesend|instantsend|masternode|spork|keepass|mnpayments|gobject )

2. getinfo 查看ulord基本信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getinfo`\
`{`\
  `"version": 1000000,`\
  `"protocolversion": 70206,`\
  `"walletversion": 10100,`\
  `"balance": 99999.99986440,`\
  `"privatesend_balance": 0.00000000,`\
  `"blocks": 33494,`\
  `"timeoffset": 0,`\
  `"connections": 1,`\
  `"proxy": "",`\
  `"difficulty": 0.0001446541801175446,`\
  `"testnet": true,`\
  `"keypoololdest": 1532672046,`\
  `"keypoolsize": 101,`\
  `"paytxfee": 0.00000000,`\
  `"relayfee": 0.00010000,`\
  `"errors": ""`\
`}`

3. help ( "command" ) 查看命令列表

4. stop 停止挖矿

`wdb@ulord:~/UlordChain/src$ ./ulord-cli stop`\
`Ulord Core server stopping`

***



### **== Dash ==**
getgovernanceinfo\
getpoolinfo\
getsuperblockbudget index\
gobject "command"...\
gobject deserialize 		将Governance Object hex对象反序列化为json格式的字符串\
gobject serialize			将json格式字符串序列化为Governance Object hex对象\
gobject prepare			准备提案，经过6个块确认，得到一个交易id\
gobject submit			提交提案\
gobject count			提案和投票计数\
gobject get <proposal hash>	通过hash获取提案信息\
gobject list					列出提案（可以按有效性和/或对象类型进行过滤）\
gobject getvotes	<proposal hash>		获取提案hash的所有选票（包括旧票）\
gobject getcurrentvotes			获取提案hash的当前（计数）投票（不包括旧票）\
gobject vote-many		由所有masternodes对提案投票（使用masternode.conf设置），因为可能有一个全节点有多个masternode的情况\
gobject vote-conf			通过在ulord.conf中配置的masternode对提案投票\
gobject vote-alias			通过masternode别名投票提案（使用masternode.conf设置）\
gobject diff				列出自上次diff之后的差异\
masternode "command"...\
 help masternode			查看masternode rpc命令\
masternode list			查看主节点列表和状态\
masternode count		查看主节点数量\
masternode current		查看下一个块将给哪个主节点发钱\
masternode genkey		生成主节点私钥\
masternode debug		查看主节点状态\
masternodebroadcast "command"...\
masternodelist ( "mode" "filter" )\
mnsync [status|next|reset]\
privatesend "command"\
sentinelping version\
spork <name> [<value>]\
voteraw <masternode-tx-hash> <masternode-tx-index> <governance-hash> <vote-signal> [yes|no|abstain] <time> <vote-sig>

***



### **== Generating ==**
generate numblocks\
getgenerate					判断是否在采矿\
setgenerate generate ( genproclimit )


***


### **== Mining ==**
getblocktemplate ( "jsonrequestobject" )\
getmininginfo					获得采矿信息\
getnetworkhashps ( blocks height )\
prioritisetransaction <txid> <priority delta> <fee delta>\
submitblock "hexdata" ( "jsonparametersobject" )


***


### **== Network ==**
addnode "node" "add|remove|onetry"\
clearbanned					清除listbanned\
disconnectnode "node" \
getaddednodeinfo dummy ( "node" )		取得新增节点的信息\
getconnectioncount				取得连接数量\
getnettotals\
getnetworkinfo\
getpeerinfo					获取连接node的info\
listbanned					List all banned IPs/Suulords.\
ping\
setban "ip(/netmask)" "add|remove" (bantime) (absolute)\
setnetworkactive true|false


***


### **== Rawtransactions ==**
createrawtransaction [{"txid":"id","vout":n},...] {"address":amount,"data":"hex",...} ( locktime )\
decoderawtransaction "hexstring"\
decodescript "hex"\
fundrawtransaction "hexstring" includeWatching\
getrawtransaction "txid" ( verbose )\
sendrawtransaction "hexstring" ( allowhighfees instantsend )\
signrawtransaction "hexstring" ( [{"txid":"id","vout":n,"scriptPubKey":"hex","redeemScript":"hex"},...] ["privatekey1",...] sighashtype )


***


### **== Util ==**
createmultisig nrequired ["key",...]\
estimatefee nblocks\
estimatepriority nblocks\
estimatesmartfee nblocks\
estimatesmartpriority nblocks\
validateaddress "dashaddress"\
verifymessage "dashaddress" "signature" "message"


***


### **== Wallet ==**
abandontransaction "txid"\
addmultisigaddress nrequired ["key",...] ( "account" )\
backupwallet "destination"\
dumphdinfo\
dumpprivkey "dashaddress"\
dumpwallet "filename"\
encryptwallet "passphrase"\
getaccount "dashaddress"					取得该地址对应的账户\
getaccountaddress "account"					取得该账户收款地址（可能有几个地址）\
getaddressesbyaccount "account"				取得该账户所有地址\
getbalance ( "account" minconf addlockconf includeWatchonly )\
getnewaddress ( "account" )\
getrawchangeaddress\	
getreceivedbyaccount "account" ( minconf addlockconf )		返回包括至少minconf次确认的account的交易的金额\
getreceivedbyaddress "dashaddress" ( minconf addlockconf )	返回某一地址至少minconf次确认的收款金额\
gettransaction "txid" ( includeWatchonly )\
getunconfirmedbalance\
getwalletinfo							获得钱包信息，包含所有账户的钱的总额\
importaddress "address" ( "label" rescan p2sh )\
importelectrumwallet "filename" index\
importprivkey "dashprivkey" ( "label" rescan )			导入私钥\
importpubkey "pubkey" ( "label" rescan )\
importwallet "filename"\
instantsendtoaddress "dashaddress" amount ( "comment" "comment-to" subtractfeefromamount )\
keepass <genkey|init|setpassphrase>\
keypoolrefill ( newsize )\
listaccounts ( minconf addlockconf includeWatchonly)		获得账户名称和余额\
listaddressgroupings						获得挖矿流入地址和找零地址\
listlockunspent\
listreceivedbyaccount ( minconf addlockconf includeempty includeWatchonly)\
listreceivedbyaddress ( minconf addlockconf includeempty includeWatchonly)\
listsinceblock ( "blockhash" target-confirmations includeWatchonly)\
listtransactions    ( "account" count from includeWatchonly)\
listunspent ( minconf maxconf ["address",...] )\
lockunspent unlock [{"txid":"txid","vout":n},...]\
move "fromaccount" "toaccount" amount ( minconf "comment" )	账户内转账\
sendfrom "fromaccount" "todashaddress" amount ( minconf addlockconf "comment" "comment-to" )\
sendmany "fromaccount" {"address":amount,...} ( minconf addlockconf "comment" ["address",...] subtractfeefromamount use_is use_ps )\
sendtoaddress "dashaddress" amount ( "comment" "comment-to" subtractfeefromamount use_is use_ps )\
setaccount "dashaddress" "account"\
settxfee amount\
signmessage "dashaddress" "message"
