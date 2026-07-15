### Web Request Observation Lab

### Overview

### This repository contains the documentation for the "Observe Web Request" lab, conducted within Cisco Packet Tracer. The primary objective of this project is to analyze client/server communication by tracing the flow of traffic during a standard HTTP web request.

### Lab Objectives

### The core focus of this activity is to demonstrate how network devices resolve domain names, establish connectivity, and exchange data. Key tasks include verifying server reachability via ICMP, accessing web content through a browser, examining the underlying HTML markup on the server-side, and capturing real-time traffic patterns using Simulation mode.

### Methodology

### 1. Verification and Access: Utilizing command-line utilities to resolve URLs to IP addresses and confirming end-to-end connectivity.
### 2. Server Analysis: Inspecting server-side services, specifically the HTTP tab, to compare source HTML markup with the rendered output on the client device.
### 3. Traffic Simulation: Configuring a Complex Protocol Data Unit (PDU) to observe TCP and HTTP traffic flows. By filtering for these specific protocols and setting a periodic interval, the lab provides a granular view of how packets traverse the network topology.

### Network Configuration

### The environment utilizes an External Client as the source device and a web server configured as ciscolearn.web.com. The Simulation Panel is employed to visualize the encapsulation and transit of PDU packets, allowing for a deep dive into the handshake processes and data transmission phases inherent in web service requests.

### Results Analysis

### Following the configuration of the Complex PDU, the traffic simulation successfully demonstrated the client/server interaction process. The observed results include:

### Communication Flow: Captured PDU events showed the External Client initiating a connection request to the server at 172.16.15.200 on port 80.

### Protocol Handshake: The simulation confirmed the establishment of a TCP three-way handshake before the HTTP request was successfully transmitted.

### Data Retrieval: Upon receiving the request, the web server successfully returned the content, which matched the HTML markup identified in the server-side HTTP service tab.

### Traffic Visualization: Utilizing the Simulation Panel, we were able to observe the encapsulation of packets as they traversed the network topology from the client, through the Internet cloud, and to the destination server.
