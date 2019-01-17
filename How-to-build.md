# How to build

## Prerequisites
 - Git
 - CMake
 - GNU Make
 - C++11 builder

You can launch this command to get it : 
`sudo apt-get install build-essential git cmake make gcc`

## Dependency
MqttOwfs use Paho MQTT C++ Library a wrapper for Paho MQTT C Library.
To build this library see readme.md on https://github.com/eclipse/paho.mqtt.cpp.

## Build
```
git clone https://github.com/FragJage/MqttOwfs
cd MqttOwfs
git submodule init
git submodule foreach git pull
cmake
make
```
