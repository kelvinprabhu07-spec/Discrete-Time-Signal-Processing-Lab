# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 
~~~scilab

clc;
clear;
close;

// =================================
// READ AUDIO FILE
// =================================

// Keep audio.wav in Documents folder
[x, Fs] = wavread("C:/Users/kelvin prabhu .G/Documents/audio.wav");

// Convert stereo audio into mono
if size(x,2) > 1 then
    x = mean(x,2);
end

x = x(:);

// Number of samples
N = length(x);

// Time axis
t = (0:N-1)'/Fs;

// =================================
// ORIGINAL AUDIO DFT
// =================================

X = fft(x);

// Frequency axis
freq = (0:N-1)'*Fs/N;

// Positive and negative frequencies
freq(freq > Fs/2) = freq(freq > Fs/2) - Fs;

// =================================
// REMOVE UNWANTED FREQUENCIES
// =================================

// Remove frequency range 900 Hz to 1100 Hz

Y = X;

index = find(abs(freq) >= 900 & abs(freq) <= 1100);

Y(index) = 0;

// =================================
// FILTERED AUDIO SIGNAL
// =================================

y = real(ifft(Y));

// Filtered signal DFT
Z = fft(y);

// Positive frequency axis
f = (0:floor(N/2))'*Fs/N;

// =================================
// DISPLAY OUTPUT
// =================================

scf(1);

// Original audio signal
subplot(2,2,1);
plot(t,x);
title("ORIGINAL AUDIO SIGNAL");
xlabel("Time (Seconds)");
ylabel("Amplitude");

// Original audio spectrum
subplot(2,2,2);
plot(f,abs(X(1:length(f)))/N);
title("ORIGINAL AUDIO SPECTRUM");
xlabel("Frequency (Hz)");
ylabel("Magnitude");

// Filtered audio signal
subplot(2,2,3);
plot(t,y);
title("FILTERED AUDIO SIGNAL");
xlabel("Time (Seconds)");
ylabel("Amplitude");

// Filtered audio spectrum
subplot(2,2,4);
plot(f,abs(Z(1:length(f)))/N);
title("FILTERED AUDIO SPECTRUM");
xlabel("Frequency (Hz)");
ylabel("Magnitude");

// =================================
// PLAY FILTERED AUDIO
// =================================

// Uncomment the next line if you want
// to play the filtered audio

// sound(y, Fs);

disp("DFT ANALYSIS COMPLETED");
disp("UNWANTED FREQUENCIES REMOVED");
~~~
# OUTPUT: 
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/c610e6eb-920c-4e70-a849-9665ecb49397" />


# RESULTS
Thus, the audio signal was successfully analyzed using DFT in SCILAB, unwanted frequency components were removed, and the original and filtered audio spectra were obtained.
