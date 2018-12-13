# Innovation Card: GobySoft Progressive Imagery Payload

This payload is a hybrid hardware/software rapid prototyping effort as a collaboration between GobySoft and the WHOI Innovation Project for use on a variety of mooring and AUV systems. The hardware is designed from low-cost IoT components and built using Gumstix's Geppetto service, and runs a Raspberry Pi Compute Compute module and various communications interfaces.

This payload was deployed in the Imaging Flow CytoBot (IFCB) with software that is a blend of open source projects to demonstrate progressive image transmission over slow links: the Goby3 middleware from GobySoft, the Progressive Imagery code from WHOI NDSF, and cgsn-mooring software from WHOI OOI. This software suite allows online transmission of IFCB images with improving quality as more network throughput is available. In addition, we have a placeholder for classification using future advanced techniques such as machine learning algorithms. 

## Connections

### Physical

![](https://docs.google.com/uc?id=1vYLUMdfHI5PSOnNUSVooaOY2gAoAvcXo)

* Payload PCB designed to be integrated into mounted in pressure housing. 
  * [3D Model (STL)](https://github.com/WHOIGit/wip-comms-benchtop-demo/blob/master/resources/payload-model.stl)
  * [Mounting Holes](https://drive.google.com/file/d/1u3vrADELqmrgahrt6xaAzDk4Q2hO1flS/view?usp=sharing)
* Raspberry Pi Compute Module 3 (CM3) uses standard SO-DIMM RAM physical connector to attach to Payload board
  * [CM3 Datasheet](https://drive.google.com/file/d/19iYf_Pz9Aj6aQpXl59zFSOQiQ_mxER_W/view?usp=sharing)
* USB connectors use standard ATX motherboard 9-pin dual USB headers
  * [StarTech Part USBMBADAPT](https://www.startech.com/Cables/USB-2.0/Internal-and-Panel-Mount/6-USB-A-Female-to-Motherboard-Header-Adapter~USBMBADAPT): For USB-A breakout.

### Power

* Power connector is 1.7mm ID, 4.0mm OD barrel plug
  * [Digikey Part CP-2194-ND](https://www.digikey.com/product-detail/en/tensility-international-corp/CA-2194/CP-2194-ND/568584): barrel plug to wire leads
* Nominal (under benchtest load for 2018 Scripps IFCB deployment)
  * Voltage: 5V
  * Power: 2.5W
* Under load (using `stress -c 4` CPU stress test) 
  * Voltage: 5V
  * Power: 5W

### Software

[IFCB Deployment Software Structure Diagram](https://drive.google.com/file/d/1pozIHotOhCrAVI8i4j5eGcXjjzItmoOG/view?usp=sharing)

* [Goby3](https://github.com/GobySoft/goby3) "interprocess" publish/subscribe
  * Physical: TCP or UNIX Sockets
  * Application: ZeroMQ implementation of [goby::InterProcessPortal](http://gobysoft.org/doc/3.0/classgoby_1_1InterProcessPortal.html)
* IFCB flat files to SQL database:
  * Physical: SAMBA/CIFS shared folder
  * Application: [wip-comms-ifcb-imagedb](https://github.com/WHOIGit/wip-comms-ifcb-imagedb)
* SQL database to Goby3
  * Physical: TCP
  * Application: [wip_comms_ifcb_database_interface](https://github.com/WHOIGit/wip-comms-benchtop-demo/tree/master/src/bin/ifcb_database)
* Humidity, Temperature, Accelerometer sensors
  * Physical: i2c
  * Application (_in progress_): [wip_comms_environmental_driver](https://github.com/WHOIGit/wip-comms-benchtop-demo/tree/master/src/bin/environmental_driver)
* Payload to Shore: Goby3 "intervehicle" publish/subscribe
  * Physical: OpenVPN or Iridium RUDICS (_in progress_)
  * Application: UDP and Iridium Implementations of [goby::InterVehiclePortal](http://gobysoft.org/doc/3.0/classgoby_1_1InterVehiclePortal.html)

### Communications

## Parts

## Services Provided 


[[resources/shore.png]]