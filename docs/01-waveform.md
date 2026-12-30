# What does a microphone measure?

Say **“मेरा account balance कितना है?”** Imagine the recording lasts exactly five seconds. Air pressure varies at the microphone. The microphone turns that variation into an electrical signal. A converter samples it in time and rounds each measurement to a representable level. That rounding is **quantization**.

For a single pure tone, write the waveform as

!!! info "Worked example"
    x(t) = A sin(2πft + φ)

* **A** sets the peak amplitude. An individual sample is the instantaneous value, which may be negative or zero.
* **f** counts cycles per second (Hz). The period T = 1/f. A 200 Hz tone completes one cycle every 5 ms.
* **φ** sets the starting phase. Change it and you move the wave relative to the sampling clock.

Speech mixes many frequencies. In voiced sounds, vocal fold vibration contributes a fundamental frequency and harmonics. The vocal tract emphasizes bands called **formants**, which help distinguish vowels. A hiss like “s” has broadband energy and may have no clear pitch.

??? question "Does a zero sample mean silence?"
    A loud sine wave crosses zero twice per cycle. Detect silence from a stretch of audio, for example using its mean squared amplitude, rather than a single value.
