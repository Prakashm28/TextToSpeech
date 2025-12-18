## Project Overview

This project extends the Piper Text-to-Speech (TTS) system with a
personalization engine that learns user-specific speaking patterns,
prosody (stress & pitch), and emotional delivery.

The system consists of:
- Dataset Analysis Pipeline (Task 1)
- Personalization Engine (Task 2)
- Integrated Personalized TTS System (Task 3)

## Extended System Integration (Task 3)

The personalization engine is integrated into the Piper TTS pipeline.
User audio is analyzed to extract speaking style, prosody, and emotion,
which are stored as a personalized voice profile and applied during
speech synthesis.

## Usage Examples

### Train Personalized Voice Model
```bash
python src/main.py --train --audio data/user_audio/
