# __init__.py (Primary module)

## Simple tests

### load()
* With and without stereo->mono conversion

2 tests.

### resample()
* Upsample: 22050 -> 44100, 22050 -> 32000
* Downsample 22050 -> 11025, 22050 -> 8000
* Equal rate: 22050 -> 22050

5 tests.

### pad()
* d_pad < w
* d_pad == w
* d_pad > w
* v: 0, none, const
* center: true/false

8 tests.

### stft()
* nfft: 128, 256, 512
* hann_w: None, 0, nfft/2, nfft
* hop_length: nfft/4, nfft/2, nfft

36 tests.

### istft()
* nfft: 128, 256, 512
* hann_w: None, 0, nfft/2, nfft
* hop_length: nfft/4, nfft/2, nfft

36 tests.

### hz_to_mel
* f: scalar or frequency array
* htk: true/false

4 tests.

### mel_to_hz
* z: scalar or mel array
* htk: true/false

4 tests.

### dctfb
* d = 0, 1, 8, 32
* nfilts = d/2, d, 2*d

12 tests.

### melfb
* vary sample rate: 8000, 22050
* vary nfft: 256, 512
* vary width: 1, 2, 3
* vary fmin: 0, samplerate/2
* vary fmax: samplerate/2, samplerate/4
* htk: true/false

144 tests.

### logamplitude()
* amin: 1e-10, 1e-5, 1e-20, None
* gain_threshold: None, -80, 0

12 tests.

### localmax()
* increasing sequence
* decreasing sequence
* random sequence

3 tests.

### hz_to_octs()
* frequencies: scalar or vector
* with or without A440

## Composite tests

### stft<->istft
### hz_to_mel<->mel_to_hz

***


# beat.py (Beat tracker and segmentation)

***

# chroma.py (Chroma feature extraction)

***

# hpss.py (Harmonic-percussive source separation)

***

# output.py (Output methods)