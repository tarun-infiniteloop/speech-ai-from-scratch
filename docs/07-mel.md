# Spectrograms, log-Mel and MFCCs

Repeat the Fourier transform for every windowed frame. This is the **short-time Fourier transform (STFT)**. Square its magnitude to obtain a power spectrogram. Read time horizontally, frequency vertically and power as colour or brightness. In this example the underlying array stores time first.

A sustained vowel often gives horizontal harmonic bands. A brief “s” can show up as diffuse high-frequency energy. Across a whole question, slower changes in pitch and intensity reveal prosody. These are different time scales of the same signal.

1. **Mel filters** combine nearby bins using overlapping weighted bands, generally wider at high frequencies. With 80 filters, each frame goes from 257 powers to 80 band energies.
2. **Log compression** shrinks the range between strong and weak energies. Add a tiny positive floor to avoid log(0).
3. **Optional MFCCs.** Apply a discrete cosine transform across log-Mel bands within each frame. Keeping, for example, 13 low-order coefficients summarizes the broad spectral envelope. A model trained on log-Mel features expects those features directly.

!!! info "Worked example"
    80,000 samples → 498 × 400 → 498 × 257 • → 498 × 80 log-Mel → optional 498 × 13 MFCC

??? question "Which operation removes phase here?"
    Taking the magnitude of the complex STFT. Squaring that magnitude gives power. The complex STFT itself retains phase.
