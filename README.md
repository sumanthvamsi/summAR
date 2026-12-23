# Summ-AR: Patient–Doctor Call Summarisation

Summ-AR turns recorded patient–doctor calls into short, readable summaries. A user uploads an audio or video recording and the app transcribes it, summarises the conversation and pulls out the key points.

This work received the **Best Paper Award (Academic) at the NCMLAI 2023 conference**.

## What it does

- **Speech to text:** transcribes the call with OpenAI Whisper, including automatic language detection and translation to English.
- **Summarisation:** generates a dialogue summary with a fine-tuned BART model (Hugging Face Transformers), with an adjustable summary length.
- **Key points:** extracts top keywords (RAKE) and key sentences (word embeddings + cosine similarity).
- **Sentiment:** scores the overall tone of the conversation on a 1–10 scale (NLTK VADER).
- **Translation:** translates the summary into other languages.
- **Storage:** uploads and retrieves files from AWS S3 (Boto3).
- **Web app:** Django front end for uploading audio/video and viewing results.

## Results

BART fine-tuned on 1,200 patient–doctor call transcripts reached a **ROUGE-L of 46.25**, outperforming Pegasus and T5-large on the same data.

## Tech stack

Python · Django · Hugging Face Transformers (BART) · OpenAI Whisper · NLTK · gensim · scikit-learn · AWS S3 (Boto3) · HTML/CSS

## Project structure

```
apps/home/
  speech.py, detection.py   # Whisper transcription and language detection
  summary.py, f_summary.py  # BART summarisation
  keywords.py               # RAKE keyword extraction
  keysentences.py           # key sentence extraction (embeddings + cosine similarity)
  sentiment.py              # VADER sentiment score
  final_translate.py        # summary translation
  cloud_upload.py, cloud_retrieve.py  # AWS S3 upload and retrieval
  views.py                  # Django views
```

## Run locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

AWS credentials are read from environment variables and are not included in this repository.

## Author

Sumanth Vamsi Mannapalla. Master of Data Science (RMIT University).
