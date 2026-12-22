# it-learning

Progress Purwa belajar security — catatan per pertemuan & modul. Tiap catatan diambil dari deck materi (poin asli di-quote), lalu ditambah penjelasan lebih dalam, contoh konkret, latihan, dan quiz buat recall.

> 🎓 **Sertifikat** — Completion *Introduction to Information Security* (Cyber Academy) · selesai 18 Des 2026 · lihat [bukti sertifikatnya](#-sertifikat)

## 🎓 Sertifikat

![Certificate of Completion — Introduction to Information Security, Cyber Academy](cyber-academy/certificate.png)

| | |
|---|---|
| **Pemegang** | Andrian Maulana Dzikwan |
| **Kursus** | Introduction to Information Security — Cyber Academy |
| **Selesai** | 18 Desember 2026 |
| **Certificate ID** | `PKMI01112262493` |
| **Verifikasi** | Scan QR di sertifikat · [buka PDF aslinya](cyber-academy/Certificate-of-Completion-Introduction-to-Information-Security.pdf) |

Modul yang mendasari sertifikat ini ada di [cyber-academy/](cyber-academy/) — [01-introduction](cyber-academy/01-introduction.md) & [02-cia](cyber-academy/02-cia.md).

## Daftar pertemuan

| # | Topik | Catatan | Status |
|---|-------|---------|--------|
| 01 | Cyber Security Fundamentals | [pertemuan01.md](pertemuan01.md) | ✅ selesai |
| 02 | Networking & Linux Fundamentals | [pertemuan02.md](pertemuan02.md) | ✅ selesai |
| 03 | Pengantar Peretasan Etis + Lab DVWA | [pertemuan03.md](pertemuan03.md) | ✅ teori + lab terverifikasi |
| 04 | Bandit Lab — OverTheWire *Bandit* Wargame (Level 0 → 15, 3 fase: dasar file, pencarian & teks, kripto & jaringan) | [pertemuan04.md](pertemuan04.md) · [bandit-lab/](bandit-lab/) | ✅ selesai lv0–15 · pass terverifikasi via SSH |
| 05 | Cyber Academy — *Introduction to Information Security* (pengertian security, CIA triad, kontrol, 3 pilar, mengapa penting) | [01-introduction](cyber-academy/01-introduction.md) · [02-cia](cyber-academy/02-cia.md) | ✅ selesai + 🎓 bersertifikat |
| 06 | Web App Security — HTTP (request/response, sesi, posisi di model OSI: 7 lapisan, enkapsulasi, HTTPS/TLS) · OWASP Top 10:2021 + diff 2025 · klasifikasi vuln (CWE/CVE/CVSS/EPSS) + katalog vuln standar | [pertemuan06.md](pertemuan06.md) | ✅ selesai (teori + tautan lab) |

## Struktur

- `pertemuanNN.md` — catatan per sesi: peta materi, poin slide + penjelasan + contoh, lab, latihan, quiz, glosarium, sumber.
- `cyber-academy/` — modul kursus **Cyber Academy** *"Introduction to Information Security"*: [01-introduction](cyber-academy/01-introduction.md) (pengertian, analogi, manfaat, kontrol, 3 pilar) · [02-cia](cyber-academy/02-cia.md) (CIA Triangle + Smishing) · sertifikat (PNG + PDF).
- `bandit-lab/` — catatan per-level wargame [OverTheWire Bandit](http://overthewire.org/wargames/bandit) (lv1–lv5, lv12 + `pass.md`); ringkasan 15 lab (0 → 15) ada di [pertemuan04.md](pertemuan04.md).
- `pdf/` — deck materi asli (jangan diedit).
- `ss/` — bukti screenshot lab (lihat [ss/README.md](ss/README.md)).
- `lab/` — transcript output & file kerja lab.
- Contoh kode & skenario pakai stack yang familiar (Node/Express + PostgreSQL) biar nyambung ke kerjaan sehari-hari.

## Konvensi catatan

- **Poin slide** dikutip apa adanya di blockquote, biar gampang dicek ke materi aslinya.
- **Penjelasan** = versi lebih dalam, bukan sekadar ulang kalimat slide.
- **Contoh** = kasus konkret + dampak + kontrol.
- Klaim eksternal (CVE, versi, hukum) dicantumkan sumbernya; yang belum dicek ditandai *[belum diverifikasi]*.
- Semua contoh serangan cuma buat lab sendiri / target dengan izin.
