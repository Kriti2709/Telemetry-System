📡 Data Telemetry Project
This project implements a real-time **Data Telemetry System** using the **MQTT protocol** for efficient message exchange and **ReactJS** for frontend visualization. It's designed to simulate and display sensor data in a connected IoT environment.

🔧 Features
* MQTT-based publisher-subscriber model
* Real-time data transmission using `publisher.py` and `consumer.py`
* Configurable MQTT broker (`config.py`)
* Web interface for live data visualization (`App.jsx`)
* Responsive and interactive frontend built with React
* Modular architecture for easy integration with real sensor data

📁 Project Structure
📦 MQTT_27-06work
├── publisher.py         # MQTT publisher script
├── consumer.py          # MQTT subscriber/consumer script
├── config.py            # Broker configuration
├── index.html           # HTML wrapper
├── App.jsx              # React app for data display
├── styles.css           # Styling for frontend
├── package.json         # Node.js dependencies


🚀 Getting Started
1. **Backend**
   ```bash
   pip install paho-mqtt
   python publisher.py
   python consumer.py
   ```
2. **Frontend**
   ```bash
   npm install
   npm start
   ```

📌 Requirements
* Python 3.x
* Node.js & npm
* MQTT Broker (e.g., Mosquitto or public broker)
