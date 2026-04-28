
# A Plug-and-Play IoT Security Gateway for SMEs

By [Patrick Kennedy](https://github.com/patrickmkennedy)  
[B.Sc Computer Networks and Systems Management](https://tus.ie/courses/us827/)  
Supervisor: Mark Curtin  
Technological University of the Shannon (TUS)  
Download: [pdf](docs/patrick-kennedy-pi-iot-gateway-image-poster.pdf), [pptx](docs/patrick-kennedy-pi-iot-gateway-image-poster.pptx)  

![poster](docs/patrick-kennedy-pi-iot-gateway-image-poster.png)

## Aims & Objectives

Aim: Build a plug-and-play IoT security gateway for an SME with no IT staff to install safely.

- **Segment** IoT onto a separate Wi-Fi network
- **Detect** common attacks: brute-force, scanning, Mirai
- **Respond and log** automatically without operator intervention
- **Present** a non-technical dashboard
- **Deploy** in under 5 minutes via a wizard

## Introduction

Small and medium sized enterprises increasingly rely on consumer-grade Internet of Things (IoT) devices: smart cameras, plugs, voice assistants and payment terminals. These devices ship with weak default settings and rarely receive firmware updates. Yet they sit on the same network as office computers, servers and payment systems. An IoT device is often the weakest link in an otherwise well-secured network. No matter how sophisticated the rest of the infrastructure, a single compromised device - a cheap smart plug or voice assistant can give an attacker a foothold into the entire business.

Enterprise security appliances exist to address this, but they are too expensive and too complex for an SME without a dedicated IT team.

This project closes that gap with a single Raspberry Pi 5 to segment IoT devices onto their own isolated Wi-Fi network, monitor traffic for threats, and block attackers automatically - with no technical knowledge required to set it up.

> "55% of SMEs have no defined cyber-security strategy." (Sukumar et al., 2023)

## Methodology

1. **Research** - Review: IoT threats, SME security, gateways
2. **Design** - OpenWrt image, two-zone firewall, IPS architecture
3. **Implement** - Pi 5 build script, Snort 3, custom dashboard, wizard
4. **Test** - T1 to T6 across 22 requirements, attacks, load + range
5. **Evaluate** - Map results to FR / NFR / SR. Limitations + future

*Process aligned with ISO/IEC/IEEE 29119; threats per OWASP IoT Top 10 and NIST SP 800-213.*  

## Hardware / €66

| Component | Spec     |    Cost |
|-----------|----------|--------:|
| Pi 5      | 2 GB     |     €35 |
| microSD   | 32GB     |      €8 |
| USB-C PSU | 5V/5A    |     €12 |
| Enclosure | vented   |      €8 |
| Cable     | Cat5e 1m |      €3 |
| **TOTAL** |          | **€66** |

## How It Works / 5 Minutes

1. **Plug in** - Pi to ISP router via Ethernet
2. **Power on** - Pi broadcasts setup network
3. **Configure** - Open 192.168.99.1; set passwords
4. **Done** - IPS runs automatically

## Technology Used

- [OpenWrt](https://openwrt.org)
- [Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Snort 3](https://www.snort.org)
- [nftables](https://www.nftables.org)
- [hostapd](https://w1.fi/hostapd/)
- [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html)
- [LuCI](https://openwrt.org/docs/guide-user/luci/luci.essentials)
- [Cowrie](https://github.com/cowrie/cowrie)

## Start-up Boot Wizard

### Empty Form

![Empty Form](docs/src/images/wizard-empty.png)

The wizard launches automatically the first time you connect. Defaults are clean and the form is empty, ready for input.

---

### Completed Form

![Completed Form](docs/src/images/wizard-complete.png)

Live password complexity validation (green ticks). Submitting writes the config and the gateway is ready. No terminal, no SSH, no LuCI required.

## System Architecture

Gateway sits between the unchanged ISP router and a separate IoT Wi-Fi network. The office network keeps working as before. IoT devices cannot reach the office network or the ISP router; they reach the Internet only through the Pi 5 firewall and IPS.

![System Architecture](docs/src/images/system-architecture.png)

*Gateway sits between the unchanged ISP router and a separate IoT Wi-Fi network. The office network keeps working as before. IoT devices cannot reach the office network or the ISP router; they reach the Internet only through the Pi 5 firewall and IPS*  

Firewall + IPS + AFC2418 latent-rave block + custom dashboard

## Findings

- Sustained 50 Mbit/s - Wi-Fi is the ceiling
- 22 of 22 requirements PASS
- Coverage holds to 20 m, drops beyond
- 100% attack detection across 95,004 alerts

### Threats Detected & Mitigated

| Threat                 |                       |                 | Detection |
|------------------------|-----------------------|----------------:|-----------|
| Default password       | Hydra SSH brute force |   86,803 alerts | DETECTED  |
| Mirai-style port scans | nmap 21 / 2,323       |       +4 alerts | DETECTED  |
| Known-bad user agents  | curl 'busybox'        |      +84 alerts | DETECTED  |
| East-west lateral move | RFC1918 block         | 4 ports dropped | DETECTED  |
| Insecure egress        | Cloud IPs hardcoded   |  FW level block | DETECTED  |

### Throughput: Requested vs Delivered

Sustained 50 Mbit/s, Wi-Fi is the ceiling.

![Throughput chart](docs/src/images/throughput.png)

*Pi 5 delivers requested throughput up to the 2.4 GHz HT20 wireless ceiling.*  

| Requested (Mbit/s) |                   Delivered (Mbit/s) |
|--------------------|-------------------------------------:|
| 1                  |                                  1.0 |
| 5                  |                                  5.0 |
| 10                 |                                 10.0 |
| 25                 |                                 25.0 |
| 50                 |                                 50.0 |
| 100                | 50.5 (2.4 GHz HT20 wireless ceiling) |

### Snort Alert Distribution: 100% Attack Detection

100% attack detection across 95,004 alerts

![Snort Alert Distribution](docs/src/images/snort-alert-distribution.png)

| SID       | Description      |     Alerts |       |
|-----------|------------------|-----------:|------:|
| 1000010   | SSH brute-force  |     94,421 | 99.4% |
| 1000022   | Mirai port probe |        523 |  0.6% |
| 1000030   | busybox UA       |         40 |  0.0% |
| 1000031   | scanner          |         20 |  0.0% |
| **Total** |                  | **95,004** |       |

*All 3 controlled attacks detected; Hydra brute-force generated 99.4% of alerts.*  

### Wireless Range: Pi 5 Built-in Radio

Coverage holds to 20 m, drops beyond.  

![Wireless Range](docs/src/images/wireless-range.png)

*Built-in Pi 5 radio is the limiter; USB Wi-Fi adapter is the upgrade path.*  

### Requirements Traceability: 22 / 22 PASS

22 of 22 requirements pass.  

![Requirements traceability](docs/src/images/requirements-traceability.png)

| Category             |  Pass |
|----------------------|------:|
| Functional (FR)      | 11/11 |
| Non-Functional (NFR) |   6/6 |
| Security (SR)        |   5/5 |

*Two NFR caveats only; neither blocks the design intent*  

## Conclusion

A €66 Pi 5 running custom OpenWrt + Snort 3 successfully segments, detects and responds to IoT-borne threats. All 22 traceable requirements PASS. The first-boot wizard removes the configuration burden that traditionally keeps SMEs from adopting network security tooling.

## Acknowledgements

With thanks to Mark Curtin and the TUS Limerick teaching team.

---
