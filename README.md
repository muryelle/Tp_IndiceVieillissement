# TP – Analyse spatiale et cartographie de l'indice de vieillissement des communes de France métropolitaine (RP 2023)

## 1. Contexte et problématique

Le vieillissement démographique constitue un enjeu majeur de l'aménagement et du développement des territoires. Il influence notamment les besoins en équipements et services publics, l'offre de soins, les politiques de mobilité, le logement et l'organisation des services à la population.

Toutefois, ce phénomène ne se manifeste pas de manière uniforme dans l'espace. Certains territoires présentent une population relativement jeune, tandis que d'autres connaissent une proportion plus importante de personnes âgées. Ces contrastes peuvent s'observer entre communes, mais également entre départements et grandes régions géographiques.

Dans ce TP, vous mobiliserez les données du recensement de la population 2023 de l'Insee et les données géographiques de l'IGN afin de mesurer, représenter et analyser les disparités territoriales du vieillissement démographique en France métropolitaine.

**Problématique :** Dans quelle mesure le vieillissement démographique varie-t-il d'une commune à l'autre en France métropolitaine, et comment ces disparités évoluent-elles lorsque l'on change d'échelle géographique ?

## 2. Objectifs pédagogiques

Ce travail pratique vise à vous familiariser avec une démarche complète d'analyse spatiale à partir de données statistiques et géographiques officielles.

À l'issue de ce TP, vous devrez être capables de :

1. **Comprendre et définir un indicateur démographique :** expliquer la construction de l'indice de vieillissement, son intérêt et ses limites pour caractériser la structure par âge d'une population.
2. **Identifier et documenter des sources de données :** rechercher, télécharger et préparer des données statistiques de l'Insee ainsi que des données géographiques de référence de l'IGN.
3. **Traiter et calculer un indicateur :** identifier les classes d'âge pertinentes, agréger correctement les effectifs de population et calculer l'indice en prenant en compte les éventuels dénominateurs nuls.
4. **Réaliser une jointure spatiale :** associer les résultats statistiques aux géométries communales et contrôler la qualité de la correspondance entre les deux jeux de données.
5. **Produire des représentations cartographiques :** réaliser deux cartes thématiques, l'une à l'échelle communale et l'autre à l'échelle départementale, en adaptant les choix de représentation à chaque niveau géographique.
6. **Analyser et interpréter les résultats :** identifier les contrastes spatiaux, discuter les différences entre échelles et formuler une interprétation géographique argumentée.
7. **Garantir la reproductibilité :** documenter les sources, les traitements, les choix méthodologiques et les paramètres cartographiques afin de permettre la vérification et la reproduction des résultats.

## 3. Comprendre l'indicateur : l'indice de vieillissement

### 3.1. Définition et mode de calcul

L'indice de vieillissement mesure le rapport entre la population âgée de 65 ans ou plus et la population âgée de moins de 20 ans.

Il exprime le nombre de personnes de 65 ans ou plus pour 100 personnes de moins de 20 ans.

**Formule de calcul :**

IV = (Population de 65 ans ou plus / Population de moins de 20 ans) × 100

Avec :

- **Population de 65 ans ou plus :** ensemble des personnes âgées de 65 ans et plus.
- **Population de moins de 20 ans :** ensemble des personnes âgées de 0 à 19 ans révolus.

### 3.2. Interpréter l'indice

L'indice permet de comparer le poids relatif des populations âgées et jeunes dans un territoire.

| Valeur de l'indice | Interprétation |
|---|---|
| IV inférieur à 100 | Les moins de 20 ans sont plus nombreux que les 65 ans et plus. |
| IV égal à 100 | Les deux populations sont en effectifs égaux. |
| IV supérieur à 100 | Les 65 ans et plus sont plus nombreux que les moins de 20 ans. |

**Exemple :** un indice de 150 signifie que le territoire compte 150 personnes de 65 ans ou plus pour 100 personnes de moins de 20 ans.

