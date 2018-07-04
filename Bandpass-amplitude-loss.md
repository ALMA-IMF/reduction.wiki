Typically in the bandpass (BP) calibrator we observe _random_ drops of amplitude as a function of time. This feature appears quite frequently.

The first important thing to do is then to open the calibrated measurement set (MS) and check whether this is due to a single antenna, baseline, polarization or other bad data. If it is not, we investigated the wvr and phase variation over time (use Adam's script to plot this). If nothing obvious comes up, following Luke's advises, we get to the stef after wvr and tsys calibration, and then overplot amp vs. time and phase vs. time for the reference antenna and iterate over all baselines. What we see is that the scatter (noise) on the amplitude is more significant if the phase variations are large. A phase jumps > 30 degrees leads to a sharp drop in the amplitude values. 

# Tests
 - Massive flagging of the bandpass: after flagging all data where the amplitude drop is seen (~50% or more) of the BP, the peak flux density in the final images are not considerably different. This already suggests that the number of outliers points (with smaller amplitudes) must be small compared to the total number of measurements. There is a script that measures the fraction of outliers exceeding a 2sigma threshold. This is typically < 5% even for these cases where the amplitude drop is visible in the weblog figures.

