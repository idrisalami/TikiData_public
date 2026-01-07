# TikiData: Classification and Analysis of Offensive Transitions in Soccer

**Automated Tactical Analysis using Machine Learning on Positional & Event Data**

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Overview

**TikiData** is a research project on machine learning for soccer analytics, developed in collaboration with a **French Ligue 1 professional soccer club**. 

The goal of this project is to automate the categorization of offensive transition phases in soccer matches. By leveraging positional data (tracking) and event data, we developed a model that classifies counter-attacks into **16 distinct tactical categories**.

**Key Achievements:**
- 🚀 **10x reduction** in human annotation time.
- 🎯 **87% accuracy** in classifying offensive transitions (vs 67% with unsupervised clustering alone).
- 🏟️ **Validated** by professional video analysts and data scientists at Stade de Reims.
- 🌍 Presented at **Sports Tech Nation (STN) 2024** in Munich.

## 🔬 Methodology

Our approach combines unsupervised and supervised learning techniques to analyze complex game phases.

### 1. Data Sources
- **Optical Tracking Data (OPT)**: Player and ball positions (XY/XYZ) sampled at 25Hz (approx. 150k lines per match).
- **Event Data**: Contextual events provided by **SportsDynamics**.

### 2. Clustering & Categorization
We initially replicated the *StatsBomb 2023* methodology using **K-Means clustering** on spatial features. We improved this by engineering specific features:
- **Spatial**: Recovery zones (Low, Middle, High), distance to defensive block.
- **Dynamic**: Transition velocity, space gained in first 5 seconds.
- **Contextual**: Number of players involved, defensive block height.

This resulted in **16 specific offensive transition categories** (e.g., "Rapid assault on the center", "Swift projection following low recovery").

### 3. Classification Model
To automate the labeling of new matches, we trained a **Random Forest** classifier on a labeled dataset of 650 transitions. The model significantly outperforms baseline clustering approaches.


## 📊 Usage

### Classifying a New Match
1. Place the raw match data (Tracking + Event CSVs) in `Data_matchs/`.
2. Open `Rendu_Final/final.ipynb`.
3. Update the file paths in the notebook variables.
4. Run the classification pipeline to generate:
   - A dataframe of classified transitions.
   - XML files for video analysis tools.
   - 2D Visualizations of the game phases in `Visus_2D/`.

## 📰 News & Recognition

- **Sports Tech Nation (STN) 2024**: We were invited to present our research at the largest sportech event in Munich (Dec 2024). [Read press article highlighting our work](https://sport.le360.ma/esport/cinq-startups-marocaines-se-distinguent-au-sports-tech-nation-2024-a-munich_366E235YUFA47OJ4GIXGU2B6PU/).
- **Collaboration with Google DeepMind**: Methodology discussed with **Petar Veličković** (Senior Research Scientist, Google DeepMind), lead author of *TacticAI: an AI assistant for football tactics* (Nature, 2024). [Read the TacticAI paper](https://www.nature.com/articles/s41467-024-45965-x).

## 👥 Contributors

- **Jérémie Taranto** (@tarantop)
- **Idris Houir Alami** (@idrisCS)
- **Aymen Marzak**
- **Alexis Giudicissi**
- **Ghali Harouchi** (@ghaliharouchi02)

---
*Developed as a collaboration between CentraleSupélec students and professional soccer analysts.*

