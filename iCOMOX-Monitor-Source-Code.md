The iCOMOX Monitor is a Python GUI. The architecture consists of these three elements also shown in the following figure:
1. **Display:** a callback-based form which responds to the user requests (clicking, selecting or typing) and to the interrupts/polling of the UART and SMIP communication. The display also plots the raw data and the processed data. 
2. **Connectivity:** includes the code operating the UART communication and the SMIP communication.
3. **Data:** includes the code for data management which saves raw data from the iCOMOX on the PC and retrieves older data for comparison and later analysis. It also includes the code for data processing in time domain and frequency domain.

  <img src="https://github.com/sgm6733/ico1/blob/master/images/iCOMOX_monitor_architecture_June21.jpg">  
               
   &nbsp; &nbsp; &nbsp;  **Figure: Functional block diagram of the iCOMOX monitor**  

![](https://github.com/sgm6733/ico1/blob/master/images/iCOMOX_monitor_architecture.jpg)