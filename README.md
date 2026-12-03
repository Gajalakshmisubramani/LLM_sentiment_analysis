# AI Customer Feedback Analyzer

A Streamlit application that analyzes customer-review sentiment using a Hugging Face Transformers sentiment-analysis pipeline. It supports both individual review analysis and batch analysis from a CSV file.

## Features

- Analyze one customer review at a time
- Upload a CSV containing a `review` column
- Predict positive or negative sentiment
- Display model confidence as a percentage
- View batch results in an interactive table
- Count total, positive, and negative reviews

## Technologies Used

- Python
- Streamlit
- Hugging Face Transformers
- PyTorch
- Pandas

## Project Structure

```text
LLM_sentiment_analysis/
├── app.py
├── sample_reviews.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```powershell
git clone https://github.com/Gajalakshmisubramani/LLM_sentiment_analysis.git
cd LLM_sentiment_analysis
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running the Application

```powershell
python -m streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## Using the Application

### Analyze a Single Review

1. Enter a customer review in the text box.
2. Select **Analyze**.
3. View the sentiment label and confidence score.

<img width="378" height="185" alt="Screenshot 2026-12-03 131413" src="https://github.com/user-attachments/assets/d6b9cde1-e844-40de-b353-8f33de3f9b88" />


### Analyze Reviews from CSV

1. Select **Browse files** in the CSV upload section.
2. Upload a CSV file containing a column named `review`.
3. Review the results table and sentiment totals.

An example CSV file is included as `sample_reviews.csv`.

## CSV Format

```csv
review
The product quality is excellent and delivery was very fast.
I am disappointed because my order arrived late.
```

The column name must be exactly `review`.

<img width="418" height="418" alt="Screenshot 2026-12-03 131403" src="https://github.com/user-attachments/assets/2aee74fc-f929-4b75-9dc9-deb756d54c44" />

## How It Works

1. Streamlit collects user input or reads an uploaded CSV file.
2. The Hugging Face `sentiment-analysis` pipeline loads the default sentiment model.
3. Reviews are sent to the model for prediction.
4. The app extracts the sentiment label and confidence score.
5. Positive results are identified by labels beginning with `POS`, and negative results by labels beginning with `NEG`.

The Streamlit resource cache retains the pipeline after it is loaded, avoiding repeated model initialization.

## Stop the Application

Press `Ctrl+C` in the terminal.

To deactivate the virtual environment:

```powershell
deactivate
```


