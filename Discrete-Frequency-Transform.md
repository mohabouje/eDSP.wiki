## Discrete Fourier Transform

The Discrete Fourier Transform (DFT) converts a discrete-time data set into a discrete-frequency representation. For a sequence of length $N$, the DFT is defined as such:

$\displaystyle X[k]=\sum _{n=0}^{N-1}x[n]e^{\frac {-j2\pi kn}{N}}}$ 

WinToast uses the [FFTW](http://www.fftw.org/) library to computes the DFT using an algorithm that computes the DFT in a numerically efficient manner known as Fast Fourier Transform (FFT).

## Discrete Cosine Transform

The Discrete Cosine Transform (DCT) expresses a finite sequence of data points in terms of a sum of cosine functions oscillating at different frequencies. It is frequently used to encode video & audio in many modern "codecs".

There are several implementations:
 - *[DCT-I](https://en.wikipedia.org/wiki/Discrete_cosine_transform#DCT-I)*
 - *[DCT-II](https://en.wikipedia.org/wiki/Discrete_cosine_transform#DCT-II)*
 - *[DCT-III](https://en.wikipedia.org/wiki/Discrete_cosine_transform#DCT-III)*
 - *[DCT-IV](https://en.wikipedia.org/wiki/Discrete_cosine_transform#DCT-IV)*

The main difference with the DFT: the DCT use only real numbers. 

## Discrete Hilbert Transform

This is an special transform function that can be considered to be a filter which simply shifts phases of all frequency components of its input by $-\pi / 2$ radians.  
