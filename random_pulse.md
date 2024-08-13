The `random_pulse` class generates FEL pulses using random numbers. It is NOT recommended to use this class. Instead it is recommended to use the `fel_pulse` class as a wrapper for this class.

### Inputs:
* `amplitude`: The peak amplitude that the random numbers are generated at
* `freq_sample_start`: The frequency (eV) to start assigning random numbers to the frequencies
* `freq_sample_end`: The frequency (eV) to end the assigning of random numbers
* `zeros_end`: The frequency (eV) to end the zero-padding at
* `freq_spacing_factor`: The sample spacing multiplier of the frequencies: multiplier * 2 * pi * fel_pulse_duration. should be <= 0.1.
* `fel_pulse_duration`: The FWHM of the pulse squared in the temporal domain (fs)
* `envelope_shape`: The fuction of the envelope, currently only 'gauss' is supported
* `random_mod_function`: Only 'gauss', 'none' right now - changes the amplitude of the random numbers generated
* `random_mod_fwhm`: The bandwidth (eV) of the random numbers (FWHM) (in intensity) of the function modifying the random numbers
* `random_mod_center`: The central wavelength (eV) of the mod function
* `normalize`: Whether to normalize around the 'multiplier' input

### Outputs:
* `get_time_series`: (np array) Returns time series of the generated pulse that corresponds with the time domain
* `get_time_domain`: (np array) Returns the time axis
* `get_time_spacing`: (float) Returns spacing between elements of the time domain
* `get_time_envelope`: (np array) Returns the envelope of the time series
* `get_freq_series`: (np array) Returns the frequency series of the generated pulse that corresponds with the frequency domain
* `get_freq_domain`: (np array) Returns the frequency axis
* `get_pos_freq_series`: (np array) Returns the frequency series of the generated pulse that corresponds with the positive frequency domain. The negative frequencies can be ignored during analysis because the negative frequencies are the complex conjugate of the positive frequencies.
* `get_pos_freq_domain`: (np array) Returns the positive frequency axis
* `get_freq_spacing`: (float) Returns spacing between elements of the frequency domain