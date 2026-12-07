```markdown
# RF Link Budget Analysis and Performance Evaluation

A Python-based RF engineering project focused on analyzing wireless communication link performance through mathematical modeling and simulation.

## Objectives

* Calculate Free Space Path Loss (FSPL).
* Calculate Effective Isotropic Radiated Power (EIRP).
* Estimate received signal power.
* Evaluate link margin against receiver sensitivity.
* Analyze the impact of distance, frequency, and transmit power on RF link performance.

## Methodology

The project implements the following RF link budget equations:

1. **Free Space Path Loss**

   $$FSPL = 32.44 + 20\log_{10}(f_{MHz}) + 20\log_{10}(d_{km})$$

2. **Effective Isotropic Radiated Power**

   $$EIRP = P_{TX} + G_{TX} - L_{TX}$$

3. **Received Signal Power**

   $$P_{RX} = EIRP + G_{RX} - L_{RX} - FSPL$$

4. **Link Margin**

   $$M_{link} = P_{RX} - S_{RX}$$

## Simulation Parameters

| Parameter | Value |
| :--- | :--- |
| TX Power | 30 dBm |
| TX Antenna Gain | 6 dBi |
| RX Antenna Gain | 3 dBi |
| TX Cable Loss | 2 dB |
| RX Cable Loss | 1 dB |
| Receiver Sensitivity | -100 dBm |
| Operating Frequency | 450 MHz |
| Baseline Distance | 1 km |

All parameters are illustrative assumptions for educational simulation.

## Tools and Technologies

* Python
* NumPy
* Pandas
* Matplotlib
* Jupyter Notebook

## Simulation Experiments

1. FSPL versus distance analysis.
2. Received power versus distance analysis.
3. Link margin evaluation.
4. Frequency-dependent propagation analysis.
5. Transmit power sensitivity analysis.

## Limitations

The current implementation uses an ideal free-space propagation model. Terrain, obstacles, diffraction, multipath fading, atmospheric attenuation, and interference are not included.

Simulation outputs represent theoretical estimates, not field measurement results.

## Author

**Mirza Wisnu Armano**  
Electrical Engineering — Telecommunications  
Independent RF Engineering Learning Project

```
