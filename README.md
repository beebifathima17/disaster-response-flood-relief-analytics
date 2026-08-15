# 🛡️ NDRF Command Center — Disaster Response & Flood Relief Resource Analytics

A professional emergency-response command center dashboard built for the **Smart India Hackathon (SIH)** prototype.

## 🚀 How to Run

**No installation required.** Simply open the file in your browser:

```
Double-click:  index.html
```

Or right-click → **Open with** → **Google Chrome / Edge / Firefox**

> Requires an internet connection (loads React, Recharts from CDN on first open).  
> Works entirely offline after the first load if browser has cached the CDN scripts.

---

## 📁 Project Structure

```
disaster-response-dashboard/
└── index.html          ← Complete self-contained application
```

All code is organized in clearly labeled sections inside `index.html`:

| Section | Description |
|---------|-------------|
| `/* CSS DESIGN SYSTEM */` | Color tokens, typography, layout |
| `/* MOCK DATA */` | All sample data — easy to replace with real APIs |
| `/* UTILS */` | Helper functions (number formatting, etc.) |
| `/* COMMON COMPONENTS */` | KPICard, StatusBadge, AlertBanner, ProgressBar |
| `/* LAYOUT */` | Sidebar, TopBar navigation |
| `/* PAGE: ... */` | One section per page (8 total) |
| `/* APP ROOT */` | React routing and app entry |

---

## 🗂️ Pages

| # | Page | Description |
|---|------|-------------|
| 1 | **Operational Overview** | KPI cards, incident register, alerts, activity feed |
| 2 | **Flood Risk Map** | SVG map with risk zones, rivers, shelters, relief centers |
| 3 | **Resource Inventory** | Resource cards, shortage alerts, detailed table |
| 4 | **Emergency Dispatch** | Priority queue, assign/accept/complete actions |
| 5 | **Alerts & Shelter Status** | Alert feed with filters, shelter capacity grid |
| 6 | **AI Strategic Insights** | Simulated AI predictions, recommendations |
| 7 | **Analytics & Reports** | 6 charts — population trends, resources, impact |
| 8 | **Shelter Management** | Shelter table + cards with facilities status |

---

## 🎨 Design System

- **Theme:** Dark professional command-center
- **Primary Font:** Inter
- **Data Font:** JetBrains Mono
- **Accent Colors:** Amber (primary), Red (critical), Green (success), Blue (info)
- **Background:** `#070b12` (near-black navy)

---

## 🔧 Customization

### Change Mock Data
All data is in the `MOCK` object near the top of the `<script>` block:
```javascript
const MOCK = {
  stats: { ... },
  incidents: [ ... ],
  resources: [ ... ],
  // etc.
};
```

### Connect to a Real API
Replace the `MOCK` data object with `fetch()` calls to your backend. Example:
```javascript
const [data, setData] = React.useState(null);
React.useEffect(() => {
  fetch('/api/dashboard').then(r => r.json()).then(setData);
}, []);
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| React 18 (CDN) | UI framework |
| Babel Standalone | JSX transpilation |
| Recharts | Charts and data visualization |
| CSS Custom Properties | Design system tokens |
| Google Fonts | Inter + JetBrains Mono |

---

## 🏆 SIH Hackathon Notes

- Clearly labeled **"SIMULATED AI INSIGHTS"** on the AI page
- All navigation and interactions are **fully functional** with mock data
- **Modular code structure** — easy for judges to understand and modify
- **Realistic mock data** based on Bihar flood scenarios (2026 prototype)
- **Responsive design** — works on laptops and larger screens

---

*Built for Smart India Hackathon 2026 | Disaster Response & Flood Relief Resource Analytics*
