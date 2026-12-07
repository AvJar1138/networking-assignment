# Campus Network Security

A simulated enterprise campus network built with **Containerlab**, **Docker**, **Alpine Linux**, **iptables**, **OWASP Juice Shop**, and **ModSecurity**.

This project implements network segmentation, inter-subnet firewall policies, controlled access to centralized services, and Layer 7 Web Application Firewall protection against SQL Injection attacks.

## 1. Project Overview

The lab simulates a school campus environment divided into four isolated network segments:

| Network | Subnet | Gateway | Purpose |
|---|---|---|---|
| Students | `10.10.10.0/24` | `10.10.10.1` | Student access |
| Faculty | `10.10.20.0/24` | `10.10.20.1` | Academic staff |
| IT Admin | `10.10.30.0/24` | `10.10.30.1` | Network administration |
| Services | `10.10.40.0/24` | `10.10.40.1` | Centralized applications and databases |

All four networks connect through a central Alpine Linux router configured with IP forwarding and an `iptables` firewall.

### Network Architecture
```mermaid

flowchart TD
    S["Student Client<br/>10.10.10.10"]
    F["Faculty Client<br/>10.10.20.10"]
    A["IT Admin Client<br/>10.10.30.10"]

    SS["Student Switch"]
    FS["Faculty Switch"]
    AS["Admin Switch"]
    SVS["Services Switch"]

    R["Central Router / Firewall<br/>Alpine Linux + iptables"]

    W["ModSecurity WAF<br/>10.10.40.80:8080"]
    J["OWASP Juice Shop<br/>10.10.40.81:3000"]
    P["PostgreSQL<br/>10.10.40.100:5432"]

    S --- SS
    F --- FS
    A --- AS

    SS --- R
    FS --- R
    AS --- R

    R --- SVS

    SVS --- W
    SVS --- J
    SVS --- P

    W -->|Backend HTTP| J
```

## 2. Security Policies

The project implements four main security policies.

### Policy 1: Gateway Routing and Stateful Filtering

- IPv4 forwarding is enabled on the central router.
- Each subnet uses the router's `.1` address as its default gateway.
- Connection tracking allows `ESTABLISHED,RELATED` traffic.
- The default policy for the `FORWARD` chain is `DROP`.

### Policy 2: Admin SSH Restrictions

- Only the IT Admin subnet (`10.10.30.0/24`) can initiate SSH connections to other subnets.
- SSH connections initiated from Students, Faculty, and Services are blocked by the central router.

### Policy 3: Web and Database Access Control

**Bulletin Application:**
- Students, Faculty, and IT Admin can access the application through the ModSecurity WAF at `10.10.40.80:8080`.
- Direct access to the Juice Shop backend (`10.10.40.81`) from client subnets is blocked.

**Grading Database:**
- PostgreSQL is available at `10.10.40.100:5432`.
- Faculty and IT Admin are authorized to initiate database connections.
- Student access to PostgreSQL is blocked.

Database credentials:

| Setting | Value |
|---|---|
| Username | `postgres` |
| Password | `postgres` |
| Database | `grading_db` |

### Policy 4: Layer 7 WAF Protection

ModSecurity inspects incoming HTTP requests before forwarding them to OWASP Juice Shop.

Custom rules in `config/modsec-custom.conf` detect SQL Injection patterns.

- Legitimate HTTP requests should return `200 OK`.
- Requests containing SQL Injection patterns should return `403 Forbidden`.

## 3. Repository Structure

```text
networking-assignment/
│
├── README.md
├── lab.clab.yml
│
├── config/
│   └── modsec-custom.conf
│
└── images/
    ├── modsec/
    │   └── Dockerfile
    │
    └── juiceshop/
        └── Dockerfile
```

### Main Components

| File | Description |
|---|---|
| `lab.clab.yml` | Defines the network topology, interfaces, IP addresses, routing, and firewall rules. |
| `config/modsec-custom.conf` | Contains custom ModSecurity rules for SQL Injection detection. |
| `images/modsec/Dockerfile` | Builds the custom ModSecurity WAF image. |
| `images/juiceshop/Dockerfile` | Builds the custom OWASP Juice Shop image. |

## 4. Prerequisites

