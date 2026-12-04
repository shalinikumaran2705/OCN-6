# Optical Amplifier (EDFA) Performance Analysis

## Aim: 
To study the gain and noise performance of an Erbium Doped Fiber Amplifier (EDFA) using Python simulation.

## Apparatus/Software Required:
	Python (NumPy) in Google Colab

## Theory:
	EDFA amplifies optical signals in the C band (1530–1565 nm) using stimulated emission.
	Gain depends on wavelength and pump power.
	Noise figure quantifies SNR degradation.

## Formulas:
## Key Equations
## 1. Gain
Amplifier gain:
G=P_out/P_in 

Gain in dB:
G_dB=10〖log⁡〗_10 (P_out/P_in )

________________________________________
## 2. ASE Power
P_ASE=2n_sp (G-1)hνB_o

where:
	n_sp= spontaneous emission factor 
	G= amplifier gain (linear) 
	h= Planck's constant 
	ν= optical frequency 
	B_o= optical bandwidth 
________________________________________
## 3. Noise Figure
Noise Factor:
F=(SNR_in)/(SNR_out )

For EDFA:
F=2n_sp  (G-1)/G

Noise Figure in dB:
NF=10〖log⁡〗_10 (F)

For high-gain EDFAs (G≫1):
NF≈10〖log⁡〗_10 (2n_sp)

Typical commercial EDFAs have:
NF≈4"-" 6" dB"

________________________________________
## Typical Practical Values
Parameter	Typical Value
Pump wavelength	980 nm / 1480 nm
Signal wavelength	1530–1565 nm
Peak gain	25–40 dB
Saturation output power	10–23 dBm
Noise figure	4–6 dB
Fiber length	5–20 m

## Sample Output
   	Graph: Gain spectrum curve peaking near 1550 nm.
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/15e6aaff-d3f3-42d1-aa76-66bb575b6c93" />
<img width="518" height="469" alt="image" src="https://github.com/user-attachments/assets/cce70c57-34f5-4634-a90e-df47c4e45b62" />
<img width="561" height="461" alt="image" src="https://github.com/user-attachments/assets/0f298da2-0dc1-43fd-bab6-0641a5210748" />

## Python Code
```py

import numpy as np
import matplotlib.pyplot as plt

h, c, lam, n_sp, B, Pin = 6.626e-34, 3e8, 1550e-9, 1.2, 50e9, 1e-6
nu = c / lam

pump = np.linspace(0.01, 0.2, 50)
G = 1 + 50 * (pump / (pump + 0.05))
G_dB = 10 * np.log10(G)

wavelength = np.linspace(1525, 1565, 100)
G_spec = 30 * np.exp(-((wavelength - 1535)/10)**2)

F = 2 * n_sp * (G - 1) / G
NF_dB = 10 * np.log10(F)
P_ASE = 2 * n_sp * (G - 1) * h * nu * B

plt.figure()
plt.plot(pump, G_dB)
plt.xlabel("Pump Power (W)")
plt.ylabel("Gain (dB)")
plt.title("Gain vs Pump Power")
plt.grid()

plt.figure()
plt.plot(wavelength, G_spec)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Gain (dB)")
plt.title("EDFA Gain Spectrum")
plt.grid()

plt.figure()
plt.plot(G_dB, NF_dB)
plt.xlabel("Gain (dB)")
plt.ylabel("Noise Figure (dB)")
plt.title("Noise Figure vs Gain")
plt.grid()

plt.show()
```
## Output

<img width="563" height="455" alt="image" src="https://github.com/user-attachments/assets/e9f23480-f288-4ede-9125-46f8e5210d84" />

<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/72cf0877-4cd6-444d-bb3b-544723a57efe" />

<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/d66be0db-0e43-4545-ac26-2266266c7a0b" />

## Result

EDFA provides ~20–24 dB gain with ~5 dB noise figure.
