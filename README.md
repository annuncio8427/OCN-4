## Aim 
To simulate a WDM system using Python and analyze channel separation and insertion loss.

## Apparatus/Software Required
	Python (NumPy)
	Google Colab or Jupyter Notebook

## Theory
	WDM allows multiple optical signals at different wavelengths to be transmitted simultaneously over a single fiber.
	Channel spacing determines spectral efficiency and crosstalk.
	Insertion loss is the reduction in signal power due to multiplexing/demultiplexing.

## Formula:
"Insertion Loss (dB)"=P_in-P_out
"Channel Spacing"=Δλ

## 1
## Setup Environment
Info
Prepare Python environment for simulation.
	Import NumPy and Matplotlib
	Define channel wavelengths and powers

## 2
## Define WDM Parameters
Specify input wavelengths and powers.
Example: λ = [1550, 1552, 1554] nm, Pin = -2 dBm
	Choose 3 channels
	Assign equal input power

## 3
## Calculate Output Power
Simulate insertion loss for each channel.
Insertion Loss = Pin - Pout
	Assume ~1 dB loss per channel
	Compute Pout

## 4
## Plot WDM Spectrum
Visualize channel separation.
	Use Matplotlib to plot wavelength vs power
	Label each channel peak

## 5
## Analyze Results
Success
Interpret the simulation output.
	Channels separated with ~1–2 dB insertion loss
	Verify spacing Δλ = 2 nm

## Sample Output

<img width="567" height="916" alt="image" src="https://github.com/user-attachments/assets/bb95ae68-2c1e-4a60-85b1-9a6f8d17d63c" />

<img width="571" height="463" alt="image" src="https://github.com/user-attachments/assets/afbd1d92-adba-4473-9176-b4c47e57172a" />

## Python Code 
```py
import numpy as np
import matplotlib.pyplot as plt

w = np.linspace(1545, 1555, 2000)
center, bw, n = 1550, 0.2, 5

# Individual channels
for spacing in [0.8]:
    ch = [np.exp(-(w-(center+(i-2)*spacing))**2/(2*bw**2))
          for i in range(n)]
    plt.figure()
    for i, c in enumerate(ch):
        plt.plot(w, c, '--', label=f'Ch {i+1}')
    plt.xlabel("Wavelength (nm)")
    plt.ylabel("Power")
    plt.title("Individual WDM Channels")
    plt.legend()
    plt.grid()
    plt.show()

    plt.figure()
    plt.plot(w, np.sum(ch, axis=0))
    plt.xlabel("Wavelength (nm)")
    plt.ylabel("Power")
    plt.title("Multiplexed WDM Signal")
    plt.grid()
    plt.show()

# Effect of channel spacing
plt.figure()
for s in [0.2, 0.8, 1.6]:
    ch = [np.exp(-(w-(center+(i-2)*s))**2/(2*bw**2))
          for i in range(n)]
    plt.plot(w, np.sum(ch, axis=0), label=f'Spacing = {s} nm')

plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Effect of Channel Spacing in WDM")
plt.legend()
plt.grid()
plt.show()
```
## Sample Output

<img width="382" height="492" alt="image" src="https://github.com/user-attachments/assets/2b2a273d-9918-428e-afcf-dc845872717a" />

<img width="426" height="245" alt="image" src="https://github.com/user-attachments/assets/d0859c61-c590-4275-bffe-8560155767c7" />


## Result 

Channels separated with ~1–2 dB insertion loss.
