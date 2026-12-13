# Pertemuan 03 — Pengantar Peretasan Etis & Lab DVWA

> **Sumber:** `pdf/03-m1.Pengantar Peretasan Etis — Pelatihan Internal Tim IT.pptx.pdf` (10 topik, 3 bagian) + `pdf/03-m2.Instalasi DVWA di Kali Linux dengan Docker.pptx.pdf` (18 slide, 3 bagian)
> **Dicatat:** 12 Des 2026 · **Level:** pemula (teori) → praktik web app
> **Status:** teori dirangkum padat (poin slide tetap dikutip), lab DVWA **dijalankan & diverifikasi** di container `vulnerables/web-dvwa`

Cara baca: poin asli slide muncul sebagai kutipan (`>`), lalu **Penjelasan** yang dipadatkan (bukan mengulang slide), lalu **Contoh**. Setiap istilah/singkatan baru dijelaskan saat pertama muncul, dan ada glosarium di akhir.

---

## Peta dua modul

| Modul | Isi | Bagian | Fokus |
|---|---|---|---|
| **M1** — Pengantar Peretasan Etis | 10 topik | 01 Fondasi & Aktor (01–04) · 02 Pengujian Penetrasi (05–07) · 03 Ancaman, Risiko & Pelaporan (08–10) | konsep, legal, aktor, framework, siklus, pelaporan |
| **M2** — Instalasi DVWA di Kali Linux dengan Docker | 18 slide | 01 Konsep Dasar (04–05) · 02 Langkah demi Langkah (07–11) · 03 Praktik & Operasional (13–18) | menyiapkan lab rentan yang legal & bisa di-reset |

---

## 1 / Apa itu peretasan etis (topik 01)

> **Peretasan etis (ethical hacking)** adalah pengujian sistem dan jaringan secara sah — dengan izin pemiliknya — untuk menemukan kelemahan sebelum dieksploitasi pihak jahat. Disebut juga penetration testing, red teaming, atau intrusion testing.
> **Mindset:** berpikir seperti penyerang, bertindak sebagai profesional — kreativitas penyerang dengan disiplin dan etika pembela.

### Penjelasan

Tiga nama itu sering dipakai bergantian, tapi aslinya beda skala:

| Istilah | Cakupan | Ciri |
|---|---|---|
| **Penetration testing (pentest)** | sempit & terukur (1 aplikasi/jaringan) | ada scope + RoE, output laporan temuan |
| **Red teaming** | luas, simulasi adversary penuh | stealth, boleh social engineering, tujuan utamanya menguji **deteksi & respons**, bukan cuma nemu bug |
| **Intrusion testing** | istilah lama | fokus "bisa masuk atau tidak" |

Kenapa organisasi butuh (dari slide): menemukan celah lebih dulu; menguji apakah SOC/blue team benar-benar mendeteksi; memenuhi kepatuhan (audit ISO 27001, PCI DSS); mengukur risiko bisnis nyata, bukan teori.

Keterampilan yang harus ada di meja pentester (slide menyebut 6, ini terjemahan praktisnya):

| Skill | Kenapa dipakai |
|---|---|
| Jaringan (TCP/IP, DNS, analisis paket) | paham jalur paket → tahu di mana bisa disadap/dipalsukan |
| OS Linux & Windows + hardening dasar | privilege escalation & misconfig terjadi di level OS |
| Aplikasi web (HTTP, OWASP Top 10) | mayoritas serangan nyata lewat web |
| Tooling (Kali, Nmap, Burp Suite, Metasploit) | eksekusi, bukan tujuan |
| Skrip & pelaporan (Python/Bash, dokumentasi) | otomasi + bukti yang bisa dibaca orang lain |
| Perspektif penyerang | nemu jalur yang tidak kepikiran developer |

### Contoh

Kamu punya API Express `GET /api/orders/:id` dengan `WHERE id = $1` tapi **tidak** mengecek `order.user_id === req.user.id`. Dari sisi developer: "query-nya aman, parameternya benar". Dari sisi penyerang: login sebagai user A, ganti `:id` jadi 1001, dapat order user B → **IDOR** (Insecure Direct Object Reference). Itu contoh "berpikir seperti penyerang" tanpa perlu tool apa pun selain browser.

---

## 2 / Peretasan yang sah: tiga pilar + etika (topik 02)

> **Tiga pilar keabsahan** — 1) **Otorisasi tertulis**: surat izin/kontrak/SoW + NDA sebelum satu paket pun dikirim. 2) **Ruang lingkup & RoE**: daftar target & IP, jendela waktu, teknik yang boleh/dilarang, prosedur eskalasi. 3) **Akuntabilitas**: catat semua aktivitas, simpan bukti kerja, serahkan laporan penuh.
> **Tanpa izin = tindak pidana** — UU ITE Pasal 30; sanksi Pasal 46: penjara 6–8 tahun dan/atau denda hingga Rp800 juta. KUHP baru (UU 1/2023, berlaku 2 Januari 2026) juga memuat delik akses ilegal. UU PDP 27/2022 (berlaku penuh Okt 2024): menyalahgunakan data pribadi → denda administratif hingga 2% pendapatan tahunan.

### Istilah di slide ini

| Singkatan | Kepanjangan | Arti praktis |
|---|---|---|
| **SOW** | *Statement of Work* | dokumen kontrak: apa yang dikerjakan, deliverable, harga |
| **MoU** | *Memorandum of Understanding* | kesepakatan awal antar pihak (lebih ringan dari kontrak) |
| **NDA** | *Non-Disclosure Agreement* | perjanjian kerahasiaan: temuan & data tidak boleh dibocorkan |
| **RoE** | *Rules of Engagement* | aturan main teknis: target, jam, teknik terlarang, cara berhenti |
| **UU ITE** | Undang-Undang Informasi & Transaksi Elektronik | UU 11/2008, diubah UU 19/2016 lalu UU 1/2024 |
| **UU PDP** | Undang-Undang Pelindungan Data Pribadi (UU 27/2022) | aturan memproses data pribadi; berlaku penuh Okt 2024 |

