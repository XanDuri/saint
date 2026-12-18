<h1 align="center">🐧 SAINT</h1>

<p align="center">
  <b>S</b>ecurity <b>A</b>nalyst <b>I</b>ncident-response <b>N</b>etwork <b>T</b>oolkit —
  a from-scratch <b>blue-team Linux distribution</b> built on Arch.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/base-Arch_Linux-1793D1?style=flat&logo=archlinux&logoColor=white" alt="Arch"/>
  <img src="https://img.shields.io/badge/session-Hyprland-58E1FF?style=flat" alt="Hyprland"/>
  <img src="https://img.shields.io/badge/disk-LUKS_encrypted-C8202F?style=flat" alt="LUKS"/>
  <img src="https://img.shields.io/badge/focus-DFIR_%2F_blue--team-2ea44f?style=flat" alt="Blue team"/>
  <img src="https://img.shields.io/badge/version-0.2-555?style=flat" alt="v0.2"/>
</p>

---

## 📖 What is SAINT?

SAINT is my own **defensive-security Linux distribution** — an opinionated Arch build that boots
straight into a working **DFIR and threat-monitoring workbench**. Where most security distros lean
offensive (Kali, Parrot), SAINT is built for the **blue team**: detection, forensics, log and
packet analysis, and incident response.

I built it from the bootloader up to understand the full stack — disk encryption, drivers, the
Wayland session and the tooling — not just to use someone else's image. It's inspired by the
minimal, scripted philosophy of Omarchy.

---

## 🧰 What's inside (DFIR toolkit, out of the box)

| Area | Tools |
| --- | --- |
| Packet / network | **Wireshark**, **Suricata** |
| Host & memory forensics | **Volatility**, **Sysmon for Linux** |
| Detection / rules | **YARA**, **Wazuh agent** |
| Credentials / hashes | **hashcat** |

---

## ✨ Features

- 🔐 **Encrypted install** — full-disk LUKS from the start.
- 🪟 **Hyprland** Wayland session with NVIDIA drivers configured — the whole stack from bootloader to desktop.
- ⚙️ **Automated installer** — a single **idempotent Bash script** with error handling, so a rebuild is repeatable.
- 🎨 Custom **Plymouth boot splash** and a system **dashboard**.
- 📚 Documented — `README`, `CHANGELOG`.

---

## 🚀 Status & roadmap

Current release: **v0.2**.

- [x] Base encrypted Arch + Hyprland session
- [x] Core DFIR toolkit pre-installed
- [x] Idempotent Bash installer
- [ ] Split the installer into modules (base / desktop / tooling)
- [ ] Pre-loaded Wazuh/Suricata/YARA starter rulesets
- [ ] ISO build

---

## 📦 Download

The built image is published under **[Releases](../../releases)** as `saint-<version>.zip`
*(large binary — kept out of the repo tree so the source stays browsable).*

> ⚠️ For lab, research and learning use. Test in a VM first.

---

## 📸 Screenshots

*(add a shot of the desktop / boot splash / dashboard here — `docs/img/`)*

---

## 📄 License

See [`LICENSE`](LICENSE).
