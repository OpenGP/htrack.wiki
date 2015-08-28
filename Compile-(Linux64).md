# Prerequisites

* [g++](https://gcc.gnu.org/) with C++11 and OpenMP support
* [CMake 2.8+](http://www.cmake.org/download/)
* [CUDA 7+](https://developer.nvidia.com/cuda-downloads) with codistributed drivers, CUDA-capable GPU
* OpenGL: NVIDIA drivers (see CUDA), or _apt-get install libgl1-mesa-glx libglu1-mesa-dev_
* GLEW: _apt-get install libglew-dev_
* GLM: _apt-get install libglm-dev_
* [OpenCV 2.9+](http://opencv.org/)
* [OpenCV extra modules](https://github.com/Itseez/opencv_contrib)
* [Qt 5.3+](http://www.qt.io/download/)
* [Eigen3](http://eigen.tuxfamily.org/)
* [AntTweakBar](http://anttweakbar.sourceforge.net), install in preferred location, then _export ANTTWEAKBAR_ROOT=\<install path containing lib/ and include/ directories\>_

# Sensor drivers

OpenNI2:
* build from source: https://github.com/occipital/OpenNI2
* place compiled drivers in htrack/openni/lib/

# Compile

Standard CMake out-of-source build in htrack/ directory:

    $ mkdir build
    $ cd build
    $ cmake -D SENSOR_OPENNI=1 .. # (specify desired sensor)
    $ make -j
