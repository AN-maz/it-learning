# Pertemuan 06 — HTTP, OWASP Top 10 & Klasifikasi Vulnerability

> **Sumber:** MDN (Mozilla Developer Network) *Understanding HTTP* & *Overview of HTTP* · RFC 9110 *HTTP Semantics* (`httpwg.org/specs/rfc9110.html`) · Wikipedia *OSI model* (akses 22 Des 2026) · OWASP (*Open Web Application Security Project*) Top 10:2021 (`owasp.org/Top10/2021`) & 2025 (`owasp.org/Top10` + repo `OWASP/Top10`) · PortSwigger Web Security Academy · MITRE CWE · FIRST CVSS (v3.1/v4.0) · NVD (National Vulnerability Database)
> **Dicatat:** 20 Des 2026 · **Revisi 2:** alur ajar A→G (target: pemahaman, bukan hafalan) · **Revisi 3 (22 Des 2026):** bagian A4 — HTTP dalam konteks model OSI (teori, tanpa lab) · **Revisi 4 (22 Des 2026):** semua singkatan di-ekspansi kepanjangannya di kemunculan pertama
> **Cara baca:** tiap konsep pakai alur **A Gambaran → B Inti → C Cara kerja → D Analogi → E Contoh → F Hubungan → G Kesimpulan**. Prinsipnya: jangan cuma tahu **APA** sesuatu itu — pahami juga **MENGAPA** dan **BAGAIMANA** cara kerjanya.

---

## Peta satu pertemuan

| # | Bagian | Isi singkat |
|---|--------|-------------|
| A1 | HTTP — Request & Response | struktur pesan, method, status code, header |
| A2 | HTTP — Stateless & Sesi | cookie → session → token (jembatan ke auth vuln) |
| A3 | HTTP — yang penting buat security | security header, CORS, cache poisoning, request smuggling |
| A4 | HTTP dalam konteks model OSI | posisi L7, 7 lapisan (garis besar), enkapsulasi, HTTPS/TLS, diagnosis per layer |
| B1 | OWASP Top 10:2021 | A01–A10 (kelas risiko) |
| B2 | OWASP 2025 vs 2021 | apa yang berubah |
| C1 | Taksonomi | CWE vs CVE vs CVSS vs EPSS |
| C2 | Katalog vuln standar | SQLi, XSS, CSRF, SSRF + lainnya |
| D | Lab & latihan | tautan `lab/poc-dvwa/` + PortSwigger on-demand |
| E | Glosarium + Quiz + Sumber | |

Alurnya sengaja: **HTTP dulu** (biar paham "alat"-nya) → **OWASP** (peta risiko makro) → **vuln standar** (mikro, satu-satu). Kenapa urutnya penting: sebagian besar vuln web itu *bocornya ada di cara aplikasi membaca/menulis HTTP*.

---

# A — HTTP: fondasi protokol

## A1 / Request & Response

### A. Gambaran sederhana
Bayangin kamu mau nanya sesuatu ke tetangga di seberang jalan. Kamu teriak (kirim pertanyaan), tetangga mendengar, lalu teriak balik (jawab). Tiap nanya, kamu harus menyebut lagi siapa kamu dan mau tanya apa — tidak ada "ingat-ingatan". Web itu persis gini: browser "teriak" ke server, server "teriak balik".

### B. Inti konsep
HTTP (*Hypertext Transfer Protocol*) itu protokol **request/response** di atas TCP (*Transmission Control Protocol*). Klien (browser) mengirim **request**, server membalas **response**. Tiap pesan terdiri dari 3 blok: **start line → header → body**.

### C. Bagaimana cara kerjanya
1. Browser mengirim **request**: `METHOD + alamat + versi` (mis. `GET /api/produk/123 HTTP/1.1`) + header (cookie, user-agent) + body (khusus POST/PUT).
2. Server **membaca** request itu, **memproses** (mis. query ke database), lalu **membalas**.
3. Balasan = **status line** (`HTTP/1.1 200 OK`) + header + body (isinya, mis. JSON — *JavaScript Object Notation*).
4. Browser menerima dan menampilkannya ke user. Satu putaran selesai.

Metode yang umum: `GET` (baca), `POST` (kirim/bikin), `PUT` (ganti utuh), `PATCH` (ganti sebagian), `DELETE` (hapus). Status code ada 5 kelas: `1xx` informasi, `2xx` sukses (`200`/`201`/`204`), `3xx` redirect (`301`/`302`), `4xx` salah klien (`400`/`401`/`403`/`404`/`429`), `5xx` salah server (`500`/`502`/`503`).

### D. Analogi (dengan mapping)
Bayangin **memesan di restoran**:
- `METHOD + URL` = **menu apa yang kamu minta** (GET = "minta/lihat", POST = "pesan + kirim bahan").
- `header` = **identitas & preferensi** (nama meja, "pedas sedikit") — info pendamping, bukan makanannya.
- `status code` = **status pesanan** (200 = "sudah jadi", 404 = "menunya ga ada", 500 = "dapur bermasalah").
- `body` = **makanannya sendiri** (isi yang benar-benar kamu dapat).

### E. Contoh teknis (Node/Express)
```js
app.get('/api/produk/:id', (req, res) => {
  db.query('SELECT * FROM produk WHERE id = $1', [req.params.id])
    .then(({ rows }) => {
      if (!rows.length) return res.status(404).json({ error: 'tidak ditemukan' });
      res.json(rows[0]);                    // 200 OK + body JSON
    })
    .catch(() => res.status(500).json({ error: 'server error' }));
});
```
- `req.params.id` = datang dari `:id` di URL (request).
- `db.query(...$1, [req.params.id])` = proses (ambil data dari PostgreSQL, **parameterized** → aman dari SQLi).
- `res.json(rows[0])` = output (body 200).
- `res.status(404)` / `res.status(500)` = status line kalau tidak ditemukan / DB error.

### F. Hubungan
Ini fondasi semua bagian lain: A2 (sesi) numpang di header `Cookie`, A3 (security) mengatur header + origin, dan hampir semua vuln di bagian C menyerang salah satu dari 3 blok ini (start line, header, atau body).

