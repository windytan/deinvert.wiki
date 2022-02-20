You will need Linux or macOS and some basic knowledge of the command line. These instructions are written for Ubuntu Linux.

First, install everything that is needed for compiling deinvert. Type this command into the terminal:

    sudo apt install libsndfile1-dev libliquid-dev automake autoconf git build-essential && sudo ldconfig

Now you need to download the source code from this repository. Type this on the command line:

    git clone https://github.com/windytan/deinvert.git && cd deinvert

Next, compile the binary:

    ./autogen.sh && ./configure && make

The program will be in the `src` subdirectory.