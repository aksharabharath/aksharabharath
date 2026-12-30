# Hi, I'm Akshara

### Medical-image ML · Trustworthy model evaluation · Applied AI & software

I'm a high school student interested in building machine-learning systems that are useful, testable, and honest about their limits. My work spans medical-image classification, evaluation tooling, applied AI, and software for real people—with a growing interest in robotics and autonomy.

I care about the full problem: understanding the data, building a model or tool, evaluating where it fails, and explaining what the results actually mean.

---

## Featured Work

### Medical imaging and trustworthy ML

**[EvalLab](https://github.com/aksharabharath/evallab)** · [Product overview](https://evallab-tau.vercel.app/)

A versioned Python package for evaluation reports that go beyond accuracy: calibration, seed stability, subgroup performance, leakage checks, interpretability, image robustness, and CI regression checks. It includes a CLI, HTML/JSON reports, documentation, **26 tests**, GitHub Actions CI, and a v1.0.1 release. I used it for a PathMNIST evaluation case study.

**[pathmnist-computational-pathology](https://github.com/aksharabharath/pathmnist-computational-pathology)**

A computational-pathology study on colorectal histology patches. I trained baseline, augmented, and larger CNNs, then investigated calibration, class-level errors, Grad-CAM, and robustness to blur, noise, brightness, and contrast changes. The key finding was that strong validation results did not transfer cleanly to an external-center test set: the larger model became overconfident and degraded under all 18 corruption conditions.

### Education technology and civic software

**[Pip — Science Olympiad practice](https://github.com/aksharabharath/scioly_app_psic)**

A browser-based Science Olympiad Division B practice environment. Circuit Lab asks learners to predict and explain before showing meter readings, then responds with misconception-oriented feedback and a live series-circuit simulation. The catalog includes 23 event lessons and 46 practice items. Tests and synthetic evaluations measure the software, not student learning gains.

**[MarketKey](https://github.com/aksharabharath/MarketKey)** · [Live demo](https://marketkey-one.vercel.app/)

A team-built web app that turns an Alameda County food-facility health permit packet into a guided, plain-language questionnaire, then fills the official PDF in the browser. Supports English, Spanish, Mandarin, and Hindi. Built with HTML, CSS, JavaScript, and `pdf-lib`; submitted to the Congressional App Challenge and [certified by Hack Club](https://capitol.hackclub.com/gallery).

### Applied AI and automation

**[vapi-appointment-reminders](https://github.com/aksharabharath/vapi-appointment-reminders)**

An experimental voice-AI workflow that places appointment reminder calls, handles voicemail, classifies call outcomes, and logs results in a Streamlit dashboard. Built with Vapi, OpenAI GPT-4o-mini, TypeScript, Python, and SQLite. This is a workflow prototype, not a clinical product.

### Robotics and simulation · in progress

**[odometry-slip-study](https://github.com/aksharabharath/odometry-slip-study)**

A small Python simulation studying how asymmetric wheel slip affects encoder-only odometry in a differential-drive robot. The repository currently contains the experimental plan; implementation, results, and report are in progress.

### Earlier scientific ML

- **[exoplanet-classification-ml](https://github.com/aksharabharath/exoplanet-classification-ml):** predicting gas-giant classification from host-star properties, with repeated cross-validation, calibration, subgroup analysis, robustness checks, SHAP, and permutation importance.
- **[satellite-landcover-knn](https://github.com/aksharabharath/satellite-landcover-knn):** classical ML on EuroSAT satellite imagery using hand-engineered RGB features, KNN, and a Tkinter application; 96.76% test accuracy on a three-class subset.

---

## Featured Projects

| Project | Focus |
| :--- | :--- |
| **[EvalLab](https://github.com/aksharabharath/evallab)** | Python evaluation toolkit · calibration, robustness, leakage, CI |
| **[PathMNIST](https://github.com/aksharabharath/pathmnist-computational-pathology)** | Medical-image ML · calibration, Grad-CAM, robustness |
| **[Pip](https://github.com/aksharabharath/scioly_app_psic)** | Science Olympiad practice software |
| **[MarketKey](https://github.com/aksharabharath/MarketKey)** | Multilingual civic workflow |
| **[satellite-landcover-knn](https://github.com/aksharabharath/satellite-landcover-knn)** | Classical ML on satellite imagery |
| **[odometry-slip-study](https://github.com/aksharabharath/odometry-slip-study)** | Robotics simulation · in progress |

---

## My Technical Approach

I like projects that continue after the first working version.

- Start from the problem domain, then decide what data and constraints matter
- Evaluate with more than accuracy: held-out tests, calibration, error analysis, robustness
- Treat evaluation as part of the product, not an afterthought
- Use interpretability tools to inspect what a model relies on
- Connect models or APIs to a usable interface when the goal is a working system
- Report negative and mixed results clearly instead of optimizing only for a better-looking score

The question I keep coming back to:

> **Can a computational system help me understand the problem—and can I show when it does not?**

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, JavaScript/TypeScript, HTML/CSS, SQLite |
| **Machine learning** | PyTorch, scikit-learn, calibration, robustness testing, SHAP, Grad-CAM |
| **Scientific computing** | NumPy, pandas, SciPy, Matplotlib, Jupyter |
| **Software engineering** | unittest, GitHub Actions, Python packaging, CLI design, joblib |
| **Application development** | Streamlit, Tkinter, Node.js, `pdf-lib`, Vercel |
| **Robotics and design** | Onshape/CAD, FTC mechanical design and build experience; learning odometry and control software |
| **Tools** | Git, GitHub, VS Code, Google Colab |

---

## Areas of Interest

- Medical-image ML and computational pathology
- Trustworthy ML: evaluation, calibration, robustness, and interpretability
- Applied AI systems and workflow automation
- Robotics perception, state estimation, and autonomy
- Educational technology and human-centered software
- Scientific machine learning

---

## Let's Connect

I'm glad to talk with students, researchers, and developers working on machine learning, medical imaging, evaluation tools, robotics, education technology, or software for real community problems.

**[LinkedIn](https://www.linkedin.com/in/akshara-bharath)**