### G. Kesimpulan
HTTP = request/response; tiap pesan punya start line + header + body. Status code = "status" balasan (2xx sukses, 4xx salah klien, 5xx salah server). Semua keamanan web pada akhirnya soal **bagaimana aplikasi membaca dan menulis** 3 blok ini.

---

## A2 / HTTP stateless & Sesi

### A. Gambaran sederhana
Masalah dari A1: HTTP **stateless** — server tidak "ingat" siapa yang barusan request. Kalau kamu sudah login di browser tapi server tidak mengenalmu, kamu harus login ulang di setiap halaman. Kenyamanan dan keamanan sama-sama numpang di sini.

### B. Inti konsep
Supaya server bisa mengenali "ini masih orang yang sama", dipakai **cookie** + **sesi/token**. Server memberi tanda pengenal, browser menyimpannya, lalu mengirimnya kembali di setiap request.

### C. Bagaimana cara kerjanya
1. User login → server membuat tanda pengenal dan mengirim lewat header `Set-Cookie: sid=abc123`.
2. Browser **menyimpan** cookie itu.
3. Setiap request berikutnya, browser otomatis ikut mengirim `Cookie: sid=abc123`.
4. Server membaca `sid`, mengecek ke store (DB/Redis) → tahu ini user mana dan izinnya apa.

Ada dua model: **session-based** (`sid` = pointer ke data di server, bisa dihapus saat logout) dan **token-based/JWT** (*JSON Web Token* — klaimnya ada di token yang ditandatangani; server tidak perlu menyimpan).

### D. Analogi (dengan mapping)
Bayangin **gelang keanggotaan di gym**:
- `Set-Cookie` = **gym memberi gelang** saat kamu mendaftar (server memberi tanda).
- Browser menyimpan = **kamu memakai gelang itu** di pergelangan tangan.
- Tiap datang kamu tunjukkan gelang = **petugas mengecek gelangmu** di tiap pintu (browser mengirim cookie kembali).
- Session-based = **gelang hanya berlaku selama keanggotaanmu aktif di database gym** (server bisa mencabut).
- Token-based = **gelang berisi QR yang bisa diverifikasi di mana saja** tanpa nanya ke database (stateless, sulit dicabut sebelum kadaluarsa).

### E. Contoh teknis (Node/Express)
```js
res.cookie('sid', req.sessionID, {
  httpOnly: true,   // JS di browser ga bisa baca -> anti curi cookie lewat XSS (Cross-Site Scripting)
  secure: true,     // cuma dikirim lewat HTTPS (HTTP Secure)
  sameSite: 'Lax'   // browser ga ikut kirim di request lintas-situs -> anti CSRF (Cross-Site Request Forgery)
}).send({ ok: true });
```
- `httpOnly` = cookie tidak bisa dibaca `document.cookie` (mitigasi XSS yang mencuri cookie).
- `secure` = tidak bocor di jaringan tidak aman.
- `sameSite` = mitigasi CSRF.

### F. Hubungan
Carrier-nya (cookie/token) inilah yang membuat A01 dan A07 (auth) bisa diserang: cookie/token yang bocor atau tidak aman = penyerang "menjadi" kamu. Jadi keamanan sesi ≈ keamanan aplikasi.

### G. Kesimpulan
HTTP stateless → butuh cookie/sesi/token agar server "mengingat" user. Dua model: session (server-side, bisa dicabut) vs token/JWT (self-contained, sulit dicabut). Flag `httpOnly`/`secure`/`sameSite` adalah kontrol keamanan, bukan dekorasi.

---

## A3 / HTTP yang penting buat security

### A. Gambaran sederhana
Banyak "kebocoran" web itu bukan gara-gara password lemah, tapi gara-gara **header tidak diatur, origin tidak dicek, atau cache bisa diracuni.** Ini bagian yang paling sering terlewat developer.

### B. Inti konsep
Ada 4 hal di layer HTTP yang kalau salah setting langsung menjadi lubang: **security header**, **CORS**, **web cache poisoning**, dan **HTTP request smuggling.**

### C. Bagaimana cara kerjanya (satu-satu)
- **Security header** = baris di response yang "menutup" serangan tertentu (CSP — *Content Security Policy* — anti-XSS, X-Frame-Options anti-clickjacking, HSTS — *HTTP Strict Transport Security* — memaksa HTTPS).
- **CORS** (*Cross-Origin Resource Sharing*) = aturan "situs mana yang boleh membaca response API-mu" (API = *Application Programming Interface*). Default browser: hanya situs yang sama (same-origin). Kalau di-set `*` sambil boleh membawa auth → **siapa pun** bisa memanggil dan membaca data-mu.
- **Cache poisoning** = penyerang "meracuni" cache (CDN — *Content Delivery Network* — /proxy) sekali, lalu **response beracun itu yang disajikan ke user lain** tanpa perlu men-XSS mereka satu-satu.
- **Request smuggling** = dua server di stack (proxy + origin) **mem-parsing request dengan cara berbeda** → penyerang menyisipkan payload yang "menjadi body" di proxy tapi "menjadi header" di origin → **sesi user A jadi user B.**

### D. Analogi (mapping — untuk CORS)
Bayangin **resepsionis gedung yang hanya boleh memberi data ke orang yang memakai kartu gedung yang sama.** CORS = aturan resepsionis itu. Default: "cuma kartu gedung yang sama boleh". `Access-Control-Allow-Origin: *` = resepsionis bilang "ya, **siapa saja** boleh meminta data" → orang luar bisa menyalin data penghuni.

### E. Contoh teknis (Node/Express)
```js
// RENTAN
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', '*'); // ❌ siapa pun boleh baca
  next();
});

// AMAN: whitelist origin + pakai helmet
const helmet = require('helmet');
app.use(helmet()); // set CSP, X-Frame-Options, HSTS, nosniff
app.use((req, res, next) => {
  const allow = ['https://toko.com'];
  const origin = req.headers.origin;
  if (allow.includes(origin)) res.setHeader('Access-Control-Allow-Origin', origin);
  next();
});
```

### F. Hubungan
Langsung nyambung ke OWASP **A01** (access control) dan **A05** (misconfiguration), serta ke vuln **XSS/CSRF/SSRF** di bagian C.

