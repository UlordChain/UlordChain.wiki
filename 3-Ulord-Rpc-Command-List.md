# Ulord Command Guide
> _Feel free to copy & paste code below._\
注意列示命令的地址不一定是正确的\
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

5. & 启动守护进程

`wdb@ulord:~/UlordChain/src$ ./ulordd &`\
`[1] 54804`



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
1. generate numblocks 立即启动nblocks

`wdb@ulord:~/UlordChain/src$ ./ulordd generate 11`

2. getgenerate 判断是否在采矿

`wdb@ulord:~/UlordChain/src$ ./ulord-cli  getgenerate`\
`false`

3. setgenerate generate ( genproclimit ) 开始挖矿\
设置10个线程挖矿

`wdb@ulord:~/UlordChain/src$ ./ulord-cli setgenerate true 10`\
`wdb@ulord:~/UlordChain/src$ `\
`wdb@ulord:~/UlordChain/src$ top`\
`top - 15:49:51 up 14 days,  4:46,  3 users,  load average: 7.68, 2.54, 0.90`\
`Tasks: 295 total,   1 running, 294 sleeping,   0 stopped,   0 zombie`\
`%Cpu(s):  0.1 us,  0.0 sy, 41.7 ni, 58.2 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st`\
`KiB Mem : 32939152 total,  6746904 free,   321504 used, 25870744 buff/cache`\
`KiB Swap:        0 total,        0 free,        0 used. 32083064 avail Mem `\
\
  `PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND`\
`54804 wdb       20   0 2879832  85576  23264 S  1003  0.3  16:00.30 ulordd`\
`45893 hml       20   0  986696  90036  15964 S   0.3  0.3  46:01.97 mongod`\
    `1 root      20   0   37772   5824   4068 S   0.0  0.0   0:13.05 systemd`

**停止挖矿**\
wdb@ulord:~/UlordChain/src$ ./ulord-cli setgenerate false


***


### **== Mining ==**
1. getblocktemplate ( "jsonrequestobject" ) 获取块模块

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getblocktemplate`

2. getmininginfo	获得采矿信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli  getmininginfo`\
`{`\
  `"blocks": 33494,`\
  `"currentblocksize": 1677,`\
  `"currentblocktx": 3,`\
  `"difficulty": 0.0001446541801175446,`\
  `"errors": "",`\
  `"genproclimit": 10,`\
  `"networkhashps": 2782.872323622324,`\
  `"pooledtx": 3,`\
  `"testnet": true,`\
  `"chain": "test",`\
  `"generate": false`\
`}`

3. getnetworkhashps ( blocks height ) 获取某个块网络速度

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getnetworkhashps 1 `\
`781.5018867924529`

4. prioritisetransaction <txid> <priority delta> <fee delta> 设置这笔交易打包进块的优先级

`wdb@ulord:~/UlordChain/src$ ./ulord-cli prioritisetransaction "txid" 0.0 10000` 

5. submitblock "hexdata" ( "jsonparametersobject" ) 提交块

`wdb@ulord:~/UlordChain/src$ ./ulord-cli submitblock "mydata"`


***


### **== Network ==**
1. addnode "node" "add|remove|onetry"  从addnode列表中添加或删除节点，或尝试连接一个节点一次

`wdb@ulord:~/UlordChain/src$ ./ulord-cli adddnode “192.168.0.6:9888” ”onetry”`

2. clearbanned 清除listbanned，清除所有被禁止的IP

`wdb@ulord:~/UlordChain/src$ ./ulord-cli clearbanned`

3. disconnectnode "node"  断开节点

`wdb@ulord:~/UlordChain/src$ ./ulord-cli disconnectnode “192.168.0.6:9888”`

4. getaddednodeinfo dummy ( "node" ) 取得新增节点的信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getaddednodeinfo true`\
`wdb@ulord:~/UlordChain/src$ ./ulord-cli getaddednodeinfo true "192.168.0.201"`

5. getconnectioncount 取得连接数量,返回连接数

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getconnectioncount`\
`8`

6. getnettotals 返回有关网络流量的信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getnettotals`\
`{`\
  `"totalbytesrecv": 292769,`\
  `"totalbytessent": 1699547,`\
  `"timemillis": 1533630560581,`\
  `"uploadtarget": {`\
    `"timeframe": 86400,`\
    `"target": 0,`\
    `"target_reached": false,`\
    `"serve_historical_blocks": true,`\
    `"bytes_left_in_cycle": 0,`\
    `"time_left_in_cycle": 0`\
  `}`\
`}`