The following software is required:

- Docker
- Containerlab
- Linux environment with terminal access
- Internet connectivity for downloading base images and building the custom images

The custom Docker images must be built locally before deploying the topology.

## 5. Installation and Deployment

### Step 1: Clone the Repository

```bash
git clone https://github.com/AvJar1138/networking-assignment.git
cd networking-assignment
```

### Step 2: Build the ModSecurity WAF Image

```bash
docker build -t custom-waf:latest ./images/modsec
```

### Step 3: Build the OWASP Juice Shop Image

```bash
docker build -t custom-juiceshop:latest ./images/juiceshop
```

### Step 4: Deploy the Network

```bash
sudo containerlab deploy -t lab.clab.yml
```

Containerlab will create the network nodes and connect them according to the topology definition.

The node startup commands automatically configure network interfaces, IP addresses, routing, and firewall rules.

### Step 5: Verify Deployment

```bash
docker ps
```

The following containers should be running:

- `clab-campus-network-security-router`
- `clab-campus-network-security-sw-student`
- `clab-campus-network-security-sw-faculty`
- `clab-campus-network-security-sw-admin`
- `clab-campus-network-security-sw-services`
- `clab-campus-network-security-student-client`
- `clab-campus-network-security-faculty-client`
- `clab-campus-network-security-admin-client`
- `clab-campus-network-security-waf-proxy`
- `clab-campus-network-security-juiceshop-app`
- `clab-campus-network-security-postgres-db`

## 6. Verification and Testing

The following tests verify the main security requirements of the assignment.

All commands are executed from the Docker host using `docker exec`.

### Test 1: Legitimate Bulletin Web Access

**Objective:** Verify that Students can access the bulletin application through the ModSecurity WAF.

Command:

```bash
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" http://10.10.40.80:8080/
```

Expected result:

```text
200
```

### Test 2: ModSecurity SQL Injection Protection

**Objective:** Verify that ModSecurity detects and blocks SQL Injection attempts.

Command:

```bash
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" "http://10.10.40.80:8080/rest/user/login?email='OR'1'='1"
```

Expected result:

```text
403
```

### Test 3: Authorized Grading Database Access

**Objective:** Verify that Faculty can connect to the PostgreSQL database.

Command:

```bash
docker exec -it clab-campus-network-security-faculty-client nc -zv -w 3 10.10.40.100 5432
```

Expected result:

```text
Connection succeeded
```

The connection should be reported as open.

### Test 4: Unauthorized Grading Database Access

**Objective:** Verify that Students cannot connect to PostgreSQL.

Command:

```bash
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 5432
```

Expected result:

```text
Connection timed out
```

The firewall should drop the connection attempt.

### Test 5: Authorized SSH Privilege Validation

**Objective:** Verify that IT Admin can initiate SSH traffic toward another subnet.

Command:

```bash
docker exec -it clab-campus-network-security-admin-client nc -zv -w 3 10.10.40.100 22
```

Expected result:

```text
Connection refused
```

The connection is allowed through the router, but PostgreSQL does not provide an SSH service on port 22. Therefore, the destination refuses the connection.

### Test 6: Unauthorized SSH Privilege Restriction

**Objective:** Verify that Students cannot initiate SSH connections toward another subnet.

Command:

```bash
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 22
```

Expected result:

```text
Connection timed out
```

The central router firewall drops the connection attempt.

## 7. Cleanup

To remove the deployed topology and its containers, execute:

```bash
sudo containerlab destroy -t lab.clab.yml
```

This removes the containers and network connections created by Containerlab.

The locally built Docker images remain available and do not need to be rebuilt unless their Dockerfiles or source configurations change.

## 8. Technologies Used

- **Containerlab:** Network topology orchestration.
- **Docker:** Container runtime and custom image building.
- **Alpine Linux:** Lightweight router and Layer 2 switch nodes.
- **iptables:** Layer 3/4 firewall and access control.
- **OWASP ModSecurity CRS:** Web Application Firewall.
- **OWASP Juice Shop:** Web application used as the bulletin application backend.
- **PostgreSQL:** Centralized grading database.

---

**Project:** Campus Network Security  
**Repository:** https://github.com/AvJar1138/networking-assignment
