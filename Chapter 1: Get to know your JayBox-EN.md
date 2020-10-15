# Chapter 1 Get to know your JayBox Board

>Get fully acquainted with your new credit-card-sied edge computer by taking a guided tour of JayBox Board.

The JayBox Edge Computer is a mother board of JayBox which is a commercial IIoT products built by JIEQI EdgeComputer,Co,Ltd. With the JayBox Motherboard, JIEQI is able to develop its edgecomputer services solutions for industrial which only takes 5 mintues to deploy.

The JayBox is a remarkable Industrial Internet of Things(IIoT) EdgeComputer: a tiny,low-cost and industrial level device which is fully designed for industrial enviroment, but now limited to use in industry.  Whether you are looking for a device you can use for  ADAS project,  industrial router, data aquiring  devices with MQTT, Modbus and OPC-UA, are interested in learning how to programe an embeded device, or are looking to create your own circuits and physicial devices, or are interested in desiging a new mother board, the open JayBox Motherboard will support you every step of the way.

The JayBox Motherboard is not a single-board computer, but a specified mother board for EdgeComputing only, which means exactly what it sounds like: industrial level edgecomputer, full bridge circuit 24V power supply to eliminate the connection fault, two 1 Gbps ethernet ports for fast data transtrimming with Qualcomm chip, built-in **Qualcomm** 4G worldwide and a **8G** Samsung EMMC.

## A Guided tour of the JayBox EdgeComputer

Unlike a traditional single board computer, JayBox Edge Computer is specially designed for industry use, which has only the 24V power supply connector, two 1 Gbps ethernet ports(LAN and WAN), GPIOs and mini-USB. You can buy a case to provide extra protecion from JIEQI or you can desgin one by yourself and print it, if you'd prefer. This will help you understand how to use 3D software to design a case which is suitable for industrial grade, and also helps you learn the hardware component in-between. 

OK, let me show some pictures of the JayBox Edge Computer.

![JayBox motherboard above](images/JayBox-Motherboard-above.jpg)


Like any computers, the JayBox EdgeComputer is made up of various different componets, each of which has a role to play in making it work. The first important part is the biggest one on the top side of the board(**Figure 1-3**) in a metal cap: the system-on-chip(SoC).

What is Soc[^1]:https://en.wikipedia.org/wiki/System_on_a_chip: 

