# 🌍 Où exporter nos produits ? Analyse des marchés agroalimentaires mondiaux

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Données](https://img.shields.io/badge/Données-FAO%202017-2E7D32)

> **En une phrase :** à partir des données publiques de la FAO, nous avons identifié les pays les plus prometteurs pour qu'une start-up française de l'agroalimentaire exporte quatre produits de base, en croisant deux méthodes d'analyse.

![Méthode 2 : les 5 meilleurs scores par produit](images/methode2_scores.png)

## Sommaire

- [Le contexte](#le-contexte)
- [Chiffres clés](#chiffres-clés)
- [Les données](#les-données)
- [La démarche](#la-démarche)
- [Résultats](#résultats)
- [Recommandations](#recommandations)
- [Limites et pistes d'amélioration](#limites-et-pistes-damélioration)
- [Lancer le projet](#lancer-le-projet)
- [Structure du dépôt](#structure-du-dépôt)
- [Ma contribution](#ma-contribution)
- [Ce que j'ai appris](#ce-que-jai-appris)
- [Auteur](#auteur)

## Le contexte

> 👥 **Projet d'équipe** réalisé à quatre étudiants dans le cadre de la Clinique de l'IA (PGE1, aivancity).
>
> **Ma contribution :** les stratégies de sélection des pays (méthode des filtres et score pondéré sur 100) et les recommandations business qui en découlent. Voir [Ma contribution](#ma-contribution) pour le détail.

AIGriTech (cas d'étude) est une start-up française de l'agroalimentaire. Elle veut vendre ses produits à l'étranger, mais ne sait pas encore dans quels pays.

**La question posée :** les données de la FAO permettent-elles de choisir vers quels pays exporter ? Si oui, lesquels ?

**La réponse :** oui. Deux méthodes d'analyse différentes désignent en grande partie les mêmes pays, ce qui rend les recommandations solides.

## Chiffres clés

| | |
|:-:|---|
| **176 600** | lignes de données brutes analysées |
| **170** | pays étudiés |
| **4** | produits : blé, lait, sucre, légumes |
| **2** | méthodes indépendantes : filtres successifs et score sur 100 |
| **3 à 5 sur 5** | pays en commun entre les deux méthodes, selon le produit |

## Les données

| Fichier | Contenu | Taille |
|---|---|---|
| `DisponibiliteAlimentaire_2017.csv` | Production, importations, exportations et consommation de 98 produits dans 174 pays, en 2017 | 176 600 lignes |
| `Population_2000_2018.csv` | Population de chaque pays de 2000 à 2018 | 4 411 lignes |

Source : [FAOSTAT](https://www.fao.org/faostat/fr/), bilans alimentaires de l'Organisation des Nations unies pour l'alimentation et l'agriculture.

## La démarche

### L'idée de départ

Un bon pays cible est un pays qui :
1. **achète à l'étranger** plus qu'il ne vend (sinon c'est un concurrent) ;
2. **achète beaucoup** (c'est un grand marché) ;
3. **consomme beaucoup** par habitant (le besoin est réel) ;
4. **dépend de l'étranger** (sa production ne lui suffit pas).

### Les étapes

| # | Étape | Résultat |
|:-:|---|---|
| 1 | Chargement et contrôle qualité | Aucun doublon, aucune valeur manquante dans les données brutes |
| 2 | Jointure avec la population 2017 (`pd.merge`) | Une population pour chacun des 174 pays |
| 3 | Sélection argumentée des produits et des mesures | 4 produits et 4 mesures, chacun justifié par un argument métier et un argument données |
| 4 | Restructuration avec `pivot_table` | Un tableau propre : 680 lignes (170 pays × 4 produits) |
| 5 | Traitement des valeurs manquantes | Pays sans importations supprimés, exportations et production manquantes mises à 0 |
| 6 | Création d'indicateurs | Solde importateur, consommation totale, part importée |
| 7 | Statistiques descriptives | Moyenne, médiane, écart-type, boîtes à moustaches |
| 8 | **Méthode 1 : filtres successifs** | Top 5 des acheteurs nets par produit |
| 9 | **Méthode 2 : score sur 100** | Classement des pays, avec test de sensibilité |
| 10 | Comparaison des méthodes et recommandations | Pays prioritaires par produit |

### Ce que montrent les statistiques descriptives

Pour les quatre produits, la moyenne des importations est **3 à 10 fois plus élevée que la médiane** : le marché est concentré dans quelques très grands pays acheteurs. C'est pour cela que la médiane sert de seuil dans les filtres, et que le score utilise un logarithme.

![Importations : moyenne et médiane](images/importations_moyenne_mediane.png)

La consommation par habitant varie beaucoup moins, sauf pour le lait, où les habitudes alimentaires sont très différentes d'un pays à l'autre (de 1 kg à 458 kg par habitant et par an).

![Consommation par habitant](images/consommation_boxplot.png)

### Méthode 1 : les filtres

Les pays passent par 4 filtres successifs. À chaque filtre, ceux qui ne remplissent pas la condition sont éliminés.

| Filtre | Question | Règle |
|:-:|---|---|
| 1 | Est-ce un acheteur net ? | solde importateur > 0 |
| 2 | Est-ce un grand marché ? | importations > médiane du produit |
| 3 | Les habitants en ont-ils besoin ? | consommation par habitant > médiane du produit |
| 4 | Le pays dépend-il de l'étranger ? | part importée entre 20 % et 200 % |

![Méthode 1 : les 5 plus gros acheteurs nets par produit](images/methode1_acheteurs_nets.png)

### Méthode 2 : le score sur 100

Au lieu d'éliminer, on note chaque pays puis on les classe :

**Score = 60 % × note de volume + 40 % × note de besoin**

- **Note de volume** : logarithme du solde importateur, ramené entre 0 et 1 (normalisation min-max). Le logarithme évite que les géants écrasent tous les autres pays.
- **Note de besoin** : rang en pourcentage de la consommation par habitant.
- **Test de sensibilité** : avec des pondérations de 70/30 et 50/50, les mêmes pays restent en tête. Le classement ne dépend donc pas d'un choix arbitraire.

<details>
<summary><b>Exemple de calcul : le Maroc pour le blé</b></summary>

| Étape | Calcul | Résultat |
|---|---|:-:|
| Note de volume | (log 3 646 − log 3) ÷ (log 10 175 − log 3) | **0,874** |
| Note de besoin | 183 kg par habitant : 119e sur 122 pays | **0,975** |
| Score | (0,6 × 0,874 + 0,4 × 0,975) × 100 | **91,4 / 100** |

</details>

## Résultats

Les pays retenus par **les deux méthodes** sont les recommandations les plus solides :

| Produit | Pays prioritaires | À étudier (une seule méthode) |
|---|---|---|
| 🌾 Blé | **Algérie, Égypte, Maroc, Italie** | Espagne, Iraq |
| 🥛 Lait | **Italie, Mexique, Royaume-Uni, Espagne, Algérie** | — |
| 🥬 Légumes | **Allemagne, États-Unis, Japon, Canada** | Royaume-Uni, Hong Kong |
| 🍬 Sucre | **Malaisie, États-Unis, Italie** | Arabie saoudite, Canada, Royaume-Uni, Maroc |

## Recommandations

1. **Blé : viser le Maghreb et le Moyen-Orient.** L'Algérie, l'Égypte et le Maroc achètent beaucoup, consomment beaucoup et sont proches de la France.
2. **Lait : viser l'Europe du Sud et le Mexique.** L'Italie et l'Espagne font partie du marché unique européen, et le Mexique est le premier acheteur net.
3. **Légumes : commencer par l'Allemagne.** Pour des produits frais, la proximité compte.
4. **Sucre : viser les grands marchés** (États-Unis, Malaisie, Italie), puisque tous les pays en consomment à peu près autant.
5. **Commencer par les pays multi-produits.** L'Italie, l'Espagne et le Royaume-Uni sont des cibles pour 3 produits sur 4 : une seule implantation peut en servir plusieurs.

## Limites et pistes d'amélioration

| Limite | Conséquence |
|---|---|
| Une seule année (2017) | Impossible de voir si un marché grandit ou diminue |
| Pas de prix ni de pouvoir d'achat | Un gros acheteur peut acheter à très bas prix |
| Pas de douane, de distance ni de concurrence | Le coût d'entrée sur le marché reste inconnu |
| Pas de risque pays | Certains pays ressortent alors qu'ils sont en crise |
| Valeurs manquantes remplacées par 0 | C'est une hypothèse, pas une certitude |
| Territoires sans données alimentaires | Certains marchés possibles ne sont pas étudiés |

**Pour aller plus loin :**
- [ ] Ajouter le PIB par habitant, la distance à la France et les droits de douane au score
- [ ] Refaire l'analyse sur plusieurs années pour repérer les marchés en croissance
- [ ] Créer un tableau de bord interactif (Streamlit) pour explorer les scores par pays

## Lancer le projet

```bash
git clone https://github.com/Franckhit/analyse-export-agroalimentaire.git
cd analyse-export-agroalimentaire
pip install -r requirements.txt
jupyter notebook agro_2026_simplifie.ipynb
```

Les deux fichiers CSV doivent être dans le même dossier que le notebook.

## Structure du dépôt

```
├── agro_2026_simplifie.ipynb          # Notebook complet de l'analyse
├── DisponibiliteAlimentaire_2017.csv  # Données FAO : bilans alimentaires
├── Population_2000_2018.csv           # Données FAO : population
├── rapport_projet.pdf                 # Rapport de la démarche
├── presentation_projet.pptx           # Présentation des recommandations
├── images/                            # Graphiques utilisés dans ce README
├── requirements.txt                   # Bibliothèques Python nécessaires
└── .gitignore
```

## Ma contribution

Ce projet a été réalisé en équipe de quatre. J'ai pris en charge la partie qui transforme l'analyse en décision :

- **La conception des deux stratégies de sélection des pays** : les 4 filtres successifs (méthode 1) et le score pondéré sur 100 (méthode 2), avec la normalisation logarithmique, la pondération volume/besoin et l'exemple de calcul détaillé du Maroc.
- **La validation des résultats** : le test de sensibilité des coefficients (70/30, 60/40, 50/50) et la comparaison des deux méthodes.
- **Les recommandations business** : le choix des pays prioritaires par produit, la stratégie d'implantation (en commençant par les pays multi-produits) et les pistes pour la suite.

Mes coéquipiers ont travaillé sur le cadrage de la question, le choix des données, la préparation et le nettoyage. Lors de la soutenance, la présentation orale a été répartie entre les quatre membres de l'équipe.

## Ce que j'ai appris

- **Justifier chaque choix** avec un argument métier et un argument données, plutôt que de tout analyser.
- **Se méfier de la moyenne** quand quelques valeurs extrêmes dominent : la médiane décrit mieux un cas typique.
- **Transformer les données** (logarithme, normalisation) pour comparer des pays de tailles très différentes.
- **Valider un résultat** en croisant deux méthodes indépendantes et en testant la sensibilité des paramètres.
- **Traduire une analyse en recommandations concrètes**, en étant transparent sur ses limites.

## Compétences mobilisées

`Python` · `pandas` · `numpy` · `matplotlib` · nettoyage de données · jointures · restructuration (`pivot_table`) · statistiques descriptives · création d'indicateurs · scoring multicritère · normalisation · analyse de sensibilité · data visualisation · recommandations business

## Auteur

**Yetjli Franck Toure**, étudiant en 1re année de data science et IA à aivancity · GitHub : [@Franckhit](https://github.com/Franckhit)
