# 🎬 CinéMovie Ticket — Dashboard

Dashboard de billetterie cinéma en **React + TypeScript + Tailwind CSS**.

## Palette de couleurs
- 🔴 Rouge : `#E50914`
- ⚫ Noir : `#0A0A0A`
- ⬜ Blanc : `#FAFAFA`

---

## 🚀 Installation et lancement

### 1. Prérequis
- **Node.js** v18+ ([télécharger](https://nodejs.org))
- **npm** v9+

### 2. Installer les dépendances
```bash
npm install
```

### 3. Lancer en développement
```bash
npm run dev
```
Ouvrez [http://localhost:5173](http://localhost:5173) dans votre navigateur.

### 4. Build pour production
```bash
npm run build
```

---

## 📁 Structure du projet

```
cinemovie/
├── src/
│   ├── components/
│   │   ├── Sidebar.tsx        # Navigation latérale
│   │   ├── Header.tsx         # En-tête de page
│   │   ├── StatsCard.tsx      # Carte statistique
│   │   ├── RevenueChart.tsx   # Graphique revenus
│   │   ├── MovieCard.tsx      # Carte film
│   │   └── TicketsTable.tsx   # Tableau des billets
│   ├── pages/
│   │   ├── Dashboard.tsx      # Page principale
│   │   ├── MoviesPage.tsx     # Gestion des films
│   │   ├── TicketsPage.tsx    # Gestion des billets
│   │   └── PlaceholderPages.tsx  # Pages à venir
│   ├── data/
│   │   └── mockData.ts        # Données de démonstration
│   ├── types/
│   │   └── index.ts           # Types TypeScript
│   ├── App.tsx                # Composant racine
│   ├── main.tsx               # Point d'entrée
│   └── index.css              # Styles globaux
├── index.html
├── tailwind.config.js
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## 🎨 Pages disponibles
- **Dashboard** — Vue d'ensemble, stats, graphique, films à l'affiche
- **Films** — Catalogue avec filtres et recherche
- **Billets** — Tableau des billets avec filtres
- **Programme** — (à venir)
- **Clients** — (à venir)
- **Analytique** — (à venir)
