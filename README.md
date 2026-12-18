# UK Wind Generation Forecast Dashboard

Full-stack analytics dashboard for evaluating the accuracy of UK day-ahead wind generation forecasts (January 2026) using real-world data from the Elexon API.

## Live Demo

* **Frontend (Vercel):** [qxw-energy-dashboard.vercel.app](https://qxw-energy-dashboard.vercel.app)
* **Backend API (Northflank):** [p01--energy-dashboard-backend--l4hj4k4pylnz.code.run](https://p01--energy-dashboard-backend--l4hj4k4pylnz.code.run)

## Key Features

* **Forecast vs. Actuals Visualization:** Interactive time-series line charts built with Recharts comparing actual and forecasted UK wind generation (MW).
* **Accuracy Metrics:** Server-side calculation of **MAE**, **RMSE**, and **MAPE** to quantify forecast error for day-ahead analysis.
* **Automated Data Pipeline:** Python ingestion script (`fetch_data.py`) that extracts, cleans, and merges Elexon API data into a CSV dataset.
* **Containerized Full-Stack Setup:** Multi-stage Docker build (Nginx serving React/Vite) orchestrated alongside FastAPI via Docker Compose.

## Tech Stack

* **Backend:** Python, FastAPI, Pandas
* **Frontend:** React, TypeScript, Vite, Recharts, Axios
* **Infrastructure:** Docker, Docker Compose, Nginx, Vercel, Northflank

## Project Structure

```text
├── backend/
│   ├── fetch_data.py     # Extracts, cleans & merges Elexon API data into CSV
│   ├── main.py           # FastAPI server exposing time-series data & error metrics (MAE, RMSE, MAPE)
│   ├── jan_2026_wind_data.csv
│   ├── requirements.txt
│   └── Dockerfile        # Python container configuration
├── frontend/
│   ├── src/
│   │   ├── App.tsx       # React dashboard with Recharts visualizations & KPI cards
│   │   └── App.css       # Dashboard styling
│   └── Dockerfile        # Multi-stage build using Nginx
└── docker-compose.yml    # Orchestrates frontend & backend services
```

## How to Start Locally

### Prerequisites

* [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

### Run the Application

1. Clone this repository:

```bash
git clone https://github.com/shambhavi-kashyap/qxw-energy-dashboard.git
cd qxw-energy-dashboard
```

2. Build and start both services:

```bash
docker-compose up --build
```

3. Open the app in your browser:
   * **Frontend Dashboard:** `http://localhost:3000`
   * **Backend API:** `http://localhost:8000`
