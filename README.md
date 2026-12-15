### Présentation
Ce notebook s'inscrit dans le projet à rendre pour un des enseignements de **Master 1 d'Humanités Numériques** co-acrédité par l'*Université Lumière Lyon 2*, l'*Université Jean Moulin Lyon 3*, l'*École Nationale Supérieure des Sciences de l'Information et des Bibliothèques, et l'École Normale Supérieure de Lyon*.

Le but est de partir d'un corpus de données publiques mais de mauvaise qualité, trouvé sur le site de [Inside Airbnb](https://insideairbnb.com/fr/), et d'utiliser les méthodes des humanités numériques pour essayer de l'enrichir. La portée des résultats n'a pas vocation à être scientifiquement irréprochable, et certains compromis ont été faits avec la rigueur scientifique pour que le projet soit réalisable en temps et en heures. Plus d'informations disponibles en conclusion.

L’unité statistique du corpus est une review, et non un utilisateur unique. Un même reviewer peut donc apparaître plusieurs fois. Les proportions calculées dans ce notebook correspondent à des proportions de reviews, et non à des proportions d’utilisateurs distincts.

<u>Ci-après l'architecture du dépôt :</u>
```
├── .gitignore
├── README.md
├── traitement_donnees.ipynb
├── data/
│   ├── exportations/      → (ce dossier est vide, son contenu est généré par ce notebook)
│   ├── raw/               → (ce dossier est vide, les données doivent être téléchargées par l'utilisateur)
```

---

*Plus de détails sur le fonctionnement de ce projet dans le notebook Jupyter.*
