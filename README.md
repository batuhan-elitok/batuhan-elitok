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

| Module | Architecture | Verification |
|---|---|---|
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto) | NIST FIPS 203 / CNSA 2.0 unified BRAM engine (KeyGen, Encaps, Decaps) with security wrapper & zeroization | XSim (10/10) · OpenSSL 3.5.4 · Basys 3 Post-Route (12,428 LUTs, 5 BRAM, 9 DSP) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2) | Hardware-coupled `ML-KEM-1024 + AES-256-GCM` over an isolated internal 256-bit key channel | End-to-End XSim (7/7) · Basys 3 Post-Route (14,780 LUTs / 71.06%) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-256-GCM) | Iterative 14-round AES-256 + Radix-16 GHASH, 128-bit AXI-Stream, constant-time tag verify | OpenSSL 3.5.4 · XSim · Basys 3 Post-Route (2,476 LUTs @ 100 MHz) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20-stage fully pipelined AES-128 accelerator with AXI-Stream & FIFO flow control | XSim (4/4) · Kintex-7 OOC Post-Route |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Chip_Design/tree/main/ChaCha20_Poly1305) | FPGA-based AEAD hardware core | Verilog RTL |

### Toolchain

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Python` · `C` · `OpenSSL` · `Git`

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

| Modül | Mimari | Doğrulama |
|---|---|---|
| [**PolyCrypto (ML-KEM-1024)**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PolyCrypto) | NIST FIPS 203 / CNSA 2.0 birleşik BRAM motoru (KeyGen, Encaps, Decaps), güvenlik sarmalayıcısı ve paralel sıfırlama | XSim (10/10) · OpenSSL 3.5.4 · Basys 3 Post-Route (12,428 LUT, 5 BRAM, 9 DSP) |
| [**PQC Hybrid CNSA 2.0**](https://github.com/batuhan-elitok/Chip_Design/tree/main/PQC_Hybrid_CNSA2) | İzole dahili 256-bit anahtar kanalı üzerinden doğrudan bağlı `ML-KEM-1024 + AES-256-GCM` hibrit donanım sistemi | Uçtan Uca XSim (7/7) · Basys 3 Post-Route (14,780 LUT / %71.06) |
| [**AES-256-GCM**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-256-GCM) | Yinelemeli 14 turlu AES-256 + Radix-16 GHASH, 128-bit AXI-Stream, sabit zamanlı etiket doğrulama | OpenSSL 3.5.4 · XSim · Basys 3 Post-Route (2,476 LUT @ 100 MHz) |
| [**AES-128 Pipelined**](https://github.com/batuhan-elitok/Chip_Design/tree/main/AES-128-Pipelined-Hardware-Accelerator) | 20 aşamalı boru hatlı AES-128 hızlandırıcı, AXI-Stream ve FIFO akış kontrolü | XSim (4/4) · Kintex-7 OOC Post-Route |
| [**ChaCha20-Poly1305**](https://github.com/batuhan-elitok/Chip_Design/tree/main/ChaCha20_Poly1305) | FPGA tabanlı AEAD donanım çekirdeği | Verilog RTL |

### Araç Seti

`Verilog` · `SystemVerilog` · `AMD Vivado / XSim` · `Python` · `C` · `OpenSSL` · `Git`