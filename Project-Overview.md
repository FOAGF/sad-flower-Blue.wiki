## Project Description
The project will be an indoor air-quality mechanical plant avator. The flower will be controlled mechanically through rotor. When there is good air quality, the flower will have a healthy colour with petals open. When there is insufficient air quality, the flower will have wilting colour and the petals will be closed.
## Design Diagrams
### Block Diagram Design

![CSSE4011_blockdiagram](https://github.com/FOAGF/sad-flower-Blue/assets/51187410/bf02b3b4-cc36-4c5c-8c6b-5f59859f6e19)

### Top Level Flowchart

![CSSE4011_flowcart drawio (1)](https://github.com/FOAGF/sad-flower-Blue/assets/51187410/2141104c-408d-47a7-9a86-4846f685c202)

## Sensor Integration
A Thingy52 will be used in this project to get air quality. The Thingy52 has a CCS811 sensor that is capable of reading the air quality, the sensor can read the current CO2 level as well as TVOC (Total Volatile Organic Compounds). The air quality data will be collected in the control system from thingy52.

## Key Performance Indicators
1. Air quality output:
Getting air quality from the thingy 52.
2. BLT communication between devices:
Getting the Bluetooth communication between thingy52 and the argon board.
3. I2C communication between devices:
Getting the I2C communication between the argon board and the Adafruit Board.
4. Rotor mechanic:
Getting the Adafruit board to move the rotor.
5. Dashboard recording:
Getting the data from the thingy52 to a dashboard, which can also be used to control the whole system.

## Algorithms Schemes Used