### G. Kesimpulan
Layer HTTP bukan cuma "kirim data" — header, origin, cache, dan cara parsing request adalah **permukaan serangannya**. Setting yang benar di sini menutup banyak vuln sebelum payload sempat masuk.

---

## A4 / HTTP dalam konteks model OSI (revisi 3)

> Penambahan: posisi protokol HTTP di dalam model lapisan OSI — teori, tanpa lab.

### A. Gambaran sederhana
Bagian A1–A3 menjelaskan *apa* HTTP dan *bagaimana* ia bekerja. Bagian ini menjawab pertanyaan di atasnya: **di mana** HTTP berada dalam arsitektur jaringan secara keseluruhan, dan apa implikasinya bagi diagnosis masalah serta analisis serangan.

### B. Inti konsep
**OSI** (kepanjangan: *Open Systems Interconnection*) adalah **model referensi** — suatu kerangka konseptual, bukan protokol — yang diterbitkan **ISO** (*International Organization for Standardization*, organisasi standar internasional) pada tahun 1984 sebagai standar **ISO/IEC 7498-1**. Model ini menggambarkan komunikasi antara dua sistem sebagai **tujuh lapisan abstraksi**: setiap lapisan melayani lapisan di atasnya dan dilayani oleh lapisan di bawahnya, mulai dari transmisi bit di media fisik (lapisan 1) hingga data aplikasi (lapisan 7).

Perlu dibedakan dua hal: **model referensi** (OSI) adalah kerangka untuk mempelajari dan mendiskusikan arsitektur jaringan, sedangkan **model implementasi** (suku protokol **TCP/IP**, *Transmission Control Protocol/Internet Protocol*) adalah yang benar-benar dijalankan internet. HTTP berjalan di atas model implementasi, namun pembicaraannya memakai kosakata model referensi.

### C. Bagaimana cara kerjanya

**C1. Tujuh lapisan (garis besar).** Setiap lapisan menambah satu fungsi spesifik; hanya lapisan 7 yang membawa isi aplikasi.

| # | Lapisan | Fungsi inti | Contoh protokol |
|---|---------|-------------|-----------------|
| 7 | **Aplikasi** | antarmuka antara aplikasi dengan layanan jaringan; menentukan format pesan | **HTTP**, HTTPS, DNS, SMTP |
| 6 | **Presentasi** | penerjemahan format data, kompresi, dan enkripsi | — (praktisnya dipegang oleh TLS, lihat C4) |
| 5 | **Sesi** | membuka, mengelola, dan menutup *sesi* komunikasi antar aplikasi | — (praktisnya dipegang mekanisme lapisan lain) |
| 4 | **Transport** | pengiriman *end-to-end*, penomoran segmen, dan pemulihan kesalahan | **TCP** (andal, berorientasi koneksi), **UDP** (*User Datagram Protocol*) |
| 3 | **Jaringan** | pengalamatan logis (alamat **IP** — *Internet Protocol*) dan perutean (*routing*) antar jaringan | **IPv4**, IPv6, ICMP (*Internet Control Message Protocol*) |
| 2 | **Tautan Data** | pengalamatan fisik (alamat **MAC** — *Media Access Control*) antar dua perangkat pada tautan yang sama; pembentukan *frame* | **Ethernet**, Wi-Fi (802.11) |
| 1 | **Fisik** | transmisi **bit** dalam bentuk sinyal listrik, cahaya, atau gelombang radio | kabel tembaga, serat optik |

**C2. Posisi HTTP.** HTTP adalah protokol **lapisan aplikasi (7)**: ia menentukan *isi dan format* pesan (method, header, status code, body), tetapi **tidak menentukan cara data sampai** — tugas itu sepenuhnya didelegasikan ke lapisan di bawahnya. MDN merumuskannya: "HTTP is on top, at the application layer ... the underlying layers are mostly irrelevant to the description of HTTP." Dalam praktik, HTTP diangkut **TCP** — port **80** untuk HTTP tanpa enkripsi (*clear-text*), port **443** untuk HTTPS; secara teori protokol transport andal apa pun dapat dipakai.

**C3. Perjalanan satu request: enkapsulasi.** Saat browser mengirim `GET /api/produk/123 HTTP/1.1`, pesan itu turun lapisan demi lapisan; **setiap lapisan membungkus pesan dari lapisan di atasnya dengan header miliknya sendiri** (proses ini disebut **enkapsulasi**):

| Lapisan | Yang ditambahkan | Alamat / penanda yang dipakai |
|---------|------------------|------------------------------|
| 7 Aplikasi | pesan HTTP utuh (start line + header + body) | — (isi pesan) |
| 4 Transport | header **TCP**: port asal, port tujuan, nomor urut (*sequence number*), pengakuan (*acknowledgment*) | port, mis. `49152 → 443` |
| 3 Jaringan | header **IP**: alamat asal, alamat tujuan, *Time To Live* (TTL) | alamat **IP**, mis. `192.168.1.10 → 142.250.8.46` |
| 2 Tautan Data | *frame* Ethernet: alamat **MAC** asal & tujuan + trailer | **MAC**, mis. MAC host → MAC router |
| 1 Fisik | deretan **bit** (sinyal di media) | — |

Di sisi penerima, prosesnya **berkebalikan** (**dekapsulasi**): setiap lapisan membuka bungkaman, membaca header-nya, lalu menyerahkan isi ke lapisan di atasnya. Inilah alasan tampilan **Wireshark**: satu *frame* memperlihatkan header Ethernet, IP, TCP, **dan** HTTP secara bersamaan.

**C4. HTTPS dan posisi TLS.** **TLS** (*Transport Layer Security*) adalah protokol yang **mengenkripsi** koneksi; ia menggantikan **SSL** (*Secure Sockets Layer*) yang sudah dinyatakan usang. Dalam model referensi, enkripsi adalah tugas **lapisan presentasi (6)**; namun TLS versi modern diimplementasikan **di atas TCP (lapisan 4)** dan di bawah HTTP (lapisan 7). Dampak praktisnya: pengamat di lapisan 1–4 hanya dapat melihat **alamat IP, port, dan metadata** — isi pesan HTTP (lapisan 7) **tidak dapat dibaca** karena terenkripsi. Inilah fungsi utama HTTPS, dan alasan HSTS (A3) memaksa penggunaannya.

