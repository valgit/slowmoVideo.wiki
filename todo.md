~~* check end thread on quit **(done)**~~
* report status of thread in main UI
* open edit window **(in progress)**
* cleanup code
* handle keyboard as well as mouse in curve editing **(in progress)**

* internal format : is png OK ?
* OpenCL for optical flow  **(in progress)** : need to set GPU/CPU boolean
* add some "output" presets

~~* QT5 port and compilation **(branch portqt5 - compilation & run under linux OK - in progress)**~~

* add more option to debug window
* correct frame/frame rate/time & add a info window ?
* maybe use [Frame Accurate Seeking Extension](https://github.com/lbrandy/ffmpeg-fas)
Features:
1) Simplified interface for video processing 
2) Frame-accurate seeking using a seek-table
3) Online creation of a seek-table through normal decoding
4) Saving and loading of seek-tables

**optical flow / cache**

    table de hash (ex: 10)

    frame % 10 = index
    si h[index] != frame :
       'update
       delete get name, old frame
       get name, save new frame
       h[index] = frame
    fin
    return frame file

check ?