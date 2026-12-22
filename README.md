# React Weather App

A React/Vite prototype for searching a city and displaying weather information in a Material UI card.

## Overview

- `WeatherApp.jsx` holds weather and error state and passes callbacks to the search component.
- `InfoBox.jsx` uses MUI Card components to render a weather summary.
- The intended result shape includes city, country, temperature, description and icon.

## Stack

React 18, Vite 5, Material UI 5, JavaScript and component-level CSS.

## Local development

Requires a Node.js version supported by Vite 5 (18 or 20+).

```bash
npm install
npm run dev
npm run build
npm run lint
```

Open the URL printed by Vite.

## Current status

This is an unfinished UI prototype. The checked-in search component repeats the weather component recursively rather than implementing a city lookup; the information card still uses sample values instead of its passed props. There is no working weather API integration in this revision. Complete those components and configure an API provider before treating it as a live weather app. These commands were reviewed against the package manifest, not executed.
