# Autocomplete Search Bar

A simple and efficient autocomplete search bar built using **React Hooks**.  
It fetches data from an API with **debouncing** and **client-side caching** to improve performance and reduce unnecessary network calls.

## Features
- Real-time autocomplete search
- Debounced API calls (300ms)
- In-memory caching for repeated searches
- Clean and responsive UI
- Built with React functional components

## Tech Stack
- React
- JavaScript (ES6+)
- CSS

## API Used
- https://dummyjson.com/recipes/search

## How It Works
- User types in the input field
- API call is delayed using debounce
- Results are cached to avoid repeated calls
- Cached data is returned instantly on repeat search

## Setup
```bash
npm install
npm start
