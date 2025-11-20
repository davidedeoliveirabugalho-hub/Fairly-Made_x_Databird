# 📊 Fairly Made x Databird

**Un dashboard d'analyse d'impact environnemental textile pour benchmarker ses produits face à l'industrie**

> 🤝 **Projet réalisé en partenariat avec Fairly Made**  
> 📚 **Contexte** : Formation Data Analyst - Databird  
> 🔒 **Données** : Échantillon anonymisé et randomisé à titre d'exemple

---

## 🎯 À propos du projet

### Le contexte

Ce projet a été réalisé dans le cadre d'une **formation Data Analyst chez Databird**, en partenariat avec **Fairly Made**, une scale-up créée en 2018 dont la mission est d'améliorer l'impact environnemental et social de l'industrie textile et cuir.

Fairly Made permet aux marques de mode de mesurer l'impact environnemental de leurs produits via une **Analyse du Cycle de Vie (ACV)** : matière première, teinture, tissage, transports... L'ACV génère des impacts sur 19 critères différents, dont 5 ont été retenus pour ce projet.

### La problématique

Fairly Made dispose d'un outil affichant **de manière très détaillée** l'impact de chaque produit, mais de **manière isolée** (zoom micro). 
Le but de ce projet était de permettre aux clients de :

1. **Comprendre leur industrie** : Où se situent leurs produits dans le textile en général ?
2. **Contextualiser leurs impacts** : 17 kg de CO2, c'est beaucoup ou peu ? Comparé à quoi ?
3. **Prendre des actions pertinentes** : Quels produits/matières améliorer en priorité ?

### La solution

Nous avons créé un **dashboard interactif Power BI** en 3 onglets :

**🎯 Onglet 3 - Client View (Réponse à la demande Fairly Made)**

Cet onglet répond directement à la problématique client :
- ✅ Permettre aux clients de comparer leurs produits à l'industrie  
- ✅ Analyser progressivement (du macro au micro) sans révéler l'anonymat des concurrents  
- ✅ Identifier les **leviers d'amélioration** (matières, compositions, géographie)  
- ✅ Prendre des **décisions éclairées** pour leurs futures conceptions

**📊 Onglets 1 & 2 - Analysis & Trend Curves (Validation de fin de formation)**

En complément, nous avons créé deux onglets de démonstration de nos capacités analytiques :
- ✅ Une **vue d'ensemble** complète des clients Fairly Made (toutes les marques, anonymisées)  
- ✅ Une **analyse exploratoire approfondie** des tendances d'impact par segment  
- ✅ Ces onglets constituent la démonstration des compétences attendues à l'issue de la formation Data Analyst

---

## 📋 Périmètre du projet

**Contexte de formation et professionnel :**

Ce projet s'inscrit dans deux cadres complémentaires :

| Aspect | Détail |
|--------|--------|
| **Contexte** | Projet de fin de formation Data Analyst - Databird |
| **Demande client réelle** | Fairly Made souhaite un outil de benchmarking client-specific (Onglet 3) |
| **Consigne de formation** | Réaliser une analyse complète de données et un dashboard qui mettent en avant les acquis de la formation (Onglets 1 & 2) |
| **Livrable final** | Dashboard Power BI intégrant ces deux dimensions |

**Distinction des livrables :**

- **Onglet 3 (Client View)** : ✅ Réponse opérationnelle à la demande Fairly Made
  - Destiné aux clients Fairly Made en production
  - Client-specific (pré-filtré par marque)
  - Préserve l'anonymat du panel

- **Onglets 1 & 2 (Analysis + Trend Curves)** : ✅ Démonstration de compétences
  - Montrent la capacité à explorer, analyser et visualiser des données complexes
  - Servent aussi de support de presentation à Fairly Made de nos capacités analytiques

---

## 🏗️ Architecture du projet
```
Données brutes (69k produits)
         ↓
    [Nettoyage & Analyse]
    (Notebook Python)
         ↓
    [Power BI Dashboard]
    (3 onglets interactifs)
         ↓
  Clients Fairly Made (Onglet 3)
  + Démonstration de compétences (Onglets 1 & 2)
```

### Étapes clés

**1. Nettoyage et Analyse des données**
- Exploration de 4 datasets (impacts, compositions, produits, traçabilité)
- Gestion des valeurs manquantes, doublons, outliers
- Création de collections, regroupement de sous-catégories en categories plus larges
- Analyse exploratoire pour identifier les tendances

