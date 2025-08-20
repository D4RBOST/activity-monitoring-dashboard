# Activity Monitoring Dashboard

A real-time web dashboard for monitoring and visualizing worker activities and movements.  
This project is designed to enhance **workplace safety** and provide **activity tracking** through sensor-based data (e.g., accelerometer, gyroscope from ESP32).

## ✨ Features
- 📊 Real-time visualization of motion data (gyroscope & accelerometer).
- 🛰️ LoRa connection status display.
- 🔧 Per-axis calibration for sensor values.
- 📱 Responsive UI with **TailwindCSS**.
- ⚡ Interactive charts powered by **Chart.js**.

## 📂 Project Structure
activity-monitoring-dashboard/
└── activity-monitoring-dashboard# Main dashboard page

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/D4RBOST/activity-monitoring-dashboard.git
   cd activity-monitoring-dashboard
2. Open activity-monitoring-dashboard.html in your browser, or serve it with a simple HTTP server:
3. Connect the dashboard to your ESP32 by entering its IP address in the sidebar.

⚙️ Requirements
1. Modern web browser (Chrome, Edge, Firefox).
2. ESP32 device serving motion data in JSON format.
