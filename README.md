# 🏔️ Himalaya Guard

**AI-based landslide and flood early warning system for the Himalayan region (Nepal + India), using NASA satellite data and machine learning.**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/python-3.10+-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 About

The Himalayas face frequent landslides and floods, often triggered by heavy rainfall, steep slopes and unstable terrain. Himalaya Guard collects satellite, weather and geographical data, analyzes it with machine learning, and shows a **risk score** for each zone on an interactive dashboard inspired by NASA's [EONET](https://eonet.gsfc.nasa.gov).

## ✨ Features (Planned)

- EONET-style event tracker dashboard with sliding tab navigation
- Landslide susceptibility mapping using ML
- Rainfall-triggered risk prediction
- Live weather and satellite data integration
- Interactive GIS map
- Early warning alerts

## 🧠 How It Works

```
Data Collection → Preprocessing → Feature Engineering → ML Model → Risk Assessment → Dashboard & Alerts
```

**Input data:** rainfall, temperature, elevation, slope angle, soil type, satellite imagery, geological data, historical landslide records.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Machine Learning | Python, Scikit-learn, XGBoost |
| Geospatial | GeoPandas, Rasterio |
| Maps | Leaflet |
| Backend (planned) | FastAPI |
| Database (planned) | PostgreSQL + PostGIS |

## 🛰️ Data Sources

- [NASA Earthdata](https://earthdata.nasa.gov)
- [NASA EONET](https://eonet.gsfc.nasa.gov)
- [Copernicus Data Space (Sentinel)](https://dataspace.copernicus.eu)
- [USGS](https://www.usgs.gov)
- [Google Earth Engine](https://earthengine.google.com)
- [Open-Meteo](https://open-meteo.com)

## 📁 Project Structure

```
himalaya-guard/
├── frontend/     # Website (HTML, CSS, JS)
├── backend/      # API (planned)
├── ml/           # Notebooks, models, source code
├── data/         # Datasets (not tracked by Git)
├── docs/         # Documentation
└── README.md
```

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/himalaya-guard.git
cd himalaya-guard

# Run the frontend
# Open frontend/index.html in your browser
```

## 🗺️ Roadmap

- [x] Project setup
- [ ] Frontend skeleton (all tabs + slide transitions)
- [ ] Dataset collection and cleaning
- [ ] Landslide susceptibility model
- [ ] Rainfall-triggered risk model
- [ ] Interactive map integration
- [ ] Live weather and satellite data
- [ ] Early warning alerts

## ⚠️ Disclaimer

This is an academic project. Risk scores are model estimates, not official warnings. Do not use them as a replacement for guidance from local disaster management authorities.

## 👤 Author

**Raj Mishra**
MCA Student, Acropolis Institute of Technology and Research (AITR), Indore

## 📄 License

This project is licensed under the MIT License.
