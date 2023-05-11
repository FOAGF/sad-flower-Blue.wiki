## Project Description
This project introduces an indoor air-quality mechanical plant avatar. The avatar features a flower controlled by a rotor mechanism. The flower's appearance changes based on the air quality in the environment.

When the air quality is good, the flower displays a healthy color with open petals. However, when the air quality is poor, the flower wilts and its petals close.

The goal of this project is to provide a straightforward and visual way to assess indoor air quality. By observing the flower's condition, users can easily determine whether the air quality needs attention and improvement.

Through this simple yet effective mechanism, our indoor air-quality mechanical plant avatar offers a practical solution for monitoring and maintaining a healthy indoor environment.

## Design Diagrams
### Block Diagram Design

![CSSE4011_blockdiagram](https://github.com/FOAGF/sad-flower-Blue/assets/51187410/bf02b3b4-cc36-4c5c-8c6b-5f59859f6e19)

### Top Level Flowchart

![CSSE4011_flowcart drawio (1)](https://github.com/FOAGF/sad-flower-Blue/assets/51187410/2141104c-408d-47a7-9a86-4846f685c202)

## Sensor Integration
A Thingy52 will be used in this project to get air quality. The Thingy52 has a CCS811 sensor that is capable of reading the air quality, the sensor can read the current CO2 level as well as TVOC (Total Volatile Organic Compounds). The air quality data will be collected in the control system from thingy52.

## Key Performance Indicators
1. Air quality output:
* Average air quality readings per minute.
* Number of instances where air quality exceeds specified thresholds.
* Time taken to retrieve air quality data from Thingy52.
2. BLT communication between devices:
* Latency of Bluetooth communication between the devices.
* Number of communication errors or failures.
3. I2C communication between devices:
* Average transfer speed of data over I2C.
* Occurrence of communication errors or failures.
4. Rotor mechanic:
* Response time of the Adafruit board to control commands.
* Accuracy of the rotor movement (e.g., alignment with desired position).
Getting the Adafruit board to move the rotor.
5. Dashboard recording:
* Number of control actions performed successfully via the dashboard.
* Data synchronization rate between Thingy52 and the dashboard.

## Algorithms Schemes Used
