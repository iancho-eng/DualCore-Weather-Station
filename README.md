# 🌡️ DualCore Weather Station

A real-time embedded application built on the **ESP32** using **FreeRTOS**, featuring concurrent task scheduling for live environmental monitoring and visual feedback.

---

## 📖 Overview

DualCore Weather Station demonstrates the fundamentals of real-time operating system design on a microcontroller. Two independent FreeRTOS tasks run concurrently — one drives an LED indicator and the other continuously polls a DHT11 temperature/humidity sensor — with the FreeRTOS scheduler managing execution so neither task blocks the other.

---

## ✨ Features

- **Concurrent multitasking** via FreeRTOS task scheduler
- **Live temperature & humidity** readings from a DHT11 sensor streamed over UART
- **LED blink indicator** running independently at 1 Hz
- **Non-blocking delays** using `vTaskDelay()` for precise periodic execution
- Easily extensible — add more sensors or tasks without restructuring existing code

---

## 🛠️ Hardware Requirements

| Component | Quantity |
|---|---|
| ESP32 Development Board | 1 |
| DHT11 Temperature & Humidity Sensor | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Jumper Wires | Several |
| Breadboard | 1 |

---

## 🔌 Wiring

| Component | ESP32 Pin |
|---|---|
| LED (via 220Ω resistor) | GPIO 2 |
| DHT11 Data Pin | GPIO 4 |
| DHT11 VCC | 3.3V |
| DHT11 GND | GND |

---

## 💻 Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) (1.8+ or 2.x)
- ESP32 Board Package — add this URL under **File > Preferences > Additional Board Manager URLs**:
  ```
  https://dl.espressif.com/dl/package_esp32_index.json
  ```
- **DHT sensor library** by Adafruit (install via Library Manager)
- **Adafruit Unified Sensor** library (dependency of the DHT library)

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/dualcore-weather-station.git
   cd dualcore-weather-station
   ```

2. **Open the sketch** in Arduino IDE (`dualcore_weather_station.ino`)

3. **Select your board** under **Tools > Board > ESP32 Arduino > ESP32 Dev Module**

4. **Select the correct COM port** under **Tools > Port**

5. **Upload** the sketch to your ESP32

6. **Open Serial Monitor** at **115200 baud** to view live sensor output

---

## 📊 Example Serial Output

```
Humidity: 45.00 %   Temperature: 23.50 *C
Humidity: 45.20 %   Temperature: 23.60 *C
Humidity: 44.80 %   Temperature: 23.50 *C
```

---

## 🧠 How It Works

FreeRTOS runs two tasks simultaneously on the ESP32:

```
┌─────────────────────────────────────────────┐
│              FreeRTOS Scheduler             │
├───────────────────┬─────────────────────────┤
│    LEDTask        │   TemperatureTask        │
│  Period: 1000ms   │   Period: 2000ms         │
│  Toggle GPIO 2    │   Read DHT11 → UART      │
└───────────────────┴─────────────────────────┘
```

- **`LEDTask`** — Toggles GPIO 2 HIGH/LOW with 1-second `vTaskDelay()` intervals.
- **`TemperatureTask`** — Reads temperature and humidity from the DHT11 every 2 seconds and prints to Serial. Handles read failures gracefully with a retry delay.

Both tasks are created in `setup()` with equal priority. The FreeRTOS scheduler handles context switching, ensuring neither task starves the other.

---

## 📁 Project Structure

```
dualcore-weather-station/
├── dualcore_weather_station.ino   # Main sketch
├── README.md                      # This file
└── docs/
    └── wiring_diagram.png         # Circuit diagram (optional)
```

---

## 🔭 Future Improvements

- [ ] Add an SSD1306 OLED display to show readings without Serial Monitor
- [ ] Implement a FreeRTOS queue for inter-task communication between sensor and display tasks
- [ ] Connect to Wi-Fi and push readings to an MQTT broker or IoT dashboard
- [ ] Add task priority tuning and watchdog integration
- [ ] Support additional sensors (BMP280 for pressure, etc.)

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## 🙋 Author

**Ian Cho** — [GitHub](https://github.com/iancho-eng)
