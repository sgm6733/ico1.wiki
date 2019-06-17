+---------------+---------------+--------------------+
| Fruit         | Price         | Advantages         |
+===============+===============+====================+
| Bananas       | first line\   | first line\        |
|               | next line     | next line          |
+---------------+---------------+--------------------+
| Bananas       | first line\   | first line\        |
|               | next line     | next line          |
+---------------+---------------+--------------------+


4	The source files of the iCOMOX FW
The source files of the FW of the iCOMOX sensors pack is a CrossCore Embedded Studio (CCES) 2.8.3 project, written using ADI drivers, with no operation system (bare metal). The source files can be downloaded in a zip archive file named iCOMOX_FW_source_Rev_XXXX.zip (where XXX is the revision number) from https://www.shiratech-solutions.com/products/iCOMOX /.
4.1	The block diagram of the iCOMOX sensors pack 
The functionality of the iCOMOX described in Figure 8 is divided into three sections:
1.	The Sensing Unit captures CbM data using sensors of four different types to cover a wide range of physical aspects of the monitored equipment: two accelerometers ADXL356B and ADXL362 which can be used to wake-up the processor, a geomagnetic sensor BMM150, a temperature sensor ADT7410 and a MEMS microphone IM69D130. These sensors perform real-time acquisition of vibrations, magnetic field, temperature and acoustic parameters collected from a surface of the monitored equipment either on-schedule or on-demand.
2.	The Processing Unit is an ultra-low power microcontroller ADuCM4050 based on ARM Cortex-M4 processor with integrated power management.
The Processing Unit fulfills three main functions that can be programmed according to the specific user needs – extracting data from the sensors, arranging the data and sending the data to the dashboard.
3.	The Connectivity Unit offers various interfaces that can be used to configure the system, readout raw data, access CbM parameters, view analysis results or transfer the data into the cloud for advanced analytics:
a.	To access processed CbM data or for optional cloud connectivity, iCOMOX features IEEE 802.15.4e System-on-Chip transceiver LTC5800-IPM with an embedded ARM Cotrex-M3 microprocessor and SmartMesh IP networking software offering low-power performance and 99.999% network reliability in the most challenging RF environments.
b.	For raw data access and for system control and configuration, iCOMOX features Full Speed compatible USB 2.0 interface based on the FTDI chip FT234XD enabling USB to serial UART communication with the Processing Unit ADcUM4050.
c.	iCOMOX offers a Micro-SD card interface for onboard data storage and supports additionally two external sensors that can be connected to the system via a digital and an analog port for an extended CbM analysis.

 
Figure 8 Functional block diagram of iCOMOX .
4.2	Working with the source code
1.	Download and unzip the iCOMOX_FW_source_Rev_XXXX.zip (where XXX is the revision number) from https://www.shiratech-solutions.com/products/iCOMOX /.
2.	Import the project in the CCES (FileImportGeneralExisting Project into Workspace)
3.	The description of the files and the functionalities are listed in Table 1.
4.	After compilation, the hex files (either debug or release) can be uploaded to the ADuCM4050 either using the JTAG or using the flash programmer (section‎3).

| File name1 | Task 1| Description1 |
| :---  |  :---  | :--- |
| Main.c  | hi | Initialization and control<br>line2 | 

Table 1 Elements of the code of the FW.

| File name | Task | Description |
| :---         |     :---      | :--- |
| Main.c  |  | Initialization and control    | The main is responsible to the following tasks: <br/>1.	Initialization of the drivers of the clocks, sensors and the communication elements (UART & SMIP)
2.	State machine which responds to timer and to the instruction from the user, acquires data from the sensors and forwards the data to the communication. |
| UART.c  
UART.h | Interface to the UART communication with the PC | Bidirectional wired communication from the ADuCM4050 to the PC. |


UART.h	
SMIP.c
SMIP.h	Interface to the SmartMesh IP communication with the PC	Bidirectional wireless communication from the ADuCM4050 to the PC (Mesh mode).
ADXL356B.c
ADXL356B.h	Interface to the analog output accelerometer	Contains the driver of four ADCs which samples the data from the three axes of the accelerometer, and the temperature of the ADXL365 IC.
BMM150.c
BMM150.h	Interface to the magnetometer
	Contains an I2C driver to configure the magnetometer and the extract the three axes of the magnetic flux. 
IM69.c 
IM69.h	Interface to the microphone
	Contains an I2S over SPORT driver to receive samples from the microphone. 
ADT7410.c
ADT7410.h	Interface to the temperature sensor	Contains an I2C driver to read the temperature from the thermal sensor.
ADXL362.c
ADXL362.h	Interface to the digital output accelerometer	Contains an SPI driver to receive samples from the microphone.

