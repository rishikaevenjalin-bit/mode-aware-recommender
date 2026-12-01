# 🎵 MusicIntent: Mode-Aware Music Recommendation

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Recommender](https://img.shields.io/badge/Recommender-Hybrid%20ALS%20%2B%20Content-8B5CF6)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)
![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E)
![Streamlit](https://img.shields.io/badge/Streamlit-Live%20App-FF4B4B?logo=streamlit&logoColor=white)

### 🌐 [Try the Live App →](https://musicintent.streamlit.app/)

**Most music recommenders ask "what do you like?" MusicIntent also asks "what do you need right now?"**

MusicIntent is a hybrid music recommender that adapts to a listener's **intent**. The same person gets three different, still-personal playlists depending on whether they want to **Focus**, get **Energy**, or find **Inspiration**.

*Final Year Project, BSc (Hons) Data Science, London Metropolitan University.*

---

## ✨ Features

- 🎯 **Three listening modes:** Focus, Energy and Inspiration
- 🧠 **Hybrid taste model:** collaborative filtering (ALS) + content-based audio similarity
- 🏆 **3-source acclaim score:** Grammy (30%) + Metacritic (40%) + Rolling Stone (30%) for 231 artists
- 💬 **LLM explanations:** Google Gemini explains *why* each song was recommended
- 👤 **User accounts:** sign up, stay logged in, and save liked songs on a My Account page
- 📊 **Feedback dashboard** for tracking user responses during the study
- 🎧 **Large catalogue:** 86,620 tracks from 31,297 artists

---

## 🧠 How It Works

```mermaid
flowchart LR
    U[👤 User listening history] --> CF[🤝 Collaborative filtering<br/>ALS]
    A[🎚️ Audio features] --> CB[🔊 Content-based<br/>cosine similarity]
    CF --> H[⚖️ Hybrid score<br/>150 candidates]
    CB --> H
    H --> M{🎯 Mode}
    M -- Focus --> F[Instrumental, acoustic,<br/>calm, low speech]
    M -- Energy --> E[High energy, tempo,<br/>positivity, danceability]
    M -- Inspiration --> I[Critically acclaimed<br/>artists]
    F --> R[🎵 Top 10 + Gemini explanations]
    E --> R
    I --> R
```

1. **Personal taste:** an ALS collaborative-filtering model learns from listening history, and a content model compares 7 audio features (danceability, energy, speechiness, acousticness, instrumentalness, valence, tempo).
2. **Hybrid candidates:** both scores are normalised and blended to produce 150 personalised candidate tracks.
3. **Mode re-ranking:** each mode re-ranks *the same personal pool*, so the music still fits the user's taste:

| Mode | What it rewards | Blend with taste |
|---|---|---|
| 🎧 **Focus** | Instrumentalness (+0.35), acousticness (+0.25), low energy (−0.25), low speechiness (−0.15) | 60% mode / 40% taste |
| ⚡ **Energy** | Energy (0.40), tempo (0.25), valence (0.25), danceability (0.10) | 60% mode / 40% taste |
| ✨ **Inspiration** | Critical acclaim score (Grammy, Metacritic, Rolling Stone) | 50% mode / 50% taste |

4. **Explanation:** Gemini generates a short, plain-English reason for each recommendation.

---

## 📊 Evaluation (60 users)

| Metric | Baseline | Focus | Energy | Inspiration |
|---|---|---|---|---|
| **Precision@10** | 0.465 | 0.267 | 0.217 | 0.285 |
| **Intra-list diversity** | 1.200 | 1.188 | 1.175 | 1.202 |
| **Mood-match (own target)** | — | **0.793** (vs 0.545 baseline) | **0.976** (vs 0.964 baseline) | — |

**What the results show:**
- ✅ **Modes deliver what they promise (RQ1).** Focus mode lifted mood-match from 0.545 to **0.793 (+0.25)**. Energy's lift is smaller because popular tracks already skew energetic, leaving little headroom.
- ✅ **Each mode creates a distinct experience (RQ2).** The same user gets three clearly different top-10 lists.
- ✅ **Acclaim drives discovery (RQ3).** In an ablation study, adding the acclaim score raised the average acclaim of the top 10 from 0.029 to 0.507, while the recommendations stayed within the user's taste.
- ✅ **No filter bubble.** Diversity stays stable across all modes.
- ⚖️ **An honest trade-off.** Precision@10 drops in the modes because they deliberately recommend *what fits the moment* rather than only what the user has played before.

<p align="center">
  <img src="results/eval_mood_match.png" width="32%" alt="Mood-match by mode">
  <img src="results/eval_precision.png" width="32%" alt="Precision@10 by mode">
  <img src="results/eval_diversity.png" width="32%" alt="Diversity by mode">
</p>

Statistical significance was tested with a **Wilcoxon signed-rank test** (`src/evaluation/significance.py`).

---

## 🛠️ Tech Stack

Python 3.12 · pandas · NumPy · scikit-learn · implicit (ALS) · Google Gemini API · SQLAlchemy · Supabase Postgres (SQLite locally) · Streamlit · Matplotlib

---

## 📁 Project Structure

```
mode-aware-recommender/
├── app.py                    # Streamlit app (landing, login, mix setup, results)
├── dashboard.py              # Feedback dashboard
├── components.py, mi.py,
│   styling.py, theme.py      # UI components and glass-style theme
├── src/
│   ├── recommender.py        # Hybrid candidate generation
│   ├── build_cf.py           # ALS collaborative filtering model
│   ├── build_content.py      # Audio-feature content model
│   ├── ranking/              # Focus, Energy and Inspiration re-rankers
│   ├── acclaim/              # 3-source acclaim score
│   ├── explanation/          # Gemini explanations
│   ├── evaluation/           # Precision, diversity, mood-match, ablation, significance
│   └── db/                   # Accounts and session storage
├── data/processed/           # Cleaned catalogue and acclaim scores
├── results/                  # Evaluation charts and findings
└── requirements.txt
```

---

## 🚀 Run It Locally

```bash
git clone https://github.com/rishikaevenjalin-bit/mode-aware-recommender.git
cd mode-aware-recommender
pip install -r requirements.txt
```

Create a `.env` file (or `.streamlit/secrets.toml`):

```
GEMINI_API_KEY=your_key_here
# Optional: a Postgres URL. Without it, the app uses a local SQLite file.
DATABASE_URL=your_database_url
```

Then start the app:

```bash
streamlit run app.py
```

---

## ⚠️ Limitations

- Evaluation is **offline** (60 users from listening data), not yet a large live user study
- Mode targets are based on domain knowledge and can be refined with more user feedback
- Acclaim data covers **231 artists**, so less-known artists can't be boosted in Inspiration mode
- Precision@10 rewards replaying known tracks, so it naturally favours the baseline over discovery

---

## 👩‍💻 Author

**Rishika Evenjalin Silva**, final-year BSc (Hons) Data Science, London Metropolitan University

🌐 [Portfolio](https://rishikasilva.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/rishika-evenjalin-silva-9352ab320/) · 💻 [GitHub](https://github.com/rishikaevenjalin-bit)
