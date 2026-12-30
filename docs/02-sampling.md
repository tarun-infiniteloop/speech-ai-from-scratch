# From five seconds to 80,000 values

The signal frequency describes the sound. The sampling rate fₛ describes the clock measuring it. A 200 Hz tone recorded at 16 kHz has 16,000 / 200 = **80 samples per cycle**.

!!! info "Worked example"
    x[n] = x(n / fₛ)   ·   Δt = 1 / 16,000 = 62.5 μs

| Duration | At 16 kHz, mono |
| --- | --- |
| 1 ms | 16 samples |
| 10 ms | 160 |
| 20 ms | 320 |
| 25 ms | 400 |
| 5 seconds | 80,000 |

Sampling rate controls how often you measure. Bit depth controls how finely you represent each measurement. A mono 16-bit PCM recording needs 80,000 × 2 = 160,000 bytes before headers. The same samples loaded as float32 need 320,000 bytes.

```python
import soundfile as sf
x, sr = sf.read("sample.wav", dtype="float32")
print(x.shape, sr, len(x) / sr)
# Expected for this example: (80000,) 16000 5.0
```

??? question "What changes if we record stereo?"
    At the same rate and duration there are 80,000 time instants for each of two channels. A typical array has shape (80000, 2).
