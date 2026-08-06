# SkyPulse — Production-Ready Global Weather Forecasting Web Application

SkyPulse is a modern, high-performance, glassmorphism-designed global weather forecasting web application. It integrates free, open-source APIs from **Open-Meteo** (Geocoding, Weather Forecast, and Air Quality APIs) without requiring any API keys.

---

## Features

- 🌍 **Global Coverage**: Select from over 50 countries and hundreds of pre-populated cities.
- ⚡ **Real-Time Data**: Current weather conditions, feels-like temperature, wind speeds, humidity, UV index, cloud cover, dew point, and visibility.
- 🫁 **Air Quality Index**: Real-time European & US AQI metrics alongside PM2.5 and PM10 pollutant tracking.
- 🕐 **24-Hour & 7-Day Forecasts**: Interactive hourly cards and weekly forecast breakdowns with visual temperature range bars.
- 🎨 **Apple Weather & Windows 11 Inspired UI**: Premium Glassmorphism visual design with frosted glass cards, dynamic background gradients, light/dark modes, and floating particles.
- 📱 **Progressive Web App (PWA)**: Installable, responsive across desktop, tablet, and mobile, with offline caching via Service Worker.
- 📍 **Browser Geolocation**: Instant weather lookup based on current GPS location.
- ⚙️ **Unit Toggles**: Quick switching between Metric (°C, km/h) and Imperial (°F, mph) units.
- 💾 **Favourites & Recent Searches**: LocalStorage caching for user preferences and rapid access.
- 🛡️ **Security & Performance**: XSS input sanitization, in-memory response caching (5-min TTL), and standard PEP 8 compliance.

---

## Project Structure

```text
weather-app/
├── app.py                  # Flask Application Factory & Server Entry Point
├── routes.py               # REST API Routes & Request Handling
├── requirements.txt        # Python Dependencies
├── .gitignore              # Ignored Files for Version Control
├── README.md               # Application Documentation
├── data/
│   └── countries.json      # Dataset of Countries and Major Cities with Coordinates
├── templates/
│   └── index.html          # Semantic HTML5 Jinja2 Template (Tailwind CSS v3)
├── static/
│   ├── css/
│   │   └── style.css       # Custom Glassmorphism Styles & Animations
│   ├── js/
│   │   └── app.js          # Modular ES6+ JavaScript Client Logic
│   ├── manifest.json       # PWA App Manifest
│   └── sw.js               # Service Worker for Offline Support
└── android/                # Android Studio WebView Wrapper Project
    ├── AndroidManifest.xml
    ├── MainActivity.java
    ├── build.gradle
    └── README.md
```

---

## Dependencies

- **Python 3.12+**
- **Flask**: Lightweight web application framework
- **Flask-CORS**: Cross-Origin Resource Sharing handler
- **Requests**: HTTP library for proxying Open-Meteo requests
- **Gunicorn**: WSGI HTTP Server for UNIX production environments

---

## Local Setup & Installation

### 1. Prerequisites
Ensure Python 3.12+ and `pip` are installed on your system.

### 2. Clone Repository & Create Virtual Environment
```bash
git clone https://github.com/your-username/weather-app.git
cd weather-app

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python app.py
```
Open your browser and navigate to: **`http://localhost:5000`**

---

## Deployment Guide

### Deploying to Render
1. Create a new **Web Service** on [Render](https://render.com).
2. Connect your Git repository.
3. Configure settings:
   - **Environment**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:create_app()`
4. Click **Create Web Service**.

### Deploying to Railway
1. Create a project on [Railway](https://railway.app).
2. Select **Deploy from GitHub repo**.
3. Railway will automatically detect `requirements.txt` and `Procfile` / `app.py`.
4. Set the Start Command to: `gunicorn app:create_app()`.

### Deploying to PythonAnywhere
1. Create a Web app on [PythonAnywhere](https://www.pythonanywhere.com).
2. Select **Manual Configuration** -> **Python 3.12**.
3. Upload the project directory or clone via Git.
4. Point the WSGI configuration file to `app.py`'s `create_app()` factory.

### Frontend-Only Deployment (Vercel / Netlify)
To host the frontend separately:
1. Deploy `templates/index.html` and `static/` as a static site.
2. Update the `fetch()` endpoints in `static/js/app.js` to point to your backend API URL.

---

## Testing & Quality Assurance Checklist

### Manual Test Scenarios
- [x] **Country/City Cascade**: Select "United States" -> Verify city dropdown populates with US cities.
- [x] **Weather Lookup**: Select "New York" -> Verify temperature, condition, humidity, wind speed, and 7-day forecast populate.
- [x] **Geolocation**: Click location icon -> Verify location permission prompt and weather render for detected coordinates.
- [x] **Unit Conversion**: Toggle °C / °F and km/h / mph -> Verify values update seamlessly without reloading.
- [x] **Theme Toggle**: Switch between Dark and Light mode -> Verify glass card contrast and background orbs shift properly.
- [x] **Favourites Persistence**: Click favourite star -> Refresh page -> Verify city remains in Favourites bar.

### Browser & Device Compatibility
- Tested across Chrome, Firefox, Safari, and Edge.
- Verified on Desktop (1920x1080), Tablet (768x1024), and Mobile Viewports (375x812).

---

## Troubleshooting

- **Issue**: Cities dropdown is empty after selecting a country.
  - **Solution**: Ensure `data/countries.json` exists in the `data/` folder and contains valid JSON syntax.
- **Issue**: Weather data fails to load (HTTP 503 / 504).
  - **Solution**: Verify your server has outbound internet connectivity to `api.open-meteo.com`.
- **Issue**: Geolocation fails in browser.
  - **Solution**: Modern browsers require HTTPS to enable the Geolocation API. Ensure you are testing over `localhost` or HTTPS.

---

## Future Improvements

- Add interactive radar map overlays (using OpenLayers / Leaflet).
- Add push notifications for severe weather alerts.
- Expand city database with additional regional territories.
