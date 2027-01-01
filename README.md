# AI Fake News Detector

A Flask web app that checks whether a news story is likely **real or fake**. It accepts pasted text, an article URL, or a screenshot and returns a verdict with a confidence score, a plain-English explanation, the signals behind the verdict, and links to related coverage.

> This is a helpful screening tool, not a fact-checking authority. Always confirm important news with trusted outlets.

---

## What it does

1. **Takes an input**
   - **Text:** paste a headline or article.
   - **URL:** the app downloads the page and extracts the article title and body.
   - **Image:** the app reads text from a screenshot with Tesseract OCR.
2. **Checks the wording** with a rule engine. It looks for sensational phrases, impossible or unrelated name pairs, celebrity death-hoax wording, excessive capitals or exclamation marks, and links to unknown domains.
3. **Classifies the article** with a RoBERTa fake-news model (`hamzab/roberta-fake-news-classification`).
4. **Finds related coverage** from Google News RSS and ranks it by semantic similarity to the story using `all-MiniLM-L6-v2`.
5. **Checks trusted-outlet corroboration.** Related results are matched against a list of outlets such as Reuters, AP, BBC, The Hindu, Indian Express, and PIB.
6. **Produces a result card** with:
   - verdict: `FAKE NEWS` or `REAL NEWS`
   - confidence score
   - summary of the analysed text
   - positive and risk signals
   - verified sources
   - related articles with source names and similarity scores

### How the score is calculated

The AI classifier gets **75%** weight and the rule engine gets **25%**. A strong rule-engine match (score 0.95 or more) overrides the result and forces a high fake score. Coverage from trusted outlets can pull the score toward real:

- 2 or more trusted outlets: the fake score is capped at 25.
- 1 trusted outlet: the fake score is reduced by 25 points.
- Related coverage exists but none is from a trusted outlet: the fake score increases by 10 points.

A final fake score of **65 or higher** gives the `FAKE NEWS` verdict. Every result includes an explanation, so the user can see why the app reached its answer.

---

## Tech stack

- **Backend:** Python, Flask, Flask-CORS
- **AI models:** Transformers (RoBERTa classifier), Sentence-Transformers (`all-MiniLM-L6-v2`)
- **Article extraction:** `newspaper3k`, `requests`
- **Related news:** Google News RSS through `feedparser`
- **Image text:** Pillow and Tesseract OCR (`pytesseract`)
- **Frontend:** single-page HTML/CSS/JavaScript interface served by Flask

---

## Project structure

```
AI-Fake-news-detection/
├── app.py              Main Flask app: analysis pipeline, OCR, scoring, routes
├── index.html          Browser UI for URL, text, and image analysis
├── bert_model.py       Earlier BERT classifier experiment
├── model.py            Earlier joblib model prototype
├── train_bert.py       Optional DistilBERT training script
├── requirements.txt    Core Python packages
└── README.md
```

`app.py` is the main application. The other Python files are experiments or training helpers and are not imported by `app.py`.

---

## Getting started

### Prerequisites

- Python 3.10 or newer
- Tesseract OCR installed on your system and available on `PATH`
  - Windows: install the Tesseract installer from UB Mannheim and add its folder to `PATH`
  - macOS: `brew install tesseract`
  - Ubuntu/Debian: `sudo apt install tesseract-ocr`
- Internet access for the first model download and for Google News lookups

### 1. Install Python packages

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install transformers torch sentence-transformers pillow pytesseract
```

`requirements.txt` lists the core web and article packages. The AI and OCR packages above are also needed by `app.py`.

### 2. Put the page in Flask's template folder

`app.py` calls `render_template("index.html")`. Create a `templates` folder and copy the page there:

```bash
mkdir templates
cp index.html templates/index.html
```

On Windows:

```powershell
mkdir templates
copy index.html templates\index.html
```

### 3. Run the app

```bash
python app.py
```

Open **http://localhost:5000**.

The first request loads the AI models from Hugging Face, so it can take a minute. Later runs use the local model cache.

### 4. Try it

1. Open the app in your browser.
2. Choose **URL**, **TEXT**, or **IMAGE**.
3. Paste a link, paste a news paragraph, or upload a screenshot with readable text.
4. Click the analyse button and read the verdict, explanation, signals, and related coverage.

---

## API routes

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Loads the web page |
| `POST` | `/analyze_text` | Analyses JSON `{ "text": "..." }` |
| `POST` | `/analyze_url` | Analyses JSON `{ "url": "https://..." }` |
| `POST` | `/analyze_image` | Analyses multipart form field `image` |

Each analysis route returns JSON with `success`, `verdict`, `score`, `title`, `summary`, `related_news`, `explanation`, `positive_signals`, `risk_signals`, and `sources`.

---

## Optional: train the DistilBERT model

`train_bert.py` trains a two-class DistilBERT model on `Fake.csv` and `True.csv`, then saves it to `bert_fake_news_model/`. The dataset files are not included in this repository because they are too large.

```bash
# Make sure Fake.csv and True.csv are in this folder
python train_bert.py
```

---

## Limitations

- The classifier was trained on an older, static dataset. It may misread recent true stories. Trusted-outlet corroboration is used to reduce this problem, but it cannot remove it.
- The rule engine uses fixed keywords and patterns. It can miss new slang, sarcasm, or context.
- Google News and model downloads need internet access. If related news is unavailable, the app says the verdict has lower confidence.
- OCR quality depends on image sharpness, language, and text size.
- The trusted-outlet list is hand-written. Outlets not on the list are not automatically fake.
- The app does not verify images or deepfakes. It only reads text from images.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| `TemplateNotFound: index.html` | Copy `index.html` into a `templates/` folder next to `app.py`. |
| OCR returns no text | Confirm Tesseract is installed and on `PATH`, and use a clear image with readable text. |
| Model loading takes a long time | First run downloads models. Wait for the message in the terminal. |
| No related news | Check internet access. Google News RSS may be blocked or rate-limited. |
| Port 5000 is already in use | Change `port=5000` near the bottom of `app.py`. |
