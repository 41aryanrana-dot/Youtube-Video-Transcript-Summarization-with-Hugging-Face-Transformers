# YouTube Video Transcript Summarizer

A Python-based application that automatically extracts transcripts from YouTube videos and generates concise summaries using Hugging Face Transformers.

## Features

* Extract transcripts from YouTube videos
* Process and clean transcript text
* Generate AI-powered summaries
* Uses Hugging Face Transformers for Natural Language Processing
* Supports long video transcripts through text chunking

## Technologies Used

* Python
* Hugging Face Transformers
* youtube-transcript-api
* NLP (Natural Language Processing)

## How It Works

1. The user provides a YouTube video URL or video ID.
2. The application extracts the video's transcript using `youtube-transcript-api`.
3. The transcript is processed and cleaned.
4. The Hugging Face summarization model generates a concise summary.
5. The summarized output is displayed to the user.

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/youtube-video-transcript-summarizer.git
```

Install the required dependencies:

```bash
pip install transformers youtube-transcript-api torch
```

## Usage

Run the Python script:

```bash
python summarizer.py
```

Enter the YouTube video URL or video ID when prompted.

## Project Workflow

```text
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Preprocessing
      ↓
Hugging Face Transformer Model
      ↓
Generated Summary
```

## Future Improvements

* Support multiple languages
* Allow users to download summaries
* Add keyword extraction
* Generate timestamp-based summaries

## Author

ARYAN SINGH RANA

