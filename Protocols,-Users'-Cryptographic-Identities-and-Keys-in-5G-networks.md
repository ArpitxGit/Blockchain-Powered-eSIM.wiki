*Notice* : _An actual 5G call setup process involves numerous additional protocols and security measures to ensure user privacy and network security. The cryptographic identities and keys mentioned here are simplified representations of the security mechanisms used in 5G networks._. 

# An example of a 5G call setup process, including the protocols involved and the cryptographic identities used by the users:  

## 1. Initial Access Procedure:

### Protocol: Random Access Procedure. 
### Cryptographic Identity: Temporary Mobile Subscriber Identity (TMSI)
### Description:  
When a user's 5G device connects to the network, it initiates an initial access procedure. The device sends a random access request to the nearest base station (NodeB/gNodeB). The device is assigned a Temporary Mobile Subscriber Identity (TMSI) for initial communication.  

## 2. Authentication and Key Agreement (AKA):

### Protocol: 5G Authentication and Key Agreement (AKA)
### Cryptographic Identity: Authentication Vector, Shared Key (KASME)
### Description:  
The 5G AKA protocol verifies the user's identity and generates a set of cryptographic keys for secure communication. This includes the Authentication Vector and the Shared Key (KASME).

## 3. Establishment of Security Context:

### Protocol: Key Negotiation Protocol (e.g., EAP-AKA)
### Cryptographic Identity: Encrypted Keying Material
### Description:  
The user's device and the network negotiate session keys using a protocol like Extensible Authentication Protocol for 5G (EAP-AKA). This results in the establishment of a security context with encrypted keying material for secure data transmission.

## 4. Call Setup:

### Protocol: Session Initiation Protocol (SIP) for VoLTE
### Cryptographic Identity: None directly in SIP, but encrypted data is transmitted using established keys.
### Description:  
The user initiates a voice call using SIP (or similar protocol for voice over LTE, VoLTE). SIP sets up the call session, but the cryptographic identities are not directly involved in SIP itself. However, the established security context ensures that the voice call data is encrypted and secure.

## 5. Data Transmission:

### Protocol: IPsec (for data encryption and integrity)
### Cryptographic Identity: IPsec Security Associations (SA)
### Description:  
Data transmission during the call is secured using IPsec, which establishes Security Associations (SA) for encryption and integrity checks. The SA ensures that user data is protected during transit.

# Concerns?  
1) verification of user credentials is transmitting sensitive data over the network?  
2) in the negotiation of session keys, the user's device and the network possess the necessary credentials for secure communication is disclosed?  
3) Is the data confidential in data transmission?  

#### Answers that i got so far:  

1) 5G networks aim to perform user authentication without directly transmitting sensitive information over the network.  
Techniques like authentication vectors, challenge-response mechanisms, and cryptographic protocols are used to verify user credentials without exposing sensitive data like passwords or user identities during transmission.

2) In the negotiation of session keys, the goal is to establish secure communication without revealing the actual credentials themselves. Protocols like the 5G Authentication and Key Agreement (AKA) protocol facilitate this negotiation securely.  
While the process involves exchanging information to generate session keys, the sensitive user credentials aren't directly disclosed; instead, cryptographic mechanisms(not sure about the mechanism) are used to generate these keys securely.  

3) Data transmission in 5G networks is designed to be confidential.  
Protocols like IPsec are employed for encryption and integrity checks, ensuring that the data remains confidential and unaltered during transmission.  
This encryption protects the actual content of the data, making it unreadable to unauthorized entities and ensuring its integrity throughout the transmission process.  

### Takeaway:  
All the cryptographic keys are stored in secure hardware modules or elements within devices (like SIM cards, secure enclaves, hardware security modules) that offer protection against unauthorized access. These storage mechanisms aim to prevent direct access to keys by applications or unauthorized entities, reducing the risk of key compromise. Additionally, session keys and temporary identifiers might have shorter lifespans to mitigate security risks in case of compromise or interception.