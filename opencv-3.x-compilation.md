under OSX to compile OpenCV 3.x : 

> cmake .. -DWITH_QT=OFF -DWITH_TBB=ON -DBUILD_EXAMPLES=OFF -DWITH_GTK=OFF -DBUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=/Users/val/Documents/Cocoa/slomo/opencv31 -DBUILD_PERF_TESTS=OFF -DBUILD_SHARED_LIBS=OFF
> make -j2
> make install

note: seem to have a probleme with CUDA and static libraries ?

http://www.learnopencv.com/opencv-transparent-api/
from: https://github.com/Itseez/opencv/blob/master/samples/tapi/tvl1_optical_flow.cpp

  UMat frame0, frame1;
    imread(fname0, cv::IMREAD_GRAYSCALE).copyTo(frame0);
    imread(fname1, cv::IMREAD_GRAYSCALE).copyTo(frame1);
    cv::Ptr<cv::DenseOpticalFlow> alg = cv::createOptFlow_DualTVL1();

 UMat flow;
    Mat show_flow;
    vector<UMat> flow_vec;

frame.copyTo( frame0 );
 frame.copyTo(frame1);
 alg->calc(ptr0, ptr1, flow);
                split(flow, flow_vec);
  getFlowField(flow_vec[0].getMat(ACCESS_READ), flow_vec[1].getMat(ACCESS_READ), show_flow);

ocl::setUseOpenCL(!cv::ocl::useOpenCL());
cout << "Switched to " << (ocl::useOpenCL() ? "OpenCL" : "CPU") << " mode\n";


