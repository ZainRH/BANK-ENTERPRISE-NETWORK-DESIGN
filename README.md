🏦 Bank Enterprise LAN Network – Cisco Packet Tracer
📌 Project Overview

A LAN-based network project designed in Cisco Packet Tracer as part of the Data Communication and Networking (DCN) course.

The network connects multiple departments across four floors of a bank enterprise using switches, DHCP, dynamic routing, and subnetting. It demonstrates secure, scalable, and efficient inter-department communication within a banking environment.

🎯 Project Objectives
Design a structured LAN network for a multi-floor bank.
Connect multiple departments across four floors.
Implement subnetting for efficient IP address allocation.
Configure DHCP for automatic IP assignment.
Implement dynamic routing for communication between different networks.
Enable seamless communication between departments.
Demonstrate a scalable and organized enterprise network architecture.
🏢 Network Architecture

The bank network is distributed across four floors, with each floor containing departmental network connections.

Network Topology Diagram
mermaid
flowchart TB
    R["🌐 Core Router"]
    SW1["Core Switch"]

    R --- SW1

    SW1 --- F1["Floor 1 Switch"]
    SW1 --- F2["Floor 2 Switch"]
    SW1 --- F3["Floor 3 Switch"]
    SW1 --- F4["Floor 4 Switch"]

    F1 --- D1["Administration"]
    F1 --- D2["Customer Service"]

    F2 --- D3["Finance Department"]
    F2 --- D4["Accounts Department"]

    F3 --- D5["IT Department"]
    F3 --- D6["Human Resources"]

    F4 --- D7["Management"]
    F4 --- D8["Security Department"]

    classDef router fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef switch fill:#0f766e,color:#fff,stroke:#115e59
    classDef dept fill:#64748b,color:#fff,stroke:#475569

    class R router
    class SW1,F1,F2,F3,F4 switch
    class D1,D2,D3,D4,D5,D6,D7,D8 dept


Note: The diagram illustrates the proposed logical topology. Actual department names and device connections should match the Cisco Packet Tracer project file.

🛠️ Technologies Used
Technology	Purpose
Cisco Packet Tracer	Network simulation and design
LAN	Internal network connectivity
Switches	Connecting departmental devices
DHCP	Automatic IP address allocation
Subnetting	Network segmentation
Dynamic Routing	Communication between different networks
TCP/IP	Network communication protocols
⚙️ Key Features
1. Multi-Floor Network Design
Network infrastructure distributed across four floors.
Department-wise connectivity.
Centralized network architecture.
2. DHCP Configuration
Automatic IP address assignment.
Reduced manual configuration.
Efficient IP address management.
3. Subnetting
Separate network segments for departments.
Efficient utilization of IP addresses.
Improved network organization.
4. Dynamic Routing
Enables communication between different subnets.
Automatically updates routing information.
Supports scalable network expansion.
5. Inter-Department Communication
Connectivity between departments.
Communication between devices on different floors.
Centralized network resource sharing.
📂 Project Structure
text
Bank-Enterprise-LAN/
│
├── README.md
│
├── Packet-Tracer/
│   └── bank-enterprise-network.pkt
│
├── Diagrams/
│   └── network-topology.png
│
└── Screenshots/
    ├── overall-topology.png
    ├── dhcp-configuration.png
    ├── routing-configuration.png
    └── connectivity-test.png

🧪 Testing and Verification

The following tests can be performed in Cisco Packet Tracer:

Verify automatic IP allocation using ipconfig.
Test connectivity using ping.
Verify routing tables using show ip route.
Check interface status using show ip interface brief.
Verify DHCP configuration and address allocation.
Test communication between devices on different floors.
🚀 How to Run the Project
Download or clone this repository.
Install Cisco Packet Tracer.
Open the .pkt project file.
Inspect the network topology and device configurations.
Test network connectivity between departments.
Verify DHCP and dynamic routing functionality.
🎓 Academic Information
Course: Data Communication and Networking (DCN)
Project Type: Network Design and Simulation
Platform: Cisco Packet Tracer
Network Type: Enterprise LAN
Environment: Banking Enterprise
Architecture: Four-Floor Network
🔮 Future Improvements
Implement VLANs for departmental isolation.
Configure Access Control Lists (ACLs).
Add firewall security.
Implement wireless connectivity.
Introduce network redundancy.
Configure network monitoring.
👨‍💻 Contributors

Developed as an academic project for the Data Communication and Networking course.

📜 License

This project is created for educational and academic purposes.
