<div align="center">
 
<img src="static/logo.png" alt="Ev2TS logo" width="720" />
<h2>ELECTROBOOM V2 TOLL SYSTEM<br><sub>RFID Open-Road Tolling Proof of Concept</sub></h3>
 
![Course](https://img.shields.io/badge/CPE0035L-Embedded_Systems-0038A8?style=for-the-badge)
![Hardware](https://img.shields.io/badge/ESP32-PN532_RFID-FFB300?style=for-the-badge)
![Gateway](https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge)
 
**Group 6 · FEU Institute of Technology**
 
</div>
 
---
 
A miniature cashless, barrier-free toll system modeled on the northbound expressway segment from Balintawak to Bocaue. ESP32 nodes read RFID stickers, a Python gateway computes fares, and a browser dashboard updates in real time.
 
## How it works
 
```
[ PN532 Readers ]
       | SPI
[ 3x ESP32 Nodes ] <── USB Serial ──> [ Python Gateway ] <──> [ SQLite ]
                                             |
                                       WebSocket (JSON)
                                             |
                                      [ Web Dashboard ]
```
 
A scan sends `@SCAN` to the gateway, which applies the fare logic, updates the database, replies with `@ACTION`, and updates the dashboard.
 
```
IN1            IN2              EX1           EX2            EX3        EX4
Balintawak --> Mindanao Ave --> Valenzuela --> Meycauayan --> Marilao --> Bocaue
KM 12          KM 13.5          KM 15          KM 19          KM 23      KM 27
```
 
## Hardware
 
| Board (original build) | Sketch in `firmware/` | Readers |
| --- | --- | --- |
| ESP32 WROOM 32U | `entrance_node_esp32/` | Balintawak, Mindanao Ave |
| ESP32 DevKit V1 | `exit_node_esp32/` | Valenzuela, Meycauayan |
| ESP32 DevKit V1 | `exit_node2_esp32/` | Marilao, Bocaue |
 
Any ESP32 board can be used.
 
> [!IMPORTANT]
> Set every PN532 to **SPI mode (I1=0, I2=1)** and power it from an external **5V** supply with a shared ground.
 
### Wiring
 
The same pins are used on all three boards.
 
| Signal | Reader 1 | Reader 2 |
| --- | --- | --- |
| SCK | GPIO 18 | GPIO 14 |
| MISO | GPIO 19 | GPIO 27 |
| MOSI | GPIO 23 | GPIO 26 |
| CS / SS | GPIO 5 | GPIO 25 |
| RST | GPIO 4 | GPIO 33 |
 
On Exit Node 2, readers 1 and 2 are labeled Lanes 3 and 4 in the firmware. Sharing SCK, MISO, and MOSI between readers also works, but we kept them separate for simpler wiring.
 
## Setup
 
1. In the Arduino IDE, add `https://dl.espressif.com/dl/package_esp32_index.json` as a board manager URL, then install the `esp32` package and the `Adafruit PN532` library.
2. Flash each board with its sketch. In Serial Monitor (**115200 baud**), confirm two `[OK] PN532 ... found` lines, then **close Serial Monitor** to free the COM port.
3. Install the Python dependencies:
 
   ```bash
   pip install fastapi uvicorn pyserial websockets
   ```
 
4. Find your COM ports, unplugging one board at a time to identify each:
 
   ```bash
   python server.py --list-ports
   ```
 
5. Run the gateway with your port numbers:
 
   ```bash
   python server.py --entry-port COM8 --exit-port COM9 --exit2-port COM10
   ```
 
6. Open `http://localhost:8000/`. The status should show **ONLINE** with green sensor dots.
 
## Fare matrix
 
| Entry \ Exit | Valenzuela | Meycauayan | Marilao | Bocaue |
| --- | --- | --- | --- | --- |
| **Balintawak** | ₱50.50 | ₱64.50 | ₱78.50 | ₱92.50 |
| **Mindanao Ave** | ₱45.25 | ₱59.25 | ₱73.25 | ₱87.25 |
 
To change fares, edit `FARE_MATRIX` in `engine.py`.
 
## Project structure
 
| File | Purpose |
| --- | --- |
| `server.py` | FastAPI server, WebSocket, and serial queue handling |
| `engine.py` | Fare matrix, scan logic, and balance recharge |
| `database.py` | SQLite accounts and transaction history (`tollway.db`) |
| `protocol.py` | Parses and formats serial packets |
| `serial_bridge.py` | USB serial reader, also runs standalone for debugging |
| `static/index.html` | Live dashboard: announcements, event log, lane status, accounts |
| `firmware/` | Arduino sketches for the three ESP32 nodes |
 
## Message formats
 
| Direction | Format |
| --- | --- |
| ESP32 to gateway | `@SCAN,<GATE_TYPE>,<LANE_ID>,<HEX_UID>` |
| Gateway to ESP32 | `@ACTION,<LANE_ID>,<STATUS>,<REASON>` |
| Dashboard to gateway | `RECHARGE,<vehicle_number>,<delta>` |
 
## Team
 
| Members | Main contribution |
| --- | --- |
| Banquil, Layco, Melo | Miniature model |
| Lista, Mendoza | Technical aspect |
 
