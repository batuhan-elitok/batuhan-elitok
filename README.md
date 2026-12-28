<a id="top"></a>

[🇬🇧 English](#english) · [🇹🇷 Türkçe](#turkce)

<p align="center">
  <a href="#top"><img src="assets/hero.svg" width="100%" alt="Batuhan Elitok — FPGA, Post-Quantum Hardware Cryptography & Local AI Tooling (MCP)"></a>
</p>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/Hardware-Cryptography/actions/workflows/ci.yml/badge.svg" alt="Hardware Cryptography CI"></a>
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml/badge.svg" alt="Second Brain CI"></a>
  <a href="https://www.linkedin.com/in/batuhan-elitok-9b352041b/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=flat&logo=linkedin&logoColor=38BDF8" alt="LinkedIn"></a>
  <a href="https://www.subuasic.org/"><img src="https://img.shields.io/badge/subuasic.org-0D1117?style=flat&logo=google-chrome&logoColor=2DD4BF" alt="SUBÜ ASIC Website"></a>
</p>

---

<a id="english"></a>
## 🇬🇧 English

Computer Engineering student at **Sakarya University of Applied Sciences (SUBÜ)** and management team member at [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Chip Design & Edge AI Community).

I design and verify FPGA/ASIC hardware cryptography cores for post-quantum security alongside zero-dependency local AI developer tooling and community web platforms.

---

### Chip Design

#### Hardware Cryptography · [`Hardware-Cryptography`](https://github.com/batuhan-elitok/Hardware-Cryptography)

<sub>CNSA 2.0 post-quantum and symmetric RTL cores verified with Vivado XSim, OpenSSL 3.5+, NIST ACVP, and Basys 3 / Kintex-7 post-route bitstreams. Click any card to open the core.</sub>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ML_DSA_87"><img src="assets/card_mldsa87.svg" width="48%" alt="ML-DSA-87 FIPS 204 — 11,867 LUTs, 2 DSPs at 100 MHz on Basys 3"></a>
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PolyCrypto"><img src="assets/card_polycrypto.svg" width="48%" alt="PolyCrypto ML-KEM-1024 — 10,942 LUTs at 100 MHz on Basys 3"></a>
</p>
<p align="center">
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PQC_Hybrid_CNSA2"><img src="assets/card_pqc_hybrid.svg" width="48%" alt="PQC Hybrid CNSA 2.0 — ML-KEM-1024 coupled to AES-256-GCM at 100 MHz"></a>
  <a href="https://github.com/batuhan-elitok/Hardware-Cryptography"><img src="assets/card_aead_cores.svg" width="48%" alt="AEAD & Pipelined Cores — AES-256-GCM, AES-128 Pipelined, ChaCha20-Poly1305"></a>
</p>

---

### AI Tooling & Agent Systems

#### Shared Local Memory & Workflows · [`PolyOffice-Second-Brain`](https://github.com/batuhan-elitok/PolyOffice-Second-Brain)

<p align="center">
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain"><img src="assets/card_second_brain_wide.svg" width="100%" alt="PolyOffice Second Brain — Zero-dependency local MCP memory server"></a>
</p>

---

### Web & Community Engineering

#### Official Community Platform · [`subuasic.org`](https://www.subuasic.org/)

<p align="center">
  <a href="https://www.subuasic.org/"><img src="assets/card_subu_asic_web.svg" width="100%" alt="SUBÜ ASIC Official Website — Built by Batuhan Elitok"></a>
</p>

---

### Focus Areas & Toolchain

- **Chip Design & Hardware Cryptography** — NIST FIPS 203 (`ML-KEM-1024`), NIST FIPS 204 (`ML-DSA-87`), CNSA 2.0 hybrid systems, `AES-256-GCM`, `AES-128`, `ChaCha20-Poly1305`, post-route timing closure
- **Verification** — SystemVerilog testbenches, Vivado XSim, Icarus Verilog, Verilator, OpenSSL 3.5+, NIST ACVP/KAT
- **AI Tooling & Web** — Pure-Python MCP servers, SQLite FTS5 + Obsidian PARA knowledge graphs, portable `SKILL.md` / `/humanize` workflows, production community web engineering

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`

---

<a id="turkce"></a>
## 🇹🇷 Türkçe

**Sakarya Uygulamalı Bilimler Üniversitesi (SUBÜ)** Bilgisayar Mühendisliği öğrencisi ve [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Çip Tasarımı ve Uç Yapay Zeka Topluluğu) yönetim kurulu üyesi.

Kuantum sonrası donanım kriptografisi ve FPGA/ASIC mimarileri için uçtan uca doğrulanmış sayısal RTL tasarımları, sıfır bağımlılıklı yerel yapay zeka araçları ve topluluk web platformları geliştiriyorum.

### 1. Çip Tasarımı → Donanım Kriptografisi ([`Hardware-Cryptography`](https://github.com/batuhan-elitok/Hardware-Cryptography))

| Çekirdek / Sistem | Mimari | Doğrulama & Post-Route PPA |
|---|---|---|
| [**ML-DSA-87 (FIPS 204)**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ML_DSA_87) | CNSA 2.0 / NIST Seviye 5 birleşik BRAM imza motoru (KeyGen, Sign, Verify), 2-DSP Solinas çarpıcı ve USB-UART bitstream | XSim (9/9) · ACVP · OpenSSL 3.5+ · Basys 3 (**11.867 LUT @ 100 MHz**, 2 DSP, 0 DRC) |
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PolyCrypto) | NIST FIPS 203 birleşik BRAM motoru (KeyGen, Encaps, Decaps), 4 aşamalı Barrett boru hattı ve paralel sıfırlama | XSim (10/10) · OpenSSL 3.5.4 · ACVP · Basys 3 (**10.942 LUT @ 100 MHz**, 0,264 W) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/PQC_Hybrid_CNSA2) | İzole 256-bit gizli anahtar kanallı `ML-KEM-1024 + AES-256-GCM` hibrit donanım sistemi ve USB-UART kart sarmalayıcısı | Çekirdek + UART XSim (14/14) · Basys 3 (**14.220 LUT @ 100 MHz**, 0,295 W) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/AES-256-GCM) | 14 turlu AES-256 + Radix-16 GHASH, 128-bit AXI-Stream ve sabit zamanlı etiket doğrulama | OpenSSL 3.5.4 · NIST KAT · XSim · Basys 3 (**2.476 LUT @ 100 MHz**) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20 aşamalı boru hatlı AES-128 hızlandırıcı, AXI-Stream ve FIFO akış kontrolü | XSim (4/4) · Kintex-7 OOC (**2.493 LUT @ 100 MHz**, 12,8 Gbit/s tepe) |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Hardware-Cryptography/tree/main/ChaCha20_Poly1305) | RFC 8439 FPGA AEAD çekirdeği ve Basys 3 UART üst modülü | XSim (11/11) · Golden Model (6/6) · Basys 3 Tam Sistem (**6.646 LUT @ 75 MHz**) |

### 2. Yapay Zeka Araçları & Ajan Sistemleri ([`PolyOffice-Second-Brain`](https://github.com/batuhan-elitok/PolyOffice-Second-Brain))

- Codex, Antigravity ve diğer MCP istemcileri arasında **Obsidian uyumlu PARA + `[[wikilink]]` + SQLite FTS5** hafıza kasasını eşzamanlı paylaşan, sıfır `pip` bağımlılıklı yerel MCP sunucusu, gizli veri koruması (`data_guard`) ve taşınabilir `SKILL.md` / `/humanize` / `naber-hi` iş akışları (`MIT · Python 3.10 & 3.12 CI`).

### 3. Web & Topluluk Mühendisliği ([`subuasic.org`](https://www.subuasic.org/))

- **SUBÜ ASIC Resmi Web Platformu:** Sakarya Uygulamalı Bilimler Üniversitesi Çip Tasarımı ve Uç Yapay Zeka Topluluğu'nun projelerini, eğitimlerini ve ekip portföyünü barındıran canlı web platformunun tasarımı ve geliştirilmesi.

### Araç Seti

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`
