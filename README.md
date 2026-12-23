# SafeEcho

A prototype that warns older people about scam calls and messages, explains the danger in plain words and alerts a caregiver.

Built by a team in 24 hours at **MumbaiHacks 2025**.

## What it does

- **Checks messages** with a text model trained on scam and normal examples.
- **Checks calls** by turning speech into text, translating it to English and running the same model.
- **Adjusts to who is calling.** Unknown numbers are treated more strictly than saved contacts, to avoid false alarms.
- **Explains each warning simply**, so the person knows why something looks wrong.
- **Shows a caregiver dashboard**, with a simulator that sends fake calls and texts to test it.

## Results

Call and web text model, on text samples kept out of training (20% random split):

| Measure | Result |
|---|---|
| Trained on / tested on | 4,739 / 1,185 samples |
| Accuracy | 97% |
| Scams caught | 92% (119 of 129) |
| Safe messages wrongly flagged | 2% (23 of 1,056) |

## Limits

- **There is no real deepfake detection.** That step is a placeholder: audio is flagged when its words look like a scam.
- The model learned mostly from English text. It has not been tested on Hindi or Hinglish scams.
- It is a hackathon prototype, not a finished safety product.

## What's inside

| Folder | What it is |
|---|---|
| `SafeEcho-Web-Simulation` | Streamlit app: call and message simulator, live audio check, caregiver dashboard |
| `SafeEcho-Mobile-Simulation` | FastAPI server with a phone-style web page |

## Run it

Web version:

```bash
cd "SafeEcho-Web-Simulation/Safe Echo"
pip install -r requirements.txt
python -m streamlit run app.py
```

Mobile version:

```bash
cd SafeEcho-Mobile-Simulation
pip install -r requirements.txt
python -m uvicorn backend.app:app --reload
```

## Made with

Python, scikit-learn, Streamlit, FastAPI, SpeechRecognition
