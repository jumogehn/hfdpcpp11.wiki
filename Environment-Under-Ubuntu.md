It could be Mint, Redhat, CentOS, Fedora or whatever Linux and maybe even QNX. (But I only tested on Mint.) You only need GCC and cmake. On Ubuntu and Mint it would be as shown below. Others would be similar and not difficult to find how to install..

**g++ (GCC)**
> sudo apt-get install build-essential

**CMake**
> sudo apt-get remove cmake

> The one in the default package repository(at least the Ubuntu and Mint) is too old. If you already have it installed, remove it first.

> And then install with binary distribution. Visit [cmake.org](https://cmake.org/download/). Try latest binary distribution.
