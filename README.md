# Fix for installing Controlblock 2 on Raspberry Pi 3B+

## The issue
The Retropie distribution uses Raspbian Buster. Unfortunately the available version of libgpiod is 1.x where Controlblock needs version 2.x to compile. This leads to fatal errors when compiling. The fix has been tested with an older version of Controlblock together with a Raspberry Pi 3B+. It might be useful for other combinations as well, but it is not tested there. 

*NOTE* There is currently (written 2025-12-31) a problem with the stock install of Retropie that has to do with changed paths for deprecated Raspbian Buster packages. See [https://retropie.org.uk/forum/topic/37291/issues-with-retropie-4.x-buster-installations-of-packages-solved](this forum thread) on how to solve that. 

## Installation
### Remove v1.x of libgpiod
First remove the old libgpiod installed with APT. 

sudo apt purge libgpiod-dev

### Download and compile libgpiod v2.2.2
I use version 2.2.2. It will probably work with whatever 2.x.x-version as well but that's not tested. 

~~~
# Download and extract the package
cd ~
wget https://mirrors.edge.kernel.org/pub/software/libs/libgpiod/libgpiod-2.2.2.tar.xz
tar -xvf libgpiod-2.2.2.tar.xz
cd libgpiod-2.2.2

# Set C++17 (might not be necessary, I was deep in the rabbit hole so I had it set. Try or abandon at will)
# Add C++-bindings and enable static. 
set CXXFLAGS="-std=gnu++17"
./configure \
    --prefix=/usr/local \
    --enable-tools \
    --enable-bindings-cxx \
    --enable-static \
    --disable-shared

make -j"$(nproc)"
sudo make install
sudo ldconfig
~~~

Make sure that everything installed correctly. 

~~~
ls -l /usr/local/lib/libgpiodcxx.a /usr/local/lib/libgpiod.a
sudo ldconfig -p | grep gpiod
~~~

You should by now see the libraries installed and verified within your /usr/local/lib folder.  

### Download and compile Controlblock2
Start with cloning and entering the ControlBlock repository. 
~~~
# Clone the ControlBlock repository
cd ~
git clone --recursive https://github.com/petrockblog/ControlBlockService2.git
cd ControlBlock2
~~~

Update CMakeLists.txt to include necessary links. 

Original file:
~~~
target_link_libraries(${EXECUTABLE_NAME} controlblock-app controlblock-config controlblock-hal controlblock-gamepads controlblock-uinput mcp23s17Lib fmt gpiodcxx)
~~~

Change to: 
~~~
target_link_libraries(${EXECUTABLE_NAME} controlblock-app controlblock-config controlblock-hal controlblock-gamepads controlblock-uinput mcp23s17Lib fmt gpiodcxx gpiod)

# Admittedly - the following might be unnecessary. 
if (CMAKE_CXX_COMPILER_VERSION VERSION_LESS 9.0)
    target_link_libraries(${EXECUTABLE_NAME} stdc++fs)
endif()
~~~

Build and install:
~~~
cd ~/ControlBlock2
mkdir build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/usr/local -DCMAKE_CXX_STANDARD=17
make -j"$(nproc)"
sudo make install
sudo make installservice
~~~

Hopefully that should solve your issues! If you have suggestions on how to improve or correct the above, please contact me on bjorn@forndata.org. 


