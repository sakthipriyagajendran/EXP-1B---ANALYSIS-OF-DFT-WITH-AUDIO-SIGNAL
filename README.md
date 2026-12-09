# EXP-1B---ANALYSIS-OF-DFT-WITH-AUDIO-SIGNAL
# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 
```
clc;
clear;
close;

// DFT ANALYSIS OF AUDIO SIGNAL

// Read audio file
[x, Fs] = wavread("audio.wav");

// Convert stereo signal into mono
if size(x,2) == 2 then
    x = (x(:,1) + x(:,2))/2;
end

// Calculate number of samples
N = length(x);

// Time duration
t = (0:N-1)/Fs;

// Display audio details
disp("Audio Sampling Frequency:");
disp(Fs);

disp("Total Number of Samples:");
disp(N);

disp("Audio Duration:");
disp(N/Fs);

// Calculate DFT using FFT
Y = fft(x);

// Calculate magnitude
M = abs(Y);

// Frequency calculation
freq = (0:N-1)*Fs/N;

// Extract positive frequencies
half = floor(N/2);

freq_pos = freq(1:half);
mag_pos = M(1:half);

// Calculate phase spectrum
P = atan(imag(Y), real(Y));
phase_pos = P(1:half);

// Plot results
scf(1);
clf();

subplot(3,1,1);
plot(t,x);
xtitle("Input Audio Signal","Time (s)","Amplitude");
xgrid();

subplot(3,1,2);
plot(freq_pos,mag_pos);
xtitle("DFT Magnitude Spectrum","Frequency (Hz)","Magnitude");
xgrid();

subplot(3,1,3);
plot(freq_pos,phase_pos);
xtitle("DFT Phase Spectrum","Frequency (Hz)","Phase (Radians)");
xgrid();

disp("Audio DFT Analysis Completed Successfully.");
```

# OUTPUT: 
<img width="640" height="480" alt="WhatsApp Image 2026-12-09 at 11 55 38 AM" src="https://github.com/user-attachments/assets/bec14e14-d135-4ab5-a20c-67b92b2c7ecf" />

<img width="700" height="525" alt="WhatsApp Image 2026-12-09 at 11 55 47 AM" src="https://github.com/user-attachments/assets/5f97f4c2-2a4a-4351-a139-f031f4721c08" />


# RESULTS
Thus, the DFT analysis of the audio signal was successfully performed using Scilab. The audio signal was read, transformed into the frequency domain using FFT, and its magnitude and phase spectra were obtained.
