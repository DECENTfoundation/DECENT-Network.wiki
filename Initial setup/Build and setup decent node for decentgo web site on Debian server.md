# Build and setup decent node for decentgo website on Debian server

 Most of the information actually can be decoded from travis build
 configuration file which is intended for Ubuntu 14 travis servers.
 
 [https://github.com/DECENTfoundation/DECENT-Network/blob/master/.travis.yml.](https://github.com/DECENTfoundation/DECENT-Network/blob/master/.travis.yml.)
 
 Below is the manual for Debian server.

## Install Prerequisites

```
 sudo apt-get update -qq && sudo apt-get install -qq build-essential autotools-dev automake autoconf libtool make cmake checkinstall realpath gcc g++ clang flex bison doxygen gettext git qt5-default libqt5svg5-dev libreadline-dev libcrypto++-dev libgmp-dev libdb-dev libdb++-dev libssl-dev libncurses5-dev libboost-all-dev libcurl4-openssl-dev python-dev libicu-dev libbz2-dev
```

## Create and choose current directory
 
```
 mkdir /data/build
 cd /data/build
```

## Build cmake

 Do this step only for the first time. In case of consecutive times `cmake` will be there
 already.
 
```
 wget && tar xf cmake-3.7.2.tar.gz && mkdir cmake-3.7.2_prefix && cd cmake-3.7.2 && https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz CMAKE_ROOT=$(realpath ../cmake-3.7.2_prefix)
 ./configure --prefix=$CMAKE_ROOT && make && make install && cd ..
 export PATH=$CMAKE_ROOT/bin:$PATH
```

## Have cmake bin part of PATH environment

 In case of doing this consecutive times, there is a need to do the following
 step only.
 
```
 CMAKE_ROOT=/data/build/cmake-3.7.2_prefix
 export PATH=$CMAKE_ROOT/bin:$PATH
```

## Build Boost

 Do this step only for the first time. In case of consecutive times boost will be
 there already.
 
```
 wget && tar xf boost_1_60_0.tar.gz && mkdir boost-1.60.0_prefix && https://sourceforge.net/projects/boost/files/boost/1.60.0/boost_1_60_0.tar.gz cd boost_1_60_0 && export BOOST_ROOT=$(realpath ../boost-1.60.0_prefix)
 ./bootstrap.sh --prefix=$BOOST_ROOT && ./b2 install && cd ..
```

## Have boost root environment variable

 In case of doing this consecutive times, there is a need to do
 the following step only.
 
```
 export BOOST_ROOT=/data/build/boost-1.60.0_prefix
```

## Get DECENT sources

```
 cd /data/build
 git clone https://github.com/DECENTfoundation/DECENT-Network
 cd DECENT-Network
 git submodule update --init --recursive
 git checkout develop
 git pull
```

 I usually make sure that `develop branch` is not corrupted and I am
 using that one.
 All setups for DECENT-GO (live server, stage server) I have done by using
 `develop branch`.
 As of 14-08-2017 develop is fine to use.

## Do custom modification to code

 Edit the file `/data/build/DECENT-Network/libraries/wallet/wallet.cpp`,
 find the commented line
```
 //#define DECENTGO, 
```
 uncomment it to have the following
```
  #define DECENTGO
```
 and save the file.

## Build DECENT

```
 mkdir /data/build/DECENT-Network-build
 cd /data/build/DECENT-Network-build
 cmake -G "Unix Makefiles" -D CMAKE_BUILD_TYPE=Release ../DECENT-Network
 make
```
