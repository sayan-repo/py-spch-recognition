# Python-Based Speech Recognition System

### Project Summary

This project implements a versatile speech recognition system in Python, leveraging the **Google Speech Recognition API**. It is designed to convert spoken language from various audio sources into text. The system showcases three distinct functionalities: real-time transcription from a microphone, transcription from audio files, and an effective method for processing long audio recordings by breaking them into smaller, manageable chunks.

---

### Core Functionalities & Technical Implementation

1.  **Real-Time Speech Recognition from Microphone (`app.py`)**

    This component captures live audio input from a microphone and transcribes it into text in real-time. A key feature of this module is its ability to handle environmental noise.

    * **Methodology**: The script uses the `SpeechRecognition` library to access the microphone. It includes an initial phase where it listens to the ambient noise for one second (`recognizer.adjust_for_ambient_noise`) to calibrate and improve transcription accuracy by distinguishing speech from background sounds.

2.  **Transcription from Local Audio Files (`app_audio.py`)**

    This script is designed to process and transcribe pre-recorded audio files (e.g., `.wav` format). It demonstrates the core capability of converting saved audio data into text.

    * **Methodology**: The `AudioFile` class from the `SpeechRecognition` library is used to open and process the local audio file. The entire file is then sent to the Google Speech Recognition API for a full transcription.

3.  **Transcription of Long Audio Files (`long_audio.py`)**

    To address the challenge of transcribing long audio recordings without overwhelming the API, this module implements a "split-and-conquer" strategy. It systematically breaks down a large audio file into smaller segments based on silences.

    * **Methodology**: The script leverages the `pydub` library to handle audio manipulation.
        * First, the `AudioSegment.from_mp3` function loads the audio file.
        * Next, `split_on_silence` is used to intelligently chunk the audio, ensuring that words are not cut off.
        * Each chunk is then exported as a temporary `.wav` file and processed individually by the speech recognition API, making the transcription of large files both efficient and manageable.