### Penjelasan

"Lawful hacking" itu bukan soal niat baik, tapi soal **dokumen**. Yang sering dilupakan pemula: izin hanya berlaku untuk **target yang tertulis**, dalam **waktu yang tertulis**, dengan **teknik yang diizinkan**. Lewat dari itu, statusmu berubah dari pentester jadi pelaku pidana — meski niatnya "cuma ngecek".

Checklist pra-pengujian dari slide (5 item): MoU/SoW tertulis · daftar IP & domain target · jendela waktu uji · kontak darurat operasional & legal · rencana rollback/backup.

6 prinsip etika di slide:

| Prinsip | Artinya |
|---|---|
| Jujur & transparan | laporkan semua temuan apa adanya, jangan dibesar-besarkan |
| *Responsible disclosure* | beri vendor waktu menambal sebelum publikasi |
| Ilmu untuk pembelaan | bukan untuk balas dendam atau vandalisme |
| Izin dulu, baru uji | keahlian bukan paspor bebas |
| Jaga kerahasiaan | data & temuan selama uji di bawah NDA |
| Tanpa kerusakan | availability juga bagian keamanan; jangan matikan layanan produksi |

Kode etik profesi yang dirujuk: EC-Council Code of Ethics, (ISC)² Code of Ethics, SANS IT Code of Ethics. Poin penting slide: **mengakses sistem tanpa izin tetap ilegal walau niatnya "hanya menguji"**.

### Contoh

Klausul RoE mini yang bisa dipakai di lab/tim:

```
Scope        : 10.10.10.0/24 (staging), api.staging.local
Out of scope : DB produksi, email karyawan, endpoint /admin
Window       : Sen–Kam, 22.00–02.00 WIB
Dilarang     : DoS/stress test, drop table, social engineering
Berhenti bila: menemukan data pelanggan nyata → stop, lapor, tunggu instruksi
Kontak       : PIC ops +08xx (jam uji), legal +08xx
Bukti        : semua request/log disimpan di folder terenkripsi
```

Bandingkan dengan "grey hat" yang menguji tanpa izin lalu lapor: hasilnya mungkin berguna, tapi perbuatannya **tetap ilegal** karena pilar 1 (otorisasi) tidak ada.

---

## 3 / Jenis-jenis peretas (topik 03)

> **Spektrum: niat × izin** — WHITE HAT: bekerja dengan izin & kontrak, menemukan dan melaporkan celah. **Legal.** GREY HAT: menembus sistem tanpa izin, biasanya tanpa niat merusak, kadang melaporkan temuan. **Tetap ilegal** — izin pemilik tidak pernah ada. BLACK HAT: mencuri data, memasang ransomware; motif uang, kesenangan, atau kekuasaan. **Ilegal penuh.**

### Penjelasan

| Tipe | Izin | Niat | Status |
|---|---|---|---|
| White hat | ✅ ada (kontrak/RoE) | perbaiki | legal |
| Grey hat | ❌ tidak ada | ingin tahu / lapor | ilegal (walau niat baik) |
| Black hat | ❌ tidak ada | untung sendiri / rusak | ilegal penuh |

Aktor lain yang perlu dikenal (slide menambahkan 5):

| Aktor | Definisi |
|---|---|
| **Script kiddie** | pakai tool siap pakai tanpa paham cara kerja; kerusakan tidak disengaja tapi nyata |
| **Hacktivist** | agenda sosial/politik: defacement, DDoS, bocorkan dokumen |
| **Cybercriminal** | bisnis kriminal terorganisir: ransomware, jual data (ada pembagian peran & layanan) |
| **Insider threat** | orang dalam dengan akses sah yang disalahgunakan |
| **Nation-state** | operasi negara, biasanya **APT** (*Advanced Persistent Threat*): jangka panjang, stealth, target strategis |

Catatan penting: label "hat" ditentukan **izin + niat**, bukan level skill. Script kiddie bisa jadi black hat; pentester senior yang menguji tanpa kontrak juga jadi pelaku pidana.

### Contoh

Bug bounty ≠ grey hat. Di program bug bounty (HackerOne, Bugcrowd), izin **tertulis dan terbuka**: scope domain + aturan test + safe harbor. Selama kamu ikut aturan program, kamu white hat — meski akunnya gratisan dan tidak ada kontrak per orang. Begitu keluar scope (misal nyerang domain lain milik perusahaan yang sama), izinnya hilang.

---

## 4 / Tim keamanan siber (topik 04)

> **Model 6 warna** — RED: ofensif, mensimulasikan penyerang nyata. BLUE: defensif — SOC, monitoring, incident response, forensik. PURPLE: jembatan red & blue, mengubah teknik serangan jadi deteksi. YELLOW: pembangun — developer & engineer yang menulis kode dan sistem. GREEN: pembelajar — menerapkan temuan keamanan ke kode & proses development. ORANGE: integrator — mempertemukan yellow dan red lewat edukasi.
> **Unit pendukung:** SOC (pemantauan 24/7 & alerting), CSIRT/IRT (penanganan & pemulihan insiden), GRC (governance, risk & compliance).

### Penjelasan

| Warna | Peran | Output konkret |
|---|---|---|
| Red | menyerang (dengan izin) | temuan + PoC |
| Blue | bertahan | alert, playbook, patch, laporan insiden |
| Purple | menerjemahkan serangan → deteksi | deteksi baru, aturan SIEM, retest |
| Yellow | build & fix | kode, arsitektur, perbaikan |
| Green | belajar sambil menerapkan | perubahan proses dev, security champion |
| Orange | edukasi & integrasi | sesi latihan, dokumentasi, kolaborasi |

