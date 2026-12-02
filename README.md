# veridoc-rsa-cli

CLI-based Digital Signature &amp; Document Verification System using RSA Algorithm &amp; Modular Arithmetic for Matdis II Project.


## Anggota Kelompok 9

| No. | Nama | NIM | Peran |
|:---:|---|:---:|---|
| 1 | Briellyan Sekartaji | L0125006 | Security & Hash Engine Engineer |
| 2 | Asa Ananda Putri | L0125074 | Anti-Tampering Developer & QA |
| 3 | Brilian Nabiel Arafah | L0125119 | Lead Cryptographer & RSA Engine |
| 4 | Ayu Atikah Azhar | L0125127 | System Integrator & Lead QA |


## Cara Menjalankan

1. Clone repository:
   `git clone https://github.com/ayuaa28/veridoc-rsa-cli.git`
2. Masuk ke folder:
   `cd veridoc-rsa-cli`
3. Jalankan program:
   `python main.py`

## Struktur File

- `main.py`: antarmuka CLI (program utama)
- `rumus.py`: aritmetika modular, RSA, dan CRT
- `hash_engine.py`: hashing dokumen dengan SHA-256
- `tamper_sim.py`: simulasi manipulasi teks/dokumen
- `tests/`: pengujian performa
- `dokumentasi/`: laporan proyek
