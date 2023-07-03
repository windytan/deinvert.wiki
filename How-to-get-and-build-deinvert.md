You will need Linux or macOS (or Windows 10, see below) and some basic knowledge of the command line. These instructions are written for Ubuntu Linux.

First, install everything that is needed for compiling deinvert. Type this command into the terminal:

    sudo apt install libsndfile1-dev libliquid-dev automake autoconf git build-essential && sudo ldconfig

Now you need to download the source code from this repository. Type this on the command line:

    git clone https://github.com/windytan/deinvert.git && cd deinvert

Next, compile the binary:

    ./autogen.sh && ./configure && make

The program will be in the `src` subdirectory.

## What about Windows?

Starting from Windows 10, it is also possible to compile and run deinvert under Windows Subsystem for Linux.

1. In BIOS settings, enable CPU virtualization (might be called SVM mode).
2. In Windows PowerShell:
```bash
wsl --install
wsl --set-default-version 2
```
3. Start Menu --> Ubuntu
4. Follow instructions in the shell to set up Ubuntu
5. In Ubuntu shell:
```bash
sudo apt update
```
6. Follow the above build instructions for for Linux

The resulting binary can be run inside WSL (se e [How to run deinvert](https://github.com/windytan/deinvert/wiki/How-to-run-deinvert)). However you won't get a Windows native .exe with this method.