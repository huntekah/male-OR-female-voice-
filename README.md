# Male or Female Voice Classifier (2016)

A voice gender classifier built in **December 2016** for the Human-Computer Interaction (*KCK*) course at **Poznań University of Technology (PUT)**.

> **Time-capsule note:** All original 2016 Python scripts, Windows SoX batch files, raw grid-search logs, and the 91-recording dataset are preserved **completely untouched** from December 2016. Only this `README.md` and the visualization charts in `charts/` were added later so the algorithm and its results can be understood at a glance.

## Results at a Glance

Using nothing more than cross-correlation against two single-cycle sine waves (**127 Hz** for male, **213 Hz** for female), the original classifier reaches **84.6% accuracy (77 / 91)** on the 91-voice benchmark in `train_sox/` (45 male, 46 female, spanning 8–48 kHz sample rates).

![Evaluation of the 2016 voice gender classifier on all 91 recordings](charts/classification_results.png)

| Metric | Score |
| --- | --- |
| **Overall accuracy** (`127 Hz` vs `213 Hz`) | **84.6%** (77 / 91) |
| **Male (`M`) recall** | **84.4%** (38 / 45) |
| **Female (`K`) recall** | **84.8%** (39 / 46) |
| **Dataset (`train_sox/`)** | 91 `.wav` recordings (1.8–11.3 s, 8–48 kHz) |

## How the 2016 Algorithm Works

Instead of a standard FFT or Harmonic Product Spectrum (HPS) pitch detector, [`maleORfemale.py`](maleORfemale.py) compares each voice recording directly in the time domain against two single-cycle sine templates:

1. Generate one sine period at **`127 Hz`** (~7.9 ms, typical male fundamental frequency) and one at **`213 Hz`** (~4.7 ms, typical female fundamental frequency) matched to the recording's sample rate.
2. Slide both templates across the mono audio signal via cross-correlation and take the mean absolute response:
   - `male_score = mean(|correlate(sin_127Hz, signal)|)`
   - `female_score = mean(|correlate(sin_213Hz, signal)|)`
3. Predict **`M`** (*Mężczyzna*) if `male_score > female_score`, otherwise **`K`** (*Kobieta*).

![How single-cycle sine cross-correlation separates male and female voices](charts/how_it_works.png)

## 2016 Frequency Grid Search

[`TestEfficiency.py`](TestEfficiency.py) swept `(male_Hz, female_Hz)` pairs across `40–500 Hz` and compared three aggregation functions saved in the original 2016 console logs:

- [`cross corel abs average.txt`](cross%20corel%20abs%20average.txt) — `mean(|corr|)` → **84.6%** best accuracy
- [`cross corel average.txt`](cross%20corel%20average.txt) — `mean(corr)` → **71.4%** best accuracy
- [`cross corel max.txt`](cross%20corel%20max.txt) — `max(|corr|)` → **71.4%** best accuracy

Plotting the full 2D landscape shows a wide, stable **~82–85%** high-accuracy island sitting right where the male template falls inside the typical adult male fundamental frequency band (85–180 Hz) and the female template falls inside the adult female band (165–255 Hz). The default `(127 Hz, 213 Hz)` pair in [`maleORfemale.py`](maleORfemale.py) sits right in the middle of that plateau rather than on the fragile `male_Hz ≈ female_Hz` diagonal.

![2D frequency grid search heatmap and 1D sensitivity slices](charts/frequency_grid_search.png)

## Original 2016 Files (Preserved Untouched)

| File / Folder | Purpose |
| --- | --- |
| [`maleORfemale.py`](maleORfemale.py) | Main classifier (`Decide` class, `127 Hz` vs `213 Hz` cross-correlation) |
| [`TestEfficiency.py`](TestEfficiency.py) | Accuracy evaluator and brute-force `(male_Hz, female_Hz)` grid search |
| [`train_sox/`](train_sox/) | 91 labeled voice recordings (`001_M.wav` … `091_M.wav`, preprocessed with SoX) |
| [`cross corel abs average.txt`](cross%20corel%20abs%20average.txt) | 2016 grid-search log for `mean(|corr|)` (winner: 84.615%) |
| [`cross corel average.txt`](cross%20corel%20average.txt) | 2016 grid-search log for `mean(corr)` (71.429%) |
| [`cross corel max.txt`](cross%20corel%20max.txt) | 2016 grid-search log for `max(|corr|)` (71.429%) |
| [`bat_sox_script.bat`](bat_sox_script.bat), [`bat_sox_script1.bat`](bat_sox_script1.bat) | Original Windows batch scripts used to convert audio via SoX |
| [`simple_fft.py`](simple_fft.py), [`doing spots.py`](doing%20spots.py), [`wav1.py`](wav1.py), [`err.wav`](err.wav) | PUT KCK lab warm-up exercises exploring FFT & audio plotting |

> **Compatibility note:** Because the `.py` files are preserved verbatim from 2016 (Python 2 / legacy `pylab` & `from scipy import *` / float `linspace` sample counts), running them directly on modern Python 3.12+ / SciPy 1.12+ requires replacing the wildcard `scipy`/`pylab` imports with `numpy` and casting `int(sampling_rate / Hz)` inside `linspace`.
