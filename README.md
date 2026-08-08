<p align="center">
  <img src="assets/red-team-village.png" alt="Red Team Village" width="220">
</p>

<h1 align="center">DPAPI Is Not a Boundary</h1>

<p align="center">
  <strong>A Full Infostealer Kill Chain Operators Can Replicate</strong><br>
  Workshop — Red Team Village
</p>

<p align="center">
  <a href="#lab-guide"><img src="https://img.shields.io/badge/Lab%20Guide-Step%20by%20Step-red?style=flat-square" alt="Lab Guide"></a>
  <a href="slides/DPAPI-Is-Not-a-Boundary-RTV-2026.pdf"><img src="https://img.shields.io/badge/Slides-PDF-orange?style=flat-square" alt="Slides"></a>
  <img src="https://img.shields.io/badge/Target-Windows%2011%2021H2-blue?style=flat-square" alt="Target">
  <img src="https://img.shields.io/badge/Tooling-100%25%20Open%20Source-brightgreen?style=flat-square" alt="Tooling">
  <img src="https://img.shields.io/badge/Zero--Days-None-lightgrey?style=flat-square" alt="No zero-days">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License: MIT"></a>
</p>

---

## About This Workshop

A complete infostealer kill chain executed end to end against **Windows 11 21H2 running default UAC** — from initial HTA delivery to SYSTEM, LSASS, and the offline decryption of browser credentials harvested earlier in the same session.

Everything here runs with **open-source tooling**. No zero-days. No commercial C2.

The point is not that any single step is novel. The point is the **close-loop**: a single user-context session produces both the DPAPI-encrypted loot *and* the master key that unlocks it. DPAPI protects data at rest against another user — it does not protect against an operator who already owns the host.

**Presented by [Filipi Pires](https://github.com/filipi86)**
Head of Technical Advocacy at [SCYTHE](https://scythe.io) · Founder and CEO at [CROSS-INTEL](https://cross-intel.com)

---

## Materials

| | |
|---|---|
| **[Lab Guide → LAB_GUIDE.md](LAB_GUIDE.md)** | Full step-by-step walkthrough. Every command is meant to be run live — copy each block, run it in order, and confirm the expected result before moving on. |
| **[Slides → PDF](slides/DPAPI-Is-Not-a-Boundary-RTV-2026.pdf)** | The workshop deck as presented at Red Team Village. |

## Lab Guide

### Kill Chain

| Stage | What happens | Key takeaway |
|---|---|---|
| **1** | HTA delivery and Meterpreter session | Trusted local app path bypasses browser download controls |
| **2** | Browser credential extraction (Chrome / Edge) | Loot is DPAPI-encrypted — collect it now, decrypt it later |
| **3** | Keylogging inside `explorer.exe` memory | No disk write, nothing for signature AV to scan |
| **4** | UAC bypass via `fodhelper`, SYSTEM via Named Pipe Impersonation | UAC Default is not a security boundary |
| **5** | Kiwi / LSASS / SAM / LSA secrets, `DPAPI_SYSTEM` | **The close-loop** — the key that decrypts Stage 2 |
| **Bonus** | Credential Manager, RDP / TERMSRV, WiFi profiles | The blast radius is the whole host, not just the browser |
| **Debrief** | Detection map on default Windows 11 | What fires, what does not, and why |

---

## Lab Topology

```
┌─────────────────────────────┐         ┌─────────────────────────────┐
│  Attacker — Kali Linux      │  ────>  │  Target — Windows 11 21H2   │
│  172.16.146.203             │         │  Build 22000, WINDEV2204EVAL│
│                             │  <────  │  172.16.146.243             │
│  msfvenom · Metasploit      │         │  Default UAC · No EDR       │
│  impacket · Python3         │         │                             │
└─────────────────────────────┘         └─────────────────────────────┘
        Isolated /24 segment · no internet egress
```

> [!IMPORTANT]
> The IP addresses above match the reference lab. **Substitute your own attacker and target IPs** wherever `172.16.146.203` (Kali) or `172.16.146.243` (Windows) appear in the guide.

### Requirements

**Attacker (Kali Linux)**

- `metasploit-framework` (`msfconsole`, `msfvenom`)
- `impacket` (`impacket-dpapi`)
- `python3` (for the HTTP delivery server)

**Target (Windows 11 21H2, Build 22000)**

- Default UAC settings — do not harden it, that is the point
- Chrome and/or Edge with at least one saved credential
- Snapshot the VM before you start, so you can replay the chain

---

## What Actually Matters

- **In-memory beats file AV** — Meterpreter never touches disk.
- **UAC Default is not a boundary** — `fodhelper.exe` auto-elevates silently, no prompt, no user interaction.
- **LSASS is the crown jewel** — one dump breaks every DPAPI store on the host.
- **Detection needs behavior, not signatures** — EID 10 process-access plus PowerShell Script Block logging.

> The kill chain is replayable end to end with open-source tooling. The real question for defenders is whether anything is watching the steps that leave a signal.

---

## Repository Contents

```
.
├── README.md                     # You are here
├── LAB_GUIDE.md                  # Full step-by-step workshop guide
├── LICENSE                       # MIT
├── slides/
│   └── DPAPI-Is-Not-a-Boundary-RTV-2026.pdf
└── assets/
    └── red-team-village.png      # Red Team Village logo
```

---

## Legal & Ethical Notice

> [!WARNING]
> **This material is published for study and research purposes only.**

This content is provided exclusively for **educational study**, **security research**, **authorized security training**, and red team engagements conducted with **explicit written permission** from the system owner.

It is **not** intended for and must not be used in any unauthorized activity. Executing these techniques against systems you do not own or lack authorization to test is **illegal** and may constitute a criminal offense in most jurisdictions. Run everything in an isolated lab environment.

The author, [SCYTHE](https://scythe.io), and [CROSS-INTEL](https://cross-intel.com) assume no liability for misuse. Responsibility for any use of this material rests entirely with the person performing it.

---

## License

Released under the [MIT License](LICENSE) — free to use, adapt, and share, including for training and commercial engagements. Attribution is appreciated.

---

<p align="center">
  <sub>Red Team Village · Workshop Lab Guide · Filipi Pires</sub>
</p>
