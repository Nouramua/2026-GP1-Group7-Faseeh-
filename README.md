# Faseeh (فصيح) — Arabic Text Readability Classification & Simplification

## Getting Started
The website source code is in the `website/` folder. See [How to Launch](#how-to-launch) below, or
[`website/README.md`](website/README.md) for the full setup.

## Introduction
Much of the written Arabic content available today is too complex for a large group of readers, including school students, non-native speakers, and people with reading difficulties. Faseeh addresses this by combining two NLP tasks in one pipeline:

1. **Readability classification** — predicts how difficult an Arabic sentence is (levels 1–4).
2. **Text simplification** — rewrites a sentence so it is easier to understand.

```
Arabic text → Readability Classifier → Text Simplifier → Simplified text
```

The goal is to give students, educators, and general readers a tool that can assess and reduce the linguistic complexity of Arabic text.

## Technologies Used
- **Models:** Python 3, Google Colab (Jupyter notebooks)
- **Classical ML:** scikit-learn (TF-IDF, SVM, Random Forest, Decision Tree, XGBoost)
- **Deep Learning:** MSE Regression, Weighted Cross-Entropy, CORAL
- **Website:** React + TypeScript (frontend), PHP 8.2+ (backend), Firebase Authentication and Cloud Firestore

## Repository Structure
| Folder | Contents |
|---|---|
| `Data/` | Prepared BAREC dataset (ZIP) |
| `Notebooks/Classification/` | Preprocessing and classification notebooks |
| `website/` | Faseeh website source code (frontend, backend, tests) |

## Faseeh Website — Release 1
Faseeh (فصيح) is a website that shows how difficult an Arabic text is to read and simplifies it to an easier level.

**Release 1 includes:**
- Create an account, log in, log out and reset a forgotten password (Firebase)
- My Account: change email and delete the account
- «نقطة» (Nuqta) help on every page
- The Workspace: analysis and simplification are shown with **sample results**; the AI models are not connected yet (Release 2)

## How to Launch

**Notebooks:** open any notebook in `Notebooks/Classification/` with Google Colab, upload the dataset from `Data/`, and run all cells.

**Website** (needs Node.js 20+, PHP 8.2+, Composer 2 and a Firebase project):

1. Install:
   ```bash
   cd website/frontend && npm ci
   cd ../backend && composer install
   cp .env.example .env
   ```
2. In `website/backend/.env`, set `FIREBASE_PROJECT_ID` and `FIREBASE_CREDENTIALS`.
3. Run in two terminals:
   ```bash
   # Terminal 1
   cd website/backend && php -S 127.0.0.1:8080 -t public public/index.php

   # Terminal 2
   cd website/frontend && npm run dev
   ```
4. Open http://localhost:5173 in your browser.

Full setup (Firebase steps, tests, troubleshooting): [`website/README.md`](website/README.md).