Unit yang nemu di slide: **SOC** (*Security Operations Center*) — monitoring 24/7, triase alert; **CSIRT/IRT** (*Computer Security Incident Response Team* / *Incident Response Team*) — menangani & memulihkan insiden; **GRC** — *Governance, Risk & Compliance*: kebijakan, register risiko, audit.

### Contoh

Alur nyata satu temuan: red menemukan IDOR → purple menulis aturan deteksi "user A mengakses ID user B berkali-kali" → blue memantau alert di SIEM → yellow memperbaiki `WHERE user_id = $2` → green menambahkan unit test otorisasi → red **retest** untuk memastikan tertutup. Tanpa purple, temuan berhenti jadi PDF yang tidak pernah jadi deteksi.

---

## 5 / Kerangka kerja pengujian penetrasi (topik 05)

> 5 standar: **PTES** — 7 fase eksekusi dari pre-engagement hingga reporting, acuan paling praktis. **OSSTMM** — metodologi kuantitatif, hasil berupa metrik attack surface. **OWASP WSTG** — panduan pengujian aplikasi web (adiknya **MASTG** untuk mobile), standar de facto komunitas. **NIST SP 800-115** — panduan assessment & pentest, 4 fase: Planning, Discovery, Attack, Reporting. **MITRE ATT&CK** — knowledge base taktik & teknik penyerang nyata.

### Penjelasan

| Standar | Kepanjangan | Fokus | Kapan dipakai |
|---|---|---|---|
| **PTES** | *Penetration Testing Execution Standard* | 7 fase: pre-engagement, intel gathering, threat modeling, vuln analysis, exploitation, post-exploitation, reporting | proyek pentest umum, jadi kerangka proposal |
| **OSSTMM** | *Open Source Security Testing Methodology Manual* | pengukuran kuantitatif: **RAV** (*Risk Assessment Value*) | butuh angka & perbandingan antar waktu |
| **OWASP WSTG** | *Open Web Application Security Project — Web Security Testing Guide* | checklist uji web per kategori (INFO, CONF, IDNT, ATHN, ATHZ, SESS, INPV, ERRH, CRYP, BUSL, CLNT) | uji aplikasi web, jadi daftar test case |
| **MASTG** | *Mobile Application Security Testing Guide* | padanan WSTG untuk Android/iOS | uji aplikasi mobile |
| **NIST SP 800-115** | *National Institute of Standards and Technology — Special Publication 800-115* | 4 fase: Planning, Discovery, Attack, Reporting | audit/kepatuhan pemerintah & enterprise |
| **MITRE ATT&CK** | *Adversarial Tactics, Techniques & Common Knowledge* | matriks taktik (TA00xx) & teknik (T1xxx) penyerang nyata | memetakan cakupan uji + bikin deteksi blue team |

Kenapa jumlah fase beda-beda (PTES 7, NIST 4, deck ini 6)? Bukan kontradiksi — pengelompokannya beda. Mapping kasar:

| Deck (6 tahap) | PTES | NIST 800-115 |
|---|---|---|
| Reconnaissance | Intelligence gathering | Planning + Discovery |
| Scanning & enumeration | Vulnerability analysis | Discovery |
| Gaining access | Exploitation | Attack |
| Maintaining access | Post-exploitation | Attack |
| Covering tracks | Post-exploitation | Attack |
| Reporting & remediation | Reporting | Reporting |

### Contoh

Uji satu endpoint login pakai WSTG: cari test case `WSTG-ATHN-01` (Testing for Credentials Transported over an Encrypted Channel) → cek apakah login POST ke HTTP, bukan HTTPS. Di repo deliverable, tulis `WSTG-ATHN-01 — FAIL` + bukti. ID itu yang bikin laporan bisa diaudit: orang lain bisa verifikasi kamu benar-benar menguji item itu.

---

## 6 / Pendekatan pengujian penetrasi (topik 06)

> **BLACK BOX**: info hampir nol (hanya nama/URL) — simulasi penyerang eksternal. **GREY BOX**: info parsial (akun standar, sebagian arsitektur) — seimbang realisme & kedalaman, favorit untuk uji rutin. **WHITE BOX**: info penuh (kode sumber, kredensial admin, arsitektur) — cakupan maksimum.
> **Dimensi lain:** *announced test* (tim & SOC tahu jadwal) vs *unannounced test* (hanya pimpinan yang tahu, sekaligus menguji deteksi & respons SOC).

### Penjelasan

| Pendekatan | Info awal | Realisme | Kedalaman | Waktu | Cocok untuk |
|---|---|---|---|---|---|
| Black box | ~0 | tinggi | rendah–sedang | cepat | simulasi attacker eksternal, uji cepat |
| Grey box | sebagian (akun user) | sedang | tinggi | sedang | uji rutin, API internal, sprint security |
| White box | penuh (source code, arsitektur) | rendah | maksimum | paling lama | code review, audit mendalam, sebelum rilis besar |

Kekurangan yang disebut slide: black box bisa **melewatkan** banyak celah & hasilnya tidak konsisten; white box kurang merepresentasikan penyerang dari luar. Grey box jadi favorit karena bisa menemukan bug logika (butuh akun) tanpa kehilangan konteks eksternal.

### Contoh

Stack Node/Express + PostgreSQL: **white box** = baca `routes/*.js`, cari query yang tidak pakai parameter, cek `helmet`/CORS config. **grey box** = dapat akun `user` biasa, lalu coba akses `/api/admin/*`, ubah `:id`, cek respons. **black box** = hanya tahu `https://app.example.com`, mulai dari enumerasi subdomain & endpoint.

---

## 7 / Tahapan pengujian penetrasi (topik 07)

