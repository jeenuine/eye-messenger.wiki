> 헤드트랙이나 아이트렉 Open source들을 돌리다 보면 OpenCV 설치가 제대로 되어 있어야 할 때가 많음 아래 OpenCV설치 방법을 이용하면 무난히 설치가 되므로 이를 순서대로 따라 설치할 필요 있음
> eviacam을 설치할때는 OpenCV설치 이후 eviacam 설치 방법을 따르면 됨

## OpenCV 설치

```
# 1. KEEP UBUNTU OR DEBIAN UP TO DATE
 
sudo apt-get -y update
sudo apt-get -y upgrade
sudo apt-get -y dist-upgrade
sudo apt-get -y autoremove
 
 
# 2. INSTALL THE DEPENDENCIES
 
# Build tools:
sudo apt-get install -y build-essential cmake
 
# GUI (if you want to use GTK instead of Qt, replace 'qt5-default' with 'libgtkglext1-dev' and remove '-DWITH_QT=ON' option in CMake):
sudo apt-get install -y qt5-default libvtk6-dev


sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
sudo apt update
 
# Media I/O:
sudo apt-get install -y zlib1g-dev libjpeg-dev libwebp-dev libpng-dev libtiff5-dev libjasper1 libjasper-dev libopenexr-dev libgdal-dev
 
# Video I/O:
sudo apt-get install -y libdc1394-22-dev libavcodec-dev libavformat-dev libswscale-dev libtheora-dev libvorbis-dev libxvidcore-dev libx264-dev yasm libopencore-amrnb-dev libopencore-amrwb-dev libv4l-dev libxine2-dev
 
# Parallelism and linear algebra libraries:
sudo apt-get install -y libtbb-dev libeigen3-dev
 
# Python:
sudo apt-get install -y python-dev python-tk python-numpy python3-dev python3-tk python3-numpy
 
# Java:
sudo apt-get install -y ant default-jdk
 
# Documentation:
sudo apt-get install -y doxygen
 
 
# 3. INSTALL THE LIBRARY (YOU CAN CHANGE '3.2.0' FOR THE LAST STABLE VERSION)

sudo apt-get install -y unzip wget
wget https://github.com/opencv/opencv/archive/3.4.1.zip
unzip 3.4.1.zip
rm 3.4.1.zip
mv opencv-3.4.1 OpenCV


wget https://github.com/opencv/opencv_contrib/archive/3.4.1.zip
unzip 3.4.1.zip
rm 3.4.1.zip
mv opencv_contrib-3.4.1 opencv_contrib

cd OpenCV
mkdir build
cd build


#-DWITH_QT=ON
cmake -DINSTALL_PYTHON_EXAMPLES=ON -DCMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_C_EXAMPLES=ON -DOPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules -DWITH_GTK=ON -DWITH_OPENGL=ON -DFORCE_VTK=ON -DWITH_TBB=ON -DWITH_GDAL=ON -DWITH_XINE=ON -DENABLE_PRECOMPILED_HEADERS=OFF -DBUILD_EXAMPLES=ON ..


make -j4
sudo make install
sudo ldconfig


#Python pip install
sudo apt-get install python-pip python-dev
sudo pip install --upgrade pip
sudo pip install --upgrade virtualenv
```

## eviacam 설치 
```
#eviacam compile prerequisite
sudo apt-get install python-wxgtk3.0
sudo apt install m4
sudo apt install autotools-dev
sudo apt install automake
sudo apt install libxtst6:i386
sudo updatedb
locate libXtst
cd /usr/lib/x86_64-linux-gnu/
sudo ln -s libXtst.so.6 libXtst.so
sudo apt-get install gtk3.0
sudo apt-get install libgtk-3-dev
sudo apt-get install libxtst-dev

# py virtual keyboard requirement
sudo apt install python3-pip
sudo pip3 install python-xlib
sudo pip3 install pyautogui
xhost + 
```