**Awetales Unified Neural Pipeline**

Author: Chebrolu Chaithanya Kumar

Purpose: Technical Task for Awetales Campus Drive — Unified Neural Pipeline Challenge

**Objective**

This project implements a Target Speaker Diarization and Automatic Speech Recognition (ASR) system capable of:

Separating a target speaker’s voice from a multi-speaker audio mixture using a short reference clip.

Performing speaker diarization, transcription, and punctuation restoration.

Supporting both offline batch processing and streaming mode.

Producing structured JSON outputs containing speaker labels, timestamps, and transcriptions.

**Project Structure**

Awetales-Unified-Neural-Pipeline/

│

├── src/                      # Source modules (ASR, Diarization, Separation, etc.)

├── examples/                 # Example input/output audio files

│   ├── jackhammer.wav

│   ├── harvard.wav

│   └── out/

│

├── simple_pipeline.py        # Main pipeline runner

├── requirements.txt          # Dependencies

├── NOTES.md                  # Implementation notes


├── README.md                 # Project documentation

└── .gitignore                # Git ignore rules

**Input and Output**

Input Files:

mixture_audio.wav → Multi-speaker recording

target_sample.wav → 3–10 sec reference clip of the target speaker

Output Files:

target_speaker.wav → Cleaned, separated target voice

diarization.json → Structured JSON transcript

Example JSON Output:

[

  {

    "speaker": "Target",
    
    "start": 0.45,
    
    "end": 5.62,
    
    "text": "Hello, how are you?",
    
    "confidence": 0.97
    
  },
  
  {
  
    "speaker": "Speaker_B",
    
    "start": 5.63,
    
    "end": 10.25,
    
    "text": "I'm doing well, thank you.",
    
    "confidence": 0.95
  }
  
]

Installation and Setup

1️) Clone the Repository

git clone https://github.com/2300033094/Awetales-Unified-Neural-Pipeline.git

cd Awetales-Unified-Neural-Pipeline


2️) Create and Activate Virtual Environment

python -m venv .venv
.\.venv\Scripts\activate


3️) Install Dependencies

pip install -r requirements.txt


4️)Install ffmpeg if not already installed

Windows: Download FFmpeg
 and add it to PATH.

Verify:

ffmpeg -version

Run the Pipeline

Example command:

python simple_pipeline.py --mix examples/jackhammer.wav --target examples/harvard.wav --out examples/out

**License**

This project is developed as part of the Awetales Campus Drive Technical Task  — 2025.

**Author**

Chebrolu Chaithanaya Kumar

Made with passion for clean AI pipelines.
