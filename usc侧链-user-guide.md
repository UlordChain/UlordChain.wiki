
### 一、USC运行环境要求
**操作系统：**\
Usc目前只支持在linux操作系统下运行。\
cpu 4 核 以上\
内存 8 GB 以上\
硬盘 500 GB 以上\
64位linux操作系统 ，建议ubuntu 16.04 以上版本


**JAVA环境：**\
Java 8 JDK linux 64位\
ubuntu可通过如下命令安装jdk（蓝色字体为可直接拷贝执行命令）：\
`$ sudo add-apt-repository ppa:webupd8team/java`\
`$ sudo apt-get update`\
`$ sudo apt-get install oracle-java8-installer`	
 
也可自行下载jdk包，设置好环境变量:[下载路径](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

环境变量设置：
	        `$ vi ~/.profile`\
	        添加如下两行，路径替换为下载的jdk包解压缩后所在的目录:\
	        `export JAVA_HOME=/home/java/jdk1.8.0_171`\
                `PATH="$JAVA_HOME/bin:$PATH"`\

java安装测试：\
`$ java -version`\
`$ javac -version`

***

### 二、USC下载和安装
首先复制下面的usc-bin.tar.gz文件（在以下图标上点击右键->复制），上传到linux服务器。
	
执行解压缩命令, 解压后进入usc-bin目录。\
`$ tar -zxvf usc-bin.tar.gz`\
`$ cd usc-bin`


下载所需的usc jar包：[下载路径](https://github.com/UlordChain/Ulord-Sidechain/releases)
找到想要的版本，如**uscj-core-0.0.2-SNAPSHOT-all.jar**，点击开始下载，
把下载好的jar包上传到**usc-bin/libs**目录中。

***

### 三、USC配置文件
**usc-bin**中的**start-usc.sh**脚本默认启动**testnet**网络，所以包含的配置文件为**config/testnet.conf**，如需要修改配置，可打开此文件进行修改。

	配置nodeId 和 privateKey：
在usc-bin目录下执行以下命令，生成nodeId 和 privateKey：\
		`$ ./genNodeKeyId.sh`
		

	说明：可在genNodeKeyId.sh后添加固定参数，以生成相同的node信息，如：./genNodeKeyId.sh abc 
将生成的nodeId 和 privateKey，复制到testnet.conf中的peer.nodeId和peer.privateKey。\
有多个nodeId配置项，注意此nodeId的配置项位置，如下图：


如要修改区块数据的保存目录，可指定dir为其它目录：
	database {

    # place to save physical storage files
    dir = database/testnet
    # every time the application starts the existing database will be destroyed and all the data will be downloaded from peers again
    # having this set on true does NOT mean that the block chain will start from the last point
    # [true/false]
    reset = false
}

***

### 四、运行usc节点
使用usc-bin包中提供的shell脚本启动：\
    $ start-usc.sh

或直接执行java命令：

	`$ java -Djava.library.path=./libs/ -Dusc.conf.file=./config/usc-testnet.conf -cp ./libs/uscj-core-0.0.2-SNAPSHOT-all.jar co.usc.Start`

说明：java命令执行屏幕会有一些打印输出，start-usc.sh脚本中因为把usc设置为后台运行看不到这些屏幕日志。

***

### 五、检查USC是否已正常运行
* 通过查看进程和端口占用来检查程序是否正常启动  
    `$ ps -ef | grep usc.Start`  
    `$ netstat -anp | grep 58585`
 
* 发送rpc 请求检查usc网络
如果安装了truffle，可通过truffle console连接usc网络输入rpc命令查看
truffle.js配置参考：

    module.exports = {
    networks: {
    usc: {
    host: "localhost",
    port: 58858,
    network_id: "*" // Match any network id
    }
    }
    };

执行命令：

    $ truffle console --network usc
    truffle(usc)> web3.eth.blockNumber		
    （返回最高的区块号）

如果没有安装truffle，可使用curl 命令发送rpc请求。 

    $ curl localhost:58858 -X POST -H "Content-Type: application/json" --data 
    '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
    （此命令也是返回最高的区块号，结果如: {"jsonrpc":"2.0","id":1,"result":"0xa1"}）

* 查看USC日志
也可通过查看usc日志来检查usc是否运行正常。\
在usc-bin目录下通过vi命令或tail命令查看：\
`$ tail -f logs/usc.log`\
或\
`$ vi logs/usc.log`