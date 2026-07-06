# Hardware Overview

## Purpose

This document provides an overview of the hardware used in the HP EliteDesk AI Workstation, explaining not only the components installed but also the reasoning behind each upgrade.

The workstation has been upgraded incrementally over time, with each hardware change addressing a specific limitation or enabling new AI workloads.

---

# Original Configuration

| Component    | Specification                                                 |
| ------------ | ------------------------------------------------------------- |
| System       | HP EliteDesk 800 G2 Small Form Factor (SFF)                   |
| CPU          | Intel Core i5-6500                                            |
| Memory       | 16GB DDR4                                                     |
| Storage      | 256GB SATA SSD                                                |
| Graphics     | Integrated graphics (later GT 1030 during AI experimentation) |
| Power Supply | HP OEM ~200W                                                  |
| Chassis      | HP Small Form Factor                                          |

The original system was designed as an office desktop rather than a high-performance workstation. While reliable, its proprietary power supply, compact chassis and limited expansion options made significant upgrades challenging.

---

# Current Configuration

| Component    | Specification                       |
| ------------ | ----------------------------------- |
| CPU          | Intel Core i7-6700                  |
| Memory       | 32GB DDR4                           |
| GPU          | NVIDIA RTX 3060 12GB                |
| Storage      | SATA SSD + NVMe SSD                 |
| Motherboard  | HP EliteDesk 800 G2 OEM motherboard |
| Power Supply | MSI 650W ATX PSU                    |
| Chassis      | Standard ATX Mid-Tower              |

---

# Component Decisions

## CPU

### Intel Core i7-6700

The processor was upgraded from the original Intel Core i5-6500 to increase available processing power while remaining compatible with the existing motherboard.

This provided a worthwhile performance improvement without requiring a complete platform replacement.

---

## Memory

### 32GB DDR4

The original 16GB configuration was adequate for general computing but quickly became restrictive when running local AI models alongside supporting software.

Increasing the system memory provided additional headroom for:

* Local LLM inference
* Multiple AI applications
* Document indexing
* General multitasking

---

## Graphics Card

### NVIDIA RTX 3060 12GB

The graphics card represents the single most significant upgrade in the project.

During research it became clear that GPU memory (VRAM) was the primary limiting factor for many local AI workloads.

Several alternatives were considered before selecting the RTX 3060.

Reasons for choosing this card included:

* 12GB VRAM
* Strong CUDA software support
* Good compatibility with local AI tools
* Widely recommended by the local AI community
* Good balance between cost and capability

Although newer GPUs offer greater performance, the RTX 3060 represented the best value within the project's budget.

---

## Storage

### SATA SSD

The existing SATA SSD was retained for operating system storage and compatibility.

---

### NVMe SSD

NVMe storage was introduced during the project to improve performance when working with larger AI models and datasets.

While implementing this upgrade I discovered the important distinction between:

* M.2 (physical connector)
* NVMe (communication protocol)

Understanding this difference helped resolve compatibility issues encountered during installation.

---

## Power Supply

### MSI 650W ATX Power Supply

Replacing the original HP power supply was essential for supporting the RTX 3060.

Rather than selecting the minimum required wattage, I intentionally chose a higher-capacity power supply.

This decision was made to:

* support future upgrades
* improve long-term flexibility
* avoid replacing the PSU again during later hardware changes

---

## Chassis

### Standard ATX Mid-Tower

The original Small Form Factor chassis imposed several limitations:

* restricted airflow
* limited GPU compatibility
* limited internal space
* proprietary layout

Migrating to a standard ATX case solved these issues while making future maintenance and upgrades significantly easier.

---

# Compatibility Challenges

Throughout the project I encountered several hardware compatibility issues including:

* HP proprietary power connections
* PSU adapter generation mismatch
* GPU physical clearance
* Front USB header interference
* PCIe storage adapter compatibility
* Fan header limitations

Each issue required additional research and influenced later design decisions.

Detailed troubleshooting information is documented separately in **05-problems-and-solutions.md**.

---

# Future Hardware Plans

The workstation remains an active project.

Potential future upgrades include:

* Additional NVMe storage
* Improved cable management
* Further airflow optimisation
* Motherboard and platform upgrade while retaining the existing case and power supply

These upgrades will be documented as the project continues to evolve.
