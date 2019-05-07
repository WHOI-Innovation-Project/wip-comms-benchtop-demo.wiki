# Innovation Card: GobySoft Progressive Imagery Payload

## Introduction

This payload is a hybrid hardware/software rapid prototyping effort as a collaboration between GobySoft and the WHOI Innovation Project for use on a variety of mooring and AUV systems. The hardware is designed from low-cost IoT components and built using Gumstix's Geppetto service, and runs a Raspberry Pi Compute Compute module and various communications interfaces.

This payload was deployed in the Imaging Flow CytoBot (IFCB) with software that is a blend of open source projects to demonstrate progressive image transmission over slow links: the Goby3 middleware from GobySoft, the Progressive Imagery code from WHOI NDSF (Sentry Vehicle, etc.), and cgsn-mooring software from WHOI OOI. This software suite allows online transmission of IFCB images with improving quality as more network throughput is available. In addition, we have a placeholder for classification using future advanced techniques such as machine learning algorithms. 


## Services Provided 

 * **Progressive transmission over slow links** of visual imagery. The operator receives a progressively enhanced image as more data are available shore side:
   * Example of single progressive image (on loop):
     [[resources/ifcb-animated2.gif]]
   * Prototype user interface for multiple images:   
     [[resources/shore.png]]
 * **Stub for classification of images**
   * Only images exceeding a certain size and of a defined aspect ratio are transmitted.
   * This stub [wip_comms_classifier](https://github.com/WHOIGit/wip-comms-benchtop-demo/tree/master/src/bin/sandbox/classifier) could be expanded to take advantage of machine learning techniques.

## Connections

### Physical

![](https://docs.google.com/uc?id=1vYLUMdfHI5PSOnNUSVooaOY2gAoAvcXo)

* **Payload PCB** designed to be integrated and mounted in pressure housing. 
  * [3D Model (STL)](https://github.com/WHOIGit/wip-comms-benchtop-demo/blob/master/resources/payload-model.stl)
  * [Mounting Holes](https://drive.google.com/file/d/1u3vrADELqmrgahrt6xaAzDk4Q2hO1flS/view?usp=sharing)
* **Raspberry Pi Compute Module** 3 (CM3) uses standard SO-DIMM RAM physical connector to attach to Payload board
  * [CM3 Datasheet](https://drive.google.com/file/d/19iYf_Pz9Aj6aQpXl59zFSOQiQ_mxER_W/view?usp=sharing)
* **USB connectors** use standard ATX motherboard 9-pin dual USB headers
  * [StarTech Part USBMBADAPT](https://www.startech.com/Cables/USB-2.0/Internal-and-Panel-Mount/6-USB-A-Female-to-Motherboard-Header-Adapter~USBMBADAPT): For USB-A breakout.

### Power

* **Power connector** is 1.7mm ID, 4.0mm OD barrel plug
  * [Digikey Part CP-2194-ND](https://www.digikey.com/product-detail/en/tensility-international-corp/CA-2194/CP-2194-ND/568584): barrel plug to wire leads
* **Nominal Power** (under benchtest load for 2018 Scripps IFCB deployment)
  * Voltage: 5V
  * Power: 2.5W
* **Under Load Power** (using `stress -c 4` CPU stress test) 
  * Voltage: 5V
  * Power: 5W

### Software / Communications

[IFCB Deployment Software Structure Diagram](https://drive.google.com/file/d/1pozIHotOhCrAVI8i4j5eGcXjjzItmoOG/view?usp=sharing)

* **Interprocess Comms:**
  * Description: [Goby3](https://github.com/GobySoft/goby3) publish/subscribe
  * Physical: TCP or UNIX Sockets
  * Application: ZeroMQ implementation of [goby::InterProcessPortal](http://gobysoft.org/doc/3.0/classgoby_1_1InterProcessPortal.html)
* **IFCB flat files to SQL database**:
  * Physical: SAMBA/CIFS shared folder
  * Application: [wip-comms-ifcb-imagedb](https://github.com/WHOIGit/wip-comms-ifcb-imagedb)
* **SQL database to Goby3**
  * Physical: TCP
  * Application: [wip_comms_ifcb_database_interface](https://github.com/WHOIGit/wip-comms-benchtop-demo/tree/master/src/bin/ifcb_database)
* **Sensors Connections:** 
  * Sensor Types: Humidity, Temperature, Accelerometer
  * Physical: i2c
  * Application (_in progress_): [wip_comms_environmental_driver](https://github.com/WHOIGit/wip-comms-benchtop-demo/tree/master/src/bin/environmental_driver)
* **Payload to Shore:** Goby3 "intervehicle" publish/subscribe
  * Physical: OpenVPN or Iridium RUDICS (_in progress_)
  * Application: UDP and Iridium Implementations of [goby::InterVehiclePortal](http://gobysoft.org/doc/3.0/classgoby_1_1InterVehiclePortal.html)

## Parts

### Hardware 

* **PC Board:** [GobySoft Geppetto "Prototype3" Board](https://drive.google.com/file/d/1LOwqf8TB5wdNisgENqucIUIvl4Qm13IH/view?usp=sharing). Built using https://geppetto.gumstix.com/
  * CPU: Raspberry Pi Compute Module 3
  * USB Hub: MicroChip USB2517-JZX USB 2.0 Hi-Speed 7-Port Hub Controller
  * Sensors: 
     * Humidity (also measures temperature): [Silicon Labs Si7021-A20](https://www.silabs.com/documents/public/data-sheets/Si7021-A20.pdf)
     * Temperature: [TI TMP102](http://www.ti.com.cn/cn/lit/ds/symlink/tmp102.pdf)
     * Pressure: [MS5611-01BA03 Barometric Pressure Sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5611-01BA03%7FB3%7Fpdf%7FEnglish%7FENG_DS_MS5611-01BA03_B3.pdf%7FCAT-BLPS0036)
     * GPS (for surface applications): [Neo-7M GNSS GPS receiver](https://www.u-blox.com/sites/default/files/products/documents/NEO-7_DataSheet_(UBX-13003830).pdf)
        * Requires separate SMA antenna

### Software

* **Demo Software:**
   * Description: wip-comms-demo:* Libraries and Goby3 Applications for this demonstration
   * Owner: WHOI Innovation Project
   * [Source code](https://github.com/WHOIGit/wip-comms-benchtop-demo)
   * [Documentation](https://github.com/WHOIGit/wip-comms-benchtop-demo/blob/master/src/doc/markdown/doc_00-main.md)
* **Communications Middleware:**
   * Description: Goby3 Nested Communications Middleware
   * Owner: [GobySoft](http://gobysoft.org)
   * License: Open Source: LGPL (libraries) / GPL (binaries)
   * [Source code](https://github.com/GobySoft/goby3)
   * [Developers' Manual](http://gobysoft.org/doc/3.0/)
   * [Examples](https://github.com/GobySoft/goby3-examples)
   * [Conference Paper](http://gobysoft.org/dl/schneider-auv-2016-goby3.pdf): _Goby3: A new open-source middleware for nested communication on autonomous marine vehicles_. IEEE AUV 2016, Tokyo, Japan.
* **Comms Compression Software:**
   * Description: Dynamic Compact Control Language (DCCL)
      * Owner: [GobySoft](http://gobysoft.org)
      * License: Open Source: LGPL (libraries) / GPL (binaries)
      * [Source code](https://github.com/GobySoft/dccl)
      * [Documentation](http://libdccl.org/)
* **Image Delivery Software:**
  * Description: Progressive Imagery library and ROS/Goby3 applications
      * Owner: [WHOI NDSF](https://ndsf.whoi.edu/)
      * License: Not currently open source; hopefully in the near future.
* **Platform Control Software:**
   * Description: OOI `cgsn-mooring` toolbox:
      * Owner: [WHOI OOI CGSN](https://oceanobservatories.org/)
      * License: Open Source: GPL
      * [Source code](https://bitbucket.org/ooicgsn/cgsn-mooring)
      * [Documentation](https://bitbucket.org/ooicgsn/cgsn-mooring/src/master/src/doc/markdown/doc_00-main.md?at=master&fileviewer=file-view-default)
* **Instrument/Sensor Software:**
   * Description: pyifcb - Imaging FlowCytobot Python API, generation 2
      * Owner: WHOI
      * License: Open Source: MIT
      * [Source code](https://github.com/joefutrelle/pyifcb)
   * Description: wip-comms-ifcb-imagedb: Writes IFCB images and minimal metadata to a PostgreSQL database in ppm format
      * Owner: WHOI
      * License: Open Source: MIT
      * [Source code](https://github.com/WHOIGit/wip-comms-ifcb-imagedb)
