# 📊 Fairly Made x Databird

**Un dashboard d'analyse d'impact environnemental textile pour benchmarker ses produits face à l'industrie**

> 🤝 **Projet réalisé en partenariat avec Fairly Made**  
> 📚 **Contexte pédagogique** : Formation Data Analyst - Databird Batch 12  
> 🔒 **Données** : Échantillon anonymisé et randomisé à titre d'exemple

---

## 🎯 À propos du projet

### Le contexte

Ce projet a été réalisé dans le cadre d'une **formation Data Analyst chez Databird**, en partenariat avec **Fairly Made**, une scale-up créée en 2018 dont la mission est d'améliorer l'impact environnemental et social de l'industrie textile et cuir.

Fairly Made permet aux marques de mode de mesurer l'impact environnemental de leurs produits via une **Analyse du Cycle de Vie (ACV)** : matière première, teinture, tissage, transports... L'ACV génère des impacts sur 19 critères différents, dont 5 ont été retenus pour ce projet.

### La problématique

Fairly Made disposait d'un outil affichant **de manière très détaillée** l'impact de chaque produit, mais de **manière isolée** (zoom micro). Les clients avaient besoin de :

1. **Comprendre leur industrie** : Où se situent leurs collections et catégories dans le textile en général ?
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

**📊 Onglets 1 & 2 - Analysis & Trend Curves (Consigne Databird + Démonstration de compétences)**

En complément, nous avons créé deux onglets de démonstration de nos capacités analytiques :
- ✅ Une **vue d'ensemble** complète de l'industrie textile (toutes les marques, anonymisées)  
- ✅ Une **analyse exploratoire approfondie** des tendances d'impact par segment  
- ✅ Ces onglets constituent la démonstration des compétences attendues à l'issue de la formation Data Analyst

---

## 📋 Périmètre du projet

**Contexte académique et professionnel :**

Ce projet s'inscrit dans deux cadres complémentaires :

| Aspect | Détail |
|--------|--------|
| **Contexte** | Projet de fin de formation Data Analyst - Databird Batch 12 |
| **Demande client réelle** | Fairly Made a requis un outil de benchmarking client-specific (Onglet 3) |
| **Consigne de formation** | Réaliser une analyse complète de données et un dashboard de démonstration de compétences (Onglets 1 & 2) |
| **Livrable final** | Dashboard Power BI intégrant ces deux dimensions |

**Distinction des livrables :**

- **Onglet 3 (Client View)** : ✅ Réponse opérationnelle à la demande Fairly Made
  - Destiné aux clients Fairly Made en production
  - Client-specific (pré-filtré par marque)
  - Préserve l'anonymat de l'industrie

- **Onglets 1 & 2 (Analysis + Trend Curves)** : ✅ Démonstration de compétences (consigne Databird)
  - Montrent la capacité à explorer, analyser et visualiser des données complexes
  - Constituent un portfolio piece de fin de formation
  - Servent aussi de support démonstration à Fairly Made de nos capacités analytiques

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
- Création de métriques agrégées (scores moyens, z-scores, percentiles)
- Analyse exploratoire pour identifier les tendances

**2. Design du Dashboard**
- 3 onglets complémentaires pour une navigation progressive
- Filtres dynamiques pour explorer par marque, catégorie, collection, matière
- Visualisations interactives (cartes, courbes, jauges, distributions)
- Indicateurs contextuels (moyennes de panel, benchmarking)

**3. Déploiement**
- Dashboard Power BI en environnement client-ready
- Documentation pour les utilisateurs finaux (clients Fairly Made)

---

## 📈 Le Dashboard en détail

**Structure générale :** Le dashboard comprend 3 onglets complémentaires :
- **Onglets 1 & 2** : Analyse de l'industrie textile (démonstration de compétences Databird)
- **Onglet 3** : Outil client-specific pour Fairly Made (réponse à la demande)

Chaque onglet sera présenté ci-dessous avec sa finalité explicite.

