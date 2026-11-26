🌍 Earthquake Training — Du Capteur MEMS au Réseau Sismologique Mondial

Exploration complète de la chaîne de mesure et d'analyse sismique : de l'expérimentation matérielle sur un mini-réseau d'accéléromètres MEMS de smartphones jusqu'au traitement de données sismologiques réelles issues des réseaux mondiaux (FDSN / EPOS / EarthScope).

📋 Table des matières

Genèse et démarche scientifique

Vue d'ensemble des deux volets

Diagrammes & Architecture des pipelines

1. Pont conceptuel : du laboratoire MEMS aux réseaux mondiaux

2. Volet 1 — Pipeline de synchronisation multi-capteurs (mems_array_sync.ipynb)

3. Volet 2 — Pipeline sismologique & localisation (seismic_monitoring_study.ipynb)

Détail des Notebooks

Stack technique & Bibliothèques

Structure du dépôt & Jeux de données

Installation et démarrage

🧭 Genèse et démarche scientifique

Comprendre comment on détecte et localise un séisme à l'échelle d'un pays commence par comprendre comment fonctionne une sonde vibratoire à l'échelle d'une table.

Ce dépôt documente une progression volontairement bottom-up en deux volets complémentaires :

Comprendre la physique et l'instrumentation (mems_array_sync.ipynb) : avant d'exploiter des observatoires sismologiques professionnels, j'ai constitué un réseau expérimental de trois smartphones équipés d'accéléromètres MEMS (Phyphox). L'objectif est d'appréhender concrètement les problématiques d'acquisition : bruit de fond instrumental, fréquences d'échantillonnage hétérogènes, dérives d'horloges internes et recalage temporel par intercorrélation lors de la propagation d'une onde mécanique sur un support solide.

Passer à l'échelle des réseaux sismologiques réels (seismic_monitoring_study.ipynb) : une fois les fondamentaux du signal maîtrisés, ce second notebook transpose ces concepts aux stations sismiques large-bande et accélérométriques réelles (réseaux EPOS-France / RESIF et EarthScope / IRIS). Il couvre le téléchargement FDSN, le filtrage, le pointage automatique des ondes P et S, la localisation d'un épicentre réel (séisme de La Laigne, 16 juin 2023) et l'analyse géométrique de la couverture des réseaux (gap azimutal en France et au Népal).

🔬 Vue d'ensemble des deux volets

Volet

Notebook

Échelle & Données

Problématiques traitées

1. Réseau MEMS expérimental

mems_array_sync.ipynb

