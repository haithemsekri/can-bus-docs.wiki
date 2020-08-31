![](https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic1-1.png)


***
Motivation for CAN 
=================

## Electronification
The more recent history of the automobile is characterized by intensive electronification. The driving force for this can be traced primarily to continual growth of customer wishes for a modern automobile. In addition, increasingly stricter regulations are being legislated for exhaust emissions. Another factor is globalization, which increases competitive and cost pressures that result in continual innovative pressure.

## Data transmission
At first, independently operating electronic ECUs were sufficient to implement electronic functions. However, it was recognized early on that the coordination of electronic control units (ECUs) could enhance vehicle functionality immensely. Data exchange between the electronic control units was initially implemented conventionally, i.e. a physical communication channel was allocated to every signal to be transmitted.

## Serial communication
However, intensive wiring effort enabled just limited data exchange. The only solution that seemed to offer a way out of this dilemma came from serial bit exchange of data via a single communication channel (bus). This led to the need to conceptualize a serial communication system tailored to the requirements of the automobile.

<p align="center">
  <img width="460" height="300" src="https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic2-1.png">
</p>

## Secure data transfer with CAN
At the beginning of the 1980s, Bosch began to develop such a serial communication system. It was given the name CAN (Controller Area Network). Even today, CAN is still performing useful services in motor vehicles in networking ECUs in the powertrain, chassis and convenience areas. Above all, CAN is characterized by very reliable data transmission that satisfies the real-time requirements of target usage areas.

## Simplification
Since the introduction of CAN, complex wire harnesses in the automobile - often with many variants - have become a thing of the past. Not only does CAN simplify project planning and installation, it also reduces wiring weight and space requirements.

***
Standardization
=================

## CAN protocol
CAN technology has been standardized since 1994 and is described by four ISO documents. ISO 11898-1 describes the CAN protocol. In relation to the reference model of data communication, the CAN protocol just covers the Data Link Layer (MAC — Medium Access Control, LLC — Logical Link Control) and the Physical Layer (PLS — Physical Signaling).

## CAN controller
The CAN protocol is implemented in hardware. Many different CAN controllers have become available, which only differ in the way they handle the CAN messages. These differences manifest themselves in the object layer. A distinction is made between a CAN controller with object storage (so-called Full CAN Controller) and one without object storage (so-called Basic CAN Controller).

## CAN High Speed & CAN Low Speed
The two ISO documents ISO 11898-2 and ISO 11898-3 cover the two sub-layers of the reference model for data communication: PMA (Physical Medium Attachment) and PMS (Physical Medium Specification). They describe two different CAN physical layers: the high-speed CAN physical layer and the low-speed CAN physical layer. They differ primarily in their definition of voltages and data transmission rates (data rates).

## Data rates
ISO 11898-3 allows data rates up to 125 kbit/s. It is primarily used in the convenience area of the automobile. ISO 11898-2 allows data rates up to 1 Mbit/s. Consequently, ISO 11898-2 is primarily used in the powertrain and chassis areas of the automobile.

No standard exists for the MDI (Medium Dependent Interface) sub-layer of the physical layer. CiA DS-102 (CiA: CAN in Automation) only recommends the use of very specific connectors (SUB-D9) as well as conformance to a very specific connector pin assignment.

## Event driven communication
ISO 11898-1 defines an event-driven communication. With a higher bus load this may lead to delays, especially for lower priority CAN messages. To assure deterministic communication in a CAN network, ISO 11898-4 is available. ISO 11898-4 is an extension of the Data Link Layer that adds a time triggered communication option for CAN-based networks.

## ISO/OSI reference model
The figure “Standard and Implementation” shows the relationships between the ISO/OSI reference model of data communication, the CAN standard and its implementation.

<p align="center">
  <img width="460" height="300" src="https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic3-1.png">
</p>

***
CAN Network
=================

## Structure
A CAN network consists of a number of CAN nodes which are linked via a physical transmission medium (CAN bus) In practice, the CAN network is usually based on a line topology with a linear bus to which a number of electronic control units are each connected via a CAN interface. The passive star topology may be used as an alternative.