---

### 🔍 Onglet 1 : Analysis (Vue d'ensemble - DÉMONSTRATION DATABIRD)

Cet onglet offre une **vision globale du dataset** et des **caractéristiques de disponibilité des données**.

**En haut : KPIs du panel**
- 📦 **69k produits** disponibles
- 🏢 **32 marques** représentées
- 📋 **73%** des produits ont leur composition détaillée
- 🌍 **96%** ont des données de traçabilité
- ♻️ **% de produits** avec impacts connus

**À gauche : Filtres interactifs**
- Marque (account_name)
- Catégorie (clothing type)
- Collection
- Caractéristique matière (organic, recycled, etc.)

**Au centre : Carte du monde interactive**
Visualise géographiquement où sont fabriqués les produits du panel — sensible aux filtres appliqués.

**À droite : 2 graphiques de répartition**
- 🥧 Pie chart : Distribution des **catégories** (pantalons, robes, vestes, etc.)
- 🥧 Pie chart : Distribution des **matières premières** (coton, polyester, lin, etc.)

**Utilité** : Comprendre rapidement la composition du panel, les données disponibles, et explorer géographiquement l'ensemble de l'industrie textile. **C'est une démonstration de capacités d'analyse exploratoire.**

---

### 📊 Onglet 2 : Trend Curves Impact (Analyse des tendances - DÉMONSTRATION DATABIRD)

Cet onglet affiche les **tendances d'impact par segment** (catégorie, collection, marque).

**En haut : Filtres et KPIs**
- 3 segments de filtrage (marque, catégorie, collection)
- Bandeau affichant les **moyennes du panel** pour les 5 impacts + french single score

**Les 3 visualisations principales**

Chacune suit le même modèle : un **histogramme du nombre de produits** + **5 courbes (z-scores)** pour les impacts.

1. **"Trend curves of 5 impact scores by category"** (gauche)
   - Compare les impacts par type de vêtement (pantalons, robes, etc.)
   - Identify quelle catégorie a l'impact le plus élevé

2. **"Trend curves of the 5 impact scores by collection"** (droite)
   - Montre comment varient les impacts d'une collection à l'autre
   - Utile pour les clients : voir leurs collections les unes vs. les autres

3. **"Trend curves of the 5 impact scores by brand"** (largeur complète)
   - Vue de toutes les marques du panel
   - Benchmarking anonyme : où se situe mon impact vs. les concurrents ?

**Les 5 impacts suivis :**
- 🌍 **Climate Change** (kg CO2 équivalent)
- ⚡ **Resource Use Fossils** (MJ)
- 💧 **Eutrophication Fresh Water** (kg P équivalent)
- 🌱 **Land Use** (points normalisés)
- 💦 **Water Use** (points normalisés)

**Info-bulle contextuelle** : Survolez un segment pour voir la répartition des matières premières utilisées — c'est crucial pour comprendre *pourquoi* les impacts varient.

**Utilité** : Identifier rapidement les tendances et leviers d'amélioration. **C'est une démonstration de capacités en analyse approfondie et visualisation de données complexes.**

---

### 🎯 Onglet 3 : Client View (Outil de comparaison - DEMANDE FAIRLY MADE)

Cet onglet est **l'outil central** et **le cœur du respect de l'anonymat** : il est **pré-filtré sur la marque du client** (son accès au dashboard est client-specific).

**Architecture de l'onglet :**
- 🔒 **Filtre forcé** sur la marque du client (invisible/non modifiable)
- ✅ Le client explore **uniquement ses propres produits** via des filtres progressifs
- 📊 Il se compare **au panel du même niveau de filtre** (logique & juste)
- 🛡️ **Anonymat préservé** : il ne voit pas les noms des autres marques, juste les statistiques du panel

**Logique clé des filtres :**

**Les filtres sont combinables indépendamment** — on compare toujours "pommes à pommes", au même niveau que les filtres appliqués :

