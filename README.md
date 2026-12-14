# TP_Tableau_HR - EmployeesHR

Construire un tableau de bord interactif de gestion des ressources humaines (RH) dans Tableau Public à partir d'un jeu de données d'entreprise.

## 🔗 Dashboard en ligne

**Voir le dashboard sur Tableau Public :**
https://public.tableau.com/app/profile/rachid.ait5509/viz/TPHR/EmployeesHR?publish=yes

## 📁 Structure du projet

| Fichier | Description |
|---------|-------------|
| [TP_HR_1.pptx](./TP_HR_1.pptx) | Présentation du TP - TP HR |
| [TPHR.twbx](./TPHR.twbx) | Fichier Tableau Packaged Workbook - contient les feuilles, le dashboard et les données |
| [data/Employees_HR_1.pdf](./data/Employees_HR_1.pdf) | Export PDF du dashboard EmployeesHR |
| [README.md](./README.md) | Ce fichier |

## 📋 Prérequis et Données

**Logiciel :** Installer Tableau Public (version gratuite)

**Jeu de données :** Un fichier de données RH (Excel ou CSV) comportant les colonnes suivantes :
`ID, Name, Department, Employment Status (active/terminated), State, City, Age, Hire Date, Gender`

## 🛠️ Méthodologie - Étapes réalisées

### Étape 1 : Importation et Connexion aux Données
- Ouverture de Tableau Public et importation du fichier Excel ou CSV
- Vérification des types de données
- Attribution du rôle géographique aux colonnes City et State (icône de globe) pour pouvoir les cartographier
- Distinction Dimensions (champs qualitatifs/bleus) vs Mesures (champs quantitatifs/verts)

### Étape 2 : Création des Indicateurs Clés (KPI / Header Metrics)
Création de trois feuilles individuelles pour afficher les chiffres clés :

| KPI | Méthode | Valeur obtenue |
|-----|---------|----------------|
| KPI 1 - Effectif Total | Glisser ID sur Texte, fonction COUNT (ou Employee Count) | 22 211 |
| KPI 2 - Employés Actifs | Même feuille, Filtre Employment Status = active | 19 987 |
| KPI 3 - Nombre de Départements | Glisser Department sur Texte, COUNT DISTINCT | 13 |

### Étape 3 : Création des Graphiques de Visualisation

**1. Graphique en barres (Bar Chart) - Effectif par Département :**
- Department en lignes et Employee Count en colonnes
- Tri décroissant par étiquettes de valeurs

**2. Carte géographique (Map Chart) - Distribution par État :**
- State et Employee Count pour générer une carte choroplèthe
- Menu Map > Edit Locations (ex. United States)

**3. Carte arborescente (Tree Map) - Répartition par Ville :**
- City et Employee Count - pavés rectangulaires

**4. Courbe de tendance (Line Chart) - Évolutions des Recrutements :**
- Hire Date (par année) en colonnes et Employee Count en lignes
- Ligne de tendance (Trendline) via Analytics

**5. Histogramme - Distribution par Tranches d'Âge :**
- Mesure Age -> Histogramme
- Taille des intervalles (Bins) à 4 ou 10 ans

### Étape 4 : Assemblage et Interactivité du Tableau de Bord (Dashboard)
- Dashboard : placer les 3 KPI dans un bloc supérieur
- Agencer le Bar Chart, le Map Chart, le Tree Map, le Line Chart et l'Histogramme dans la grille
- Configuration du filtrage croisé
- Activation de l'option « Use as Filter » (icône d'entonnoir) sur le graphique par département ou sur la carte géographique
- Test d'interactivité : le clic sur un département ou un État met à jour automatiquement les autres visuels et KPI
- Filtre Gender : Tout / Homme / Femme

### Étape 5 : Exporter et Publier
- Enregistrer et publier sur Tableau Public pour obtenir une URL interactive partageable
- Exporter en PDF ou PowerPoint pour simuler une présentation

## 📊 Résultats - EmployeesHR

### KPIs
- Effectif Total : 22 211
- Employés Actifs : 19 987
- Nombre de Départements : 13

### Effectif par Département
- Engineering : 6 686
- Accounting : 3 333
- Sales : 1 832
- Human Resources : 1 807
- Training : 1 691
- Services : 1 685
- Business Development : 1 641
- Research and Development : 1 084
- Support : 954
- Product Management : 641
- Marketing : 494
- Legal : 311
- Auditing : 52

### Distribution par État
- Pennsylvania : 1 114
- Michigan : 673
- Wisconsin : 382

### Répartition par Ville (Tree Map)
- Cleveland : 16 871

### Évolution des Recrutements (Hire Date)
- 2001 : 220
- 2003 : 1 059
- 2005 : 1 053
- 2007 : 1 067
- 2009 : 1 083
- 2011 : 1 089
- 2013 : 1 099
- 2015 : 1 122

### Distribution par Âge (Histogramme)
- 20 ans : 2 284
- 24 ans : 2 364
- 28 ans : 2 379
- 32 ans : 2 539
- 36 ans : 2 434
- 40 ans : 2 344
- 44 ans : 2 354
- 48 ans : 2 421
- 52 ans : 2 392
- 56 ans : 700

## 🛠️ Outils utilisés

| Outil | Utilisation |
|-------|-------------|
| Tableau Desktop / Tableau Public | Création des feuilles et du dashboard |
| Tableau Public | Publication et partage en ligne |
| PowerPoint | Présentation TP_HR_1.pptx |
| Excel / CSV | Source de données Employees HR |

## 📸 Screenshots

![Dashboard EmployeesHR](screenshots/dashboard-1.png)

## ▶️ Comment ouvrir le projet

1. Télécharger `TPHR.twbx` - double-cliquer pour l'ouvrir avec Tableau Desktop / Tableau Reader
2. Ouvrir `TP_HR_1.pptx` avec PowerPoint pour la présentation
3. Ou cliquer sur le lien Tableau Public ci-dessus

## ✍️ Auteur

**Rachid Ait Brahim**