**2. Design du Dashboard**
- 3 onglets complémentaires pour une navigation progressive
- Filtres dynamiques pour explorer par marque, catégorie, collection, matière
- Visualisations interactives (cartes, courbes, jauges, distributions)
- Indicateurs contextuels (moyennes de panel, benchmarking)

---

## 📈 Le Dashboard en détail

---

### 🔍 Onglet 1 : Analysis (analyse globale)

Cet onglet offre une **vision globale du dataset** et des **caractéristiques de disponibilité des données**.

**En haut : KPIs du panel**
- 📦 **69k produits** disponibles
- 🏢 **32 marques** représentées
- 📋 **73%** des produits ont leur composition détaillée
- 🌍 **96%** ont des données de traçabilité
- ♻️ **56% de produits** avec impacts connus

**À gauche : Filtres interactifs**
- Marque (Brand)
- Catégorie (Category)
- Collection
- Caractéristique matière (organic, recycled, etc.)

**Au centre : Carte du monde interactive**
Visualise géographiquement où sont fabriqués les produits du panel en fonction des filtres appliqués.

**À droite : 2 graphiques de répartition**
- Pie chart : Distribution des **catégories** (pantalons, robes, vestes, etc.)
- Pie chart : Distribution des **groupes de matières premières** (Synthétiques, végétales, fibres animales, cuir, etc.)

**Utilité** : Comprendre rapidement la composition du panel, les données disponibles, et explorer géographiquement l'ensemble de l'industrie textile.

---

### 📊 Onglet 2 : Trend Curves Impact (Analyse des tendances)

Cet onglet affiche les **tendances d'impact par segment** (catégorie, collection, marque).

**En haut : Filtres et KPIs**
- 3 segments de filtrage (marque, catégorie, collection)
- Bandeau affichant les **moyennes du panel** pour les 5 impacts + french single score

**Les 3 visualisations principales**

Chacune suit le même modèle : un **histogramme du nombre de produits** + **5 courbes (z-scores)** pour les impacts.

1. **"Trend curves of 5 impact scores by category"** (gauche)
   - Compare les impacts par type de vêtement (pantalons, robes, etc.)

2. **"Trend curves of the 5 impact scores by collection"** (droite)
   - Montre comment varient les impacts d'une collection à l'autre

3. **"Trend curves of the 5 impact scores by brand"** (largeur complète)
   - Vue de toutes les marques du panel

**Les 5 impacts suivis :**
- 🌍 **Climate Change** (kg CO2 équivalent)
- ⚡ **Resource Use Fossils** (MJ)
- 💧 **Eutrophication Fresh Water** (kg P équivalent)
- 🌱 **Land Use** (points normalisés)
- 💦 **Water Use** (points normalisés)

**Info-bulle contextuelle** : Survolez un segment pour voir la répartition des matières premières utilisées — c'est crucial pour comprendre *pourquoi* les impacts varient.

**Utilité** : Identifier rapidement les tendances et leviers d'amélioration.

---

### 🎯 Onglet 3 : Client View (Outil de comparaison - DEMANDE FAIRLY MADE)

Cet onglet est **l'outil central** et **le cœur du respect de l'anonymat** : il est **pré-filtré sur la marque du client** (son accès au dashboard est client-specific).

**Architecture de l'onglet :**
- 🔒 **Filtre forcé** sur la marque du client (invisible/non modifiable)
- ✅ Le client explore **uniquement ses propres produits** via des filtres progressifs
- 📊 Il se compare **au panel du même niveau de filtre**
- 🛡️ **Anonymat préservé** : il ne voit pas les noms des autres marques, juste les statistiques du panel

**Logique clé des filtres :**

**Les filtres sont combinables indépendamment** — on compare toujours "pommes à pommes", au même niveau que les filtres appliqués :

1. **Sans filtre** : Ses 6 moyennes (tous produits) vs. **Panel global** (tous les produits du panel)
2. **Filtre Catégorie = "Dresses"** : Ses 6 moyennes (ses robes) vs. **Panel des Dresses**
3. **Filtre Collection = "FW25"** : Ses 6 moyennes (ses produits FW25, toutes catégories) vs. **Panel FW25**
4. **Filtre Catégorie + Collection = "Dresses" + "FW25"** : Ses 6 moyennes (ses robes FW25) vs. **Panel Dresses FW25**
5. **Filtre Product** : Les 6 scores du produit vs. **Panel de sa catégorie**

**En haut : KPIs du panel**
- Affichent les **6 moyennes globales du panel** indépendamment des filtres appliqués.

