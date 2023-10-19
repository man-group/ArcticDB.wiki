This is a quick guide for how to develop ArcticDB in a fresh WSL installation.

## Install WSL

Create `%USERPROFILE%/.wslconfig` file with that specifies enough memory for the build, eg:

```
# Settings apply across all Linux distros running on WSL 2
[wsl2]

# Limits VM memory
memory=48GB 
```

Install WSL https://learn.microsoft.com/en-us/windows/wsl/install WSL 2, Ubuntu 22.04

## Setup for Linux Build (using WSL)

Open a WSL Ubuntu 22.04 shell.

```
# SSH key
ssh-keygen 
>>> copy ~/.ssh/id_rsa.pub key to your Github account

# Clone
mkdir ~/source && cd ~/source
git clone git@github.com:man-group/ArcticDB.git
cd ~/source/ArcticDB
git submodule update --init --recursive

# Install C++ toolchain
sudo apt update
sudo apt-get install build-essential gcc-11 cmake gdb

# Required shared libraries and tools
sudo apt-get install zip pkg-config flex bison libkrb5-dev libsasl2-dev libcurl4-openssl-dev

# Install Python and create venv
sudo apt-get install python3-dev python3 python3-pip python3-venv
python3 -m venv ~/venvs/310

# Install mongod and azurite
# TODO

# Install x-11 libs, needed for clion UI
sudo apt-get install libxi-dev libxtst6

# Install a browser (useful for clion to open links)
sudo apt-get install firefox
```

### Install CLion within WSL

- Download the CLion TAR off the internet and extract it
- Run with `./bin/clion.sh`

In CMakePresets.json, set:

```
        "CMAKE_C_COMPILER":  "gcc",
        "CMAKE_CXX_COMPILER": "g++"
```

Now you should be good to go.

## Windows Setup

Do not share the same files across Windows and WSL as the filesystem performance is rubbish.