Locale (Table d'essai)



3 smartphones (Huawei, Samsung S23, Tel #3) via Phyphox (dataset/)

Horodatage absolu, rééchantillonnage uniforme, filtrage de la gravité, synchronisation fine par intercorrélation, visualisation interactive.

2. Sismologie & Stations mondiales

seismic_monitoring_study.ipynb

Régionale & Mondiale



Stations FDSN (EPOSFR, EARTHSCOPE), séisme de La Laigne ($M_w \approx 5.3$)

Téléchargement waveform & métadonnées, détection P/S (ar_pick), inversion d'épicentre (iasp91, trios de stations), cartographie du gap azimutal (France & Népal).

📊 Diagrammes & Architecture des pipelines

1. Pont conceptuel : du laboratoire MEMS aux réseaux mondiaux

flowchart LR
    subgraph V1["📱 Volet 1 : Banc d'essai MEMS (mems_array_sync.ipynb)"]
        direction TB
        M1["3 Accéléromètres Smartphones<br/>(Huawei, Samsung S23, Tel #3)"]
        M2["Défis : Horloges indépendantes,<br/>fréquences variables, bruit MEMS"]
        M3["Solutions : Resampling, Passe-bande,<br/>Intercorrélation (Cross-Correlation)"]
        M1 --> M2 --> M3
    end

    subgraph Concepts["🧠 Fondamentaux Communs du Signal"]
        direction TB
        C1["Base de temps commune & Synchro"]
        C2["Filtrage fréquentiel & SNR"]
        C3["Différence de temps d'arrivée (TDOA)"]
    end

    subgraph V2["🌐 Volet 2 : Réseaux Mondiaux (seismic_monitoring_study.ipynb)"]
        direction TB
        S1["Stations FDSN / EPOSFR / EarthScope<br/>(Flux MiniSEED & StationXML)"]
        S2["Pointage automatique P & S (ar_pick)<br/>& Modèle de vitesse Terre (iasp91)"]
        S3["Localisation d'épicentre (La Laigne)<br/>& Calcul du Gap Azimutal (France / Népal)"]
        S1 --> S2 --> S3
    end

    V1 ==> Concepts ==> V2


2. Volet 1 — Pipeline de synchronisation multi-capteurs (mems_array_sync.ipynb)

flowchart TB
    subgraph Acquisition["1. Acquisition Phyphox (3 Terminaux sur Table)"]
        D1["Huawei (Centre de la table)"]
        D2["Samsung S23 (Coin inférieur droit)"]
        D3["Téléphone #3 (Coin droit / canapé)"]
    end

    subgraph Ingestion["2. Ingestion & Métadonnées"]
        CSV["Raw Data.csv (t, ax, ay, az)"]
        META["meta/time.csv (START) & meta/device.csv"]
    end

    subgraph Processing["3. Traitement du Signal (NumPy / SciPy)"]
        T0["Reconstruction de l'horloge absolue"]
        RES["Rééchantillonnage sur grille temporelle commune"]
        FILT["Centrage / Filtrage de la composante continue"]
        XCORR["Intercorrélation croisée (Cross-Correlation)<br/>Calcul du décalage Δt inter-capteurs"]
    end

    subgraph Viz["4. Exploration Interactive"]
        UI["Graphiques comparatifs & Slider ipywidgets<br/>Alignement visuel des pics vibratoires"]
    end

    D1 & D2 & D3 --> CSV & META
    CSV & META --> T0 --> RES --> FILT --> XCORR --> UI


3. Volet 2 — Pipeline sismologique & localisation (seismic_monitoring_study.ipynb)

flowchart LR
    A["📡 Clients FDSN<br/>(EPOSFR, EARTHSCOPE)"] --> B["📥 Waveforms & Inventaires<br/>(Séisme de La Laigne, 16/06/2023)"]
    B --> C["🎛️ Prétraitement ObsPy<br/>(Detrend, Taper, Passe-bande)"]
    C --> D["🎯 Pointage P & S<br/>(Algorithme ar_pick)"]
    D --> E["📐 Temps d'arrivée (t_S - t_P)<br/>& Loi de Wadati"]
    E --> F["🌍 Inversion de l'épicentre<br/>(Modèle TauPy iasp91 & Trios)"]
    B --> G["🗺️ Géométrie des réseaux<br/>(Cartopy + Gap Azimutal France / Népal)"]


📓 Détail des Notebooks

1. mems_array_sync.ipynb — Synchronisation d'un réseau d'accéléromètres MEMS

Objectif : Transformer trois enregistrements bruts indépendants capturés sur une table en un réseau cohérent et synchronisé à la milliseconde près.

Étapes clés :

Parsing automatique des dossiers dataset/ (Phyphox) : extraction des séries tri-axiales (Raw Data.csv), des métadonnées matérielles (device.csv) et des timestamps de démarrage (time.csv).

Analyse des écarts de fréquence d'échantillonnage entre capteurs (Huawei vs Samsung S23) et interpolation sur une base de temps commune.

Suppression de la gravité terrestre et filtrage du bruit haute fréquence.

Calcul de l'intercorrélation entre les signaux pour mesurer et corriger automatiquement le décalage d'horloge ($\Delta t$) entre chaque téléphone.

Interface interactive (ipywidgets) permettant d'ajuster manuellement le décalage temporel et d'observer la superposition des impulsions mécaniques.

2. seismic_monitoring_study.ipynb — Surveillance sismique, pointage et localisation mondiale

Objectif : Exploiter des données sismologiques réelles pour détecter les phases sismiques, localiser un séisme et évaluer la qualité géométrique d'un réseau de surveillance.

Étapes clés :

Interrogation des centres de données FDSN (ObsPy Client) sur les réseaux européens (EPOSFR) et mondiaux (EARTHSCOPE).

Analyse temps-fréquence & pointage automatique : application de l'algorithme autorégressif ar_pick (Akazawa) pour identifier automatiquement l'arrivée des ondes primaires (P) et secondaires (S).

Localisation du séisme de La Laigne (16 juin 2023) :

Estimation des distances épicentrales via le délai $t_S - t_P$ et le modèle de vitesse terrestre iasp91 (TauPyModel).

Résolution géométrique par intersection de cercles et comparaison de plusieurs méthodes (ondes P seules, temps différentiels, trios de stations) face à l'épicentre de référence.

Évaluation de la couverture des réseaux (Gap Azimutal) : calcul et cartographie (Cartopy) du plus grand angle mort entre stations autour d'un événement, illustré sur le réseau français (La Laigne) et sur le réseau himalayen (Népal / Katmandou).

🛠️ Stack technique & Bibliothèques

Catégorie

Outils & Bibliothèques

Usage dans le projet

Sismologie

obspy

Requêtes FDSN, manipulation de traces MiniSEED, pointage ar_pick, tables de temps de trajet TauPy (iasp91).

Calcul & Signal

numpy, scipy, pandas

Interpolation temporelle, filtrage numérique, intercorrélation (scipy.signal), optimisation et statistiques.

Cartographie

cartopy, matplotlib

Projection géographique des stations, tracé des cercles de distance épicentrale et visualisation des secteurs de gap azimutal.

Interactivité

jupyter, ipywidgets

Exploration dynamique des décalages temporels entre capteurs MEMS.

📁 Structure du dépôt & Jeux de données

earthquake_training/
├── .gitignore                                              # Exclusions Python & checkpoints Jupyter
├── requirements.txt                                        # Dépendances exactes de l'environnement
├── mems_array_sync.ipynb                                   # Volet 1 : Synchronisation réseau MEMS
├── seismic_monitoring_study.ipynb                          # Volet 2 : Sismologie FDSN, La Laigne & Gap Azimutal
└── dataset/                                                # Acquisitions brutes Phyphox (3 smartphones)
    ├── Huawei_center_on_table/                             # Capteur placé au centre de la table
    │   ├── Raw Data.csv                                    # Accélérations brutes X, Y, Z (~1.18 Mo)
    │   └── meta/
    │       ├── device.csv                                  # Modèle du capteur et fréquence nominale
    │       └── time.csv                                    # Horodatage START / PAUSE
    ├── S23_right_down_corner/                              # Capteur placé au coin inférieur droit
    │   ├── Raw Data.csv                                    # Accélérations brutes X, Y, Z (~3.11 Mo)
    │   └── meta/
    │       ├── device.csv
    │       └── time.csv
    └── Tel_RightCorner_near_couch_2026-11-22 13-41-31/     # Capteur placé au coin droit près du canapé
        ├── Raw Data.csv                                    # Accélérations brutes X, Y, Z (~3.07 Mo)
        └── meta/
            ├── device.csv
            └── time.csv


🚀 Installation et démarrage

1. Cloner le dépôt et créer un environnement virtuel

git clone https://github.com/miguel-delhelle/earthquake_training.git
cd earthquake_training

python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows


2. Installer les dépendances

pip install -r requirements.txt


Note concernant Cartopy : sous Linux, si cartopy nécessite les bibliothèques système GEOS/PROJ, installez-les via votre gestionnaire de paquets (sudo apt install libgeos-dev libproj-dev) ou utilisez un environnement conda.

3. Lancer les notebooks

jupyter lab
# ou
jupyter notebook


Commencez par mems_array_sync.ipynb (fonctionne 100 % hors-ligne à partir du dossier dataset/).

Poursuivez avec seismic_monitoring_study.ipynb (nécessite un accès Internet pour interroger les serveurs FDSN EPOSFR et EARTHSCOPE).
