# Batuhan Elitok

[🇬🇧 English](#english) · [🇹🇷 Türkçe](#turkce)

---

<a id="english"></a>
## 🇬🇧 English

Computer Engineering student at **Sakarya University of Applied Sciences (SUBÜ)** and management team member at [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Chip Design & Edge AI Community).

Focused on digital RTL design, hardware cryptography, post-quantum security, and FPGA/ASIC architecture with end-to-end simulation and post-route hardware verification.

### Focus Areas

- **FPGA & ASIC RTL Design** — Synchronous datapaths, BRAM/DSP-balanced architectures, timing closure
- **Hardware Cryptography** — Post-Quantum Cryptography (NIST FIPS 203 ML-KEM-1024), Authenticated Encryption (AES-256-GCM, ChaCha20-Poly1305), Pipelined AES-128
- **Computer Architecture** — Processor datapaths, NPU & Edge AI accelerators
- **Verification** — SystemVerilog testbenches, Vivado XSim regression, golden-model & OpenSSL cross-verification

### Featured Hardware Work ([`Chip_Design`](https://github.com/batuhan-elitok/Chip_Design))

[![Chip Design Hardware CI](https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml/badge.svg)](https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml)

| Module | Architecture | Verification & Post-Route PPA |
|---|---|---|
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto) | NIST FIPS 203 / CNSA 2.0 unified BRAM engine (KeyGen, Encaps, Decaps), 4-stage Barrett pipeline, 64-bit Keccak, security wrapper & zeroization | XSim (10/10) · OpenSSL 3.5.4 · ACVP · Basys 3 (**10,942 LUTs @ 100 MHz**, 5 BRAM, 9 DSP, 0.264 W) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2) | Hardware-coupled `ML-KEM-1024 + AES-256-GCM` over an isolated internal 256-bit key channel with `sys_zeroize` | End-to-End XSim (7/7) · OpenSSL 3.5.4 · Basys 3 (**13,316 LUTs / 64.02% @ 100 MHz**, 0.258 W) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-256-GCM) | Iterative 14-round AES-256 + Radix-16 GHASH, 128-bit AXI-Stream, constant-time tag verify | OpenSSL 3.5.4 · NIST KAT · XSim · Basys 3 (**2,476 LUTs @ 100 MHz**) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20-stage fully pipelined AES-128 accelerator with AXI-Stream & FIFO flow control | XSim (4/4) · Kintex-7 OOC (**2,493 LUTs @ 100 MHz**, ~183 MHz Fmax, 12.8 Gbit/s peak) |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Chip_Design/tree/main/ChaCha20_Poly1305) | RFC 8439 FPGA AEAD core with Basys 3 UART top-level wrapper | XSim (11/11) · Golden Model (6/6) · Basys 3 Full-System (**6,646 LUTs @ 75 MHz**) |

### AI Tooling ([`PolyOffice-Second-Brain`](https://github.com/batuhan-elitok/PolyOffice-Second-Brain))

[![CI](https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml/badge.svg)](https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml)

- **Local-First Shared Second Brain MCP:** Pure Python stdlib stdio MCP server sharing an Obsidian-compatible PARA + `[[wikilink]]` + SQLite FTS5 memory vault across Codex, Antigravity, and other MCP clients with strict global/project isolation, credential guards, and portable `SKILL.md` / `/humanize` workflows.

