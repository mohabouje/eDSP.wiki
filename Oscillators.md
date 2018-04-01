An Digital Oscillator is an algorithm that produces a periodic oscillating signal sampled in a given sample rate $F_s$. Oscillator are often characterized by the frequency $F$ of the output signal.

* Sin Oscillator: generates a sinusoidal wave with frequency $F$ sampled at $F_s$.
* Square Oscillator: generates a square wave with frequency $F$ sampled at $F_s$. 
* Triangle Oscillator: generates a triangular wave with frequency $F$ sampled at $F_s$. 
* Sawtooth Oscillator: generates a sawtooth wave with frequency $F$ sampled at $F_s$.

![Sine, square, triangle, and sawtooth waveforms](https://upload.wikimedia.org/wikipedia/commons/thumb###/7/77/Waveforms.svg/400px-Waveforms.svg.png)

### Oscillators Module

eDSP implements the different oscillators with the basic interface to work with the 'std::generate' function of the STL library. To enable the compilation of this module, please set the flag `COMPILE_OSCILLATORS_MODULE` to ON.

#### Example usage

Generating a square wave with a length of 10 seconds with a central frequency of 500Hz sampled at 8000Hz.

```c++
const std::size_t size = 80000;
std::vector<double> square(size);

// Configure the oscillator
auto square_oscillator = SquareOscillator();
square_oscillator.set_samplerate(8000);
square_oscillator.set_amplitude(2);
square_oscillator.set_frequency(500);

// Generate the samples and store them
std::generate_n(std::begin(square), size,square_oscillator); 