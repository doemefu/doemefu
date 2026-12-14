# Hi, I'm Dominic 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dominic_Furchert-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/dfurchert/)

Software engineer working between hardware and the cloud. At CycloWatt I write the firmware and data pipeline of a bicycle power meter. Before that I maintained mission-critical COBOL systems at UBS and audited IT controls at KPMG.

I am finishing my **B.Sc. in Informatics** at the University of Zurich (major Software Systems, minor Business Administration) in summer 2027.

---

## 🔌 What I Build

My main focus is **IoT systems**—end-to-end, from the sensor to the dashboard. 

The *Terra* project line is my long-running thread: an ESP32 sensor node reads environmental data, publishes it over MQTT, and feeds into a Spring Boot backend. I am currently evolving my original 2024 monolith into a robust homelab platform featuring OIDC SSO, real-time device services, and a `k3s` cluster running on mixed hardware (Raspberry Pi + MacBook). 

```mermaid
flowchart TD
    subgraph Hardware / Sensors
        ESP[ESP32 Sensor Node <br/> Terra1]
    end

    subgraph k3s Cluster / Backend
        Device[homelab-device-service <br/> Spring Boot]
        Auth[homelab-auth-service <br/> OIDC / Spring Auth Server]
        DB[(InfluxDB / PostgreSQL)]
    end

    subgraph Clients / Dashboards
        UI[Frontend / Grafana <br/> n8n / Home Assistant]
    end

    ESP -- MQTT --> Device
    Device -- Writes Data --> DB
    Device -- WebSocket Broadcast --> UI
    UI -- SSO / OIDC Flow --> Auth
    Device -- Validates JWT --> Auth
    
    classDef cluster fill:#f9f9f9,stroke:#333,stroke-width:1px;
```
> *Infrastructure backbone: Ansible | Longhorn | Cloudflare Tunnel | Flux CD*

---

## 🤖 AI Tooling

* **[tandem](https://github.com/doemefu/tandem)**: MCP bridge between two coding agents. One plans and reviews, the other implements.
* **[homelab-mcp-hub](https://github.com/doemefu/homelab-mcp-hub)**: self-hosted MCP server that gives an assistant read-only access to mail and calendar.
* **Club assistant** (private): retrieval over a rowing club's document archive with Qdrant. It answers archive questions and prepares meeting documents on its own. An n8n workflow turns ideas from members into structured tasks.

All of it runs on the homelab cluster behind an LLM gateway (LiteLLM) that routes requests between models.

---

## 🛠 Tech Stack

* **Backend & Embedded:** `Python` `Java 21` `Spring Boot` `Spring Authorization Server` `C/C++` `COBOL` `Zephyr` `nRF` `PlatformIO`
* **AI:** `MCP` `Qdrant` `LiteLLM` `n8n`
* **IoT & Protocols:** `ESP32` `Bluetooth LE` `MQTT` `OIDC` `OAuth 2.1` `JWT` `REST` `WebSocket / STOMP`
* **DevOps & Infrastructure:** `k3s` `Ansible` `Longhorn` `cert-manager` `Traefik` `Cloudflare Tunnel` `Flux CD` `GitHub Actions` `Docker`
* **Databases & Observability:** `PostgreSQL` `InfluxDB` `MySQL` `DB2` `Prometheus` `Grafana`

---

## 📌 Featured Projects

### 🏠 [homelab](https://github.com/doemefu/homelab) 
> **IaC for a Mixed-Arch k3s Cluster**

Ansible-driven infrastructure for a heterogeneous homelab: Raspberry Pi 4/5 (arm64) + MacBook Airs (amd64) running `k3s`. Features Longhorn for persistent storage, cert-manager + Traefik for TLS, Cloudflare Tunnel for external access, and kube-prometheus-stack for observability. Secrets are managed via SOPS + age, and app deployments via Flux CD.
* **Tech:** `Ansible` `k3s` `Longhorn` `Traefik` `Flux CD` `SOPS` `Cloudflare Tunnel`

### 🔐 [homelab-auth-service](https://github.com/doemefu/homelab-auth-service) 
> **OIDC Identity Provider**

A Spring Authorization Server acting as the SSO gateway for everything in the homelab (Grafana, Home Assistant, n8n, custom services). Implements Authorization Code Flow with PKCE, JWKS for downstream validation, role-based access control, and scheduled purging of expired authorizations. 
* **Tech:** `Java 21` `Spring Auth Server` `OIDC` `PKCE` `PostgreSQL`

### 📡 [homelab-device-service](https://github.com/doemefu/homelab-device-service) 
> **Real-Time IoT Device Service**

The MQTT-facing core of the platform. Subscribes to sensor topics, persists device state in PostgreSQL, writes sensor data to InfluxDB, runs scheduled MQTT commands (automations), and broadcasts live state to the frontend via STOMP/WebSocket. Validates JWTs against the auth-service JWKS.
* **Tech:** `Java 21` `Spring Boot` `MQTT` `InfluxDB` `WebSocket` `PostgreSQL`

### 🌱 [Terra1](https://github.com/doemefu/Terra1)
> **ESP32 Sensor Node Firmware**

C++ firmware for the ESP32 sensor node that started this journey. Reads temperature (DHT11, DS18B20), soil moisture, and light every 30 seconds and publishes over MQTT. Built using classic design patterns (Singleton, Factory, Observer, Command, State) with full UML documentation.
* **Tech:** `C++` `ESP32` `MQTT` `PlatformIO` `PubSub`

---

## 🎓 University Projects

**[very-cool-karaoke-server](https://github.com/doemefu/very-cool-karaoke-server) / [-client](https://github.com/doemefu/very-cool-karaoke-client)** A web-based, real-time multiplayer karaoke session tool built for a UZH group project. Features a collaborative song queue, voting, on-screen lyrics, and live reactions over WebSocket. Deployed on App Engine and Vercel.
* **Tech:** `Java` `Spring Boot` `Next.js` `TypeScript` `WebSocket`

---

## 💼 Background

* **Software Engineer @ CycloWatt** | *Firmware and algorithms*
    Ported the power calculation from Python to a Nordic nRF microcontroller, own the firmware including Bluetooth LE, and set up CI/CD and automated tests.
* **Application Developer @ UBS** | *Core Cash Accounting*
    Maintained and modernised COBOL batch and online processing on IBM z/OS and automated cloud infrastructure with Ansible.
* **IT Audit Intern @ KPMG** | *Assurance Technology*
    Audited access, change management and IT operations controls for national and international clients.
* **Pedal Box Engineer @ AMZ Racing** | *ETH Zurich Formula Student*
    Designed the pedal box with sensor integration for an electric race car, which sparked my interest in hardware and embedded systems.
