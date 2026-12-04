# Hi, I'm Arian Nikkhah

I am a **Biomedical Engineer** building reproducible, leakage-free machine learning and signal processing systems across **speech acoustics**, **physiological time-series**, and **wearable health data**.

My engineering focus is turning noisy real-world recordings into scientifically valid predictive models through rigorous **signal conditioning**, **domain-grounded feature engineering**, and **strict identity-disjoint validation** (speaker-independent and participant-separated splits).

---

## Featured Projects

| Project | Domain & Architecture | Verified Highlights | Links |
| :--- | :--- | :--- | :--- |
| **[Speech Emotion Recognition (RAVDESS)](https://github.com/arian-nikkhah/speech-emotion-recognition-ravdess)** | Audio & Deep Learning (`PyTorch`, `XGBoost`, `Librosa`) — 2D CMVN SE-CNN + Prosody Hybrid & Cross-Paradigm Ensemble | **`64.58%`** Holdout Acc / **`61.33%`** UAR (beats `60.0%` human benchmark); controlled **`+21.35 pp`** speaker-leakage proof | [GitHub](https://github.com/arian-nikkhah/speech-emotion-recognition-ravdess) · [Kaggle Notebook](https://www.kaggle.com/code/ariannikkhah/ravdess-ser-zero-leakage-ensemble-benchmark) |
| **[Persian Digit ASR (GMM-HMM)](https://github.com/arian-nikkhah/persian-digit-asr)** | Speech DSP (`MATLAB R2024a`, `HTML5 Canvas`) — STFT Spectral Subtraction, VAD, 39-D MFCC+CMVN & Log-Domain Bakis GMM-HMMs | **`92.63%`** unseen-speaker test accuracy (`0%` speaker overlap); interactive 60 FPS web simulator | [GitHub](https://github.com/arian-nikkhah/persian-digit-asr) · [Live Simulator](https://arian-nikkhah.github.io/persian-digit-asr/) · [Kaggle Notebook](https://www.kaggle.com/code/ariannikkhah/persian-digit-asr-gmm-hmm-dsp-benchmark) |
| **[FitBit Sleep Efficiency Modeling](https://github.com/arian-nikkhah/fitbit-sleep-efficiency)** | Wearable Time-Series (`Python`, `Scikit-Learn`) — Calendar-Aware Lag-1 Alignment & Participant-Separated Evaluation | Audited **`+4.05`** inter-subject RMSE generalization gap (`19` train / `5` unseen test users); formal v2.0 physiological roadmap | [GitHub](https://github.com/arian-nikkhah/fitbit-sleep-efficiency) · [Kaggle Notebook](https://www.kaggle.com/code/ariannikkhah/can-daily-steps-predict-sleep) |

---

## Engineering Principles & Stack

* **Anti-Leakage Validation:** Strict `actor_id` / participant `Id` disjointness, fold-scoped scalers, and controlled ablation audits exposing identity memorization.
* **Signal & Acoustic Processing:** `Librosa`, `SoundFile`, `Soxr`, `SciPy`, `MATLAB R2024a` (Audio & Signal Processing Toolboxes), STFT/Mel-spectrograms, `pyin` pitch contours, MFCC+CMVN.
* **Modeling & Reproducibility:** `PyTorch`, `Scikit-Learn`, `XGBoost`, `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`, `Pytest`, `GitHub Actions`, `Kaggle`.

---

**Connect:** [GitHub](https://github.com/arian-nikkhah) · [Kaggle](https://www.kaggle.com/ariannikkhah)
