
# 🍷 Optimisation de la gestion des données - Boutique Bottleneck

## 📌 Contexte du projet
Ce projet a été réalisé pour la boutique de vins **Bottleneck**. L'objectif principal est de rapprocher deux exports de données issus de systèmes différents (ERP et Web) qui ne possèdent pas de clé primaire commune. Ce rapprochement est indispensable pour piloter efficacement les ventes en ligne et la gestion des stocks.

## 🎯 Objectifs
* **Fusion des données** : Réconcilier les fichiers ERP, Web et de Liaison.
* **Calcul d'indicateurs** : Analyser le chiffre d'affaires par produit et le total des ventes en ligne.
* **Détection d'anomalies** : Identifier les erreurs de tarification (outliers) et les incohérences de stock.

## 🛠️ Outils utilisés
* **Langage** : Python
* **Librairies** : 
    * `Pandas` (manipulation et nettoyage)
    * `Matplotlib` & `Seaborn` (visualisations statiques)
    * `Plotly Express` (analyses interactives)

## 📊 Étapes clés du projet

### 1. Nettoyage et Audit Qualité
Un audit rigoureux a permis de détecter plusieurs types d'anomalies :
* **Erreurs de saisie** : Identification de prix négatifs et de quantités en stock incohérentes.
* **Incohérences de stock** : Correction du statut de stock (`instock` vs `outofstock`) par rapport aux quantités réelles.
* **Stock dormant** : Identification de 65 produits présents physiquement mais non disponibles en ligne.

### 2. Analyse Statistique des Prix
Recherche de valeurs atypiques (outliers) via deux méthodes :
* **Méthode IQR (Interquartile Range)** : Seuil calculé à 83,10 €, identifiant 36 produits comme outliers (4,35% du catalogue).
* **Méthode Z-Score** : Seuil à 112,28 €, identifiant 17 produits.
* **Conclusion** : La méthode IQR a été retenue comme plus robuste pour ce catalogue de vins.

### 3. Analyse Business
* **Chiffre d'affaires** : Calcul du CA par produit et du CA total réalisé en ligne.
* **Performance** : Visualisation des produits contribuant le plus au chiffre d'affaires.

## 🚀 Recommandations
* **Déstockage** : Campagnes de remises ciblées sur les produits "dormants" pour libérer de la trésorerie.
* **Fiabilisation** : Rendre la colonne 'SKU' obligatoire lors de la saisie pour éviter les erreurs de liaison.
* **Alertes** : Automatiser des alertes de rupture pour les produits en ligne sans stock physique.

---
**Auteur** : Naima BOUTRAH - Formation Data Analyst