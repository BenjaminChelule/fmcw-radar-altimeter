# Low-cost FMCW radar altimeter for high-altitude balloons

High-altitude balloon (HAB) payloads usually get altitude from a barometer or GNSS, and neither gives height above the ground. Radar altimeters do, but existing designs are either too heavy and expensive for a student payload or, like the MIT coffee-can radar, limited to short range. This project keeps the coffee-can radar's 2.4 GHz front end and replaces its analogue modulator and sound card with an STM32F4 that generates a 50 MHz triangular sweep, plus a custom IF chain sampled at 2.4 MSPS.

In simulation, the design measures altitude to within a few centimetres from 30 m to 25 km. A revised IF chain built on stripboard matched its simulated response on the bench.

I built it for my UCT EEE4022S final-year project, *Design of a Low-Cost FMCW Radar Altimeter for High-Altitude Balloons*, supervised by Dr Stephen Paine.

<p align="center">
  <a href="docs/images/stripboard-if-chain.jpg"><img src="docs/images/stripboard-if-chain.jpg" alt="The revised IF chain on stripboard" width="520"></a>
</p>

## How it works

```mermaid
flowchart LR
    MCU["STM32F446RE<br/>DAC triangle sweep<br/>10 ms per leg"] -->|"tuning voltage"| VCO["VCO<br/>2.45 GHz ± 25 MHz"]
    VCO --> TX["Tx can antenna"]
    TX -.->|"ground echo"| RX["Rx can antenna"]
    VCO -->|"LO"| MIX["Mixer"]
    RX --> MIX
    MIX -->|"beat 1 kHz – 834 kHz"| HP["2 × coupling high-pass<br/>10.6 kHz"]
    HP --> AMP["4 op-amp gain stages<br/>43–53 dB"]
    AMP --> LPF["5th-order Butterworth<br/>LC low-pass, 1.05 MHz"]
    LPF --> PROT["Buffer to 1.65 V<br/>+ Schottky clamps"]
    PROT --> ADC["STM32F4 ADC<br/>12-bit, 2.4 MSPS"]
    ADC -->|"UART"| PC["Python pipeline<br/>FFT → altitude + vertical speed"]
```

- **Sweep.** The DAC drives the VCO across 50 MHz in a symmetric triangle with 10 ms legs. The range resolution is c / 2B = 3 m, and sub-bin interpolation of the FFT peak gives centimetre-level accuracy.
- **Beat band.** From 30 m to 25 km the beat frequency runs from 1 kHz to 834 kHz, inside the ADC's 1.2 MHz Nyquist limit.
- **Leakage and range compensation.** Two coupling high-pass stages at 10.6 kHz suppress the strong direct Tx→Rx leakage. They also flatten out the echo's growth near the ground, which takes over part of the job of gain control.
- **ADC protection.** The final stage biases the signal to mid-scale (1.65 V) and clamps it, so an overdriven chain can't damage the microcontroller.
- **Processing.** Each leg is Hann-windowed and passed through an FFT, and the peak is found with sub-bin interpolation. The up legs and down legs are averaged separately. Their mean cancels the Doppler error, and their difference gives the vertical speed.

## Design choices

| Decision | Why |
|---|---|
| Keep the coffee-can RF front end | A known, working 2.4 GHz FMCW front end. The range limit sits in its analogue sweep and audio-rate sampling, not in the RF parts. |
| Symmetric triangle sweep, not sawtooth | At 50 m/s descent, a sawtooth gives a 12–25 m Doppler error. The triangle cancels it and measures the vertical speed at no cost in SNR. |
| 10 ms legs | Puts 25 km (834 kHz) inside the filter band, gains 3 dB over 5 ms legs, and still works at 30 m. |
| Integration 80 ms, rising to 320 ms above 15 km | Longer averaging lowers the noise floor and the lock threshold, which takes the 25 km margin from 1.1 dB to 5.5 dB. The trade-off is a slower update rate, which matters little where the balloon moves slowly. |
| Two coupling high-pass stages at 10.6 kHz | Chosen in simulation as the lowest corner that still detects at the far end of the band. They improve the echo at 300 m by 33 dB compared with the PCB's single 159 kHz corner. |
| Fixed-gain NJM4580 op-amps (revised chain) | The AD603 variable-gain amplifiers (90 MHz bandwidth) oscillated with bench wiring. Slower op-amps that were available locally are more robust, at the cost of electronic gain control. |
| Passive LC Butterworth filter | Replaced the LTC1560-1 elliptic filter IC. It's impedance-scaled to 1 kΩ using standard component values. |
| FERS simulation before hardware | The processing pipeline was built and tested on simulated ADC data matching the hardware exactly while the PCB was being fabricated. |
| Four 18650 cells (2 + 2) for flight | Gives ±6.0–8.4 V, well within the op-amps' rating, and copes with the cold better than AA cells. |

