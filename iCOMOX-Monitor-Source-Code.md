The iCOMOX monitor is a Python GUI. The architecture is made up of the following three elements which are also shown in the following figure:
1. **Display:** a callback-based form which responds to the user requests (clicking, selecting or typing) and to the interrupts/polling of the UART and SMIP communication. The display also plots the raw data and the processed data. 
2. **Connectivity:** includes the code operating the UART communication and the SMIP communication.
3. **Data:** includes the code for data management which saves raw data from the iCOMOX sensors pack on the PC and retrieves older data for comparison and later analysis. It also includes the code for data processing in time domain and frequency domain.

![](https://github.com/sgm6733/ico1/blob/master/images/iCOMOX_monitor_architecture.jpg)