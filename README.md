<a id="top"></a>

<p align="center">
  <a href="#top"><img src="assets/hero.svg" width="100%" alt="Batuhan Elitok — FPGA, Post-Quantum Hardware Cryptography & Local AI Tooling (MCP)"></a>
</p>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/Hardware-Cryptography/actions/workflows/ci.yml/badge.svg" alt="Hardware Cryptography CI"></a>
  <a href="https://github.com/batuhan-elitok/PolyOffice-Studio/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/PolyOffice-Studio/actions/workflows/ci.yml/badge.svg" alt="PolyOffice Studio CI"></a>
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml/badge.svg" alt="Second Brain CI"></a>
  <a href="https://www.linkedin.com/in/batuhan-elitok-9b352041b/"><img src="https://img.shields.io/badge/LinkedIn-Profile-0D1117?style=flat&labelColor=161B22&color=0284C7" alt="LinkedIn"></a>
  <a href="https://www.subuasic.org/"><img src="https://img.shields.io/badge/SUBÜ%20ASIC-subuasic.org-0D1117?style=flat&labelColor=161B22&color=0D9488" alt="SUBÜ ASIC Website"></a>
</p>

Computer Engineering student at **Sakarya University of Applied Sciences (SUBÜ)** and management team member at [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Chip Design & Edge AI Community). I design and verify FPGA/ASIC hardware cryptography cores for post-quantum security alongside zero-dependency local AI developer tooling and community web platforms.

---

## Chip Design

### Hardware Cryptography · [`Hardware-Cryptography`](https://github.com/batuhan-elitok/Hardware-Cryptography)

<sub>Click any card below to inspect the RTL core, verification suite, and Vivado post-route reports.</sub>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ML_DSA_87"><img src="assets/card_mldsa87.svg" width="48%" alt="ML-DSA-87 FIPS 204 — 11,839 LUTs, 2 DSPs at 100 MHz on Basys 3"></a>
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PolyCrypto"><img src="assets/card_polycrypto.svg" width="48%" alt="PolyCrypto ML-KEM-1024 — 10,942 LUTs at 100 MHz on Basys 3"></a>
</p>
<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PQC_Hybrid_CNSA2"><img src="assets/card_pqc_hybrid.svg" width="48%" alt="PQC Hybrid CNSA 2.0 — ML-KEM-1024 coupled to AES-256-GCM at 100 MHz"></a>
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography"><img src="assets/card_aead_cores.svg" width="48%" alt="AEAD & Pipelined Cores — AES-256-GCM, AES-128 Pipelined, ChaCha20-Poly1305"></a>
</p>

| Core / System | Architecture | Verification & Post-Route PPA |
|---|---|---|
| [**ML-DSA-87 (FIPS 204)**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ML_DSA_87) | CNSA 2.0 / NIST Level 5 unified BRAM signature engine (KeyGen, Sign, Verify), 2-DSP Solinas multiplier, AXI4-Lite/Stream + C11 HAL & USB-UART bitstream | XSim/Icarus (10/10) · SymbiYosys Formal · ACVP · OpenSSL 3.5+ · Basys 3 (**11,839 LUTs @ 100 MHz**, WNS `+0.418 ns`, 2 DSP, 0 DRC) |
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PolyCrypto) | NIST FIPS 203 unified BRAM engine (KeyGen, Encaps, Decaps), 4-stage Barrett pipeline, AXI4-Lite/Stream + 32-bit DMA + C11 HAL & parallel zeroization | XSim/Icarus (12/12) · SymbiYosys Formal · ACVP · OpenSSL 3.5.4 · Basys 3 (**10,942 LUTs @ 100 MHz**, 0.264 W) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PQC_Hybrid_CNSA2) | `ML-KEM-1024 + AES-256-GCM` coupled over an isolated 256-bit internal key channel with `sys_zeroize` & USB-UART board wrapper | Core + UART XSim (14/14) · Basys 3 (**14,220 LUTs @ 100 MHz**, 0.295 W) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/AES-256-GCM) | 14-round AES-256 + Radix-16 GHASH, 128-bit AXI-Stream & constant-time tag verify | OpenSSL 3.5.4 · NIST KAT · XSim · Basys 3 (**2,476 LUTs @ 100 MHz**) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20-stage fully pipelined AES-128 accelerator with AXI-Stream & FIFO flow control | XSim (4/4) · Kintex-7 OOC (**2,493 LUTs @ 100 MHz**, 12.8 Gbit/s peak) |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ChaCha20_Poly1305) | RFC 8439 FPGA AEAD core with Basys 3 UART top-level wrapper | XSim (11/11) · Golden Model (6/6) · Basys 3 Full-System (**6,646 LUTs @ 75 MHz**) |

---

## AI Tooling & Agent Systems

### Multi-Provider Local AI Desktop Workspace · [`PolyOffice-Studio`](https://github.com/batuhan-elitok/PolyOffice-Studio)

<p align="center">
  <a href="https://github.com/batuhan-elitok/PolyOffice-Studio"><img src="assets/card_polyoffice_studio_wide.svg" width="100%" alt="PolyOffice Studio — Local-first, zero-dependency multi-AI desktop workspace for Windows"></a>
</p>

Zero-dependency Windows desktop studio uniting **Antigravity, Codex, Claude, Gemini, and local Ollama / LM Studio** models with multi-account auto-failover, **Parallel DAG Multi-Agent Teams**, a **Universal PC Agent with 1-click Undo**, an embedded **Obsidian-compatible Second Brain**, Windows DPAPI key vault, and optional LAN/mobile companion access — verified by **1,261 offline automated tests** (`GPL-3.0`).

### Shared Local Memory & Portable Workflows · [`PolyOffice-Second-Brain`](https://github.com/batuhan-elitok/PolyOffice-Second-Brain)

<p align="center">
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain"><img src="assets/card_second_brain_wide.svg" width="100%" alt="PolyOffice Second Brain — Zero-dependency local MCP memory server"></a>
</p>

Pure-Python stdio **MCP server** sharing an Obsidian-compatible PARA + `[[wikilink]]` + SQLite FTS5 vault concurrently across Codex, Antigravity, and other AI clients — with built-in credential guards (`data_guard`), strict global/project scope isolation, and reusable `SKILL.md` templates (`/humanize`, `naber` / `hi`).

---

## Web & Community Engineering

### Official Community Platform · [`subuasic.org`](https://www.subuasic.org/)

<p align="center">
  <a href="https://www.subuasic.org/"><img src="assets/card_subu_asic_web.svg" width="100%" alt="SUBÜ ASIC Official Website — Built by Batuhan Elitok"></a>
</p>

Designed and built the production web platform for **SUBÜ ASIC** (Chip Design & Edge AI Community at SUBÜ), showcasing student hardware projects, training tracks, industry activities, and the community team.

---

## Focus Areas & Toolchain

- **RTL & Hardware Security:** Synchronous datapaths, BRAM/DSP-balanced architectures, AXI4-Lite/Stream SoC wrappers + C11 HAL, isolated secret-key channels, parallel zeroization, and post-route timing closure.
- **Verification:** SystemVerilog testbenches, SymbiYosys formal k-induction proofs, Vivado XSim & Icarus Verilog regressions, Verilator linting, and independent OpenSSL 3.5+ / NIST ACVP cross-checking.
- **Local AI & Web:** Zero-dependency Python tooling, MCP integrations, portable agent skills, and clean responsive web deployments.

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `SymbiYosys` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`
