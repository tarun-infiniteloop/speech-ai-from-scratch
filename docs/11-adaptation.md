# What Su-śrotā teaches us

The Sanskrit project adapted a pretrained AI4Bharat IndicConformer of about 129 million parameters using the Sanskrit CTC vocabulary. The released training split contains 6,438 utterances, about 17.4 hours. That is domain adaptation data on top of pretraining.

| 327 held-out clips | Studio v5 | Adapted v13b |
| --- | --- | --- |
| Character error rate | 7.70% | 4.36% |
| Word error rate | 45% | 30% |

These are author-reported results on real-world Sanskrit recordings. The relative CER drop is (7.70 − 4.36) / 7.70 ≈ 43%. Word spacing in Sanskrit can inflate WER. For Hinglish, decide how to score “account” versus “अकाउंट” and “25,000” versus “पच्चीस हजार” before comparing models.

!!! info "Worked example"
    WER = (substitutions + deletions + insertions) / reference words

For a banking prototype, compare Hindi IndicConformer and multilingual Whisper on the same consented recordings. Hold out entire speakers. Include noisy calls, code-switching and amounts. Score amounts separately. “पच्चीस हजार” becoming “पचास हजार” changes one word but doubles the amount.

??? question "Does 4.36% CER establish our Hinglish accuracy?"
    No. It measures a different language, task and test distribution. The transferable idea is to test on realistic held-out speech and adapt using carefully checked examples.
