# Prompt Engineering — Activité Pratique N°1

**Cours** : Agentic AI – Multi Agent Systems
**École** : ENSET - Université Hassan II de Casablanca
**Niveau** : Master M2

---

## 📁 Structure du Projet

```
sma-21/
├── .venv/                  ← environnement virtuel (généré par uv)
├── data/                   ← dossier données
├── models/                 ← dossier modèles
├── .env                    ← clés API
├── .gitignore
├── pyproject.toml          ← dépendances du projet (uv)
├── uv.lock                 ← versions exactes des dépendancesgit
├── README.md
├── sma.ipynb               ← notebook principal
├── sa.ipynb                ← use case Sentiment Analysis
├── evaluation_sa.png       ← graphique résultats IMDB
└── evaluation_emotion.png  ← graphique résultats Emotion
```

---

## 📓 Notebooks

| Notebook | Contenu |
|---|---|
| `sma.ipynb` | Tiktoken · OpenAI · Ollama · Groq · Postman · Text-to-Image · Vision · ABSA |
| `sa.ipynb` | Use Case IMDB : Métriques · Dataset · Zero-Shot · Few-Shot · CoT · Evaluation + Application Emotions |

---

## ⚙️ Prérequis

- Python 3.11+
- uv installé
- PyCharm (ou VS Code)
- Clés API : OpenAI et/ou Groq

---

## 🚀 Installation

### 1. Installer uv (si pas encore installé)
```bash
# Windows
C:\Users\<username>\AppData\Local\Programs\Python\Python313\Scripts\pip install uv
```

### 2. Créer l'environnement virtuel
```bash
uv venv
```

### 3. Activer l'environnement
```bash
# Windows
.venv\Scripts\activate
```

### 4. Installer les dépendances
```bash
uv sync
```

---

## 🔑 Configuration des Clés API

### 1. Créer le fichier `.env`
```bash
cp .env.example .env
```

### 2. Remplir les clés
```env
OPENAI_API_KEY=sk-proj-...
GROQ_API_KEY=gsk_...
```

### Obtenir les clés

| Plateforme | Lien | Prix |
|---|---|---|
| **OpenAI** | https://platform.openai.com/api-keys | Payant |
| **Groq** | https://console.groq.com/keys | **Gratuit** |
| **Ollama** | https://ollama.ai | **Gratuit (local)** |

---

## 🦙 Ollama (LLMs en Local)

```bash
# Installer depuis https://ollama.ai puis :
ollama pull llama3.2       # modèle texte
ollama pull llava          # modèle vision
ollama ls                  # voir les modèles installés
```

---

## 📦 Dépendances

| Librairie | Rôle |
|---|---|
| `langchain` | Framework LLMs |
| `langchain-openai` | Intégration OpenAI |
| `langchain-groq` | Intégration Groq |
| `langchain-ollama` | Intégration Ollama local |
| `tiktoken` | Tokenizer OpenAI |
| `datasets` | Chargement datasets HuggingFace |
| `pandas` / `numpy` | Manipulation de données |
| `scikit-learn` | `train_test_split`, `f1_score` |
| `matplotlib` | Graphiques |
| `tqdm` | Barre de progression |
| `python-dotenv` | Chargement variables `.env` |
| `session-info` | Versions des librairies |

---

## 📊 Résultats

### IMDB Sentiment Analysis
![Evaluation SA](evaluation_sa.png)

### Emotion Detection
![Evaluation Emotion](evaluation_emotion.png)

---

## 🛠️ Ouvrir dans PyCharm

1. **File** → **Open** → sélectionner le dossier `sma-21`
2. Ouvrir `sma.ipynb` → **Select Kernel** → `.venv`
3. Exécuter les cellules avec `Shift + Enter`