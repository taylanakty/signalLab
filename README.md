# SignalLab

**A desktop signal processing workbench** for loading, analysing, filtering and visualising sampled signals – built with Python (NumPy, SciPy, PySide6).

> 🔒 **Showcase repository.** The source code is private. This page shows what SignalLab does.
> A live demo is available on request.
>
> **Status:** In active development (v0.7, pre-release).

![SignalLab – radar analysis of a real recording](./images/screenshot-radar.png)

## What It Does
SignalLab takes measured signals (WAV, CSV/TXT) and lets you run a complete signal processing workflow from one interface: inspect the signal, look at its spectrum, design and apply filters, remove noise, compare results and export publication-ready figures.

It was started as a tool for my graduation project – contactless breathing monitoring with a 24 GHz CW Doppler radar – and grew into a general-purpose DSP workbench. The recordings of the project's own radar board open directly in SignalLab.

## Features

| Area | Capabilities |
|---|---|
| **Import** | WAV (8/16/24/32-bit, multi-channel), CSV/TXT with automatic delimiter, header and sampling-rate detection (time columns with units such as `time_ms`), missing-value handling |
| **Time domain** | RMS, peak-to-peak, crest factor, energy, skewness, kurtosis, zero crossings |
| **Spectral analysis** | FFT with window-gain correction, Welch PSD, STFT / spectrogram, peak and harmonic search, THD, leakage analysis |
| **Filter design** | IIR (Butterworth, Chebyshev I/II, elliptic, Bessel) and FIR (window, Kaiser, equiripple); low/high/band-pass, band-stop; minimum-order suggestion from a specification |
| **Filter analysis** | Magnitude, phase, group delay, impulse/step response, pole-zero plot, stability and settling-time check |
| **Noise** | AWGN, white, pink, brownian, impulse, sinusoidal and mains (50/60 Hz) noise models with target SNR; noise profiling (distribution, spectral colour, tones) |
| **Quality metrics** | SNR, MSE, RMSE, MAE, PSNR; filter ranking and Monte Carlo evaluation with confidence intervals |
| **Wavelets** | DWT/IDWT with Daubechies, Symlet and Coiflet families (implemented from scratch), wavelet denoising |
| **Correlation** | Auto/cross-correlation, time-delay and period estimation |
| **Radar** *(experimental)* | I/Q plane, DC offset removal, phase extraction and unwrapping, breathing-rate estimation |
| **Export** | PNG / SVG / PDF figures, project files (`.slproj`), command-line interface |

**Also included:** Turkish-first interface (with English UI strings), light and dark themes, a built-in Learning Centre with 35 DSP topics (Turkish), 9 guided scenarios, example projects and a 4-panel comparison board.

**Testing:** Algorithms are verified against closed-form results with about 700 automated tests.

## Examples

### Radar Breathing Analysis
A **real recording** from the project's radar board (ESP32 + ADS1115, 200 Hz) with a chest-motion simulator set to 14 breaths/min. SignalLab measures **13.9 breaths/min**:

![Radar Breathing](./images/radar-breathing.png)

I/Q plane of a real recording from the DC-coupled board (12.5 kHz): the target's motion traces the circle that phase demodulation relies on.

![I/Q Plane](./images/radar-iq-plane.png)

### Filter Design & Filtering
| IIR Filter Design | Filter Effect |
|---|---|
| ![Filter Design](./images/filter-design.png) | ![Filter Effect](./images/filter-effect.png) |

Minimum-order filter suggestion for a band-pass specification – Butterworth, Chebyshev I/II, elliptic and FIR candidates compared:

![Filter Suggestion](./images/screenshot-filter-suggestion.png)

### Spectrum & Noise
![Spectrum](./images/spectrum.png)

Spectrogram of a chirp (20 → 200 Hz):

![Spectrogram](./images/spectrogram.png)

Wavelet denoising (sym8, 5 levels, SURE rule):

![Wavelet Denoising](./images/wavelet-denoise.png)

Monte Carlo comparison of filters over 100 trials:

![Monte Carlo](./images/monte-carlo.png)

## Tech Stack
Python · NumPy · SciPy · pandas · Matplotlib · PySide6 (Qt)

## Author
Recep Taylan Akutay – [@taylanakty](https://github.com/taylanakty)

## License
© 2026 Recep Taylan Akutay. **All Rights Reserved.** See [LICENSE](./LICENSE).
