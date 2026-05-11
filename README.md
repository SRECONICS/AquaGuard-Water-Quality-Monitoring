# AquaGuard – Smart Water Quality Monitoring System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-Web%20Server-black?style=for-the-badge&logo=flask)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Embedded%20System-red?style=for-the-badge&logo=raspberrypi)
![SQLite](https://img.shields.io/badge/SQLite-Database-blue?style=for-the-badge&logo=sqlite)
![IoT](https://img.shields.io/badge/IoT-Smart%20Monitoring-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

# 🚰 AquaGuard – Water Quality Monitoring System

### IoT-Based Real-Time Water Quality Monitoring Using Raspberry Pi

</div>

# 📌 Overview

AquaGuard is an IoT-based smart water quality monitoring system designed to continuously monitor important water parameters in real time using Raspberry Pi 4 and multiple sensors.

The system measures:

- 🌊 Turbidity
- 🧪 Total Dissolved Solids (TDS)
- 🌡 Temperature

Collected data is processed by Raspberry Pi, stored in an SQLite database, and displayed through a Flask-based web dashboard with real-time alerts for unsafe water conditions.

# 🎯 Problem Statement

Traditional water testing systems have several limitations:

- ❌ Manual sample collection
- ❌ Delayed testing process
- ❌ No real-time monitoring
- ❌ Expensive commercial systems
- ❌ Lack of continuous observation

Poor water quality can cause:

- Health risks
- Water contamination
- Environmental damage
- Industrial losses

# 💡 Proposed Solution

AquaGuard provides:

✅ Real-time monitoring  
✅ Embedded edge processing  
✅ Historical data storage  
✅ Web dashboard visualization  
✅ Alert generation system  
✅ Low-cost implementation  

The system continuously monitors water quality without requiring manual testing methods.

# 🏗 System Architecture

## Hardware Architecture

![Hardware Architecture](hardware/hardware_architecture.png)

## Block Diagram

![Block Diagram](hardware/block_diagram.png)

## Data Flow Diagram

![Data Flow Diagram](hardware/data_flow_diagram.png)

# ⚙ Hardware Components

| Component | Purpose |
|---|---|
| Raspberry Pi 4 | Main processing unit |
| ADS1115 ADC | Analog-to-digital conversion |
| Turbidity Sensor | Measures water clarity |
| TDS Sensor | Measures dissolved solids |
| DS18B20 Sensor | Measures temperature |
| Buzzer | Audible alert system |
| LEDs | Visual warning indicators |
| Power Supply | System power |

# 🖥 Software Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Flask | Web server |
| SQLite | Database management |
| HTML/CSS | Dashboard frontend |
| Chart.js | Data visualization |

# 🔄 Working Principle

1. Sensors continuously collect water quality data.
2. ADS1115 converts analog sensor outputs into digital values.
3. Raspberry Pi reads all sensor data using I2C and 1-Wire communication protocols.
4. Raw sensor values are converted into:
   - NTU
   - mg/L
   - °C
5. Data is stored in SQLite database with timestamps.
6. Flask server displays data on the web dashboard.
7. Alerts are generated when values exceed safe thresholds.

# 📊 Safe Threshold Values

| Parameter | Safe Range |
|---|---|
| Turbidity | < 5 NTU |
| TDS | < 500 mg/L |
| Temperature | 10°C – 30°C |

# 🌐 Features

## ✅ Real-Time Monitoring
Continuously monitors water quality parameters every few seconds.

## ✅ Web Dashboard
Access live data from any device connected to the local network.

## ✅ Historical Data Logging
Stores sensor readings for trend analysis.

## ✅ Alert Mechanism
Triggers buzzer and LEDs during unsafe conditions.

## ✅ Embedded IoT Architecture
Fully integrated Raspberry Pi based monitoring system.

## ✅ Low-Cost Solution
Affordable alternative to industrial monitoring systems.

# 🧠 Technical Highlights

- Raspberry Pi based embedded system
- I2C communication using ADS1115
- 1-Wire temperature sensing
- Flask-based local web server
- SQLite embedded database
- Real-time sensor acquisition
- Edge computing architecture
- Scalable modular design

# 🔌 GPIO Connections

| Component | Raspberry Pi Pin |
|---|---|
| ADS1115 SDA | GPIO2 |
| ADS1115 SCL | GPIO3 |
| DS18B20 Data | GPIO4 |
| Buzzer | GPIO17 |
| LEDs | GPIO18 / GPIO27 / GPIO22 |

# 📂 Project Structure

```bash
AquaGuard-Water-Quality-Monitoring/
│
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── hardware/
│   ├── block_diagram.png
│   ├── data_flow_diagram.png
│   └── hardware_architecture.png
│
├── software/
│   ├── app.py
│   ├── sensor_reader.py
│   ├── database.py
│   ├── alerts.py
│   └── config.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── chart.js
│
├── database/
│   └── water_quality.db
│
├── images/
│   ├── dashboard.png
│   ├── prototype.jpg
│   └── sensors.jpg
│
├── docs/
│   ├── report.pdf
│   └── presentation.pptx
│
└── demo/
    └── demo_video.mp4
```


# 🚀 Installation

## Navigate to Project Folder

```bash
cd AquaGuard-Water-Quality-Monitoring
```


## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Application

```bash
python app.py
```

---

# 📋 Requirements

```txt
flask
sqlite3
adafruit-circuitpython-ads1x15
RPi.GPIO
w1thermsensor
```

# 📈 Dashboard Features

The dashboard provides:

- 📊 Real-time sensor graphs
- 📅 Historical trend analysis
- ⚠ Warning notifications
- 🌐 Multi-device monitoring
- 📡 Live updates

# 📸 Project Images

## Prototype Setup

![Prototype](images/prototype.jpg)


## Dashboard Preview

![Dashboard](images/dashboard.png)

# 🔬 Applications

- Household water monitoring
- Smart city infrastructure
- Industrial wastewater monitoring
- Aquaculture systems
- Environmental research
- Educational laboratories

# ⚠ Limitations

- Requires regular sensor calibration
- Local network monitoring only
- Depends on stable power supply
- Limited to 3 sensing parameters

# 🔮 Future Enhancements

- ☁ Cloud integration
- 📱 Mobile application
- 🤖 AI-based prediction system
- 🧪 pH sensor integration
- 🌍 Remote monitoring
- ☀ Solar-powered operation

# 📊 Results

✅ Successful real-time monitoring  
✅ Reliable alert mechanism  
✅ Stable continuous operation  
✅ Fast response time  
✅ Accurate sensor acquisition  

# 🏆 Advantages

- Cost-effective solution
- Easy deployment
- Real-time monitoring
- Scalable architecture
- Reduced manual testing
- User-friendly dashboard

# 👨‍💻 Team

| Name | Role |
|---|---|
| Pughazenthi M | Development |
| Sanjay K | Hardware Integration |
| Saravanan C | Software Development |
| Sivasubramani R | System Testing |

# 🎓 Academic Information

- **Institution:** Nehru Institute of Engineering and Technology, Coimbatore
- **Department:** Electronics and Communication Engineering
- **Guide:** Mrs. Deepa S.M (Assistant Professor)
- **Year:** 2026

# ⭐ Support

If you found this project useful:

⭐ Star this repository  
🍴 Fork the repository  
📢 Share with others  

# 📬 Contact

🔗 https://www.linkedin.com/in/shreeraj-s-760167241/

<div align="center">

# 🚰 AquaGuard – Smart Water Monitoring for a Safer Future

</div>
