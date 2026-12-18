# Moodline: Emotion Detection with Deep Learning

A web-based NLP project that predicts the emotion expressed in a piece of text. I built Moodline to put what I learned about text preprocessing, sequence models, and API development into a working application, from model inference to a simple browser interface.

The project uses a trained **Bidirectional GRU (BiGRU)** model with a **FastAPI** backend and a frontend made with **HTML, CSS, and JavaScript**.

## What it does

- Accepts text through a simple web interface.
- Preprocesses and tokenizes the text before passing it to the model.
- Predicts an emotion and returns a confidence score.
- Displays prediction results and class probabilities in the interface.
- Provides API endpoints for prediction and checking service health.

The model is designed around six emotion categories: **sadness, joy, love, anger, fear, and surprise**.

## Tech stack i used

- **Python** for model inference and backend logic
- **TensorFlow / Keras** for the deep learning model
- **BiGRU** for learning patterns from token sequences in both directions
- **FastAPI** for serving predictions as an API
- **HTML, CSS, JavaScript** for the user interface

## How the model works

1. **Preprocessing:** Input text is cleaned before being passed to the tokenizer.
2. **Tokenization:** The saved tokenizer converts words into integer sequences.
3. **Padding:** Sequences are padded or truncated to a fixed length of 50 tokens.
4. **BiGRU inference:** The saved neural network processes the sequence and produces scores for the emotion classes.
5. **Prediction:** The backend selects the highest-scoring class and sends the result to the frontend.

The repository includes the notebook used during development (`Untitled4.ipynb`). It can be used to explore the training workflow and model experimentation.

> **Model quality:** This is a learning project and predictions are not always accurate, including on some straightforward examples. I am currently checking class-label mapping, consistency between training and inference preprocessing, and validation performance. Confidence scores should not be treated as guarantees of correctness.

## Project structure

```text
NLP_DL_proj/
├── main.py                  # FastAPI app and prediction logic
├── Artifacts/
│   ├── BiGRU_Model.keras    # Saved model
│   └── tokenizer.pkl        # Saved tokenizer
├── static/
│   ├── index.html           # Frontend markup
│   ├── style.css            # Styling
│   └── script.js            # Browser interactions and API requests
├── Untitled4.ipynb          # Development / training notebook
├── requirements.txt         # Python dependencies
├── .python-version          # Python version for compatible hosting (if present)
└── README.md
```

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/UtsavSrivastava0503/Deep_Learning_NLP_Sentimental_Analysis_project.git
cd Deep_Learning_NLP_Sentimental_Analysis_project
```

### 2. Create a virtual environment

Use **Python 3.11**, which is the version I used for the working local setup.

**Windows (PowerShell):**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

**macOS / Linux:**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### 3. Open the app

Once the console reports that the application has started and its model files have loaded, open:

- **Web interface:** http://127.0.0.1:8000/
- **Interactive API docs:** http://127.0.0.1:8000/docs
- **Health endpoint:** http://127.0.0.1:8000/health

The saved model and tokenizer must be present at the paths used in `main.py` for startup to succeed.

## API example

**Endpoint:** `POST /predict`

Request body:

```json
{
  "text": "I am feeling happy today"
}
```

The API returns a predicted emotion, a confidence score, and class probabilities. Actual output depends on the saved model and its training-label mapping.

## What I learned

Building Moodline helped me connect several topics that I had studied separately: NLP preprocessing, sequence padding, recurrent neural networks, saving and loading Keras models, REST APIs, and frontend/backend integration. It also showed me why model evaluation matters beyond getting a web app to run successfully.

## Next improvements

- Verify the exact class-index mapping used during model training.
- Keep the training and inference text-processing pipelines identical.
- Evaluate predictions with a confusion matrix and per-class metrics.
- Improve error handling, testing, and deployment readiness.

## Author

**Utsav Srivastava**  
GitHub: [@UtsavSrivastava0503](https://github.com/UtsavSrivastava0503)
