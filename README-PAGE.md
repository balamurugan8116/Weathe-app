# Weather App

A simple client-side weather app that fetches current weather and 5-day forecasts from OpenWeatherMap and displays them in the browser.

**Features**
- Search current weather by city name.
- 5-day forecast summary (midday snapshots).
- Displays temperature, condition, humidity, wind and date.

**Prerequisites**
- A modern web browser with JavaScript enabled.
- (Optional) A small static HTTP server if you prefer serving files over `file://`.

**Quick start**
1. Open the project folder in your file explorer.
2. Open `weather.html` in your browser to use the app directly.

If you prefer to serve the files via a simple HTTP server (recommended for some browsers):

**Project structure**
- `weather.html` — main UI.
- `style.css` — styles for the app.
- `server.js` — client-side JavaScript that fetches data from OpenWeatherMap and updates the UI.
- `assets/` — images and other static assets used by the UI.

**API key**
This project uses OpenWeatherMap. The API key is currently set in `server.js` as the `apiKey` variable. Note that embedding API keys in client-side code exposes them publicly — consider moving requests to a server-side proxy or using a restricted key for production.

**Customize**
- To change the API key, open `server.js` and update the `apiKey` value.
- To change displayed units, edit the `units` parameter in the fetch URL inside `getFetchData()`.

**Troubleshooting**
- If forecasts or weather data do not load, check the browser console for CORS or network errors and ensure the API key is valid.

**License & credits**
This is a small demo project. You may reuse and adapt it.

---
If you'd like, I can add a screenshot, improve wording, or create a small express server to serve the files.
