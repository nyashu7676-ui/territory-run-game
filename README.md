# TerritoryRun 🎮

## 📌 About the Project

TerritoryRun is a real-world GPS-based territory capture game. Players run in the real world and use their GPS location to create and capture territories on a live map.

The goal is to run, capture more territory, compete with other players, and improve your position on the leaderboard.

## 🎯 Objectives

- Track the player's running route using GPS.
- Allow players to capture territories by running.
- Display captured territories on a live map.
- Provide a leaderboard based on territory captured.
- Support real-time updates between players.
- Provide rewards and player statistics.

## ✨ Features

- 🗺️ Live map with territory display
- 📍 GPS-based running and location tracking
- 🏃 Run tracking
- 🏆 Leaderboard
- 👤 User profile
- 🔐 User authentication
- 🎁 Rewards and XP
- ⚡ Real-time territory updates
- 📡 WebSocket communication
- 💾 Offline run data storage
- 🛡️ GPS validation and anti-cheat protection

## 🛠️ Technologies Used

### Mobile Application
- Flutter
- Dart
- Google Maps
- Geolocator
- Riverpod
- Firebase
- Hive

### Backend
- Node.js
- Express.js
- WebSocket
- MongoDB
- Redis
- Firebase

### DevOps
- GitHub Actions
- Docker
- Google Play Console

## 📂 Project Structure

```text
territoryrun/
├── docs/
├── flutter_app/
│   ├── lib/
│   │   ├── core/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── map/
│   │   │   ├── run/
│   │   │   ├── profile/
│   │   │   └── leaderboard/
│   │   └── shared/
│   └── pubspec.yaml
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── utils/
│   ├── config/
│   └── server.js
├── database/
└── SETUP_GUIDE.txt
