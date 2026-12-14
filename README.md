# Data-Analytics-avec-Tableau-Public - EmployeesHR

Tableau de bord RH interactif dans Tableau Public à partir d'un jeu de données d'entreprise.

## 🔗 Dashboard en ligne

https://public.tableau.com/app/profile/rachid.ait5509/viz/TPHR/EmployeesHR?publish=yes

## 📁 Fichiers

| Fichier | Description |
|---------|-------------|
| [TP HR.pptx](./TP%20HR.pptx) | Présentation du TP |
| [Employees HR.pdf](./Employees%20HR.pdf) | Export PDF du dashboard |
| [README.md](./README.md) | Ce fichier |

## 📋 Données

`HR_dataset.xlsx` - 22 211 employés, 14 colonnes :
`Id, Complete Name, Department, Employement Status, Location, Terminated, Age, Birthdate, Gender, Hire Date, Jobtitle, Location City, Location State, Termdate`

Rôle géographique attribué à `Location City` et `Location State`.

## 🛠️ Étapes réalisées

1. **Importation** - Import Excel dans Tableau Public, vérification types, Dimensions (bleu) vs Mesures (vert)
2. **KPI** - Effectif Total, Employés Actifs, Nombre de Départements
3. **Graphiques** - Bar Chart par Département, Map par État, Tree Map par Ville, Line Chart par Hire Date + Trendline, Histogramme par Âge
4. **Dashboard** - 3 KPI en haut, 5 graphiques en grille, « Use as Filter », Filtre Gender : Tout / Male / Female / Non-Conforming
5. **Publication** - Tableau Public + export PDF / PowerPoint

## 📊 Résultats vérifiés avec Excel

| KPI | Valeur |
|-----|--------|
| Effectif Total | 22 211 |
| Employés Actifs | 19 987 |
| Nombre de Départements | 13 |

**Par Département :** Engineering 6 686, Accounting 3 333, Sales 1 832, Human Resources 1 807, Training 1 691, Services 1 685, Business Development 1 641, Research and Development 1 084, Support 954, Product Management 641, Marketing 494, Legal 311, Auditing 52

**Par État :** Ohio 18 024, Pennsylvania 1 114, Illinois 868, Indiana 699, Michigan 673, Kentucky 451, Wisconsin 382

**Top Villes :** Cleveland 16 871, Chicago 351, Philadelphia 325, Pittsburgh 293, Cincinnati 285

**Par Genre :** Male 11 286, Female 10 320, Non-Conforming 605

**Recrutements par année :** 2000: 220, 2001: 1 122, 2002: 1 067, 2003: 1 142, 2004: 1 135, 2005: 1 097, 2006: 1 118, 2007: 1 089, 2008: 1 107, 2009: 1 140, 2010: 1 099, 2011: 1 101, 2012: 1 103, 2013: 1 105, 2014: 1 053, 2015: 1 059, 2016: 1 121, 2017: 1 091, 2018: 1 147, 2019: 1 083, 2020: 1 012

**Âge :** 20 à 57 ans, moyenne 38.2, médiane 38. Location : HQ 16 715, Remote 5 496

## 🛠️ Outils

Tableau Public, Excel, PowerPoint

## 📸 Screenshots

<img width="834" height="388" alt="image" src="https://github.com/user-attachments/assets/3988e4fa-fc63-4aac-a626-7c180c0be549" />

## ✍️ Auteur

**Rachid Ait Brahim**
