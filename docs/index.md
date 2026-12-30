# From sound to text

Follow five seconds of Hindi and English speech from the microphone to a transcript. Read the chapters in order or use search to revisit a term. Each chapter ends with a recall question.

[Start with sound](01-waveform.md){ .md-button .md-button--primary } [Offline notebook](speech-fundamentals.html){ .md-button }

## Two-minute revision



16 kHz → 62.5 μs per sample → 80,000 mono values in 5 s. Filter before downsampling. Nyquist limit = fₛ/2.

25 ms frame = 400 samples. Hop = 160. Overlap = 240. Without padding, 498 frames. A 512-point real FFT gives 257 bins spaced 31.25 Hz apart.

Power → 80 Mel bands → log → Conformer → CTC or RNN-T. Measure word errors, critical entities, latency and cost separately.

## The Waveform
- [01 · What does a microphone measure?](01-waveform.md)
- [02 · From five seconds to 80,000 values](02-sampling.md)
- [03 · Why speech often uses 16 kHz](03-nyquist.md)
- [04 · Why the factor of two?](04-aliasing.md)

## Features
- [05 · Frames, hops and overlap](05-framing.md)
- [06 · Why use a 512-point FFT?](06-fft.md)
- [07 · Spectrograms, log-Mel and MFCCs](07-mel.md)
- [08 · Reproduce the feature shapes](08-python.md)

## Recognition
- [09 · How a Conformer reads speech](09-conformer.md)
- [10 · Two ways to turn vectors into text](10-ctc-rnnt.md)

## Application
- [11 · What Su-śrotā teaches us](11-adaptation.md)
- [12 · From recognition to a voice agent](12-cost.md)
