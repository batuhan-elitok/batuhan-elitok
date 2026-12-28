[🇬🇧 English](#english) · [🇹🇷 Türkçe](#turkce)

<p align="center">
  <img src="assets/hero.svg" width="846" alt="Batuhan Elitok — FPGA, Post-Quantum Hardware Cryptography & Local AI Tooling (MCP)">
</p>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml/badge.svg" alt="Chip Design Hardware CI"></a>
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml"><img src="https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml/badge.svg" alt="Second Brain CI"></a>
  <a href="https://www.linkedin.com/in/batuhan-elitok-9b352041b/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=flat&logo=linkedin&logoColor=38BDF8" alt="LinkedIn"></a>
  <a href="https://www.subuasic.org/"><img src="https://img.shields.io/badge/SUBÜ%20ASIC-0D1117?style=flat&logo=github&logoColor=2DD4BF" alt="SUBÜ ASIC"></a>
</p>

---

<a id="english"></a>
## 🇬🇧 English

Computer Engineering student at **Sakarya University of Applied Sciences (SUBÜ)** and management team member at [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Chip Design & Edge AI Community).

I build and verify digital RTL architectures for post-quantum hardware cryptography and FPGA/ASIC systems, alongside zero-dependency local AI tooling.

### Featured Systems

<sub>Each card renders verified post-route hardware or CI metrics directly from local SVG assets. Click any card to inspect the repository.</sub>

<p align="center">
  <a href="https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto"><img src="assets/card_polycrypto.svg" width="420" alt="PolyCrypto ML-KEM-1024 — 10,942 LUTs at 100 MHz on Basys 3"></a>
  <a href="https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2"><img src="assets/card_pqc_hybrid.svg" width="420" alt="PQC Hybrid CNSA 2.0 — ML-KEM-1024 coupled to AES-256-GCM over an isolated 256-bit internal key channel"></a>
  <a href="https://github.com/batuhan-elitok/Chip_Design"><img src="assets/card_aead_cores.svg" width="420" alt="AEAD & Pipelined Cores — AES-256-GCM, AES-128 Pipelined, ChaCha20-Poly1305"></a>
  <a href="https://github.com/batuhan-elitok/PolyOffice-Second-Brain"><img src="assets/card_second_brain.svg" width="420" alt="PolyOffice Second Brain — Zero-dependency shared MCP memory server for Codex and Antigravity"></a>
</p>

### Focus Areas

- **FPGA & ASIC RTL Design** — Synchronous datapaths, BRAM/DSP-balanced architectures, post-route timing closure
- **Hardware Cryptography** — Post-Quantum Cryptography (NIST FIPS 203 ML-KEM-1024), Authenticated Encryption (AES-256-GCM, ChaCha20-Poly1305), Pipelined AES-128
- **Verification** — SystemVerilog testbenches, Vivado XSim & Icarus Verilog regression, Verilator linting, golden-model & OpenSSL cross-verification
- **Local AI Tooling** — Zero-dependency MCP servers, Obsidian PARA + SQLite FTS5 memory graphs, portable `SKILL.md` agent workflows

### Toolchain

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`

---

<a id="turkce"></a>
## 🇹🇷 Türkçe

**Sakarya Uygulamalı Bilimler Üniversitesi (SUBÜ)** Bilgisayar Mühendisliği öğrencisi ve [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Çip Tasarımı ve Uç Yapay Zeka Topluluğu) yönetim kurulu üyesi.

Kuantum sonrası donanım kriptografisi ve FPGA/ASIC mimarileri için uçtan uca doğrulanmış sayısal RTL tasarımları ile sıfır dış bağımlılıklı yerel yapay zeka geliştirici araçları geliştiriyorum.

### Çalışma Alanları

- **FPGA ve ASIC RTL Tasarımı** — Senkron veri yolları, BRAM/DSP dengeli mimariler, sentez sonrası (post-route) zamanlama kapanışı
- **Donanım Kriptografisi** — Kuantum Sonrası Kriptografi (NIST FIPS 203 ML-KEM-1024), Kimlik Doğrulamalı Şifreleme (AES-256-GCM, ChaCha20-Poly1305), Boru Hatlı AES-128
- **Doğrulama** — SystemVerilog testbench'leri, Vivado XSim ve Icarus Verilog regresyonları, Verilator lint, referans model ve OpenSSL çapraz doğrulaması
- **Yerel Yapay Zeka Araçları** — Sıfır bağımlılıklı MCP sunucuları, Obsidian PARA + SQLite FTS5 hafıza kasaları, taşınabilir `SKILL.md` ajan iş akışları

### Öne Çıkan Projeler

| Proje / Modül | Özet | Doğrulama & Durum |
|---|---|---|
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto) | NIST FIPS 203 / CNSA 2.0 birleşik BRAM motoru (KeyGen, Encaps, Decaps), 4 aşamalı Barrett boru hattı ve paralel sıfırlama | XSim (10/10) · OpenSSL 3.5.4 · ACVP · Basys 3 (**10.942 LUT @ 100 MHz**, 0,264 W) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2) | İzole dahili 256-bit gizli anahtar kanalı ve `sys_zeroize` ile bağlı `ML-KEM-1024 + AES-256-GCM` hibrit donanım sistemi | Uçtan Uca XSim (7/7) · OpenSSL 3.5.4 · Basys 3 (**13.316 LUT / %64,02 @ 100 MHz**, 0,258 W) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-256-GCM) | Yinelemeli 14 turlu AES-256 + Radix-16 GHASH, 128-bit AXI-Stream, sabit zamanlı etiket doğrulama | OpenSSL 3.5.4 · NIST KAT · XSim · Basys 3 (**2.476 LUT @ 100 MHz**) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20 aşamalı boru hatlı AES-128 hızlandırıcı, AXI-Stream ve FIFO akış kontrolü | XSim (4/4) · Kintex-7 OOC (**2.493 LUT @ 100 MHz**, ~183 MHz Fmax, 12,8 Gbit/s tepe) |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Chip_Design/tree/main/ChaCha20_Poly1305) | RFC 8439 FPGA AEAD çekirdeği ve Basys 3 UART üst modülü | XSim (11/11) · Golden Model (6/6) · Basys 3 Tam Sistem (**6.646 LUT @ 75 MHz**) |
| [**PolyOffice Second Brain (MCP)**](https://github.com/batuhan-elitok/PolyOffice-Second-Brain) | Codex, Antigravity ve diğer MCP istemcileri arasında paylaşılan, sıfır `pip` bağımlılıklı Obsidian PARA + SQLite FTS5 hafıza sunucusu ve `/humanize` / `SKILL.md` şablonları | Python 3.10 & 3.12 CI · MIT · `v1.0.0` |

### Araç Seti

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`