## Physical layer
An unshielded twisted two-wire line is the physical transmission medium used most frequently in applications (Unshielded Twisted Pair — UTP), over which symmetrical signal transmission occurs. Typically, UTPs have wire cross-sections between 0.34 mm2 and 0,6 mm2. Line resistance should be less than 60 mΩ.

<p align="center">
  <img width="460" height="300" src="https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic4-1.png">
</p>

## Boundary conditions
The maximum data rate is 1 Mbit/s. A maximum network extension of about 40 meters is allowed. At the ends of the CAN network, bus termination resistors contribute to preventing transient phenomena (reflections). ISO 11898 specifies the maximum number of CAN nodes as 32.

***
CAN Node
=================

## Electronification
Along with increasing electronification of automobiles, the quantity and complexity of the software is growing rapidly as well. Some luxury vehicles already have over 1000 software functions. In many bus systems, over 70 electronic control units (ECUs) are at work. An ECU that performs its tasks in a CAN network is referred to as a CAN node.

## Increasing complexity
In the beginnings of ECU networking, an adequate implementation of the CAN interface involved a simple CAN driver — which provided an essentially simple hardware-independent interface for the application — together with a CAN controller and a CAN transceiver. Today, it is no longer possible to do without an operating system, network management functions or diagnostics. The software complexity, which has meanwhile become enormous, makes it necessary to standardize the ECU infrastructure.

## Software harmonization
Uniform software reduces development effort and simplifies maintenance. It also contributes toward increased reuse and interchangeability of software components between different vehicle platforms as well as between OEMs (Original Equipment Manufacturers) and suppliers.

## AUTOSAR
AUTOSAR (AUTomotive Open System ARchiteture) provides a reference architecture for the ECU software. The centerpiece of this reference architecture is the AUTOSAR Runtime Environment (RTE), which completely decouples the network from the software components of the application. The runtime environment provides uniform services to the software components in the form of basic software. From bottom to top, it is made up of three levels: Microcontroller Abstraction Layer, ECU Abstraction Layer, Service Layer.

## CAN node structure
The figure “CAN Node” depicts the structure of a modern CAN node. Of great interest is the “Communication Services” area. AUTOSAR COM (Communication) provides standard communication services, diagnostic services (Diagnostic COM Manager) and network management services (Generic NM/CAN NM). The PDU Router (PDU: Protocol Data Unit) handles internal node communication between the individual communication layers and coordinates communication between AUTOSAR COM, the Diagnostic COM Manager and CAN TP (Transport Protocol).
<p align="center">
  <img width="460" height="300" src="https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic5-1.png">
</p>

***
CAN Controller
=================

## CAN interface
An electronic control unit (ECU) that wants to participate in CAN communication requires a CAN interface. This comprises a CAN controller and a CAN transceiver. The CAN controller fulfills communication functions prescribed by the CAN protocol, which relieves the host considerably.

## CAN transceiver
The CAN transceiver connects the CAN controller to the physical transmission medium. Usually, the two components are electrically isolated by optical or magnetic decoupling, so that although overvoltages on the CAN bus may destroy the CAN transceiver, the CAN controller and the underlying host are preserved.

## Send / Receive
In a CAN network, the CAN nodes differ in the number of CAN messages they each send or receive. There are also great differences in the frequencies of sending and receiving. For example, one CAN node might receive five different CAN messages, each at a cycle of ten milliseconds, while another CAN node just needs to receive one CAN message every 100 milliseconds. These obvious differences have resulted in two fundamental CAN controller architectures: CAN controllers with and without object storage.
<p align="center">
  <img width="460" height="300" src="https://raw.githubusercontent.com/haithemsekri/can-bus-docs/master/media/pic6-1.png">
</p>

## Integration
Regardless of the CAN controller type, CAN controllers may be integrated, or they may — as shown in the diagram — be used as a stand-alone chip component. In this case, the microcontroller treats the CAN controller like a memory chip. The stand-alone variant is more flexible, but the on-chip variant has the advantage of requiring less space, and communication between the microcontroller and the CAN controller is faster and more reliable.