### D. Analogi (dengan mapping)
Satu analogi utuh: **mengirim surat lewat layanan pos**.
- Isi surat = pesan **HTTP** (lapisan 7) — hanya penerima yang memahaminya.
- Amplop berisi nomor resi = header **TCP** (lapisan 4) — resi menjamin surat sampai utuh dan berurutan; bila segmen hilang, pos mengirim ulang (*retransmisi*).
- Alamat lengkap pada amplop + pemilahan di kantor pos = alamat **IP** + perutean (lapisan 3) — menentukan jalur antar wilayah.
- Kurir yang mengantar antar dua titik pada tautan terakhir = alamat **MAC** / Ethernet (lapisan 2) — hanya mengetahui perangkat asal dan tujuan pada tautan yang sama.
- Jalan, truk, dan jaringan kabel = **lapisan fisik** (1) — media tempat bit berjalan.
- Surat dikunci dalam brankas terenkripsi = **TLS/HTTPS** — kantor pos dan kurir tahu *ke mana* surat dikirim (metadata), tetapi **tidak dapat mengetahui isinya**.

### E. Contoh (Node/Express + diagnosis)
**E1. Diagnosis: gejala menentukan lapisan yang dicek** (urutan bawah–atas; polanya sudah ada di pertemuan02):

| Gejala | Lapisan yang dicurigai |
|---|---|
| `ping` tidak membalas | L1–L3 (fisik, tautan data, perutean) |
| `curl: (7) Connection refused` pada port 443 | **L4** — port tidak didengar: layanan di server mati (bukan masalah jaringan) |
| `curl: (6) Could not resolve host` | **L7** — **DNS** (*Domain Name System*) gagal (resolusi nama, bukan TCP) |
| Koneksi terbentuk, tetapi data tidak selesai | L4 (keandalan TCP) atau L7 (logika aplikasi) |

**E2. Siapa yang melihat apa.** Server Node/Express di `192.168.1.50:3000` menerima request dari `192.168.1.10:49152`:
- Router di rumah hanya membaca **header Ethernet (L2) + IP (L3)**: ia meneruskan *frame*, tidak membuka TCP maupun HTTP.
- ISP dapat memblokir atau memantau berdasarkan **alamat IP + port (L3–L4)** — inilah lapisan yang dapat diserang dengan **pemindaian port** (*port scanning*) dan **DDoS** (*Distributed Denial of Service*; lihat pertemuan02).
- Isi request `GET /api/produk/123` (L7) hanya dapat dibaca server tujuan — dan bila memakai TLS, **tidak dapat dibaca oleh pihak mana pun** di antara keduanya.

```js
// Tanpa TLS: header & body request terbaca di setiap router di jalur.
// Dengan TLS: yang terlihat hanya alamat IP, port 443, dan metadata; isi terenkripsi.
app.get('/api/produk/:id', (req, res) => res.json({ id: req.params.id }));
```