**Jauges visuelles :**
- Une jauge pour chaque impact + french single score
- 🟢 **Vert** = les scores du client sont **meilleurs** que la moyenne du panel
- 🟡 **Jaune** = les scores du client sont **pires** que la moyenne du panel
- **Elles changent en temps réel** : modifiez un filtre, les jauges se mettent à jour

**À gauche : Segments (filtrés sur la marque du client)**
- **Category** : *ses* catégories uniquement
- **Collection** : *ses* collections uniquement
- **Product** : *ses* produits uniquement (dynamique selon catégorie/collection)

**Au centre : "Trend curves of the 5 impact scores by amount of components"**
- Même structure que l'onglet 2, mais au lieu de "par catégorie/marque", c'est **par nombre de composants**
- Les produits avec peu de composants vs. beaucoup de composants : quel impact ?
- Aide à identifier si la complexité du produit influence ses impacts

**À droite : "French single score avg. by country"**
- Graphique en barres horizontales
- Montre les 10 pays les plus représentés dans le contexte actuel (filtres appliqués)
- Permet de voir : "Mes produits sont-ils fabriqués dans les mêmes régions que le panel ?"

**En bas : "French single score average by composition"**
- Table affichant le **french single score moyen par composition produit**
- Ordre décroissant : les compositions les **moins respectueuses** en haut
- Permet d'identifier rapidement : "Le coton + elastane a quel impact comparé au cashemire ?" ou "Le polyester recyclé vs. polyester neuf ?"

---

## 📁 Structure du repository
```
fairly-made-databird/
├── README.md                          # Ce fichier
├── notebooks/
│   └── Projet_DAFT_Batch12_Fairly_Made_with_TOC.ipynb
│       # Notebook complet du nettoyage, analyse, et insights
│       # - Exploration des 4 datasets
│       # - Gestion des données manquantes/outliers
│       # - Création des métriques (z-scores, percentiles, etc.)
│       # - Statistiques descriptives par segment
│
├── data/
│   ├── sample_raw_data/
│   │    ├── impacts_sample.csv         # Échantillon des impacts (5 lignes)
│   │    ├── products_sample.csv        # Échantillon des produits (5 lignes)
│   │    ├── products_compositions_sample.csv  # Composition (5 lignes)
│   │    └── traceability_sample.csv    # Traçabilité (5 lignes)
│   │    # Note : Les données complètes n'sont pas dans le repo
│   │    # (accord de confidentialité avec Fairly Made)
│   │
│   └── sample_clean_data/
│         ├── impacts_compositions_sample.csv         # Échantillon de la table combinée impacts_composition (5 lignes)
│         ├── products_clean_sample.csv        # Échantillon des produits nettoyés (5 lignes)
│         └── traceability_clean_sample.csv    # Traçabilité néttoyée (5 lignes)
│
├── dashboard/
│   ├── screenshots/
│   │   ├── 01_analysis_tab.png
│   │   ├── 02_trend_curves_tab.png
│   │   └── 03_client_view_tab.png
│   └── demo_video.mp4                 # Vidéo de démonstration du dashboard
│
└── docs/
    └── data_dictionary.md             # Description détaillée des variables
```

---

## 🔄 Processus de travail

### Phase 1️⃣ : Nettoyage et Préparation (Notebook)

**Problèmes rencontrés et solutions :**

- **Valeurs manquantes** : 
  -  impacts : beaucoup de NaN (50-70% selon les colonnes)
  -  products : 68,8% de valeurs manquantes sur produced_quantity
  -  traceability : 30% sur country, 3% sur descriptions

- **Doublons** :
  - Pas de doublons stricts dans aucune table
  - traceability : 87 586 doublons identifiés quand on exclut la colonne country (même produit, même étape, pays différents)
      * Solution : conservation d'une seule ligne par combinaison unique → réduction de 747 374 à 713 720 lignes
- **Nettoyage de la table products**
  - Création de collections : ajout d'une colonne collection basée sur les dates de création (FW23, SS24, FW24, SS25, FW25, SS26...)
  - Suppression de colonnes : produced_quantity et created_at retirées après exploitation
  - Restructuration des catégories :
      * Renommage de category en sub_category (77 sous-catégories au total)
      * Création d'une nouvelle colonne category regroupant les sous-catégories en 15 grandes familles :
      accessories, tops, bottoms, dresses, shoes, jackets_coats, underwear, swimwear, home_items, fragrances, one_pieces, other...

