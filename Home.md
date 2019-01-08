# Welcome to the Zero-Export-Solar wiki!!!

### Modbus and Physical Layer Concepts
Zero Export uses Modbus RTU & TCP/IP protocol to communicate with energy meters and solar devices.

Modbus is a Master/Slave communication protocol which resides in Application Layer of OSI Model. It has been widely implemented in industries for automation and especially for SCADA systems. Two most popular versions of Modbus are:
* Modbus RTU
* Modbus TCP/IP

For Zero Export system, more specifically this document assumes energy meters are connected via RS-485 whereas solar devices are connected via Ethernet, namely TCP/IP. Since physical layer should follow IEEE cable guidelines, in general RS-485 cables can extend upto 1000m compared to Ethernet cable which are limited to maximum distance of 100m. Nonetheless, bear in mind that it is possible although not advised, to extend the cable length beyond the aforementioned length. Few resources resources on Modbus are listed below:
1. [Modbus Technical Resources](http://modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf)
2. [Correct Cabling for Modbus RS-485](http://electrical-engineering-portal.com/correct-cabling-modbus-rs485)

### Important Javascript Concepts
Since Javascript executes functions asynchronously, it is possible, indeed very likely modbus data packets will collide between two requests. Therefore, always **USE DELAY**. To block the thread i.e. to block the execution of next line, ideal approach would be usage of `Promise`. Alternatively, `async/await` can be used to make the code readable.