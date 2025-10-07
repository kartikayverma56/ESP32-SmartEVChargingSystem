# ⚡ EV Charging Socket (IoT + Blynk + Fingerprint + LCD)

An **IoT-based Smart EV Charging Socket** built using **ESP32**, **Fingerprint Authentication**, **Blynk IoT**, **Keypad**, **ACS712 Current Sensor**, and **16x2 I2C LCD**.  
It allows users to **authenticate**, **control**, and **monitor charging sessions** based on **time**, **energy (kWh)**, or **auto full charge detection** — all displayed locally on the LCD and remotely on the **Blynk mobile app**.

---

## 🚀 Features

✅ **Fingerprint-based user authentication**  
✅ **Multiple charging modes:**  
  - Time-based charging  
  - kWh-based charging  
  - Auto full charge detection  
✅ **Real-time current, power & energy monitoring**  
✅ **Cloud connectivity via Blynk IoT**  
✅ **Live stats dashboard (current, energy, power, time)**  
✅ **4x4 Keypad for local input & control**  
✅ **LCD display for real-time updates and menus**  
✅ **Auto calibration of ACS712 current sensor**  
✅ **Offline functionality if Wi-Fi not available**  

---

## 🧩 Hardware Components

| Component | Description | Pin Configuration |
|------------|-------------|-------------------|
| **ESP32** | Main controller | - |
| **Fingerprint Sensor (R307 / GT-511C3)** | Used for user authentication | RX → 19, TX → 20 |
| **16x2 I2C LCD** | Display for status and menu | SDA → 7, SCL → 6 |
| **ACS712 (30A)** | Current sensing for energy measurement | Analog Pin → 4 |
| **4x4 Keypad** | For input & control | R1–R4 → 33, 34, 26, 48 / C1–C4 → 41, 40, 1, 38 |
| **Relay Module** | Controls charging socket | GPIO 21 |
| **Power Supply** | 5V DC regulated | - |

---

## 🌐 Blynk IoT Setup

1. Create a new **template** in [Blynk IoT](https://blynk.cloud/).  
2. Set the following parameters:
   - **Template ID:** `TMPL3MVwRdQeC`
   - **Template Name:** `EV Charging Socket`
3. Add the following **virtual pins**:
   | Virtual Pin | Function |
   |--------------|-----------|
   | **V1** | Current graph |
   | **V3** | Energy consumed (kWh) |
   | **V4** | Charging Time (minutes) |
   | **V5** | Power (Watts) |
4. Copy your **Auth Token** and update it in the code:
   ```cpp
   char auth[] = "YOUR_BLYNK_AUTH_TOKEN";
