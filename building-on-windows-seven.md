* install mingw/msys idealy in 64 bits
* create a dedicated directory `/work/slowlibs`
* download qt4 and compile it, install it in `/work/slowlibs/qt4`. In order for this to work you need to create a qt.conf in bin
* download and compile opencv, install in /work/slowlibs
* download ffmpeg, install in /work/slowlibs ( `./configure --prefix=/work/slowlibs`), you may need to have the coreutils (`mingw-get install msys-coreutils`)
* download and install libjpeg,libpng and zlib in `/work/slowlibs`

* define QTDIR : `export QTDIR=/work/slowlibs/qt4`
* define FFMPEG :  `export FFMPEGDIR=/work/slowlibs`
* run cmake : `cmake -G "MSYS Makefiles" ../slowmoVideo/src  -DOpenCV_DIR=/work/slowlibs/opencv`
when compiling there's some *problems* still existing :
* ifdef for "*wrong*" plateform (MXE) : `typedef __int64 int64_t;`
* bad cmake dependencies :
`link_directories(${FFMPEG_LIBRARY_DIR}`

note: the deployQT4 seem not to work correctly under win... best : install then copy all the qt dll
note: I should check wether some of them could be in main stream !
