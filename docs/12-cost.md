# From recognition to a voice agent

Voice activity detection (VAD) identifies speech intervals. Keep a short audio buffer before detection and allow pauses at the end to avoid clipping consonants. Transcribe the utterance, generate a reply with a language model and synthesize it with text-to-speech. A turn-by-turn file API can prototype this loop. True streaming can return partial words while the speaker continues.

!!! info "Worked example"
    RTF = processing seconds / audio seconds • 3 s / 60 s = 0.05 → 20× real-time offline

At an illustrative ₹40 per GPU hour, 20× sustained throughput yields ₹40 / (60 × 20) ≈ ₹0.033 per audio minute. At 25% of that throughput the cost rises to ₹0.133. Measure actual processed minutes per paid hour, including idle periods.

**One connected minute.** If the caller speaks for 25 seconds and transcription costs ₹0.10 per submitted minute billed per second, that portion costs ₹0.0417. Add ₹0.03 for 300 characters at an assumed ₹0.10 per 1,000. That leaves ₹0.0283 of a ₹0.10 target before the language model, hosting and other costs. These are scenario inputs, not a live quote. Phone charges and tax are separate.

Record time from end of speech to final transcript and to the first audible reply. Report median and 95th percentile alongside accuracy and cost. Fast batch processing alone cannot predict turn latency.

??? question "How much throughput does ₹40/hour require for ₹0.10 per audio minute?"
    400 audio minutes per paid hour, or 6.67× sustained throughput, for GPU cost alone. Count connected minutes separately if silence is excluded.
