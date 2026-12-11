<div align="center">

<img src="assets/logo.svg" alt="CryptoShield" width="360">

### A cryptography & AI security workbench, built by hand and tested end to end

Classical ciphers · AES-256-GCM · RSA-2048 · Hashing · Cryptanalysis · AI Password Analyzer · Phishing Detector

<br>

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![cryptography](https://img.shields.io/badge/Crypto-cryptography-2C3E50)
![Tests](https://img.shields.io/badge/tests-96%20passing-2EA44F?logo=pytest&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Purpose](https://img.shields.io/badge/purpose-educational-B08D57)

[Features](#-features) ·
[Quick start](#-quick-start) ·
[ML models](#-machine-learning-models) ·
[Password AI](#-the-ai-password-analyzer) ·
[Architecture](#-architecture) ·
[Security](#-security-design) ·
[Limitations](#-known-limitations)

</div>

---

## ✨ Overview

**CryptoShield Ai** is an interactive workbench that lets you _use_, _break_ and _measure_ cryptography in one place.

- **Classical ciphers are implemented by hand** (Caesar, Vigenère, Playfair) with a step-by-step trace, and a **Cryptanalysis Lab** that breaks them.
- **Modern cryptography** (AES-256-GCM, RSA-2048, SHA-2 family) is built on the vetted `cryptography` library with safe defaults only.
- An **AI Password Strength Analyzer** (Random Forest) is wired directly into AES encryption: the app warns you _before_ you encrypt with a weak password.
- **Two ML models** live in the repo (password strength and phishing detection), each with its own dataset, training script and saved model.
- A bonus **Phishing Detector** shows where machine learning helps, and where it needs rules as a safety net.
- **96 pytest tests** cover success and failure paths, and you can run them from inside the app.

The crypto engine (`core/`) contains no GUI code, so the same functions are used by the interface and by the test suite.

---

## 🧭 Features

| Area                               | What it does                                                                                                              |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 🏛️ **Classical ciphers**           | Caesar, Vigenère, Playfair written by hand, with a step-by-step trace and per-letter table                                |
| 🔐 **AES-256-GCM**                 | Password → key via PBKDF2-HMAC-SHA256 (600k iterations, random 16-byte salt); text and file encryption; live tamper demo  |
| 🗝️ **RSA-2048**                    | Key generation (optional passphrase-protected PEM), OAEP encrypt/decrypt, PSS sign/verify, hybrid RSA + AES               |
| #️⃣ **Hashing**                     | SHA-256, SHA-512 (+ SHA3-256, BLAKE2b, legacy MD5/SHA-1 for comparison), file hashing, verification, HMAC, avalanche demo |
| 🔍 **Cryptanalysis Lab**           | Caesar brute force ranked by chi-squared, frequency chart, Vigenère key length (IoC) and full key recovery                |
| 🤖 **AI Password Analyzer**        | Weak / Medium / Strong class, confidence, 18-feature breakdown, tips, crack-time estimate, secure generator               |
| 🔗 **AI ↔ Crypto link**            | The AES tab rates your password with the model and warns before you encrypt with a weak one                               |
| 🎣 **Phishing Detector** _(bonus)_ | TF-IDF + Logistic Regression, word-level explanation, rule-based red flags, hybrid "Suspicious" override                  |
| ⚡ **Performance**                 | All algorithms on 1 KB / 100 KB / 1 MB, plus PBKDF2 cost and RSA operations; tables, charts, CSV export                   |
| ✅ **Test Results**                | Runs `pytest` in a subprocess and shows every pass/fail live                                                              |

Every algorithm also has a **"How it works"** panel, so the app doubles as a teaching tool.

---

## 🚀 Quick start

> Requires **Python 3.11 or newer** (check with `py --version` on Windows, `python3 --version` elsewhere).

### Windows, one click

Double-click **`run.bat`**. It creates the virtual environment on first run, installs the packages and opens the app at <http://localhost:8501>. Keep the window open while you use the app.

### Manual setup

<details open>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
cd cryptoshield
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

If PowerShell blocks `activate`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use `cmd` with `.venv\Scripts\activate.bat`.

</details>

<details>
<summary><b>macOS / Linux</b></summary>

```bash
cd cryptoshield
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

</details>

The browser opens at <http://localhost:8501>.

### Useful commands

```bash
python -m pytest -v            # run all 96 tests
python -m ai.train_model       # retrain the password model and print metrics
python -m ai.dataset           # export the generated dataset to ai/password_dataset.csv
```

> **Note:** `ai/model.joblib` is pre-trained. If your scikit-learn version differs from the one that saved it, the app retrains automatically on first start (about 3 seconds) and saves a compatible file.

---

## 🧱 Architecture

```mermaid
flowchart LR
    UI["Streamlit GUI<br/>app.py + views/"] --> CORE["core/<br/>crypto engine"]
    UI --> AI["ai/<br/>ML models"]
    UI --> THEME["ui/<br/>design system"]
    AI -. "password strength<br/>warning" .-> AES["core/aes_module.py"]
    CORE --> TESTS["tests/<br/>96 pytest cases"]
    AI --> TESTS
```

```
cryptoshield/
├── app.py                  # entry point, grouped sidebar navigation
├── run.bat                 # one-click launcher for Windows
├── views/                  # one Streamlit script per page (deliberately not "pages/")
├── core/                   # crypto engine: no GUI code, fully unit-tested
│   ├── classical.py        # Caesar, Vigenère, Playfair + step traces
│   ├── aes_module.py       # AES-256-GCM + PBKDF2, text and file container format
│   ├── rsa_module.py       # RSA keys, OAEP, PSS, hybrid
│   ├── hashing.py          # SHA family, HMAC, constant-time verify, avalanche
│   ├── cryptanalysis.py    # brute force, frequency analysis, IoC, Vigenère crack
│   ├── benchmark.py        # performance measurements
│   └── errors.py           # user-safe exception types
├── ai/
│   ├── vocab.py            # built-in word / common-password lists
│   ├── dataset.py          # labelled password generator
│   ├── features.py         # 18 features + crack-time estimate + tips
│   ├── train_model.py      # Random Forest training and evaluation
│   ├── predictor.py        # load model, analyse, generate passwords
│   ├── phishing.py         # bonus message classifier
│   ├── model.joblib        # pre-trained password model
│   └── phishing_model.joblib
├── ui/                     # theme, guilloché patterns, friendly errors, cached models
├── static/                 # bundled fonts and generated SVG patterns
├── tests/                  # pytest suite
├── assets/                 # logo and mark
└── .streamlit/config.toml  # "Intaglio" theme: ink blue, brass, bundled fonts
```

**App pages:** Dashboard · Classical Ciphers · Modern Crypto · Cryptanalysis Lab · AI Password Analyzer · Phishing Detector · Performance · Test Results · About & Credits

---

## 🧠 Machine Learning models

CryptoShield ships with **two independent ML models**, both trained and evaluated inside the repo.

|                    | 🔑 Password Strength Model                                   | 🎣 Phishing Detector _(bonus)_                                |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------- |
| **Task**           | Classify a password as Weak / Medium / Strong                | Classify a message as Legitimate / Spam / Phishing            |
| **Algorithm**      | Random Forest (200 trees)                                    | TF-IDF + Logistic Regression                                  |
| **Training data**  | 9,000 generated passwords (`ai/dataset.py`)                  | Synthetic message templates (`ai/phishing.py`)                |
| **Explainability** | 18-feature breakdown, tips, crack-time estimate              | Word-level contribution (coefficient × TF-IDF weight)         |
| **Safety net**     | Compared against a rule-based baseline                       | Rule-based red flags can override the verdict to _Suspicious_ |
| **Accuracy**       | ≈ 99.9% on generated test split (optimistic)                 | ≈ 95% on 22 hand-written messages                             |
| **Saved model**    | `ai/model.joblib`                                            | `ai/phishing_model.joblib`                                    |
| **Integration**    | Wired into AES: warns before encrypting with a weak password | Standalone page                                               |

---

## 🤖 The AI Password Analyzer

The model is not a black box. Every step is in the repo and reproducible.

| Step           | File                     | What happens                                                                                                                                             |
| -------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Data        | `ai/dataset.py`          | 9,000 passwords generated from labelled recipes that copy real habits. No download needed; a fixed seed makes it reproducible.                           |
| 2. Features    | `ai/features.py`         | 18 features: length, character classes, entropy, repeats, sequences, keyboard walks, dictionary words (after undoing leetspeak), years, trailing digits. |
| 3. Training    | `ai/train_model.py`      | Random Forest, 200 trees, 75/25 stratified split. Reports accuracy, precision, recall, F1 and the confusion matrix against a rule-based baseline.        |
| 4. Inference   | `ai/predictor.py`        | Confidence = share of tree votes. Crack time is estimated from attacker-aware bits at 10¹⁰ guesses/s.                                                    |
| 5. Crypto link | `views/modern_crypto.py` | The AES tab calls the same model and warns before a weak password is used.                                                                               |

**Why it beats simple rules:** `P@ssw0rd` _looks_ complex, so a rule-based checker rates it **Medium**. The model undoes the leetspeak, finds the dictionary word and rates it **Weak**.

| Password               | Rule-based baseline | CryptoShield model |
| ---------------------- | ------------------- | ------------------ |
| `P@ssw0rd`             | Medium              | **Weak**           |
| `Summer2024!`          | Medium              | **Medium**         |
| A generated passphrase | Strong              | **Strong**         |

> Baseline vs model accuracy on the generated test split: ≈ 74% vs ≈ 99.9%. See [Known limitations](#-known-limitations) for why the second number is optimistic.

---

## 🛡️ Security design

- **Authenticated encryption.** AES-GCM rejects both a wrong password and modified data at the tag check, and no plaintext is released.
- **Header is authenticated.** Iterations, salt and nonce are bound as associated data (AAD), so the container cannot be downgraded. Format: `CSH1 | iterations | salt | nonce | ciphertext+tag`.
- **Fresh key and nonce every time.** Random salt and random nonce on every encryption, so nonce reuse never occurs.
- **No textbook RSA.** OAEP for encryption and PSS for signatures, never raw RSA or PKCS#1 v1.5. Messages over 190 bytes use hybrid RSA + AES.
- **Proper randomness and comparison.** `os.urandom` / `secrets` for randomness, `hmac.compare_digest` for digests.
- **Nothing persisted.** Passwords and keys stay in session memory; nothing is logged or written to disk by the app.
- **Safe model loading.** Only the project's own `.joblib` files are loaded, since pickles can execute code.
- **Safe HTML.** Anything that can originate from a user or a model is escaped with `html.escape` before display.
- **Friendly failures.** One error handler turns every exception into a clear message, so users never see a stack trace.

> ⚠️ Classical ciphers are for teaching only. The Cryptanalysis Lab breaks them on purpose.

---

## 🧪 Testing

**96 tests in 6 files** (`tests/`):

- **Known vectors:** NIST SHA-256/512, RFC 4231 HMAC, textbook Vigenère and Playfair examples
- **Round trips** for every cipher and mode
- **Failure cases:** wrong password, wrong RSA key, flipped bits in ciphertext / tag / salt / header, invalid Base64, bad files, non-numeric shift, empty input, oversized RSA message, wrong passphrase
- **ML thresholds:** accuracy floor, obvious weak and strong passwords

Run them from the terminal with `python -m pytest -v`, or press **Run all tests** on the _Test Results_ page.

---

## 🎨 Design: "Intaglio"

The look is inspired by **security printing**. The ink-blue paper, brass line-work and the rosette on the dashboard echo the _guilloché_ patterns on banknotes and passports, which exist because they are hard to forge: the same job as authenticated encryption and signatures.

- Patterns are **drawn with math**, not downloaded: each ring is a family of polar curves `r(θ) = R + a·sin(nθ + φ)`, and shifting the phase for every copy weaves the lines into a rope.
- Status "seals": green = verified, amber = caution, red = rejected, plus a rubber-stamp verdict for AI results.
- Two typefaces bundled in `static/fonts` so the app works **offline**: Schibsted Grotesk (interface) and JetBrains Mono (ciphertext, keys, digests).

---

## ⚠️ Known limitations

- The password model's test split comes from the **same generator** as its training data, so the 99.9% accuracy is optimistic. The vocabulary is small, so passphrases made of words outside it are treated as random.
- The phishing model is trained on synthetic templates. A separate hand-written set of 22 messages gives a more honest estimate of about **95%**.
- Crack-time figures are order-of-magnitude estimates for an offline attack at 10¹⁰ guesses per second.
- This is an **educational toolkit**, not a production security product. Do not rely on it to protect real secrets without an independent review.

---

## 🙏 Credits and inspiration

These two open-source projects inspired the **feature checklist only**. No code, file structure, function names, text or UI layout was reused; the architecture, dataset generator, feature set and interface here are original.

- **[LearnCrypt](https://github.com/kamezamw/learncrypt)** by kamezamw
- **[password-strength-ml](https://github.com/abdulkadri05/password-strength-ml)** by abdulkadri05

Bundled fonts: [Schibsted Grotesk](static/fonts/LICENSE-SchibstedGrotesk.txt) and [JetBrains Mono](static/fonts/LICENSE-JetBrainsMono.txt), both under the SIL Open Font License 1.1.

---

<div align="center">

**CryptoShield v1.0** · Built with Python, Streamlit, `cryptography` and scikit-learn

_Keys and passwords live only in session memory. Nothing is written to disk._

</div>
