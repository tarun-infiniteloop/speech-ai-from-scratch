# How a Conformer reads speech

A frame describes a short sound. Recognition needs context across frames. A learned projection maps the feature vectors to a model dimension. A convolutional front end often reduces the time dimension too.

Full self-attention over 80,000 individual samples would involve 6.4 billion pairwise scores per head. Over 498 frames it involves 248,004. With roughly 4× subsampling the encoder sees about 125 positions. Exact lengths depend on strides and padding.

!!! info "Worked example"
    ½ feed-forward → self-attention → convolution • → ½ feed-forward → final normalization

In the original Conformer block, residual paths add each module’s contribution back to its input. The two feed-forward contributions are each scaled by one half. Attention can relate distant sounds. Convolution captures local transitions such as the hiss giving way to a vowel. Stacking blocks gives a sequence of contextual vectors.

For live speech, unrestricted attention can depend on future frames. Check the encoder’s chunk size, look-ahead and caching before assuming low latency.

??? question "Does the encoder output one word per frame?"
    No. It outputs contextual vectors. A sound can span many frames, and word boundaries are unknown. A recognition head and decoder map the sequence to text.