Le seuil de 100 constitue donc une référence importante pour construire la légende de vos cartes et faciliter la lecture des résultats.

### 3.3. Portée et limites de l'indicateur

L'indice de vieillissement permet de caractériser la structure par âge d'une population, mais il ne mesure pas directement la part des personnes âgées dans la population totale.

Deux communes peuvent présenter le même indice tout en ayant des structures démographiques très différentes en termes d'effectifs et de poids des personnes âgées.

Il ne renseigne pas non plus, à lui seul, sur les causes du vieillissement : migrations résidentielles, baisse de la natalité, augmentation de l'espérance de vie ou départ des jeunes adultes.

**À retenir :** cet indicateur permet de comparer le poids relatif des générations âgées et jeunes, mais doit être interprété en complément d'autres indicateurs démographiques.

## 4. Comprendre les données du recensement de la population 2023

Avant de commencer les traitements, il est indispensable de comprendre la nature des données statistiques utilisées.

Le recensement de la population français repose sur une collecte annuelle et un dispositif de rotation des enquêtes. Les résultats diffusés pour un millésime correspondent à une période de référence de cinq enquêtes annuelles, rapportée à la date centrale de cette période.

Le millésime 2023 repose sur les enquêtes de recensement 2021 à 2025, l'enquête initialement prévue en 2021 ayant été reportée à 2022 en raison de la crise sanitaire liée à la Covid-19.

Cette organisation implique plusieurs précautions méthodologiques :

- **Comparaison temporelle :** le millésime 2023 doit être comparé à des millésimes suffisamment espacés, conformément aux recommandations de l'Insee. En particulier, il ne faut pas interpréter les millésimes consécutifs comme des évolutions démographiques annuelles indépendantes.
- **Communes de moins de 10 000 habitants :** la collecte repose sur un cycle de cinq ans. La structure par âge n'est donc pas nécessairement actualisée chaque année pour chaque commune.
- **Communes de 10 000 habitants ou plus :** les données sont issues d'enquêtes par sondage, ce qui implique une incertitude statistique à prendre en considération.
- **Géographie de référence :** les données statistiques doivent être associées à des contours communaux correspondant au même référentiel géographique, ici celui du 1er janvier 2026.

Ces particularités doivent être prises en compte lors de l'interprétation des cartes et des comparaisons entre territoires.

## 5. Données et ressources nécessaires

Le TP repose sur deux sources institutionnelles complémentaires : une source statistique pour mesurer les phénomènes démographiques et une source géographique pour les localiser et les représenter.

### 5.1. Données statistiques – Insee

**Source :** Insee, Recensement de la population 2023, « Population en 2023 – Base des tableaux détaillés ».

- Tableau : POP1 – Population selon le sexe et l'âge détaillé.
- Exploitation : principale.
- Millésime : 2023.
- Échelle géographique : commune.
- Territoire d'étude : France métropolitaine.

Lien de téléchargement : https://www.insee.fr/fr/statistiques/9006235

Ces données permettront de reconstituer les effectifs des deux groupes d'âge nécessaires au calcul de l'indice :

- les personnes âgées de 0 à 19 ans ;
- les personnes âgées de 65 ans et plus.

**Attention :** vous devrez identifier précisément les variables correspondant à chaque âge, puis agréger les effectifs avant de calculer l'indice.

### 5.2. Données géographiques – IGN

**Source :** IGN, ADMIN EXPRESS COG CARTO.

- Produit : contours administratifs communaux.
- Édition : 2026.
- Échelle : petite échelle.
- Territoire : France métropolitaine.
- Géométrie : polygones communaux.

Lien de téléchargement : https://geoservices.ign.fr/adminexpress

Ces données serviront de support géographique à la représentation cartographique des indices calculés.

### 5.3. Outils mobilisables

Le traitement des données peut être réalisé à l'aide du [notebook associé](TP_IndiceVieillissement_fr.ipynb) ou dans QGIS :

