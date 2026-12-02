# Assistant documentaire intelligent — Chatbot & Génération de documents

Ce projet de **Projet de Fin d'Année (PFA)** consiste à développer un assistant documentaire intelligent permettant aux utilisateurs d'interagir avec leurs documents à travers un chatbot et de générer des rapports structurés à partir des informations extraites des sources disponibles.

La solution associe une interface conversationnelle React à un pipeline documentaire Python chargé du traitement, de l'indexation et de la recherche d'informations.

## Objectifs du projet

- Faciliter l'exploitation et la consultation de documents.
- Permettre l'interrogation des contenus en langage naturel.
- Fournir des réponses fondées sur les documents disponibles.
- Générer des rapports structurés avec références aux sources.
- Proposer une interface permettant de gérer les documents et les conversations.

## Fonctionnalités

### Gestion documentaire
- Importation de documents PDF, Word, CSV et TXT.
- Extraction et préparation du contenu.
- Indexation et recherche d'informations.
- Application de filtres sur les métadonnées.
- Consultation d'une bibliothèque documentaire.

### Chatbot intelligent
- Interaction conversationnelle avec les documents.
- Recherche d'informations pertinentes dans les sources.
- Réponses contextualisées à partir des documents disponibles.
- Conservation des conversations.

### Génération de documents
- Génération de rapports aux formats PDF, Word, CSV et TXT.
- Présentation structurée des informations extraites.
- Références aux documents sources.
- Prévisualisation et consultation des fichiers générés.

## Architecture technique

### Démonstration locale

La démonstration locale permet de tester l'interface React existante avec une API Python légère.

Elle utilise :
- React pour l'interface utilisateur.
- Python pour le service de démonstration.
- SQLite pour stocker les utilisateurs, documents et conversations.
- Une recherche lexicale pour retrouver les passages pertinents.

**Important :** cette démonstration utilise une génération extractive structurée. Elle ne correspond pas à la génération de rapports par un LLM.

### Architecture de production

L'architecture cible repose sur plusieurs composants :

- Frontend React.
- APIs de chatbot et d'orchestration.
- Services d'importation et de stockage documentaire.
- Docling pour le traitement documentaire.
- VLM pour les contenus nécessitant une compréhension visuelle.
- LightRAG pour la recherche augmentée.
- PostgreSQL, Qdrant et Neo4j pour les composants de stockage et de recherche.

Les services de production nécessitent une configuration complémentaire. Ils ne sont pas tous démarrés par la démonstration locale.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Frontend | React |
| Backend | Python |
| Base de données de démonstration | SQLite |
| Traitement documentaire | Docling |
| Recherche augmentée | LightRAG |
| Stockage et recherche | PostgreSQL, Qdrant, Neo4j |
| Conteneurisation | Docker |

## Installation et lancement

### Prérequis

- Python 3.11 ou supérieur.
- Node.js.
- npm.

Docker, un compte cloud et une clé API ne sont pas nécessaires pour lancer la démonstration locale.

### Lancer la démonstration

À la racine du projet, exécuter :

```bash
python scripts/start_demo.py
```

Au premier lancement, le script :
- Crée l'environnement `.venv-demo`.
- Installe les dépendances nécessaires à l'API de démonstration.
- Installe les dépendances du frontend.

Ouvrir ensuite :

```text
http://127.0.0.1:5173
```

Sélectionner **Continue to local demo**, puis créer un compte depuis l'écran de connexion.

Les données de démonstration sont enregistrées dans `data/demo/`.

Pour arrêter les services, utiliser `Ctrl + C` dans le terminal.

## Tester la génération documentaire

Des documents d'exemple sont disponibles dans :

```text
demo_assets/sample_uploads/
```

Ils permettent de tester l'importation de fichiers PDF, Word, CSV et TXT.

Exemple de requête :

```text
Generate a PDF summary on ML
```

Le système utilise les passages disponibles dans les documents indexés pour produire un rapport structuré.

Lorsqu'un sujet n'est pas présent dans les documents, aucun fichier n'est généré et l'utilisateur est informé de l'absence de données pertinentes.

## Démonstration vidéo

Le projet inclut des scripts permettant d'enregistrer une démonstration de l'interface :

```bash
python -m pip install playwright
python scripts/record_demo.py
```

Une version enrichie avec narration et sous-titres peut être produite avec :

```bash
python -m pip install edge-tts
python scripts/enhance_demo_video.py
```

## Structure du repository

```text
PFA-document-generation/
├── chatbot/
├── data/
├── demo_assets/
├── freellmapi/
├── scripts/
├── services/
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Sécurité

Les clés API et les identifiants doivent être conservés dans des variables d'environnement côté serveur.

Ne jamais publier de clés API, mots de passe ou informations confidentielles dans le repository.

## Contexte académique

Projet réalisé dans le cadre d'un Projet de Fin d'Année (PFA), autour de l'intelligence artificielle, du traitement documentaire et de la génération de documents.

---

**Mots-clés :** Chatbot · IA générative · RAG · Traitement documentaire · Recherche d'information · Génération de rapports · Python · React
