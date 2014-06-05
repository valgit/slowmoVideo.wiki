### original cpu algo : 
‘build109 val$ ./fback /Volumes/externe/Documents/slowtest/frames/orig/frame06680.png /Volumes/externe/Documents/slowtest/frames/orig/frame06681.png flow_cpu.sVflow
flow: 1280 720 
0.876583 max flow‘

### gpu algo (openCL) :
‘build109 val$ ./oclflow /Volumes/externe/Documents/slowtest/frames/orig/frame06680.png /Volumes/externe/Documents/slowtest/frames/orig/frame06681.png flow_gpu_nv.sVflow
Device name:GeForce GT 650M
0.876583 max flow‘

file differ but, max is identical !

note: can only run this on the 10.9 version (compile natively, does not work on 10.7)

### OpenCV + OpenCL 
‘the output report : 
check GPU
CUDA support :  0 found
OpenCL support
plateform : Apple vendor: Apple
Device : 0 Intel(R) Core(TM) i7-3615QM CPU @ 2.30GHz is present
Device : 1 HD Graphics 4000 is present
Device : 2 GeForce GT 650M is present
end OpenCL support‘

So we are able to use the GPU in OpenCV.