- **Notebook associé :** lecture, exploration, nettoyage et agrégation des données statistiques, calcul de l'indice et contrôles.
- **QGIS :** préparation des données géographiques, jointure attributaire, analyse spatiale et réalisation des cartes thématiques.

La mise en page finale des cartes peut être réalisée dans QGIS ou dans tout autre logiciel de cartographie.

### 5.4. Organisation des données et récupération des résultats

Les données d'entrée et les résultats sont rangés dans des dossiers distincts, à la racine du projet :

```text
data/
├── raw/
│   ├── insee/       # Fichier de population POP1 du RP 2023
│   └── ign/         # Contours administratifs IGN (GeoPackage)
└── processed/       # Données intermédiaires, non exportées actuellement

outputs/
├── geopackages/     # Couches géographiques finales, réutilisables dans QGIS
├── maps/            # Cartes exportées au format PNG
├── reports/         # Dossier réservé aux rapports et éléments d'interprétation
└── tables/          # Tables statistiques exportées au format CSV
```

Après l'exécution des cellules du notebook, les principaux résultats sont disponibles dans `outputs/` :

| Fichier | Contenu |
|---|---|
| `outputs/geopackages/communes_indice_vieillissement_rp2023.gpkg` | Géométries communales IGN enrichies des données de population et de l'indice ; couche `communes_iv`. |
| `outputs/geopackages/departements_indice_vieillissement_rp2023.gpkg` | Géométries départementales enrichies des effectifs agrégés et de l'indice recalculé ; couche `departements_iv`. |
| `outputs/tables/departements_indice_vieillissement_rp2023.csv` | Table statistique départementale sans géométrie, utilisable notamment pour une jointure. |
| `outputs/maps/carte_communes_indice_vieillissement_rp2023.png` | Carte communale exportée en image. |
| `outputs/maps/carte_departements_indice_vieillissement_rp2023.png` | Carte départementale exportée en image. |

Les GeoPackages sont des fichiers autonomes qui contiennent à la fois la géométrie et les attributs. La couche communale comprend notamment le code et le nom de la commune, les populations de moins de 20 ans et de 65 ans ou plus, la population totale et `indice_vieillissement`. La couche départementale contient ces effectifs agrégés, l'indice recalculé à partir des effectifs cumulés et des indicateurs de comparaison. Les couches sont en Lambert-93 (EPSG:2154).


## 6. Travail demandé

Le travail s'organise en cinq étapes successives.

### Étape 1 – Exploration et préparation des données statistiques

À partir du fichier POP1 de l'Insee :

1. Importer le jeu de données et examiner sa structure.
2. Identifier les variables correspondant aux effectifs de population par âge.
3. Déterminer les classes d'âge nécessaires au calcul de l'indice.
4. Vérifier les identifiants géographiques et les modalités de représentation des données.
5. Préparer une table communale contenant au minimum :
   - le code géographique de la commune ;
   - le libellé de la commune ;
   - la population de moins de 20 ans ;
   - la population de 65 ans ou plus.

### Étape 2 – Calcul de l'indice de vieillissement

Pour chaque commune, calculer l'indice selon la formule définie précédemment.

Une attention particulière devra être portée aux points suivants :

- Additionner les effectifs des classes d'âge correspondant exactement aux populations de moins de 20 ans et de 65 ans ou plus.
- Ne pas calculer une moyenne des indices individuels pour obtenir un indice départemental.
- Identifier les communes pour lesquelles le dénominateur est nul.
- Distinguer les valeurs manquantes des valeurs nulles.
- Conserver une précision suffisante pendant les calculs et arrondir uniquement pour la présentation des résultats.

**Résultat attendu :** une table statistique comportant un indice de vieillissement pour chaque commune calculable.

### Étape 3 – Jointure des données statistiques et géographiques

Dans QGIS ou dans le notebook associé :

