Pulse Detector is a python class for detecting subpulses in a pulse. Generally a user creates an instance of a detector for a specific pulse type, and then calls the methods `detect_frequency` and `detect_time` to detect subpulses for individual pulses generated with the same parameters.

The detection algorithm works as such: First it finds the maximum value of the pulse intensity, then it selects a range of points around this maximum value to do a least squares fit to a gaussian with formula $A*exp(-Bx^2)$. This gaussian is recorded as a subpulse and is subtracted from the signal. These steps are repeated until an index is repeated, the highest point is below the cuttoff value, or the number of recorded subpulses would exceed the maximum number given.

### Inputs
* `time_axis`: A full time axis, such as one returned by `get_time_domain` from the `fel_pulse` class
* `pulse_duration`: duration of the pulse in time
* `pulse_center`: Generally 0
* `time_spacing`: The difference between 2 consecutive points on the time axis. Usually use `get_time_spacing` from the `fel_pulse` class
* `frequency_axis`: A frequency axis, such as one returned by `get_pos_freq_domain` from the `fel_pulse` class
* `bandwidth`: The bandwidth of the pulse type
* `central_frequency`: The center of the pulse in frequency
* `frequency_spacing`: The difference between 2 consecutive points on the frequency axis. Usually use `get_freq_spacing` from the `fel_pulse` class
* `amplitude`: Unless specified otherwise in the fel_pulse class, this should be 1
* `max_freq_subpulses`: The length of the returned array containing the frequency subpulse information
* `max_time_subpulses`: The length of the returned array containing the time subpulse information
* `cutoff`: (default 0.1), The fraction of the peak of the average pulse intensity at which to stop looking for subpulses

### Output
To detect subpulses, simply call `detect_frequency` or `detect_time`, and pass the signal corresponding to what was input as `frequency_axis` or `time_axis`. An array of shape (n, 3) is returned, where n is the maximum number of subpulses specified. Each element of this array is a group of three numbers, which are:
1. The location of the subpulse on the axis
2. `A` from the formula of the gaussian
3. `B` from the formula of the gaussian

### Example
Here we use the `fel_pulse` class to generate a pulse and then use the `pulse_detector` class to detect the frequency subpulses. Then the highest peak is plotted along with the signal.
```
from pulse_detector import pulse_detector
from matplotlib import pyplot as plt
from fel_pulse import fel_pulse
import numpy as np

#define constants
duration = 0.5
bandwidth = 5.5
center = 540

#create pulse
pulse = fel_pulse(pulse_duration = duration, bandwidth = bandwidth, central_freq = center)

#initialize detector
detector = pulse_detector(pulse.get_time_domain(), duration, 0, pulse.get_time_spacing(), pulse.get_pos_freq_domain(), bandwidth, center, pulse.get_freq_spacing(), 1, 10, 10)

#detect frequency subpulses
detections = detector.detect_frequency(pulse.get_pos_freq_series())

#plot the frequency signal
domain = pulse.get_pos_freq_domain()
plt.plot(domain, np.square(np.abs(pulse.get_pos_freq_series())))

#plot the first detected pulse, which will be the highest peak
plt.plot(domain, detections[0,1] * np.exp(-detections[0,2] * np.square(domain - detections[0,0])))
plt.xlim(left = 530, right = 550)
```
![example_pulse_detection](https://github.com/user-attachments/assets/2b1034b2-75c2-4537-9aa7-d9cfc566ba50)

The rest of the detected subpulses are contained in the `detections` array. If we want to look at a different pulse (generated with the same parameters) we use the same subpulse detector.