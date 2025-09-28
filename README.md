# Local Network Port Scan Analysis

## Overview
This repository contains the artifacts and results of a basic security scan performed on a local network. The purpose of the scan was to identify active hosts and discover open TCP ports that could represent potential security vulnerabilities. Only perform scans on networks and devices you own or where you have explicit authorization.

---

## Scan Details
- **Target Network:** `192.168.1.0/24`
- **Scan Type:** TCP SYN Scan (`-sS`)
- **Timing Template:** Aggressive (`-T4`)
- **Port Range:** All TCP ports (`-p-`)
- **Additional Flags (example):** `-Pn` (skip host discovery), `-sV` (version detection), `-O` (OS detection)

**Example Nmap command:**
```bash
nmap -sS -T4 -p- 192.168.1.0/24