1. Charger les contours communaux de l'IGN.
2. Importer la table statistique produite à l'étape précédente.
3. Réaliser une jointure attributaire à partir du code géographique communal.
4. Vérifier que les identifiants sont compatibles entre les deux sources.
5. Contrôler le nombre de communes associées, les éventuelles absences de correspondance et les doublons.
6. Vérifier la cohérence des résultats après la jointure.

**Résultat attendu :** une couche communale enrichie des variables démographiques et de l'indice de vieillissement.

### Étape 4 – Analyse et cartographie à deux échelles

**A. Carte communale : l'indice de vieillissement à l'échelle locale**

Réaliser une carte choroplèthe représentant l'indice de vieillissement de chaque commune de France métropolitaine.

La représentation devra permettre :

- de distinguer les communes où les populations jeunes sont relativement plus nombreuses ;
- d'identifier les communes où les populations âgées sont prédominantes ;
- de mettre en évidence les contrastes spatiaux à l'échelle nationale.

Le seuil de 100 devra apparaître explicitement dans la classification.

**B. Carte départementale : l'indice de vieillissement à l'échelle départementale**

À partir des effectifs communaux, agréger les populations de moins de 20 ans et de 65 ans ou plus par département.

Calculer ensuite l'indice départemental :

IV départemental = (Somme des populations de 65 ans ou plus / Somme des populations de moins de 20 ans) × 100

Associer les résultats aux contours départementaux, puis réaliser une seconde carte choroplèthe.

**Attention :** l'indice départemental doit être recalculé à partir des effectifs cumulés. Il ne correspond pas à la moyenne arithmétique des indices communaux.

### Étape 5 – Analyse spatiale et interprétation géographique

À partir des deux cartes et des résultats statistiques, répondre aux questions suivantes.

**Q1. Quelle est la distribution de l'indice de vieillissement entre les communes ?**
1. Décrivez la forme générale de la distribution des valeurs.
2. Comparez les principaux indicateurs statistiques : moyenne, médiane, quartiles, minimum et maximum.
3. Les communes présentent-elles des valeurs relativement homogènes ou fortement hétérogènes ? Justifiez votre réponse.
4. Identifiez les communes ou groupes de communes appartenant aux classes les plus faibles et les plus élevées de l'indice.
5. Quels enseignements peut-on tirer de cette distribution ?

**Q2. Quels contrastes spatiaux peut-on observer à l'échelle nationale ?**
1. Repérez les principaux contrastes visibles entre les différentes régions ou grands ensembles spatiaux.
2. Existe-t-il des regroupements de communes jeunes ou vieillissantes ? Délimitez-les précisément.
3. Quelles tendances régionales peuvent être dégagées de la comparaison des cartes ?
4. Dans quels cas la carte de l'indice doit-elle être rapprochée de celles de ses deux composantes pour être correctement interprétée ?
5. Quelles hypothèses géographiques peuvent expliquer les disparités observées ?

**Q3. Que change le passage de l'échelle communale à l'échelle départementale ?**
1. Comparez les valeurs statistiques et les motifs spatiaux obtenus aux deux échelles.
2. Quels phénomènes locaux apparaissent seulement à l'échelle communale ?
3. Quels phénomènes sont atténués, masqués ou rendus plus lisibles lors de l'agrégation départementale ?
4. Expliquez pourquoi la moyenne simple des indices communaux peut différer de l'indice départemental recalculé à partir des effectifs cumulés.
5. Quelle échelle est la plus pertinente pour étudier un contraste local, et laquelle est la plus pertinente pour comparer les grandes tendances ? Justifiez.


## 7. Livrables attendus

À la fin du TP, vous devrez fournir :

1. **Deux cartes thématiques finalisées :**
   - Carte 1 : indice de vieillissement des communes de France métropolitaine.
   - Carte 2 : indice de vieillissement des départements de France métropolitaine.
2. **Un court commentaire géographique** répondant aux trois questions d'analyse.

## Auteurs

- **Murielle HOUNGAN**

## Contribuer

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou à proposer une pull request.

## Licence

