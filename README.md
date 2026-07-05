# HP EliteDesk 800 G2 → AI Workstation

## 🎯 Project Goal
Transform an HP EliteDesk 800 G2 Small Form Factor system into a budget-constrained local AI workstation through staged hardware upgrades, compatibility research, and incremental system redesign.

---

## 🧭 Overview
This project documents the evolution of a legacy OEM office desktop into a GPU-enabled AI experimentation system.

The system was upgraded in stages due to financial constraints and hardware compatibility limitations.

---

## 🖥️ System Evolution

### Original System
- HP EliteDesk 800 G2 SFF  
- Intel i5-6500  
- 16GB DDR4 RAM  
- 256GB SSD  
- OEM proprietary power + case constraints  

---

### Final System
- Intel i7-6700 CPU  
- 32GB DDR4 RAM  
- NVIDIA RTX 3060 12GB GPU  
- SATA + NVMe storage (via adapters)  
- ATX mid-tower case conversion  
- MSI 650W PSU  

---

## ⚙️ Phase 1 — Capability Exploration
- RAM upgrade  
- CPU upgrade (i7-6700)  
- 128GB NVMe SSD testing  
- Local AI tools:
  - LM Studio  
  - Ollama  
  - AnythingLLM  

---

## 🧱 Phase 2 — Architecture Migration
- PSU adapter failure (HP compatibility issue)
- OEM PSU temporary reuse
- Case migration (SFF → ATX)
- USB header incompatibility
- GPU clearance constraints
- M.2 SATA vs NVMe discovery
- PCIe adapter testing
- Cable + adapter ecosystem build

---

## 🚀 Phase 3 — AI Compute Stack
- RTX 3060 12GB installed  

### AI Tools
- Fooocus (image generation)
- ACE-Split 1.5 (audio generation)
- Voicebox (AI narration)
- Hermes Agent Desktop (AI workflows)

---

## 🧠 Key Challenges
- Proprietary HP power system
- Incorrect PSU adapter generation mismatch
- Storage protocol confusion (SATA vs NVMe)
- Physical clearance limitations
- Header access blocked by GPU

---

## 🧠 Lessons Learned
- M.2 ≠ NVMe automatically
- OEM systems are not modular by default
- Hardware integration issues appear late in builds
- Physical constraints matter as much as specs
- AI tools help planning but not low-level validation

---

## 🚀 Outcome
A budget-built AI workstation created from a legacy OEM system, capable of running local AI workloads and experimental generative AI pipelines.
