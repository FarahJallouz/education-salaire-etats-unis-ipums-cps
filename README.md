# 📊 Éducation et salaire aux États-Unis (IPUMS CPS) — Analyse économétrique

Ce dépôt présente une analyse économétrique du lien entre **niveau d'éducation** et **salaire horaire** aux États-Unis, à partir des micro-données **IPUMS CPS ASEC 2023**.

## 🎯 Objectifs

- Mesurer l'effet de l'éducation sur le salaire horaire.
- Contrôler les variables socio-démographiques clés (âge, sexe, statut d'emploi).
- Interpréter les résultats dans un cadre d'économétrie du travail (capital humain).

## 🧾 Données

- **Source** : IPUMS CPS ASEC 2023  
- **Niveau** : individuel (micro-données)
- **Variables principales** :
  - salaire horaire
  - niveau d'éducation
  - âge
  - sexe
  - statut d'emploi

> Les fichiers de données bruts volumineux ne sont pas inclus ici pour garder le dépôt léger.

## 🧠 Méthodologie

1. Nettoyage et préparation des données (Python/Pandas)
2. Analyse exploratoire (distributions, corrélations, visualisations)
3. Estimation d'un modèle de régression linéaire (OLS)
4. Lecture économique des coefficients (effets marginaux)
5. Diagnostics de validité du modèle

## 📐 Modèle économétrique

\[
\text{Salaire} = \beta_0 + \beta_1 \text{Éducation} + \beta_2 \text{Âge} + \beta_3 \text{Sexe} + \varepsilon
\]

Le coefficient \(\beta_1\) est interprété comme une approximation du rendement de l'éducation (toutes choses égales par ailleurs).

## 🛠️ Stack technique

- Python (Pandas, NumPy, Statsmodels)
- Matplotlib / Seaborn
- Jupyter Notebook
- LaTeX (rédaction du rapport)

## 📁 Structure du dépôt

```text
notebooks/   Notebook d'analyse
results/     Figures et sorties graphiques
docs/        Rapport LaTeX/PDF et bibliographie
```

## 📌 Résultats (synthèse)

- L'éducation est associée à une hausse significative du salaire horaire.
- Les variables de contrôle améliorent la précision de l'estimation.
- Les résultats sont cohérents avec la théorie du capital humain.

## 🚀 Reproduire l'analyse

1. Créer un environnement Python.
2. Installer : `pandas`, `numpy`, `statsmodels`, `matplotlib`, `seaborn`, `jupyter`.
3. Ajouter vos données CPS dans un dossier `data/` (local).
4. Ouvrir `notebooks/netstat.ipynb`.

## 👩‍💻 Auteure

**Farah Jallouz**  
Étudiante ingénieure en statistique et analyse de données
