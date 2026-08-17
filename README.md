# Portfolio Optimization using Markowitz Modern Portfolio Theory (MPT)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![LaTeX](https://img.shields.io/badge/LaTeX-Overleaf-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Description du Projet

Ce projet met en œuvre la théorie moderne du portefeuille de **Harry Markowitz (1952)** appliquée à un portefeuille réel de 4 actions internationales :
* **Apple (`AAPL`)** – Technologie (États-Unis)
* **LVMH (`MC.PA`)** – Luxe (France)
* **Pfizer (`PFE`)** – Santé / Pharmacie (États-Unis)
* **TotalEnergies (`TTE.PA`)** – Énergie (France)

L'objectif principal est de démontrer empiriquement l'impact de la **diversification** et de la **faible corrélation** entre actifs sur la réduction du risque global du portefeuille.

---

## 📊 Principaux Résultats

* **Effet de Diversification :** Alors que chaque action prise isolément présente une volatilité individuelle supérieure à **21,8 %**, le **Portefeuille de Variance Minimale (PVM)** fait chuter le risque global à **15,2 %**.
* **Portefeuille Tangent (Ratio de Sharpe Max) :** Offre le meilleur rapport rendement/risque ($S_p = 0{,}96$) avec un rendement annuel moyen espéré de **18,7 %** pour un risque contenu de **17,4 %**.

| Portefeuille | Apple (`AAPL`) | LVMH (`MC.PA`) | Pfizer (`PFE`) | TotalEnergies (`TTE.PA`) | Rendement ($\mu_p$) | Volatilité ($\sigma_p$) | Ratio de Sharpe |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Variance Minimale** | 31,5 % | 12,1 % | 28,4 % | 28,0 % | **12,8 %** | **15,2 %** | **0,71** |
| **Tangent (Sharpe Max)** | 38,2 % | 8,4 % | 0,0 % | 53,4 % | **18,7 %** | **17,4 %** | **0,96** |

---

## 🛠️ Technologies & Outils Utilises

* **Analyse de Données & Optimisation :** Python (`yfinance`, `pandas`, `numpy`, `scipy.optimize`, `matplotlib`)
* **Rédaction Scientifique :** LaTeX (Overleaf)
* **Période d'Étude :** Données quotidiennes de marché du 1er janvier 2021 au 1er janvier 2024 (750 jours de cotation).

---

## 📂 Structure du Dépôt

```text
├── graphics/                # Graphique de la Frontière Efficiente généré sous Python
│   └── frontiere_efficiente.png
├── src/                     # Code source Python d'optimisation
│   └── markowitz_optimization.py
├── report/                  # Fichier source du rapport scientifique
│   └── main.tex
└── README.md                # Fichier de présentation du projet