> **Siklus 6 tahap** — 01 RECONNAISSANCE (pengumpulan informasi: OSINT pasif & pemetaan aktif) → 02 SCANNING & ENUMERATION (peta port, layanan, versi, potensi kerentanan; Nmap, Nessus) → 03 GAINING ACCESS (eksploitasi kerentanan; Metasploit, payload kustom) → 04 MAINTAINING ACCESS (persistensi & lateral movement, dalam batas RoE) → 05 COVERING TRACKS (menguji apakah aktivitas terdeteksi blue team & log tersimpan) → 06 REPORTING & REMEDIATION (laporan, severity, rekomendasi, retest).
> Semua tahap dibatasi RoE — setiap aksi dicatat sebagai bukti laporan akhir.

### Istilah yang muncul

| Istilah | Arti |
|---|---|
| **Reconnaissance** | pengumpulan informasi target |
| **OSINT** | *Open Source Intelligence* — info dari sumber terbuka (WHOIS, DNS, LinkedIn, GitHub, Shodan) |
| **Passive recon** | tanpa menyentuh target langsung (cari di mesin pencari, arsip) |
| **Active recon** | menyentuh target (DNS lookup, HTTP request) — bisa tercatat di log target |
| **Footprinting** | memetakan "jejak" organisasi: domain, IP, teknologi, karyawan |
| **Enumeration** | menggali detail: port, service version, user, share, endpoint |
| **Banner grabbing** | ambil string identitas layanan (mis. `SSH-2.0-OpenSSH_9.6`) |
| **Gaining access** | memanfaatkan celah untuk masuk |
| **Payload** | kode/perintah yang dijalankan setelah celah berhasil |
| **Persistence** | cara bertahan setelah reboot/logout (cron, service, akun baru) |
| **Lateral movement** | pindah dari satu host ke host lain di jaringan |
| **Covering tracks** | menghapus jejak — di pentest justru dipakai **menguji** apakah log mendeteksi |
| **Retest** | uji ulang setelah patch untuk memastikan temuan tertutup |

### Contoh (satu temuan, dari tahap 1 sampai 6)

1. **Recon**: `curl -s https://app.example.com/` → header `X-Powered-By: Express`, ada `/api/v2`.
2. **Scanning/enum**: `ffuf`/`gobuster` nemu `/api/v2/users/1`; `nmap` di staging nemu port 5432 terbuka internal.
3. **Gaining access**: login user biasa → `GET /api/v2/users/2` mengembalikan data user lain (IDOR) → juga bocor `password_hash`.
4. **Maintaining access**: karena hash tanpa salt, satu akun bisa dipakai ulang (di lab saja). Di produksi: jangan, dan catat batas RoE.
5. **Covering tracks**: cek apakah request dengan status anomali masuk log & alert SOC — ini "bukti deteksi".
6. **Reporting**: tulis temuan IDOR + severity + langkah repro + rekomendasi (cek kepemilikan objek + `bcrypt`) → retest setelah patch.

---

## 8 / Jenis-jenis serangan siber (topik 08)

> 6 kategori — **01 Malware** (ransomware, spyware, infostealer, trojan, worm) · **02 Serangan aplikasi web** (SQL injection, XSS, CSRF, IDOR, file upload) · **03 Social engineering** (phishing, spear phishing, vishing, smishing, pretexting) · **04 Serangan jaringan** (man-in-the-middle, sniffing, DNS spoofing, DoS/DDoS) · **05 Serangan kredensial** (brute force, credential stuffing, password spraying) · **06 Serangan lanjutan** (zero-day, APT, supply chain, insider abuse).
> Kampanye nyata sering menggabungkan beberapa kategori: phishing → malware → lateral movement → ransomware.

### Penjelasan

| Kategori | Istilah | Arti singkat |
|---|---|---|
| Malware | ransomware | mengenkripsi data, minta tebusan |
| | spyware | memata-matai aktivitas |
| | infostealer | mencuri kredensial/cookie dari browser |
| | trojan | menyamar sebagai program sah |
| | worm | menyebar sendiri lewat jaringan |
| Web | SQL injection (SQLi) | input masuk ke query SQL |
| | XSS (*Cross-Site Scripting*) | script disuntik ke halaman, jalan di browser korban |
| | CSRF (*Cross-Site Request Forgery*) | browser korban dipaksa kirim request sah tanpa sadar |
| | IDOR | akses objek milik orang lain lewat ID yang bisa ditebak |
| | file upload | upload file berbahaya (webshell) |
| Social engineering | phishing / spear phishing | email/website palsu; "spear" = ditarget personal |
| | vishing / smishing | lewat telepon / SMS-WhatsApp |
| | pretexting | bikin cerita palsu untuk dapat info/akses |
| Jaringan | MITM | penyerang di tengah komunikasi (ARP spoof, rogue Wi-Fi) |
| | sniffing | menyadap paket (tshark/tcpdump) |
| | DNS spoofing | jawaban DNS dipalsukan → redirect ke situs palsu |
| | DoS/DDoS | bikin layanan tidak tersedia, sendiri / beramai-ramai (botnet) |
| Kredensial | brute force | coba semua kombinasi |
| | credential stuffing | pakai email:password bocor dari situs lain |
| | password spraying | satu password umum ke banyak akun (hindari lockout) |
| Lanjutan | zero-day | celah yang belum ada patch-nya |
| | APT | aktor negara, jangka panjang, stealth |
| | supply chain | serang vendor/dependency, bukan target langsung |
| | insider abuse | orang dalam menyalahgunakan akses |

### Contoh

Rantai serangan pada deck (dan ini yang sering terjadi nyata): email **phishing** ke karyawan → korban buka attachment → malware **infostealer** panen cookie sesi → penyerang pakai cookie itu (tanpa perlu password) → **lateral movement** ke server internal → deploy **ransomware**. Dari 6 tahap di topik 07, ini tahap 3→4 dengan pintu masuk kategori 03, bukan eksploit teknis.

---

## 9 / Kerentanan, eksploitasi, risiko & dampak (topik 09)

