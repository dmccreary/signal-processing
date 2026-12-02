---
title: List of MicroSims for Signal Processing
description: Interactive microsimulations to help students learn signal processing concepts
image: sims/fft-basic/fft-basic.png
og:image: sims/fft-basic/fft-basic.png
social:
  cards: false
hide:
  - toc
---
# Signal Processing MicroSims

Interactive Micro Simulations to help students learn signal processing fundamentals.
Every MicroSim runs in your browser, uses p5.js 2.x, and has a lesson plan with activities and assessment questions.

## Signal Processing MicroSims

<div class="grid cards" markdown>

- **[2-D Convolution and Image Filtering](./image-convolution/index.md)**


    ![2-D Convolution and Image Filtering](./image-convolution/image-convolution.png)


    Slide a 3×3 or 5×5 kernel over a small grayscale image and see every multiply-add: blur, sharpen, Sobel and Laplacian kernels, padding, flipping and noise.

- **[A Convolutional Layer Is a Learned FIR Filter](./conv-layer-as-filter/index.md)**


    ![A Convolutional Layer Is a Learned FIR Filter](./conv-layer-as-filter/conv-layer-as-filter.png)


    Train a tiny 1-D convolutional network in the browser and watch its kernels become band-pass FIR filters tuned to the tones it must tell apart.

- **[Adaptive Algorithm Comparison Tool](./adaptive-algorithm-comparison-tool/index.md)**


    ![Adaptive Algorithm Comparison Tool](./adaptive-algorithm-comparison-tool/adaptive-algorithm-comparison-tool.png)


    LMS, NLMS and RLS identify the same unknown FIR plant from the same noisy data. Compare convergence speed, steady-state error, stability and tracking.

- **[Adaptive Noise and Echo Cancellation](./adaptive-noise-cancellation/index.md)**


    ![Adaptive Noise and Echo Cancellation](./adaptive-noise-cancellation/adaptive-noise-cancellation.png)


    One NLMS adaptive filter, three jobs - noise cancellation with a reference input, acoustic echo cancellation with double-talk, and channel equalization.

- **[Analog Modulation](./analog-mod/index.md)**


    ![Analog Modulation](./analog-mod/analog-mod.png)


    Compare amplitude modulation (AM) and frequency modulation (FM) of a sine carrier by a sine message, in time and as a line spectrum with its bandwidth.

- **[Basic FFT MicroSim](./fft-basic/index.md)**


    ![Basic FFT MicroSim](./fft-basic/fft-basic.png)


    A sine-wave generator with its live FFT - the waveform in the time domain on top and its magnitude spectrum below, with frequency and amplitude sliders.

- **[Bass and Treble Amplifier Controls](./base-and-treble/index.md)**


    ![Bass and Treble Amplifier Controls](./base-and-treble/base-and-treble.png)


    Frequency response of an amplifier's bass and treble controls, drawn as gain in dB against log frequency, with two sliders and a mouse probe that reads the gain.

- **[Bilinear Transform and Frequency Warping](./bilinear-transform/index.md)**


    ![Bilinear Transform and Frequency Warping](./bilinear-transform/bilinear-transform.png)


    Compare the bilinear transform and impulse invariance - frequency warping, prewarping, aliasing near Nyquist and how s-plane poles map into the z-plane.

- **[Citation Graph for FFT on Microcontrollers](./citation-graph/index.md)**


    ![Citation Graph for FFT on Microcontrollers](./citation-graph/citation-graph.png)


    Explore a 15-paper citation graph of FFT research on microcontrollers. Filter by research area and citation count, then compare three layouts.

- **[Complex Plane](./complex-plane/index.md)**


    ![Complex Plane](./complex-plane/complex-plane.png)


    Interactive visualization of complex numbers in the complex plane, showing both rectangular (a + bi) and polar (r angle theta) forms with geometric representations.

- **[Compressed Sensing](./compressed-sensing/index.md)**


    ![Compressed Sensing](./compressed-sensing/compressed-sensing.png)


    Recover a sparse spectrum of k tones from m random time samples with orthogonal matching pursuit, and compare it with the minimum-energy solution and uniform sampling.

