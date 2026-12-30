# Why speech often uses 16 kHz

For ordinary baseband sampling, a signal confined below fₛ/2 can be recovered in principle from uniformly spaced samples. The boundary fₛ/2 is the **Nyquist frequency**. Allow a margin for the filter that removes high frequencies before sampling.

$$f_s > 2f_{\max}$$

| Rate | Nyquist | Typical use |
| --- | --- | --- |
| 8 kHz | 4 kHz | Narrowband calls, roughly 300–3,400 Hz |
| 16 kHz | 8 kHz | Wideband speech, roughly 50–7,000 Hz |
| 48 kHz | 24 kHz | Full-band recording |

Why keep frequencies far above a speaker’s pitch? The harmonics and consonants carry clues about the words. Preserving 7 kHz requires a rate above 14 kHz. At 16 kHz the filter has room to roll off between 7 and 8 kHz.

**Phone example.** Downsampling 48 kHz to 16 kHz requires low-pass filtering before keeping every third sample. Upsampling an 8 kHz call to 16 kHz can satisfy a model’s input requirement, but the original high frequencies remain missing.

??? question "Would a 48 kHz microphone triple ASR accuracy?"
    It produces three times as many raw samples as 16 kHz. Accuracy depends on useful information, the acoustic conditions and the model’s training. Match its expected input rate.
