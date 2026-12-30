# Awesome Trader

**Full-stack algorithmic trading system with a multi-strategy Python backend, probability & risk engines, MEXC integration, and a React + Vite dashboard.**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Backend-Python-blue.svg)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB.svg)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage-blue.svg)

---

## ✨ Key Components

- **Trading & Risk Engines (`backend/`)**:
  - `logic_engine.py` & `risk_engine.py` — Strategy execution and position/risk management
  - `probability_model.py` (`prob_model.pkl`) — Probability-based trade scoring
  - `mexc_client.py` — MEXC exchange connectivity
  - `deepseek_client.py` — AI-assisted market analysis
  - `google_sheets_client.py` — Live trade and position synchronization to Google Sheets
- **Web Dashboard (`frontend/`)**: React + Vite interface served alongside the Python backend.
- **Automated Tests**: Unit, integration, logic, WebSocket, and system audit tests (`backend/test_*.py`).

---

## 📦 Quick Start

### Docker (Recommended — Multi-Stage Build)
```bash
cp backend/.env.example backend/.env
docker build -t awesome-trader .
docker run -p 8000:8000 --env-file backend/.env awesome-trader
```

### Local Development
```bash
# Backend
cd backend
pip install -r requirements.txt
python main.py

# Frontend
cd ../frontend
npm install
npm run dev
```

## 📄 License
MIT License — see [`LICENSE`](LICENSE).
