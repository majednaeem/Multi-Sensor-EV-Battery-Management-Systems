<h1 align="center">🔋 Multi-Sensor EV Battery Protection System</h1>

<p align="center">
  <b>ESP32-based battery monitor that watches voltage, current, temperature and gas, classifies the battery as Normal / Warning / Fault, cuts the load automatically, and logs a labelled dataset for TinyML.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino_C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Sheets_logging-34A853?style=for-the-badge&logo=googlesheets&logoColor=white"/>
  <img src="https://img.shields.io/badge/TinyML_ready_dataset-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
</p>

<p align="center">
  <img src="Images/20260721_161755.jpg" width="480" alt="Working prototype"/>
</p>

---

## 📌 Why this project

Lithium-ion cells in EVs, e-bikes and robots can fail dangerously: overheating, thermal runaway and gas
venting often start **before** anything looks wrong. This project is a low-cost early-warning and protection
system. It combines **four different sensors** so that one bad reading is not the only line of defence, and it
records every reading with a label so the same data can later train a **TinyML** fault-prediction model.

## ✨ Features

- **4-sensor monitoring:** pack voltage, charge/discharge current, cell temperature and gas / smoke
- **3-level safety state:** `0 = Normal`, `1 = Warning (pre-fault)`, `2 = Fault`
- **Automatic protection:** a relay disconnects the load the moment a Fault is detected
- **Cloud logging:** every reading is sent over Wi-Fi to Google Sheets (Apps Script web app)
- **Labelled dataset:** 5,186 samples with engineered features (dV/dt, dT/dt, power), ready for ML
- **Non-blocking loop:** sensors are sampled on a fixed 2-second interval with `millis()`

## 🧠 How it works

```mermaid
flowchart LR
    B[18650 Li-ion cell] --> V[Voltage divider<br/>GPIO 35]
    B --> I[INA219<br/>current, I2C]
    B --> T[DS18B20<br/>temperature, GPIO 4]
    B --> G[MQ-2<br/>gas, GPIO 34]
    V & I & T & G --> E[ESP32]
    E -->|label = 2| R[Relay GPIO 18<br/>cut load]
    E -->|Wi-Fi HTTPS| S[Google Sheets<br/>dataset]
    S --> M[TinyML model<br/>training]
```

Every 2 seconds the ESP32:

1. Reads current from the **INA219**, temperature from the **DS18B20**, and the **MQ-2** gas level.
2. Averages 20 ADC samples of the voltage divider and converts them to pack voltage.
3. Decides the safety label:

   | Label | State | Rule |
   |:---:|---|---|
   | 0 | ✅ Normal | temperature ≤ 40 °C and gas ≤ 200 |
   | 1 | ⚠️ Warning | temperature > 40 °C **or** gas > 200 |
   | 2 | ⛔ Fault | temperature > 55 °C **or** gas > 350 → **relay opens** |

4. Drives the relay, prints a CSV line on Serial, and sends the reading to Google Sheets.

The overall system design (including planned rate-of-change checks) is shown in the flow chart:

<p align="center"><img src="Flow%20Chart/ev.png" width="520" alt="Flow chart"/></p>

## 🛠 Hardware

| Component | Role | ESP32 pin |
|---|---|---|
| ESP32 DevKit | Main controller, Wi-Fi | |
| INA219 | Current (and bus voltage) sensor | I2C (SDA 21, SCL 22) |
| DS18B20 | Cell temperature | GPIO 4 (OneWire) |
| MQ-2 | Gas / smoke detection | GPIO 34 (ADC) |
| Voltage sensor (divider) | Pack voltage | GPIO 35 (ADC) |
| 2-channel relay | Load disconnect | GPIO 18 |
| TP4056 | Li-ion charging | |
| XL6009 | Boost converter | |
| 18650 Li-ion cell | Battery under test | |

### Circuit

<p align="center"><img src="Circuit%20Diagram/Circuit%20Diagram.PNG" width="640" alt="Circuit diagram"/></p>

The full schematic is in [`Schematic Diagram/Schematic_battery-protection-system.pdf`](Schematic%20Diagram/Schematic_battery-protection-system.pdf).

## 📊 Dataset

[`Data/msev_dataset.csv`](Data/msev_dataset.csv) holds **5,186 labelled readings**, nearly balanced across the three classes
(1,700 Normal · 1,700 Warning · 1,786 Fault), captured during charge and discharge tests.

| Column | Meaning |
|---|---|
| `Time` | Seconds since start |
| `Voltage` | Pack voltage (V), range 2.80 – 4.19 |
| `Current` | Current (mA), negative = discharge |
| `Temperature` | Cell temperature (°C), range 28.9 – 90 |
| `Gas` | MQ-2 raw reading |
| `Label` | 0 Normal · 1 Warning · 2 Fault |
| `dV_dt`, `dT_dt` | Change in voltage and temperature per step |
| `Power` | Voltage × current (mW) |

`dV_dt`, `dT_dt` and `Power` are engineered features added to the logged data. They help a model spot a
fault early, from how fast temperature is rising, not only from its value.

## 🚀 Getting started

1. Install the **ESP32 board package** in Arduino IDE.
2. Install libraries: `Adafruit INA219`, `OneWire`, `DallasTemperature`.
3. Open [`Code/multisensorev.ino`](Code/multisensorev.ino) and set your Wi-Fi name, password and Google Apps Script URL.
4. Select **ESP32 Dev Module** and upload. Open Serial Monitor at **115200** baud.

## 📁 Repository structure

```
Code/                 ESP32 firmware (multisensorev.ino)
Data/                 Labelled dataset (CSV)
Circuit Diagram/      Wiring diagram
Schematic Diagram/    Full schematic (PDF)
Flow Chart/           System logic flow chart
Images/               Prototype photos
```

## 🔭 Next steps

- Train and deploy a TinyML classifier on the ESP32 using the dataset
- Add state-of-charge (SoC) estimation and cell balancing for multi-cell packs
- Local display and buzzer alerts

## 🎯 Applications

EV and e-bike battery packs · Robotics power systems · Battery energy storage · Battery safety research

---

<p align="center">Made by <a href="https://github.com/majednaeem">Majedul Islam Naeem</a></p>
