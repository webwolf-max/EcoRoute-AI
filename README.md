# EcoRoute AI 🌿🚀
**Real-Time Emission-Aware Public Transport Optimization System**

EcoRoute AI is a next-gen transport optimization platform that minimizes **Fuel Consumption + CO₂ Emissions** instead of just travel time. It features a "Uber-like" P2P EV charging network.

## 🌟 Features
- **Emission-Aware Routing**: AI algorithm minimizing CO2 impact.
- **Live Dashboard**: Real-time stats on fuel saved and active routes.
- **EV Station Hub**: Find and book public/private charging stations (P2P model).
- **Interactive Map**: Visualize routes and congestion.
- **Premium UI**: Glassmorphism design with Dark Mode.

## 🛠️ Tech Stack
- **Backend**: FastAPI (Python), NetworkX (AI Graph), Pydantic
- **Frontend**: React (Vite), TailwindCSS, Recharts, Leaflet Maps
- **AI Engine**: Custom Emission Models + A* Search

## 🚀 How to Run

### Prerequisites
- Python 3.8+
- Node.js & npm

### 1️⃣ Setup Backend
1. Navigate to `backend`:
   ```bash
   cd EcoRouteAI/backend
   ```
2. Create virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the server:
   ```bash
   uvicorn app.main:app --reload
   ```
   *API will be running at `http://localhost:8000`*

### 2️⃣ Setup Frontend
1. Navigate to `frontend`:
   ```bash
   cd EcoRouteAI/frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   *App will be running at `http://localhost:5173`*

## 🧪 Simulation / Demo Mode
Since this is a hackathon project, the system uses **Real-Time Simulation Mode** by default needed API keys are not provided. 
- Traffic data is simulated based on realistic city models.
- "Optimize" button returns calculated routes instantly.
- Dashboard updates every 5 seconds with live simulated metrics.

## 📱 License
MIT License. Built for Innovation.
