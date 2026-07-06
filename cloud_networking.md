# Student Academic Records System (SARS)

# Part 4 – Cloud Computing Models and Network Infrastructure

# Task 4.1 – OSI Model and Protocol Mapping

## 4.1(a)

| Scenario                                                                          | OSI Layer                   | Protocol / Technology                 | Explanation                                                                                                            |
| --------------------------------------------------------------------------------- | --------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| A student's browser sends an HTTP request to the SARS server.                     | Application Layer (Layer 7) | HTTP                                  | HTTP is the application-layer protocol used to exchange web requests and responses between the browser and the server. |
| The SARS server's NIC detects a corrupted frame during reception and discards it. | Data Link Layer (Layer 2)   | Ethernet (Frame Check Sequence - FCS) | The network interface card verifies the frame using the FCS and discards corrupted frames before passing them upward.  |
| The TCP three-way handshake is completed before application data is sent.         | Transport Layer (Layer 4)   | TCP                                   | TCP establishes a reliable connection using the SYN, SYN-ACK, and ACK handshake before transmitting application data.  |
| The university's router forwards a packet based on the destination IP address.    | Network Layer (Layer 3)     | IP                                    | Routers examine destination IP addresses and forward packets to the appropriate next hop toward the destination.       |

# Task 4.2 – TCP vs UDP Selection

## 4.2(a)

The communication between the SARS application server and the database server should use **TCP**.

TCP guarantees reliable, ordered, and error-checked delivery of data. Since student marks are critical data, TCP ensures that no records are lost, duplicated, or received out of order.

---

## 4.2(b)

The university's live lecture streaming should use **UDP**.

UDP provides low latency and does not retransmit lost packets, making it suitable for real-time video streaming where occasional packet loss is preferable to delays caused by retransmissions.

# Task 4.3 – Cloud Deployment and Service Model Selection

## 4.3(a) Cloud Deployment Model

### Use Case A

**Deployment Model:** Private Cloud

The payroll system contains sensitive employee salary information and must comply with strict data residency requirements. A private cloud provides greater control over security, compliance, and data location.

---

### Use Case B

**Deployment Model:** Public Cloud

The research project only requires computing resources for six weeks. A public cloud provides on-demand resources that can be released after the project, avoiding hardware purchases.

---

### Use Case C

**Deployment Model:** Public Cloud

A public cloud is appropriate because the email and document collaboration platform is managed by the provider and can be accessed over the internet without installing software locally.

---

## 4.3(b) Cloud Service Model

### Use Case A

**Service Model:** IaaS

The university requires full control over the operating system, security configuration, and payroll application while using cloud infrastructure.

---

### Use Case B

**Service Model:** IaaS

The research team needs virtual machines with configurable CPU, memory, and storage for high-performance computing workloads.

---

### Use Case C

**Service Model:** SaaS

The provider delivers a complete email and collaboration platform that users access through a web browser without managing infrastructure or software.

---

## 4.3(c) Cloud Challenges

### Risk 1

**Challenge:** Data Security and Privacy

**Mitigation:** Encrypt sensitive data, enforce multi-factor authentication, and apply strict access control policies.

---

### Risk 2

**Challenge:** Service Availability

**Mitigation:** Deploy across multiple availability zones or regions and maintain automated backups with failover.

---

### Risk 3

**Challenge:** Vendor Lock-in

**Mitigation:** Use open standards, portable application architectures, and avoid provider-specific APIs whenever possible.

---

## 4.3(d) Encryption at Rest

### Provider-Managed Encryption

**Security Advantage**

The cloud provider automatically manages key generation, rotation, and storage, reducing administrative effort.

**Operational Disadvantage**

The university has limited control over encryption keys and key access auditing.

---

### Customer-Managed Encryption

**Security Advantage**

The university retains complete control over encryption keys using its own Key Management Service (KMS), providing stronger security and auditing capabilities.

**Operational Disadvantage**

The university is responsible for managing, rotating, protecting, and recovering encryption keys.

---

### Recommendation

Customer-managed encryption is recommended because student academic records are highly sensitive and require strong protection and auditability. Maintaining control of the encryption keys allows the university to enforce stricter security policies and meet compliance requirements.

# Task 4.4 – 5G Security Evolution

## 4.4(a)

### Vulnerability 1

**2G Vulnerability:** No mutual authentication between the mobile device and the network.

**3G Improvement:** 3G introduced mutual authentication so both the network and the user verify each other's identity before communication begins.

---

### Vulnerability 2

**2G Vulnerability:** Weak encryption algorithms that could be broken by attackers.

**3G Improvement:** 3G introduced stronger encryption and integrity protection algorithms, making interception and tampering significantly more difficult.

---

## 4.4(b)

The Subscription Concealed Identifier (SUCI) hides the permanent subscriber identity before it is transmitted over the network. This prevents attackers from capturing the subscriber's permanent identity using fake base stations and protects against **IMSI catcher attacks**.

---

## 4.4(c)

### 1. Enhanced Mobile Broadband (eMBB)

Provides very high data rates and increased network capacity for applications such as HD video streaming and virtual reality.

### 2. Ultra-Reliable Low-Latency Communications (URLLC)

Supports applications requiring extremely low latency and high reliability, such as autonomous vehicles and remote surgery.

### 3. Massive Machine-Type Communications (mMTC)

Enables communication among a very large number of IoT devices with low power consumption.

### 4. Network Slicing

Creates multiple virtual networks on the same physical infrastructure so different applications receive customized performance and security.

# Task 4.5 – Network Operating System Choice

## 4.5(a)

A **client-server Network Operating System (NOS)** should be deployed.

A client-server NOS provides centralized authentication, centralized management, and scalable administration for thousands of devices. A peer-to-peer NOS is difficult to manage at this scale because each device manages its own users and resources independently.

---

## 4.5(b)

A client-server NOS provides **centralized authentication** using services such as Active Directory or LDAP. This allows administrators to enforce consistent security policies, role-based access control, and single sign-on across all users and devices, which is essential for a large university network.
