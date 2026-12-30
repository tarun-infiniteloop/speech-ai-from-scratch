# Why use a 512-point FFT?

Cutting out a frame can introduce abrupt edges. A Hann window tapers its ends, reducing spectral leakage at the cost of broadening peaks. Overlap helps a sound suppressed near one edge appear nearer the middle of another frame.

The **DFT** compares a windowed frame with a grid of sinusoidal frequencies. Each complex result captures strength and phase. An **FFT** is an efficient algorithm for computing that transform.

!!! info "Worked example"
    X[k] = Σₙ x[n] w[n] exp(−i 2πkn / NFFT) • Bin frequency = k × fₛ / NFFT

Your 20 ms frame contains 320 samples. A 512-point transform appends **192 zeros**. For 25 ms, append 112 zeros. A power of two can be efficient, though other lengths work too.

* Spacing = 16,000 / 512 = **31.25 Hz**. Bin 32 represents 1,000 Hz.
* Real audio gives mirror symmetry. Keep bins 0 through 256, including DC and 8 kHz, for 257 unique values.
* Zero padding samples the same spectrum more densely. The ability to separate nearby tones still depends on the duration and window shape.

??? question "Will a 1,024-point FFT reveal twice as much detail?"
    Bin spacing falls to 15.625 Hz. You still observed the same audio. To separate close tones, try observing a longer stable interval.
