Digital filters design, analysis and signal filtering by means of digital filters are core functionalities of `scipy.signal`. The design approach and naming conventions there are largely adopted from MATLAB. While it was a good approach for the initial stages of `scipy.signal` development, now it seems somewhat dated, convoluted and hard to use, especially for people without MATLAB background or when simple filtering without 

The scope of this project is to condense all functionality related to digital filters into an easy-to-use class and (probably) accompanying functions. It will involve writing new code as well as reusing (wrapping) existing functions.

By a linear digital filter we mean a single-input single-output system which implements a linear difference equation and can be fully described by its impulse response (also called a linear time-invariant system).

The proposed design is similar to the design of `scipy.spatial.transform.Rotation` and follows "object focused" section in this [issue](https://github.com/scipy/scipy/issues/6137). The digital filter is represented by `DigitalFilter` class, which encapsulates internal representation of the filter and has the following core functionality:

- Initialize from and convert to commonly used representations
    * Transfer function coefficients (a and b, or denominator and numerator): `from_tf`/`as_tf`.
    * Zeros, poles and gain: `from_zpk`/`as_zpk`.
    * Sequence of second order sections: `from_sos`/`as_sos`.
    * State-space representation matrices: `from_ss`/`as_ss` - possibly
- Join filters in cascade and parallel configurations
    * To implement cascade processing we can use `__mul__` operator: `C = A * B`
    * To implement parallel processing we can use `__add__` operator: `C = A + B`
    * Multiplication by a constant (gain adjustment) should be supported too:`C = 0.5 * A + 0.5 * B`
- Query filter properties
    * Frequency response
    * Group delay
    * Impulse response
    * Step response
- Filter a signal. Most likely a single method `filter` or `__call__` should be provided, but which can be supplied with additional arguments
    * Default call should implement `lfilter` logic
    * Initial conditions can be supplied, covering `lfiltlc, lfilter_zi` and maybe some other logic
    * Filtering with zero phase shift with `filtfilt` logic 
    * With linear-phase FIR filters, a result similar to `filtfilt` can be achieved by shifting the output by the fixed number of taps (constant group delay), perhaps such logic could also be activated with an argument

-------------

More difficult subject is whether new filter design functionality should be provided or we should stick to existing functions. I think that "non expert usage" filter design functionality is clearly lacking and generally everything can be done more elegant, clean and concise, but it will require a lot of work and expert knowledge.

New filter design functionality could be implemented as class (factory) methods or as standalone functions. For the updated filter design functionality I think we should strive for the following:

- Functions or methods and their arguments have good, descriptive names
- Few entry points and good conceptual generalization
- Arguments should be intuitive and have good default values. Maybe special "no expert usage" functions or methods should exist. For example, a user should not think how many coefficients he needs to create a reasonably good low-pass FIR filter with a given cutoff frequency. Low-pass filtering with delayed compensation should be done with a short line of code with minimum thinking. Something like that `DigitalFilter.simple_fir(cutoff=0.1).filter(x, compensate_delay=True)`
- Consistent and logical approach to frequency specification. Probably the best idea is to accept the sampling frequency for more intuitive treatment, but set it to 1 by default which will mean that all frequencies are measured as fractions of the sampling frequency, i. e. "normalized frequency" in cycle/sample is used.