> **KERENTANAN** → **EKSPLOITASI** → **RISIKO** → **DAMPAK**. Kerentanan = celah/kelemahan (software usang, misconfig, kode lemah). Eksploitasi = kode/teknik yang memanfaatkannya (payload, script, trik). Risiko = kemungkinan dieksploitasi × dampak bisnisnya. Dampak = kebocoran data, kerugian finansial, downtime, reputasi, hukum.
> **Risiko = Kemungkinan × Dampak.** Mitigasi menutup kerentanan → kemungkinan turun → risiko menurun. Contoh: CVE-2021-44228 (Log4Shell) — CVSS **10.0 (Critical)**.
> Severity CVSS v3.1: Low 0.1–3.9 · Medium 4.0–6.9 · High 7.0–8.9 · Critical 9.0–10.0.

### Istilah di topik ini

| Istilah | Arti |
|---|---|
| **CVE** | *Common Vulnerabilities and Exposures* — ID unik per kerentanan publik, format `CVE-TAHUN-NOMOR` (mis. `CVE-2021-44228`) |
| **CVSS** | *Common Vulnerability Scoring System* — skor 0–10 untuk menilai keparahan; v3.1 masih paling umum, v4.0 lebih detail |
| **Base score** | skor inti dari sifat teknis celah (belum memperhitungkan environment organisasi) |
| **PoC** | *Proof of Concept* — bukti bahwa celah benar-benar bisa dieksploitasi |
| **Mitigasi** | tindakan menutup/mengurangi celah (patch, config, kontrol tambahan) |
| **Remediasi** | perbaikan tuntas sampai akar masalah |

### Penjelasan

Tiga hal yang sering dicampur pemula:

- **Kerentanan** = sifat sistemnya (contoh: query dibangun dengan string concat).
- **Eksploit** = cara memakainya (`' OR 1=1 --`).
- **Risiko** = peluang × dampak **di konteks organisasi**. Celah yang sama bisa Critical di server berisi data pelanggan, tapi Medium di lab tanpa data.

CVSS mengukur **keparahan teknis** (base score), bukan risiko bisnis. Karena itu laporan yang baik tetap menjelaskan dampak (data apa, berapa user, ada regulasi UU PDP atau tidak). CVSS juga punya *temporal* dan *environmental* score, tapi yang dipakai di tabel SLA biasanya base score.

Log4Shell jadi contoh bagus: library logging yang dipakai jutaan aplikasi Java, celah JNDI lookup → RCE tanpa autentikasi, CVSS 10.0. Satu baris log bisa jadi pintu masuk.

### Contoh

Login Express tanpa prepared statement:

```js
// rentan
const q = `SELECT * FROM users WHERE email = '${email}' AND password_hash = '${hash}'`;
```

Input `' OR '1'='1` → query mengembalikan user pertama → login bypass. Nilai: **Kerentanan** = string concat, **Eksploit** = payload tadi, **Risiko** = tinggi (login publik, data user), **Dampak** = akses akun, kebocoran data pribadi → UU PDP.

Perbaikan menurunkan **kemungkinan**: `SELECT ... WHERE email = $1` (parameterized), plus rate limit. Severity tidak berubah otomatis, tapi risiko turun.

---

## 10 / Dokumentasi & pelaporan (topik 10)

> **Anatomi laporan:** 1) Executive Summary — ringkasan risiko utama dalam bahasa manajemen. 2) Ruang Lingkup & Metodologi — apa yang diuji, kapan, kerangka apa. 3) Temuan & Severity — tiap temuan: deskripsi, bukti PoC, dampak, rekomendasi. 4) Prioritas Remediasi — roadmap perbaikan berdasarkan risiko. Lampiran: bukti lengkap (request/response, screenshot, detail CVSS).
> **Ciri laporan baik:** langkah reprodusibel & bukti jelas · dampak diterjemahkan ke risiko bisnis · bahasa netral tanpa menyalahkan pihak · diakhiri retest setelah patch.
> **Severity → SLA contoh:** Critical ≤7 hari · High ≤30 hari · Medium ≤90 hari · Low siklus berikutnya.

### Penjelasan

| Bagian | Pembaca | Isi wajib |
|---|---|---|
| Executive summary | manajemen/C-level | 3–5 paragraf: berapa temuan per severity, risiko terbesar, rekomendasi utama |
| Scope & methodology | auditor/klien | target, periode, pendekatan (black/grey/white), framework (PTES/WSTG), batasan |
| Findings | developer | judul, severity + CVSS vector, affected endpoint, langkah repro, bukti, dampak, fix |
| Remediation priority | PM/tech lead | urutan perbaikan berdasarkan risiko, bukan berdasarkan jumlah |
| Lampiran | semua | request/response mentah, screenshot, hash, log |

**SLA** = *Service Level Agreement*: tenggat perbaikan yang disepakati. Angka di slide (7/30/90/siklus berikutnya) itu contoh — organisasi bisa berbeda.

### Contoh

Potongan temuan yang bisa langsung dipakai:

```markdown
## F-01 — IDOR pada GET /api/orders/:id
Severity: High (CVSS 3.1: 7.5 — AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N)
Lokasi  : api.example.com /api/orders/1001
Repro   : 1) login sebagai userA  2) GET /api/orders/1001 dengan cookie userA
          3) respons 200 berisi order milik userB
Bukti   : [respons JSON + screenshot]
Dampak  : kebocoran data pesanan pelanggan (nama, alamat, no. HP) → risiko UU PDP
Fix     : cek kepemilikan objek: WHERE id=$1 AND user_id=$2; tambah test otorisasi
Retest  : setelah patch (v1.4.2) — 403 untuk objek milik user lain ✅
```

Executive summary-nya cukup 3 baris: "Ditemukan 1 High dan 2 Medium. Risiko utama: akses data pesanan lintas akun akibat tidak adanya pemeriksaan kepemilikan objek. Rekomendasi: patch otorisasi dalam 30 hari dan tambahkan test otomatis."

