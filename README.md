# AI for Cybersecurity

> GAN-based intrusion detection, real-time Kafka model streaming, and adversarial anomaly detection for network security

Applied deep learning to network security across three fronts: adversarial data generation, streaming inference, and anomaly detection.

The GAN work uses CT-GAN to synthesise realistic attack traffic for both binary and multi-class intrusion classification, and a DCGAN for unsupervised anomaly detection where labelled attack data is scarce.

The Kafka streaming component contrasts a *static* model (trained once, served unchanged) against a *dynamic* model that retrains as new events arrive, with an animated decision boundary showing how the classifier adapts to concept drift in real time.

## Repository layout

```
code/    source code, notebooks and datasets
docs/    reports, papers, slide decks and recordings
```

## Contents

### Code

- **`GAN_In_CyberSecurity/`** -- 3 files, 1.9 MB
  - `CT-Gan_Binary_Classification.ipynb`
  - `CT-Gan_Multi_Classification.ipynb`
  - `dcgan-for-anomaly-detection.ipynb`
- **`Kafka_Streaming/`** -- 4 files, 55.3 MB
  - `Champion_Model.pkl`
  - `Dynamic_Decision_Boundary.gif`
  - `Dynamic_model.ipynb`
  - `Static_model.ipynb`
- **`Kaggle_Competition/`** -- 2 files, 0 MB
  - `requirements.txt`
  - `solution.py`

### Documentation

- `GAN_In_CyberSecurity.mp4` -- 30.1 MB
- `GAN_In_CyberSecurity.pdf` -- 1.3 MB
- `GAN_In_CyberSecurity.pptx` -- 35.9 MB
- `Kafka_Streaming.pdf` -- 805 KB
- `Literature Review.pdf` -- 312 KB
- `Paper_Analysis.pdf` -- 278 KB
- `Theme_Selection.pdf` -- 40 KB

## Topics

`cybersecurity` &middot; `gan` &middot; `anomaly-detection` &middot; `kafka` &middot; `intrusion-detection` &middot; `deep-learning` &middot; `machine-learning`

---

Part of my AI and Data Science portfolio. Work produced during my M.Eng. in AI and Data Science at the University of Ottawa and my B.Sc. in Computer Science.

**Hosam Mahmoud Ibrahim** &middot; [GitHub](https://github.com/HosamBadawi) &middot; [LinkedIn](https://www.linkedin.com/in/hosam-mahmoud-ibrahim/) &middot; [Portfolio](https://hosambadawi.github.io)
