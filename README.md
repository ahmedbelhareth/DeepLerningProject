# 🖼️ Classification d'Images CIFAR-10 avec Deep Learning

## 📋 Informations du Projet

| Élément | Détail |
|---------|--------|
| **Étudiant** | Ahmed Belhareth |
| **Module** | Deep Learning - Computer Vision |
| **Enseignant** | Haythem Ghazouani |
| **Niveau** | Terminale Data Science |
| **Sujet** | Classification multi-classe d'images |

## 🎯 Description du Projet

Ce projet implémente un système de classification d'images utilisant le dataset **CIFAR-10** et une architecture **ResNet** pré-entraînée. L'objectif est de développer une solution complète incluant l'entraînement du modèle, le déploiement via API, et une interface utilisateur interactive.

### Dataset CIFAR-10

CIFAR-10 contient **60 000 images** couleur de taille 32×32 pixels, réparties en **10 classes** :

- ✈️ Avion (airplane)
- 🚗 Automobile (automobile)  
- 🐦 Oiseau (bird)
- 🐱 Chat (cat)
- 🦌 Cerf (deer)
- 🐕 Chien (dog)
- 🐸 Grenouille (frog)
- 🐴 Cheval (horse)
- 🚢 Navire (ship)
- 🚚 Camion (truck)

## 🏗️ Architecture du Projet

```
projet_deep_learning/
├── src/
│   ├── data/
│   │   ├── __init__.py
│   │   ├── dataset.py          # Chargement et gestion des données
│   │   └── preprocessing.py    # Prétraitement et augmentation
│   ├── models/
│   │   ├── __init__.py
│   │   ├── architecture.py     # Définition du modèle ResNet
│   │   └── training.py         # Boucle d'entraînement
│   ├── api/
│   │   ├── __init__.py
│   │   ├── main.py             # Application FastAPI
│   │   └── endpoints.py        # Points de terminaison API
│   └── utils/
│       ├── __init__.py
│       ├── config.py           # Configuration globale
│       └── metrics.py          # Calcul des métriques
├── streamlit_app/
│   ├── app.py                  # Application Streamlit principale
│   ├── pages/
│   │   └── informations.py     # Page d'informations
│   └── components/
│       └── visualizations.py   # Composants de visualisation
├── notebooks/
│   ├── 01_exploration_donnees.ipynb
│   ├── 02_entrainement_modele.ipynb
│   └── 03_evaluation.ipynb
├── tests/
│   ├── test_data.py
│   ├── test_models.py
│   └── test_api.py
├── docker/
│   ├── Dockerfile.api
│   ├── Dockerfile.streamlit
│   └── docker-compose.yml
├── mlruns/                     # Dossier MLflow (généré automatiquement)
├── models/                     # Modèles sauvegardés
├── requirements.txt
├── .gitignore
└── README.md
```

## 🛠️ Technologies Utilisées

| Catégorie | Technologies |
|-----------|-------------|
| **Deep Learning** | PyTorch, torchvision, timm |
| **Computer Vision** | OpenCV, Pillow, albumentations |
| **MLOps** | MLflow |
| **API Backend** | FastAPI, Uvicorn |
| **Interface** | Streamlit |
| **Conteneurisation** | Docker, docker-compose |
| **Tests** | pytest |

## 🚀 Installation et Configuration

### Prérequis

- Python 3.9+
- Docker et docker-compose (optionnel)
- GPU recommandé (Google Colab gratuit supporté)

### Installation locale

```bash
# Cloner le repository
git clone https://github.com/votre-username/projet-deep-learning-cifar10.git
cd projet-deep-learning-cifar10

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows

# Installer les dépendances
pip install -r requirements.txt
```

### Utilisation avec Google Colab

1. Ouvrir les notebooks dans Google Colab
2. Activer le GPU : `Runtime > Change runtime type > GPU`
3. Exécuter les cellules d'installation

## 📊 Utilisation

### 1. Exploration des données

```bash
jupyter notebook notebooks/01_exploration_donnees.ipynb
```

### 2. Entraînement du modèle

```bash
# Via notebook
jupyter notebook notebooks/02_entrainement_modele.ipynb

# Ou via script
python -m src.models.training
```

### 3. Lancement de l'API

```bash
uvicorn src.api.main:app --reload --host 0.0.0.0 --port 8000
```

Documentation API disponible sur : `http://localhost:8000/docs`

### 4. Interface Streamlit

```bash
streamlit run streamlit_app/app.py
```

Interface disponible sur : `http://localhost:8501`

### 5. Avec Docker

```bash
cd docker
docker-compose up --build
```

## 📈 Suivi des Expériences (MLflow)

```bash
# Lancer l'interface MLflow
mlflow ui --port 5000
```

Interface MLflow disponible sur : `http://localhost:5000`

## 🧪 Tests

```bash
# Exécuter tous les tests
pytest tests/ -v

# Avec couverture de code
pytest tests/ -v --cov=src
```

## 📊 Métriques d'Évaluation

| Métrique | Description |
|----------|-------------|
| **Accuracy Top-1** | Pourcentage de prédictions correctes |
| **Accuracy Top-5** | Classe correcte dans les 5 premières prédictions |
| **F1-Score** | Moyenne harmonique précision/rappel |
| **Matrice de confusion** | Visualisation des erreurs par classe |

## 🎯 Résultats Attendus

| Métrique | Baseline | Objectif |
|----------|----------|----------|
| Accuracy Top-1 | ~70% | >90% |
| F1-Score Macro | ~0.65 | >0.85 |

## ⚖️ Considérations Éthiques

- **Licence** : CIFAR-10 est un dataset public pour la recherche
- **Biais** : Dataset équilibré (6000 images par classe)
- **Limitations** : Images basse résolution (32×32), 10 classes seulement
- **Usage responsable** : Ce modèle est à des fins éducatives uniquement

## 📚 Références

1. Krizhevsky, A. (2009). Learning Multiple Layers of Features from Tiny Images.
2. He, K. et al. (2016). Deep Residual Learning for Image Recognition.
3. Documentation PyTorch : https://pytorch.org/docs/
4. Documentation FastAPI : https://fastapi.tiangolo.com/
5. Documentation Streamlit : https://docs.streamlit.io/

## 📞 Contact

- **Étudiant** : Ahmed Belhareth
- **Enseignant** : Haythem Ghazouani (hythemghz@yahoo.fr)

---

*Projet réalisé dans le cadre du module Deep Learning - Terminale Data Science*
