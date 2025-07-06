📘 Smart Farming System – Project Overview
👨‍🌾 Problem Statement:
Farmers need real-time data to optimize watering and reduce resource usage. Our smart farming system reads soil moisture, temperature, and humidity, and sends the data to an MQTT dashboard.

🧱 Components Used:

ESP32 microcontroller

DHT11 (Temperature + Humidity)

Soil Moisture Sensor

5V Relay Module (for water pump)

MQTT Broker (Mosquitto)

Node-RED Dashboard

📡 Communication:

Sensor readings sent via MQTT (smartfarm/data)

Node-RED displays data and triggers pump when soil is dry

MQTT message structure:

json
Copy
Edit
{
  "temp": 27,
  "humidity": 65,
  "moisture": 380,
  "alert": "Dry"
}
⚙️ Architecture:

text
Copy
Edit
[ DHT11 + Soil Sensor ]
         ↓
       [ESP32]
         ↓
     [WiFi + MQTT]
         ↓
     [Node-RED UI] <--> [User]
🧪 Testing Done:

MQTT tested using MQTT Explorer

Relay triggers when soil is dry

Serial monitor logs sensor values

🔁 Recent Changes:

Added soil alert logic

Updated MQTT topics

Improved relay control

