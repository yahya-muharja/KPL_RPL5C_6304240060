# KPL_RPL5C_6304240060

Portofolio Praktikum **Keamanan Perangkat Lunak (RPL235404)** — D4 Rekayasa Perangkat Lunak, Politeknik Negeri Bengkalis (Kelas RPL 5C).

- **Nama / NIM:** Yahya Muharja (`6304240060`) *(Pertemuan 1 dikerjakan berkelompok bersama M. Putra — `6304240067`)*
- **Aplikasi Target Lab:** OWASP Juice Shop (`http://127.0.0.1:3000`, Docker lokal)
- **Ringkasan Tata Tertib (RoE):** *"Praktikum hanya dilakukan pada Juice Shop di lingkungan lokal. Dilarang menguji sistem kampus atau situs pihak ketiga."*

---

## Struktur Repository

| Folder | Isi |
| :--- | :--- |
| `docs/` | Materi perkuliahan (`P1` s.d. `Pertemuan-05`) |
| `evidence/p1/` | Bukti praktikum Pertemuan 1 (setup Docker & observasi awal) |
| `evidence/p2/` | Bukti pasif Pertemuan 2 (login 10x salah, password lemah, header HTTP, JWT/storage, error 500) |
| `evidence/p3/` | Bukti Pertemuan 3 (log attack surface, diagram DFD Level 1 `.mmd` & `.png`, alur keranjang/checkout) |
| `evidence/p4/` | Bukti pasif Pertemuan 4 (header, `decode_jwt.py` offline, tag eksternal SRI, `/ftp/`, `/api-docs/`, Score Board) |
| `evidence/p5/` | Bukti PoC SQL Injection terkendali Pertemuan 5 (`P-01` s.d. `P-04`, token disamarkan) |
| `evidence/uts/` | Bukti eksplorasi & probe endpoint read-only untuk laporan pengganti UTS |
| `reports/` | Laporan praktikum `.docx` dan `.pdf` (`P1`, `Bab2`, `Bab3`, `Bab4`, `Bab5`, `UTS`) |

## Daftar Laporan

| Pertemuan | Tanggal | Laporan | Topik |
| :---: | :---: | :--- | :--- |
| P1 | 25 Sep 2026 | `reports/P1_RPL5C_6304240060_6304240067.docx` / `.pdf` | Pengantar konsep dan penyiapan laboratorium *(kelompok)* |
| P2 | 02 Okt 2026 | `reports/P2_RPL5C_6304240060.docx` / `.pdf` | Asset, Threat, Vulnerability dan Risk |
| P3 | 09 Okt 2026 | `reports/P3_RPL5C_6304240060.docx` / `.pdf` | Secure SDLC, Attack Surface dan Threat Modeling (DFD + STRIDE) |
| P4 | 16 Okt 2026 | `reports/P4_RPL5C_6304240060.docx` / `.pdf` | OWASP Top 10:2025 — Vulnerability Checklist |
| P5 | 23 Okt 2026 | `reports/P5_RPL5C_6304240060.docx` / `.pdf` | Injection (SQLi PoC & Secure Code, Command Injection teori) |
| UTS | 30 Okt 2026 | `reports/UTS_RPL5C_6304240060.docx` / `.pdf` | Eksplorasi OWASP Juice Shop dan Pemetaannya |

> **Penanganan Data:** Seluruh token JWT pada bukti teks maupun laporan telah disamarkan (`eyJ0eXAiOiJK...xxxx`) dan tidak ada data kredensial/secret pengguna lain yang disimpan.
