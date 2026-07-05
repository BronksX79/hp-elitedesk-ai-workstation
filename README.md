🧠 HP EliteDesk 800 G2 → AI Workstation
🎯 Project Goal

Transform an HP EliteDesk 800 G2 Small Form Factor system into a budget-constrained local AI workstation through staged hardware upgrades, compatibility research, and incremental system redesign.

🧭 Overview

This project documents the evolution of a legacy OEM office desktop into a GPU-enabled AI experimentation system.

The system was upgraded in stages due to financial constraints and hardware compatibility limitations. The process combined hardware migration, troubleshooting, and local AI software experimentation.

🖥️ System Evolution
Original System
HP EliteDesk 800 G2 SFF
Intel i5-6500
16GB DDR4 RAM
256GB SSD
OEM proprietary power + case design constraints
Final System
Intel i7-6700 CPU
32GB DDR4 RAM
NVIDIA RTX 3060 12GB GPU
Mixed storage:
SATA SSD
NVMe SSD (via adapters/enclosures)
ATX mid-tower case conversion (Kolink Unity Meshbay)
MSI 650W PSU
Multiple adapters bridging OEM → ATX ecosystem
⚙️ Upgrade Phases
⚙️ Phase 1 — Capability Exploration

Focus: validating AI workloads on existing hardware

RAM upgrade
CPU upgrade (i7-6700)
128GB NVMe SSD added (initial experimentation)
System cloning and storage testing
Local AI software experimentation:
LM Studio
Ollama
AnythingLLM

Outcome:
Confirmed feasibility of running local AI workloads, but revealed hardware and storage limitations.

🧱 Phase 2 — Architecture Migration & Constraint Resolution

Focus: moving from OEM system to ATX-based architecture

PSU compatibility failure (incorrect HP adapter cable)
Temporary reuse of OEM PSU for system validation
Case migration (SFF → ATX mid-tower)
Front USB header incompatibility
GPU clearance blocking motherboard header access
M.2 SATA vs NVMe compatibility discovery
PCIe NVMe adapter testing
Introduction of adapter ecosystem:
power adapters
USB header extensions
NVMe enclosures
fan hub / splitter solutions
Cable routing and physical layout constraints resolved iteratively

Outcome:
OEM limitations isolated and system successfully transitioned into ATX environment.

🚀 Phase 3 — Compute Finalisation + AI Stack

Focus: final performance capability + AI workflow build-out

NVIDIA RTX 3060 12GB installed
System transitioned into GPU-accelerated AI workstation
AI / Creative Stack (Experimental)
Fooocus (image generation)
ACE-Split 1.5 (audio/music generation via Pinokio)
Voicebox (AI narration / voice cloning experimentation)
Hermes Agent Desktop (agent workflow experimentation)
Emerging Workflow
AI-assisted novel writing pipeline
Image generation for storytelling assets
Experimental narration pipeline
Local LLM orchestration (Ollama / AnythingLLM foundation)
🧩 Key Engineering Challenges
Proprietary HP motherboard power delivery system
Incorrect HP power adapter generation mismatch (G1 vs G2 issue)
PSU incompatibility during migration phase
Temporary reversion to OEM PSU for diagnostics
Case migration physical constraints (SFF → ATX)
GPU blocking motherboard header access
Front USB header incompatibility
Storage protocol confusion (M.2 SATA vs NVMe)
PCIe NVMe adapter limitations
Cable routing and airflow constraints
🤖 AI-Assisted Planning Context

AI tools were used during early planning:

ChatGPT
Claude
Chrome AI mode

They assisted with:

initial upgrade planning
compatibility research
performance estimation

However, low-level hardware distinctions (especially storage protocols and OEM power constraints) were not fully surfaced until physical testing.

🧠 Key Lessons Learned
M.2 describes a physical form factor, not a storage protocol
OEM systems often use proprietary power delivery designs
Hardware integration issues frequently appear at system boundaries, not at component selection stage
Physical constraints (GPU clearance, headers) are critical design factors
Temporary rollback to known-good hardware is a valid debugging strategy
AI tools assist planning but do not guarantee low-level hardware correctness
🚀 Outcome

A fully upgraded, GPU-enabled AI workstation built from a legacy OEM system, capable of running local AI workloads and supporting experimental generative AI workflows.
