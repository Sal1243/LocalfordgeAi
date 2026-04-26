# LocalForge AI

LocalForge AI is an offline-first AI project starter that helps you showcase Machine Learning, Deep Learning, and local LLM app ideas in one portfolio-ready repository.

This repo includes:

- A polished frontend landing page and project explorer
- A Python ML backend that classifies project ideas into `ML`, `Deep Learning`, `LLM App`, or `Deployment`
- A local training script so you can retrain the classifier offline after setup
- Clear documentation for install, run, and GitHub Pages deployment

## Why This Is A Strong GitHub Project

- It looks like a real product, not just a code dump
- It combines frontend + Python + ML in one repo
- It is easy to demo locally
- It has room to grow into a real offline AI assistant
- It shows practical engineering, documentation, and deployment thinking

## Main Idea

You type a project idea into the web app, for example:

- `build an offline chatbot using llama`
- `train a deep learning image classifier`
- `deploy my static portfolio using github pages`

The local Python model analyzes the text and returns:

- The likely project type
- A confidence score
- Suggested next steps

This is a simple but real ML workflow:

1. Train a text classification model with Python
2. Save the model locally
3. Run a local web app
4. Use the UI to interact with the model

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Python, Flask
- ML: scikit-learn, pandas, joblib
- Deployment: GitHub Pages for the static frontend/docs

## Project Structure

```text
.
|-- app.py
|-- train_model.py
|-- requirements.txt
|-- index.html
|-- style.css
|-- script.js
|-- README.md
|-- .gitignore
|-- data/
|   `-- project_prompts.csv
`-- models/
```

## Offline Use

This project is designed for offline use after the initial setup.

- After you install Python packages once, the backend can run locally without internet
- The training dataset is stored locally in `data/project_prompts.csv`
- The saved model is stored locally in `models/intent_model.joblib`
- The frontend can also be opened as a static page

Important:

- GitHub Pages can host the frontend and docs for free
- GitHub Pages cannot run Python or ML inference
- The full AI features run locally on your machine

## 1. How To Install

### Step 1: Install Python

Install Python 3.10 or newer from:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

During installation, make sure you enable:

- `Add Python to PATH`

### Step 2: Download Or Clone The Project

If using Git:

```powershell
git clone https://github.com/YOUR-USERNAME/localforge-ai.git
cd localforge-ai
```

If you are not using Git yet:

1. Download the ZIP from GitHub
2. Extract it
3. Open the folder in your terminal

### Step 3: Create A Virtual Environment

```powershell
python -m venv .venv
```

### Step 4: Activate The Virtual Environment

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On Command Prompt:

```powershell
.venv\Scripts\activate
```

### Step 5: Install The Packages

```powershell
pip install -r requirements.txt
```

## 2. How To Run The Project Step By Step

### Step 1: Train The ML Model

Run:

```powershell
python train_model.py
```

What this does:

- Loads the local dataset from `data/project_prompts.csv`
- Trains a text classifier
- Saves the model into the `models` folder

Expected output:

```text
Model trained and saved to: ...\models\intent_model.joblib
```

### Step 2: Start The Web App

Run:

```powershell
python app.py
```

Expected output will look similar to:

```text
* Running on http://127.0.0.1:5000
```

### Step 3: Open The App In Your Browser

Visit:

[http://127.0.0.1:5000](http://127.0.0.1:5000)

### Step 4: Test A Few Project Ideas

Try example prompts like:

- `build an offline llm chatbot for study notes`
- `train a cnn for leaf disease prediction`
- `deploy my static docs on github pages`

### Step 5: Update The Dataset If You Want Better Results

Open:

[`data/project_prompts.csv`](C:/Users/acer/Documents/Codex/2026-04-26/summarize-ci-failures-and-flaky-tests/data/project_prompts.csv)

Add more examples, then retrain:

```powershell
python train_model.py
```

## 3. How To Use This Repo For ML, Deep Learning, And LLM Growth

### Option A: Machine Learning Project

Use the current repo as-is and expand it with:

- More dataset examples
- Better labels
- Model evaluation
- Accuracy reporting
- Confusion matrix

### Option B: Deep Learning Upgrade

Create new files like:

- `train_dl.py`
- `inference_dl.py`
- `datasets/`

Then connect the UI to image or audio prediction flows.

Good examples:

- Image classifier
- Sentiment analysis
- OCR model
- Speech emotion detector

### Option C: Local LLM App Upgrade

To make this into a real offline LLM app later, connect:

- Ollama
- llama.cpp
- Mistral or Llama GGUF models
- Local document folders for retrieval

Possible additions:

- Local PDF chat
- Offline note summarizer
- Personal coding assistant
- Private AI tutor

Important note:

- This repo currently gives you the project structure and ML workflow
- It does not claim to train a full large language model from scratch
- A true LLM from scratch needs far more data and compute
- The practical next step is local inference or fine-tuning

## 4. How To Deploy To GitHub Free Domain

GitHub gives you a free site URL like:

`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

For this project, GitHub Pages should be used for:

- Landing page
- Portfolio docs
- Screenshots
- Project explanation

The Python backend will still run locally.

### Step 1: Create A New GitHub Repository

Example name:

- `localforge-ai`

### Step 2: Push The Code

```powershell
git init
git add .
git commit -m "Initial commit for LocalForge AI"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/localforge-ai.git
git push -u origin main
```

### Step 3: Open GitHub Pages Settings

1. Go to your repository on GitHub
2. Open `Settings`
3. Open `Pages`
4. Under `Build and deployment`, choose:
   `Deploy from a branch`
5. Choose:
   - Branch: `main`
   - Folder: `/root`
6. Save

### Step 4: Wait For The Site To Publish

GitHub will give you a link like:

`https://YOUR-USERNAME.github.io/localforge-ai/`

### Step 5: Update Asset Paths If Needed

This project uses simple local files in the root, so GitHub Pages deployment stays straightforward.

### Step 6: Add A Strong Repository Description

Suggested repo description:

`Offline-first AI project starter with a local Python ML backend and GitHub Pages frontend.`

## 5. Recommended GitHub Portfolio Setup

To make this look even better on your profile:

1. Add 2-3 screenshots of the interface
2. Pin this repository on your GitHub profile
3. Add topics such as:
   - `machine-learning`
   - `deep-learning`
   - `python`
   - `flask`
   - `offline-ai`
   - `github-pages`
4. Add a short demo GIF later

## 6. Future Roadmap

- Add model evaluation metrics to the UI
- Add a local document uploader
- Add an Ollama integration for offline LLM chat
- Add a mobile-friendly PWA version
- Add a React or Next.js frontend later

## License

Open for personal learning, portfolio use, and customization.
