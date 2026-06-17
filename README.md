# Design and Implementation of a 5-Band Graphic Equalizer

An interactive 5-band graphic audio equalizer system developed using MATLAB and Simulink. This project divides an audio signal into multiple frequency bands, allowing independent digital gain control over each standard band to dynamically shape and manipulate the output sound spectrum.

## Project Files

You can click the links below to directly access and view the project files:

*   **MATLAB GUI Application Code**: [Click Here to View Project_GUI_Code.m](Project_GUI_Code.m) — Handles application interface, file loading, real-time user gain adjustments, and domain rendering.
*   **MATLAB Filter Design Script**: [Click Here to View Filter design.m](Filter%20design.m) — Contains the core equations and scripts for individual band visualization.
*   **Simulink Circuit Model**: [Click Here to View Simulink.slx](Simulink.slx) — The block diagram pipeline integrating processing blocks and filter arrays.
*   **UI Layout Background**: [Click Here to View Background.jpg](Background.jpg) — Custom theme image skin used for the application interface dashboard.
*   **Comprehensive Project Report**: [Click Here to View Project Report (PDF)](project%20report%20sns%20_2.pdf) — Complete academic implementation report covering theoretical filter frameworks and validation outputs.

---

## Technical Overview & Features

### 1. Filter Design (MATLAB Core)
*   **Filter Type**: 3rd-Order Butterworth Bandpass Filters chosen for smooth, maximally flat passband characteristics.
*   **Bandwidth Control**: Designed with a constant Quality Factor ($Q = \sqrt{2}$) to ensure clean octave spacing and minimize phase distortions upon summation.
*   **ISO Standard Frequency Bands**:
    *   **Band 1**: $f_c = 63\text{ Hz}$ (Lower Cutoff: $44.55\text{ Hz}$ | Upper Cutoff: $89.10\text{ Hz}$)
    *   **Band 2**: $f_c = 250\text{ Hz}$ (Lower Cutoff: $176.78\text{ Hz}$ | Upper Cutoff: $353.55\text{ Hz}$)
    *   **Band 3**: $f_c = 1\text{ kHz}$ (Lower Cutoff: $707.11\text{ Hz}$ | Upper Cutoff: $1414.21\text{ Hz}$)
    *   **Band 4**: $f_c = 4\text{ kHz}$ (Lower Cutoff: $2828.43\text{ Hz}$ | Upper Cutoff: $5656.85\text{ Hz}$)
    *   **Band 5**: $f_c = 16\text{ kHz}$ (Lower Cutoff: $11313.71\text{ Hz}$ | Upper Cutoff: $22627.42\text{ Hz}$)

### 2. Real-Time Interactive GUI
*   **Audio Loading**: Asynchronously imports `.mp3` or `.wav` files into the software workspace.
*   **Dynamic Sliders**: Provides individual linear control bars mapped to logarithmic decibel conversions ($\pm12\text{ dB}$) for custom attenuation or boost.
*   **Domain Analysis Plots**: Includes distinct visualization frames to actively display time-domain waveforms, frequency-domain spectra via FFT, and composite filter magnitude characteristics.

### 3. Simulink Processing Stream
*   Implements a modular framework utilizing standard DSP System Toolbox elements.
*   Leverages `From Multimedia File` streaming blocks, dynamic structural `Filter Designer` arrays, `dB Gain` matrices, a signal summation pipeline, and real-time auditory playback loops using an `Audio Device Writer`.

---

## How to Run the Application

1. Open **MATLAB** on your machine.
2. Ensure you have the **DSP System Toolbox** installed.
3. Keep all files (`Project_GUI_Code.m`, your model file, and `Background.jpg`) inside the same working directory.
4. Run the `Project_GUI_Code.m` script or open it via MATLAB App Designer.
5. Click on the **LOAD** button to choose your preferred track from the dropdown, adjust the sliders, and interact with the **PLOT** and **PLAY** options.
