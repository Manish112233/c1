# Emergency Stop System using External Interrupt INT0 (ATmega16)

## 📌 Project Overview
This project implements an **Emergency Stop (E-STOP) System** using the **ATmega16 microcontroller**.  
A motor runs under normal conditions, but when an **emergency stop button** connected to **External Interrupt INT0 (PD2)** is pressed, the system **immediately stops the motor**, turns **ON a warning LED**, and keeps the system in an **emergency state until reset**.

This project demonstrates **interrupt-driven safety-critical control**, which is commonly used in **industrial automation and embedded systems**.

---

## ⚙️ Hardware Components
- ATmega16 Microcontroller
- Push Button (Emergency Stop)
- Motor (represented by LED in simulation)
- Warning LED
- Resistors (330Ω, 10kΩ)
- 5V Power Supply
- Crystal Oscillator (8 MHz)

---

## 🔌 Pin Configuration

| Function | ATmega16 Pin |
|--------|-------------|
| Motor Control | PB0 |
| Warning LED | PB1 |
| Emergency Stop Button | PD2 (INT0) |

---

## 🧠 Working Principle

### Normal Operation
- Motor LED (PB0) is **ON**
- Warning LED (PB1) is **OFF**
- System runs continuously

### Emergency Stop Triggered
- Emergency button pulls **INT0 (PD2) LOW**
- **Interrupt Service Routine (ISR)** executes immediately
- Motor is turned **OFF**
- Warning LED is turned **ON**
- System enters **halted emergency state**

### After Emergency
- System **cannot resume automatically**
- Only a **RESET** can restore normal operation

---

## 🧾 Software Logic
- INT0 is configured for **falling-edge trigger**
- ISR sets a global flag `emergency_stop`
- Main loop checks this flag and blocks normal operation
- Warning LED blinks to indicate emergency condition

---

## 🧪 Simulation & Testing
- Implemented and tested in **Proteus**
- Emergency stop response is **instant**
- Confirms correct usage of **external interrupts**

---

## 🎯 Key Concepts Demonstrated
- External Interrupt INT0
- Interrupt Service Routine (ISR)
- Safety-critical system design
- Real-time motor shutdown
- Embedded C using AVR-GCC

---

## 🏭 Applications
- Industrial emergency stop systems
- Motor protection circuits
- Safety systems in automation
- Embedded control panels

---

## 👨‍💻 Author
**Manish Joshi**  
Embedded Systems | AI & ML Engineer  

---

## 📎 Tools Used
- AVR-GCC
- Proteus ISIS
- ATmega16
