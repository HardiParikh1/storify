# Storify

Music suggestions for your social media stories. Upload a photo, and Storify **detects the emotion or action in it** and recommends songs that match the mood.

## How it works

1. **Upload a photo** and choose a mode: *Tune into my Emotions* or *Tune into my Actions*
2. **Pick a language** for the songs: English, Hindi or Tamil
3. **A CNN reads the image**
   - **Emotions:** 7 classes (happy, sad, angry, fear, surprise, disgust, neutral), trained on FER-2013
   - **Actions:** 15 classes (running, dancing, eating, texting…), trained on the HAR dataset
4. **Songs are matched using Spotify audio features**
   - Emotions are matched on **valence** (how happy a song sounds, 0 to 1)
   - Actions are grouped into **high, medium and low intensity** and matched on **energy**
5. **Top 10 songs** are returned

## Results

- Emotion model accuracy improved from **40% to 67%** over the baseline
- Best on *happy* (F1 0.87); *fear* was the hardest class (F1 0.43)

## Tech

Python · Flask · TensorFlow/Keras · CNNs · Spotify Web API (Spotipy) · pandas · HTML/CSS/JS

## Project structure

```
app.py               Flask backend: prediction + song matching
frontend/            web UI
models/              trained models (download link inside)
notebooks/           energy analysis of action playlists
experiments/         early image-captioning approach (Flickr8k)
docs/                final report, presentation, baseline results
```

## Run it locally

```bash
pip install -r requirements.txt
cp .env.example .env     # add your Spotify API credentials
# download the models into models/ (see models/README.md)
python app.py
```

Then open http://localhost:5000

> **Note:** Spotify has since restricted its audio-features endpoint for new apps, so song matching may need an older API key or an alternative source of valence/energy data.

## Docs

- [Final report](docs/Storify_Report.pdf)
- [Presentation](docs/Storify_Presentation.pdf)

---

Built as a course project (Information Retrieval) at IIIT Delhi.
