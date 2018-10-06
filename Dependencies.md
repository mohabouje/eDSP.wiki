# Dependencies

The *eDSP* project is a header-only library that relies on a **C++14** compiler and the standard library (STL). A recent version of CMake is required. The minimum is 3.4, but tested primarily with 3.6 and newer.

However some features relies in other packages for performance reasons. Those are the list of external tools dependencies:

| Library                                                 | Dependencies | Description                                                  |
| ------------------------------------------------------- | ------------ | ------------------------------------------------------------ |
| [libfftw](http://www.fftw.org/)                         | Spectral     | Integrates one of the fastest FFT implementations.           |
| [libsamplerate](http://www.mega-nerd.com/SRC/)          | Codec        | Integrates an efficient re-sampling algorithm.               |
| [libaudiofile](https://audiofile.68k.org/)              | Codec        | Integrates an efficient decoder/encoder for different audio formats. |
| [libsndfile](http://www.mega-nerd.com/libsndfile/)      | Codec        | Integrates an efficient  decoder/encoder for different audio formats. |
| [libgtest-dev](https://github.com/google/googletest)    | Test         | Integrates a simple and modern framework for testing.        |
| [libbenchmark](https://github.com/google/benchmark)     | Benchmark    | Integrates a simple and modern framework for benchmarking.   |
| [LibYAML](http://pyyaml.org/wiki/LibYAML)               | IO           | YAML files input/output                                      |
| [TagLib](http://developer.kde.org/~wheeler/taglib.html) | MIR          | Reading audio meta-data tags.                                |

### Installing dependencies on Linux

All the listed dependencies are available in the official repositories of almost all modern distributions. For instance, on Debian/Ubuntu systems:

 ```bash
sudo apt-get install build-essential libyaml-dev libfftw3-dev libaudiofile-dev libsamplerate0-dev libtag1-dev libsndfile1-dev
 ```

### Installing dependencies on Mac OS X

For the installation of the different packages, we recommend the usage of the [Homebrew package manager](http://brew.sh/). To install the dependencies run:

```bash
brew install libyaml fftw libsamplerate libtag limaudiofile libsndfile
```

