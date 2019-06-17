This procedure should be used when there is a new release of the FW of the iCOMOX sensors pack, e.g., from Shiratech or by amending the source code and compiling the result by the user. 
1. Go to https://www.shiratech-solutions.com/products/iCOMOX / and download the following elements:
    1. iCOMOX_FW_Rev_XXXX.zip – contains a hex file of the FW of the iCOMOX sensors pack
    2. iCOMOX_Flash_programmer.zip	 - a standalone application for programming, the on-board flash of the ADuCM4050 (iCOMOX controller).
        1. Testing
        2. Line two
2. Unzip the iCOMOX_FW_Rev_XXXX.zip to a specific location in your PC. 
3. Unzip and install the iCOMOX_Flash_programmer. 
4. Updating the FW
  1. Launch the iCOMOX Flash Programmer (Figure 7).
  2. Connect the PC to the iCOMOX sensors pack via USB cable.
c.	Remove the cover of the iCOMOX sensors pack (see Section ‎6).
d.	Hold down the BOOT button while pressing and releasing RESET button.
e.	Select the appropriate COM from the serial port dropdown.
f.	Click the Browse button and select the hex file of the FW downloaded in the previous steps.
g.	Click Start.
h.	If the autobaud fails when trying to send the second stage kernel, retry steps b-g.
i.	Once the operation completes, press RESET again, without holding the BOOT button.
j.	The new FW should now be running. 
