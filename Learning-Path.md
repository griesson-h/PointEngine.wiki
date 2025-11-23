# Learning Path – How to Get Started with PointEngine

This guide will take you from zero to running your first PointEngine project in just a few steps.

## Before You Start
- Make sure you have a working C++17 (or newer) compiler
- Install CMake 3.26+
- Have OpenGL drivers and development headers installed
- (Optional but recommended) Install Git

## 1. Installation

### Windows 
``` bash
   git clone https://github.com/kltz4074/PointEngine
   cd PointEngine
   mkdir build
   cd build
   cmake ..
   cmake --build .. --config Release
   cd ..
   start build/PointEngine.exe
```
Linux / MacOS:
   - git clone https://github.com/kltz4074/PointEngine
   - cd PointEngine
   - cmake .
   - make
   - ./PointEngine