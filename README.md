# 🗑️ Smart Garbage Bin Monitoring System (IoT)

A **Smart Garbage Bin Monitoring System** using IoT technology to monitor garbage levels in real-time and automate waste collection.  
The system integrates ultrasonic sensors, PIR sensors, servo motors, and cloud connectivity to optimize urban waste management, reduce overflow, and ensure hygienic, touchless operation.

---

## 🚀 Features
- 📡 **Real-Time Monitoring** – Ultrasonic sensor measures bin fill levels
- 🔔 **Smart Alerts** – Sends notifications when bins reach a set threshold
- 🤖 **Automatic Lid** – PIR sensor + Servo motor enables touch-free waste disposal
- 📊 **Cloud Dashboard** – Remote monitoring via Galio IoT + Firebase
- 💾 **Local Display** – LCD shows bin status to users
- ⚡ **Customizable** – Potentiometer allows adjustable fill-level threshold

---

## 🛠️ Tech Stack

**Hardware Components:**
- ESP32 Microcontroller  
- Ultrasonic Sensor (HC-SR04)  
- PIR Sensor (Motion detection)  
- Servo Motor (automatic lid)  
- LCD Display (bin status)  
- Potentiometer (threshold control)  

**Software Tools:**
- Arduino IDE (programming)  
- Galio IoT Platform (real-time IoT data)  
- Firebase (cloud storage)  
- Web/Mobile App (monitoring dashboard)  

---

## 📂 Project Structure
Smart-Garbage-Bin/
│-- hardware/ # Arduino/ESP32 code
│ └── garbage_bin.ino
│-- backend/ # Server / API code
│-- frontend/ # Web/Mobile dashboard
│-- database/ # SQL / Firebase schema
│-- assets/ # Screenshots & diagrams
└-- README.md # Documentation

yaml
Copy
Edit

---

## ⚙️ System Workflow
1. **Ultrasonic sensor** measures garbage bin fill levels.  
2. Data is sent to **ESP32** and transmitted to the **Galio IoT platform**.  
3. When threshold is reached, **alerts are triggered** for waste collection teams.  
4. **PIR sensor** detects human presence → **servo motor** opens lid automatically.  
5. **LCD display** shows bin status in real-time.  
6. Waste management teams can monitor data via **web/mobile dashboard**.

---

## 📸 System Architecture & Flow
(Add images in `assets/` folder and link them here)

```markdown
### Architecture
![System Architecture](assets/architecture.png)

### Flow Diagram
![Flow Diagram](assets/flow-diagram.png)

### Dashboard
![Dashboard Screenshot](assets/dashboard.png)
