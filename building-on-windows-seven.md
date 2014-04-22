* install mingw/msys idealy in 64 bits
* create a dedicated directory /work/slowlibs
* download qt4 and compile it, install it in /work/slowlibs/qt4. In order for this to work you need to create a qt.conf in bin
* download and compile opencv, install in /work/slowlibs
* download ffmpeg, install in /work/slowlibs (./configure --prefix=/work/slowlibs), you may need to have the coreutils (mingw-get install msys-coreutils)
* download and install libjpeg,libpng and zlib in /work/slowlibs

* define QTDIR : export QTDIR=/work/slowlibs/qt4

* run cmake : cmake -G "MSYS Makefiles" ../slowmoVideo/src
