# Project History

## From Office PC to AI Workstation

This project documents the transformation of an HP EliteDesk 800 G2 Small Form Factor (SFF) desktop into a dedicated workstation for running local AI models and experimenting with self-hosted AI tools.

The project was not planned as a complete rebuild from the beginning. Instead, it evolved over time as new requirements emerged, hardware limitations became apparent, and my understanding of local AI continued to grow.

Rather than replacing the entire system with new hardware, I chose to upgrade and repurpose an existing business desktop. This approach allowed me to learn through incremental improvements while working within a limited budget.

---

## Where It Started

The HP EliteDesk 800 G2 originally served as a general-purpose home computer. At one stage it was upgraded with the intention of playing games such as *EVE Online*, although its hardware limitations prevented it from becoming a capable gaming machine.

As my interests shifted towards artificial intelligence, the machine took on a new role.

Initially I experimented with cloud-based AI services, but I became increasingly frustrated by usage limits, token restrictions and content filtering. My long-term goal was to develop AI-assisted creative workflows, including an AI-driven narrative RPG, and I wanted complete control over the models, data and software I used.

Running models locally became the logical next step.

---

## Discovering the Limitations

My first experiments with local AI were carried out using the existing hardware.

These experiments quickly demonstrated that running modern language models was fundamentally different from traditional desktop workloads.

Through research and practical testing I learned that GPU memory (VRAM) was often a more significant limitation than raw GPU processing power. When a model exceeded the available VRAM, inference performance dropped dramatically as data spilled into system memory.

This understanding fundamentally changed the direction of the project.

At the same time, the physical limitations of the HP Small Form Factor platform became increasingly apparent:

* Limited internal space
* Approximately 200W proprietary power supply
* Restricted airflow
* Limited GPU compatibility
* HP-specific connectors and hardware

Each limitation forced new design decisions.

---

## Research Before Purchasing

One principle guided the entire project:

**Research before spending money.**

Before purchasing major components I compared documentation, community discussions, YouTube demonstrations and advice from multiple AI models.

I began referring to this collection of different AI assistants as my **AI Council**. Rather than accepting the first recommendation I received, I compared multiple perspectives before making a final decision myself.

This approach helped reduce unnecessary purchases and improved my understanding of the trade-offs involved.

---

## Choosing the Upgrade Path

Several possible upgrade paths were considered.

A low-profile GPU would have allowed the system to remain in its original chassis, but available models offered insufficient VRAM for the AI workloads I wanted to explore.

AMD graphics cards were also investigated, but NVIDIA's CUDA ecosystem offered broader compatibility with the software I intended to use.

Eventually I decided that continuing to work within the physical constraints of the Small Form Factor case would limit future expansion.

Instead of modifying the existing chassis or attempting complex external GPU solutions, I chose to migrate the system into a standard ATX mid-tower case with a higher-capacity power supply.

Although this required considerably more work, it created a platform that could continue evolving rather than reaching another hardware dead end.

---

## Building Through Iteration

The workstation was never assembled in a single weekend.

It developed gradually through a series of upgrades, experiments and corrections.

Along the way I encountered challenges including:

* proprietary HP power connections
* incompatible PSU adapter cables
* confusion between M.2 storage and NVMe protocols
* PCIe storage adapter compatibility
* GPU clearance issues
* front-panel USB header interference
* BIOS configuration
* clean driver installation using DDU
* staged hardware testing before final assembly

Some components had to be reordered.

Some plans changed completely.

Some mistakes only became visible after new hardware arrived.

Rather than treating these setbacks as failures, I used them as opportunities to understand the underlying causes before moving forward.

---

## Current Status

The workstation is now fully operational as a local AI development platform.

Its current configuration includes:

* Intel Core i7-6700
* 32GB DDR4 memory
* NVIDIA RTX 3060 12GB
* Mixed SATA and NVMe storage
* Standard ATX mid-tower chassis
* MSI 650W power supply

It currently hosts a range of local AI applications, while the detailed software stack, workflows and experimentation are documented separately in the **ai-homelab** repository.

Although the workstation is fully functional, the project remains active.

Future improvements include refining cable management, completing front-panel USB routing, improving airflow and continuing to document both the technical decisions and lessons learned throughout the build.

---

## Purpose of This Repository

This repository is intended to document more than the finished workstation.

It records the research, decisions, mistakes, troubleshooting and incremental improvements that transformed a second-hand office computer into a practical platform for self-hosted AI.

My goal is not simply to showcase completed hardware, but to demonstrate how I approached technical problems, evaluated alternatives and documented the learning process throughout the project.
