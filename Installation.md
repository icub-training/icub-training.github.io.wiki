## Introduction
Official guidelines for installing the software on different platforms can be browsed on our online [manual](http://wiki.icub.org/wiki/ICub_Software_Installation).

Below you'll find the required steps for targeting a **Ubuntu 18.04.1 LTS** system. You might also consider relying on a VM.

For installation instructions on **macOS** are available at this [wiki page](Installation-on-MacOS).

## Dependencies
### Essentials
```sh
$ sudo apt update
$ sudo apt install build-essential
$ sudo apt install git
$ sudo apt install cmake cmake-curses-gui
$ sudo apt install libedit-dev libxml2-dev
```

### YARP dependencies
```sh
$ sudo sh -c 'echo "deb http://www.icub.org/ubuntu `lsb_release -cs` contrib/science" > /etc/apt/sources.list.d/icub.list'
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 57A5ACB6110576A6
$ sudo apt update
$ sudo apt install icub-common
```

### Gazebo dependencies
```sh
$ sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
$ wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
$ sudo apt update
$ sudo apt install gazebo9 libgazebo9-dev
```

## Environment Variables
The user can arrange for his/her own way to build the software. Here we suggest a possible way:

Create the following two directories within `${HOME}`:
- **`~/robot-code`**
- **`~/robot-install`**

Create the file `~/.bashrc-dev` and populate it with the following instructions:
```sh
# to enhance git experience in the console ;)
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\[\033[00;32m\]$(__git_ps1 " (%s)")\[\033[00m\]\$ '

export ROBOT_CODE=~/robot-code
export ROBOT_INSTALL=~/robot-install

# YARP related exports
export YCM_DIR=${ROBOT_INSTALL}
export RTF_DIR=${ROBOT_INSTALL}
export YARP_DIR=${ROBOT_INSTALL}
export ICUB_DIR=${ROBOT_INSTALL}
export ICUBcontrib_DIR=${ROBOT_INSTALL}
export iDynTree_DIR=${ROBOT_INSTALL}
export YARP_COLORED_OUTPUT=1
export YARP_DATA_DIRS=${ROBOT_INSTALL}/share/yarp:${ROBOT_INSTALL}/share/iCub:${ROBOT_INSTALL}/share/ICUBcontrib

# Gazebo related exports
source /usr/share/gazebo/setup.sh
export GAZEBO_PLUGIN_ROOT=${ROBOT_CODE}/gazebo-yarp-plugins
export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:${ROBOT_INSTALL}/lib
export GAZEBO_MODEL_PATH=${GAZEBO_MODEL_PATH}:${ROBOT_INSTALL}/share:${ROBOT_INSTALL}/share/gazebo/models:${ROBOT_INSTALL}/share/iCub/robots
export GAZEBO_RESOURCE_PATH=${GAZEBO_RESOURCE_PATH}:${ROBOT_CODE}/icub-gazebo

export CMAKE_PREFIX_PATH=${ROBOT_INSTALL}
export PATH=${PATH}:${ROBOT_INSTALL}/bin
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${ROBOT_INSTALL}/lib:${ROBOT_INSTALL}/lib/rtf
```

Call the file `~/.bashrc-dev` from `~/.bashrc` by doing:
```sh
$ echo "source ~/.bashrc-dev" >> ~/.bashrc
```

Finally, relaunch a terminal to make the modifications operational.

## Download the code
```sh
$ cd $ROBOT_CODE
$ git clone https://github.com/robotology/ycm.git
$ git clone https://github.com/robotology/robot-testing.git
$ git clone https://github.com/robotology/yarp.git
$ git clone https://github.com/robotology/icub-main.git
$ git clone https://github.com/robotology/icub-contrib-common.git
$ git clone https://github.com/robotology/idyntree.git
$ git clone https://github.com/robotology/gazebo-yarp-plugins.git
$ git clone https://github.com/robotology/icub-models.git
$ git clone https://github.com/robotology/icub-gazebo.git
$ git clone https://github.com/robotology/icub-gazebo-wholebody.git
```

## Build the code
### Build `ycm`
```sh
$ cd $ROBOT_CODE/ycm
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `robot-testing`
```sh
$ cd $ROBOT_CODE/robot-testing
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `yarp`
```sh
$ cd $ROBOT_CODE/yarp
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL \
        -DYARP_COMPILE_RTF_ADDONS=ON \
        -DCREATE_GUIS=ON \
        -DCREATE_LIB_MATH=ON \
        -DCREATE_DEVICE_LIBRARY_MODULES=ON \
        -DENABLE_yarpmod_fakeMotionControl=ON
$ make install
```

### Build `icub-main`
```sh
$ cd $ROBOT_CODE/icub-main
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL \
        -DENABLE_icubmod_cartesiancontrollerserver=ON \
        -DENABLE_icubmod_cartesiancontrollerclient=ON \
        -DENABLE_icubmod_gazecontrollerclient=ON
$ make install
```

### Build `icub-contrib`
```sh
$ cd $ROBOT_CODE/icub-contrib-common
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `idyntree`
```sh
$ cd $ROBOT_CODE/idyntree
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `gazebo-yarp-plugins`
```sh
$ cd $ROBOT_CODE/gazebo-yarp-plugins
$ git checkout devel
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `icub-models`
```sh
$ cd $ROBOT_CODE/icub-models
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `icub-gazebo`
```sh
$ cd $ROBOT_CODE/icub-gazebo
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

### Build `icub-gazebo-wholebody`
```sh
$ cd $ROBOT_CODE/icub-gazebo-wholebody
$ mkdir build && cd build
$ cmake .. \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$ROBOT_INSTALL
$ make install
```

## Enable YARP autocompletion
```sh
$ sudo ln -s $ROBOT_CODE/yarp/scripts/yarp_completion /etc/bash_completion.d/yarp_completion
```

## Download datasets
```sh
$ cd $ROBOT_CODE
$ mkdir datasets && cd datasets
$ wget http://www.icub.org/download/software/datasetplayer-demo/testData_20120803_095402.zip
$ wget http://www.icub.org/download/software/datasetplayer-demo/dataDisparity.zip
$ unzip testData_20120803_095402.zip
$ unzip dataDisparity.zip
```

## Test your installation
Set your namespace to prevent a clash with other users when connected to the same network:
```sh
$ yarp namespace /<your-github-username>
```
Launch the yarp name server for the first time
```sh
$ yarpserver --write
```
Open up a new console and run the first check:
```sh
$ yarp check
```
expecting as the final result the string: "***YARP seems okay!***".

Proceed with a more complete demo:
```sh
$ git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
$ cd tutorial_cartesian-interface/smoke-test
$ ./test.sh
```
getting the outcome below :tada:

![animation](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/misc/output.gif)

## Problems?
🤔 Should you experience any problem, don't hesitate to contact us by posting to our
👋 [**Q&A** system](https://github.com/icub-training/icub-training.github.io/issues).
