Pulse Detector is a python class for detecting subpulses in a pulse. Generally a user creates an instance of a detector for a specific pulse type, and then calls the methods `detect_frequency` and `detect_time` to detect subpulses for individual pulses generated with the same parameters.

The detection algorithm works as such: First it finds the maximum value of the pulse intensity, then it selects a range of points around this maximum value to do a least squares fit to a gaussian. This gaussian is recorded as a subpulse and is subtracted from the signal. These steps are repeated until an index is repeated, the highest point is below the cuttoff value, or the number of recorded subpulses would exceed the maximum number given.

### Inputs
* time_axis: A full time axis, such as one returned by `get_time_domain` from the `fel_pulse` class
* pulse_duration: duration of the pulse in time
* pulse_center: Generally 0
* time_spacing: The difference between 2 consecutive points on the time axis. Usually use `get_time_spacing` from the `fel_pulse` class
* frequency_axis: A frequency axis, such as one returned by `get_pos_freq_domain` from the `fel_pulse` class
* bandwidth: The bandwidth of the pulse type
* central_frequency: The center of the pulse in frequency
* frequency_spacing: The difference between 2 consecutive points on the frequency axis. Usually use `get_freq_spacing` from the `fel_pulse` class
* amplitude: Unless specified otherwise in the fel_pulse class, this should be 1
* max_freq_subpulses: The length of the returned array containing the frequency subpulse information
* max_time_subpulses: The length of the returned array containing the time subpulse information
* cutoff: (default 0.1), The fraction of the peak of the average pulse intensity at which to stop looking for subpulses

### Usage
