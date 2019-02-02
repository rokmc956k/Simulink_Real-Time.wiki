## 1. Target PC Setup
.   

   
## 2. Target PC RunMode   
  ### 2.1 Network Boot Method      
    https://kr.mathworks.com/help/xpc/gs/network-boot-method.html      
   - The Simulink Real-Time software supports file systems of type FAT-32 only.
   - Enter the target computer BIOS 
      - Enable PxE Booting
      - Change the boot order PXE first.

  ### 2.2 Standalone Boot Method   
    https://kr.mathworks.com/help/xpc/gs/embedded-target-boot-method.html    


## 3. Run Confidence Test on Configuration   
 https://kr.mathworks.com/help/xpc/gs/testing-the-target-computer-setup.html   
 - Create a network boot image and restart the target computer. See Network Boot Method.
 - In the current folder window, select a folder outside the MATLAB® root folder.
   You cannot save build files within the MATLAB root folder because Simulink Coder™ does not allow this action. If you select a current folder within the MATLAB tree, the Simulink Real-Time test procedure fails when trying to build a real-time application.
 - In the Command Window, type slrttest.
   MATLAB executes the test script for the default target computer and displays messages indicating whether the test passed or failed.   

   ```   
     ### Simulink Real-Time Test Suite 
     ### Host-Target interface is: TcpIp
     ### Test 1, Ping target computer 'TargetPC1' using system ping: ... OK
     ### Test 2, Ping target computer 'TargetPC1' using SLRTPINGTARGET: ... OK
     ### Test 3, Software reboot the target computer 'TargetPC1': ........... OK
     ### Test 4, Build and download a Simulink Real-Time application using model ...
         slrttestmdl to target computer 'TargetPC1': ... OK
     ### Test 5, Check host-target command communications with 'TargetPC1': ... OK
     ### Test 6, Download a pre-built Simulink Real-Time application to target ...
         computer 'TargetPC1': ... OK
     ### Test 7, Execute the Simulink Real-Time application for 0.2s: ... OK
     ### Test 8, Upload logged data and compare with simulation results: ... OK
     ### Test Suite successfully finished   ```

 - Evaluate the results.
 - If the tests return OK, you are ready to build and download a real-time application to the target computer.




### References
  - [[https://kr.mathworks.com/help/xpc/configuration-basics-1.html]]