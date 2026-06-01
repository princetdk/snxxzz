# FrStream - Application de Streaming de Films en Français

Une application de streaming moderne pour découvrir et regarder des films avec une version française (VF).

## 🎬 Fonctionnalités

- 🔍 Recherche de films avec filtrage par langue française
- 🎥 Affichage des détails des films (synopsis, note, année)
- ⭐ Système de notation et favoris
- 🌙 Mode sombre/clair
- 📱 Interface responsive
- 🚀 API RESTful rapide avec Node.js/Express

## 🛠️ Stack Technologique

### Frontend
- **React** - UI library
- **Vite** - Build tool
- **Axios** - HTTP client
- **React Router** - Navigation
- **Tailwind CSS** - Styling

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **Axios** - HTTP requests
- **Dotenv** - Environment variables

### API Externe
- **TMDb API** - Source des données de films

## 📦 Installation

### Prérequis
- Node.js (v16+)
- npm ou yarn
- Clé API TMDb (gratuite sur https://www.themoviedb.org/settings/api)

### Setup Backend

```bash
cd frstream/backend
npm install
cp .env.example .env
# Ajoutez votre clé API TMDb dans .env
npm run dev
```

### Setup Frontend

```bash
cd frstream/frontend
npm install
npm run dev
```

## 🔑 Variables d'Environnement

### Backend (.env)
```
TMDB_API_KEY=votre_clé_api
PORT=5000
NODE_ENV=development
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:5000
```

## 📚 API Endpoints

- `GET /api/movies/search?query=` - Rechercher des films
- `GET /api/movies/trending` - Films tendance en français
- `GET /api/movies/:id` - Détails d'un film
- `GET /api/movies/language/fr` - Films en français VF

## 🚀 Démarrage Rapide

1. Cloner le repository
2. Installer les dépendances (frontend + backend)
3. Configurer les variables d'environnement
4. Lancer le backend : `npm run dev`
5. Lancer le frontend : `npm run dev`
6. Accéder à http://localhost:5173

## 📄 Licence

MIT
