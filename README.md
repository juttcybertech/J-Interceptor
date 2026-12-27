# J INTERCEPTOR

<div align="center">

![Technology](https://img.shields.io/badge/Technology-VpnService-blue.svg)
![Network](https://img.shields.io/badge/Network-TCP%20%7C%20UDP-orange.svg)

![WhatsApp](https://img.shields.io/badge/WhatsApp-Call%20Detection-25D366.svg?logo=whatsapp&logoColor=white)
![Tracking](https://img.shields.io/badge/Activity-Night%20Tracking-purple.svg)
![IP Geolocation](https://img.shields.io/badge/IP-GeoLocation-red.svg)
![Architecture](https://img.shields.io/badge/Architecture-NIO-informational.svg)

![Project](https://img.shields.io/badge/Project-Open%20Source-success.svg)
</div>

**Developed by Jutt Cyber Tech**
<img src="Designer.png" width="500" alt="WIFI CRACKER 2.0 Logo">


J Interceptor is an open source Android network traffic monitoring and analysis application built using Android's native `VpnService` API.

It creates a local VPN interface to monitor device network connections and route traffic through a high performance, non-blocking Java NIO based TUN forwarder.

J Interceptor provides real time network visibility, application level traffic identification, connection analysis, VoIP activity detection, IP geolocation, and session logging directly from your Android device.

The project is developed for Android developers, cybersecurity researchers, network engineers, and security professionals who want to understand and analyze mobile network activity.

---

## Features

* **High Speed NIO Traffic Forwarding:**
  * Non-blocking TCP/UDP forwarding architecture.
  * Uses `VpnService.protect()` to prevent VPN routing loops.
  * TCP optimization with `TCP_NODELAY`.
  * Pooled buffers for efficient memory management.
  * Split tunneling with a **Bypass Apps** feature.

* **Application Level Traffic Filtering:**
  * Identify network connections associated with installed applications.
  * Uses `ConnectivityManager.getConnectionOwnerUid()` for UID based connection identification.
  * Filter and analyze traffic by individual applications.

* **WhatsApp / VoIP Call Detection:**
  * Detects and highlights UDP traffic associated with VoIP activity.
  * Displays call related packet indicators (`📞 CALL`).
  * Classifies potential direct P2P connections and Meta/WhatsApp TURN relay traffic.
  * Identifies relevant Meta network traffic using ASN information (`AS32934`).
  * Generates system notifications for detected call related activity.

* **On Demand IP Geolocation:**
  * Retrieve destination IP information over HTTPS.
  * Displays:
    * Country
    * City
    * ISP
    * Organization
    * Autonomous System Number (ASN)
    * Timezone
    * Geographic coordinates
  * Retrieve location information when selecting a packet.

* **Night Activity Tracker:**
  * Monitor application level network activity during configurable night hours.
  * Default tracking period: `22:00 – 06:00`.
  * Track individual application connections.
  * Monitor data consumption.
  * View hourly network activity.

* **Session File Logging:**
  * Save captured network activity to device storage.
  * Asynchronous logging architecture.
  * Maintain session based packet records.
  * Reduce interference with real time traffic processing.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Android VpnService | Local VPN interface |
| Java NIO | Non-blocking network I/O |
| TUN Interface | Virtual network traffic interface |
| TCP / UDP | Network traffic handling |
| ConnectivityManager | Application-level connection identification |
| HTTPS | IP geolocation requests |
| Android Notifications | Call activity alerts |
| Background Processing | Asynchronous session logging |

---

## How It Works

1. **VPN Initialization:** Android's `VpnService` establishes a local VPN interface.
2. **Traffic Interception:** Device network traffic is routed through the virtual TUN interface.
3. **Traffic Processing:** The NIO based forwarding engine processes network traffic.
4. **Application Identification:** Connection information is associated with application UIDs where supported.
5. **Traffic Analysis:** The application classifies connections and identifies relevant UDP/VoIP activity.
6. **Forwarding:** Traffic is forwarded while maintaining normal network connectivity.
7. **Session Logging:** Network activity is asynchronously recorded for later analysis.

---

## Open Source

J Interceptor is an open source project developed under **Jutt Cyber Tech**.

The project is intended to support developers and cybersecurity researchers who want to study Android network monitoring, VPN based traffic processing, and mobile network analysis.

Contributions, code reviews, bug reports, and technical improvements are welcome.

Developers can explore the source code, understand its architecture, identify issues, and contribute improvements to the project.

---

## Privacy & Security

* Uses Android's native `VpnService` permission mechanism.
* Requires explicit user authorization to establish the VPN.
* Processes traffic locally through the application's VPN service.
* Uses HTTPS for on-demand IP geolocation requests.
* Does not automatically decrypt HTTPS application content.
* Network forwarding and logging are separate operations.

---

## Compatibility

J Interceptor is designed for Android devices supporting Android's `VpnService` API.

Actual functionality depends on Android version, device restrictions, network configuration, and application permissions.

---

## Disclaimer

J Interceptor is developed for educational, diagnostic, network monitoring, and authorized cybersecurity research purposes.

Users must only monitor devices and network traffic they own or are explicitly authorized to analyze.

The application does not guarantee identification of every VoIP call or network connection. Traffic classification is based on available network metadata and may produce false positives.

---

## Developer

**Jutt Cyber Tech**

Open source software development, cybersecurity research, and Android application development.
