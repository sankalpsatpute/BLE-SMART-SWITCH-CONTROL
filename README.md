# 🔌 Offline Bluetooth Smart Switch – 3 Switch Prototype
![Offline Bluetooth Smart Switch](cover.png)

A **low-cost, offline Bluetooth-based smart modular switch prototype** that allows users to control **three electrical loads locally** using a smartphone, without relying on **Wi-Fi or cloud services**.

This project is designed as a **prototype-first approach**, with a clear roadmap toward becoming a **commercial smart switch product**.

---

## 📌 Project Overview

Most smart switches available today depend on Wi-Fi and cloud servers, which increases cost, latency, and privacy concerns.  
This project demonstrates an **offline-first smart switch** using **Bluetooth Low Energy (BLE)** for reliable local control.

### Key Highlights
- ✅ Works completely **offline**
- ✅ No Wi-Fi, no cloud, no internet
- ✅ Low-cost hardware design
- ✅ Manual switch fallback
- ✅ Modular and scalable (2 / 3 / 4 switch variants)

---

## 🎯 Aim

To design and implement a **low-cost, offline Bluetooth-based 3-switch smart modular switch prototype** for local appliance control.

---

## ❗ Problem Statement

Users lack an affordable, secure, and offline solution to control multiple household electrical switches locally without relying on Wi-Fi or cloud services.

---

## ⚙️ System Architecture

Mobile App → Bluetooth BLE → Microcontroller → Relay Driver → Electrical Load

- Mobile app sends ON/OFF commands
- Bluetooth communicates locally with the controller
- Relays switch AC loads safely
- Manual push buttons work even without Bluetooth

---

## 🧩 Hardware Components

| Component | Description |
|--------|------------|
| ESP32 | BLE-enabled microcontroller |
| 5V Relay Module (3-Channel) | AC load control |
| AC-DC SMPS (HLK-PM01 or equivalent) | 230V AC → 5V DC (isolated) |
| Optocoupler (PC817) | Electrical isolation |
| Transistor (BC547 / 2N2222) | Relay driver |
| Flyback Diode (1N4007) | Relay protection |
| Push Buttons | Manual fallback control |
| PCB | Compact and reliable mounting |

---

## 🔌 Circuit Design

The circuit is divided into four sections:

1. **Power Supply** – Isolated AC to DC conversion  
2. **Control Unit** – BLE-enabled microcontroller  
3. **Driver & Isolation** – Optocouplers and transistors  
4. **Load Switching** – Relay-based AC control  

> ⚠️ **Note:**  
> For simulation (Tinkercad), Arduino UNO and LEDs are used due to software limitations.

---

## 🧠 Working Principle

1. System powers ON and initializes Bluetooth
2. User connects via mobile application
3. User toggles any of the three switches
4. Microcontroller activates the corresponding relay
5. Electrical load turns ON/OFF
6. Manual push buttons can override Bluetooth control

---

## 🧪 Validation Stages

### EVT – Engineering Validation Test
- Relay switching reliability
- Bluetooth range testing
- Power stability
- Manual control verification

### DVT – Design Validation Test
- PCB layout optimization
- Electrical safety
- Thermal testing
- Scalability checks

---

## ✅ Advantages

- Offline operation
- Faster response time
- Improved privacy
- Low cost
- Simple installation
- Scalable modular design

---

## ⚠️ Limitations

- No remote internet access
- Fan speed / dimming control not included

---

## 🔮 Future Enhancements

- Fan speed control
- 2-switch and 4-switch variants
- Optional Wi-Fi version
- Energy monitoring
- Mobile app UI improvements

---
## 🤝 Contribution

Contributions, suggestions, and improvements are welcome.  
Feel free to open an issue or submit a pull request.

---

## 📜 License

This project is open-source and intended for **educational and prototype purposes**.

---

## 🙌 Author

**Sankalp Satpute**  
Electronics & Telecommunication Engineering  
Interested in IoT, Embedded Systems, and Product Design

---


⭐ If you found this project useful, don’t forget to **star the repository**!
