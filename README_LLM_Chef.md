# 🍳 Gordon RamsAI

> *"Finally, a recipe that doesn't make me want to cry."* — Gordon RamsAI

Progetto universitario per il corso di **LLM e Generative AI** — Università degli Studi di Torino.

Gordon RamsAI è un assistente culinario AI composto da due parti:
- **Parte 1:** Fine-tuning di T5-small su recipe summarization
- **Parte 2:** Pipeline Ollama con multiple strategie di prompting, esposta tramite Flask REST API e interfaccia React

**Autore:** Enrico [Cognome]

---

## 📁 Struttura del progetto

```
gordon_ramsai/
├── README.md
├── fine_tuning/
│   ├── dataset_exploration.py   # analisi e visualizzazione del dataset
│   ├── train.py                 # fine-tuning T5 con argomenti CLI
│   ├── eval_model.py            # valutazione ROUGE e confronto tra run
│   ├── data/
│   │   └── recipes.parquet      # ⚠️ da scaricare manualmente (vedi sotto)
│   └── results/
│       ├── length_distribution.png
│       ├── comparison.png
│       ├── run_01/
│       ├── run_02/
│       └── run_03/
└── ollama_pipeline/
    ├── chef_pipeline.py         # backend Flask
    ├── prompts.py               # definizione strategie di prompting
    └── requirements.txt
```

---

## ⚙️ Requisiti

### Hardware
- GPU NVIDIA con almeno 4GB VRAM (testato su GTX 1650 Ti)
- RAM: 8GB+

