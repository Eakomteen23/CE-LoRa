# CE-LoRa: Smart Healthcare Monitoring System

A real-time healthcare monitoring platform designed for elderly care, utilizing **LoRaWAN** technology for long-range connectivity and high reliability.

## 🚀 Key Features
- **Real-time SOS Alert:** Emergency notification system with instant popup and sound alerts.
- **Role-based Access Control:** Specialized dashboards for System Admins, Zone Admins, and Zone Staff.
- **Vitals Monitoring:** Tracks heart rate and GPS location through smart wearables.
- **LoRaWAN Integration:** Seamless data flow from ChirpStack to Backend via HTTP Webhooks/MQTT.

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS, Lucide React (Icons)
- **Backend:** Go (Golang), Fiber Framework
- **Database:** MongoDB
- **Hardware/IoT:** LoRaWAN Gateways, ChirpStack

## 🛠️ Installation & Setup
1. Clone the repository
2. Setup Backend: `cd BackEnd && go run main.go`
3. Setup Frontend: `cd FrontEnd && npm install && npm start`