> A **system on a chip** (**SoC** [/ˌɛsˌoʊˈsiː/](https://en.wikipedia.org/wiki/Help:IPA/English) [*es-oh-SEE*](https://en.wikipedia.org/wiki/Help:Pronunciation_respelling_key) or [/sɒk/](https://en.wikipedia.org/wiki/Help:IPA/English) [*sock*](https://en.wikipedia.org/wiki/Help:Pronunciation_respelling_key))[[nb 1\]](https://en.wikipedia.org/wiki/System_on_a_chip#cite_note-1) is an [integrated circuit](https://en.wikipedia.org/wiki/Integrated_circuit)(also known as a "chip") that integrates all or most components of a [computer](https://en.wikipedia.org/wiki/Computer) or other [electronic system](https://en.wikipedia.org/wiki/Electronics). These components almost always include a [central processing unit](https://en.wikipedia.org/wiki/Central_processing_unit)(CPU), [memory](https://en.wikipedia.org/wiki/Computer_memory), [input/output](https://en.wikipedia.org/wiki/Input/output) ports and [secondary storage](https://en.wikipedia.org/wiki/Computer_data_storage#Secondary_storage) – all on a single [substrate](https://en.wikipedia.org/wiki/Wafer_(electronics)) or microchip, the size of a coin.[[1\]](https://en.wikipedia.org/wiki/System_on_a_chip#cite_note-2) It may contain [digital](https://en.wikipedia.org/wiki/Digital_signal_(electronics)), [analog](https://en.wikipedia.org/wiki/Analog_signal), [mixed-signal](https://en.wikipedia.org/wiki/Mixed-signal_integrated_circuit), and often [radio frequency](https://en.wikipedia.org/wiki/Radio_frequency) [signal processing](https://en.wikipedia.org/wiki/Signal_processing) functions (otherwise it is considered only an application processor).

## The Soc
The SoC of JayBox EdgeComputer contains *the centrial processing unit(CPU)*, the 'brain' of the Computer, *the 4G/LTE processing unit*, which handles the internet communication, *the random access memory(RAM)* and *the Read-Only memory (ROM)*,which the BlueJayOS is installed.

JayBox EdgeComputer has two CPUs, one is for the 4G and the other for the normal processing. 

## The network chip

![Jaybox QCA8337](images/JayBox-Motherboard-QCA8337.jpg)

JayBox use a QCA8337 chip from Qualcomm to manage the network communication. There are two grade of the chip, QCA8337N-AL3C is Commercial grade with Operating Temperature: 0~70°C and QCA8337N-AL3B is Indutrial grade with Operating Temperature: -40°C ~ 80°C.

QCA8337 is a highly integrated seven-port Gigabit Ethernet switch with non-blocking switch fabric, a high-performance lookup unit with 2048 MAC address, and a four-traffic class Quality of Service(QoS) engine. It complies with 10BASE-Te, and 1000BASE-T spcifications, including MAC control, pause frame, and autonegotition subsections, provding compatibility with all industry standard EtherNet, Fast Ethernet and Gigabit Ethernet. 

Teh QCA8337 device contains five full-duplex 10BASE-Te/100BASE-Tx/1000BASE-T transceivers(Which we used in the JayBox EdgeComputer) and 10BASE-Te/100BASE-Tx can run at half duplex, each of which performs all of the physical layer interface functions for 10BASE-Te Ethernet on categrory 5 unshielded twisted-pari(UTP) cable and Fast/Gigabit Ethernet on category 5 UTP cable.

## The 24V full bridge circuit

![](images/JayBox-Motherboard-24V.jpg)
We design the 24V full bridge circuit because we saw the wiring mistake keeping happening in the plant, which may delay the schedule even break the controller. 

# The GIPOs

! [](images/JayBox-Motherboard-GPIOeSIm.jpg)

There is a 32-pin IO terminal on the motherboard, the output voltage is 1.8V.

## Antenna interface

! [](images/JayBox-Motherboard-antena.jpg)

The JayBox motherboard has 3 antenna connectors, one for main antenna, one for diversity antenna and one for GPS .

## eSIM/Sim card slot

! [](images/JayBox-Motherboard-USB.jpg)

JayBox will have two versions of 4G processing, the standard solution of remote deployment service will use eSIM card mode, there will be no SIM slot, while the development version will have a SIM card slot. eSIM need to be directly in SMT patch, of course you have a strong hands-on ability, you can also solder on, two SIM can only use one.

## eMMC

! [](images/JayBox-Motherboard-emmc.jpg)

The JayBox comes standard with a **8GB Toshiba** Industrial Premium** grade **eMMC**, version **5.1**, manufactured using the **15nm** process, with a maximum data transfer speed of **400MB/s** and an industrial operating temperature of **-25 ̊C~85 ̊C

> *e*.MMC[^TM] is a family of NAND Flash Memories with controller functionality covering ECC(Error Correction Code), wear leveling MMCTM also provides a high-speed memory card interface compliant with JEDEC/MMCA Version 5.0/5.1, eliminating concerns about directly controlling NAND Flash Memories, MMCTM also provides a high speed memory card interface compliant with JEDEC/MMCA Version 5.0/5.1, eliminating concerns about directly controlling NAND Flash Memories.

## Network Interface

! [](images/JayBox-Motherboard-Ports.jpg)

The JayBox motherboard comes standard with two Gigabit Ethernet ports, using two **HanRun** transformer-ready network interfaces **HR911130C**, with **QCA8337**, to enhance high-speed network configuration. The one near the 24V connector is a WAN port for connecting to the external network and the other is a LAN port for connecting to devices.

## miniUSB
The miniUSB is used for the initial writing of system information, but can also be used as a data transfer without power supply.