# **ubuntu16.04上用docker封装ulord全节点**

> _Feel free to copy & paste code below._


1.在ubuntu16.04上安装docker 二选一

方法一：从apt源安装docker.io，但是版本比较旧。

`sudo apt-get install docker.io -y`

方法二：使用官方提供的安装脚本，可以安装最新的docker，推荐使用这种安装方式。

`sudo apt-get install curl -y`

`sudo curl -sSL https://get.docker.com/ | sh`

***

2.安装docker-compos

2.1  运行以下命令下载最新版本的docker-compose：

`sudo curl -L https://github.com/docker/compose/releases/download/1.6.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`

***

3.用docker去封装

3.1 去github在克隆docker_ulord代码

`sudo apt-get install git -y`

`sudo git clone https://github.com/fabius8/docker_ulord.git`

3.2 docker部署

方式一：手动部署

`cd docker_ulord `

编译    `docker build -t ulord:master .`

运行全节点    

`docker run -d -p 19887:19887 -p 19889:19889 --name ulord -v `pwd`/ulordcore:/root/.ulordcore ulord:master`

方式二： 一键部署 

`cd docker_ulord `

`vim docker-compose.yml`

将version后的3改为2


`cd docker_ulord`

启动全节点  `docker-compose up -d`

***

4 其他

4.1 进入docker容器 调用全节点rpc命令

`docker exec -it ulord /bin/bash`

`cd /ulordchain/src`

或

`docker ps -a`

`docker exec -it  CONTAINER ID /bin/bash`

`cd /ulordchain/src`

4.2 查看日志

`sudo tail -f /root/.ulordcore/debug.log`

4.3退出容器  
 
`exit`

4.4  导入钱包

请将 wallet.dat 放入 ./ulord core/下面

4.5 RPC

RPC 端口 19887

4.5 全节点停止 
  
 方式一  ： 关闭 `docker stop ulord`
                 
方式二：    `docker-compose stop`
