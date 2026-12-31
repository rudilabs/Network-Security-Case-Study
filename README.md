# Network Security Case Study — SomeTelco

A breach scenario analysis and secure network redesign for a fictional telecommunications company. It shows how network segmentation and defence in depth contain an attack that a flat network let run wide open.

**Live case study → https://rudilabs.github.io/Network-Security-Case-Study/**

**Target role:** IT Support / Systems Administration, moving into Cyber Security (SOC / Security Analyst)

---

## What this is

SomeTelco suffered a ransomware incident: an attacker reached sensitive servers because the network was flat, with no internal boundaries. This case study redesigns the network around trust zones, firewall boundaries and least-privilege access, so a single intrusion is contained instead of total.

## What it demonstrates

- Network segmentation and trust-zone design
- Defence in depth (layered firewalls, IDS/IPS, encryption)
- Identity and access management / zero-trust direction
- Secure remote access (VPN + MFA)
- Security architecture reasoning, documented for a non-expert reader

## Architecture

Five trust zones, from untrusted (internet) to restricted (customer data), each separated by a deny-by-default firewall. The live page has the full walk-through and an interactive topology diagram that switches between light and dark.

## Note

Analytical case study based on a fictional company. No real client or organisational data is used.

---

**Richard Berry** · [github.com/rudilabs](https://github.com/rudilabs)
