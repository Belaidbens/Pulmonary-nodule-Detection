# README — Pulmonary Nodule Detection (YOLOv8)

## Prérequis

- **OS** : Linux
- **Python** : >= 3.10
- **Environnement** : virtualenv recommandé
- **Matériel** : CPU (pas de GPU requis)

## Dépendances principales

- torch (CPU)
- ultralytics (YOLOv8)
- numpy, pandas, matplotlib
- opencv-python-headless
- albumentations
- xmltodict
- scikit-learn
- jupyter

## Installation

### 1. Depuis le répertoire racine du projet :

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt --index-url https://download.pytorch.org/whl/cpu
```

### 2. Lancer Jupyter :

```sh
jupyter notebook
```

## Dataset

Le dataset provient de **Kaggle : Pulmonary Nodule**

 Il n'est **PAS inclus** dans le dépôt GitHub

**Lien Kaggle :**
https://www.kaggle.com/competitions/pulmonary-nodule/data

### Installation du dataset (manuel)

1. Télécharger le ZIP depuis Kaggle
2. Placer le fichier dans : `data/pulmonary-nodule.zip`
3. L'extraction est faite via le notebook (détection automatique du ZIP)

### Structure attendue après extraction

```
data/pulmonary-nodule/
├── train/
│   ├── anno/      # annotations XML
│   ├── images/    # images d'entraînement
│   └── labels/    # labels YOLO (.txt)
└── test/
    └── images/
```

## Organisation du projet

```
Pulmonary_detection/
├── data/           # dataset (ignoré par Git)
├── notebooks/      # notebooks Jupyter
├── requirements.txt
├── .gitignore
└── README.md
```

## Notebooks fournis

Le notebook est conçu comme suit **dans l'ordre** :

### 1. **Dataset setup**
   - Extraction du ZIP
   - Vérification de l'arborescence

### 2. **Visualisation**
   - Affichage d'images
   - Affichage des bounding boxes

### 3. **Conversion annotations**
   - Parsing XML (Pascal VOC)
   - Conversion vers format YOLO

### 4. **Préparation YOLO**
   - Renommage des dossiers (jpg → images)
   - Génération des labels
   - Création du fichier YAML dataset

### 5. **Entraînement**
   - Modèle : `yolov8n.pt`
   - Entraînement CPU
   - Sauvegarde automatique des poids

### 6. **Évaluation**
   - IoU
   - Precision / Recall
   - F1-score

### 7. **Prédiction / Submission**
   - Chargement du `best.pt`
   - Prédictions sur `test/images`
   - Génération d'un `submission.csv`

## Entraînement YOLOv8

**Modèle** : `yolov8n.pt`

L'entraînement est lancé depuis un notebook.

Les résultats sont générés dans : `runs/detect/train*/weights/`

**Fichiers générés** :
- `best.pt` : meilleur modèle
- `last.pt` : dernier modèle

## Évaluation

### Définitions :

- **TP (True Positive)** : nodule correctement détecté
- **FP (False Positive)** : fausse détection
- **FN (False Negative)** : nodule manqué

### Métriques :

- **Precision** = TP / (TP + FP)
- **Recall** = TP / (TP + FN)
- **F1-score** = 2 × Precision × Recall / (Precision + Recall)
- **IoU** = intersection / union des bounding boxes

## .gitignore recommandé

```
.venv/
data/
runs/
notebooks/runs/
*.zip
*.pt
__pycache__/
.ipynb_checkpoints/
```

## Exécution minimale (résumé)

```sh
source .venv/bin/activate
jupyter notebook
# puis exécuter le notebook dans l'ordre
```

## Licence

Projet personnel / hackathon.

Respecter la licence et les conditions d'utilisation du dataset Kaggle.