7. getnetworkinfo 返回网络的各种状态信息

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getnetworkinfo`\
`{`\
  `"version": 1000000,`\
  `"subversion": "/Ulord Core:1.0.0/",`\
  `"protocolversion": 70206,`\
  `"localservices": "0000000000000005",`\
  `"timeoffset": 0,`\
  `"connections": 2,`\
  `"networks": [`\
    `{`\
      `"name": "ipv4",`\
      `"limited": false,`\
      `"reachable": true,`\
      `"proxy": "",`\
      `"proxy_randomize_credentials": false`

8. getpeerinfo	获取连接node的info,将每个连接的网络节点的数据作为json数组对象返回

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getpeerinfo`\
`[`\
  `{`\
    `"id": 2,`\
    `"addr": "10.186.11.194:19888",`\
    `"addrlocal": "10.186.11.223:42420",`\
    `"services": "0000000000000005",`\
    `"relaytxes": true,`\
    `"lastsend": 1533630784,`\
    `"lastrecv": 1533630779,`\
    `"bytessent": 3642,`\
    `"bytesrecv": 4021,`\
    `"conntime": 1533627178,`\
    `"timeoffset": 0,`\
    `"pingtime": 0.000956,`\
    `"minping": 0.000332,`\
    `"version": 70206,`\
    `"subver": "/Ulord Core:1.0.0/",`\
    `"inbound": false,`\
    `"startingheight": 33494,`\
    `"banscore": 0,`\
    `"synced_headers": 33494,`\
    `"synced_blocks": 33494,`\
    `"inflight": [`\
    `],`\
    `"whitelisted": false`\
  `}`\
`]`

9. listbanned 列出全部被禁的ip和节点

`wdb@ulord:~/UlordChain/src$ ./ulord-cli listbanned`\
`[`\
`]`

10. ping 请求ping发送到所有其他节点，以测量ping时间

`wdb@ulord:~/UlordChain/src$ ./ulord-cli ping`

11. setban "ip(/netmask)" "add|remove" (bantime) (absolute) 从禁用列表增加/删除

`wdb@ulord:~/UlordChain/src$ ulord-cli setban "192.168.0.6" "add" 86400 `\
`wdb@ulord:~/UlordChain/src$ ulord-cli setban "192.168.0.0/24" "add"`

12. setnetworkactive true|false




***


### **== Rawtransactions ==**
1. createrawtransaction 创建交易

`wdb@ulord:~/UlordChain/src$ ./ulord-cli createrawtransaction "[{\"txid\":\"id\",\"vout\":0}]" "{\"address\":0.01}" `\
`wdb@ulord:~/UlordChain/src$ ./ulord-cli createrawtransaction "[{\"txid\":\"id\",\"vout\":0}]" "{\"data\":00010203\"}"` 

2. decoderawtransaction "hexstring" 解密交易  返回表示序列化的十六进制编码事务的JSON对象

`wdb@ulord:~/UlordChain/src$ ./ulord-cli decoderawtransaction "hexstring"`

3. decodescript "hex" 解码十六进制编码脚本

`wdb@ulord:~/UlordChain/src$ ./ulord-cli decodescript "hexstring"`

4. fundrawtransaction "hexstring" includeWatching 将原始十六进制地址转换为base58 pubkeyhash地址

5. getrawtransaction "txid" ( verbose ) 返回原始交易数据

6. sendrawtransaction "hexstring" ( allowhighfees instantsend ) 提交原始交易到本地节点和网络



7. signrawtransaction "hexstring" ( [{"txid":"id","vout":n,"scriptPubKey":"hex","redeemScript":"hex"},...] ["privatekey1",...] sighashtype )





***


### **== Util ==**
1. createmultisig nrequired ["key",...] 1.创建一个需要m个密钥的n个签名的多签名地址

2. estimatefee nblocks 估计交易开始所需的大约每千字节费用

`wdb@ulord:~/UlordChain/src$ ./ulord-cli estimatefee 7`\
`-1`

3. estimatepriority nblocks 估计零收费交易需要在nblocks块内开始确认的大致优先级

`wdb@ulord:~/UlordChain/src$ ./ulord-cli estimatepriority 8`\
`-1`

4. estimatesmartfee nblocks 估计交易开始所需的大约每千字节费用

`wdb@ulord:~/UlordChain/src$ ./ulord-cli estimatesmartfee 1000`\
`{`\
  `"feerate": -1,`\
  `"blocks": 1000`\
`}`

5. estimatesmartpriority nblocks 估计零收费交易需要开始的大致优先级

`wdb@ulord:~/UlordChain/src$ ./ulord-cli estimatesmartpriority 888`\
`{`\
  `"priority": -1,`\
  `"blocks": 888`\
`}`

6. validateaddress "dashaddress" 返回有关校检信息



7. verifymessage "dashaddress" "signature" "message"





***


### **== Wallet ==**
1. abandontransaction "txid" 将电子钱包交易标记为已放弃

`wdb@ulord:~/UlordChain/src$ ./ulord-cli abandontransaction
"1075db55d416d3ca199f55b6084e2115b9345e16c5cf302fc80e9d5fbf5d48d"`

2. addmultisigaddress nrequired ["key",...] ( "account" ) 在电子钱包中添加必须签署的多重签名地址

`wdb@ulord:~/UlordChain/src$ ./ulord-cli addmultisigaddress 2 "[\"Xt4qk9uKvQYAonVGSZNXqxeDmtjaEWgfrs\",\"XoSoWQkpgLpppPoyyzbUFh1fq2RBvW6UK1\"]"`

3. backupwallet "destination" 将当前的钱包文件安全地拷贝到目的地，这可以是目录或文件名的路径\
"backup.dat"为钱包文件

`wdb@ulord:~/UlordChain/src$ ./ulord-cli backupwallet "backup.dat"`

4. dumphdinfo 显示对应于“地址”的私钥

`./ulord-cli dumpprivkey “myaddress”`\
`./ulord-cli dumpprivkey “mykey”`

5. dumpprivkey "dashaddress" 

6. dumpwallet "filename" 以人类可读的格式转储所有钱包钥匙

7. encryptwallet "passphrase"

8. getaccount "dashaddress" 取得该地址对应的账户

`./ulord-cli getaccount "uQcLoY5UxNEZwCgtP6wdsWcA4JHWcfFqJq"`

9. getaccountaddress "account"	取得该账户收款地址（可能有几个地址）\
kkkk为账户名

`./ulord-cli getaccountaddress "kkkk"`

10. getaddressesbyaccount "account" 取得该账户所有地址\
kkkk为账户名

`./ulord-cli getaddressesbyaccount "kkkk"`

11. getbalance ( "account" minconf addlockconf includeWatchonly ) 如果未指定帐户，则返回服务器的总可用余额

`wdb@ulord:~/UlordChain/src$ ./ulord-cli  getbalance`\
`99999.99986440`\
`wdb@ulord:~/UlordChain/src$ ./ulord-cli  getbalance "kkkk"`\
`0.00000000`

12. getnewaddress ( "account" ) 返回一个用于接收付款的新的Qtum地址

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getnewaddress`\
`ugAm2jZrqj8MieotHRBf281EuddxHQXnPG`

13. getrawchangeaddress	返回一个新的Qtum地址，用于接收更改

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getrawchangeaddress`\
`uTbRFHtN9LjDFTeiKXrgm9ZrGxpUGsUK8u`

14. getreceivedbyaccount "account" ( minconf addlockconf ) 返回包括至少minconf次确认的account的交易的金额

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getreceivedbyaccount "kkkk"`\
`0`

15. getreceivedbyaddress "dashaddress" ( minconf addlockconf )	返回某一地址至少minconf次确认的收款金额

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getreceivedbyaddress "uQcLoY5UxNEZwCgtP6wdsWcA4JHWcfFqJq"`\
`0`

16. gettransaction "txid" ( includeWatchonly ) 获取有关电子钱包交易的详细信息

17. getunconfirmedbalance 返回服务器的未确认余额

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getunconfirmedbalance`\
`0.00000000`

18. getwalletinfo 获得钱包信息，包含所有账户的钱的总额

`wdb@ulord:~/UlordChain/src$ ./ulord-cli getwalletinfo`\
`{`\
  `"walletversion": 10100,`\
  `"balance": 99999.99986440,`\
  `"unconfirmed_balance": 0.00000000,`\
  `"immature_balance": 0.00000000,`\
  `"txcount": 4,`\
  `"keypoololdest": 1532672046,`\
  `"keypoolsize": 108,`\
  `"keys_left": 99,`\
  `"paytxfee": 0.00000000`\
`}`

19. importaddress "address" ( "label" rescan p2sh )

20. importelectrumwallet "filename" index

21. importprivkey "dashprivkey" ( "label" rescan ) 导入私钥

22. importpubkey "pubkey" ( "label" rescan )

23. importwallet "filename"

24. instantsendtoaddress "dashaddress" amount ( "comment" "comment-to" subtractfeefromamount )

25. keepass <genkey|init|setpassphrase>

26. keypoolrefill ( newsize )

27. listaccounts ( minconf addlockconf includeWatchonly) 获得账户名称和余额

28. listaddressgroupings 获得挖矿流入地址和找零地址

29. listlockunspent

30. listreceivedbyaccount ( minconf addlockconf includeempty includeWatchonly)

31. listreceivedbyaddress ( minconf addlockconf includeempty includeWatchonly)

32. listsinceblock ( "blockhash" target-confirmations includeWatchonly)

33. listtransactions    ( "account" count from includeWatchonly)

34. listunspent ( minconf maxconf ["address",...] )

35. lockunspent unlock [{"txid":"txid","vout":n},...]

36. move "fromaccount" "toaccount" amount ( minconf "comment" )	账户内转账

37. sendfrom "fromaccount" "todashaddress" amount ( minconf addlockconf "comment" "comment-to" )

38. sendmany "fromaccount" {"address":amount,...} ( minconf addlockconf "comment" ["address",...] subtractfeefromamount
use_is use_ps )

39. sendtoaddress "dashaddress" amount ( "comment" "comment-to" subtractfeefromamount use_is use_ps )

40. setaccount "dashaddress" "account"

41. settxfee amount

42. signmessage "dashaddress" "message"
