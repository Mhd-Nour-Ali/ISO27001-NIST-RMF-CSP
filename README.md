# 🛡️ Cloud Service Provider Security & Risk Management

A practical case study applying **ISO/IEC 27001:2022**, **NIST RMF**, and **NIST SP 800-53 Rev. 5** to **PhotoLink Solutions**, a mid-sized Cloud Service Provider (CSP).

**Author:** Muhammad Nour Ali  
**Date:** August 2026

---

## 📄 Contents

* `ISOIEC27001_NISTRMF_NIST53.pdf` — Full 33-page technical report.

---

## 🔍 Overview

1. **ISO/IEC 27001:2022 (Clauses 4–10)**  
   Establishes the organizational ISMS, scope (data centers, hypervisors, storage, NOC/SOC), 5×5 risk register (15 identified risks), KPIs (e.g., 99.99% uptime, 72-hour critical patching), and continual improvement cycles.

2. **NIST Risk Management Framework (RMF)**  
   Applies all 6 RMF steps across 8 cloud systems (`SYS-01`–`SYS-08`), focusing on **`SYS-03` (Hypervisor Infrastructure)**: categorization (High impact), phased control implementation (Waves 1–4), assessment, authorization package (SSP, SAR, POA&M), and continuous monitoring.

3. **NIST SP 800-53 Rev. 5 — Control PE-3 (Physical Access Control)**  
   Mitigates **R1 (Hypervisor Compromise)** via MFA physical entry (RFID + PIN + iris scan), escorted visitor controls, 24×7 CCTV, locked server racks, and quarterly CISO access reviews.