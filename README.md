# Smart Parking Assist 🚗

A compact parking-assist system built using **STM32 Nucleo-F103RB**, **HC-SR04 Ultrasonic Sensor**, **SSD1306 OLED**, and an **LED distance indicator**.  
Measures distance in real-time and alerts the user using OLED + LED blinking speed.

---

## Features
- Real-time ultrasonic distance measurement  
- OLED display (SSD1306, I2C)  
- LED alert with distance-based blinking  
- Non-blocking LED logic (no HAL_Delay blocking)  
- Accurate timer input capture for HC-SR04  

**OLED behavior:**  
- **> 40 cm** → shows: `Safe Distance`  
- Else → shows actual distance in cm

---

## Hardware Connections

### Ultrasonic Sensor (HC-SR04)
| HC-SR04 Pin | STM32 Pin | Notes |
|-------------|-----------|-------|
| VCC         | 5V        | Power |
| GND         | GND       | Common ground |
| TRIG        | PA8       | GPIO output |
| ECHO        | PA9       | Through voltage divider |

**Voltage Divider for Echo:**  
ECHO → 20kΩ → PA9 → 10kΩ → GND

---

### OLED Display (SSD1306, I2C – 0x3C)
| OLED Pin | STM32 Pin |
|----------|-----------|
| VCC      | 3.3V      |
| GND      | GND       |
| SCL      | PB8       |
| SDA      | PB9       |

---

### LED Indicator
PA4 → 330Ω → LED → GND

---

## STM32 Pinout Summary
- **PA8** → Ultrasonic TRIG  
- **PA9** → Ultrasonic ECHO (TIM1_CH2, Input Capture)  
- **PA4** → LED Output  
- **PB8 / PB9** → I2C1 SCL/SDA  

---

## Behavior Summary
- OLED displays `Distance: xx.x cm`  
- If distance > 40 cm → displays `Safe Distance`  
- LED blinks faster as the object gets closer  
- Under 5 cm → LED solid ON  

---

## 📸 Hardware Setup
![Hardware Setup](images/Full_Setup.jpg)

---


## 📝 License
This project is licensed under the **MIT License** — feel free to use it in your own projects.

---

## 💬 Author
**Nithin Reddy**  
Adaptive Embedded Systems Developer  
Hyderabad, India  

---