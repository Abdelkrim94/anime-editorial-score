# PROJET : ANIME EDITORIAL SCORE (HETIC 2026)

Bienvenue dans la documentation de mon projet de Data Science. Ce dépôt contient l'intégralité des travaux visant à définir une métrique de qualité objective pour l'industrie de l'animation japonaise.

## En bref
L'objectif de ce projet est de dissiper le "Genjutsu" (l'illusion) créé par la popularité et la nostalgie des fans. À l'aide d'outils statistiques, j'ai développé un **Score Éditorial** qui privilégie la **régularité technique** et la **sécurité de l'investissement** plutôt que la simple "hype" d'un moment.

---

## Instructions d'installation (Guide de mise en œuvre)

Pour que vous puissiez explorer mon analyse dans les meilleures conditions, voici la marche à suivre :

1.  **Préparation de l'environnement** : Assurez-vous d'avoir **Python** installé sur votre système, car il s'agit du moteur principal de l'analyse.
2.  **Installation des outils** : Afin de générer les graphiques et de traiter les données, vous devez installer les bibliothèques nécessaires. Ouvrez votre terminal dans le dossier du projet et exécutez la commande suivante :
    `pip install -r requirements.txt`
    *(Cela installera automatiquement **Pandas**, **NumPy**, **Matplotlib** et **Seaborn**).*
3.  **Vérification des fichiers** : Veillez à ce que le fichier de données **`mon_dataset_nettoye.csv`** soit présent dans le même répertoire que le code pour permettre à l'algorithme d'y accéder.
4.  **Lancement de la mission** : Ouvrez votre éditeur (VS Code ou Jupyter) et lancez le fichier **`nettoyage du dataset.ipynb`**. Vous pourrez alors exécuter les cellules une à une pour voir apparaître mes preuves statistiques.

---

## Ma Logique de Sélection : Pourquoi ce Top 10 ?

Le choix de mon "Top 10 Masterclasses" ne repose pas sur un vote de popularité, mais sur une **sévérité algorithmique** volontaire visant à isoler l'excellence réelle. Voici le raisonnement appliqué pour filtrer ces œuvres :

### 1. La Dictature de la Constance
Ma logique est simple : **l'algorithme punit sévèrement l'échec**. 
* J'ai découvert une corrélation quasi-parfaite de **R = 0.96** entre la note du pire épisode d'une série et son score final. 
* Pour entrer dans le Top 10, une œuvre doit être excellente même à son point le plus faible. Un seul "mauvais épisode" suffit à disqualifier une série du rang de Chef-d'œuvre.

### 2. Le Filtre Anti-Hype
J'ai délibérément réduit l'influence des pics de qualité isolés pour ne pas fausser les résultats.
* La corrélation avec la note du meilleur épisode est presque nulle (**R = -0.07**). 
* Cela signifie que mon algorithme ignore si un animé possède un épisode "légendaire" si le reste de la saison est médiocre. C'est ainsi que des œuvres comme *Your Lie in April* ou *Mushishi* dominent le classement : elles maintiennent un niveau d'excellence constant.

### 3. La Formule Mathématique
Chaque animé a été passé au crible de cette équation pondérée :
$$Score\_Editorial = (Note\_Globale \times 0.45) + (Regularite \times 0.25) + (Note\_Pire\_Ep \times 0.25) + (log_{10}(Nb\_Ep) \times 0.05)$$

> **Note métier** : En pondérant la sécurité (Régularité + Pire Épisode) à hauteur de **50%**, j'assure à une plateforme de streaming que les titres recommandés garantissent la fidélisation de l'abonné.

---

## Chiffres Clés à Retenir
* **R = 0.92** : La stabilité est le facteur numéro 1 de la note finale.
* **Indépendance** : Mon score est systématiquement plus dur que les notes moyennes des fans, car les chiffres ne connaissent pas la nostalgie.

## Contenu du dossier
* **`nettoyage du dataset.ipynb`** : Le cœur de l'analyse contenant le code source Python et les graphiques.
* **`mon_dataset_nettoye.csv`** : La base de données finale exploitée par l'algorithme.
* **`animes (1).csv` & `animes (2).csv`** : Les fichiers de données bruts utilisés avant le processus de nettoyage.
* **`DATA_IA.pptx`** : Le support visuel complet utilisé pour ma présenttion.