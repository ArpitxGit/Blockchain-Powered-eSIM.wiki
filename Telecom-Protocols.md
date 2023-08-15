# Telecom Protocols in 5G  

The telecom protocols that are being used in a 5G network setup for communication between two users, categorized by layer:  

## Physical Layer (PHY)  

* **OFDM (Orthogonal Frequency Division Multiplexing)** is a method of transmitting data over a wireless channel by dividing the available bandwidth into a number of orthogonal subcarriers. This allows multiple users to share the same channel without interfering with each other.  
* **SC-FDMA (Single Carrier Frequency Division Multiple Access)** is a similar technique that uses a single carrier to transmit data. This can be more efficient than OFDM in some cases, but it is not as widely used.
* **NR (New Radio)** is the name of the radio technology used in 5G networks. It is based on OFDM, but it also includes a number of new features that improve performance and efficiency.

## Data Link Layer (L2)

* **MAC (Medium Access Control)** is responsible for managing the access to the shared wireless channel. It ensures that data is transmitted and received in a fair and orderly manner.
* **RLC (Radio Link Control)** is responsible for ensuring the reliable delivery of data over the airwaves. It provides error correction and retransmission mechanisms to ensure that data is not lost or corrupted.
* **PDCP (Packet Data Convergence Protocol)** is responsible for encapsulating data for transmission over the airwaves. It also provides security features to protect data from unauthorized access.

## Control Plane

* **RRC (Radio Resource Control)** is responsible for managing the radio resources in the 5G network. It allocates radio channels to UEs and controls the power levels of UEs.
* **SCTP (Stream Control Transmission Protocol)** is a reliable protocol that is used to transmit control messages between 5G network elements. It provides features such as congestion control and flow control to ensure that control messages are delivered reliably.
* **GTP (GPRS Tunnelling Protocol)** is a tunneling protocol that is used to transport data between the 5G network and the core network. It provides a way to encapsulate data from different UEs and transport it over the same network.
* **IP (Internet Protocol)** is the standard protocol for routing data over the internet. It is used to encapsulate data from the L2 layer and transport it over the internet.
* **UDP (User Datagram Protocol)** is a connectionless protocol that is used to transmit data between UEs. It is a simpler and more efficient protocol than TCP, but it does not provide any guarantees of delivery.

## Application Layer

* **HTTP (Hypertext Transfer Protocol)** is the protocol used to transfer web pages over the internet. It is a request-response protocol, where a client sends a request to a server and the server sends a response back.
* **TCP (Transmission Control Protocol)** is a reliable protocol that is used to transmit data between two hosts. It provides features such as congestion control and flow control to ensure that data is delivered reliably.
* **RTP (Real-Time Transport Protocol)**  is a protocol that is used to transmit real-time data, such as audio and video. It provides features such as timestamping and packet loss concealment to ensure that real-time data is delivered in a timely manner.
* **SIP (Session Initiation Protocol)** is a protocol that is used to establish and control sessions between two hosts. It is used for a variety of applications, such as VoIP and video conferencing.  

# Telecom Protocols in 4G  

All the layers and underline protocols are same in 4G as well except **Physical Layer** which only consist of **OFDM (Orthogonal Frequency Division Multiplexing)** in 4G
