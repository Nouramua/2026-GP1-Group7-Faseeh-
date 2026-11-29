# Faseeh (فصيح) — Arabic Text Readability Classification & Simplification

## Getting Started
The website source code is in the `website/` folder. Follow the setup steps in
[`website/README.md`](website/README.md).

## Introduction
Much of the written Arabic content available today is too complex for a large group of readers, including school students, non-native speakers, and people with reading difficulties. Faseeh addresses this by combining two NLP tasks in one pipeline:

1. **Readability classification** — predicts how difficult an Arabic sentence is (levels 1–4).
2. **Text simplification** — rewrites a sentence so it is easier to understand.

```
Arabic text → Readability Classifier → Text Simplifier → Simplified text
```

The goal is to give students, educators, and general readers a tool that can assess and reduce the linguistic complexity of Arabic text.

## Technologies Used
- **Language:** Python 3
- **Environment:** Google Colab (Jupyter notebooks)
- **Classical ML:** scikit-learn (TF-IDF, SVM, Random Forest, Decision Tree, XGBoost)
- **Deep Learning:** MSE Regression, Weighted Cross-Entropy, CORAL

## Faseeh Website — Release 1
Faseeh (فصيح) is a website that shows how difficult an Arabic text is to read and simplifies it to an easier level.

**Release 1 includes:**
- Create an account, log in, log out and reset a forgotten password (Firebase)
- My Account: change email and delete the account
- «نقطة» (Nuqta) help on every page
- The Workspace: analysis and simplification are shown with **sample results**; the AI models are not connected yet (Release 2)

**Built with:** React + TypeScript (frontend), PHP 8.2+ (backend), Firebase Authentication and Cloud Firestore.

For the full setup, run and test steps, see [`website/README.md`](website/README.md).
