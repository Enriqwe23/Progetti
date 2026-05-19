# 🤸 Prog Ginnastica

> **Muoviti meglio, con intelligenza** — a personalized gymnastics rehabilitation and training platform powered by collaborative filtering.

A full-stack web application that recommends tailored exercises to gymnasts based on their training history, injury profile, and peer feedback data. The system continuously learns from user sessions to refine its suggestions over time.

-----

## ✨ Features

- **Smart Exercise Recommendations** — collaborative filtering (KNN-based) that matches you with exercises that worked for similar athletes
- **Initial Assessment Wizard** — collects injury history, pain levels, training background, and goals
- **Interactive Dashboard** — view recommended exercises, track your todo list, and log training notes
- **Session Feedback Loop** — rate each exercise on utility, perceived difficulty, and post-session pain; the model re-trains automatically
- **Animated Landing Page** — slick Italian-language UI with custom CSS animations

-----

## 🛠️ Tech Stack

### Frontend

|Tool            |Version|Purpose                |
|----------------|-------|-----------------------|
|React           |19     |UI framework           |
|React Router DOM|7      |Client-side routing    |
|Vite            |8      |Build tool & dev server|
|Tailwind CSS    |4      |Utility-first styling  |

### Backend

|Tool        |Purpose                                             |
|------------|----------------------------------------------------|
|Flask       |REST API server                                     |
|Flask-CORS  |Cross-origin resource sharing                       |
|pandas      |CSV dataset I/O                                     |
|NumPy       |Numerical operations                                |
|scikit-learn|KNN collaborative filtering, preprocessing pipelines|

### Data

Three CSV datasets drive the recommender:

|File                          |Description                                                               |
|------------------------------|--------------------------------------------------------------------------|
|`dataset/utenti_dataset.csv`  |User profiles (age, training history, injury type/zone, pain levels)      |
|`dataset/esercizi_dataset.csv`|Exercise catalogue (name, body zone, goal, difficulty, apparatus)         |
|`dataset/feedback_dataset.csv`|Session feedback (utility rating, post-session pain, perceived difficulty)|

-----

## 📁 Project Structure

```
prog_ginnastica/
├── backend/
│   ├── app.py                    # Flask REST API
│   ├── collaborative_filtering.py # KNN recommender engine
│   └── requirements.txt
├── dataset/
│   ├── utenti_dataset.csv
│   ├── esercizi_dataset.csv
│   └── feedback_dataset.csv
├── src/
│   ├── api/
│   │   ├── exercises.json        # Local exercise catalogue (frontend cache)
│   │   ├── feedback.js
│   │   ├── notes.js
│   │   ├── todolist.js
│   │   └── userData.js
│   ├── components/               # Reusable UI components
│   │   ├── ButtonSelector.jsx
│   │   ├── Card.jsx
│   │   ├── CheckboxGroup.jsx
│   │   ├── ExerciseFeedbackForm.jsx
│   │   ├── InputField.jsx
│   │   ├── LikertScale.jsx
│   │   ├── Navbar.jsx
│   │   ├── PinkBlueButton.jsx
│   │   └── SectionTitle.jsx
│   ├── pages/
│   │   ├── Landing.jsx
│   │   ├── Dashboard.jsx
│   │   ├── InitialAssessment.jsx
│   │   ├── RecommendedExercises.jsx
│   │   └── TrainingNotes.jsx
│   ├── services/
│   │   ├── apiClient.js          # Axios/fetch wrapper
│   │   ├── recommender.js        # Client-side fallback recommender
│   │   ├── exerciseService.js
│   │   ├── feedbackService.js
│   │   ├── noteService.js
│   │   ├── todoService.js
│   │   └── userService.js
│   ├── styles/
│   │   ├── dashboard.css
│   │   └── landing.css
│   ├── App.jsx
│   └── main.jsx
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

-----

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **Python** ≥ 3.10
- `pip` and a virtual environment tool of your choice

-----

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/prog_ginnastica.git
cd prog_ginnastica
```

