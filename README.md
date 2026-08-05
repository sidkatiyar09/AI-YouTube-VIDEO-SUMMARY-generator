# AI YouTube Video Summary

A beginner-friendly Python project that extracts the transcript from a YouTube video and summarizes it using a locally running Ollama AI model.

## How the Project Works

The program follows these steps:

1. Takes a YouTube video URL.
2. Extracts the video ID from the URL.
3. Downloads the available YouTube transcript.
4. Extracts the text from each transcript segment.
5. Joins all transcript segments into one string.
6. Sends the transcript to Ollama.
7. Generates and displays a short AI summary.

## Technologies Used

* Python
* Jupyter Notebook
* JetBrains DataSpell
* YouTube Transcript API
* Requests
* Ollama
* Qwen 2.5

## Project Structure

```text
AI YT VIDEO SUMMARY/
├── AI YOUTUBE VIDEO SUMMARY.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Requirements

Before running this project, install:

* Python
* DataSpell or Jupyter Notebook
* Ollama

Install the required Python packages:

```bash
pip install requests youtube-transcript-api
```

## Install the Ollama Model

Download the Qwen model:

```bash
ollama pull qwen2.5:0.5b
```

Check whether the model is installed:

```bash
ollama list
```

Start the Ollama server:

```bash
ollama serve
```

Ollama should run at:

```text
http://localhost:11434
```

## Usage

Open the notebook:

```text
AI YOUTUBE VIDEO SUMMARY.ipynb
```

Enter a YouTube URL:

```python
yt_url = "https://www.youtube.com/watch?v=BK4Am44bbuQ"
```

Run all notebook cells.

The program will:

* Extract the video ID
* Retrieve the transcript
* Send the transcript to Ollama
* Print the AI-generated summary

## Main Functions

### `get_vid_id(yt_url)`

Extracts the video ID from a normal or shortened YouTube URL.

Example:

```text
https://www.youtube.com/watch?v=BK4Am44bbuQ
```

Extracted ID:

```text
BK4Am44bbuQ
```

### `get_transcript(video_id)`

Retrieves the transcript segments and extracts the text from each segment.

```python
text_parts = []

for segment in transcript:
    text_parts.append(segment.text)

text = " ".join(text_parts)
```

### `ai_summarize(transcript)`

Sends the transcript to the local Ollama API and returns an AI-generated summary.

## Common Errors

### Invalid video ID

The YouTube Transcript API requires only the video ID, not the complete URL.

Incorrect:

```python
api.fetch("https://www.youtube.com/watch?v=BK4Am44bbuQ")
```

Correct:

```python
api.fetch("BK4Am44bbuQ")
```

### Ollama connection error

Make sure the URL is written correctly:

```python
ollama_url = "http://localhost:11434/api/generate"
```

Also make sure Ollama is running.

### Model not found

Install the model:

```bash
ollama pull qwen2.5:0.5b
```

The Python model name must exactly match the name displayed by:

```bash
ollama list
```

## Limitations

* The video must have accessible captions or subtitles.
* The program summarizes transcript text, not visual content.
* Summary quality depends on transcript quality and the Ollama model.
* Private, unavailable, or restricted videos might not work.

## Privacy

The summary is generated locally through Ollama. The transcript is sent to the Ollama server running on your own computer.

## Author

Siddharth Katiyar
