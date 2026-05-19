# 🤸 Prog Ginnastica

> **Muoviti meglio, con intelligenza** — una piattaforma personalizzata per la riabilitazione e l’allenamento ginnastico, basata su filtraggio collaborativo.

Un’applicazione web full-stack che consiglia esercizi su misura alle ginnaste in base alla loro storia di allenamento, al profilo infortuni e ai feedback dei pari. Il sistema impara continuamente dalle sessioni degli utenti per affinare i suggerimenti nel tempo.

-----

## ✨ Funzionalità

- **Raccomandazioni intelligenti** — filtraggio collaborativo (basato su KNN) che abbina l’utente agli esercizi che hanno funzionato per atleti con profilo simile
- **Valutazione iniziale guidata** — raccoglie storia infortuni, livelli di dolore, background di allenamento e obiettivi
- **Dashboard interattiva** — visualizza gli esercizi consigliati, gestisci la lista attività e annota le note di allenamento
- **Loop di feedback per sessione** — valuta ogni esercizio per utilità, difficoltà percepita e dolore post-sessione; il modello si ri-allena automaticamente
- **Landing page animata** — interfaccia curata con animazioni CSS personalizzate

-----

## 🛠️ Stack Tecnologico

### Frontend

|Strumento       |Versione|Scopo                  |
|----------------|--------|-----------------------|
|React           |19      |Framework UI           |
|React Router DOM|7       |Routing lato client    |
|Vite            |8       |Build tool e dev server|
|Tailwind CSS    |4       |Stile utility-first    |

### Backend

|Strumento   |Scopo                                       |
|------------|--------------------------------------------|
|Flask       |Server REST API                             |
|Flask-CORS  |Gestione CORS                               |
|pandas      |Lettura/scrittura dataset CSV               |
|NumPy       |Operazioni numeriche                        |
|scikit-learn|KNN collaborativo, pipeline di preprocessing|

### Dati

Tre dataset CSV alimentano il motore di raccomandazione:

|File                          |Descrizione                                                                            |
|------------------------------|---------------------------------------------------------------------------------------|
|`dataset/utenti_dataset.csv`  |Profili utente (età, storico allenamenti, tipo/zona infortunio, livelli di dolore)     |
|`dataset/esercizi_dataset.csv`|Catalogo esercizi (nome, zona corporea, obiettivo, difficoltà, attrezzo)               |
|`dataset/feedback_dataset.csv`|Feedback delle sessioni (utilità percepita, dolore post-sessione, difficoltà percepita)|

-----

## 📁 Struttura del Progetto

```
prog_ginnastica/
├── backend/
│   ├── app.py                    # API REST Flask
│   ├── collaborative_filtering.py # Motore di raccomandazione KNN
│   └── requirements.txt
├── dataset/
│   ├── utenti_dataset.csv
│   ├── esercizi_dataset.csv
│   └── feedback_dataset.csv
├── src/
│   ├── api/
│   │   ├── exercises.json        # Catalogo esercizi locale (cache frontend)
│   │   ├── feedback.js
│   │   ├── notes.js
│   │   ├── todolist.js
│   │   └── userData.js
│   ├── components/               # Componenti UI riutilizzabili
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
│   │   ├── apiClient.js          # Wrapper per le chiamate HTTP
│   │   ├── recommender.js        # Motore di raccomandazione client-side (fallback)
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

## 🚀 Avvio Rapido

### Prerequisiti

- **Node.js** ≥ 18
- **Python** ≥ 3.10
- `pip` e un gestore di ambienti virtuali

-----

### 1. Clona il repository

```bash
git clone https://github.com/<tuo-username>/prog_ginnastica.git
cd prog_ginnastica
```

### 2. Avvia il Backend

```bash
cd backend

# Crea e attiva un ambiente virtuale
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Installa le dipendenze
pip install -r requirements.txt

# Avvia il server Flask (porta predefinita: 5000)
python app.py
```

L’API sarà disponibile su `http://localhost:5000`.