<a href="docs/images/pcb-render.png"><img src="docs/images/pcb-render.png" alt="KiCad render of the first PCB" width="440"></a>
<a href="docs/images/dac-sweep.png"><img src="docs/images/dac-sweep.png" alt="DAC triangle sweep on the scope" width="360"></a>

*Left: the first IF-chain PCB (four layers, 49.5 × 48.5 mm). Right: the DAC triangle sweep on the Nucleo, 49.8 Hz with 10 ms per leg.*

## Findings

| Item | Result |
|---|---|
| Altitude accuracy (simulation) | Within a few centimetres from 30 m to 25 km |
| Maximum range at 1 W (simulation) | 25 km with 320 ms integration, 5.5 dB margin |
| Maximum range at ~25 mW (front end's estimated real power) | About 10 km |
| Descent at 50 m/s (simulation) | Triangle cancels the Doppler error and measures vertical speed to about 1 % |
| Minimum altitude (simulation) | 30 m measured with zero error and more than 45 dB of margin |
| DAC sweep on hardware | Working: 49.8 Hz triangle, 10 ms per leg |
| PCB v1 bench tests | Failed: unprotected MCU interface, regulator fault, miswired tuning amplifier, oscillating AD603 |
| Revised IF chain, gain | 43.8 dB measured, against 43.2 dB designed |
| Revised IF chain, −3 dB corners | 16.2 kHz and 0.97 MHz measured, against 16.2 kHz and 0.93 MHz designed |
| ADC protection under overdrive | Node held between about −0.3 V and 3.6 V |

<a href="docs/images/sim-10km.png"><img src="docs/images/sim-10km.png" alt="Simulated altimeter at 10 km" width="460"></a>
<a href="docs/images/if-chain-response.png"><img src="docs/images/if-chain-response.png" alt="Measured frequency response of the stripboard IF chain" width="360"></a>

*Left: simulated run at 10 km. The echo stands 23.6 dB above the noise floor and is placed at 10 000.00 m. Right: measured response of the stripboard IF chain.*

### Limits of these results

- All altitude results come from simulation. No ground range test or flight test was done.
- Only the DAC sweep runs on hardware. ADC capture over DMA and UART transfer were designed but not finished.
- Raw samples can't go over UART fast enough for the required update rate. A flight unit has to process the signal on board.
- The simulations treat the ground as one flat point target (σ₀ = −12 dB), with 1 W of transmit power, ideal antennas, no payload swing and a perfectly linear VCO. The 25 km result is the most sensitive to these assumptions.
- The revised chain only stopped oscillating once each op-amp had its own local supply decoupling.

## Recommendations

1. Connect the revised IF chain to the RF front end and do a range test against a target several hundred metres away.
2. Move the FFT and averaging onto the STM32F4, so each reading is a few bytes and the UART bottleneck goes away.
3. Add a power amplifier of about 1 W (or larger antennas) to reach 25 km, and measure the actual transmit power.
4. Design a second PCB around the revised chain: clamps on every MCU pin, decoupling at every op-amp, tolerance of either supply rail coming up first, and a signal–ground–power–signal stack-up.
5. Use a more realistic ground model, with distributed targets, terrain and a range of backscatter values.
6. Test how Wi-Fi and Bluetooth interference in the 2.4 GHz band affects the radar.
7. Measure the VCO's real tuning curve and linearise the sweep.
8. Prepare it for flight: enclosure, mass budget, on-board logging, insulation for −50 °C, and a test flight alongside GNSS and a barometer.

## Repository layout

<!-- TODO: adjust to match your actual folders -->

| Path | Holds |
|---|---|
| `thesis/` | LaTeX source of the final report |
| `firmware/` | STM32F446RE code: DAC sweep table, timers and DMA |
| `simulation/fix_scenarios.py` | Sets altitude, ground RCS and transmit power in each FERS scenario from its folder name |
| `simulation/adc_export.py` | Converts FERS output to 12-bit ADC codes through the coupling high-pass stages |
| `simulation/altimeter_pipeline.py` | Processing: range profiles, lock threshold, peak detection, up/down leg combination |
| `hardware/kicad/` | PCB v1 schematic and layout |
| `hardware/ltspice/` | Revised IF chain simulation |
| `docs/images/` | Photos and figures used in this README |

## Try it without hardware

```bash
cd simulation
pip install numpy scipy matplotlib
python fix_scenarios.py runs/            # TODO: check argument
fers runs/10km_1W/altimeter.fersxml      # needs FERS installed; TODO: real file name
python adc_export.py runs/10km_1W/       # TODO: check argument
python altimeter_pipeline.py runs/10km_1W/
```

## Licence

Code is released under the MIT licence. See [LICENSE](LICENSE).
