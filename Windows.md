# ubuntu下编译win32或win64版  
> _Feel free to copy & paste code below._
### 1.安装工具链  

    $ sudo apt-get install g++-mingw-w64-i686 mingw-w64-i686-dev g++-mingw-w64-x86-64 mingw-w64-x86-64-dev  

### 2.生成可执行文件  
32位： 

    $ cd depends  
    $ make HOST=i686-w64-mingw32 -j4  
    $ cd ..  
    $ ./configure --prefix=`pwd`/depends/i686-w64-mingw32 -host=i686-w64-mingw32  
    $ make  

64位：  

    $ cd depends  
    $ make HOST=x86_64-w64-mingw32 -j4  
    $ cd ..  
    $ ./autogen.sh  
    $ ./configure --prefix=`pwd`/depends/x86_64-w64-mingw32  
    $ make  