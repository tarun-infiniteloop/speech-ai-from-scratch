# Two ways to turn vectors into text

**CTC · Connectionist Temporal Classification.** Each encoder step predicts a distribution over tokens plus a blank ∅. Training sums probabilities over valid alignments, so the transcript needs no frame-by-frame timestamps. For greedy decoding, choose one symbol per step, merge consecutive repeats, then remove blanks.

!!! info "Worked example"
    b b ∅ o ∅ o k k → b ∅ o ∅ o k → book

The blank separates the two instances of “o”. Deleting blanks first would mistakenly produce “bok”. Actual models can use subword tokens instead of letters.

**RNN-T · Recurrent Neural Network Transducer.** A prediction network represents previous output tokens. A joint network combines that history with the current acoustic vector. An emitted label advances the output history. Blank advances the audio position. Several labels can be emitted at one audio step.

CTC can score frames in parallel once the encoder output is ready. RNN-T explicitly conditions on earlier labels, adding sequential decoding work. Either needs a streaming-compatible encoder for incremental recognition. A hybrid model can train both heads on one encoder and select a head for inference.

??? question "What does greedy CTC do with a a ∅ a?"
    It merges the initial repeated labels, leaving a ∅ a. Removing the blank gives aa.
