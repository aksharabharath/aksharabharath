# Hi, I'm Akshara

### Full-stack builder · Applied AI & automation · Future CS major + business minor

I'm a high school student planning to study computer science with a business minor. I like taking messy real-world workflows and turning them into complete software: user-facing interfaces, backend and API logic, data, automation, tests, and deployment.

My work spans full-stack products, applied AI systems, developer tooling, and—when the problem calls for it—research-grade model evaluation. I care about building things that people can actually use, understanding why they work, and being honest about where they fail.

---

## Full-stack products for real workflows

### [Pip — Science Olympiad practice](https://github.com/aksharabharath/scioly_app_psic)

A browser-based Science Olympiad Division B practice platform. Circuit Lab asks learners to predict and explain a concept before meter readings appear, then uses a deterministic diagnostic system to give misconception-oriented feedback alongside a live series-circuit simulation.

Built as a full-stack JavaScript application with a frontend learning interface, server/API logic, tests, evaluation artifacts, and deployment. The catalog includes 23 event lessons and 46 practice items. Tests and synthetic evaluations measure the software, not student learning gains.

### [MarketKey](https://github.com/aksharabharath/MarketKey) · [Live demo](https://marketkey-one.vercel.app/)

A team-built civic web application that turns an Alameda County food-facility health permit packet into a guided, plain-language questionnaire, then fills the official PDF directly in the browser.

Built with a team using HTML, CSS, JavaScript, and `pdf-lib`, MarketKey supports English, Spanish, Mandarin, and Hindi; processes application data client-side; includes digital signature support; and is deployed on Vercel. It was submitted to the Congressional App Challenge and [certified by Hack Club](https://capitol.hackclub.com/gallery).

### [vapi-appointment-reminders](https://github.com/aksharabharath/vapi-appointment-reminders)

An applied-AI workflow that automates appointment reminder calls, handles voicemail, classifies call outcomes, retries unresolved contacts, and logs everything in a Streamlit dashboard.

Built with TypeScript, Python, Vapi, OpenAI GPT-4o-mini, SQLite, and scheduled GitHub Actions. The system includes input validation, call-state logic, dashboard controls, and outcome tracking. This is an experimental workflow prototype, not a clinical product.

---

## Developer tooling and applied AI

### [EvalLab](https://github.com/aksharabharath/evallab) · [Product overview](https://evallab-tau.vercel.app/)

A versioned Python package that turns model predictions into reproducible evaluation reports: calibration, seed stability, subgroup performance, leakage checks, interpretability, image robustness, and CI regression checks.

EvalLab includes a CLI, HTML/JSON reports, documentation, **26 tests**, GitHub Actions CI, and a **v1.0.1** release. I used it for a PathMNIST evaluation case study. It reflects the part of my work I enjoy most: building tools that make complex systems easier to test, understand, and trust.

### Research and modeling depth

**[pathmnist-computational-pathology](https://github.com/aksharabharath/pathmnist-computational-pathology)**

A rigorous image-classification study comparing baseline, augmented, and larger CNNs with calibration, error analysis, Grad-CAM, and 18 corruption conditions. The key result was that strong validation performance did not transfer cleanly to an external-center test set: the larger model became overconfident and every corruption degraded performance.

Earlier scientific ML projects:

- **[exoplanet-classification-ml](https://github.com/aksharabharath/exoplanet-classification-ml):** model comparison, repeated cross-validation, calibration, subgroup analysis, robustness checks, SHAP, and permutation importance.
- **[satellite-landcover-knn](https://github.com/aksharabharath/satellite-landcover-knn):** an end-to-end satellite-image classification pipeline with engineered RGB features, KNN tuning, evaluation, and a Tkinter app; 96.76% test accuracy on a three-class subset.

These projects taught me to evaluate beyond accuracy and to report mixed or negative findings clearly.

---

## Robotics software and mechanical design

### [odometry-slip-study](https://github.com/aksharabharath/odometry-slip-study)

A completed Python simulation studying how asymmetric wheel slip affects encoder-only odometry in a differential-drive robot.

The simulation compares a true differential-drive path with the pose estimated from wheel encoders across four right-wheel traction levels. With only 5% slip, the final position estimate was 112.35 cm from the true position and 42.70° off in heading. At 20% slip, the error grew to 398.84 cm and 170.79°.

The project includes modular source code, a fixed reproducible experiment, CSV results, three figures, and a detailed report. It is a simulation only; I did not claim hardware deployment.

My broader robotics background includes Onshape/CAD, mechanical design, and hands-on FTC robot building. I understand our team’s odometry-pod, PID, and Pedro Pathing architecture from the mechanical side, and this project is my first step into implementing robotics state-estimation software myself.

---

## How I Work

I like projects that continue after the first working version.

- Start with the user workflow or scientific question, not the technology
- Build the smallest complete system that can be tested
- Write tests and documentation alongside the implementation
- Evaluate with more than a single accuracy number: held-out tests, error analysis, calibration, robustness
- Treat deployment, accessibility, and usability as part of the engineering problem
- Report limitations and negative results honestly

The question I keep coming back to:

> **Can I turn a complicated problem into software that people can use—and show that it actually works?**

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, JavaScript/TypeScript, HTML/CSS, SQLite |
| **Full-stack and applications** | Node.js, REST/API integration, Streamlit, Tkinter, `pdf-lib`, Vercel |
| **AI and automation** | Vapi, OpenAI API, workflow automation, GitHub Actions |
| **Machine learning** | PyTorch, scikit-learn, calibration, robustness testing, SHAP, Grad-CAM |
| **Data and scientific computing** | NumPy, pandas, SciPy, Matplotlib, Jupyter |
| **Software engineering** | unittest, GitHub Actions, Python packaging, CLI design, joblib |
| **Robotics and design** | Onshape/CAD, FTC mechanical design and build experience, Python odometry simulation |
| **Tools** | Git, GitHub, VS Code, Google Colab |

---

## Areas of Interest

- Full-stack product engineering
- Applied AI and workflow automation
- Developer tools and reliable software systems
- Technology products at the intersection of computer science and business
- Robotics perception, state estimation, and autonomy
- Education technology and civic software

---

## Let's Connect

I'm glad to talk with students, founders, engineers, and researchers working on full-stack products, applied AI, developer tools, robotics, education technology, or software for real community problems.

**[LinkedIn](https://www.linkedin.com/in/akshara-bharath)**
