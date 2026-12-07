# Preprocessing outputs

This file describes the NumPy and encoder files written by the framing, windowing, FFT, and MFCC notebooks. The `.npz` files contain named arrays and can be opened with `np.load(..., allow_pickle=False)`.

## Pipeline overview

| Step | Output | Contents |
|---|---|---|
| Framing | `preprocessing-01-framing.npz` | Audio frames and frame metadata |
| Framing | `preprocessing-01-path-encoder.joblib` | Fitted encoder for source paths |
| Windowing | `preprocessing-02-windowing.npz` | Hamming-windowed frames |
| FFT | `preprocessing-03-fft.npz` | Complex spectrum, magnitude, and power |
| MFCC | `MFCC.npz` | 13 MFCC coefficients per frame |

The framing step uses mono audio at 16 kHz. Frames contain 400 samples (25 ms) and start 160 samples (10 ms) apart. The windowing step applies a 400-point Hamming window. The FFT step uses the real FFT, which produces 201 bins for each 400-sample frame. MFCC processing uses 26 Mel filters and retains 13 DCT coefficients per frame.

## `preprocessing-01-framing.npz`

Produced by `preprocessing-01-framing.ipynb`. Its arrays have the same row count; row `i` in each array describes the same frame.

| Member | Shape | Dtype | Description |
|---|---|---|---|
| `frame` | `(n_frames, 400)` | `float32` | Audio samples for each frame. |
| `is_silent` | `(n_frames,)` | `bool` | `True` only when every sample in the frame is exactly `0`; no threshold is used. |
| `frame_y` | `(n_frames,)` | `bool` | `True` for frames from the `Rapper` folder; `False` otherwise. |
| `frame_number` | `(n_frames,)` | `int32` | One-based frame number within its source recording. |
| `frame_path_encoding` | `(n_frames,)` | `uint8` | Encoded source path for each frame. |

The companion `preprocessing-01-path-encoder.joblib` stores the fitted scikit-learn `LabelEncoder`. Load it with `joblib.load(...)` and use `inverse_transform` to map path codes to relative paths under `Artists`. The encoder supports at most 256 distinct source paths because codes use `uint8`.

## `preprocessing-02-windowing.npz`

Produced by `preprocessing-02-windowing.ipynb`. It contains one array:

| Member | Shape | Dtype | Description |
|---|---|---|---|
| `windowed` | `(n_frames, 400)` | `float32` | Framing samples multiplied by a 400-point Hamming window. |

Rows retain the same order as the input `frame` array. This notebook does not copy `frame_y`, `frame_number`, or `frame_path_encoding` into its output. Use the framing archive's aligned arrays when provenance or labels are needed, and keep the same row order when combining outputs.

## `preprocessing-03-fft.npz`

Produced by `preprocessing-03-fft.ipynb` from the `windowed` member:

| Member | Shape | Dtype | Description |
|---|---|---|---|
| `spectrum` | `(n_frames, 201)` | `complex64` | Real FFT coefficients. |
| `magnitude` | `(n_frames, 201)` | `float32` | Absolute value of each spectrum bin. |
| `power` | `(n_frames, 201)` | `float32` | Magnitude squared and divided by the frame length (400). |

FFT row `i` corresponds to windowed frame `i` and framing row `i`. The FFT archive does not include labels or source-path metadata; use the framing archive for those aligned values.

## `MFCC.npz`

Produced by `MFCC-processing.ipynb` from the `power` member of `preprocessing-03-fft.npz`:

| Member | Shape | Dtype | Description |
|---|---|---|---|
| `mfcc` | `(n_frames, 13)` | `float32` | 13 MFCC coefficients for each frame. |

MFCC row `i` corresponds to FFT power row `i` and therefore to framing row `i`. `MFCC.npz` stores only the MFCC array. The notebook also calculates log Mel energies in memory but does not save them in this archive. Use `allow_pickle=False` when loading this file.

## Example loading code

```python
import joblib
import numpy as np

with np.load("preprocessing-01-framing.npz", allow_pickle=False) as data:
    frames = data["frame"]
    is_silent = data["is_silent"]
    labels = data["frame_y"]
    frame_numbers = data["frame_number"]
    path_codes = data["frame_path_encoding"]

path_encoder = joblib.load("preprocessing-01-path-encoder.joblib")
relative_paths = path_encoder.inverse_transform(path_codes.astype(np.int64))

with np.load("preprocessing-02-windowing.npz", allow_pickle=False) as data:
    windowed = data["windowed"]

with np.load("preprocessing-03-fft.npz", allow_pickle=False) as data:
    power = data["power"]

with np.load("MFCC.npz", allow_pickle=False) as data:
    mfcc = data["mfcc"]
```
