## 1. Development PC Software Installation
 - You install the Simulink® Real-Time™ software only on the development computer. The development computer downloads the kernel software and real-time application to the target computer at run time.

    ### 1.1 Software installation
     - You must have uninstalled prior installations of the Simulink Real-Time product.
     - You must have a valid license for the required products. See License Requirements.
     - You must have Microsoft® .NET Framework 4.5 or later installed on the development computer. 
       If the framework is not installed, the installation software prints an error message. 
       See Installing the .NET Framework (msdn.microsoft.com/en-us/library/5a4x27ek(v=vs.110).aspx).
     - You must have a Microsoft C compiler installed on the development computer.     
       Microsoft Visual C++ 2017  

     ### 1.2 Command-Line C Compiler Configuration   
      [[https://kr.mathworks.com/help/xpc/ug/configuring-host-computer-c-compiler.html]]   
       The command **``` mex -setup ```** sets the default compiler for Simulink® Real-Time™ build.   
       Use **``` slrtsetCC -setup ```**  only if you require different compilers for MEX and Simulink Real-Time.

      -  **``` >> slrtsetCC setup ```**
        - Select your compiler for Simulink Real-Time.
           - [1] Microsoft Visual C++ Compilers 2008 Professional Edition (SP1) in 
              - c:\Program Files (x86)\Microsoft Visual Studio 9.0
           - [2] Microsoft Visual C++ Compilers 2010 Professional in 
              - C:\Program Files (x86)\Microsoft Visual Studio 10.0
           - [0] None
           - Compiler:
              - Compiler: Microsoft Visual C++ Compilers 2010 Professional
              - Location: C:\Program Files (x86)\Microsoft Visual Studio 10.0
           - Are these correct [y]/n?   
        - Type y or press Enter.

## 2. Development PC Communication Setup
 -  Ethernet port to use Internet Protocol Version 4 (TCP/IPv4) only. 

    ### 2.1 IP setting
     - On your development computer, from the Control Panel, navigate to Network and Sharing Center.
     - Click the Local Area Connection for the Ethernet adapter you are using. It is most likely listed as Unidentified network.
     - Click the Properties button.
     - In the Networking pane, clear all check boxes.   
      (Uncheck the Internet Protocol Version 6 (TCP/IPv6) checkbox to disable it)
     - Select the Internet Protocol Version 4 (TCP/IPv4) check box.
     - Click the Properties button.
     - To specify a static IP address of the form 10.x.x.x, select the Use the following IP address check box.
     - Configure the IP address boxes as follows:
       - IP address — 10.10.10.100
       - Subnet mask — 255.255.255.0
       - Default gateway — leave blank
       - Click the OK button.


    ### 2.2 SLRT Explorer setting
     - In the MATLAB® Command Window, type **``` slrtexplr ```**
     - In the Targets pane, expand the target computer node.
     - On the toolbar, click the Target Properties button .
     - To add a node representing another target computer, in the Targets pane, click the Add Target button .
     - To remove a node representing a target computer, right-click the node and select Remove.
     - In the Target Properties pane, click Host-to-Target communication.
     - Set IP address to the IP address for your target computer (for example, 10.10.10.3).
     - Set Subnet mask to the subnet mask address of your LAN (for example, 255.255.255.0).
     - Set Port (optional) to a value greater than 20000 and less than 65536. This property is set by default to 22222
     - If a gateway is required, set Gateway (optional) to the gateway required to access the target computer. 
       This property is set by default to 255.255.255.255, which means that you do not use a gateway to connect to your target computer. 
       If you connect your computers with a crossover cable, leave this property as 255.255.255.255.
     - If you communicate with the target computer from within your LAN, do not change the default setting. If you communicate from a development computer within a LAN different from your target computer, define a gateway and enter its IP address here. In particular, create a gateway if you access the target computer via the Internet.
     - Select Bus type PCI.
     - For Target driver Auto (default).    
     - Press Enter, then click the Save button  on the toolbar.




#### Reference
  - https://kr.mathworks.com/help/xpc/development-computer-setup.html