---

## Modul 2 — DVWA (ringkasan)

### 2.1 Apa itu DVWA

> **Damn Vulnerable Web Application (DVWA)** adalah aplikasi web PHP/MySQL yang sengaja dibuat rentan, dibuat oleh **Ryan Dewhurst (digininja)**, open source, dipakai luas di pelatihan. Tujuannya melatih profesional keamanan & developer mengenali celah umum sesuai pola **OWASP Top 10** di lingkungan legal & terkontrol.
> 10+ modul: Brute Force, Command Injection, SQL Injection, XSS (reflected/stored/DOM), File Upload & Inclusion, CSRF, dan lainnya. Tiap modul punya **4 tingkat**: Low, Medium, High, Impossible, plus tombol **View Source** untuk membandingkan kode rentan vs kode aman.

| Modul | Pelajaran inti |
|---|---|
| Brute Force | login tanpa lockout + pesan error informatif |
| Command Injection | input user masuk ke shell OS |
| SQL Injection | query dibangun dari input mentah |
| XSS (R/S/DOM) | script masuk ke HTML / DOM |
| File Upload & Inclusion | file berbahaya diproses server (LFI/RFI) |
| CSRF | aksi dijalankan tanpa persetujuan user |

**Istilah:** **OWASP** = *Open Worldwide Application Security Project* (komunitas nonprofit, bikin standar & tools); **OWASP Top 10** = daftar 10 risiko web paling kritis; **LFI/RFI** = *Local/Remote File Inclusion* — server menyertakan file lokal/jarak jauh dari input user.

### 2.2 Kenapa Docker (bukan XAMPP/LAMPP)

> Satu perintah: image sudah berisi Apache + MySQL + PHP · terisolasi dari Kali, host tetap bersih · identik & reproducible di semua mesin · berhenti/hapus container = sistem kembali polos · gampang di-reset kapan pun.

| Aspek | Manual (XAMPP/LAMPP) | Docker |
|---|---|---|
| Instalasi | Apache, MariaDB, PHP satu-satu | 1 perintah `docker run` |
| Versi | harus cocok dengan DVWA, sering bentrok | dibundel di image |
| Port | bentrok dengan service Kali | mapping port terkontrol |
| Sisa | config & DB menempel di host | `--rm` = hilang |
| Pindah mesin | ulang dari nol | tarik image, jalan |

**Istilah:** **XAMPP** = *Cross-Platform (X) Apache MariaDB PHP Perl*; **LAMPP** = varian Linux-nya. **Image** = template read-only; **container** = instance jalan dari image; **port mapping** `-p host:container`.

### 2.3 Empat langkah pasang

> 1) Prasyarat: Kali rolling + sudo + internet + RAM ≥2 GB + disk ±1 GB + port 80 kosong. 2) Install & verifikasi Docker. 3) Deploy container. 4) Akses & setup awal (login `admin`/`password` → Create/Reset Database).

```bash
# 1 — prasyarat
sudo apt update && sudo apt upgrade -y
docker --version              # "command not found" = belum terpasang
sudo ss -tulpn | grep :80     # pastikan port 80 kosong

# 2 — install & verifikasi
sudo apt install -y docker.io
sudo systemctl enable docker --now
sudo docker version           # Client & Server harus tampil
sudo docker run hello-world   # uji end-to-end

# 3 — deploy (opsi A: single container, resmi)
sudo docker run --rm -it -p 80:80 vulnerables/web-dvwa

# 4 — akses
# browser -> http://localhost -> login admin / password
# menu Setup / Reset DB -> Create / Reset Database
```

Catatan teknis (dari slide + hasil uji):

- `docker.io` dipakai karena nama paket `docker` di Kali sudah dipakai aplikasi lain (*docking*).
- Tanpa sudo: `sudo usermod -aG docker $USER` lalu logout-login.
- `--rm` = container terhapus saat berhenti; `-it` = interaktif + log di terminal; `-p 80:80` = host:container.
- **Opsi B (resmi, compose):** `git clone https://github.com/digininja/DVWA.git && cd DVWA && docker compose up` → akses `http://localhost:4280` (bukan 80).
- Peringatan merah **reCAPTCHA** & **allow_url_include** boleh diabaikan — hanya wajib untuk modul *Insecure CAPTCHA* dan *RFI*.

### 2.4 Empat level keamanan

| Level | Isi | Gunanya |
|---|---|---|
| Low | tanpa proteksi | pahami bentuk murni serangan |
| Medium | proteksi lemah, sanitasi parsial (sering client-side) | latih bypass dasar |
| High | proteksi kuat tapi desain masih salah | latih bypass lanjutan, mirip CTF |
| Impossible | implementasi benar & aman | rujukan mitigasi yang tepat |

**Istilah:** **CTF** = *Capture The Flag* — kompetisi keamanan mencari "flag".

Urutan belajar yang disarankan slide: Low → Medium → High → tutup dengan baca **View Source** level Impossible.

### 2.5 Manajemen container & troubleshooting

```bash
sudo docker ps                 # container berjalan
sudo docker ps -a              # semua, termasuk yang berhenti
sudo docker logs <NAMA/ID>     # diagnosa
sudo docker stop <NAMA/ID>     # --rm -> otomatis terhapus
sudo docker images             # daftar image lokal
sudo docker rmi <IMAGE>        # hapus image

# opsi compose
docker compose stop / start    # pause & lanjut (data tetap)
docker compose down            # hapus container, volume DB tetap
docker compose down -v         # reset pabrik: DB ikut terhapus
docker compose pull && docker compose up -d
docker compose logs -f
```