- **[Convolution](./convolution/index.md)**


    ![Convolution](./convolution/convolution.png)


    A blue square slides across a red triangle while a purple gauge shows the area of overlap, the introductory picture of convolution.

- **[Convolution Theorem and Circular Convolution](./convolution-theorem/index.md)**


    ![Convolution Theorem and Circular Convolution](./convolution-theorem/convolution-theorem.png)


    Compare linear convolution with L-point circular convolution computed as IDFT(DFT(x)·DFT(h)), and watch the tail wrap around when L < N + M − 1.

- **[Convolution Visualizer](./convolution-visualizer/index.md)**


    ![Convolution Visualizer](./convolution-visualizer/convolution-visualizer.png)


    Step through the flip-and-slide picture of convolution. The impulse response is time-reversed, shifted, multiplied by the input, and the area under the product builds the output y(t).

- **[Correlation and Matched Filtering](./correlation-and-matched-filtering/index.md)**


    ![Correlation and Matched Filtering](./correlation-and-matched-filtering/correlation-and-matched-filtering.png)


    Find copies of a known template hidden in noise by cross-correlating the received signal with the template, and compare the matched filter with a simple moving average.

- **[DCT Basis Explorer](./dct-basis-explorer/index.md)**


    ![DCT Basis Explorer](./dct-basis-explorer/dct-basis-explorer.png)


    Explore the 8-point DCT-II basis functions and the 64 basis images of the 8x8 DCT, and see why energy compaction makes the DCT the core of JPEG.

- **[DFT Explorer](./dft-explorer/index.md)**


    ![DFT Explorer](./dft-explorer/dft-explorer.png)


    Build each DFT value X[k] by multiplying x[n] by a rotating phasor and adding the products head to tail, then rebuild x[n] from the bins you keep.

