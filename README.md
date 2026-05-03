# ⚾ MLB Pro Analyzer v3.0

**Advanced Sabermetrics Dashboard • Real-Time Matchup Intelligence • Smart Parlay Builder**

A professional, production-ready Streamlit application for baseball analytics, featuring cutting-edge sabermetrics, interactive visualizations, and an intelligent parlay builder with strict no-overlap rules.

![MLB Pro Analyzer](https://via.placeholder.com/800x400/0F1117/00D4FF?text=MLB+Pro+Analyzer+v3.0)

---

## ✨ Features

### 📅 Today's Games
- Live-updating schedule for 8+ MLB matchups
- Real-time scores, weather, park factors, and starting pitchers
- Quick edge previews for every game
- **Live Mode** toggle with simulated in-game updates

### 🔮 Matchup Analyzer
- Deep-dive batter vs. pitcher analysis
- **Exact Matchup Edge Score** formula:
  ```
  Edge = (xwOBA × 0.40) + (Barrel% × 0.20) + (Contact Rate × 0.20) + (FIP × 0.10) + (WHIP × 0.10)
  ```
- Hit probability with park factor + weather adjustments
- Interactive contribution breakdown chart
- **🔥 HIGH VALUE** detection when edge > 10%
- Skill radar profiles for hitters

### 💰 Parlay Builder (Flagship Feature)
- Automatically generates **3 optimized parlays**:
  - **2-Leg Super Seguro** (highest probability)
  - **3-Leg Seguro** (balanced)
  - **4-Leg Medio** (higher reward)
- **Strict no-repeat rule** — no shared teams or players across all parlays
- Real-time American odds, combined probability, and payout calculator
- One-click logging to personal betting history
- Risk level indicators with color coding

### 📊 Player Database
- 25+ hitters + 16 pitchers with full advanced metrics
- Instant search by name or team
- Sortable data tables with professional formatting
- Individual player profiles with:
  - Key sabermetric cards
  - Interactive radar skill charts
  - Contextual insights and percentile rankings

### 📱 Social Trends
- Simulated real-time X (Twitter) trending topics
- Engagement metrics, sentiment analysis, and momentum indicators
- Live Mode boosts social volume dynamically

### 🧠 Learning System (Sidebar)
- Persistent bet history tracking
- Live **Win Rate %** and **Total Profit (Units)**
- Simulate outcomes based on true probabilities
- Clear history with one click

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone or download the repository
cd mlb-pro-analyzer

# Install dependencies
pip install -r requirements.txt

# Launch the app
streamlit run mlb_pro_analyzer.py
```

The dashboard will open automatically in your browser at `http://localhost:8501`.

### Connecting to the App

**Local Access (Default)**
- The app automatically opens in your default browser
- If it doesn't open, manually visit: **http://localhost:8501**

**Access from Another Device (Phone / Tablet / Another Computer)**
1. Find your computer's local IP address:
   - Windows: `ipconfig` → look for "IPv4 Address"
   - Mac/Linux: `ifconfig` or `ip addr`
2. On the other device, open: `http://YOUR-IP:8501` (example: `http://192.168.1.45:8501`)

**Stopping the App**
- Press `Ctrl + C` in the terminal where Streamlit is running

**Common Connection Issues & Fixes**

| Problem                        | Solution |
|--------------------------------|----------|
| Port 8501 already in use       | `streamlit run mlb_pro_analyzer.py --server.port 8502` |
| Browser doesn't open           | Manually visit `http://localhost:8501` |
| "Connection refused"           | Make sure you ran the `streamlit run` command and wait 5–10 seconds |
| Firewall blocking              | Allow Python/Streamlit through your firewall or use `--server.address 0.0.0.0` |
| Want to share with teammates   | Use `--server.address 0.0.0.0 --server.port 8501` then share your IP |

**Deploying to Streamlit Cloud (Free Public Hosting)**
1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your GitHub account and select this repository
4. Set main file path to `mlb_pro_analyzer.py`
5. Click **Deploy** — your app will be live at `https://your-app-name.streamlit.app`

---

## 🛠 Tech Stack

| Component       | Technology                          |
|-----------------|-------------------------------------|
| Framework       | Streamlit 1.32+                     |
| Data            | pandas, numpy                       |
| Visualizations  | plotly (interactive charts)         |
| Styling         | Custom CSS (dark sports theme)      |
| State           | st.session_state + @st.cache_data   |
| Data Source     | Fully simulated (2026 season)       |

---

## 📊 Data & Metrics Included

**Hitters (25 players)**
- AVG, xwOBA, wRC+, Barrel%, Hard Hit%, K%, BABIP, WAR, SLG, OPS
- Derived: `contact_rate`, `power_index`, `recent_wOBA_10`

**Pitchers (16 players)**
- FIP, Stuff+, CSW%, WHIP, contact_rate_allowed, K%

**Matchup Intelligence**
- Park Factor adjustments (0.93 – 1.12)
- Weather modifiers (wind, temperature, precipitation)
- Live probability recalculations

---

## 🎯 Key Algorithms

- **Matchup Edge Score** — Weighted composite of batter skill + pitcher vulnerability
- **Hit Probability Engine** — Logistic-style conversion with park/weather modifiers
- **Smart Parlay Selector** — Greedy selection with hard constraints (no team/player reuse)
- **American Odds Converter** — Accurate +/- odds from probability

---

## 📸 Screenshots

### Main Dashboard
*(Dark theme with neon accents — professional sports betting aesthetic)*

### Parlay Builder Example
- 2-Leg: Judge + Ohtani → +185 combined
- 3-Leg: Soto + Freeman + Witt → +420 combined
- 4-Leg: Balanced value parlay → +780 combined

*(All with zero overlapping teams/players)*

---

## ⚠️ Important Notes

- This is a **demo / educational tool** with fully simulated 2026-season data.
- All betting outcomes are randomly simulated based on calculated probabilities.
- **Not for real-money gambling** — for analysis and entertainment only.
- Data refreshes on every interaction; Live Mode adds realistic variance.

---

## 📄 License

MIT License — Free to use, modify, and distribute for educational and personal projects.

---

## 🙌 Credits

Built with ❤️ for the sabermetrics community by Grok (xAI) — May 2026

**Enjoy the analytics. Bet responsibly (in simulation).** ⚾

---

*Version 3.0 — Complete rewrite with 5-tab architecture, full feature parity, and production-grade UI/UX.*