- **Traitement de la table products_compositions**
  - Nettoyage et normalisation des noms de matériaux
  - Ajout de colonnes en minuscules pour faciliter les analyses
  - Création d'une colonne is_recycled (booléen) pour identifier les matériaux recyclés

- **Outliers** : Quelques produits avaient des impacts extrêmes (erreur d'ACV ou cas réels ?)
  - Identifiés dans une colonne `is_outlier` pour traçabilité sans suppression
  - Approche finale retenue :
      * Création d'un nouveau dataframe impacts_compositions fusionnant impacts et products_compositions
      * Analyse des outliers par matière (et non globalement)
      * Règle de décision :
          Si >5% d'outliers pour une combinaison matière-score → toutes les valeurs considérées comme normales
          Si <5% d'outliers → marquage des valeurs aberrantes
      * Ajout de 6 colonnes booléennes *_is_outlier pour identifier les valeurs aberrantes à exclure des calculs :
          climate_change_is_outlier
          resource_use_fossils_is_outlier
          eutrophication_fresh_water_is_outlier
          land_use_is_outlier
          water_use_is_outlier
          french_single_score_is_outlier
  - **Exports finaux**
    - Tables nettoyées exportées :
      products_cleaned.csv
      impacts_compositions_cleaned.csv
      traceability_cleaned.csv

### Phase 2️⃣ : Design et Développement du Dashboard

**Philosophie de design :**

1. **Filtres progressifs** : Du macro (vue d'ensemble) au micro (produit spécifique)
2. **Filtres intelligents** : Toutes les visualisations réagissent aux filtres appliqués
3. **Contexte visuel** : Les jauges changent de couleur selon le benchmarking
4. **Détail utile** : Les info-bulles et tables ajoutent des détails sans surcharger l'écran

**Contraintes technique :**

- Gérer 69k produits avec filtres performants
- Calculer dynamiquement les statistiques par segment (moyenne, percentiles, z-scores)
- Afficher une carte du monde interactive en temps réel
- Préserver l'anonymat des marques

---

## Respect de l'anonymat : Architecture client-specific

### Le besoin

Fairly Made avait une demande clé : **permettre à chaque client de comparer ses produits à l'industrie textile, mais sans révéler les identités (ou les chiffres) des autres clients**.

### La solution : Onglets client-specific

Nous avons imaginé le dashboard ainsi : chaque client accède à une **version filtrée de son propre onglet Client View**.
    Les deux autres onglets ne servaient qu'à l'exercice et ne sont pas destinés à usage des clients

**Résultat :**
- Chaque client voit **ses données complètes** (pas d'anonymat pour lui-même)
- Chaque client voit **les statistiques globales anonymisées** (moyennes, benchmarks, % de l'industrie)
- Chaque client **n'a pas accès** aux détails des autres clients
- L'anonymat des autres marques est **garanti**

---


## 🛠️ Données utilisées

### Datasets source

Cet project repose sur **4 datasets anonymisés** fournis par Fairly Made :

| Dataset | Lignes | Usage |
|---------|--------|-------|
| `databird_impacts.csv` | ~69k | Scores environnementaux (5 critères + french single score) |
| `databird_products.csv` | ~69k | Métadonnées produits (marque, catégorie, collection, etc.) |
| `databird_products_compositions.csv` | ~128k | Composition matière (coton, polyester, etc. + caractéristiques) |
| `databird_traceability.csv` | ~varies | Étapes de fabrication et pays (géographie) |

### Les 5 impacts mesurés

1. **Climate Change** : kg CO2 équivalent
2. **Resource Use Fossils** : Megajoules (MJ)
3. **Eutrophication Fresh Water** : kg Phosphore équivalent
4. **Land Use** : Points (normalisés selon méthodologie ISO)
5. **Water Use** : Points (normalisés)

*+ le **French Single Score** : agrégation française depuis mai 2025 (obligatoire en France)*

### Qualité des données

- ✅ 73% des produits ont leur composition détaillée
- ✅ 96% ont des données de traçabilité
- ✅ 100% ont leurs impacts disponibles (sinon exclus du dataset)
- ⚠️ Certaines traçabilités partielles (pays inconnus pour certaines étapes)

---

## 📚 Notebooks et analyse

### `Projet_DAFT_Batch12_Fairly_Made_with_TOC.ipynb`

Ce notebook contient le **processus complet** d'exploration et nettoyage :

**Sections principales :**

1. **Exploration des datasets** : Dimensions, types, premiers regards
2. **Gestion des valeurs manquantes** : Stratégie par colonne
3. **Détection d'outliers** : Avec visualisations (boxplots, distributions)
4. **Préparation pour Power BI** : Export des datasets nettoyés

---

## 🎨 Screenshots et vidéo

Le dossier `dashboard/` contient :

- **3 screenshots** : Un pour chaque onglet du dashboard
- **1 vidéo de démonstration** : Walkthrough complet montrant :
  - Navigation entre les onglets
  - Utilisation des filtres
  - Lecture des jauges et courbes
---

---

## 🎓 Compétences validées

Ce projet a permis à l'équipe de valider les compétences attendues en fin de formation Data Analyst :

### Data Cleaning 🧹
- Gestion des données manquantes et incohérentes à grande échelle
- Validation et dédoublonnage
- Flagging des outliers plutôt que suppression

### Data Analysis 📊
- Analyse exploratoire de datasets complexes (4 tables relationnelles)
- Création de métriques (z-scores, percentiles, agrégations)
- Statistiques descriptives par segment

### Data Visualization 🎨
- Design de dashboard intuitif et progressif
- Utilisation stratégique des filtres pour interactivité
- Choix des bons graphiques pour le message (cartes, courbes, jauges, tables)

### Business Understanding 💼
- Comprendre un vrai cas client (Fairly Made) et sa problématique
- Traduire une demande business en solution data
- Penser en termes de valeur pour l'utilisateur final

### Sécurité et Anonymat 🛡️
- Concevoir un système multi-tenant pour préserver la confidentialité
- Implémenter des filtres forcés et des logiques de benchmarking justes
- Assurer l'équité des comparaisons peu importe le niveau de granularité

---

## 👥 Équipe

Ce projet a été réalisé par **3 alumnis Data Analyst** en formation chez Databird (Batch 12) :

- **Davide DE OLIVEIRA BUGALHO**
- **Agathe NAVEOS**
- **Cédric VAN DER HEYDEN**

En partenariat avec **Fairly Made** et mentorés par **Databird**.

---

## 📝 ⚖️ Conditions d'utilisation et statut des données

### 🎯 Statut du projet

- ✅ **Projet à but d'enseignement** : Fin de formation Data Analyst (Databird Batch 12)
- ✅ **Projet professionnel** : Partenariat réel avec Fairly Made
- ✅ **Onglet 3 (Client View)** : Élément potentiellement exploitable en production
- ℹ️ **Onglets 1 & 2** : Démonstration de compétences (consigne de formation)

### 🔒 À propos des données

**Important** : Ce projet a été réalisé **en partenariat avec Fairly Made** dans un **contexte pédagogique** (formation Data Analyst).

- ✅ Les données utilisées sont un **échantillon anonymisé et randomisé**
- ✅ Aucune donnée sensible ou confidentielle n'est publiée
- ✅ Les noms de marques sont codifiés et non identifiables
- ✅ Les données brutes complètes ne sont pas dans ce repository
- ✅ Ce qui est présenté ici représente le **processus et la méthodologie**, applicable à d'autres datasets

### 📋 Ce qui est partageable dans ce repository

- ✅ **Notebook d'analyse** : Code Python complet (nettoyage, analyse, insights)
- ✅ **Screenshots du dashboard** : Visuels des 3 onglets
- ✅ **Vidéo de démonstration** : Walkthrough complet du dashboard
- ✅ **Échantillons de données** : Quelques lignes anonymisées
- ✅ **Documentation** : Architecture, processus, méthodologie

### ❌ Ce qui ne l'est pas

- ❌ Les **données brutes complètes** (accord de confidentialité avec Fairly Made)
- ❌ Le fichier Power BI complet (`.pbix`)
- ❌ Données identifiantes ou spécifiques à un client

---

## 📖 Ressources et liens utiles

- 🔗 **Fairly Made** : https://www.fairlymade.com/
- 📊 **Power BI Documentation** : https://learn.microsoft.com/fr-fr/power-bi/
- 🐍 **Python Data Stack** : Pandas, NumPy, Matplotlib, Seaborn
- ♻️ **Analyse du Cycle de Vie (ACV)** : Méthodologie ISO 14040-44

---

## ❓ Questions ?

Pour toute question sur le projet, les données, ou le processus :
- Consultez le notebook : réponses détaillées sur chaque étape
- Regardez la vidéo de démonstration : mieux qu'une explication textuelle
- Explorez les screenshots : comprendre la structure du dashboard

---

**Dernière mise à jour** : Novembre 2025  
**Statut** : Projet de fin de formation ✅ Complété
