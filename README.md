# Research Assistant

Assistant de recherche IA avec interface Streamlit. Utilise le SDK OpenAI Agents pour chercher sur le web et dans un vector store.

## Installation

```bash
pip install -r requirements.txt
```

## Configuration

Creer un fichier `.env` avec :

```
OPENAI_API_KEY=ta-cle-api
vector_store_id=ton-vector-store-id
```

## Lancement

```bash
streamlit run app.py
```

## Fonctionnalites

- Recherche web via OpenAI Agents
- Recherche dans un vector store (documents uploades)
- Interface chat avec historique de conversation
- Activation/desactivation des sources de recherche

---

Projet du bootcamp Lonely Octopus - Semaine 2
