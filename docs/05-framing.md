# Frames, hops and overlap

Say “सा”, then “आस”. Both contain a hiss and a vowel, but the order matters. One magnitude spectrum for the whole recording makes timing hard to recover. We analyse short stretches where the sound is approximately stable and keep their order.

Take a 25 ms frame every 10 ms. Each frame spans 400 samples. Its start moves by 160 samples. Adjacent frames share **240 samples = 15 ms = 60%**.

| Frame | Interval | Python slice |
| --- | --- | --- |
| 0 | 0–25 ms | x[0:400] |
| 1 | 10–35 ms | x[160:560] |
| 2 | 20–45 ms | x[320:720] |

!!! info "Worked example"
    Complete frames = 1 + floor((N − L) / H) • 1 + floor((80,000 − 400) / 160) = 498

Here N is the recording length, L the frame length and H the hop in samples. The last 80 samples are omitted. Centering or padding the signal changes the count. The often quoted 100 frames per second describes the spacing of starts.

**Time–frequency trade-off.** A 200 Hz tone completes five cycles in 25 ms and only one in 5 ms. Longer frames help distinguish nearby tones. Shorter frames localize brief changes. A smaller hop increases the number of observations without shortening each observation.

??? question "What if we use 20 ms frames with a 10 ms hop?"
    Each frame has 320 samples, with 160 shared. There are 1 + floor((80000 − 320) / 160) = 499 complete frames.
