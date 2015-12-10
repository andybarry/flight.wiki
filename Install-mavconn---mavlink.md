First install mavlink from here: https://pixhawk.ethz.ch/software/mavconn/start.  Note that although their instructions do not say, you need to do this before installing MAVCONN:
````
cd mavlink
mkdir build
cd build
cmake ..
make
sudo make install
````


Here are copied the prereqs (copied from the MAVLINK instructions):

````
sudo apt-get install subversion autopoint gtk-doc-tools \
git build-essential cmake libglib2.0-dev libgtop2-dev \
gpsd libgps-dev libboost-all-dev libgsl0-dev \
libusb-1.0-0-dev libv4l-dev libv4l-0 \
libgtop2-dev libaio-dev libgtk2.0-dev pkg-config libglibmm-2.4-dev
````

You may have to add a symlink:
````
sudo ln -s /usr/lib/x86_64-linux-gnu/libboost_program_options.so /usr/lib/libboost_program_options-mt.so
````

````
cd mavconn
````
Edit **mavconn/cmake/FindMAVLINK.cmake** to include this directory:
````
    /home/odroid/mav/mavlink/build/include/v1.0/
````

````
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release ..
make mavconn-bridge-serial
````