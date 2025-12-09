# Learning Path – How to Get Started with PointEngine

this guide will guide you how to build & run PointEngine 

## Before You Start
- Make sure you have a working C++17 (or newer) compiler
- Install CMake 3.26+
- Install Git

## 1. Installation dependencies

### Windows

```cmd 
winget install cmake git
```

### Macos

```bash
brew install cmake git
```

### Linux
```bash
sudo apt install cmake git
sudo pacman -S cmake git
```

# 2. Project Setup & IDE

### recommended IDE's:

- vscode (main developer uses it for coding this project)**
- CLion (clion didn't tested for this project but i think it's ok)
- nvim/vim (it's just ok ^_-)

### project Setup:

### 1. downloading source code of PointEngine 
```bash
git clone https://github.com/kltz4074/PointEngine
cd PointEngine
mkdir build
```

after this you can build or open this folder from you favorite IDE ;)
 
### 3. building 
```bash
cd build
cmake ..
cmake --build .. --config Release
```

### 4. running
```bash
cd ..
start build/PointEngine.exe # for windows
./build/PointEngine # for linux or macOS
```

## and if all right the game will run :)

