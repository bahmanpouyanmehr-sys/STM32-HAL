# STM32 HAL Example Projects – Controllerstech

Welcome to the **STM32-HAL repository**!  
This repository contains hands-on **STM32 example projects**, covering HAL drivers, peripherals, FreeRTOS, Ethernet, IoT, Modbus TCP, and more.  
All projects are designed for beginners and professionals to learn embedded development efficiently.

Most STM32 examples are tested on **F1, F4, H7 series** boards.

---

## Tutorials and Example Projects

### 1️⃣ UART Series
- Blocking Transmit  
- Interrupt Transmit/Receive  
- DMA Transmit/Receive  
- Idle Line Detection  
- Single Wire Communication  
- 1-Wire Protocol  
- LIN Protocol (Parts 1–3)  

### 2️⃣ ADC Series
- Single Channel Polling  
- Single Channel Interrupt/DMA  
- Multi-Channel DMA (Normal & Circular)  
- Multi-Channel without DMA  
- ADC Conversion Time  
- External Trigger & Injected Conversion  

### 3️⃣ Timer Series
- PWM Generation  
- Measure PWM Input  
- Encoder Mode  
- Timer Sync / Slave / Reset  
- 48-bit Counter  

### 4️⃣ FreeRTOS Series
- Task Creation & Priorities  
- Semaphores (Binary/Counting)  
- Queues  
- Mutex  
- Software Timers  

### 5️⃣ Ethernet & Networking
- W5500 TCP Server, DHCP, Static IP  
- STM32 LWIP Projects (HTTP Server, TCP/UDP)  
- Modbus TCP Examples  

### 6️⃣ IoT & ESP Series
- ESP8266 WiFi Projects with STM32 
- ESP8266 MQTT & IoT Projects  

### 7️⃣ STM32 Displays
- STM32 LVGL Series 
- TouchGFX Series  
- SPI and I2C Displays

### 8️⃣ STM32 Memories and Storage
- SPI and QSPI FLash Tutorials
- STM32 FLash Programming Series  
- SD Card Interfacing

---

## 🛠 Development Environment
- **STM32:** STM32CubeIDE, HAL Drivers (CubeMX generated)  
- **Boards Tested:** STM32 F1, F4, H7 
- **Project Structure:** Each folder contains a complete project with README and optional diagrams  

---

## 📁 Repository Structure

The repository is organized around the examples and learning areas currently present at the top level:

```text
STM32-HAL/
├── BME280/
├── EEPROM_STM32/
├── F103_RegisterBased/
├── FLASH_PROGRAM/
├── LCD1602_I2C_NOHAL/
├── LVGL/
├── QSPI/
├── TOUCH GFX/
├── UART CIRCULAR BUFFER/
├── custom-bootloader/
├── docs/
├── ethernet-lwip/
├── freertos-cmsis/
├── low-power-modes/
├── modbus/
├── modbus-tcp/
├── original-work/
├── uart/
├── usb/
├── PORTFOLIO.md
└── README.md
```

This is a top-level index, not a guarantee that every folder is a complete or hardware-validated project. Check the README and project files inside each directory for its actual scope, target MCU, build requirements, and test status. New entries should be added here when new top-level projects are introduced.

---

## 📘 Full Tutorials

Step-by-step guides and detailed explanations are available at **Controllerstech**:

[STM32 Tutorials](https://controllerstech.com/stm32-hal/)

---

## 📄 License

All examples are provided for **educational purposes**.  
You are free to use and adapt them for learning or personal projects.
