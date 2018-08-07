# Ulord Command Guide
注意列示命令的地址不是正确的\
命令参数说明：\
addresses:值为钱包地址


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

5. getblockhash index

6. getblockhashes timestamp

7. getblockheader "hash" ( verbose )

8. getblockheaders "hash" ( count verbose )

9. getchaintips ( count branchlen )

10. getdifficulty	以最小难度的倍数返回工作证明的难度

11. getmempoolinfo

12. getrawmempool ( verbose )

13. getspentinfo

14. gettxout "txid" n ( includemempool )

15. gettxoutproof ["txid",...] ( blockhash )

16. gettxoutsetinfo

17. verifychain ( checklevel numblocks )

18. verifytxoutproof "proof"

***




### **== Control ==**
debug ( 0|1|addrman|alert|bench|coindb|db|lock|rand|rpc|selectcoins|mempool|mempoolrej|net|proxy|prune|http|libevent|tor|zmq|dash|privatesend|instantsend|masternode|spork|keepass|mnpayments|gobject )\
getinfo 					可以获得区块总高度\
help ( "command" )\
stop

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
