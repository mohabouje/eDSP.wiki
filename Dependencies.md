# Dependencies

The *eDSP* project is a header-only library that relies on a **C++14** compiler and the standard library (STL). A recent version of CMake is required. The minimum is 3.4, but tested primarily with 3.6 and newer.

However some features relies in other packages for performance reasons. Those are the list of external tools dependencies:

| Library                                              | Dependencies | Description                                                  |
| ---------------------------------------------------- | ------------ | ------------------------------------------------------------ |
| [libfftw](http://www.fftw.org/)                      | Spectral     | Integrates one of the fastest FFT implementations.           |
| [libsamplerate](http://www.mega-nerd.com/SRC/)       | Codec        | Integrates an efficient re-sampling algorithm.               |
| [libaudiofile](https://audiofile.68k.org/)           | Codec        | Integrates an efficient decoder/encoder for different audio formats. |
| [libsndfile](http://www.mega-nerd.com/libsndfile/)   | Codec        | Integrates an efficient  decoder/encoder for different audio formats. |
| [libgtest-dev](https://github.com/google/googletest) | Test         | Integrates a simple and modern framework for testing.        |
| [libbenchmark](https://github.com/google/benchmark)  | Benchmark    | Integrates a simple and modern framework for benchmarking.   |

