* mac下安装opencv  
brew install opencv3 --with-contrib --with-static  --with-ffmpeg --c++11 --with-jasper --without-opencl --HEAD   
brew 安装的opencv链接caffe的时候总是有问题，没办法只好手工编译源码
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=./opencv3 -D WITH_IPP=OFF -D BUILD_SHARED_LIBS=NO -D WITH_OPENCL=OFF -D WITH_TBB=OFF -DWITH_OPENEXR=OFF ..   
* 使用pkg-config知道opencv的头文件和库文件所在的位置  
  pkg-config命令是通过查询XXX.pc文件而知道，需要用到一个环境变量PKG_CONFIG_PATH来定位pc文件的位置，可以将PKG_CONFIG_PATH写入环境变量并export出来  
  在使用的时候就可以用pkg-config --cflags --libs opencv 来表示opencv
*  ippicv的问题  
wget  
http://www.mirrorservice.org/sites/dl.sourceforge.net/pub/sourceforge/o/op/opencvlibrary/3rdparty/ippicv/ippicv_macosx_20141027.tgz  
brew edit opencv3  
注释 inreplace buildpath/"3rdparty/ippicv/downloader.cmake",  
  "${OPENCV_ICV_PLATFORM}-${OPENCV_ICV_PACKAGE_HASH}",  
  "${OPENCV_ICV_PLATFORM}"  
然后将ippicv_macosx_20141027.tgz拷贝到/Library/Caches/Homebrew下  
* python install  
  

