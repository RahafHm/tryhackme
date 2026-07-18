# SOC Fundamentals - TryHackMe Write-up

## 📖 Overview
This room provides a foundational look at the Security Operations Center (SOC). It covers the core mission of SOC teams—**Detection and Response**—and explores the three essential pillars that enable a mature security environment: **People, Process, and Technology**.

## 🛡️ Core Concepts
*   **SOC Pillars:** 
    *   **People:** The analysts and security professionals who monitor and respond.
    *   **Process:** The standard operating procedures (SOPs) and workflows followed during an incident.
    *   **Technology:** The tools (e.g., SIEM) used to collect data and detect threats.
*   **Detection & Response:** Understanding that a SOC's primary duty is to detect potential security threats and respond to them efficiently to minimize impact.

## 💻 Practical Exercise: Incident Investigation
In this lab, I stepped into the role of a **Level 1 SOC Analyst** to investigate a "Port Scanning" alert triggered in the SIEM solution.

### Scenario Analysis:
*   **Trigger:** A "Port Scanning" activity alert was observed on the network.
*   **Investigation Findings:** 
    *   **Action:** Conducted a deep dive into the logs associated with the alert.
    *   **Context:** Cross-referenced the alert with internal notifications. The vulnerability assessment team had previously authorized port scanning activities originating from host `10.0.0.8`.
*   **Outcome:** 
    *   Determined the alert to be a **False Positive** (an intended activity by internal teams, not a malicious incident).
    *   Successfully closed the alert and documented the findings.

### Lessons Learned:
This exercise reinforced the critical importance of **context** in cybersecurity. A technically correct alert (port scanning *did* occur) can still be a false positive when viewed against an organization's internal operational schedule. Documentation and communication between teams are as vital as the technical investigation itself.

---
[Back to main Repository](../README.md)
