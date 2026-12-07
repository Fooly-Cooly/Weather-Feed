# Weather Feed

> A sleek, terminal-aesthetic live weather feed with current conditions and 7-day outlook.

🔗 **Live Demo:** [https://fooly-cooly.github.io/Weather-Feed/](https://fooly-cooly.github.io/Weather-Feed/)

---

## Overview

A clean, responsive weather application matching the Fooly-Cooly terminal design system. It delivers accurate forecasts with zero API keys required, powered by the Open-Meteo API.

### Features

- 🌡️ **Current Conditions:** Real-time temperature, apparent temperature, rain chance, humidity, wind speed, UV index, sunrise/sunset times, and a live city-local clock.
- 🍃 **Air Quality:** Live US AQI (with category rating), PM2.5, PM10, and Ozone (O₃) levels.
- 📅 **7-Day Forecast:** Daily highs/lows, temperature range bars, weather icons, and precipitation probabilities.
- 📈 **Hourly Trends:** Next-24-hour temperature and precipitation breakdown with wheel and drag scrolling.
- 🔍 **City Geocoding & Saved Locations:** Search by city, state, or ZIP with autocomplete, a `📍 Current` geolocation pill, and hold-to-drag reorderable location chips (desktop & mobile) with 2-row overflow scrolling.
- 🔄 **Unit & Time Toggles:** Switch seamlessly between °F/mph and °C/km/h, and between 12-hour and 24-hour time formats.
- 📡 **Direct Links:** Location-aware [weather.gov](https://www.weather.gov/) link for US alerts and radar.

---

## Technologies Used

- **HTML5 & CSS3** (Custom design tokens matching Fooly-Cooly dark theme)
- **Vanilla JavaScript (ES6+)**
- **Open-Meteo API** (No API key required)

---

## Local Development

Open `index.html` in any modern browser or run a local server:

```bash
python -m http.server 8000
```

---

## Author & Links

Part of the [Fooly-Cooly](https://github.com/Fooly-Cooly) project suite.  
Main portfolio: [fooly-cooly.github.io](https://fooly-cooly.github.io/)
