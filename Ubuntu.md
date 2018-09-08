> _Feel free to copy & paste code below._
# Building UlordChain
### Build on Ubuntu(16.04 LTS)
`git clone https://github.com/UlordChain/UlordChain.git`  
  
Install dependency

    $ sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
    $ sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev  
    $ libboost-test-dev libboost-thread-dev  
    $ sudo apt-get install software-properties-common  
    $ sudo add-apt-repository ppa:bitcoin/bitcoin  
    $ sudo apt-get update  
    $ sudo apt-get install libdb4.8-dev libdb4.8++-dev 
    $ sudo apt-get install libminiupnpc-dev  
    $ sudo apt-get install libzmq3-dev  

### QT 5, for GUI 
 
    $ sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler    
### optional 
 
    $ sudo apt-get install libqrencode-dev
  
Configure and build 

    $ ./autogen.sh   
    $ ./configure  
    $ make -j(number of threads)
 
Run 

    $ cd src && ./ulordd -daemon   
 
You can use **$ ./ulord-cli help**  to obtain Ulord's commands.

    $  ./ulord-cli help 

ubuntu18.04  compile  refer to
https://github.com/bitcoinxt/bitcoinxt/pull/399/commits/59c2f5038967a1c420092adaf4f7143fa7360e2a