### 2. Start the Backend

```bash
cd backend

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the Flask server (default: port 5000)
python app.py
```

The API will be available at `http://localhost:5000`.

### 3. Start the Frontend

In a separate terminal, from the project root:

```bash
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.

> Vite is configured to proxy all `/api/*` requests to `http://127.0.0.1:5000`, so the frontend and backend communicate automatically during development.

-----

## 🔌 API Reference

All endpoints are served by the Flask backend at port 5000. The frontend proxies them through Vite under `/api/*`.

### `GET /health`

Returns the current status of the recommender engine.

**Response**

```json
{ "status": "ok" }
```

-----

### `POST /recommend`

Generate a ranked list of exercise recommendations for a user.

**Request body**

```json
{
  "eta": 22,
  "storico_allenamenti": "artistico",
  "tipo_infortunio": "distorsione",
  "zona_dolore": "caviglia",
  "percezione_attuale": 2,
  "allowed_goals": ["mobilità", "forza"]
}
```

**Response** — array of up to 10 recommendations

```json
[
  {
    "exercise_id": "42",
    "exercise_name": "Mobilizzazione caviglia",
    "score": 0.87,
    "avg_utility": 4.2,
    "positive_feedback_count": 31,
    "compatible_difficulty": true,
    "zone_match": true,
    "expected_benefit": "riduzione dolore",
    "rationale": "Alta utilità percepita da atleti con profilo simile"
  }
]
```

-----

### `POST /users`

Register a new user profile and append it to the dataset. The recommender is automatically retrained.

**Request body** — initial assessment form fields (injury type, zones, training hours, apparatus, pain levels, etc.)

**Response**

```json
{ "message": "User saved", "user_id": "123" }
```

-----

### `POST /feedback`

Submit session feedback for a completed exercise. Triggers recommender retraining.

**Request body**

```json
{
  "userId": "123",
  "exerciseId": "42",
  "session": 1,
  "utility": 4,
  "pain": 1,
  "difficulty": 3
}
```

**Response**

```json
{ "message": "Feedback saved", "feedback_id": 456 }
```

-----

## 🧠 How the Recommender Works

The collaborative filtering engine (`backend/collaborative_filtering.py`) follows these steps:

1. **Feature Engineering** — user profiles are encoded with a `ColumnTransformer`: categorical fields (injury type, sport category, apparatus) use one-hot encoding; numeric fields (age, pain scores, training hours) are standardized. Pain descriptions can be free-text (e.g. “dolore lieve”) and are mapped to a 0–4 scale before processing.
1. **KNN Search** — a `NearestNeighbors` model (default `k=15`) finds the most similar existing users in the training set.
1. **Exercise Scoring** — for each candidate exercise, a composite score is computed from:
- Average utility rating from similar users
- Number of positive feedback instances
- Difficulty compatibility with the new user’s profile
- Body zone match with the user’s injury/pain zone
1. **Hot Reload** — every time a new user is registered or feedback is submitted, the recommender automatically re-fits on the updated CSVs.

-----

## 🗺️ App Flow

```
Landing Page
    ↓  "Prova ora"
Initial Assessment  →  POST /users
    ↓
Dashboard
    ├── Recommended Exercises  →  POST /recommend
    │       └── Exercise Feedback Form  →  POST /feedback
    ├── Training Notes
    └── Todo List
```

-----

## 🧪 Development Notes

- **Linting:** `npm run lint` runs ESLint with the React Hooks and React Refresh plugins.
- **Build:** `npm run build` produces a production bundle in `dist/`.
- **Preview:** `npm run preview` serves the production build locally.
- The frontend includes a **client-side recommender fallback** (`src/services/recommender.js`) using cosine similarity, used when the backend is unavailable.

-----

## 📄 License

This project is unlicensed — all rights reserved to the author. Contact the repository owner for usage permissions.