| Gejala | Penyebab | Solusi |
|---|---|---|
| `permission denied ... /var/run/docker.sock` | user di luar grup docker | pakai sudo, atau `usermod -aG docker $USER` + login ulang |
| `port is already allocated` | Apache/service lain di :80 | `sudo systemctl stop apache2`, atau `-p 8080:80` |
| `Could not connect to the database service` | DB belum diinisialisasi | klik Create / Reset Database, tunggu ±10 detik, refresh |
| peringatan reCAPTCHA / allow_url_include | opsi modul tertentu | abaikan |
| container berhenti sendiri | flag `-it` hilang / image korup | jalankan ulang, cek `docker logs` |
| compose gagal pull | cache/versi compose | `docker compose pull && up -d` |

Catatan: pada image 1-container, **database ikut hilang** saat container dihapus → jalankan Create/Reset Database lagi di sesi berikutnya.

### 2.6 Etika & legalitas

> DVWA hanya untuk lab milik sendiri. Mengakses, menyadap, atau merusak sistem tanpa izin adalah tindak pidana — di Indonesia diatur **UU ITE** (terakhir direvisi **UU No. 1 Tahun 2024**), termasuk **Pasal 30** tentang akses ilegal. Targetkan hanya localhost.

Langkah berikutnya menurut slide: naikkan level Low → Impossible per modul, coba Burp Suite Community & sqlmap, lalu lanjut ke **OWASP Juice Shop** dan **PortSwigger Web Security Academy**.

---

## Lab — DVWA (dijalankan & diverifikasi 12 Des 2026)

Semua output di bawah ini **hasil nyata** dari container, bukan contoh karangan. Image: `vulnerables/web-dvwa:latest` (DVWA v1.10 *Development*).

### Langkah 1 — jalankan container

```bash
# kalau port 80 kosong (sesuai slide)
docker run --rm -it -p 80:80 vulnerables/web-dvwa

# kalau :80 sudah dipakai (mis. apache2) -> pakai 8080
docker run --rm -it -p 8080:80 vulnerables/web-dvwa
```

Yang harus kelihatan: log `Starting services` lalu `DVWA ready`. Biarkan terminal ini terbuka.

### Langkah 2 — login & inisialisasi database

Buka `http://localhost` (atau `http://localhost:8080`). Login `admin` / `password`.

> ⚠️ Kalau setelah login kamu dilempar ke `setup.php`, artinya database belum ada. Klik **Create / Reset Database** di menu kiri, tunggu, lalu login lagi.

Output nyata waktu setup: `Database has been created. 'users' table was created. Data inserted into 'users' table. 'guestbook' table was created.`

Catatan teknis hasil uji: DVWA v1.10 memakai **token anti-CSRF** (`user_token`) di form login, setup, dan security — jadi kalau kamu mengotomasi pakai curl/requests, token harus diambil dulu. Dari browser tidak masalah (token dikirim otomatis).

### Langkah 3 — set level Low

Menu **DVWA Security** → pilih `low` → Submit.

### Langkah 4 — SQL Injection

Buka **SQL Injection**, isi `1`, Submit. Output nyata:

```
ID: 1
First name: admin
Surname: admin
```

Lanjut dump seluruh tabel `users` dengan UNION:

```
1' UNION SELECT user, password FROM users-- -
```

Output nyata (terpotong):

```
First name: admin    Surname: 5f4dcc3b5aa765d61d8327deb882cf99
First name: gordonb  Surname: e99a18c428cb38d5f260853678922e03
```

Buktikan hash-nya tanpa salt:

```bash
printf 'password' | md5sum    # 5f4dcc3b5aa765d61d8327deb882cf99
printf 'abc123'   | md5sum    # e99a18c428cb38d5f260853678922e03
```

Dua-duanya cocok → password disimpan sebagai MD5 polos. Inilah kenapa `bcrypt`/`argon2` wajib.

### Langkah 5 — Command Injection

Modul **Command Injection** ("Ping a device"), input:

```
127.0.0.1; id
```

Output nyata:

