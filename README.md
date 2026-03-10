\# Telecom Customer Churn Analysis



\## Description

Analyse complete des donnees clients d'une entreprise telecom pour comprendre et predire le churn (resiliation). Ce projet combine une analyse exploratoire approfondie avec des modeles de Machine Learning (Logistic Regression et Random Forest) pour identifier les clients a risque et fournir des recommandations business actionnables.



\## Objectifs

\- Comprendre les facteurs cles qui poussent les clients a resilier

\- Construire des modeles predictifs pour identifier les clients a risque

\- Analyser l'impact du type de contrat, de l'anciennete et des services sur le churn

\- Fournir des recommandations business basees sur les donnees pour reduire le churn



\## Dataset

Le dataset contient 5 000 clients avec les informations suivantes :

\- Donnees demographiques (age, genre, partenaire, dependants)

\- Donnees contractuelles (type de contrat, anciennete, methode de paiement)

\- Services souscrits (internet, securite en ligne, backup, streaming)

\- Donnees financieres (charges mensuelles, charges totales)

\- Variable cible : churn (oui/non)



\## Technologies

\- Python

\- Pandas (manipulation des donnees)

\- NumPy (calculs numeriques)

\- Scikit-learn (Machine Learning)

\- Matplotlib (visualisations)

\- Seaborn (visualisations statistiques)



\## Resultats

| Modele | Accuracy | Precision | Recall | F1-Score | AUC |

|--------|----------|-----------|--------|----------|-----|

| Logistic Regression | ~79% | ~65% | ~58% | ~61% | ~0.82 |

| Random Forest | ~82% | ~70% | ~60% | ~64% | ~0.85 |



\## Visualisations



\### Distribution du Churn

!\[Churn](outputs/churn\_distribution.png)



\### Charges Mensuelles vs Churn

!\[Charges](outputs/monthly\_charges\_churn.png)



\### Churn par Type de Contrat

!\[Contract](outputs/churn\_by\_contract.png)



\### Churn par Anciennete

!\[Tenure](outputs/churn\_by\_tenure.png)



\### Importance des Variables

!\[Features](outputs/feature\_importance.png)



\### Courbe ROC

!\[ROC](outputs/roc\_curve.png)



\### Matrice de Correlation

!\[Correlation](outputs/correlation\_heatmap.png)



\### Matrice de Confusion

!\[Confusion](outputs/confusion\_matrix.png)



\## Installation

```bash

pip install -r requirements.txt

python generate\_data.py

python analysis.py

