The mobile application receives input from the micro-USB from the IOIO board. The IOIO board has an accompanying API for Android Studio that has an object for receiving data via UART. The Rx pin was set to pin 3 per the wiring diagram. The Tx pin was set to 4 per the wiring diagram. The baud rate was set to the agreed upon 38400. Then the UART was open to receiving data through a function that is run in a loop while the board is connected. The functionality of this loop is set by the API. In order to display the current measurement, the start button is pressed. If the board is not connected to the application, a toast is displayed that explains that since there is no board connected, there must be no current measurement. The toast looks like the screenshot below.

![measurement_error](https://github.com/AndreaLevy238/Eye-Pressure-Monitor/blob/master/readme_img/measure_error.jpg)

Figure 4: Measurement with Nothing Connected

Otherwise, the measurement from the most recent reading is displayed on the screen. This includes the raw data presented as an integer, the frequency, and the current time. The raw value is displayed as a Pressure measurement.

![measure success](https://github.com/AndreaLevy238/Eye-Pressure-Monitor/blob/master/readme_img/measurement.jpg)

Figure 5: Measurement with Device Connected

When the device is connected to the phone another toast message is displayed that shows the device information the Figure below shows the message from the IOIO board used. It shows the version of IOIOLib that is used as well as the Application Firmware version and the Bootloader firmware. I chose these as they were the most up to date versions that were compatible with the IOIO OTG board.

![device connected](https://github.com/AndreaLevy238/Eye-Pressure-Monitor/blob/master/readme_img/device_connected.jpg)

Figure 6: Toast When Device is Connected

As when the device is disconnected from the phone another toast message is displayed. The IOIO is disconnected when the user manually disconnects the device or when the user switches to one of the two provided graphs.

![device disconnected](https://github.com/AndreaLevy238/Eye-Pressure-Monitor/blob/master/readme_img/ioio_disconnected.jpg)

Figure 7: Toast When Device is Disconnected