### Toolchain

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`

---

<a id="turkce"></a>
## 🇹🇷 Türkçe

**Sakarya Uygulamalı Bilimler Üniversitesi (SUBÜ)** Bilgisayar Mühendisliği öğrencisi ve [**SUBÜ ASIC**](https://github.com/subu-asic-community) (Çip Tasarımı ve Uç Yapay Zeka Topluluğu) yönetim kurulu üyesi.

Sayısal RTL tasarımı, donanım kriptografisi, kuantum sonrası güvenlik ve FPGA/ASIC mimarileri üzerinde uçtan uca simülasyon ve sentez sonrası (post-route) donanım doğrulamasıyla çalışmalar yürütmektedir.

### Çalışma Alanları

- **FPGA ve ASIC RTL Tasarımı** — Senkron veri yolları, BRAM/DSP dengeli mimariler, zamanlama kapanışı
- **Donanım Kriptografisi** — Kuantum Sonrası Kriptografi (NIST FIPS 203 ML-KEM-1024), Kimlik Doğrulamalı Şifreleme (AES-256-GCM, ChaCha20-Poly1305), Boru Hatlı AES-128
- **Bilgisayar Mimarisi** — İşlemci veri yolları, NPU ve uç yapay zeka hızlandırıcıları
- **Doğrulama** — SystemVerilog testbench'leri, Vivado XSim regresyonları, referans model ve OpenSSL çapraz doğrulaması

### Öne Çıkan Donanım Projeleri ([`Chip_Design`](https://github.com/batuhan-elitok/Chip_Design))

[![Chip Design Hardware CI](https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml/badge.svg)](https://github.com/batuhan-elitok/Chip_Design/actions/workflows/ci.yml)

| Modül | Mimari | Doğrulama & Post-Route PPA |
|---|---|---|
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto) | NIST FIPS 203 / CNSA 2.0 birleşik BRAM motoru (KeyGen, Encaps, Decaps), 4 aşamalı Barrett boru hattı, 64-bit Keccak, güvenlik sarmalayıcısı ve paralel sıfırlama | XSim (10/10) · OpenSSL 3.5.4 · ACVP · Basys 3 (**10.942 LUT @ 100 MHz**, 5 BRAM, 9 DSP, 0,264 W) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2) | İzole dahili 256-bit anahtar kanalı ve `sys_zeroize` ile doğrudan bağlı `ML-KEM-1024 + AES-256-GCM` hibrit donanım sistemi | Uçtan Uca XSim (7/7) · OpenSSL 3.5.4 · Basys 3 (**13.316 LUT / %64,02 @ 100 MHz**, 0,258 W) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-256-GCM) | Yinelemeli 14 turlu AES-256 + Radix-16 GHASH, 128-bit AXI-Stream, sabit zamanlı etiket doğrulama | OpenSSL 3.5.4 · NIST KAT · XSim · Basys 3 (**2.476 LUT @ 100 MHz**) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20 aşamalı boru hatlı AES-128 hızlandırıcı, AXI-Stream ve FIFO akış kontrolü | XSim (4/4) · Kintex-7 OOC (**2.493 LUT @ 100 MHz**, ~183 MHz Fmax, 12,8 Gbit/s tepe) |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Chip_Design/tree/main/ChaCha20_Poly1305) | RFC 8439 FPGA AEAD çekirdeği ve Basys 3 UART üst modülü | XSim (11/11) · Golden Model (6/6) · Basys 3 Tam Sistem (**6.646 LUT @ 75 MHz**) |

### Yapay Zeka Araçları ([`PolyOffice-Second-Brain`](https://github.com/batuhan-elitok/PolyOffice-Second-Brain))

[![CI](https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml/badge.svg)](https://github.com/batuhan-elitok/PolyOffice-Second-Brain/actions/workflows/ci.yml)

- **Yerel ve Paylaşımlı 2. Beyin MCP:** Saf Python standart kütüphanesiyle yazılmış, Codex, Antigravity ve diğer MCP istemcileri arasında Obsidian uyumlu PARA + `[[wikilink]]` + SQLite FTS5 hafıza kasasını eşzamanlı paylaşan, gizli bilgi korumalı ve taşınabilir `SKILL.md` / `/humanize` iş akışı destekli MCP sunucusu.

### Araç Seti

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Icarus Verilog` · `Verilator` · `Python` · `C` · `OpenSSL` · `GitHub Actions`