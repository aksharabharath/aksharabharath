# Hi, I'm Akshara

### Machine learning for medicine and science · Reliable evaluation · Applied AI

I'm a high school student working at the intersection of machine learning, medical imaging, and trustworthy evaluation. My projects follow one question:

> **Can a computational system help us understand a hard problem—and how do we know when it fails?**

My work started with scientific machine learning on astronomical and satellite data. That led me to medical-image classification, where strong validation scores hid overconfidence and fragility. I built EvalLab to make those failures easier to see and test systematically. Alongside that, I build software for real users, and I am now moving toward robotics and autonomy, where reliable perception and state estimation matter just as much.

---

## 1. Scientific ML: asking whether the model learned something real

I began by working with observational data and evaluating models beyond a single accuracy score.

- **[exoplanet-classification-ml](https://github.com/aksharabharath/exoplanet-classification-ml):** a study of whether host-star properties predict gas-giant classification, including model comparison, repeated cross-validation, calibration, subgroup performance, robustness checks, SHAP, and permutation importance.
- **[satellite-landcover-knn](https://github.com/aksharabharath/satellite-landcover-knn):** an end-to-end image-classification pipeline on EuroSAT satellite imagery, using hand-engineered RGB features, KNN, hyperparameter tuning, evaluation, and a Tkinter application. It reached 96.76% test accuracy on a three-class subset.

These projects taught me that a model is only useful if I can explain its errors, test its stability, and understand the limits of the result.

---

## 2. Medical imaging: discovering where accuracy breaks down

**[pathmnist-computational-pathology](https://github.com/aksharabharath/pathmnist-computational-pathology)**

I moved from Earth-observation images to computational pathology by training small CNNs on colorectal histology patches. I compared a baseline, augmentation, and a larger CNN, then investigated calibration, class-level errors, Grad-CAM, and robustness to blur, noise, brightness, and contrast changes.

The most important result was not a higher score. The larger CNN reached 84.5% validation accuracy but only 74.4% on the external-center test set. It became overconfident on exactly the classes it got wrong, and every one of 18 corruption conditions degraded performance. The project changed how I think about medical AI: **validation performance is not evidence that a model will be reliable on different data.**

---

## 3. Evaluation infrastructure: turning one failure into a reusable tool

**[EvalLab](https://github.com/aksharabharath/evallab)** · [Product overview](https://evallab-tau.vercel.app/)

PathMNIST showed me that evaluation is often treated as an afterthought. EvalLab is my response: a versioned Python package that turns predictions into reproducible reports covering calibration, seed stability, subgroup performance, leakage, interpretability, image robustness, and CI regression checks.

It includes a CLI, HTML/JSON reports, documentation, **26 tests**, GitHub Actions CI, and a **v1.0.1** release. I used it for a PathMNIST evaluation case study. EvalLab is where my interest in medicine, statistics, and software engineering come together: reliable systems need tools that make failure visible.

---

## 4. Software for real workflows: testing whether an idea works outside a notebook

The same question—“does it work for real users?”—drives my software projects.

**[Pip — Science Olympiad practice](https://github.com/aksharabharath/scioly_app_psic)**

A browser-based Science Olympiad Division B practice environment. Circuit Lab asks learners to predict and explain before showing meter readings, then responds with misconception-oriented feedback and a live series-circuit simulation. The catalog includes 23 event lessons and 46 practice items. Tests and synthetic evaluations measure the software, not student learning gains.

**[MarketKey](https://github.com/aksharabharath/MarketKey)** · [Live demo](https://marketkey-one.vercel.app/)

A team-built civic application that turns an Alameda County food-facility health permit packet into a guided, plain-language questionnaire, then fills the official PDF in the browser. It supports English, Spanish, Mandarin, and Hindi. Built with HTML, CSS, JavaScript, and `pdf-lib`; submitted to the Congressional App Challenge and [certified by Hack Club](https://capitol.hackclub.com/gallery).

Earlier applied-AI work also included **[vapi-appointment-reminders](https://github.com/aksharabharath/vapi-appointment-reminders)**, an experimental voice-AI workflow for appointment confirmation calls, voicemail handling, outcome classification, and dashboard logging. It is a workflow prototype, not a clinical product.

---

## 5. Next direction: reliable perception and autonomy

**[odometry-slip-study](https://github.com/aksharabharath/odometry-slip-study)** · in progress

I am moving toward robotics, where models and software must reason about the physical world in real time. My background includes Onshape/CAD, mechanical design, and building FTC robots, and I understand our team’s odometry-pod, PID, and Pedro Pathing architecture from the mechanical side.

My current project is a small Python simulation asking how asymmetric wheel slip affects encoder-only odometry in a differential-drive robot. The repository currently contains the experimental plan; implementation, results, and report are in progress. The long-term direction is clear: **perception, state estimation, and evaluation for embodied systems.**

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, JavaScript/TypeScript, HTML/CSS, SQLite |
| **Machine learning** | PyTorch, scikit-learn, calibration, robustness testing, SHAP, Grad-CAM |
| **Scientific computing** | NumPy, pandas, SciPy, Matplotlib, Jupyter |
| **Software engineering** | unittest, GitHub Actions, Python packaging, CLI design, joblib |
| **Applications** | Streamlit, Tkinter, Node.js, `pdf-lib`, Vercel |
| **Robotics and design** | Onshape/CAD, FTC mechanical design and build experience; learning odometry and control software |
| **Tools** | Git, GitHub, VS Code, Google Colab |

---

## Let's Connect

I'm glad to talk with students, researchers, and developers working on medical imaging, reliable ML, robotics, evaluation tools, education technology, or software for real community problems.

**[LinkedIn](https://www.linkedin.com/in/akshara-bharath)**
