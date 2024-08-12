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

## Examples
### Generating a Pulse
To generate a pulse, we call the `fel_pulse` function.
The required inputs are the pulse duration, bandwidth, and central frequency. In time the pulse is always centered around 0.
```
from fel_pulse import fel_pulse
pulse = fel_pulse(pulse_duration = 25, bandwidth = 0.55, central_freq = 45)
```
By default the input units are eV for frequencies and femtoseconds for time, however input and output units can also be switched to atomic units.
### Frequency Series
The frequency series provides the spectral information of a pulse, correspoding to the Fourier transform of its time series. To get the frequency axis you use the function `get_freq_domain` or `get_pos_freq_domain`, depending on whether you want to use the complete frequency series or an adjusted one that only contains the positive frequencies. The corresponding functions to get the frequency series are `get_freq_series` and `get_pos_freq_series`. For example, to plot the frequency series of a pulse, you might write something like this:
```
from matplotlib import pyplot as plt
import numpy as np
freq_domain = pulse.get_pos_freq_domain()
freq_series = pulse.get_pos_freq_series()
plt.plot(freq_domain, np.square(np.abs(freq_series)))
```
Which would generate a plot similar to this:

![The plotted frequency series of generated pulse, but so zoomed out no features are visible]
![example_freq_zoomout](https://github.com/user-attachments/assets/c8213474-97eb-4559-addc-e8e57fa23ddb)


But here we can't see anything, so let's zoom in some. Here the fact that frequency 0 is at index 0 is used to get indeces for the frequency range we want to look at. For this the `get_freq_spacing` function is used, which returns the spacing between 2 consecutive points on the frequency axis.
```
freq_spacing = pulse.get_freq_spacing()
f_start = int(44 / freq_spacing)
f_end = int(46 / freq_spacing)
plt.plot(freq_domain[f_start:f_end], np.square(np.abs(freq_series))[f_start:f_end])
```
![A more zoomed in version of the previous plot, now there are visible distinct spikes in the pulse]
![example_freq_zoomin](https://github.com/user-attachments/assets/123a2f5e-fe25-47fc-aa33-f69ad60416db)



Now we can see the spikes in the pulse.
### Time Series
The time series of a pulse usually has very rapid oscillation modulated by a slower-varying envelope. In our code, the time envelope is calculated and stored in the `get_time_envlope` variable. For example, to get the time axis you use the function `get_time_axis`, and `get_time_series` and `get_time_envlope` for the series and corresponding envelope. Since time is centered around 0, for zooming in we base the central point at half the length of the axis and use the function `get_time_spacing` to get the spacing between two consecutive points on the time axis. If we want to see the time profile of a pulse along with its envelope, it can be done as such:
```
time_series = pulse.get_time_series()
time_domain = pulse.get_time_domain()
time_envelope = pulse.get_time_envelope()
time_spacing = pulse.get_time_spacing()
domain_len = len(time_domain)
zoom_range = 50
t_start = int((domain_len/2) - (zoom_range / time_spacing))
t_end = int((domain_len/2) + (zoom_range / time_spacing))
plt.plot(time_domain[t_start:t_end], time_series[t_start:t_end])
plt.plot(time_domain[t_start:t_end], time_envelope[t_start:t_end])
```
![The plotted time series of generated pulse with a line for the envelope plotted as well]
![example_time_zoomout](https://github.com/user-attachments/assets/70829c2b-2d0a-47ae-874d-0c54ce5b27dd)


In blue is the time signal, and in orange is the envelope. If we again zoom by lowering the variable `zoom_range` to 0.5 we can see the oscillations of the time signal inside the envelope.

![A more zoomed in version of the previous plot, now there are visible distinct oscillations in the pulse]
![example_time_zoomout](https://github.com/user-attachments/assets/dd41b6b5-99aa-4190-93d3-5c92d96bf11a)
