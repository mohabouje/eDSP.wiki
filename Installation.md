# Installation

The *eDSP* project is a header-only. Download the project and add the include/directory to your compiler's header search path and you are done, or directly into your project tree itself! The simplest way to get eDSP is to download the latest [single header version](). 

If you want to install the library and make it accessible to all resources in your system, follow those steps:

1. Download the source code

   Clone the repository from github or download the latest version from this [link](https://github.com/mohabouje/eDSP/blob/master).

   ```bash
   git clone https://github.com/mohabouje/eDSP.git --recursive
   cd eDSP
   ```

2. Build the library

   The build system uses CMake. The procedure is standard for CMake builds:

   ```bash
   mkdir build	
   cd build
   cmake -DCMAKE_BUILD_TYPE=Release ..
   make -jN
   ```

   The user can enable/disable the different packages independently, probably the easy way to do so by using [ccmake](https://cmake.org/cmake/help/v3.0/manual/ccmake.1.html). More details about *easyDSP* configuration options are located in the [User Documentation](https://github.com/mohabouje/eDSP/blob/master).

3. Building the tests

   Before starting, please install the different dependencies. We recommend the usage of your default package manager. For instance, on Debian:

   ```bash
   sudo apt-get install libfftw3-dev libsamplerate0-dev libaudiofile-dev libsndfile1-dev
   ```

   Source code validation is a critical step. To run all the test, use:

   ```bash
   make test
   ```

4. Building the examples

   Several examples demonstrating specific usages can be found in the [examples](https://github.com/mohabouje/eDSP/master/examples) folder of the repository. 

   To build the examples, use:

   ```bash
   make examples
   ```

   If you want to run an individual example, those are in subdirectories in examples (built products are in your build directory, the source is in [examples](https://github.com/mohabouje/eDSP/master/examples) folder).

5. Building the docs

   The docs are available in different formats, for instance: html & latex. To build the docs, use:

   ```bash
   make html
   ```

   Also, the latest development documentation is available [online](https://github.com/mohabouje/eDSP/blob/master).

6. Installing the library:

   ```bash
   sudo make install
   ```

**Note**: If you decide that you want to remove the installed library, simply run

```bash
sudo make uninstall
```