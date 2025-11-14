# 🌊 Atmos - Real-Time Emission Monitoring System

<div align="center">

**AI-Powered Environmental Monitoring for Industrial Safety**

[![Production Ready](https://img.shields.io/badge/status-production--ready-success)](https://anshuSharma111.github.io/Atmos/)
[![React Native](https://img.shields.io/badge/React%20Native-0.82.0-blue)](https://reactnative.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-green)](https://expressjs.com/)
[![YOLOv8](https://img.shields.io/badge/AI-YOLOv8n-orange)](https://github.com/ultralytics/ultralytics)

[Live Demo](https://anshuSharma111.github.io/Atmos/) • [Backend API](https://atmos-7hli.onrender.com)

</div>

---

## 🎯 What is Atmos?

**Atmos** is an intelligent, real-time emission monitoring system designed to enhance industrial safety by combining computer vision AI with environmental sensor monitoring. Built for factories, industrial plants, and hazardous environments, Atmos provides instant detection and alerting for fire, smoke, and dangerous gas emissions.

### The Problem
Industrial environments face critical safety challenges:
- **Fire hazards** from combustible materials and processes
- **Gas emissions** (CO₂, CH₄) that can be toxic or explosive
- **Delayed detection** leading to catastrophic incidents
- **Manual monitoring** that is error-prone and inefficient

### Our Solution
Atmos provides a comprehensive monitoring solution:
- 🔥 **Real-time fire and smoke detection** using YOLOv8 AI
- 📊 **Live gas emission monitoring** (CO₂ and CH₄ levels)
- 📱 **Mobile-first design** - Stream from any Android device
- 🚨 **Instant alerts** with detailed incident reports
- 🌐 **Web-based monitoring** - Access from anywhere
- 💾 **Incident documentation** - Downloadable PDF reports

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ATMOS ECOSYSTEM                          │
└─────────────────────────────────────────────────────────────┘

📱 MOBILE BROADCASTER          🌐 BACKEND SERVER          🖥️ WEB MONITORING
(React Native)                 (Node.js + YOLOv8)         (GitHub Pages)

┌──────────────┐              ┌──────────────┐            ┌──────────────┐
│   Camera     │──WebRTC─────→│   Signaling  │←──WebRTC──│  Live Video  │
│   Stream     │              │   Server     │            │   Display    │
├──────────────┤              ├──────────────┤            ├──────────────┤
│  Microphone  │              │   YOLOv8n    │            │ Fire/Smoke   │
│  (Optional)  │              │  Detection   │            │  Detection   │
├──────────────┤              ├──────────────┤            ├──────────────┤
│  Exclusive   │              │  Alert       │            │  Alert       │
│  Camera      │              │  System      │            │  Modals      │
│  Access      │              └──────────────┘            ├──────────────┤
└──────────────┘                     │                    │  Sensor      │
                                     │                    │  Graphs      │
                               Frame Analysis             ├──────────────┤
                               Fire Detection             │ Weather &    │
                               Gas Monitoring             │ Emissions    │
                                                          └──────────────┘

Features:                     Features:                   Features:
• Back camera streaming       • WebRTC signaling          • Real-time dashboard
• 640x480 @ 30fps            • YOLOv8n fire/smoke AI     • Alert management
• Auto-reconnect             • Socket.IO messaging       • Incident reports
• Connection status          • Multi-viewer support      • Live data graphs
```

---

## ✨ Key Features

### 🎥 **Intelligent Video Monitoring**
- Real-time HD video streaming (640x480 @ 30fps)
- Mobile device camera as monitoring sensor
- WebRTC for low-latency, encrypted transmission
- Exclusive camera access (no hardware conflicts)

### 🔥 **AI-Powered Detection**
- **YOLOv8n** (nano) model for fast inference (~50-200ms)
- Fire and smoke detection with 45% confidence threshold
- Real-time frame analysis and classification
- Visual bounding boxes on detected threats

### 📊 **Environmental Monitoring**
- Live CO₂ levels monitoring
- CH₄ (Methane) gas detection
- Normal distribution-based sensor simulation
- Customizable alert thresholds (default: 5000 ppm)

### 🚨 **Advanced Alert System**
- Professional modal-based alerts (no browser popups)
- Captures frame at moment of detection
- Displays sensor readings at alert time
- Downloadable PDF incident reports
- Audio notification for immediate attention
- Alert history with timestamps

### 📈 **Real-Time Data Visualization**
- Live graphs for CO₂ and CH₄ levels
- Historical trend analysis (last 50 data points)
- Color-coded threshold indicators
- Canvas-based rendering for performance

### 🌍 **Environmental Context**
- Current weather data integration
- Local carbon emission levels
- Location-based environmental information
- Powered by Open-Meteo API (free, no key required)

### 🔒 **Enterprise-Grade Security**
- End-to-end WebRTC encryption
- No data storage (stateless system)
- HTTPS-only web access
- No external API keys required

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** 16+ and npm
- **Android Studio** (for mobile app)
- **Python 3.8+** with PyTorch (for YOLO)
- **Git** for version control

### 1. Clone the Repository
```bash
git clone https://github.com/AnshuSharma111/Atmos.git
cd Atmos
npm install
```

### 2. Install Python Dependencies
```bash
pip install torch torchvision ultralytics opencv-python pillow numpy
```

### 3. Configure for Your Environment

#### For Local Development:
Edit `app.config.js` (line 7):
```javascript
const ENVIRONMENT = 'local'; // Change from 'production' to 'local'
```

Edit your local IP (line 19):
```javascript
serverUrl: 'http://YOUR_LOCAL_IP:3001', // Replace with your computer's IP
```

**Find your IP:**
- Windows: `ipconfig` → IPv4 Address
- Mac: `ifconfig | grep inet`
- Linux: `hostname -I`

#### For Production:
Keep `app.config.js` as is:
```javascript
const ENVIRONMENT = 'production';
```

### 4. Start the Backend Server
```bash
npm run server
# Server starts on port 3001
```

### 5. Run the Mobile App
```bash
# Start Metro bundler
npm run react-native-start

# In another terminal, run on Android
npm run android
```

Grant camera and microphone permissions when prompted.

### 6. Open the Web Viewer
- **Local:** `http://localhost:3001/viewer.html`
- **Production:** `https://anshuSharma111.github.io/Atmos/`

---

## 📱 Mobile App Setup (Android)

### Development Build
```bash
# Install dependencies
cd android
./gradlew clean

# Run on connected device
cd ..
npx react-native run-android
```

### Production Release APK
```bash
cd android
./gradlew assembleRelease
# APK location: android/app/build/outputs/apk/release/app-release.apk
```

---

## 🌐 Web Viewer Setup

### Local Development
Server automatically serves viewer at `http://localhost:3001/viewer.html`

### Production Deployment (GitHub Pages)
```bash
# Build and deploy
npm run build
npm run deploy

# Deploys to: https://anshuSharma111.github.io/Atmos/
```

The viewer auto-detects the environment:
- GitHub Pages → Connects to production backend
- Localhost → Connects to local server
- Local network → Connects to network IP

---

## 🔧 Backend Server Setup

### Local Development
```bash
npm run server
# Runs on http://localhost:3001
```

### Production (Render.com)
Current deployment: `https://atmos-7hli.onrender.com`

**Auto-Deploy:** Push to GitHub main branch
```bash
git add .
git commit -m "Update backend"
git push origin main
# Render auto-deploys in 2-3 minutes
```

**Manual Deploy:** Via Render Dashboard
1. Go to https://dashboard.render.com
2. Select your service
3. Click "Manual Deploy"

### Health Check Endpoints
- Server info: `https://atmos-7hli.onrender.com/api/server-info`
- Debug info: `https://atmos-7hli.onrender.com/api/debug`

---

## 🛠️ Technology Stack

### Mobile App
- **React Native** 0.82.0 - Cross-platform framework
- **react-native-vision-camera** 4.7.2 - Camera access
- **react-native-webrtc** 124.0.7 - Video streaming
- **Socket.IO Client** 4.8.1 - Real-time messaging

### Backend
- **Node.js** + **Express** 5.1.0 - Server framework
- **Socket.IO** 4.8.1 - WebSocket server
- **Python** + **PyTorch** - AI inference
- **YOLOv8n** - Object detection model
- **Multer** - File upload handling
- **CORS** - Cross-origin support

### Web Viewer
- **Vanilla JavaScript** - No framework overhead
- **WebRTC API** - Browser video streaming
- **Canvas API** - Graph rendering
- **Socket.IO Client** - Server communication
- **Open-Meteo API** - Weather/emissions data

### Infrastructure
- **Render.com** - Backend hosting (Free tier)
- **GitHub Pages** - Static site hosting
- 
---

---

## 📜 License

This project is developed for HackChrono 2025. 
All rights reserved.

---

## 🎯 Use Cases

### Industrial Facilities
- Manufacturing plants
- Chemical processing facilities
- Oil refineries
- Power plants

### Commercial Buildings
- Warehouses
- Shopping centers
- Office buildings
- Data centers

### Research & Development
- Laboratory monitoring
- Testing facilities
- R&D centers
