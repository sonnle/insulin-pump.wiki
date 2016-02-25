   1. Project -> New uVision Project... 
   2. Choose a name and folder for your workspace
   3. Choose NXP -> LPC1700 Series -> LPC176x -> LPC1768 -> OK
   4. Choose the following Software Components in the Manage Run-Time Environment:
      * Board Support
         * Graphic LCD (API) -> Graphic LCD
		 * Joystick (API) -> Joystick
      * CMSIS
         * CORE
      * CMSIS Driver
         * SPI (API) -> SSP
      * Device
         * GPDMA
         * GPIO
         * PIN
         * Startup
      * Press Resolve if necessary and then OK
   5. Copy all of the files in the git repository over to the workspace (include the .git folder)
   6. Right-click on 'Source Group 1' folder and click "Add Existing Files to group 'Source Group 1'..."
      * Add all of the files from the git repository
   7. Right-click on one of the added files, and click 'Rebuild all target files'
   8. Libraries will populate. Expand 'Device' option and open up 'RTE_Device.h'
      * Click on 'Configuration Wizard' at the bottom of the code window
      * Make sure that 'SSP1 (Synchronous Serial Port 1) [Driver_SPI1]' is checked.
   9. Recompile the code (Step 7)