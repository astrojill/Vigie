
# Radar IA

**Radar IA** est une application web de veille scientifique dédiée aux articles de recherche en intelligence artificielle publiés sur [arXiv](https://arxiv.org/).

Le projet vise à identifier les thèmes de recherche émergents, classer les articles pertinents et générer des synthèses quotidiennes et hebdomadaires en français pour faciliter la veille scientifique.

## Équipe

| Membre | Rôle |
| --- | --- |
| Philippe Peng | Chef de projet |
| Rémi Paillaud-Iwabuchi | Data / Machine Learning |
| Talulah Charles | Développement back-end |
| Kévin Nguyen | Développement front-end |

## Objectifs

Radar IA a pour objectif de simplifier le suivi des publications scientifiques en intelligence artificielle grâce à :

- La collecte quotidienne des nouveaux articles arXiv.
- Le regroupement des articles par thème à l'aide de techniques de topic modeling.
- La détection des thèmes de recherche en forte croissance.
- Le classement des articles par pertinence et popularité.
- La génération de synthèses quotidiennes et hebdomadaires en français.
- La consultation des articles originaux via leurs liens arXiv.
- La sauvegarde d'articles et l'authentification des utilisateurs.

### Périmètre

La première version se concentre sur les catégories arXiv suivantes :

- `cs.AI` — Artificial Intelligence
- `cs.LG` — Machine Learning
- `cs.CL` — Computation and Language
- `cs.CV` — Computer Vision

Le traitement porte sur les titres, les auteurs, les métadonnées et les résumés officiels (*abstracts*), sans analyse du texte intégral des PDF.

## Stack technique

Les technologies ci-dessous constituent la stack envisagée pour le projet. Les choix définitifs seront précisés au fur et à mesure du développement.

| Composant | Technologies envisagées | Utilisation |

| Front-end | React, TypeScript, Vite | Interface web et tableau de bord |
| Back-end | Python, FastAPI | API REST et logique métier |
| Base de données | PostgreSQL | Stockage des articles, thèmes, utilisateurs et favoris |
| Machine Learning | Sentence Transformers, BERTopic, scikit-learn | Embeddings, clustering et détection des thèmes |
| Collecte de données | API arXiv, Python | Récupération des publications scientifiques |
| Planification | APScheduler | Automatisation des traitements quotidiens |
| Versionnement | Git, GitHub | Collaboration et gestion du code |

La technologie utilisée pour générer les synthèses en français reste à définir.

## Architecture générale

L'application s'organise autour de quatre composants principaux :

1. **Front-end** : permet aux utilisateurs de consulter les articles, les tendances et les synthèses.
2. **Back-end** : expose l'API REST, gère les requêtes et coordonne les traitements.
3. **Base de données** : conserve les articles, les associations entre articles et thèmes, l'historique des tendances et les données utilisateurs.
4. **Module ML** : transforme les résumés en embeddings, regroupe les articles par thème et contribue à la détection des tendances émergentes.

Un processus planifié récupère quotidiennement les nouvelles publications depuis arXiv.

## Installation et lancement

### Prérequis

- Python 3.11 ou version compatible avec les dépendances du projet.
- Node.js et npm pour le front-end.
- PostgreSQL.
- Git.

Les versions exactes seront fixées lors de la configuration de l'environnement de développement.

### 1. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd <NOM_DU_DEPOT>
```

Remplacer les valeurs entre chevrons par l'URL et le nom réels du dépôt.

### 2. Lancer le back-end et l'API

Depuis le dossier du back-end :

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

L'API sera accessible par défaut aux adresses suivantes :

- API : http://127.0.0.1:8000
- Documentation interactive : http://127.0.0.1:8000/docs

Ces commandes supposent que le fichier `main.py` expose une instance FastAPI nommée `app` et qu'un fichier `requirements.txt` est disponible.

### 3. Lancer le front-end

Depuis le dossier du front-end :

```bash
npm install
npm run dev
```

Ouvrir ensuite l'adresse locale indiquée par Vite dans le terminal, généralement http://localhost:5173.

### 4. Configurer PostgreSQL

Créer une base de données PostgreSQL pour le projet, puis renseigner les paramètres de connexion dans un fichier `.env`.

Exemple de configuration :

```dotenv
DATABASE_URL=postgresql://<utilisateur>:<mot_de_passe>@localhost:5432/radar_ia
```

Les migrations et la création des tables seront exécutées selon la méthode retenue pour le back-end.

Ne jamais versionner le fichier `.env` ni les mots de passe dans Git.

## Notebook de Machine Learning

À compléter.

## Sources et références

- [arXiv API](https://info.arxiv.org/help/api/index.html) — collecte des publications et métadonnées.
- [arXiv Dataset](https://www.kaggle.com/datasets/Cornell-University/arxiv) — données historiques.
- [BERTopic](https://arxiv.org/abs/2203.05794) — topic modeling.
- [Sentence-BERT](https://arxiv.org/abs/1908.10084) — représentation vectorielle des textes.
- [Early Detection of Research Trends](https://arxiv.org/abs/1912.08928) — détection des tendances de recherche.
- [Scholar Inbox](https://arxiv.org/abs/2504.08385) — recommandation d'articles scientifiques.
- [arxiv-sanity-lite](https://github.com/karpathy/arxiv-sanity-lite) — outil de veille scientifique.
- [Hugging Face Daily Papers](https://huggingface.co/papers) — sélection quotidienne de publications.

## État du projet

Projet en cours de développement. Les fonctionnalités, les choix technologiques et les procédures d'installation seront actualisés au fil de l'avancement.