### 3. Avvia il Frontend

In un terminale separato, dalla radice del progetto:

```bash
npm install
npm run dev
```

L’app sarà disponibile su `http://localhost:5173`.

> Vite è configurato per fare da proxy a tutte le richieste `/api/*` verso `http://127.0.0.1:5000`, quindi frontend e backend comunicano automaticamente in fase di sviluppo.

-----

## 🔌 Riferimento API

Tutti gli endpoint sono serviti dal backend Flask sulla porta 5000. Il frontend li raggiunge tramite il proxy Vite sotto `/api/*`.

### `GET /health`

Restituisce lo stato attuale del motore di raccomandazione.

**Risposta**

```json
{ "status": "ok" }
```

-----

### `POST /recommend`

Genera una lista ordinata di esercizi consigliati per un utente.

**Corpo della richiesta**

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

**Risposta** — array di massimo 10 raccomandazioni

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

Registra un nuovo profilo utente e lo aggiunge al dataset. Il motore di raccomandazione viene ri-addestrato automaticamente.

**Corpo della richiesta** — campi del modulo di valutazione iniziale (tipo infortunio, zone, ore di allenamento, attrezzo, livelli di dolore, ecc.)

**Risposta**

```json
{ "message": "User saved", "user_id": "123" }
```

-----

### `POST /feedback`

Invia il feedback di sessione per un esercizio completato. Innesca il ri-addestramento del motore.

**Corpo della richiesta**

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

**Risposta**

```json
{ "message": "Feedback saved", "feedback_id": 456 }
```

-----

## 🧠 Come Funziona il Motore di Raccomandazione

Il motore di filtraggio collaborativo (`backend/collaborative_filtering.py`) segue questi passaggi:

1. **Feature Engineering** — i profili utente vengono codificati tramite un `ColumnTransformer`: i campi categorici (tipo infortunio, categoria sportiva, attrezzo) usano la one-hot encoding; i campi numerici (età, punteggi di dolore, ore di allenamento) vengono standardizzati. Le descrizioni del dolore possono essere testo libero (es. “dolore lieve”) e vengono mappate a una scala 0–4 prima dell’elaborazione.
1. **Ricerca KNN** — un modello `NearestNeighbors` (default `k=15`) trova gli utenti esistenti più simili nel set di addestramento.
1. **Punteggio degli esercizi** — per ogni esercizio candidato viene calcolato un punteggio composito a partire da:
- Utilità media valutata dagli utenti simili
- Numero di feedback positivi
- Compatibilità della difficoltà con il profilo del nuovo utente
- Corrispondenza della zona corporea con la zona di dolore/infortunio
1. **Ricarica automatica** — ogni volta che viene registrato un nuovo utente o inviato un feedback, il motore si ri-addestra automaticamente sui CSV aggiornati.

-----

## 🗺️ Flusso dell’Applicazione

```
Landing Page
    ↓  "Prova ora"
Valutazione Iniziale  →  POST /users
    ↓
Dashboard
    ├── Esercizi Consigliati  →  POST /recommend
    │       └── Form Feedback Esercizio  →  POST /feedback
    ├── Note di Allenamento
    └── Lista Attività
```

-----

## 🧪 Note per lo Sviluppo

- **Linting:** `npm run lint` esegue ESLint con i plugin React Hooks e React Refresh.
- **Build:** `npm run build` produce un bundle di produzione nella cartella `dist/`.
- **Anteprima:** `npm run preview` serve localmente il build di produzione.
- Il frontend include un **motore di raccomandazione client-side di fallback** (`src/services/recommender.js`) basato sulla similarità del coseno, utilizzato quando il backend non è raggiungibile.

-----

## 📄 Licenza

Questo progetto non è rilasciato sotto alcuna licenza open source — tutti i diritti sono riservati all’autore. Contatta il proprietario del repository per i permessi d’uso.