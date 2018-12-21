# Conclusion

I successfully created an app which communicates with an eye pressure sensor, displays a frequency and raw value, and stores it for later use. The data stored is used to create a graph of each measurement over time. The user is thus able to judge the effectiveness of their treatment program 

# Future Recommendations

Future Work on the application can be done to make the app work with another protocol, create the contact lens, or change the data type all of these recommendations can be used together in order to create a project.

## Changing the application to work with another protocol

Currently, the application works with UART which is an older protocol from getting data from a board. A future developer can adapt the application to use another protocol such as SPI or I2C. If this change were to occur, the developer should reflash the board with the new code and test whether it outputs the correct data. Once that is complete, the uart\_ object should be changed to an object that represents the new protocol as described by the API for that protocol. Then the proper read function must be implemented in the loop function that reads from the device into the volatile cur value. This value is volatile to alert the developer that it does not change in the UI thread and must be copied into another value to be worked with in a stable manner.

## Changing the Database to work with Alternate Entities

In order to work with a different kind of measurement, the database columns would need to be altered in order to work with new kinds of data. This would be useful if a different device were connected to the IOIO board. The column names would need to be a string that reflects the type of information that would be collected. For debugging purposes, it is useful to keep a raw version of your data in the table in case there is an issue with the calculations that you need to fix later. This can easily be done from another application that has access to the database. If you are using the same code, the Measurement class would need to be changed to reflect these new column names. Then, the version of the database would need to be incremented so that the new table would not interfere with the old data. This is important so that the results of grabbing a measurement are not inconsistent. In addition, the number of graphs may need to be changed if you are adding a column to the database, the x-axis of any graph should always reflect the time at which the data was collected while the y column should always reflect the type of data being taken. This is important to make sure that both the x and y values show up appropriately on the graph.

## Creating the Contact Lens

Since the Eye Pressure Monitor is a device that is designed to get the pressure of the eyeball based on two frequencies, there needs to be a contact lens designed to send and receive these different frequencies. This needs to be integrated into the Eye Pressure Monitor. A safe frequency needs to be delivered to the eye as not to damage the eye or to be detectable to the eye. Then the eye pressure must be able to receive this frequency in order to make calculations. Then the application must be informed as to what frequency is being sent to the eye so that it can make an accurate measurement of the pressure.