### Software
- Python 3.11+
- [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
- [Ollama](https://ollama.com) con modello `llama3.2`
- Node.js + npm (per il frontend React)

---

## 🚀 Installazione

### 1. Clona il repository

```bash
git clone https://github.com/TUO_USERNAME/gordon-ramsai.git
cd gordon-ramsai
```

### 2. Crea e attiva l'ambiente conda

```bash
conda create -n lab-llm python=3.11
conda activate lab-llm
```

### 3. Installa le dipendenze Python

```bash
# Dipendenze Parte 1
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install transformers datasets evaluate rouge_score accelerate matplotlib

# Dipendenze Parte 2
pip install -r ollama_pipeline/requirements.txt
```

### 4. Scarica il dataset

Il file `recipes.parquet` supera i 100MB e non può essere incluso nel repository. Scaricalo manualmente da:

```
https://huggingface.co/datasets/corbt/all-recipes/resolve/main/data/train-00000-of-00004-237b1b1141fdcfa1.parquet
```

Rinominalo in `recipes.parquet` e salvalo in `fine_tuning/data/`.

### 5. Installa e configura Ollama

```bash
# Scarica Ollama da https://ollama.com e installalo, poi:
ollama pull llama3.2
```

---

## 🧪 Parte 1 — Fine-tuning T5

### Esplorazione del dataset

```bash
cd fine_tuning
python dataset_exploration.py
```

Genera la distribuzione delle lunghezze input/target e salva il plot in `results/length_distribution.png`.

### Training

Il modello si addestra con iperparametri configurabili via CLI. Sono stati eseguiti tre run per confronto:

```bash
# Run 01 — configurazione base
python train.py --model t5-small --lr 3e-4 --batch 4 --epochs 3 --run_name run_01

# Run 02 — learning rate più conservativo
python train.py --model t5-small --lr 1e-4 --batch 4 --epochs 3 --run_name run_02

# Run 03 — batch ridotto, più epoche
python train.py --model t5-small --lr 3e-4 --batch 2 --epochs 5 --run_name run_03
```

**Iperparametri disponibili:**

| Parametro | Default | Descrizione |
|-----------|---------|-------------|
| `--model` | `t5-small` | Modello base (`t5-small` o `t5-base`) |
| `--lr` | `3e-4` | Learning rate |
| `--batch` | `4` | Batch size per device |
| `--epochs` | `3` | Numero di epoche |
| `--max_in` | `256` | Max token input |
| `--max_out` | `128` | Max token output |
| `--n_train` | `6000` | Numero di ricette da usare |
| `--run_name` | `run_01` | Nome della cartella di output |

### Valutazione

```bash
# Valuta un singolo run con esempi di input/output
python eval_model.py --run results/run_01 --n_examples 5

# Confronto ROUGE tra più run (genera comparison.png)
python eval_model.py --compare results/run_01 results/run_02 results/run_03
```

### Risultati

**Metriche ROUGE sui tre run:**

| Run | LR | Batch | Epochs | ROUGE-1 | ROUGE-2 | ROUGE-L |
|-----|----|-------|--------|---------|---------|---------|
| run_01 | 3e-4 | 4 | 3 | 0.2056 | 0.0595 | 0.1719 |
| run_02 | 1e-4 | 4 | 3 | 0.2044 | 0.0527 | 0.1672 |
| run_03 | 3e-4 | 2 | 5 | 0.2059 | 0.0617 | 0.1719 |

I tre run mostrano performance simili, a conferma della robustezza del modello rispetto alle variazioni di iperparametri. run_01 rappresenta il miglior compromesso tra tempo di training e performance. run_02 (LR più bassa) ottiene ROUGE-2 leggermente inferiore. run_03 (batch più piccolo, più epoche) pareggia run_01 con un training più lungo.

---

## 🤖 Parte 2 — Pipeline Ollama

### Avvio del backend

Assicurati che Ollama sia in esecuzione, poi:

```bash
ollama serve           # terminale 1
cd ollama_pipeline
python chef_pipeline.py   # terminale 2
```

Il backend parte su `http://localhost:5000`.

### Endpoints

| Metodo | Endpoint | Descrizione |
|--------|----------|-------------|
| `GET` | `/api/health` | Verifica stato Ollama e disponibilità del modello |
| `GET` | `/api/strategies` | Lista delle strategie di prompting disponibili |
| `POST` | `/api/recipe` | Genera una ricetta con la strategia scelta |

**Esempio chiamata:**

```bash
curl -X POST http://localhost:5000/api/recipe \
  -H "Content-Type: application/json" \
  -d '{"ingredients": ["eggs", "bacon", "pecorino", "pasta"], "strategy": "cot"}'
```

**Risposta:**

```json
{
  "response": "...",
  "strategy": "cot",
  "prompt_used": "...",
  "model": "llama3.2",
  "eval_count": 312
}
```

### Strategie di prompting

| ID | Nome | Descrizione |
|----|------|-------------|
| `zero_shot` | Zero-Shot | Nessun esempio, solo istruzione diretta. Usato come baseline. |
| `few_shot` | Few-Shot | Due esempi guidano il formato atteso (titolo, passaggi, chef's tip). |
| `cot` | Chain-of-Thought | Il modello ragiona sugli abbinamenti prima di proporre la ricetta. |

Tutte le strategie usano un **system prompt personalizzato** che definisce il personaggio di Gordon RamsAI: chef esperto, diretto, appassionato, che risponde nella lingua dell'utente.

### Avvio del frontend React

```bash
cd frontend
npm install
npm start
```

L'interfaccia sarà disponibile su `http://localhost:3000`.

---

## 📊 Dataset

**`corbt/all-recipes`** — ~530K ricette americane in formato Parquet.

La struttura originale contiene una colonna unica `input` con il testo completo della ricetta. Il preprocessing estrae tramite regex:
- **Titolo** → prima riga del testo
- **Ingredients** → sezione tra `Ingredients:` e `Directions:`
- **Instructions** → tutto dopo `Directions:`

Le coppie input/output per T5 vengono costruite così:
```
INPUT  → "summarize: <titolo>. Ingredients: <ingredienti>"
TARGET → "<istruzioni passo-passo>"
```

Viene usato un subset di 6.000 ricette con split 90/10 (seed=42).

---

## 🔧 Note tecniche

- **Mixed precision (fp16):** abilitato automaticamente su GPU per ridurre l'utilizzo di VRAM
- **Gradient accumulation:** configurato automaticamente (`8 // batch_size`) per simulare batch più grandi
- **Early stopping:** patience=2 epoche per evitare overfitting
- **Beam search:** `num_beams=4` durante la generazione per output più coerenti

---

## 📚 Riferimenti

- [T5: Exploring the Limits of Transfer Learning](https://arxiv.org/abs/1910.10683) — Raffel et al., 2020
- [HuggingFace Transformers](https://huggingface.co/docs/transformers)
- [Ollama](https://ollama.com)
- [ROUGE metric](https://huggingface.co/spaces/evaluate-metric/rouge)
- Dataset: [corbt/all-recipes](https://huggingface.co/datasets/corbt/all-recipes)