### F. Hubungan
Bagian ini adalah "peta" bagi A1–A3: A1 (request/response) dan A2 (cookie/sesi) hidup di **L7**; A3 (security header, CORS, HSTS) mengatur perilaku **L7**; dan TLS (C4) adalah kontrol yang membuat isi L7 tertutup dari L1–L4. Serangan per lapisan di pertemuan02 (penyadapan/*sniffing*, *man-in-the-middle*, pemindaian port, DDoS) kini punya alamat eksak: masing-masing menyerang fungsi spesifik pada tabel C1.

### G. Kesimpulan
OSI adalah **model referensi** 7 lapisan (ISO/IEC 7498-1, 1984); TCP/IP adalah **model implementasi**-nya. HTTP murni protokol **lapisan 7**: ia mengurus *isi* pesan, sedangkan lapisan 4–1 mengurus *sampainya* pesan. **HTTPS = HTTP + TLS di atas TCP** — itulah yang membuat isi L7 tidak dapat dibaca oleh pengamat di lapisan di bawahnya. Memahami pemetaan ini membuat diagnosis (gejala → lapisan) dan analisis serangan (lapisan → jenis serangan) menjadi terarah, bukan tebakan.

---

# B — OWASP Top 10: peta risiko

## B1 / OWASP Top 10:2021 (A01–A10)

### A. Gambaran sederhana
Setiap tahun ada ribuan aplikasi web yang dibobol. Kalau kamu minta data "yang paling sering bikin bocor", komunitas OWASP (*Open Web Application Security Project*) merangkumnya menjadi **10 kategori risiko** — bukan 10 bug, tapi **10 kelas masalah**.

### B. Inti konsep
OWASP Top 10 = **10 kategori risiko keamanan web app paling kritis dan paling sering terjadi**, disusun komunitas OWASP dari data riil (500rb+ aplikasi; disumbangkan HackerOne, Bugcrowd, Veracode, dll).

### C. Bagaimana cara kerjanya (peta 10 kategori)
| # | Kategori | Inti masalah | CWE yang sering |
|---|----------|-------------|-----------------|
| **A01** | Broken Access Control | user akses/aksi di luar izinnya (IDOR, force browsing) | CWE-285, CWE-639, CWE-200 |
| **A02** | Cryptographic Failures | data sensitif ga di-encrypt / pakai algoritma lemah | CWE-327, CWE-319 |
| **A03** | Injection | input dieksekusi interpreter (SQL/shell/browser). **XSS ikut di sini** | CWE-74, CWE-89, CWE-79 |
| **A04** | Insecure Design | desainnya ga punya kontrol keamanan | CWE-757 |
| **A05** | Security Misconfiguration | config default/lemah, error verbose, CORS `*`. **XXE masuk sini** | CWE-16, CWE-611 |
| **A06** | Vulnerable & Outdated Components | pakai library yang punya CVE terbuka, ga di-update | CWE-1104, CWE-1106 |
| **A07** | Identification & Authentication Failures | login lemah: credential stuffing, ga ada MFA (*Multi-Factor Authentication*), reset bocor | CWE-287, CWE-798 |
| **A08** | Software & Data Integrity Failures | percaya ke data/kode yang belum di-verifikasi (deserialization) | CWE-502, CWE-345 |
| **A09** | Security Logging & Monitoring Failures | ga ada log/alert → insiden ga ketahuan | CWE-778 |
| **A10** | Server-Side Request Forgery (SSRF) | server di-bikin request ke URL user-supply → nembak internal | CWE-918 |

### D. Analogi (dengan mapping)
Bayangin **daftar 10 "jenis" kecelakaan yang paling sering bikin orang masuk UGD**:
- "10 jenis" = 10 kategori risiko (bukan 10 orang/pasien spesifik).
- "paling sering bikin masuk UGD" = paling sering bikin aplikasi bocor (berbasis data, bukan tebakan).
- "nama jenis" (mis. "gula darah") = **kelas** masalah → **CWE**; satu kejadian nyata = **CVE**; seberapa fatal = **CVSS** (detail di C1).

### E. Dua kategori yang wajib kamu paham dalam
**A01 — Broken Access Control** (#1, paling sering).
- Inti: user bisa mengakses/melakukan aksi **di luar izinnya** — membuka halaman admin tanpa login, atau mengedit akun orang lain dengan mengganti `:id` (**IDOR** — *Insecure Direct Object Reference*).
- Contoh: `app.get('/api/pesanan/:id')` mencari `WHERE id=$1` **tanpa** mengecek `pesanan.user_id === req.user.id` → user A mengganti `:id` dengan milik user B dan mendapat datanya.
- Prevent: *deny by default*; cek kepemilikan di **server-side** (domain model), bukan terima begitu saja dari user; invalidasi sesi saat logout; rate-limit API.

**A03 — Injection.**
- Inti: input user tidak di-treat sebagai *data*, malah **dieksekusi interpreter** (DB / shell / browser). **XSS ikut di kategori ini** (2021).
- Contoh: `db.query("SELECT * FROM produk WHERE kat='"+req.query.kat+"'")` → user mengirim `kat = ' OR '1'='1` → **SQLi** (*SQL Injection*), seluruh tabel terbaca.
- Prevent: **parameterized query** (`$1`/`?`), output-encoding untuk HTML (anti XSS), dan jangan pernah meng-concat input user ke query/kode.

(Sembilan kategori sisanya ada di tabel C — A02, A04, A05, A06, A07, A08, A09, A10. A06 = mindset `npm audit` dari pertemuan01; A07 = lab "password reset poisoning" yang sudah kamu selesaikan.)

### F. Hubungan
A01 = IDOR yang sudah kamu ketemu di pertemuan03. A03 = SQLi/XSS di C2. A06 = `npm audit` dari pertemuan01. Jadi OWASP ini adalah "peta kelas" tempat tiap vuln spesifik (C2) bermarkas.

### G. Kesimpulan
OWASP Top 10 = 10 "kelas" risiko, bukan 10 bug. A01 (access control) dan A03 (injection) paling sering kamu temui di bug bounty. Ingat: ini **root cause** — satu CVE bisa masuk ke salah satu dari 10 kelas ini.

## B2 / OWASP 2025 vs 2021

### A. Gambaran sederhana
Daftar ini di-update berkala. Kalau kamu membacanya sekarang dan nemu istilah "SSRF" atau "Supply Chain", jangan kaget — karena **2025** baru rilis dan beberapa itemnya pindah/perubah nama.

### B. Inti konsep
Edisi **2025** (rilis ~2025, installment ke-8) memakai data **2.8 juta aplikasi**. Ada **2 kategori baru, 1 konsolidasi**, dan beberapa perpindahan peringkat.

### C. Apa yang berubah
| Perubahan 2025 | Dari (2021) | Jadi (2025) |
|---|---|---|
| **SSRF digabung** ke A01 | A10 (sendiri) | **A01 Broken Access Control** kini *include* SSRF |
| **Vulnerable & Outdated Components** diperluas | A06 (component doang) | **A03 Software Supply Chain Failures** (seluruh ekosistem dependency + build + distribusi) |
| **A10 baru** | — | **Mishandling of Exceptional Conditions** (error handling jelek: error bocor info, transaksi gagal di tengah → "failing open") |
| Security Misconfiguration naik | #5 | **#2** |
| Cryptographic Failures turun | #2 | **#4** |
| Insecure Design turun | #4 | **#6** |
| Penamaan | "Identification & Authentication Failures" | **Authentication Failures** |
| Penamaan | "Security Logging and Monitoring Failures" | **Security Logging & Alerting Failures** (penekanan: log berguna kalau jadi **alert** yang di-act) |

### D. Analogi (dengan mapping)
Bayangin **pedoman masakan yang direvisi tiap tahun**:
- "pedoman" = daftar OWASP (di-update tiap beberapa tahun).
- "sebuah bahan digabung ke resep lain" = SSRF digabung ke A01.
- "sebuah resep diperluas jadi satu kategori bahan" = A06 jadi A03 Supply Chain.
- "menambah resep baru" = A10 Mishandling of Exceptional Conditions.

### E. Artinya buat kamu (bug bounty hunting)
- Kalau kamu membaca laporan 2025 yang bilang "SSRF", itu **dihitung di A01**, bukan A10. Mapping-nya beda dari referensi 2021.
- **A03 Supply Chain** makin penting — karena aplikasi modern = tumpukan dependency. CVE di dependency-mu = lubangmu (kembali ke A06 2021 / mindset `npm audit`).
- **A10 Mishandling of Exceptional Conditions** sering kamu temui di bounty: **error yang membocorkan stack trace / info internal**.

### F. Hubungan
B2 ini "patch" untuk B1: pelajari **2021 utuh** (tulang punggung lab & program hunting) + **diff 2025** (biar tidak kaget dengan istilah baru di lapangan).

### G. Kesimpulan
2021 masih jadi rujukan utama; 2025 menambahkan supply chain dan "exceptional conditions" serta menggabung SSRF ke A01. Kenali keduanya, karena report di lapangan bisa memakai versi mana pun.

---

# C — Standar Vulnerability

## C1 / Taksonomi: CWE vs CVE vs CVSS vs EPSS

### A. Gambaran sederhana
Saat kamu membaca sebuah advisory, keluar 4 singkatan sekaligus: `CWE-89`, `CVE-2021-44228`, `CVSS 9.8`, `EPSS 0.97`. Kalau kamu ketuker artinya, kamu tidak bisa memprioritaskan, dan tidak bisa menulis laporan yang rapi.

### B. Inti konsep
Keempatnya menjawab **4 pertanyaan yang berbeda** tentang satu bug: CWE = *jenisnya*, CVE = *instansinya*, CVSS = *seberapa berat*, EPSS = *seberapa mungkin di-exploit*.

### C. Bagaimana cara kerjanya
| Label | Menjawab | Format | Dijaga oleh |
|---|---|---|---|
| **CWE** (*Common Weakness Enumeration*) | *Jenis* kelemahan apa di baliknya? | `CWE-89` | MITRE (900+ entry) |
| **CVE** (*Common Vulnerabilities and Exposures*) | *Instansinya* yang mana (produk+versi+tanggal)? | `CVE-2021-44228` | MITRE + CISA (*Cybersecurity and Infrastructure Security Agency*) (300rb+ ID) |
| **CVSS** (*Common Vulnerability Scoring System*) | *Seberapa berat* (skor 0.0–10.0)? | `9.8 (Critical)` + vector | FIRST (Forum of Incident Response and Security Teams) (v3.1 & v4.0) |
| **EPSS** (*Exploit Prediction Scoring System*) | *Seberapa mungkin* di-exploit dalam 30 hari? | probabilitas 0–1 | FIRST |
| **CISA KEV** (*Known Exploited Vulnerabilities*) | Sedang di-exploit **saat ini**? | daftar yes/no | CISA |

Satu record yang lengkap: scanner menemukan bug → `CVE-2021-44228` → itu tergolong `CWE-502` → CVSS 9.8 (Critical) → EPSS 0.97 → masuk **CISA KEV** (sedang di-exploit aktif).

### D. Analogi (dengan mapping)
Bayangin **data kecelakaan mobil**:
- **CWE** = **jenis kecelakaannya** (mis. "tabrakan dari belakang") — satu kelas, bisa banyak kejadian.
- **CVE** = **satu kecelakaan spesifik** (tanggal + jalan + tipe mobil apa).
- **CVSS** = **skor keparahan** kecelakaan itu (ringan / berat / fatal).
- **EPSS** = **seberapa mungkin** jenis kecelakaan itu terjadi lagi bulan ini.
- **CISA KEV** = "jenis ini **sedang** sering terjadi sekarang."

### E. Contoh teknis
```
CVE-2021-44228 (Log4Shell) → CWE-502 (insecure deserialization) → CVSS 10.0 → EPSS ~1.0 → KEV.
```
Saat `npm audit` menemukan dependency ini: jangan panik melihat "10.0" — cek (1) CWE-nya, (2) apakah dependency itu benar-benar terpakai di runtime-mu, (3) EPSS/KEV-nya. (Persis mindset pertemuan01.)

### F. Hubungan
Ini melengkapi pertemuan01 (yang baru sentuh CVE≠CVSS≠CWE di permukaan). Sekarang 3 singkatan itu bertambah satu (EPSS) jadi 4 lensa.

### G. Kesimpulan
CWE = jenis, CVE = instansinya, CVSS = seberapa berat, EPSS = seberapa mungkin di-eksploitasi. Baca advisory dengan 4 lensa ini — bukan langsung panik melihat skor.

## C2 / Katalog vuln standar

### A. Gambaran sederhana
OWASP memberi "10 kelas" (makro). Tapi saat kamu hunting, kamu menemuinya **vuln spesifik satu-satu**. Ini "menu" vuln web yang standar — rujukan utamanya **PortSwigger Web Security Academy** (18 topik + lab).

### B. Inti konsep
Di bawah, **4 vuln inti** (yang paling sering muncul di bug bounty dan paling nempel di OWASP) di-jelaskan dalam; sisanya hanya "ada + link".

### C. Bagaimana cara kerjanya — 4 vuln inti

**1. SQL Injection (SQLi)** — CWE-89 · A03
- Inti: input user disusupkan ke query SQL → penyerang mengendalikan database (membocorkan data / melewati login / mengubah data).
- Cara kerja: 1) user mengirim input, 2) aplikasi **menggabungkan** input itu ke query, 3) database **mengeksekusi** "tambahan" itu, 4) penyerang mendapatkan/mengendalikan data.
- Analogi (mapping): kamu sedang **mengisi formulir di kantor**, tetapi di belakangmu **tamu menyisipkan satu paragraf perintah** ke formulir itu, dan staf **membacanya sebagai perintah** dan melaksanakannya. input = formulir, penggabungan = sisipan paragraf, database mengeksekusi = staf yang patuh.
- Contoh: `...WHERE kat='"+req.query.kat+"'"` dengan `kat = ' OR '1'='1` → seluruh baris terbaca.
- Lab: [`lab/poc-dvwa/sqli/`](lab/poc-dvwa/sqli/).

**2. Cross-Site Scripting (XSS)** — CWE-79 · A03
- Inti: skrip jahat disisipkan ke halaman yang dilihat **user lain**, lalu berjalan di browser mereka → mencuri cookie/token, memancing, dll.
- Tiga varian: **reflected** (di URL, sekali pakai), **stored** (disimpan di DB, menimpa semua yang melihat), **DOM-based** (logika JS frontend-nya yang bocor).
- Analogi (mapping): kamu menulis **coret-coret di buku tamu** (input), dan setiap orang yang membuka buku tamu itu **membaca dan melaksanakan** coretanmu (browser mengeksekusi skrip).
- Lab: [`lab/poc-dvwa/xss/`](lab/poc-dvwa/xss/).

**3. Cross-Site Request Forgery (CSRF)** — CWE-352 · A01
- Inti: penyerang membuat **korban** (yang sudah login) menjalankan suatu aksi tanpa sepengetahuannya, karena cookie sesi ikut terkirim otomatis.
- Cara kerja: 1) korban login di bank, 2) penyerang mengirim form/link jahat, 3) browser korban **mengirim** form itu ke bank **sambil membawa cookie sesi korban**, 4) bank mengira itu korban → transfer berjalan.
- Mitigasi: `SameSite` cookie + **CSRF token** per mutasi.
- Lab: [`lab/poc-dvwa/csrf/`](lab/poc-dvwa/csrf/).

**4. SSRF (*Server-Side Request Forgery*)** — CWE-918 · A10 (2021) / A01 (2025)
- Inti: server-mu dibuat **melakukan request ke URL yang di-supply user** → menembak internal service / cloud metadata.
- Cara kerja: 1) endpoint menerima `?url=`, 2) server `fetch(url)`, 3) penyerang menyetel `url` ke `http://169.254.169.254/...`, 4) server (dari dalam VPC — *Virtual Private Cloud*) mengambil kunci instance → bocor.
- Analogi (mapping): kamu menyuruh **asisten (server)** "ambil surat dari alamat ini", dan kamu memberikan alamat **gudang rahasia perusahaan** — asisten tidak bisa membedakan mana yang internal, jadi ia mengambilnya untukmu.
- Lab: [PortSwigger SSRF](https://portswigger.net/web-security/ssrf).

### D. Analogi penutup (mapping)
Semua vuln di atas punya benang merah yang sama: **server mempercayai input yang seharusnya hanya "data"**. SQLi/XSS = data dieksekusi; CSRF/SSRF = data (URL/aksi) dipakai untuk bertindak di luar izin. Bedanya hanya *di mana* data itu disalahgunakan.

### E. Katalog lengkap (sisa: ada + link)
- **XXE (*XML External Entity*)** (CWE-611, A05) — parse XML + entity eksternal → baca file internal · [PortSwigger](https://portswigger.net/web-security/xxe)
- **Path/Directory Traversal** (CWE-22, A01) — `../../` → baca file di mana pun (`.env`, config) · [PortSwigger](https://portswigger.net/web-security/file-path-traversal) · [`lab/poc-dvwa/file-upload/`](lab/poc-dvwa/file-upload/)
- **Insecure Deserialization** (CWE-502, A08) — deserialize objek user → RCE (*Remote Code Execution*) · [PortSwigger](https://portswigger.net/web-security/insecure-deserialization)
- **OS Command Injection** (CWE-78, A03) — input ke shell → jalankan perintah · [`lab/poc-dvwa/command-injection/`](lab/poc-dvwa/command-injection/)
- **SSTI (*Server-Side Template Injection*)** (CWE-1336, A03) — input ke template engine → RCE
- **Clickjacking** (CWE-1021) · [PortSwigger](https://portswigger.net/web-security/clickjacking)
- **CORS misconfiguration** · [PortSwigger](https://portswigger.net/web-security/cors)
- **HTTP Request Smuggling** · [PortSwigger](https://portswigger.net/web-security/http-request-smuggling)
- **Web cache poisoning** · [PortSwigger](https://portswigger.net/web-security/web-cache-poisoning)
- **Brute-force / credential attacks** · [`lab/poc-dvwa/brute-force/`](lab/poc-dvwa/brute-force/)

### F. Hubungan
Setiap vuln di sini "bermarkas" di satu (atau lebih) kategori OWASP (CWE-nya adalah mapping-nya ke A01–A10). Jadi C2 ini adalah "isi" dari kelas-kelas di B1.

### G. Kesimpulan
OWASP = kelas (makro); bagian ini = vuln spesifiknya (mikro). Mulai dari SQLi/XSS/CSRF/SSRF yang paling sering di bounty. Aturannya: **1 vuln type at a time** sampai kamu bisa menemukannya manual, baru lanjut ke type berikutnya.

---

# D — Lab & latihan (tautan, bukan lab baru)

> Konsisten dengan pola repo: **teori di pertemuan, lab di `lab/`.** Pertemuan ini tidak membuat lab baru — hanya **menautkan** ke lab yang sudah ada + sumber on-demand.

### A. Lab yang sudah ada di repo (DVWA)
| Topik pertemuan | Lab di repo | Status |
|---|---|---|
| SQLi | [`lab/poc-dvwa/sqli/`](lab/poc-dvwa/sqli/) | ✅ sudah ada |
| XSS | [`lab/poc-dvwa/xss/`](lab/poc-dvwa/xss/) | ✅ sudah ada |
| CSRF | [`lab/poc-dvwa/csrf/`](lab/poc-dvwa/csrf/) | ✅ sudah ada |
| OS Command Injection | [`lab/poc-dvwa/command-injection/`](lab/poc-dvwa/command-injection/) | ✅ sudah ada |
| File Upload (→ RCE) | [`lab/poc-dvwa/file-upload/`](lab/poc-dvwa/file-upload/) | ✅ sudah ada |
| Brute-force / Auth | [`lab/poc-dvwa/brute-force/`](lab/poc-dvwa/brute-force/) | ✅ sudah ada |

### B. On-demand: PortSwigger Web Security Academy
> **Pola interleave (sudah disepakati di roadmap):** lab PortSwigger **ditarik on-demand** — menemukan konsep asing di program nyata → buka lab topik itu → balik. Jangan diurut-urutkan. (Detail: `~/Documents/bugbounty-roadmap.md` + skill `bug-bounty`.)

- [SQL injection — 16 lab](https://portswigger.net/web-security/sql-injection)
- [XSS — 30 lab](https://portswigger.net/web-security/cross-site-scripting)
- [CSRF — 8 lab](https://portswigger.net/web-security/csrf)
- [XXE — 9 lab](https://portswigger.net/web-security/xxe)
- [SSRF](https://portswigger.net/web-security/ssrf) · [Access control](https://portswigger.net/web-security/access-control) · [Path traversal](https://portswigger.net/web-security/file-path-traversal) · [Insecure deserialization](https://portswigger.net/web-security/insecure-deserialization) · [HTTP request smuggling](https://portswigger.net/web-security/http-request-smuggling) · [CORS](https://portswigger.net/web-security/cors) · [Clickjacking](https://portswigger.net/web-security/clickjacking)

> Aturan: **1 vuln type at a time** sampai kamu bisa menemukannya manual tanpa prompt, baru ke type berikutnya.

---

# E — Glosarium, Quiz & Sumber

## Glosarium

| Istilah | Arti |
|---|---|
| **HTTP** | *Hypertext Transfer Protocol* — protokol request/response di atas TCP; dasar semua web. |
| **Stateless** | server tidak menyimpan konteks antar request → butuh cookie/token. |
| **Idempotent** | method yang dikirim N kali hasilnya sama (GET/PUT/DELETE ✅, POST/PATCH ❌). |
| **Same-origin policy** | default browser: hanya situs yang sama yang boleh mengakses resource. |
| **CORS** | *Cross-Origin Resource Sharing* — mekanisme yang *melonggarkan* same-origin policy (menentukan origin mana yang boleh membaca). |
| **OWASP Top 10** | OWASP (*Open Web Application Security Project*) — 10 kategori risiko web app paling kritis & sering (bukan "10 bug"). |
| **CWE** | *Common Weakness Enumeration* — *kelas/jenis* kelemahan (MITRE) — `CWE-89` = SQL Injection. |
| **CVE** | *Common Vulnerabilities and Exposures* — *instansi* kerentanan spesifik (produk+versi+tanggal) — `CVE-2021-44228`. |
| **CVSS** | *Common Vulnerability Scoring System* — skor berat 0.0–10.0 (FIRST) — 9.8 = Critical. v3.1 & v4.0 berjalan beriringan. |
| **EPSS** | *Exploit Prediction Scoring System* — probabilitas 0–1 di-eksploitasi dalam 30 hari ke depan. |
| **IDOR** | Insecure Direct Object Reference — mengakses object orang lain via modifikasi ID (jenis A01). |
| **SSRF** | membuat server request ke URL user-supply → menembak internal service. |
| **XXE** | XML External Entity injection — parse XML + entity eksternal → baca file internal. |
| **SSTI** | *Server-Side Template Injection* — input ke template engine → RCE (*Remote Code Execution*). |
| **Insecure deserialization** | deserialize objek dari input user → RCE (*Remote Code Execution*) (CWE-502). |
| **Request smuggling** | dua server mem-parsing request beda → payload disisipkan ke sesi user lain. |
| **OSI** | *Open Systems Interconnection* — model referensi 7 lapisan (ISO/IEC 7498-1, 1984); kerangka konsep, bukan protokol. |
| **ISO** | *International Organization for Standardization* — organisasi standar internasional. |
| **TCP** | *Transmission Control Protocol* — protokol transport andal, berorientasi koneksi; mengangkut HTTP (port 80) dan HTTPS (port 443). |
| **TLS** | *Transport Layer Security* — protokol enkripsi di atas TCP; pengganti SSL; fondasi HTTPS. |
| **SSL** | *Secure Sockets Layer* — pendahulu TLS; sudah dinyatakan usang. |
| **MAC** | *Media Access Control* — alamat fisik per kartu jaringan; dipakai di lapisan 2 (tautan data). |
| **Enkapsulasi** | proses tiap lapisan membungkus data dari lapisan di atasnya dengan header miliknya sendiri saat mengirim (kebalikannya: dekapsulasi). |

## Quiz (recall)

1. **A01** di OWASP 2021 itu apa, dan kenapa selalu di #1?
2. Beda **`401`** vs **`403`** di HTTP?
3. Kenapa **XSS** masuk ke kategori **A03 Injection** di edisi 2021 (bukan kategori sendiri)?
4. Di OWASP **2025**, ke mana **SSRF** "pindah"? Dan kategori **baru** apa yang menggantikan posisinya?
5. Jika kamu membaca "CVE-2021-44228, CWE-502, CVSS 9.8, EPSS 0.97, masuk CISA KEV" — artinya apa dalam satu kalimat?
6. Apa bedanya **session-based** vs **token-based (JWT)**, dan mana yang lebih sulit "dicabut" oleh server?
7. Sebutkan 3 flag cookie penting (`httpOnly`, `secure`, `sameSite`) dan vuln apa yang masing-masing mencegah?
8. **CWE-89** itu nama *apaaan*? Berikan 1 contoh **CVE** yang masuk ke kelas itu (jika kamu tahu).
9. HTTP berada di lapisan OSI ke berapa? Sebutkan 2 tugas yang **bukan** tanggung jawab lapisan 7, beserta lapisan yang menyediakannya.
10. Jelaskan **enkapsulasi** pada satu request `GET`: header apa yang ditambahkan di lapisan 4, 3, dan 2, beserta alamat/penanda yang dipakai di masing-masing lapisan?
11. Kenapa pengamat di jaringan (router/ISP) tidak dapat membaca isi request **HTTPS**? Protokol apa yang mengontrol hal itu, dan di lapisan mana ia diimplementasikan?

## Sumber

- **HTTP** — [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) · [MDN: Understanding HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides) · [MDN: HTTP messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages) · [MDN: Status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · [RFC 9110](https://httpwg.org/specs/rfc9110.html)
- **Model OSI / lapisan** — [Wikipedia: OSI model](https://en.wikipedia.org/wiki/OSI_model) (akses 22 Des 2026) · [IBM: OSI model](https://www.ibm.com/think/topics/osi-model) *[belum diverifikasi]*
- **OWASP Top 10:2021** — [owasp.org/Top10/2021](https://owasp.org/Top10/2021) · [repo OWASP/Top10 (2021)](https://github.com/OWASP/Top10/tree/master/2021/docs/en)
- **OWASP Top 10:2025** — [owasp.org/Top10](https://owasp.org/Top10) · [repo OWASP/Top10 (2025)](https://github.com/OWASP/Top10/tree/master/2025/docs/en) · [GitLab: what changed in 2025](https://about.gitlab.com/blog/2025-owasp-top-10-whats-changed-and-why-it-matters/)
- **Vuln standar / lab** — [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- **Taksonomi** — [MITRE CWE](https://cwe.mitre.org/) · [FIRST CVSS](https://www.first.org/cvss/) · [NVD](https://nvd.nist.gov/)
- **Repo internal** — [pertemuan03.md](pertemuan03.md) (contoh IDOR) · [pertemuan01.md](pertemuan01.md) (CVE≠CVSS≠CWE, mindset `npm audit`) · `lab/poc-dvwa/`