```
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

Artinya input masuk ke shell dan perintah tambahan ikut jalan sebagai user web server.

### Langkah 6 — Reflected XSS

Modul **XSS (Reflected)**, isi name dengan:

```html
<script>alert(1)</script>
```

Output nyata: halaman membalas `Hello alert(1)` — tag `<script>` tidak di-escape, browser akan menjalankannya. Karena ada tombol **View Source**, bandingkan dengan level Impossible yang memakai `htmlspecialchars`.

### Langkah 7 — bandingkan Low vs Impossible (bukti mitigasi)

Di level **Impossible**, payload UNION yang sama menghasilkan **kosong**:

```
User ID:
```

Tidak ada `First name` sama sekali — validasi + prepared statement menolak payload. Ini bukti paling cepat bahwa mitigasinya benar, bukan cuma "kelihatan aman".

### Langkah 8 — reset & bersihkan

```bash
# reset database dari UI: Setup / Reset DB -> Create / Reset Database
# hentikan container (--rm -> otomatis terhapus)
Ctrl+C
```

### Checklist screenshot (simpan di `ss/`)

| # | File | Isi |
|---|---|---|
| 1 | `03-a1-docker-run.png` | perintah `docker run` + log DVWA ready |
| 2 | `03-a2-login.png` | halaman login DVWA |
| 3 | `03-a3-setup-db.png` | pesan hijau "Database has been created" |
| 4 | `03-a4-security-low.png` | menu DVWA Security = low |
| 5 | `03-a5-sqli-normal.png` | `id=1` → data admin |
| 6 | `03-a6-sqli-union.png` | dump user + hash |
| 7 | `03-a7-md5-crack.png` | `printf 'password' \| md5sum` cocok dengan hash |
| 8 | `03-a8-cmd-injection.png` | `uid=33(www-data)` |
| 9 | `03-a9-xss.png` | alert / `Hello alert(1)` |
| 10 | `03-a10-impossible.png` | level Impossible, payload ditolak |
| 11 | `03-a11-view-source.png` | perbandingan source low vs impossible |
| 12 | `03-a12-docker-ps.png` | `docker ps` / `docker logs` |

---

## Tugas pertemuan 03

1. **RoE mini** (½ halaman): target DVWA lokal, tulis scope, window, teknik terlarang, stop condition, kontak.
2. **Satu modul DVWA dibedah**: pilih SQL Injection *atau* Command Injection. Screenshot Low, Medium (kalau bisa bypass), dan Impossible. Jelaskan **kenapa** payload gagal di level tinggi — baca View Source, jangan tebak.
3. **Laporan temuan** pakai format F-01 di atas: judul, severity + CVSS, langkah repro, bukti, dampak, fix. Maksimal 1 halaman.
4. **Mapping framework**: satu temuanmu, petakan ke PTES (fase mana) dan WSTG (ID test case mana).

---

## Quiz

1. Apa bedanya pentest dan red teaming?
2. Kenapa grey hat tetap ilegal walau tidak merusak?
3. Sebutkan 3 pilar keabsahan pengujian dan 1 contoh dokumen untuk masing-masing.
4. Apa yang diukur CVSS, dan apa yang **tidak** diukur?
5. Kalau temuan High dan SLA-nya 30 hari, kapan kamu harus retest?
6. Kenapa level Impossible di DVWA penting untuk developer, bukan cuma untuk pentester?

<details>
<summary>Kunci jawaban</summary>

1. Pentest: scope sempit & terukur, fokus menemukan celah. Red teaming: simulasi adversary penuh (stealth, boleh social engineering), tujuan utamanya menguji deteksi & respons.
2. Karena izin pemilik tidak pernah ada — pilar otorisasi gagal. Niat baik tidak mengubah status hukum.
3. Otorisasi tertulis (SOW/kontrak), ruang lingkup & RoE (daftar IP + jendela waktu), akuntabilitas (log + laporan).
4. Keparahan **teknis** celah (base score). Tidak mengukur risiko bisnis, nilai data, atau konteks lingkungan — itu tugas analisis risiko.
5. Paling lambat hari ke-30 setelah patch dirilis; idealnya lebih awal, setelah patch ter-deploy.
6. Karena View Source level Impossible adalah contoh implementasi aman — developer bisa meniru pola yang benar (prepared statement, escaping, API berparameter).

</details>

---

## Glosarium

| Singkatan | Kepanjangan | Catatan |
|---|---|---|
| APT | Advanced Persistent Threat | aktor negara, jangka panjang |
| CVE | Common Vulnerabilities and Exposures | ID kerentanan publik |
| CVSS | Common Vulnerability Scoring System | skor 0–10 |
| CSIRT / IRT | Computer Security Incident Response Team / Incident Response Team | penanganan insiden |
| CSRF | Cross-Site Request Forgery | request dipaksa dari browser korban |
| CTF | Capture The Flag | kompetisi keamanan |
| DVWA | Damn Vulnerable Web Application | lab web rentan |
| GRC | Governance, Risk & Compliance | kebijakan, risiko, audit |
| IDOR | Insecure Direct Object Reference | akses objek via ID |
| LFI / RFI | Local / Remote File Inclusion | include file dari input |
| MASTG | Mobile Application Security Testing Guide | panduan uji mobile |
| MITM | Man-in-the-Middle | penyerang di tengah komunikasi |
| MoU | Memorandum of Understanding | kesepakatan awal |
| NDA | Non-Disclosure Agreement | perjanjian kerahasiaan |
| NIST SP 800-115 | National Institute of Standards and Technology Special Publication 800-115 | panduan assessment |
| OSINT | Open Source Intelligence | info dari sumber terbuka |
| OSSTMM | Open Source Security Testing Methodology Manual | metodologi kuantitatif |
| OWASP | Open Worldwide Application Security Project | komunitas & standar web |
| PCI DSS | Payment Card Industry Data Security Standard | standar industri kartu |
| PoC | Proof of Concept | bukti eksploitasi |
| PTES | Penetration Testing Execution Standard | 7 fase |
| RAV | Risk Assessment Value | metrik OSSTMM |
| RoE | Rules of Engagement | aturan main teknis |
| SLA | Service Level Agreement | tenggat perbaikan |
| SOC | Security Operations Center | monitoring 24/7 |
| SOW | Statement of Work | dokumen kontrak |
| SQLi | SQL Injection | injeksi query |
| UU ITE | Undang-Undang Informasi & Transaksi Elektronik | UU 11/2008 → 19/2016 → 1/2024 |
| UU PDP | Undang-Undang Pelindungan Data Pribadi | UU 27/2022 |
| WSTG | Web Security Testing Guide | checklist uji web |
| XAMPP / LAMPP | Cross-Platform (X) Apache MariaDB PHP Perl | stack web lokal |
| XSS | Cross-Site Scripting | injeksi script ke halaman |

---

## Sumber & status verifikasi

| Klaim | Status |
|---|---|
| Semua output lab (SQLi, UNION, hash, `uid=33`, XSS, Impossible) | ✅ dijalankan 12 Des 2026 di `vulnerables/web-dvwa:latest` |
| DVWA butuh Create/Reset Database & token CSRF di v1.10 | ✅ terverifikasi |
| `printf 'password' \| md5sum` = `5f4dcc3b…` | ✅ terverifikasi |
| Angka sanksi UU ITE (6–8 tahun, Rp800 juta), UU PDP 2%, SLA 7/30/90 hari | 📄 mengikuti slide; belum dicek ulang ke teks UU |
| CVSS Log4Shell 10.0 (`CVE-2021-44228`) | 📄 dari slide; skor publik memang 10.0 |
| UU ITE terakhir diubah UU 1/2024 | 📄 dari slide |

Aturan main: semua teknik di catatan ini hanya untuk lab milik sendiri (DVWA lokal, container milikmu). Di luar itu butuh izin tertulis — Pasal 30 UU ITE tidak peduli niatmu.
