# 🌍 Earthquake Training — Du Capteur MEMS au Réseau Sismologique Mondial

> **Exploration complète de la chaîne de mesure et d'analyse sismique** : de l'expérimentation matérielle sur un mini-réseau d'accéléromètres MEMS de smartphones jusqu'au traitement de données sismologiques réelles issues des réseaux mondiaux (FDSN / EPOS / EarthScope).

---

## 📋 Table des matières

- [Genèse et démarche scientifique](#-genèse-et-démarche-scientifique)
- [Vue d'ensemble des deux volets](#-vue-densemble-des-deux-volets)
- [Diagrammes & Architecture des pipelines](#-diagrammes--architecture-des-pipelines)
  - [1. Pont conceptuel : du laboratoire MEMS aux réseaux mondiaux](#1-pont-conceptuel--du-laboratoire-mems-aux-réseaux-mondiaux)
  - [2. Volet 1 — Pipeline de synchronisation multi-capteurs (`mems_array_sync.ipynb`)](#2-volet-1--pipeline-de-synchronisation-multi-capteurs-mems_array_syncipynb)
  - [3. Volet 2 — Pipeline sismologique & localisation (`seismic_monitoring_study.ipynb`)](#3-volet-2--pipeline-sismologique--localisation-seismic_monitoring_studyipynb)
- [Détail des Notebooks](#-détail-des-notebooks)
- [Stack technique & Bibliothèques](#-stack-technique--bibliothèques)
- [Structure du dépôt & Jeux de données](#-structure-du-dépôt--jeux-de-données)
- [Installation et démarrage](#-installation-et-démarrage)

---

## 🧭 Genèse et démarche scientifique

Comprendre comment on détecte et localise un séisme à l'échelle d'un pays commence par comprendre **comment fonctionne une sonde vibratoire à l'échelle d'une table**.

Ce dépôt documente une progression volontairement **bottom-up** en deux volets complémentaires :

1. **Comprendre la physique et l'instrumentation (`mems_array_sync.ipynb`)** : avant d'exploiter des observatoires sismologiques professionnels, j'ai constitué un réseau expérimental de **trois smartphones** équipés d'accéléromètres MEMS (*Phyphox*). L'objectif est d'appréhender concrètement les problématiques d'acquisition : bruit de fond instrumental, fréquences d'échantillonnage hétérogènes, dérives d'horloges internes et recalage temporel par intercorrélation lors de la propagation d'une onde mécanique sur un support solide.
2. **Passer à l'échelle des réseaux sismologiques réels (`seismic_monitoring_study.ipynb`)** : une fois les fondamentaux du signal maîtrisés, ce second notebook transpose ces concepts aux stations sismiques large-bande et accélérométriques réelles (réseaux EPOS-France / RESIF et EarthScope) pour pointer des arrivées d'ondes $P$ et $S$, localiser un épicentre et évaluer la couverture géométrique d'un réseau.

---

## 🔬 Vue d'ensemble des deux volets

| Dimension | 📱 Volet 1 : `mems_array_sync.ipynb` | 🌐 Volet 2 : `seismic_monitoring_study.ipynb` |
| :--- | :--- | :--- |
| **Échelle d'étude** | Expérimentation locale (3 capteurs sur table) | Réseaux sismologiques nationaux & mondiaux |
| **Source des données** | Acquisitions brutes CSV via **Phyphox** (3 téléphones) | Serveurs **FDSN** (`EPOSFR` / RESIF, `EARTHSCOPE`) |
| **Problématique clé** | Désynchronisation d'horloges & fréquences variables | Détection d'arrivées $P$/$S$, localisation inverse & géométrie réseau |
| **Méthodes & Algorithmes** | Rééchantillonnage linéaire, filtrage passe-bande, **intercorrélation** (calcul de $\Delta t$), visualisation interactive | Pointage autorégressif (**AIC / `ar_pick`**), inversion non linéaire (**Nelder-Mead** + modèle `iasp91`), **gap azimutal** |
| **Cas d'application** | Propagation d'impulsions mécaniques sur support rigide | Séisme de **La Laigne (16 juin 2023, $M_L \approx 5.3$)** & réseaux France / Népal |

---

## 📊 Diagrammes & Architecture des pipelines

### 1. Pont conceptuel : du laboratoire MEMS aux réseaux mondiaux

```mermaid
flowchart LR
    subgraph Lab["📱 Volet 1 : Laboratoire MEMS (mems_array_sync.ipynb)"]
        direction TB
        L1["3 Accéléromètres Smartphones<br/>(Phyphox CSV)"]
        L2["Pré-traitement Signal<br/>(Rééchantillonnage & Filtrage)"]
        L3["Intercorrélation<br/>(Estimation du décalage Δt)"]
        L1 --> L2 --> L3
    end

    subgraph Bridge["🔗 Transfert de compétences Géophysique & Signal"]
        direction TB
        B1["Compréhension du bruit instrumental<br/>& des dérives d'horloge"]
        B2["Temps d'arrivée différentiels (Δt)<br/>→ Triangulation / Localisation"]
        B3["Géométrie des capteurs<br/>→ Couverture azimutale"]
    end

    subgraph World["🌐 Volet 2 : Sismologie Mondiale (seismic_monitoring_study.ipynb)"]
        direction TB
        W1["Flux FDSN / MiniSEED<br/>(EPOS-France, EarthScope)"]
        W2["Pointage Automatique P & S<br/>(Algorithme ar_pick)"]
        W3["Localisation Épicentrale &<br/>Cartes de Gap Azimutal"]
        W1 --> W2 --> W3
    end

    Lab ==> Bridge ==> World
```

---

### 2. Volet 1 — Pipeline de synchronisation multi-capteurs (`mems_array_sync.ipynb`)

```mermaid
flowchart TD
    A["📂 Jeu de données multi-capteurs<br/>• Huawei (centre table)<br/>• Samsung S23 (coin inférieur droit)<br/>• Téléphone 3 (coin droit / canapé)"] --> B["Parsing métadonnées (meta/time.csv, device.csv)<br/>& Extraction accélération linéaire (X, Y, Z)"]
    B --> C["Normalisation temporelle<br/>Grille commune régulière via interpolation linéaire (np.interp)"]
    C --> D["Filtrage fréquentiel (SciPy)<br/>Suppression du bruit basse/haute fréquence"]
    D --> E["Calcul de l'intercorrélation croisée<br/>(scipy.signal.correlate)"]
    E --> F["Extraction du lag optimal (Δt)<br/>& Recalage temporel des signaux"]
    F --> G["🎛️ Visualisation interactive (ipywidgets)<br/>Slider temporel & inspection des formes d'onde"]
```

---

### 3. Volet 2 — Pipeline sismologique & localisation (`seismic_monitoring_study.ipynb`)

```mermaid
flowchart TD
    S1["🌐 Client FDSN ObsPy<br/>(EPOSFR & EARTHSCOPE)"] --> S2["Téléchargement des formes d'onde (MiniSEED)<br/>& Inventaires instrumentaux (StationXML)"]
    S2 --> S3["Déconvolution instrumentale (remove_response)<br/>& Filtrage passe-bande"]
    S3 --> S4["Pointage automatique des ondes P et S<br/>(obspy.signal.trigger.ar_pick)"]
    S4 --> S5{"Localisation de l'épicentre<br/>(Séisme de La Laigne — 16/06/2023)"}
    
    S5 --> M1["Approche 1 : Modèle de vitesse 1D global<br/>(TauP / iasp91)"]
    S5 --> M2["Approche 2 : Inversion directe sur ondes P<br/>(Optimisation Nelder-Mead)"]
    S5 --> M3["Approche 3 : Analyse combinatoire<br/>par trios de stations"]

    S2 --> G1["📐 Analyse géométrique des réseaux<br/>Calcul du Gap Azimutal (France vs Népal)"]
```

---

## 📓 Détail des Notebooks

### 📱 1. `mems_array_sync.ipynb` — Expérimentation & Synchronisation d'un réseau MEMS
Ce notebook explore le comportement d'un réseau de capteurs bas coût face à une sollicitation mécanique :
* **Acquisition multi-appareils** : exploitation de trois enregistrements simultanés (`Huawei_center_on_table`, `S23_right_down_corner`, `Tel_RightCorner_near_couch`) réalisés avec l'application *Phyphox*, accompagnés de leurs métadonnées matérielles (`device.csv`) et temporelles (`time.csv`).
* **Alignement et rééchantillonnage** : harmonisation des horodatages et des fréquences d'échantillonnage propres à chaque puce MEMS sur une base de temps commune.
* **Synchronisation par intercorrélation** : mesure précise du décalage temporel ($\Delta t$) entre les trois téléphones à l'aide de la corrélation croisée (`scipy.signal.correlate`), permettant de compenser l'absence de synchronisation GPS/NTP matérielle et d'observer le temps de propagation de l'onde.
* **Exploration interactive** : intégration de contrôles dynamiques (`ipywidgets`) pour parcourir les signaux et vérifier visuellement l'alignement des pics d'amplitude.

### 🌐 2. `seismic_monitoring_study.ipynb` — Traitement sismologique, localisation & gap azimutal
Ce notebook applique les méthodologies de la sismologie observatoire sur des données réelles :
* **Accès aux observatoires mondiaux (FDSN)** : interrogation des centres de données **EPOS-France (RESIF)** et **EarthScope** via `obspy.clients.fdsn`, récupération des traces sismiques et correction de la réponse instrumentale (`remove_response`).
* **Détection automatique des phases ($P$ et $S$)** : mise en œuvre de l'algorithme autorégressif **`ar_pick`** (critère d'information d'Akaike — AIC) pour identifier automatiquement les temps d'arrivée des ondes primaires ($P$) et secondaires ($S$).
* **Localisation épicentrale (Cas réel : séisme de La Laigne, 16 juin 2023)** :
  * Résolution du problème inverse par minimisation des résidus de temps de trajet (**Nelder-Mead** via `scipy.optimize.minimize`).
  * Comparaison de plusieurs stratégies : utilisation du modèle de Terre 1D de référence **`iasp91`** (*TauP*), inversion basée uniquement sur les arrivées $P$, et étude de sensibilité par sous-ensembles de **trios de stations**.
* **Évaluation de la qualité d'un réseau (Gap Azimutal)** : calcul et cartographie géographique (*Cartopy*) de l'angle mort azimutal maximal autour d'un événement, comparant la densité instrumentale en **France métropolitaine** et dans l'arc himalayen au **Népal**.

---

## 🛠️ Stack technique & Bibliothèques

| Catégorie | Outils & Bibliothèques | Usage dans le projet |
| :--- | :--- | :--- |
| **Sismologie** | `ObsPy` (`fdsn`, `taup`, `trigger`, `geodetics`) | Requêtes FDSN, déconvolution instrumentale, pointage `ar_pick`, temps de trajet `iasp91` |
| **Traitement du signal & Calcul** | `NumPy`, `SciPy` (`signal`, `optimize`, `interpolate`) | Intercorrélation, filtrage numérique, interpolation, inversion Nelder-Mead |
| **Manipulation de données** | `Pandas` | Ingestion et nettoyage des séries temporelles CSV (*Phyphox*) et métadonnées |
| **Cartographie & Visualisation** | `Matplotlib`, `Cartopy`, `ipywidgets` | Tracés de formes d'onde, cartes géographiques projetées, sliders interactifs |
| **Environnement** | `Python 3`, `Jupyter Notebook` | Prototypage scientifique reproductible |

---

## 📁 Structure du dépôt & Jeux de données

```text
earthquake_training/
├── mems_array_sync.ipynb               # Notebook 1 : Synchronisation de 3 capteurs MEMS (Phyphox)
├── seismic_monitoring_study.ipynb      # Notebook 2 : Pointage P/S, localisation (La Laigne) & gap azimutal
├── requirements.txt                    # Dépendances Python nécessaires à l'exécution
├── .gitignore                          # Exclusions Git (checkpoints Jupyter, environnements virtuels...)
└── dataset/                            # Acquisitions brutes des 3 smartphones (Phyphox)
    ├── Huawei_center_on_table/
    │   ├── Raw Data.csv                # Mesures brutes d'accélération (t, ax, ay, az)
    │   └── meta/
    │       ├── device.csv              # Caractéristiques matérielles du capteur MEMS
    │       └── time.csv                # Horodatage de référence de l'acquisition
    ├── S23_right_down_corner/
    │   ├── Raw Data.csv
    │   └── meta/
    └── Tel_RightCorner_near_couch_2026-11-22 13-41-31/
        ├── Raw Data.csv
        └── meta/
```

---

## 🚀 Installation et démarrage

### 1. Cloner le dépôt et créer un environnement virtuel

```bash
git clone https://github.com/miguel-delhelle/earthquake_training.git
cd earthquake_training

python -m venv .venv
# Sous Linux / macOS :
source .venv/bin/activate
# Sous Windows :
# .venv\Scripts\activate
```

### 2. Installer les dépendances

> 💡 **Note :** `Cartopy` et `ObsPy` reposent sur des bibliothèques géospatiales natives (`GEOS`, `PROJ`). Sous Linux/macOS ou Conda, l'installation via `conda-forge` ou les paquets système (`libgeos-dev`, `libproj-dev`) est recommandée si `pip` nécessite une compilation.

```bash
pip install -r requirements.txt
pip install jupyter ipywidgets
```

### 3. Lancer Jupyter Notebook

```bash
jupyter notebook
```

Ouvrez ensuite :
1. **`mems_array_sync.ipynb`** pour exécuter l'analyse locale sur le dossier `dataset/`.
2. **`seismic_monitoring_study.ipynb`** pour interroger les serveurs FDSN en ligne et reproduire les études sismologiques.
