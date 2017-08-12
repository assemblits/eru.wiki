# Resume
It is important to see if Eru is connecting to remote devices and updating devices and tags in real time. In the real world you can use a device, assign an IP and configure the Eru to get data from it, but you can use a simulator too thanks to [Modsim](https://www.win-tech.com/html/modsim32.htm). Sadly, Modsim runs on windows, so a virtualmachine is needed....

Eru use a communications protocol called [Modbus](https://en.wikipedia.org/wiki/Modbus) to connect to smart devices. Modbus is a serial communications protocol published by Modicon in 1979 for use with its programmable logic controllers (PLCs). It has become a de facto standard communications protocol in industry, and is now the most commonly available means of connecting industrial electronic devices. Eru is a Master in a Modbus Network, and support the following slaves:
* Modbus RTU devices
* Modbus ASCII devices
* Modbus TCP devices

Detailed information about the Modbus protocol is available on the following website:
[Official website](http://www.modbus.org/specs.php)

There are also various tools available on the internet. We recommend using ModSim32 which is a Windows application designed to operate as a Modbus Slave device to bring data points in a connected Modbus Network. It is designed primarily as a testing device for verification of correct protocol operation in new or existing systems.
A trial version download is available from the following website: [https://www.win-tech.com/html/modsim32.htm](https://www.win-tech.com/html/modsim32.htm)

# Requirements
1. A virtual machine installed with windows 7 running on it.
2. You have to configure the virtual machine to be able to see the host machine through Ethernet connection. (Confirm using ping to each other).
3. Eru server (:))

# Steps
1. Run virtualmachine.
2. Confirm connection (PING) from the host to the guest.
3. Open Modsim and configure:
  a. On the menu bar: File > New
  b. Address: 1
  c. Lenght: 20
  d. Modbus ID: 1
  e. Data Type: Holding Register(03)
  f. On the menu bar: Connection > Connect > Modbus/TCP Server
4. Open Eru and configure:
  a. Double click on Connections.
  b. On the menu bar: Edit > Add > TCP with a fancy name
  c. On the table:
    - Type: TCP
    - Enable: TRUE
    - Hostname: The IP of the guest virtual machine.
    - Port: The defaul modbus port is 502.
  d. Double click on devices.
  e. On the menu bar: Edit > Add
  f. On the table:
    - ID: The same ID as the configured in Modsim (1)
    - Enabled: TRUE
    - Double click on Addresses field and configure: Start 1, End 20, Analog Write (is other name to Holding Registers)
    - Zero based: TRUE
    - Connection: Select the fancy name connection.
  g. Save.
  h. On the menu bar: Run > Connect.
  i. If the connection is done successfully the connection change the status to connected and if you open the Addresses field in the Device table the values are updated. 
  j. Change values on Modsim and compare them in the Eru server.

# Conclusion
Remember to close connections before leaving and save!