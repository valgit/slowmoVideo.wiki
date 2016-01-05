As said before create you own application object that inherits from QtApplication and redefine 'notify'. It is the way to go. However be very sure to use this constructor:

     MyApplication::MyApplication(int &argc, char *argv[]);
Setting argc as reference with '&' is important as it avoids a crash on some platforms.

The full procedure is described here: http://qt-project.org/forums/viewthread/17731

My own implementation:

     class MyApplication : public QApplication
    {
     public:
        MyApplication(int &argc, char ** argv);
        // ~MyApplication();
     private:
        bool notify(QObject *receiver_, QEvent *event_);
    };
(The crash described above happened on Ubuntu 13.10 64bits but was not present on version 12.04 64 bits.)