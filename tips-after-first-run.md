* missing ffmpeg binary
for now it should be in /usr/local/bin, there is a bug in the preference window
* missing icon/application link in Info.plist
* maybe some binaries are at the wrong place and/or not fixup
* seems that the application is cpu bound (only one cpu, no threading) and that opencv is taking most of the time in optical flow.

* there two many unused call in farneback flow
* seems that an OpenCL version should be faisible
