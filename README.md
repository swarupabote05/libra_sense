# 📚 LibraSense — Smart Library Noise Monitor

A real-time library noise monitoring system with live mic input,
floor heatmap, trend charts, and an alert system.

---

## 🚀 Quick Start

### Step 1 — Run the Frontend (no install needed)
Just open `index.html` in Chrome or Edge.
Click "Start Monitoring" and allow microphone access.

### Step 2 — Run the Backend (optional, adds data logging)

```bash
# Install dependencies (one time only)
pip install -r requirements.txt

# Start the server
python app.py
```

Server runs at: http://localhost:5000

---

## 📡 API Reference

| Method | Endpoint                  | Description              |
|--------|---------------------------|--------------------------|
| GET    | /api/zones                | All 20 zones + levels    |
| GET    | /api/zones/:id            | Single zone + history    |
| POST   | /api/readings             | Submit a noise reading   |
| GET    | /api/alerts               | Alert log                |
| POST   | /api/alerts               | Post manual alert        |
| GET    | /api/stats                | Session statistics       |
| GET    | /api/analytics/heatmap    | Heatmap snapshot         |
| GET    | /api/analytics/hourly     | Trend data for charts    |
| GET    | /api/report               | Full daily report        |

### Example: Send a noise reading
```bash
curl -X POST http://localhost:5000/api/readings \
  -H "Content-Type: application/json" \
  -d '{"zone_id": "B3", "db_level": 72}'
```

### WebSocket Events
Connect via Socket.IO to `ws://localhost:5000`

| Event (emit)    | Payload                      | Description         |
|-----------------|------------------------------|---------------------|
| send_reading    | {zone_id, db_level}          | Submit reading      |
| get_snapshot    | (none)                       | Request full state  |

| Event (receive) | Description                  |
|-----------------|------------------------------|
| noise_update    | New reading broadcast        |
| alert           | New alert triggered          |
| heatmap_update  | All zone levels snapshot     |
| snapshot        | Full state (on request)      |

---

## 🏗️ Project Structure

```
library-noise/
├── index.html        # Frontend (everything in one file)
├── app.py            # Flask backend
├── requirements.txt  # Python dependencies
└── README.md
```

---

## 🎯 Noise Categories

| Category | dB Range | Color  |
|----------|----------|--------|
| Silent   | 0–29 dB  | Gray   |
| Low      | 30–49 dB | Green  |
| Medium   | 50–69 dB | Yellow |
| Noisy    | 70+ dB   | Red    |

---

## 🔧 Tech Stack

**Frontend**
- Vanilla HTML/CSS/JS
- Web Audio API (microphone)
- Chart.js (trend graph)
- CSS Grid (heatmap)

**Backend**
- Python + Flask
- Flask-SocketIO (WebSockets)
- Flask-CORS
- In-memory data store (no DB needed for demo)

---

## 💡 Hackathon Tips

1. **Live demo**: The frontend works standalone — just open in Chrome
2. **Show the heatmap**: Click different zones to monitor them
3. **Make noise**: Clap near the mic to trigger a red alert live
4. **Show the API**: Open `http://localhost:5000/api/report` in browser for a full JSON report
5. **Pitch angle**: "Data-driven library management — we don't just detect noise, we generate actionable insights for librarians"
