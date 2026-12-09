# Key Points - Second Half - Fall 26

## Lecture 15 - 10-14-26

* Compare / contrast: link state, distance vector.
* Compare / contrast: AS, OSPF, BGP.
* Define the following: ingress, egress, traffic engineering
* Define the following w/respect to BGP: speaker, peer, session, eBGP, iBGP, NLRI, thrashing
* Compare / contrast: ICMP, ping, trace route, SNMP
* What are the different kinds of DNS records?

## Lecture 16 - 10-26-26

* What are the different types of DNS records?
* How does DNS work (generally)?

## Lecture 17 - 10-28-26

* DNS
   * What are the different types of DNS records?
* Link Layer
   * What is the link layer?
   * How does a switch differ from a router?
   * What is multiple access?
   * What is channel partitioning? FDMA? CDMA?
   * What is a random access protocol? Slotted ALOHA? CSMA?
   * What is exponential backoff?

## Lecture 18 - 11-02-26

* What is a MAC address? How does it differ from an IP address?
* What is ARP?
* What is self-learning?
* What is STP? When does it matter?
* What is a VLAN? Tag?
* What is MPLS? LSP?
* How is a datacenter / cloud network typically constructed?
* What is HA? What is fault tolerance? Fault, error, failure

## Lecture 19 - 11-04-26

* What is Ethernet? Twisted pair? RJ45? PoE?
* How does optical networking operate? What is SFP? Single mode? Multi-mode?
* What is STP? When does it matter?
* What is a VLAN?
* What is MPLS? LSP? Traffic Engineering?
* How is a datacenter / cloud network typically constructed?
* What is HA? What is fault tolerance? Fault, error, failure?
* Generally, how are distance, speed, and frequency related with respect to wireless networks?
* What is a PHY layer ACK and what is its purpose?
* What is 802.11?
* Compare / contrast: hidden terminal, RTS, CTS.

## Lecture 20 - 11-09-26

* How is a datacenter / cloud network typically constructed?
* What is HA? What is fault tolerance? Fault, error, failure?
* Generally, how are distance, speed, and frequency related with respect to wireless networks?
* What are the following: Bandwidth, Phase, Capacity, SNR, RSSI?
* What is FDM? OFDM? OFDMA?
* What is 802.11? What are notable versions?
* Compare / contrast: hidden terminal, path loss, RTS, CTS, TXOP.
* What is a PHY layer ACK and what is its purpose?

## Lecture 21 - 11-11-26

* Generally, how are distance, speed, and frequency related with respect to wireless networks?
* What are the following: Bandwidth, Phase, Capacity, SNR, RSSI?
* What is FDM? OFDM? OFDMA?
* What is 802.11? What are notable versions?
* Compare / contrast: hidden terminal, path loss, RTS, CTS, TXOP.
* What is a PHY layer ACK and what is its purpose?
* Slide 19 and Slide 32 from lecture

## Lecture 22 - 11-16-26

* What is 802.11? What are notable versions?
* Compare / contrast: hidden terminal, path loss, RTS, CTS, TXOP, SSID, BSSID.
* What is roaming? What are the challenges associated with roaming?
* What is a PHY layer ACK and what is its purpose?
* Identify key cellular terms
   * UE, eNodeB, RAN, PGW, SGW, EPC

## Lecture 23 - 11-18-26

* What is roaming? What are the challenges associated with roaming?
* Identify key cellular terms
   * UE, eNodeB, RAN, PGW, SGW, EPC
* How does cellular differ from Wi-Fi?
* What is tunneling and why does it matter?
* Compare / contrast: confidentiality, integrity, availability
* Compare / contrast: ciphertext, plaintext, asymmetric cryptography, symmetric cryptography

## Lecture 24 - 11-23-26

* Compare / contrast: asymmetric vs. symmetric cryptography
* What is a replay attack?
* What are digital certificates?
* Why is security concerned with quantum computing?
* How do MACsec, IPsec, and TLS compare?
* Compare / contrast: PKI, CA, CRL, MAC
* Compare / contrast: VPN, IPsec, AH, ESP
* What is 802.1x?
* What is Diffie Hellman?

## Lecture 25 - 11-30-26

* Compare / contrast: TLS, SSL
* Compare / contrast: VPN, IPsec, AH, ESP
* What is 802.1x? What are its components?
* What is Diffie Hellman?
* Compare / contrast: firewall, IDS, IPS, ZTN
* Why is DPI hard?
* What is JPEG? MPEG? MP3?
* What is multicast?

## Lecture 26 - 12-02-26

* What is 802.1x?
* What is an ACL?
* Compare / contrast: JPEG, MPEG, DCT
* What is multicast?
* What is VoIP? VoLTE?
* Compare / contrast: buffering, FEC, CDNs
* What is ToS? QoS? QoE?
* What is traffic shaping? Leaky bucket? Token bucket?
* What is CBR? VBR?
* What are the major issues about net neutrality?

## Lecture 27 - 12-07-26

* What is multicast?
* What is VoIP? VoLTE?
* Compare / contrast: buffering, FEC, CDNs
* What is ToS? QoS? QoE?
* What is traffic shaping? Leaky bucket? Token bucket?
* What is CBR? VBR?
* What are the major issues about net neutrality?

## General Skills / Tools - Homework, Project

* Identify the five tuple, sequence numbers, and MSS for a TCP connection in Wireshark
* Identify the HTTP version, user agent, and cookies in a captured request
* Use Wireshark's flow / conversation statistics to find the dominant flows in a trace
* Identify ARP and DNS traffic in a trace; map MAC addresses to IP addresses
* Infer the likely router and DNS server from a packet trace
* Tell what is visible versus encrypted when traffic goes over a VPN
* Use scapy to open a pcap and count packets by flow and by TCP flag (SYN, RST, FIN, pure ACK)
