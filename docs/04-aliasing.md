# Why the factor of two?

Sampling can make two tones indistinguishable. At sample n, a tone of frequency fₛ − f has phase 2πn − 2πfn/fₛ. Its sine equals the negative of the sine at f. Allowing a phase reversal gives **identical samples**. This is aliasing.

!!! info "Worked example"
    Keep the two bands apart: fₘₐₓ < fₛ − fₘₐₓ • Therefore fₛ > 2fₘₐₓ.

<iframe src="../sampling.html" title="Sampling experiment" style="width:100%;height:540px;border:0"></iframe>

At 4 Hz, the first five samples are 0, 1, 0, −1, 0. At exactly 2 Hz the zero-phase sine vanishes. A different starting phase gives different values, so equality cannot guarantee recovery for an arbitrary phase.

At 1.5 Hz compare sin(2πt) with −sin(πt). They differ between samples.

| Time (s) | 1 Hz | Inverted 0.5 Hz |
| --- | --- | --- |
| 0 | 0 | 0 |
| 2/3 | −0.866 | −0.866 |
| 4/3 | 0.866 | 0.866 |
| 2 | 0 | 0 |

??? question "Where does an unfiltered 6 kHz tone land at 8 kHz?"
    At 2 kHz, because |8 − 6| = 2 kHz. At a 10 kHz sampling rate it folds to 4 kHz. At 16 kHz it remains 6 kHz. Filtering first prevents that false low-frequency component.
