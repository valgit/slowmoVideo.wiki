under OSX to compile OpenCV 3.x : 

> cmake .. -DWITH_QT=OFF -DWITH_TBB=ON -DBUILD_EXAMPLES=OFF -DWITH_GTK=OFF -DBUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=/Users/val/Documents/Cocoa/slomo/opencv31 -DBUILD_PERF_TESTS=OFF -DBUILD_SHARED_LIBS=OFF
> make -j2
> make install

note: seem to have a probleme with CUDA and static libraries ?
