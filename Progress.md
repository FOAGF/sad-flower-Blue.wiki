11/05/2023 
*  Added Bluetooth connectivity and messaging with GATT notifications

12/05/2023 
*  Added gathering of sensor data from CCS811 sensor on thingy52

14/05/2023 
*  Add Code for both crickit+argon and playground on the top of the flower. 
*  Further implementation needed only for decided what color to use in each senario.

16/05/2023
*  Add blinking light to sensor to indicate that it is running
*  Sensor can now use RRT for debugging
*  Fixed bug which caused incorrect co2ppm value returned from gatt service

19/05/2023
*  Air Quality Sensor: Updated co2ppm value to correct endianness, reduced buffer from 4 bytes to 2
*  Flower: Refactored code into classes, added limited ble capability
*  Added custom ble service which allows for the reading and writing of the flowers limit values (for determining when to open/close flower)

20/05/2023
*  Added Cooperative multitasking with timing intervals
*  Add bluetooth name for flower
*  Periodically advertise flower services and allow connection

23/05/2023
*  TVOC measurement to air quality sensor
*  Include TVOC in overall air quality calculation

24/05/2023
*  Add remote GUI for viewing, using tkinter and simpleble libraries
*  Rework flower code to connect to base station

26/05/2023
*  Final changes, added command line arguments to remote GUI for choosing target

