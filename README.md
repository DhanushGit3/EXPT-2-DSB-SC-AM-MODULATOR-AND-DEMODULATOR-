# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation.
# Code
<img width="1433" height="1425" alt="WhatsApp Image 2026-12-29 at 8 34 28 AM" src="https://github.com/user-attachments/assets/5a5e5be8-17c1-4279-be92-8878e568dbc2" />
<img width="1600" height="1415" alt="WhatsApp Image 2026-12-29 at 8 34 28 AM (1)" src="https://github.com/user-attachments/assets/bae656d0-0cc7-4940-89d7-c39cbd05f76a" />


# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="776" height="1600" alt="WhatsApp Image 2026-12-29 at 8 34 28 AM (2)" src="https://github.com/user-attachments/assets/31549127-c3ea-4955-9785-7021ee3500d8" />




# CALCULATION

<img width="972" height="1600" alt="WhatsApp Image 2026-12-29 at 8 34 18 AM" src="https://github.com/user-attachments/assets/1eb5a5b4-3fe2-4b3b-bfcc-43f5660c01d3" />

<img width="1585" height="595" alt="WhatsApp Image 2026-12-29 at 8 34 17 AM" src="https://github.com/user-attachments/assets/15862b50-8084-4cbd-8fdc-4f9abc5925a3" />




# MODEL GRAPH

<img width="1584" height="912" alt="WhatsApp Image 2026-12-29 at 8 34 17 AM (1)" src="https://github.com/user-attachments/assets/dd12a3c1-5760-45ef-836b-8cc45e41fd8e" />

# Marks split up

<img width="1527" height="869" alt="WhatsApp Image 2026-12-29 at 8 34 17 AM (2)" src="https://github.com/user-attachments/assets/218e5dce-cda6-437f-90bd-6a263d14dabc" />


# RESULT

<img width="1600" height="612" alt="WhatsApp Image 2026-12-29 at 8 34 17 AM (3)" src="https://github.com/user-attachments/assets/ba0085c0-65f6-45ba-8050-c08722ae37c2" />


