# FilmVault

A React-based movie discovery application that integrates TMDB (The Movie Database) data to provide movie browsing and detail views.

## Features

- **Movie Discovery** - Browse movies using TMDB API data
- **Movie Detail Views** - View detailed information about individual movies
- **TMDB Poster Integration** - Display movie poster images from TMDB
- **Responsive UI** - Styled with Tailwind CSS for responsive layouts
- **Client-Side Routing** - Navigation powered by React Router DOM

## Tech Stack

- React 18
- React Router DOM 6
- Tailwind CSS 3
- TMDB API (The Movie Database)

## Prerequisites

- Node.js and npm (versions as required by Create React App / react-scripts)

## Environment Configuration

This project requires a TMDB API key to fetch movie data.

1. Create a `.env` file in the project root.
2. Add your TMDB API key:

```
REACT_APP_API_KEY=your_tmdb_api_key_here
```

> **Note:** You need a valid TMDB API key. Sign up at [themoviedb.org](https://www.themoviedb.org/) to obtain one.

## Getting Started

```bash
# Install dependencies
npm install

# Start the development server
npm start

# Build for production
npm run build
```

## Project Structure

```
src/
  assests/
  components/
  hooks/
  pages/
  routes/
  App.css
  App.js
  index.css
  index.js
```

## Limitations

- **Frontend-only application** - No custom backend server or database.
- Movie data is fetched directly from the TMDB API using a client-side API key.
- No user authentication or personalized features.
