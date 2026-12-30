# Reproduce the feature shapes

Run this with NumPy and librosa. Use the synthetic tone below or replace x with five seconds of mono 16 kHz speech. Explicit framing avoids differences between library padding defaults.

```python
import numpy as np
import librosa

sr = 16000
t = np.arange(5 * sr) / sr
x = np.sin(2 * np.pi * 1000 * t)
frames = np.lib.stride_tricks.sliding_window_view(
    x, 400
)[::160]
windowed = frames * np.hanning(400)
X = np.fft.rfft(windowed, n=512, axis=1)
power = np.abs(X)**2
bank = librosa.filters.mel(
    sr=sr, n_fft=512, n_mels=80
)
logmel = np.log(np.maximum(power @ bank.T, 1e-10))
print(frames.shape, power.shape, logmel.shape)
print(power[0].argmax())  # 32
```

The first frame peaks at bin 32 because 32 × 31.25 = 1,000 Hz. Change the tone to 500 Hz and predict the peak before running. For a real checkpoint, use its own preprocessing parameters and normalization.

??? question "Why transpose the filter bank?"
    The bank has 80 rows of 257 weights. Multiplying (498, 257) by (257, 80) gives an energy for each frame and each Mel band. A 500 Hz tone peaks at bin 16.
