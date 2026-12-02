# Africa Pulse

Dashboard de visualisation de données africaines — population, PIB et accès internet pour 15 pays, avec filtres régionaux, graphiques animés et fiches détail par pays.

🔗 **Demo live** : [africa-pulse.netlify.app](https://africa-pulse.netlify.app)

## Stack
React · Recharts · Vite · Netlify

## Fonctionnalités
- Filtres par région (Ouest, Est, Nord, Centrale, Australe)
- Graphiques animés : PIB, démographie, accès internet
- Fiche détail par pays au clic
- Compteurs animés au chargement
- Responsive mobile

## Limites des données
Les chiffres (population 2015, 2020 et 2025, PIB en milliards de dollars, accès à Internet en %) sont des valeurs indicatives saisies à la main dans `src/data.js`. Ils ne viennent d'aucune source citée et l'année du PIB et de l'accès Internet n'est pas précisée. Ne pas s'en servir pour une étude ou un article.

Piste d'amélioration : les remplacer par les indicateurs de la Banque mondiale (population, PIB) et de l'UIT (accès Internet), avec l'année et la source affichées pour chaque chiffre.

## Lancer en local
```bash
npm install
npm run dev
```

## Pourquoi ce projet ?
L'Afrique est souvent absente des outils de dataviz accessibles. Africa Pulse rend la donnée africaine visible et exploitable — pour les étudiants, chercheurs, journalistes ou décideurs.

---
Fait par [Gaïus Chanis HONTONWAKOU](https://gaiuschanis.vercel.app)
