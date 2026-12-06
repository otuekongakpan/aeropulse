<div align="center">

# AeroPulse

**Real-Time Aviation Telemetry, Route Weather Intelligence & Corridor Travel Risk Dashboard**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://aeropulse-xrm0.onrender.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/Bundler-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

[View Live Application](https://aeropulse-xrm0.onrender.com/) · [Report an Issue](https://github.com/otuekongakpan/aeropulse/issues)

</div>

---

## Overview

**AeroPulse** is a modular web application built to help travelers and aviation enthusiasts monitor live flights, inspect synchronized origin-to-destination weather conditions, and evaluate corridor-level travel risks in a single interface.

Rather than forcing users to cross-reference separate flight trackers and meteorological forecasts, AeroPulse aggregates flight status telemetry with destination weather hazards to compute an actionable **0–100 Travel Risk Score** and generate automated packing recommendations.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Live Flight Search & Filtering** | Search and filter active flights in real time by flight number, departure/arrival route, or current flight status. |
| **Synchronized Route Weather** | Fetches and pairs origin and destination weather conditions alongside live flight telemetry. |
| **Corridor Travel Risk Score** | Evaluates meteorological and route variables to calculate a `0–100` risk index for rapid trip assessment. |
| **Personal Flight Watchlist** | Pin and manage priority flights in a persistent watchlist for quick status monitoring. |
| **Smart Gear & Packing Guide** | Automatically recommends travel gear and clothing based on destination temperature and weather conditions. |
| **Customizable Preferences** | Configure background data refresh intervals and toggle between Metric (`°C`, `km/h`) and Imperial (`°F`, `mph`) units. |

---

## Architecture & Data Flow

    ┌──────────────────────┐      ┌──────────────────────┐
    │  Flight Telemetry    │      │  Meteorological API  │
    │  (Status & Routes)   │      │  (Origin & Dest.)    │
    └──────────┬───────────┘      └──────────┬───────────┘
               │                             │
               └──────────────┬──────────────┘
                              ▼
               ┌─────────────────────────────┐
               │   Data Normalization Layer  │
               │ (Fallback & Unit Handling)  │
               └──────────────┬──────────────┘
                              ▼
               ┌─────────────────────────────┐
               │   Travel Risk & Packing     │
               │   Scoring Engine (0–100)    │
               └──────────────┬──────────────┘
                              ▼
               ┌─────────────────────────────┐
               │   Modular Dashboard UI      │
               │ (Tracker, Weather, Watchlist)│
               └─────────────────────────────┘

---

## Tech Stack

- **Core:** Vanilla JavaScript (`ES6+`), HTML5, CSS3
- **Build & Dev Server:** Vite
- **Code Quality & Formatting:** ESLint, Prettier, EditorConfig, Babel
- **Hosting & CI/CD:** Render (auto-deployed from `master`)

---

## Repository Structure

    aeropulse/
    ├── src/                    # Modular application source code
    │   ├── dashboard/          # Main dashboard views, watchlist & user preferences
    │   ├── tracker/            # Live flight search, filtering & telemetry handlers
    │   └── weather/            # Route weather fetching, risk scoring & packing logic
    ├── .editorconfig           # Consistent editor indentation and whitespace rules
    ├── .eslintrc.json          # JavaScript linting rules
    ├── .prettierrc             # Code formatting configuration
    ├── babel.config.js         # Babel transpilation configuration
    ├── package.json            # Dependencies and npm scripts
    └── vite.config.js          # Vite build and dev server configuration

---

## Getting Started

### Prerequisites

- **Node.js** (v18.0 or higher)
- **npm** (v9.0 or higher)

### Local Setup

1. **Clone the repository**

       git clone https://github.com/otuekongakpan/aeropulse.git
       cd aeropulse

2. **Install dependencies**

       npm install

3. **Configure environment variables**
   Create a `.env` file in the project root:

       VITE_FLIGHT_API_KEY=your_flight_api_key_here
       VITE_WEATHER_API_KEY=your_weather_api_key_here

4. **Run the development server**

       npm run dev

   Open the local URL shown in your terminal (typically `http://localhost:5173`).

5. **Create a production build**

       npm run build

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

## Author

**Otuekong Akpan**
- GitHub: [@otuekongakpan](https://github.com/otuekongakpan)
- Live App: [https://aeropulse-xrm0.onrender.com/](https://aeropulse-xrm0.onrender.com/)
