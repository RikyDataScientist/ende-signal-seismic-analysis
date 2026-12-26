# Analysis of the Characteristics of Seismic Signals from Earthquakes in the Ende Region of East Nusa Tenggara in the Time and Frequency Domains Using Bandpass Filtering


![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![ObsPy](https://img.shields.io/badge/ObsPy-Seismology-orange?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📑 Table of Contents

- [Background](#-background)
- [Project Objectives](#-project-objectives)
- [Dataset](#-dataset)
- [Data Processing Workflow](#-data-processing-workflow)
- [Result & Interpretation](#-result--interpretation)
- [Conclusion](#-conclusion)

## 📌 Background

<p style='text-align: justify;'>
This project examines the analysis of seismic signal characteristics from earthquakes in the Ende region, East Nusa Tenggara, using a Digital Signal Processing (DSP) approach. The analysis was carried out in the time domain to observe changes in signal amplitude and statistical characteristics, and in the frequency domain to identify the distribution of the signal’s frequency and energy components.
</p>

<p style='text-align: justify;'>
To reduce noise components in the seismic recordings, this project applied a bandpass filtering method. The signal characteristics before and after the filtering process were compared using time-domain statistical analysis, the Fast Fourier Transform (FFT), and Power Spectral Density (PSD). Furthermore, the effectiveness of the filtering was evaluated using the Signal-to-Noise Ratio (SNR) and PSD.
</p>

<p style='text-align: justify;'>
Through this project, it is hoped that the characteristics of seismic signals in the time and frequency domains can be determined, along with the changes in the signal before and after the arrival of the P-wave, and the effectiveness of bandpass filtering in attenuating noise whilst retaining important information from the seismic signal.
</p>

## 🎯 Project Objectives

<p style="text-align: justify;">
    This project aims to:
</p>

<ol style="text-align: justify;">
    <li>
        Analyze seismic signal characteristics in the time and frequency domains, focusing on amplitude, energy, and frequency distribution.
    </li>
    <li>
        Compare seismic signal characteristics before and after P-wave arrival in both domains.
    </li>
    <li>
        Evaluate bandpass filtering performance in reducing noise while preserving relevant signal characteristics using SNR and PSD.
    </li>
</ol>

## 📂 Dataset

<p style="text-align: justify;">
This project uses secondary data in the form of seismic waveform recordings from an earthquake event in the Ende region, East Nusa Tenggara, Indonesia. The data were obtained through the EarthScope service using the ObsPy library and stored in MiniSEED (`.miniseed`) format.
</p>

### 1. Earthquake Information

| Parameter   | Description     |
| ----------- | --------------- |
| Event       | Ende Earthquake |
| Date        | 14 August 2026  |
| Origin Time | 21:58:21 UTC    |
| Magnitude   | 7.7             |
| Latitude    | -8.3358°        |
| Longitude   | 121.3446°       |
| Depth       | 10 km           |

### 2. Seismic Station Information

| Parameter     | Description |
| ------------- | ----------- |
| Network       | II          |
| Station       | KAPI        |
| Latitude      | -5.0142°    |
| Longitude     | 119.7517°   |
| Data Provider | EarthScope  |

### 3. Dataset Characteristics

| Parameter            | Value                    |
| -------------------- | ------------------------ |
| Data Format          | MiniSEED                 |
| Number of Traces     | 6                        |
| Location Codes       | 00, 10                   |
| Channel Components   | BH1, BH2, BHZ            |
| Sampling Rate        | 40 Hz                    |
| Sampling Interval    | 0.025 seconds            |
| Samples per Trace    | 26,400                   |
| Recording Duration   | 660 seconds (11 minutes) |
| Nyquist Frequency    | 20 Hz                    |
| Frequency Resolution | Approximately 0.00152 Hz |

### 4. Trace Inventory

<p style="text-align: justify;">
The dataset consists of six seismic waveform recordings (traces) from two location codes and three measurement channel components.
</p>

| No. | Trace ID         | Sampling Rate | Number of Samples |
| --- | ---------------- | ------------- | ----------------- |
| 1   | `II.KAPI.00.BH1` | 40 Hz         | 26,400            |
| 2   | `II.KAPI.00.BH2` | 40 Hz         | 26,400            |
| 3   | `II.KAPI.00.BHZ` | 40 Hz         | 26,400            |
| 4   | `II.KAPI.10.BH1` | 40 Hz         | 26,400            |
| 5   | `II.KAPI.10.BH2` | 40 Hz         | 26,400            |
| 6   | `II.KAPI.10.BHZ` | 40 Hz         | 26,400            |

Channel Description:

- `BH1`: First horizontal component.
- `BH2`: Second horizontal component.
- `BHZ`: Vertical component.

### 5. Signal Segmentation

<p style="text-align: justify;">
The seismic waveform is segmented based on the estimated P-wave arrival time, calculated using the IASP91 velocity model through ObsPy TauP.
</p>

| Segment          | Duration    | Samples per Trace |
| ---------------- | ----------- | ----------------- |
| Before P Arrival | 60 seconds  | 2,400             |
| After P Arrival  | 600 seconds | 24,000            |

## 🕹️ Data Processing Workflow

<div align='center'>
    <img src='assets/DataProcessingWorkflow.png'>
</div>

## 📊 Result & Interpretation

### 1. Time-Domain Analysis of Seismic Signals

<p style="text-align: justify;">
Time-domain analysis is conducted to examine the amplitude characteristics of seismic signals, as well as their fluctuation patterns and amplitude variations over time.
</p>

<table>
    <tr>
        <td align='center'>
            <b>II.KAPI.00 Segments</b>
            <img src='assets/plots/time_domain_II.KAPI.00.BH1_segments.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/time_domain_II.KAPI.00.BH2_segments.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/time_domain_II.KAPI.00.BHZ_segments.png'>
        </td>
    </tr>
</table>

<table>
    <tr>
        <td align='center'>
            <b>II.KAPI.10 Segments</b>
            <img src='assets/plots/time_domain_II.KAPI.10.BH1_segments.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/time_domain_II.KAPI.10.BH2_segments.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/time_domain_II.KAPI.10.BHZ_segments.png'>
        </td>
    </tr>
</table>

<p style="text-align: justify;">
Based on the time-domain visualization, differences in waveform characteristics can be observed between the segments before and after the P-wave arrival across all six traces at station II.KAPI. Before the P-wave arrival, the signals exhibit relatively small and irregular amplitude fluctuations around the zero line, indicating relatively low signal variations that may represent background seismic activity, environmental noise, and instrumental noise. In contrast, the segment after the P-wave arrival shows significantly larger oscillations with more prominent positive and negative peaks. These changes indicate increased seismic activity following the P-wave arrival. However, this segment may also contain S-waves, surface waves, and coda phases; therefore, the observed amplitude increase cannot be attributed solely to the P-wave.
</p>

<p style="text-align: justify;">
The statistical analysis supports these observations. The standard deviation increases from 145.05–195.91 counts before the P-wave arrival to 2,308,534–2,952,971 counts afterward. Similarly, RMS values increase from 145.09–195.92 counts to 2,308,534–2,952,973 counts. These increases indicate substantially greater amplitude variations and effective signal amplitudes after the P-wave arrival. Meanwhile, the mean values remain relatively small compared to the standard deviation and RMS, suggesting that signal changes are primarily characterized by amplitude fluctuations rather than shifts in the mean value. Overall, the visualization and statistical parameters demonstrate a significant difference in seismic signal characteristics between the conditions before and after the P-wave arrival.
</p>

---

### 2. Frequency-Domain Analysis of Seismic Signals

#### 2.1 Fast Fourier Transform Analysis

<p style="text-align: justify;">
Fast Fourier Transform (FFT) analysis is performed to examine the amplitude spectrum characteristics of seismic signals in the frequency domain.
</p>

<table>
    <tr>
        <td align='center'>
            <b>FFT Linear Scale II.KAPI.00 Segments</b>
            <img src='assets/plots/fft_II.KAPI.00.BH1_spectrum.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/fft_II.KAPI.00.BH2_spectrum.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/fft_II.KAPI.00.BHZ_spectrum.png'>
        </td>
    </tr>
</table>

<table>
    <tr>
        <td align='center'>
            <b>FFT Linear Scale II.KAPI.10 Segments</b>
            <img src='assets/plots/fft_II.KAPI.10.BH1_spectrum.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/fft_II.KAPI.10.BH2_spectrum.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/fft_II.KAPI.10.BHZ_spectrum.png'>
        </td>
    </tr>
</table>

<p style="text-align: justify;">
Based on the visualization of the FFT amplitude spectrum on a linear scale, differences in spectral characteristics can be observed between the Before P Arrival and After P Arrival segments. In the Before P Arrival segment, the spectral amplitudes tend to be lower and distributed across several frequency components, with relatively noticeable spectral peaks within the frequency range of approximately 0.1–0.5 Hz. Meanwhile, in the After P Arrival segment, the spectral amplitudes increase significantly, showing a greater concentration of amplitude at low frequencies, particularly around 0.05–0.1 Hz. This condition indicates that following the arrival of the P-wave, the recorded signal exhibits different spectral characteristics compared to the preceding segment, marked by an increase in spectral amplitude and a shift in the dominant frequency components toward lower frequencies.
</p>

<div align='center'>
    <img src='assets/plots/dominant_frequency_comparison.png'>
</div>

<p style="text-align: justify;">
Based on the dominant frequency comparison across the six traces, all recordings show a decrease in dominant frequency following the arrival of the P-wave. In the Before P Arrival segment, the dominant frequencies range from 0.1333 to 0.4167 Hz, whereas in the After P Arrival segment, they decrease to a range of 0.0650–0.0967 Hz. The highest dominant frequency before the P-wave arrival is observed in trace II.KAPI.00.BH1, at 0.4167 Hz. Meanwhile, after the P-wave arrival, the highest dominant frequency is found in trace II.KAPI.10.BH1, at 0.0967 Hz. This decrease indicates a shift in the spectral distribution toward lower frequencies following the arrival of the P-wave. Therefore, the signal characteristics in the After P Arrival segment tend to exhibit lower dominant frequency components compared to the preceding segment.
</p>

<p style="text-align: justify;">
Futhermore, based on the FFT parameter calculations, changes in the spectral characteristics of the signal can be observed between the two observation segments. The decrease in spectral centroid values from 0.6187–2.0133 Hz to 0.0977–0.1024 Hz indicates that the center of the spectral amplitude distribution shifts toward lower frequencies. Furthermore, the decrease in bandwidth values from 1.3416–3.5671 Hz to 0.0767–0.0992 Hz indicates that the spectral distribution in the After P Arrival segment tends to be more concentrated within a narrower frequency range. On the other hand, the peak spectral amplitude increases substantially after the arrival of the P-wave. This indicates a difference in spectral amplitude levels between the two observation conditions. However, the comparison of peak amplitudes must take into account differences in segment duration, sample count, and FFT normalization to avoid misleading interpretations.
</p>

<p style="text-align: justify;">
Overall, the frequency-domain analysis using FFT reveals changes in the spectral characteristics between the Before P Arrival and After P Arrival segments. Following the P-wave arrival, the dominant frequency decreases from the range of 0.1333–0.4167 Hz to 0.0650–0.0967 Hz, indicating a shift in the spectral distribution toward lower frequencies. The decreases in spectral centroid and bandwidth further suggest that the spectral amplitude components in the After P Arrival segment tend to be more concentrated within a narrower, lower-frequency range. Meanwhile, the increase in peak spectral amplitude indicates a difference in spectral amplitude levels between the two segments, although this comparison must account for differences in segment duration and sample count. Therefore, the arrival of the P-wave is associated with changes in the recorded seismic signal's spectral characteristics, particularly in the distribution of dominant frequencies and the concentration of spectral energy.
</p>

#### 2.2 Power Spectral Density Analysis

<p style="text-align: justify;">
Power Spectral Density (PSD) analysis is performed to examine the distribution of seismic signal power across frequencies.
</p>

<table>
    <tr>
        <td align='center'>
            <b>PSD Plot II.KAPI.00 Segments</b>
            <img src='assets/plots/psd_II.KAPI.00.BH1.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/psd_II.KAPI.00.BH2.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/psd_II.KAPI.00.BHZ.png'>
        </td>
    </tr>
</table>

<table>
    <tr>
        <td align='center'>
            <b>PSD Plot II.KAPI.10 Segments</b>
            <img src='assets/plots/psd_II.KAPI.10.BH1.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/psd_II.KAPI.10.BH1.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/psd_II.KAPI.10.BHZ.png'>
        </td>
    </tr>
</table>

<p style="text-align: justify;">
Based on the PSD visualization, the After P Arrival segment exhibits higher spectral power than the Before P Arrival segment across most of the frequency range. This indicates a substantial increase in spectral power after the estimated P-wave arrival. Furthermore, the PSD distribution in the After P Arrival segment is more concentrated at lower frequencies, whereas the Before P Arrival segment shows a relatively broader frequency distribution. These differences indicate a change in the frequency-domain characteristics of the seismic signal between the two segments
</p>

<div align='center'>
    <img src='assets/plots/power_distribution_comparison.png'>
</div>

<p style="text-align: justify;">
Based on the PSD distribution visualization, the Before P Arrival segment shows a relatively broader distribution of spectral power across the four frequency bands. The 0.05–0.5 Hz band contributes approximately 47.36–72.67%, followed by 0.5–2 Hz at 20.94–32.75%, 2–5 Hz at 2.87–7.63%, and 5–20 Hz at 2.56–16.29%. In contrast, the After P Arrival segment is strongly dominated by the 0.05–0.5 Hz band, which accounts for approximately 77.95–79.33% of the total spectral power. The contributions from higher frequency bands decrease substantially, reaching only 0.0002–0.0015% in the 5–20 Hz range. This indicates that spectral power in the After P Arrival segment is more concentrated in the low-frequency range.
</p>

<p style="text-align: justify;">
The PSD characteristic measurements further support these observations. The dominant frequency in the Before P Arrival segment ranges from 0.15 to 0.40 Hz, while all traces in the After P Arrival segment have a dominant frequency of 0.10 Hz. The spectral centroid decreases from 0.6544–2.2239 Hz to 0.0957–0.1017 Hz, while the bandwidth decreases from 1.4767–3.7858 Hz to 0.0790–0.1004 Hz. These reductions indicate that the spectral power distribution becomes narrower and more concentrated at lower frequencies. Additionally, the PSD peak increases from 47.1697–50.4108 dB to 136.5262–139.1108 dB, indicating a substantial difference in spectral power between the two segments.
</p>

<p style="text-align: justify;">
Overall, the PSD analysis reveals clear differences in the frequency-domain characteristics between the Before P Arrival and After P Arrival segments. The After P Arrival segment exhibits higher spectral power, a lower dominant frequency, and a narrower spectral distribution, with most of its power concentrated within the 0.05–0.5 Hz frequency band. These findings provide a basis for selecting the 0.05–0.5 Hz bandpass filter range for further analysis. However, since the After P Arrival segment covers the entire recording period following the estimated P-wave arrival, its characteristics may also be influenced by S-waves, surface waves, coda waves, and noise. Therefore, the observed changes cannot be attributed exclusively to the P-wave.
</p>

---

### 3. Bandpass Filtering

<p style="text-align: justify;">
Based on the noise and signal identification results, the RMS values in the Before-P segment ranged from 145.0899 to 195.9228 counts, while those in the After-P segment ranged from 2.31 × 10⁶ to 2.95 × 10⁶ counts. The spectral power distribution analysis showed that the 0.05–0.5 Hz frequency band dominated both segments, accounting for 47.3592–72.6700% in Before-P and 77.9456–79.3324% in After-P. Furthermore, the spectral power contribution in the 0.5–2 Hz range for the After-P segment was only 0.4669–0.7785%. Based on the cumulative energy analysis, the frequency range containing 95% of the total energy was 0.1417–0.1467 Hz, while the range containing 99.9% of the energy was 0.9433–1.4700 Hz. These results indicate that most of the signal energy is concentrated at low frequencies, particularly within the 0.05–0.5 Hz range.
</p>

<div align='center'>
    <img src='assets/plots/snr_and_cumulative_energy.png'>
</div>

<p style="text-align: justify;">
Based on the interpretation of the frequency-dependent SNR and cumulative energy graph, the cumulative energy curve shows an increasing percentage of energy as frequency increases, eventually approaching 100%. Meanwhile, the SNR(f) curve illustrates the ratio of spectral power between the After-P and Before-P segments at each frequency. A positive SNR(f) value indicates that the spectral power in After-P is greater than that in Before-P, whereas a negative value indicates the opposite condition. The vertical lines at 0.05 Hz and 0.5 Hz indicate the frequency boundaries considered for the filtering process. Based on the dominance of spectral power in the After-P segment, which accounts for 77.95–79.33%, and the position of the frequency range containing 95% of the cumulative energy, centered around 0.14 Hz, the 0.05–0.5 Hz range was selected as the primary passband for the filtering process.
</p>

<p style="text-align: justify;">
Bandpass filtering was applied to six seismic records using a frequency range of 0.05–0.5 Hz. The filtering process employed a fourth-order Butterworth Bandpass Filter with a zero-phase filtering approach to preserve the phase characteristics of the signals. Filtering was performed on the records that had undergone preprocessing. This process produced six filtered seismic records. The records before filtering were retained as comparison data (No-Filter), while the filtered records were stored as the processed data (Bandpass Filter). Both datasets were subsequently used for further analysis.
</p>

---

### 4. Filtering Evaluation

#### 4.1 Comparison of FFT Amplitude Spectra Before and After

<div align='center'>
    <img src='assets/plots/fft_before_after_bandpass.png'>
</div>

<p style="text-align: justify;">
Based on the visualization comparing the FFT amplitude spectra across all six traces at station II.KAPI, differences can be observed in the frequency amplitude distribution before and after the application of bandpass filtering. The Before Filtering spectrum (blue line) represents the signal's frequency components prior to filtering, while the After Filtering spectrum (red line) illustrates the changes in amplitude after applying a filter with a passband frequency range of 0.05–0.5 Hz. In the spectrum after filtering, frequency components outside this range are attenuated, while components within the passband are preserved. The logarithmic scale on the Y-axis is used to highlight amplitude differences across various magnitudes. Therefore, this visualization demonstrates that bandpass filtering restricts the signal's frequency content to the specified range, thereby attenuating frequency components outside the passband.
</p>

#### 4.2 Signal-to-Noise Ratio (SNR)

<p style="text-align: justify;">
Based on the SNR results, the application of bandpass filtering successfully increased the SNR values across all traces at station II.KAPI. The SNR values before filtering ranged from 83.45 to 84.73 dB, increasing to 84.84–86.54 dB after filtering. The SNR improvement ranged from 1.07 to 2.55 dB, with an average increase of 1.59 dB. These results indicate that bandpass filtering with a cutoff frequency range of 0.05–0.5 Hz reduced noise power more significantly than signal power, thereby improving signal quality in terms of the signal-to-noise power ratio.
</p>

<div align='center'>
    <img src='assets/plots/snr_comparison.png'>
</div>

<p style="text-align: justify;">
Furthermore, the SNR comparison graph shows that the SNR values after filtering (red line) are higher than those before filtering (blue line) across all traces. The SNR improvement graph also indicates that trace II.KAPI.10.BH2 experienced the highest increase, at approximately 2.55 dB, while II.KAPI.00.BH1 showed the lowest increase, at approximately 1.07 dB. Although the magnitude of improvement varies and is relatively small across the traces, all traces exhibit positive SNR improvements. These findings further support the results presented in the table, demonstrating that the application of bandpass filtering within the 0.05–0.5 Hz frequency range improves the signal-to-noise ratio across all six analyzed traces.
</p>

#### 4.3 Power Spectral Density (PSD)

<div align='center'>
    <img src='assets/plots/psd_before_after_bandpass.png'>
</div>

<p style="text-align: justify;">
Based on the PSD comparison graph, all six traces exhibit relatively similar spectral patterns before and after the application of bandpass filtering. Within the frequency range of approximately 0.05–0.5 Hz, the post-filtering curves (red) generally follow the pre-filtering curves (blue), indicating that the frequency components within this range are relatively well preserved. Meanwhile, at frequencies above 0.5 Hz, the PSD values after filtering show a more substantial reduction compared to those before filtering.
</p>

<div align='center'>
    <img src='assets/plots/psd_retention_reduction.png'>
</div>

<p style="text-align: justify;">
Furthermore, based on the power retention and reduction graph, the power retention within the in-band frequency range (0.05–0.5 Hz) was found to be approximately 88–94% across all traces. This indicates that most of the signal power within the desired frequency range was preserved after the application of bandpass filtering. Meanwhile, power at high frequencies (above 0.5 Hz) was reduced by approximately 13.6–15 dB across all traces. Therefore, bandpass filtering was able to preserve most of the power within the desired frequency range while attenuating high-frequency components, indicating that the filtering process operated in accordance with the specified frequency range.
</p>

<p style="text-align: justify;">
Based on the overall PSD analysis, the dominant frequency across all traces remained approximately 0.1 Hz, both before and after filtering, while the spectral centroid exhibited only minor changes. The application of bandpass filtering narrowed the bandwidth from 0.0790–0.1003 Hz to 0.0434–0.0480 Hz, indicating that the frequency energy distribution became more concentrated. Furthermore, power within the in-band frequency range (0.05–0.5 Hz) was successfully preserved at 88.44–93.66%, while power at frequencies above 0.5 Hz was reduced by approximately 13.56–15.00 dB. The spectral SNR also increased across all traces, from 5.49–5.84 dB to 6.36–6.84 dB. These results indicate that bandpass filtering was able to preserve the dominant frequency characteristics while attenuating frequency components outside the specified range.
</p>

#### 4.4 Comparison of Time-Domain Waveforms and Signal Correlations Before and After Filtering

<table>
    <tr>
        <td align='center'>
            <b>Waveform Comparison II.KAPI.00 Segments</b>
            <img src='assets/plots/waveform_comparison_II.KAPI.00.BH1.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/waveform_comparison_II.KAPI.00.BH2.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/waveform_comparison_II.KAPI.00.BHZ.png'>
        </td>
    </tr>
</table>

<table>
    <tr>
        <td align='center'>
            <b>Waveform Comparison II.KAPI.10 Segments</b>
            <img src='assets/plots/waveform_comparison_II.KAPI.10.BH1.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/waveform_comparison_II.KAPI.10.BH2.png'>
        </td>
    </tr>
    <tr>
        <td align='center'>
            <img src='assets/plots/waveform_comparison_II.KAPI.10.BHZ.png'>
        </td>
    </tr>
</table>

<p style="text-align: justify;">
The graph illustrates the comparison between the signals before and after the application of bandpass filtering, as well as the correlation between the two signals. Based on the visualization of trace II.KAPI.00.BH1, the signals before and after filtering exhibit relatively similar oscillation patterns across all six traces. This observation is supported by correlation values ranging from 0.9281 to 0.9567, indicating a strong positive relationship between the two signals and suggesting that the main waveform characteristics were relatively well preserved after filtering.
</p>

<p style="text-align: justify;">
However, the pre-P zoom visualization (0–50 seconds) reveals considerable differences in amplitude and waveform patterns between the signals before and after filtering, particularly toward the end of the observation interval. These differences should be considered carefully, as they may indicate transient effects or edge effects caused by the filtering process at the beginning of the recording. Therefore, the pre-P zoom results cannot yet be used as direct evidence that noise has been optimally attenuated.
</p>

---

## 📝 Conclusion

<p style="text-align: justify;">
The analysis of six seismic recordings from station II.KAPI shows that the Ende earthquake signals exhibit distinct characteristics in the time and frequency domains. In the time domain, the signals show amplitude variations throughout the observation period, while in the frequency domain, spectral power is predominantly concentrated at low frequencies. PSD analysis indicates that the dominant frequency in the post-P-wave segment is 0.10 Hz.
</p>

<p style="text-align: justify;">
The comparison between the pre- and post-P-wave segments reveals significant differences in amplitude and frequency distribution. The post-P-wave segment has a substantially higher RMS value (2,308,534–2,952,973 counts) than the pre-P-wave segment (145.09–195.92 counts). In the frequency domain, the dominant frequency shifts toward lower frequencies, accompanied by increased spectral power, a lower spectral centroid, and narrower bandwidth. These differences indicate distinct signal characteristics between the two observation intervals. However, the post-P-wave segment may also contain S-waves, surface waves, coda phases, and noise.
</p>

<p style="text-align: justify;">
Furthermore, applying a bandpass filter with a frequency range of 0.05–0.5 Hz demonstrates positive performance in reducing frequency components outside the selected range while preserving the signal's main characteristics. This is indicated by an average SNR improvement of 1.59 dB across all traces, in-band power retention of 88.44–93.66%, and power reduction above 0.5 Hz of 13.56–15.00 dB. Spectral SNR also increases across all traces, while waveform correlation before and after filtering ranges from 0.9281 to 0.9567. Overall, bandpass filtering improves the signal-to-noise ratio while preserving most of the signal power and characteristics within the desired frequency range.
</p>
