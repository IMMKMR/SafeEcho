# SafeEcho Backend (MumbaiHacks)

This repository contains the backend logic and the Streamlit prototype for SafeEcho, an AI-powered guardian against deepfakes and digital scams.

## Project Structure

- **Safe Echo/**: Contains the main Streamlit application and core logic.
  - `app.py`: The entry point for the Streamlit app.
  - `guardian.py`: Core logic for audio/text analysis and scam detection.
  - `db.py`: Simple JSON-based database for storing alerts.
  - `requirements.txt`: Python dependencies.

## Setup

### Prerequisites
- Python 3.9+
- `pip`

### Installation

1.  **Clone the Repository** (if you haven't already):
    ```bash
    git clone <repository-url>
    cd SafeEcho-Backend-Web-Simulation
    ```

2.  **Install Dependencies**:
    Navigate to the `Safe Echo` directory:
    ```bash
    cd "Safe Echo"
    pip install -r requirements.txt
    ```

    > **Note for Windows Users**: If you encounter issues installing `pyaudio`, you may need to install it manually using `pip install pipwin && pipwin install pyaudio` or download the appropriate `.whl` file. However, standard `pip install` usually works for modern Python versions.

    > **Note for macOS Users**: You may need to install `flac` for audio processing:
    > ```bash
    > brew install flac
    > ```


## Usage

### Running the Streamlit App
This launches the mobile prototype simulation.

```bash
cd "Safe Echo"
python -m streamlit run app.py
```

Access the app at `http://localhost:8501`.

## Features
- **Simulation Hub**: Trigger fake calls and SMS to test the system.
- **Live Audio Analysis**: Real-time transcription and scam detection.
- **Caregiver Dashboard**: View alerts and blocked threats.

## Troubleshooting
- **Audio Transcription Errors**: Ensure `flac` is installed and the `speech_recognition` library is correctly configured (see Setup step 3).
- **Port Conflicts**: If port 8501 is busy, Streamlit will automatically try the next available port (8502, etc.).