- **[Euler's Formula Explorer](./euler-formula-explorer/index.md)**


    ![Euler's Formula Explorer](./euler-formula-explorer/euler-formula-explorer.png)


    Watch the point e^(iθ) travel around the unit circle while its real and imaginary parts trace the cosine and sine waves, with live numeric read-outs.

- **[Even and Odd Signal Decomposition](./even-and-odd-signal-decomposition/index.md)**


    ![Even and Odd Signal Decomposition](./even-and-odd-signal-decomposition/even-and-odd-signal-decomposition.png)


    Decompose a preset or hand-drawn signal x(t) into its even part and odd part, read the worked calculation at a probe time, and verify that the two parts sum back to x(t).

- **[FFT Butterfly](./fft-butterfly/index.md)**


    ![FFT Butterfly](./fft-butterfly/fft-butterfly.png)


    Step through the input reordering of a radix-2 FFT, splitting every group into even and odd samples until they sit in bit-reversed order.

- **[FFT Live Audio from Microphone](./fft-live-audio/index.md)**


    ![FFT Live Audio from Microphone](./fft-live-audio/fft-live-audio.png)


    A live spectrum analyzer for your microphone with adjustable smoothness and FFT size, showing bin width, window length and the strongest peak.

- **[FFT of Sound File](./fft-sound-file/index.md)**


    ![FFT of Sound File](./fft-sound-file/fft-sound-file.png)


    A music player with a track list that shows the waveform and the FFT frequency spectrum of the song you are listening to.

- **[FFT Size MicroSim](./fft-size/index.md)**


    ![FFT Size MicroSim](./fft-size/fft-size.png)


    A sine wave analysed with FFT sizes from 512 to 8192 bins. Larger FFTs give narrower bins and peaks but need a longer analysis window.

- **[FFT Spectrum Analyzer](./fft-spectrum-analyzer/index.md)**


    ![FFT Spectrum Analyzer](./fft-spectrum-analyzer/fft-spectrum-analyzer.png)


    Analyze test signals or the microphone with a radix-2 FFT, choosing FFT size, window and a magnitude, dB or phase display, with peak markers and a spectrogram.

- **[FFT Waveform Types](./fft-waveform-types/index.md)**


    ![FFT Waveform Types](./fft-waveform-types/fft-waveform-types.png)


    Compare the harmonic spectra of sine, square, triangle and sawtooth waves - which harmonics each shape contains and how fast they decay.

- **[FFT with Multiple Frequency Components](./fft-3-osc/index.md)**


    ![FFT with Multiple Frequency Components](./fft-3-osc/fft-3-osc.png)


    Three sine-wave oscillators are added together - the combined waveform in the time domain and its FFT spectrum with one labelled peak per component.

- **[FFT with Two Oscillators](./fft-2-osc/index.md)**


    ![FFT with Two Oscillators](./fft-2-osc/fft-2-osc.png)


    A sine and a cosine oscillator are added and played; see their sum in the time domain and one FFT peak per oscillator in the magnitude spectrum.

- **[Filter Bank and Polyphase Explorer](./filter-bank-explorer/index.md)**


    ![Filter Bank and Polyphase Explorer](./filter-bank-explorer/filter-bank-explorer.png)


    Split a signal into M subbands with a cosine-modulated filter bank, measure the reconstruction error, and see why polyphase decimation is M times cheaper.

- **[FIR Filter Design Comparison Tool](./fir-filter-design-comparison-tool/index.md)**


    ![FIR Filter Design Comparison Tool](./fir-filter-design-comparison-tool/fir-filter-design-comparison-tool.png)


    Compare two linear-phase FIR designs (window method, frequency sampling or Parks-McClellan) for the same specification, with measured ripple, attenuation and transition width.

- **[FIR vs IIR Filters](./fir-vs-iir/index.md)**


    ![FIR vs IIR Filters](./fir-vs-iir/fir-vs-iir.png)


    Compare an FIR windowed-sinc and an IIR Butterworth low-pass with the same cutoff - response, phase, delay, cost and stability under coefficient rounding.

- **[Fourier Series Explorer](./fourier-series-explorer/index.md)**


    ![Fourier Series Explorer](./fourier-series-explorer/fourier-series-explorer.png)


    Build square, triangle, sawtooth, pulse and hand-drawn waveforms from their first N harmonics; read each harmonic's amplitude, phase and the Gibbs overshoot.

- **[Fourier Transform Pairs](./fourier-transform-pairs/index.md)**


    ![Fourier Transform Pairs](./fourier-transform-pairs/fourier-transform-pairs.png)


    Explore five classic Fourier transform pairs and the time-scaling and time-shift properties, with each analytic X(f) checked against an FFT estimate.

- **[Frequency Detection](./frequency-detection/index.md)**


    ![Frequency Detection](./frequency-detection/frequency-detection.png)


    A winding machine wraps a sine wave around a spinning circle; the center of mass of the wound curve reveals the signal frequency, as the Fourier transform does.

- **[Huffman Coding](./huffman-coding/index.md)**


    ![Huffman Coding](./huffman-coding/huffman-coding.png)


    Build a Huffman tree one merge at a time, read off the prefix-free code, and compare the average code length L with the entropy H and a fixed-length code.

- **[IIR Prototype Comparison](./iir-prototype-comparison/index.md)**


    ![IIR Prototype Comparison](./iir-prototype-comparison/iir-prototype-comparison.png)


    Compare Butterworth, Chebyshev I and II, elliptic and Bessel low-pass prototypes at the same order - magnitude, phase, group delay, step response and poles.

- **[Impulse and Frequency Response Analyzer](./impulse-and-frequency-response-analyzer/index.md)**


    ![Impulse and Frequency Response Analyzer](./impulse-and-frequency-response-analyzer/impulse-and-frequency-response-analyzer.png)


    See the impulse response, step response, magnitude response and phase response of five LTI systems side by side, with linked cursors and sliders for cutoff frequency, filter order and damping ratio.

- **[Interactive Filter Design and Analysis Tool](./interactive-filter-design-and-analysis-tool/index.md)**


    ![Interactive Filter Design and Analysis Tool](./interactive-filter-design-and-analysis-tool/interactive-filter-design-and-analysis-tool.png)


    Design low-pass, high-pass, band-pass, band-stop, notch, comb and all-pass filters as IIR or FIR and see their responses, poles, stability and effect on three tones.

- **[Interactive Pole-Zero Analysis Tool](./interactive-pole-zero-analysis-tool/index.md)**


    ![Interactive Pole-Zero Analysis Tool](./interactive-pole-zero-analysis-tool/interactive-pole-zero-analysis-tool.png)


    Place poles and zeros on the z-plane and watch the magnitude response, phase response, impulse response, step response and stability verdict of the discrete-time system update.

- **[Interactive Spectrogram Parameter Explorer](./interactive-spectrogram-parameter-explorer/index.md)**


    ![Interactive Spectrogram Parameter Explorer](./interactive-spectrogram-parameter-explorer/interactive-spectrogram-parameter-explorer.png)


    Compare two spectrograms of one signal or your microphone, each with its own window length, overlap, window, zero padding, dB floor and color map.

- **[Interactive STFT Spectrogram Analyzer](./interactive-stft-spectrogram-analyzer/index.md)**


    ![Interactive STFT Spectrogram Analyzer](./interactive-stft-spectrogram-analyzer/interactive-stft-spectrogram-analyzer.png)


    Compare short- and long-window STFT spectrograms of one test signal and use cursors to see what each window can and cannot separate in time and frequency.

- **[Microphone Frequency Visualization with FFT](./fft-mic/index.md)**


    ![Microphone Frequency Visualization with FFT](./fft-mic/fft-mic.png)


    A real-time spectrum analyzer for your microphone. An FFT turns live sound into colored frequency bars with a decibel scale and a peak-frequency read-out.

- **[Multirate Sample Rate Converter](./multirate-sample-rate-converter/index.md)**


    ![Multirate Sample Rate Converter](./multirate-sample-rate-converter/multirate-sample-rate-converter.png)


    Change a signal's sample rate by L/M and watch zero insertion create images, downsampling fold aliases, and the low-pass filter remove both.

- **[Möbius Transform](./mobius-transform/index.md)**


    ![Möbius Transform](./mobius-transform/mobius-transform.png)


    Drag the coefficients of w = (Az + B)/(Cz + D), draw in the z-plane and watch lines and circles map, including the bilinear transform used for IIR filters.

- **[Noise Analysis and Reduction Tool](./noise-analysis-and-reduction-tool/index.md)**


    ![Noise Analysis and Reduction Tool](./noise-analysis-and-reduction-tool/noise-analysis-and-reduction-tool.png)


    Generate white, pink, brown, band-limited and impulsive noise, measure its histogram, autocorrelation and Welch PSD, and see SNR improve with averaging and filtering.

- **[Nyquist-Shannon Sampling](./nyquist-shannon-sampling/index.md)**


    ![Nyquist-Shannon Sampling](./nyquist-shannon-sampling/nyquist-shannon-sampling.png)


    Sample a 5 Hz sine wave at 1 to 50 Hz and compare ideal sinc and straight-line reconstructions to see the Nyquist rate and aliasing at work.

- **[Phase Spectrum - What the Magnitude Hides](./phase-spectrum/index.md)**


    ![Phase Spectrum - What the Magnitude Hides](./phase-spectrum/phase-spectrum.png)


    Same magnitude spectrum, different phases, different waveforms. Explore harmonic phases, the linear phase of a time shift, and the magnitude/phase swap experiment.

- **[Phasor Addition](./phasor-addition/index.md)**


    ![Phasor Addition](./phasor-addition/phasor-addition.png)


    Add up to three sinusoids by adding their rotating phasors head to tail, read the resultant amplitude and phase, and see beats when one frequency differs.

- **[Power Spectral Density and the Wiener-Khinchin Theorem](./psd-wiener-khinchin/index.md)**


    ![Power Spectral Density and the Wiener-Khinchin Theorem](./psd-wiener-khinchin/psd-wiener-khinchin.png)


    Estimate a PSD two ways, by averaged periodograms and by the Fourier transform of the sample autocorrelation, and compare both with the exact S(ω).

- **[Probability Distribution Explorer](./distribution-explorer/index.md)**


    ![Probability Distribution Explorer](./distribution-explorer/distribution-explorer.png)


    Sample uniform, Gaussian, exponential, binomial and Poisson distributions, compare sample and true mean and variance, and watch the central limit theorem.

- **[Quantization and Noise Shaping](./quantization-and-noise-shaping/index.md)**


    ![Quantization and Noise Shaping](./quantization-and-noise-shaping/quantization-and-noise-shaping.png)


    Quantize a full-scale waveform with 1 to 16 bits, see the quantization error and its spectrum, and measure how oversampling and noise shaping raise the SQNR in the signal band.

- **[RC Low-Pass Filter Bode Plot](./rc-lowpass-filter/index.md)**


    ![RC Low-Pass Filter Bode Plot](./rc-lowpass-filter/rc-lowpass-filter.png)


    Set R and C of an RC low-pass filter and watch its Bode plot, with the corner frequency fc = 1/(2πRC), the -3 dB and -45° points, and the -20 dB/decade roll-off.

- **[Real-Time Processing Simulator](./real-time-processing-simulator/index.md)**


    ![Real-Time Processing Simulator](./real-time-processing-simulator/real-time-processing-simulator.png)


    Explore block size, latency, processor load and deadlines in a double-buffered real-time FIR filter running on an MCU, Cortex-M4, DSP or FPGA.

- **[s-Plane Explorer](./s-plane-explorer/index.md)**


    ![s-Plane Explorer](./s-plane-explorer/s-plane-explorer.png)


    Drag poles and zeros in the s-plane and watch the frequency response along the jω axis, the step response, the ROC, stability, and the z = e^(sT) map.

- **[Sampling Theorem Explorer](./sampling-theorem-explorer/index.md)**


    ![Sampling Theorem Explorer](./sampling-theorem-explorer/sampling-theorem-explorer.png)


    Sample a sine wave at an adjustable rate, rebuild it from its samples, and see why a tone above the Nyquist frequency folds to a lower alias frequency.

- **[Signal Operations - Shift, Scale and Reverse](./signal-operations/index.md)**


    ![Signal Operations - Shift, Scale and Reverse](./signal-operations/signal-operations.png)


    Transform elementary signals by time shifting, time scaling and time reversal, and track which points of x(t) map to which points of y(t).

- **[Signal Processing Timeline](./timeline-viewer/index.md)**


    ![Signal Processing Timeline](./timeline-viewer/timeline-viewer.png)


    Pan and zoom a timeline of 50 milestones in the history of electronic signal processing, from the telegraph in 1837 to cloud-based processing in 2022.

- **[Signal Type Explorer](./signal-type-explorer/index.md)**


    ![Signal Type Explorer](./signal-type-explorer/signal-type-explorer.png)


    Compare continuous-time and discrete-time views of four basic signals and see how amplitude, frequency, phase, shift and scale affect energy, power and RMS.

- **[Sine Wave](./sine-wave/index.md)**


    ![Sine Wave](./sine-wave/sine-wave.png)


    Plot y(t) = A sin(2πt/T + φ) and use three sliders to see how amplitude, period and phase change a sine wave, with frequency and time-shift read-outs.

- **[Sound Reverb Effect](./reverb/index.md)**


    ![Sound Reverb Effect](./reverb/reverb.png)


    Play a music clip through a convolution reverb, set the decay time and the dry/wet mix, and watch the reverb tail fade after the source stops.

- **[Spectral Leakage and Windowing](./spectral-leakage-and-windowing/index.md)**


    ![Spectral Leakage and Windowing](./spectral-leakage-and-windowing/spectral-leakage-and-windowing.png)


    Move a tone between DFT bin centres to see spectral leakage, then compare how rectangular, Hamming, Hanning, Blackman and Kaiser windows trade main-lobe width against side-lobe level.

- **[Synth Timeline](./synth-timeline/index.md)**


    ![Synth Timeline](./synth-timeline/synth-timeline.png)


    A scrollable timeline of ten landmark synthesizers, from the 1920 Theremin to the 1987 Roland D-50, in three color-coded categories.

- **[System Interconnections - Series, Parallel, Feedback](./system-interconnections/index.md)**


    ![System Interconnections - Series, Parallel, Feedback](./system-interconnections/system-interconnections.png)


    Connect gain, low-pass and delay blocks in series, parallel, negative feedback or feedforward and see the overall H(z), its poles, stability and responses.

- **[System Property Explorer](./system-property-explorer/index.md)**


    ![System Property Explorer](./system-property-explorer/system-property-explorer.png)


    Run linearity, time-invariance, causality and BIBO stability tests on eight example systems and see which properties each system has, and why.

- **[Time-Frequency Analysis Explorer](./time-frequency-analysis-explorer/index.md)**


    ![Time-Frequency Analysis Explorer](./time-frequency-analysis-explorer/time-frequency-analysis-explorer.png)


    Compute spectrograms of a chirp, an FSK signal and a note sequence, and vary the STFT window length, overlap and type to see the time-frequency trade-off.

- **[Tone Generator MicroSim](./tone-gen/index.md)**


    ![Tone Generator MicroSim](./tone-gen/tone-gen.png)


    A sine-wave tone generator with a live FFT spectrum - hear the tone, set its frequency and amplitude, and watch its single spectral peak move.

- **[Wavelet Explorer - CWT Scalogram and Haar DWT](./wavelet-explorer/index.md)**


    ![Wavelet Explorer - CWT Scalogram and Haar DWT](./wavelet-explorer/wavelet-explorer.png)


    Compare a continuous wavelet transform scalogram (Morlet, Mexican hat, Haar) with a multilevel Haar DWT, and denoise a signal by hard thresholding.

</div>

## About This Book

MicroSims that explain how this intelligent textbook is designed and built.

<div class="grid cards" markdown>

- **[Bloom's Taxonomy](./blooms-taxonomy/index.md)**


    ![Bloom's Taxonomy](./blooms-taxonomy/blooms-taxonomy.png)


    Interactive stepped pyramid of the six levels of Bloom's taxonomy, Remember to Create. Hover over or tap a level to read its description.

- **[Book Build Workflow](./book-gen-workflow/index.md)**


    ![Book Build Workflow](./book-gen-workflow/book-gen-workflow.png)


    Interactive workflow diagram showing how a course description becomes a learning graph that feeds book-level outputs and chapter-level content.

- **[Five Levels of Intelligent Textbooks](./book-levels/index.md)**


    ![Five Levels of Intelligent Textbooks](./book-levels/book-levels.png)


    Hover over, tap or press 1 to 5 on a stair-step diagram to compare the five levels of intelligent textbooks, from static (Level 1) to autonomous AI (Level 5).

- **[Learning Graph Viewer](./graph-viewer/index.md)**


    ![Learning Graph Viewer](./graph-viewer/graph-viewer.png)


    Explore the 200-concept learning graph of this course. Filter concepts by taxonomy category, search by name and read live node, edge and orphan counts.

- **[Learning Graph Viewer V1](./graph-viewer-v1/index.md)**


    ![Learning Graph Viewer V1](./graph-viewer-v1/graph-viewer-v1.png)


    Superseded first version of the learning graph viewer, with Math Foundations nodes pinned left and Applications and AI nodes pinned right.

- **[Signal Processing Word Cloud](./wordcloud/index.md)**


    ![Signal Processing Word Cloud](./wordcloud/wordcloud.png)


    A word cloud of 51 key signal processing terms, sized by relative weight, that previews the vocabulary students meet in this book.

- **[The Accelerating Pace of AI](./ai-pace-accelerating/index.md)**


    ![The Accelerating Pace of AI](./ai-pace-accelerating/ai-pace-accelerating.png)


    A timeline of 23 AI milestones from 1956 to 2025 with a slider that bends the time axis so you can see how milestones cluster in recent years.

</div>
