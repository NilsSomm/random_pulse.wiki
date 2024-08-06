`fel_pulse` is a class that utilizes the `random_pulse` class to generate a random fel pulse. Using this class is recommended to generate pulses.

### Inputs:
* pulse_duration: Width of the FWHM of the average intensity envelope of the time signal. fs in 'si' unit set.
* bandwidth: Width of the FWHM of the average intensity envelope of the frequency signal. eV in 'si' unit set.
* central_freq: Central frequency of the frequency signal. eV in 'si' unit set
* amplitude: Height factor of the signal
* freq_spacing_factor: Defines frequency spacing by the formula frequency spacing = freq_spacing_factor*2*pi/pulse_duration. Should be set to at most 0.02. The smaller the more points, but the longer it takes to generate the pulse.
* units_in: Input units, 'si' or 'au'.
* units_out: Output units, 'si' or 'au'

### Outputs
* get_time_series: (np array) Returns time series of the generated pulse that corresponds with the time domain
* get_time_domain: (np array) Returns the time axis
* get_time_spacing: (float) Returns spacing between elements of the time domain
* get_time_envelope: (np array) Returns the envelope of the time series
* get_freq_series: (np array) Returns the frequency series of the generated pulse that corresponds with the frequency domain
* get_freq_domain: (np array) Returns the frequency axis
* get_pos_freq_series: (np array) Returns the frequency series of the generated pulse that corresponds with the positive frequency domain. The negative frequencies can be ignored during analysis because the negative frequencies are the complex conjugate of the postive frequencies.
* get_pos_freq_domain (np_array) - Returns the positive frequency axis
* get_freq_spacing (float) - Returns spacing between elements of the frequency domain