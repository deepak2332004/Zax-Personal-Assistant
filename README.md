# Zax — Voice-Controlled Personal Assistant

A desktop voice assistant written in Python. It greets you, speaks the current time/date
and system stats, answers Wikipedia queries aloud, tells jokes, takes screenshots,
and can search the web — all from spoken commands.

## Features

- Speech-to-text (`SpeechRecognition`, Google Web Speech API, `en-in`) and text-to-speech (`pyttsx3`)
- Time, date, CPU and battery status on request (`psutil`)
- Wikipedia summaries spoken aloud (`wikipedia`)
- Web search in Chrome, screenshots (`pyautogui`), logout
- Random jokes (`pyjokes`)

## Tech stack

Python · `speech-recognition` · `pyttsx3` · `wikipedia` · `psutil` · `pyautogui` · `pyjokes`

## Run locally

```bash
git clone https://github.com/deepak2332004/Zax-Personal-Assistant.git
cd Zax-Personal-Assistant
pip install SpeechRecognition pyttsx3 wikipedia psutil pyautogui pyjokes
python ZAX.py
```

> Requires a microphone and an internet connection (speech recognition).
> The screenshot path in `ZAX.py` is a hardcoded Windows path — update it for your machine.
