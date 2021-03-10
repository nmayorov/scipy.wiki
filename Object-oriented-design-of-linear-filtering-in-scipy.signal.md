Linear digital filtering is a classic field in scientific computing and engineering. Functionality in `scipy.signal` largely adopts the design approach and naming conventions from MATLAB. Perhaps it was a good approach for the initial stages of `scipy.signal` development, but in the current state the module structure is rather convoluted and not in Python style.

The scope of this project is to condense all functionality related to digital filters design, analysis and application (i.e. signal filtering itself) into an easy-to-use class and (probably) accompanying functions. It will involve writing new code as well as reusing (wrapping) existing functions. 

By linear digital filter we mean a single-input single-output system which implements a linear difference equation and can be fully described by the impulse response. It is also called a linear time-invariant system. 

The design I propose is similar to the design of `scipy.spatial.transform.Rotation`. The digital filter is represented by `DigitalFilter` class, which encapsulates internal representation of the filter and has the following core functionality:

- Initialize from and convert to commonly used representations
    * Transfer function coefficients "a" and "b": `from_tf`/`as_tf`.
    * Zeros, poles and gain: `from_zpk`/`as_zpk`.
    * Sequence of second order sections: `from_sos`/`as_sos`.
- Create cascade and parallel filters
    * To implement cascade processing we can use `__mul__` operator: `C = A * B`.
    * To implement parallel processing we can use `__add__` operator: `C = A + B`.
    * Multiplication by a constant should be supported too:`C = 0.5 * A + 0.5 * B`.
- Query filter properties
    * Frequency response
    * Impulse response
    * Step response
- Filter a signal. Most likely a single method `filter` should be provided, but which can be supplied with additional arguments
    * Default call should implement `lfilter` logic
    * Initial conditions can be supplied, covering `lfiltlc, lfilter_zi` and maybe some other logic
    * Filtering with zero phase shift with `filtfilt` logic 
    * With linear-phase FIR filters, a result similar to `filtfilt` can be achieved by shifting the output by the fixed number of taps (constant group delay), perhaps such logic could also be activated with the argument
   
On top of that updated and improved filter design functionality should be provided. It could be implemented as class (factory) methods, but it will lead to a lot of logic concentrated within `DigitalFilter` namespace. So probably a better idea is to provide this logic as standalone functions. At the end these approaches might be very close. 

For the updated filter design functionality I think we should strive for the following:

- Functions or methods and their arguments have good, descriptive names
- Less entry points and good conceptual generalization
- Arguments should be intuitive and have good default values. Maybe special "no expert usage" functions or methods should exist. For example, a user should not think how many coefficients he needs to create a good low-pass FIR filter with a given cutoff frequency. Low-pass with delayed compensation should be done with a short line of code with minimum thinking. Something like that `DigitalFilter.simple_fir(cutoff=0.1, compensate_delay=True).filter(x)`
- Consistent and logical approach to frequency specification. Probably the best idea is to accept the sampling frequency for more intuitive treatment, but set it to 1 by default which will mean that all frequencies are measured as fractions of the sampling frequency, i. e. "normalized frequency" in cycle/sample is used.

This part about reworking filter design approach and implementation is certainly more difficult and requires more considerations and ideally suggestions from people who use DSP professionally on daily basis.