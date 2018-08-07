



**介绍**

Ucenter服务器，是用于对主节点进行证书管理的服务器。主节点用户通过网站，在中心服务器注册为主节点；当节点启动时，或者主节点更新自己的主节点证书时，需要访问Ucenter，发送信息，然后下载自己的证书 或者更新ucenter 公钥。


***


**Ucenter 工作流程介绍**

节点可以通过两种方式获取证书 ,被签名消息(地址，到期日期)，和ucenter公钥 。

第一种通过ucenter 网络自动获取。 \
第二种 通过配置文件读取用户在配置文件中手工配置的证书。

ulordd节点启动，读配置文件 通过 配置文件\
       ucenterfirst=1(默认) 网络获取优先，如果网络获取成功将忽略配置文件中配置。\
       ucenterfirst=0 配置文件优先，将优先读取配置文件中的配置。不从网络获取。
  
如果证书即将到期，而用户的配置文件没有更新，自动从ucenter 获取新的配置。**证书一般12个月（主节点证书有效期 ？？）,  在UCenter上面 提前三天生成主节点的证书，供用户读取。** 

首先，通过配置文件ucenter.ini读取 端口，mysql配置，以及ucenter私钥，ucenter公钥；

然后，打开tcpserver服务，默认监听端口5009；访问mysql数据库，读取已注册主节点列表数据保存至内存中，至此服务器准备结束。

当收到节点的证书请求，会先访问内存，查看是否此地址消息，如果内存没有或者已有数据已经超过一定时间，则会重新访问数据库，并更新内存数据。然后将查询到的主节点信息，打包成数据包并用ucenter私钥进行签名；回发数据包。


***




**Ucenter**   ulord_master **数据库说明**


|    列名称   |     说明     |                      备注                      |      类型与默认值      |
|:-----------:|:------------:|:----------------------------------------------:|:----------------------:|
|     addr    |   Ulord地址  | 锁定的押金的地址，此项必填                     | char(50)  DEFAULT NULL |
|    amount   |   押金数额   | 10000，可以不用显示在注册界面， 由交易ID可确认 | bigint(20) DEFAULT 0   |
|     txid    |  Ulord交易ID | 代表押金的那笔交易的交易ID， 此项必填          | char(100) DEFAULT NULL |
|    outid    |   交易index  | 代表押金的那笔交易的交易哪一笔输出， 此项必填  | int(4)DEFAULT 0        |
|   hostname  |   主机名称   | 主节点主机名，选填                             | char(50)  DEFAULT NULL |
|      ip     |    IP地址    | 主节点公网IP，必填                             | char(50)  DEFAULT NULL |
|  validflag  | 有效标志位   | 0为无效标志，1为有效， 不由用户填写            | int(11)   DEFAULT 0    |
|  validdate  | 签证的有效期 | validflag=1 有效 必填                          | bigint(20)  DEFAULT 0  |
| certificate |     证书     | validflag=1 有效                               | char(50)  DEFAULT NULL |
|   revser1   |     保留     |                                                | char(50)  DEFAULT NULL |



***




签证的原始消息大于64byte.   格式如下  \
"addr1 。validdate 。 ulord founder issue"

| ulord_master | CREATE TABLE `ulord_master` (

  `id_index` int(4) NOT NULL AUTO_INCREMENT,

  `addr` varchar(50) NOT NULL,

  `amount` bigint(20) DEFAULT '10000',

  `txid` varchar(100) NOT NULL,

  `outid` int(4) NOT NULL,

  `hostname` varchar(50) NOT NULL,

  `ip` varchar(50) NOT NULL,

  `validflag` int(11) NOT NULL DEFAULT '0',

  `validdate` bigint(20) DEFAULT '0',

  `certificate` varchar(50) DEFAULT NULL,

  `servertype` varchar(50) DEFAULT NULL,

  `revser1` varchar(50) DEFAULT NULL,

  `revser2` varchar(50) DEFAULT NULL,

  `revser3` varchar(50) DEFAULT NULL,

  PRIMARY KEY (`id_index`),

  UNIQUE KEY `hostname` (`hostname`),

  UNIQUE KEY `ip` (`ip`),

  UNIQUE KEY `coin` (`txid`,`outid`)

) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=latin1 |


***


**ulord_score  ulord分值表:**

| addr      | Ulord地址       | 锁定的押金的地址，此项必填 | char(50)  DEFAULT NULL |
|-----------|-----------------|----------------------------|------------------------|
| uosname   | uos链的名称     | 必填 用户发uos奖励         | char(12)  DEFAULT NULL |
| uospubkey | uos链的个人公钥 | 必填用来验证用户签名的数据 | char(50)  DEFAULT NULL |
| disksize  | 硬盘大小        | 可以不用显示在注册界面     | int(11)   DEFAULT 0    |
| netsize   | 网络带宽        | 可以不用显示在注册界面     | int(11)   DEFAULT 0    |
| cpusize   | CPU频率         | 可以不用显示在注册界面     | int(11)   DEFAULT 0    |
| ramsize   | 内存大小        | 可以不用显示在注册界面     | int(11)   DEFAULT 0    |
| score     | 分数            | 可以不用显示在注册界面     | int(11)   DEFAULT 0    |



***




| ulord_score | CREATE TABLE `ulord_score` (

  `id_index` int(4) NOT NULL AUTO_INCREMENT,

   `uosname`   varchar(12) NOT NULL,
 
   `uospubkey`   varchar(50) NOT NULL,
 
  `addr` varchar(50) NOT NULL,

  `disksize` int(11) NOT NULL DEFAULT '0',

  `netsize` int(11) NOT NULL DEFAULT '0',

  `cpusize` int(11) NOT NULL DEFAULT '0',

  `ramsize` int(11) NOT NULL DEFAULT '0',

  `score` int(11) NOT NULL DEFAULT '0',

   PRIMARY KEY (`id_index`),

) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=latin1 |


***



**三 Ucenter 搭建流程**