1. **Sans filtre** : Ses 6 moyennes (tous produits) vs. **Panel global** (tous les produits de l'industrie)
2. **Filtre Catégorie = "Dresses"** : Ses 6 moyennes (ses robes) vs. **Panel des Dresses** (robes de l'industrie)
3. **Filtre Collection = "FW25"** : Ses 6 moyennes (ses produits FW25, toutes catégories) vs. **Panel FW25** (produits FW25 de l'industrie, toutes catégories)
4. **Filtre Catégorie + Collection = "Dresses" + "FW25"** : Ses 6 moyennes (ses robes FW25) vs. **Panel Dresses FW25** (robes FW25 de l'industrie)
5. **Filtre Product** : Les 6 scores du produit vs. **Panel de sa catégorie**

**Pourquoi c'est intelligent** : Peu importe comment on filtre, on compare toujours au même niveau de granularité. Robes à robes, FW25 à FW25, robes FW25 à robes FW25, etc.

**Exemple concret avec Nexara Fashion :**
- *"Sans filtre : mes 6 moyennes (tous produits) vs. panel global"*
- *"Filtre 'Dresses' : mes 6 moyennes (robes) vs. panel des robes"*
- *"Filtre 'FW25' : mes 6 moyennes (tous mes produits FW25) vs. panel des produits FW25"*
- *"Filtre 'Dresses' + 'FW25' : mes 6 moyennes (robes FW25) vs. panel des robes FW25"*
- *"Sélectionne 'Robe_Coton_Bio_FW25' : ses 6 scores vs. panel des robes"*

**En haut : KPIs du panel (dynamiques selon les filtres)**
- Affichent les **6 moyennes du panel au même niveau que les filtres appliqués**
- Sans filtre → moyennes du panel global
- Filtre Dresses → moyennes du panel des Dresses
- Filtre Dresses + FW25 → moyennes du panel des Dresses FW25
- Etc.

**Jauges visuelles (très visuelles !) :**
- Une jauge pour chaque impact + french single score
- 🟢 **Vert** = les scores du client sont **meilleurs** que la moyenne du panel (au même niveau)
- 🟡 **Jaune** = les scores du client sont **pires** que la moyenne du panel (au même niveau)
- **Elles changent en temps réel** : modifiez un filtre, les jauges se mettent à jour + le benchmark change aussi

**À gauche : Sélecteurs (filtrés sur la marque du client)**
- **Catégorie** : *ses* catégories uniquement
- **Collection** : *ses* collections uniquement (dynamique selon la catégorie)
- **Product** : *ses* produits uniquement (dynamique selon catégorie/collection)

**Au centre : "Trend curves of the 5 impact scores by amount of components"**
- Même structure que l'onglet 2, mais au lieu de "par catégorie/marque", c'est **par nombre de composants**
- Les produits avec peu de composants vs. beaucoup de composants : quel impact ?
- Aide à identifier si la complexité du produit influence ses impacts

**À droite : "Top 10 countries represented"**
- Graphique en barres horizontales
- Montre les 10 pays les plus représentés dans le contexte actuel (filtres appliqués)
- Permet de voir : "Mes produits sont-ils fabriqués dans les mêmes régions que le panel ?"

**En bas : "French single score average by composition"**
- Table affichant le **french single score moyen par matière première**
- Ordre décroissant : les matières les **moins respectueuses** en haut
- Permet d'identifier rapidement : "Le coton bio a quel impact comparé au coton conventionnel ?" ou "Le polyester recyclé vs. polyester neuf ?"

**Utilité** : C'est l'outil de **benchmarking progressif** : du macro (tous mes produits) au micro (un produit spécifique), toujours avec une comparaison juste à l'industrie. **C'est la réponse directe à la demande Fairly Made.**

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
│   └── sample_data/
│       ├── impacts_sample.csv         # Échantillon des impacts (5 lignes)
│       ├── products_sample.csv        # Échantillon des produits (5 lignes)
│       ├── products_compositions_sample.csv  # Composition (5 lignes)
│       └── traceability_sample.csv    # Traçabilité (5 lignes)
│       # Note : Les données complètes n'sont pas dans le repo
│       # (accord de confidentialité avec Fairly Made)
│
├── dashboard/
│   ├── screenshots/
│   │   ├── 01_analysis_tab.png
│   │   ├── 02_trend_curves_tab.png
│   │   └── 03_client_view_tab.png
│   ├── demo_video.mp4                 # Vidéo de démonstration du dashboard
│   └── Fairly_Made_Dashboard.pbix    # Fichier Power BI (si sharepoint)
│
└── docs/
    └── data_dictionary.md             # Description détaillée des variables
```

---

## 🔄 Processus de travail

### Phase 1️⃣ : Nettoyage et Préparation (Notebook)

**Problèmes rencontrés et solutions :**

- **Valeurs manquantes** : Certains produits n'avaient pas tous leurs impacts ou compositions disponibles
  - ✅ Gestion au cas par cas (suppression vs. imputation selon le contexte)

- **Doublons et incohérences** : Certains product_ids apparaissaient plusieurs fois avec des informations conflictuelles
  - ✅ Dédoublonnage et validation des données primaires

- **Outliers** : Quelques produits avaient des impacts extrêmes (erreur d'ACV ou cas réels ?)
  - ✅ Flagged dans une colonne `is_outlier` pour traçabilité sans suppression

- **Composition hétérogène** : Pas tous les produits avaient leurs matières détaillées
  - ✅ Création de catégories de données (% avec composition, % avec traçabilité, etc.)

### Phase 2️⃣ : Analyse Exploratoire

**Insights clés générés :**

- Distribution des impacts par **matière première** (coton vs. polyester vs. lin...)
- Variation des impacts par **catégorie** (ex: les dresses ont un impact moyen de X kg CO2)
- Corrélation entre **nombre de composants** et **impacts environnementaux**
- Influence de la **géographie** (pays de fabrication) sur les impacts
- Créations de **z-scores** pour une comparaison juste entre impacts (différentes unités)

### Phase 3️⃣ : Design et Développement du Dashboard

**Philosophie de design :**

1. **Progressive disclosure** : Du macro (vue d'ensemble) au micro (produit spécifique)
2. **Filtres intelligents** : Toutes les visualisations réagissent aux filtres appliqués
3. **Contexte visuel** : Les jauges changent de couleur selon le benchmarking
4. **Détail utile** : Les info-bulles et tables ajoutent des détails sans surcharger l'écran

**Défis technique résolus :**

- ✅ Gérer 69k produits avec filtres performants
- ✅ Calculer dynamiquement les statistiques par segment (moyenne, percentiles, z-scores)
- ✅ Afficher une carte du monde interactive en temps réel
- ✅ Préserver l'anonymat des marques (affichage par code, pas par nom)

---

## 🛡️ Respect de l'anonymat : Architecture client-specific

### Le défi

Fairly Made avait une demande clé : **permettre à chaque client de comparer ses produits à l'industrie textile, mais sans révéler les identités (ou les chiffres) des autres clients**.

### La solution : Onglets client-specific

Le dashboard est **multi-tenant** : chaque client accède à une **version filtrée de son propre onglet Client View**.

**Fonctionnement :**
```
Fairly Made Dashboard
├─ Onglet 1 (Analysis) : Visible par tous les clients
│  └─ Explore l'industrie complète (anonymisée)
│     [DÉMONSTRATION DE COMPÉTENCES DATABIRD]
│
├─ Onglet 2 (Trend Curves) : Visible par tous les clients  
│  └─ Benchmarking anonyme des catégories/collections/marques
│     [DÉMONSTRATION DE COMPÉTENCES DATABIRD]
│
└─ Onglet 3 (Client View) : **PERSONNALISÉ PAR CLIENT**
   ├─ Client A : Voit uniquement ses produits/collections/catégories
   ├─ Client B : Voit uniquement ses produits/collections/catégories
   └─ Tous se comparent au panel global (anonymisé)
      [DEMANDE FAIRLY MADE]
```

**Résultat :**
- ✅ Chaque client voit **ses données complètes** (pas d'anonymat pour lui-même)
- ✅ Chaque client voit **les statistiques globales anonymisées** (moyennes, benchmarks, % de l'industrie)
- ✅ Chaque client **n'a pas accès** aux détails des autres clients
- ✅ L'anonymat des autres marques est **garanti**

### Exemple

**Client = Brand_X :**
- Onglet Client View → pré-filtré sur Brand_X
- Peut explorer : ses pantalons, ses robes, ses collections, ses matières
- Voit : "Ma robe coton bio = score 4.5" vs. "Moyenne industrie = score 6.2"
- Ne voit **pas** : Qui produit des scores de 6.2, quelles autres marques existent, leurs chiffres

**Client = Brand_Y :**
- Onglet Client View → pré-filtré sur Brand_Y
- Voit ses données **complètement différentes** (ses propres produits)
- Voit : "Ma robe coton bio = score 5.8" vs. "Moyenne industrie = score 6.2"
- Ne voit **pas** : Les données de Brand_X ou des autres marques

---

## 💡 Exemples concrets d'utilisation

### Structure des cas d'usage

- **Cas 1 & 2** : Illustrations possibles de l'Onglet 3 (Client View) - **Demande Fairly Made**
- **Cas 3** : Utilisation des Onglets 1 & 2 pour analyse exploratoire - **Démonstration Databird**

---

### Cas 1️⃣ : Une marque veut évaluer sa collection printemps

1. L'utilisateur va à l'onglet **Client View** (onglet 3) → voit rapidement ses KPIs
2. Il filtre par **Collection = "Spring 2024"** → les jauges et graphiques se mettent à jour
3. Il compare ses résultats vs. le panel au même niveau de filtrage
4. Il identifie que ses **robes** ont un impact eau très élevé → il regarde la répartition de matière → 80% coton conventionnel
5. **Action** : Passer à 50% coton bio pour la prochaine itération

---

### Cas 2️⃣ : Nexara Fashion analyse ses produits vs. l'industrie (progressivement)

1. Nexara Fashion accède au dashboard → l'onglet **Client View** est pré-filtré sur **sa marque**
2. **Étape 1 (sans filtre)** : Voit ses 6 moyennes (tous produits) vs. **panel global**
   - "Mon Climate Change moyen = 8.2 kg CO2 vs. 7.5 pour l'industrie → je suis pire de 10%"
   - Benchmark = tous les produits du panel
3. **Étape 2 (filtre Catégorie = "Dresses")** : Voit ses 6 moyennes (robes) vs. **panel des Dresses**
   - "Mes robes = 9.1 kg CO2 vs. 8.0 pour les robes du panel"
   - Les jauges se mettent à jour + **le benchmark change** (maintenant = robes uniquement)
   - Découvre qu'elle est pire en robes qu'en global !
4. **Étape 3 (ajoute Collection = "FW25")** : Voit ses 6 moyennes (robes FW25) vs. **panel des Dresses FW25**
   - "Mes robes FW25 = 9.3 kg CO2 vs. 8.2 pour les robes FW25 du panel"
   - Benchmark = robes FW25 uniquement
   - C'est encore pire → problème spécifique à FW25
5. **Étape 4 (sélectionne Product = "Robe_Coton_Bio")** : Les 6 scores du produit vs. **panel des Dresses**
   - "Ma Robe_Coton_Bio = 8.5 kg CO2 vs. 8.0 pour les robes du panel"
   - Benchmark retourne au niveau des Dresses (catégorie du produit)
   - Elle regarde la table composition → identifie que ce n'est pas spécifique au coton bio
6. **Actions** : Nexara identifie que ses robes FW25 **en général** sont problématiques (pas la matière)

---

### Cas 3️⃣ : Analyse exploratoire - Exploration de l'industrie (Onglets 1 & 2)

*Exemple d'utilisation des onglets de démonstration - Consigne Databird*

Un data analyst interne à Fairly Made (ou un étudiant consultant) souhaite explorer les tendances globales de l'industrie textile :

1. Il accède à l'onglet **Analysis** (onglet 1) → voit rapidement les KPIs du panel complet (69k produits, 32 marques)
2. Il regarde la **carte du monde** → identifie que 60% des produits viennent d'Asie
3. Il va à l'onglet **Trend Curves Impact** (onglet 2) → explore les courbes par catégorie
4. Il découvre que les **dresses** ont un impact Climate Change 20% plus élevé que les pantalons
5. Il filtre par **matière = coton bio** pour voir l'impact de cette matière sur l'industrie
6. **Insights** : Il documente ces tendances pour une présentation interne ou pour affiner la stratégie d'offre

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
4. **Création de métriques** : Z-scores, percentiles, moyennes par segment
5. **Insights exploratoires** : Corrélations, distributions clés
6. **Préparation pour Power BI** : Export des datasets nettoyés

**À reproduire :**
```bash
jupyter notebook notebooks/Projet_DAFT_Batch12_Fairly_Made_with_TOC.ipynb
```

---

## 🎨 Screenshots et vidéo

Le dossier `dashboard/` contient :

- **3 screenshots** : Un pour chaque onglet du dashboard
- **1 vidéo de démonstration** : Walkthrough complet (5-10 min) montrant :
  - Navigation entre les onglets
  - Utilisation des filtres
  - Lecture des jauges et courbes
  - Cas d'usage concret

---

## 📊 Métriques clés du projet

| Métrique | Valeur |
|----------|--------|
| Produits analysés | 69k |
| Marques représentées | 32 |
| Catégories de vêtements | ~15 |
| Matières premières uniques | ~40 |
| Lignes de données brutes | ~128k |
| Taux de complétude (composition) | 73% |
| Taux de complétude (traçabilité) | 96% |
| Onglets du dashboard | 3 |
| Visualisations interactives | 8+ |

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

Ce projet a été réalisé par **3 étudiants Data Analyst** en formation chez Databird (Batch 12) :

- **Davide DE OLIVEIRA BUGALHO**
- **Agathe NAVEOS**
- **Cédric VAN DER HEYDEN**

En partenariat avec **Fairly Made** et mentorés par **Databird**.

---

## 📝 ⚖️ Conditions d'utilisation et statut des données

### 🎯 Statut du projet

- ✅ **Projet académique** : Fin de formation Data Analyst (Databird Batch 12)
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
- ✅ **Échantillons de données** : Quelques lignes anonymisées (5 lignes par table)
- ✅ **Documentation** : Architecture, processus, méthodologie

### ❌ Ce qui ne l'est pas

- ❌ Les **données brutes complètes** (accord de confidentialité avec Fairly Made)
- ❌ Le fichier Power BI complet (`.pbix`)
- ❌ Données identifiantes ou spécifiques à un client

### 📜 Permission et crédits

Ce projet est partagé avec l'approbation de Fairly Made. Attribution appréciée si réutilisé.

**Fairly Made** : https://www.fairlymade.com/ | Scale-up créée en 2018 pour améliorer l'impact environnemental et social de l'industrie textile et cuir.

---

## 🚀 Prochaines étapes possibles

Si ce projet était poursuivi, voici des évolutions intéressantes :

- ✨ **Prédictions** : Modèle ML pour prédire l'impact d'une composition avant production
- 🌍 **Supply chain optimization** : Recommander les meilleurs pays de fabrication par impact
- 📱 **Mobile app** : Version mobile du dashboard pour consultations rapides
- 🔔 **Alertes intelligentes** : Notifier les clients quand leur impact dépasse un seuil
- 🎯 **Objectifs durabilité** : Outil de goal-setting pour réduire progressivement les impacts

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
