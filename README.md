titre ProManager

prérequis (Python, venv)

lancement : py app_v1.py

contrôles : py verification_v1.py

NB : données en mémoire, aucune persistance

conservation de app.py comme V0 de comparaison

## TP 4 — ProManager V2

- Lancement : `python -m promanager.console` depuis la racine du dépôt.
- Base SQLite : `promanager.sqlite3` à la racine (ignorée par Git, régénérée au lancement).
- Essai après redémarrage : la demande #2 « demande de voyage » (priorité Haute) est retrouvée avec son statut et son responsable après relance.

## Module 4 — ProManager V3 (API FastAPI)

### 1. Initialiser la base
```bash
python -m promanager.console
(Quitter avec 0 une fois la base initialisée)

2. Démarrer le serveur
bash
python -m uvicorn promanager.api:app --reload

3. Accéder à l'application
Documentation Swagger : http://127.0.0.1:8000/docs

Page web de suivi : http://127.0.0.1:8000/

