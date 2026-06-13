# Voice Review Assistant

An AI-powered voice transcription assistant developed for automotive VR review environments using Python and OpenAI Whisper.

---

# Overview

Engineering design reviews often involve lengthy discussions, issue tracking, and decision-making sessions.

Traditionally, review notes were captured manually, resulting in:

- Lost observations
- Incomplete documentation
- Missing action items
- Reduced traceability

This project automates the review documentation process by recording engineering discussions and generating searchable transcripts using OpenAI Whisper.

---

# Problem Statement

During automotive VR reviews:

1. Engineers discuss issues
2. Feedback is given verbally
3. Notes are manually captured
4. Important information may be missed

Manual documentation slows reviews and creates inconsistencies.

---

# Solution

The Voice Review Assistant automatically:

- Detects active microphones
- Records review discussions
- Saves audio files
- Transcribes speech using OpenAI Whisper
- Stores transcripts with scene references
- Creates searchable review records

---

# Workflow

```text
Engineer Discussion
          │
          ▼
Audio Capture
          │
          ▼
WAV File Generation
          │
          ▼
OpenAI Whisper
          │
          ▼
Speech-to-Text
          │
          ▼
Transcript Generation
          │
          ▼
Review Documentation
```

---

# Key Features

## Automatic Microphone Detection

- Detects active input devices
- Selects valid recording source automatically

## Live Audio Monitoring

- Real-time audio level monitoring
- Pause and resume support
- Recording status feedback

## AI-Powered Transcription

- OpenAI Whisper integration
- Automated speech-to-text conversion
- Local processing

## Scene-Aware Storage

Generated files include:

- Scene name
- Timestamp
- Audio recording
- Transcript

## Automated Documentation

Creates:

- Review transcripts
- Searchable records
- Meeting documentation

---

# Technologies

| Technology | Purpose |
|------------|----------|
| Python | Core Development |
| OpenAI Whisper | Speech Recognition |
| SoundDevice | Audio Capture |
| NumPy | Audio Processing |
| SciPy | WAV File Generation |
| FFmpeg | Audio Backend |
| Autodesk VRED | Review Environment |

---

# Engineering Applications

- Automotive Design Reviews
- VR Validation Sessions
- Design Feedback Collection
- Review Documentation
- Engineering Knowledge Capture

---

# Example Output

```text
Scene: U171

Reviewer:
The steering wheel position needs adjustment.

Reviewer:
The mirror visibility is partially blocked.

Reviewer:
Seat height appears correct.
```

---

# Future Improvements

- GPT-powered review summaries
- Automatic action item extraction
- Speaker identification
- Sentiment analysis
- RAG-based transcript search
- LangChain integration
- CrewAI workflow automation

---

# Author

Praveen Mark

Automation Engineer | XR Developer | AI Workflow Automation