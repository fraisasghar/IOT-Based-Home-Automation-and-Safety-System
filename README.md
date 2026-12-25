
<!--------|---------|---------|------------------- Main Banner  ---------------------------------------------------------->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&height=210&color=0:06B6D4,50:3B82F6,100:8B5CF6&text=IoT%20Home%20Automation&fontSize=52&desc=ESP32%20|%20Gas%20Detection%20|%20Smart%20Lock%20|%20Water%20Management&descSize=18&fontColor=FFFFFF&stroke=000000&strokeWidth=0&stroke=00000000&descAlignY=70" />
</div>

<h2 align="center" style="color: #DC143C; font-size: 34px;">IoT-Based Home Automation and Safety System</h2>

<div align="center">
  <img src="https://img.shields.io/badge/Subject-Embedded%20Systems-DC143C?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Microcontroller-ESP32-4A148C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/Simulation-Proteus-8B5CF6?style=for-the-badge" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Smart%20Access-Servo%20Motor-8B5CF6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Gas%20Sensor-MQ%20Series-DC143C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Water%20Level-HC--SR04-008080?style=for-the-badge" />
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:06B6D4,100:8B5CF6&height=2">

## Introduction

This project presents an **IoT-based smart home automation system** built around the **ESP32 microcontroller**, integrating three essential modules into a single unified platform. The system features a **mobile-controlled automatic door lock** using servo motor actuation, a **real-time gas leakage detection system** with dual alerts (local buzzer + remote Wi-Fi notification), and an **automated water management system** utilizing ultrasonic sensing for tank level monitoring. The development followed a rigorous engineering workflow, from breadboard prototyping and Proteus simulation to final PCB implementation on Vero board demonstrating a scalable, cost-effective solution for modern smart home applications.


<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/3e4de11d-a3ee-4842-a86d-0f2f57233a60" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/4599d96b-b411-4234-b0cd-ab1186efbccf" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/1543e93d-fd69-498b-89ff-59e9705d6f00" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/78a9b75a-5eaf-4e47-b7da-76cf5dd225ad" />

<img width="1025" height="1182" alt="image" src="https://github.com/user-attachments/assets/10481ddb-eef1-433b-b196-4feb5e0da6c8" />

<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/8dfa46d9-e61e-4ff1-9e1e-f9cda38dfa9f" />
<img width="1033" height="1404" alt="image" src="https://github.com/user-attachments/assets/8abdbeef-e1e6-460b-a5ac-ccd5ee9d983f" />

<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/d0d47b0c-42a2-4ec3-9e67-e3da01fbad86" />
<img width="1042" height="1416" alt="image" src="https://github.com/user-attachments/assets/a9f9e826-b63d-4016-bc61-e11519cfe121" />

<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/b442329f-be65-4aa7-bdc0-d52e3fa397ff" />



<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/00e3e01c-93fd-4516-91a6-b659b639aab4" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/a269a591-943c-4aae-8b9f-243232c16ecf" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/9d428b3f-3666-4b1a-8f4d-17dd0691b60e" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/3abb5fe7-7bdf-4502-8475-4718b5b7a20c" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/baa00a6c-a76a-4245-8c4a-afcce4df5a45" />




<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/fd460904-dbcd-49da-a9ac-ae9e76b12191" />
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/bfc17bfb-0060-4108-89c9-c21100ecab97" />





## Quick Start

### Hardware

1. Clone the project and open `Project Code/5. IDE Code.cpp` in the Arduino IDE.
2. Install the **Servo** library in **Sketch > Include Library > Manage Libraries** if it is not already installed.
3. Connect the components according to `Project Documents/3. Circuit Schemetic of Proteus.pdf`:
   - Servo motor on pin `6`
   - Door button on pin `7`
   - Buzzer on pin `2`
   - LED on pin `13`
   - DC water pump on pin `8`
   - Ultrasonic sensor trigger/echo on pins `12/11`
   - Gas-sensor/potentiometer signal on analog pin `A1`
4. Select the appropriate Arduino board and COM port, compile the sketch, and upload it.
5. Open the Serial Monitor at `9600` baud. Adjust the gas sensor or potentiometer to test the alarm, press the door button to toggle the lock, and observe pump and water-level behavior.

### Proteus Simulation

1. Open `Proteus File/0. Simulation.pdsprj`.
2. If required, add the component libraries from `Libraries/` and component data from `IDX Files/`.
3. Load `HEX Files/Arduino HEX file/sketch_apr30a.ino.hex` into the Arduino UNO in the simulation.
4. Run the simulation and use the on-screen components to test the door lock, gas alarm, and water-pump controls.

```bash
git clone https://github.com/fraisasghar/IOT-Based-Home-Automation-and-Safety-System.git
cd IOT-Based-Home-Automation-and-Safety-System
```

<div align="center">

🌟 **Automate Your Home with Smart Precision** 🌟

If this project helped you understand IoT-based home automation, give it a ⭐ **Star** on GitHub!

**Built with ❤️ for the Embedded Systems Community**  
               **Happy Building!** 🚀

</div>
