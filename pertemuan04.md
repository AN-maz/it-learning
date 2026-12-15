# Pertemuan 04 — Introduction Cyber Security Part 1

> **Sumber:** materi "Introduction Cyber Security Part 1" (diagram aslinya ada di `ss/assets/image.png`). Catatan ini dirapikan dari draf awal, ditambah penjelasan & contoh dari referensi luar.
> **Dicatat:** 15 Des 2026 · **Level:** pemula (fondasi konsep)
> **Status:** materi asli dikutip apa adanya, koreksi penulisan ditandai, tambahan dilabeli dan bersumber di [Sumber & status verifikasi](#sumber--status-verifikasi).

Cara baca: poin asli materi muncul sebagai kutipan (`>`), lalu **Penjelasan** (versi lebih dalam, bukan ulang slide), lalu **Contoh**. Tambahan di luar materi asli dilabeli **(tambahan)**. Setiap istilah/singkatan baru dijelaskan saat pertama muncul; glosarium di akhir.

---

## 1 / Tujuan Pembelajaran

> - Memahami tentang keamanan (security)
> - Manfaat keamanan di kehidupan
> - Memahami keamanan cyber
> - Mengetahui 3 kontrol / pilar keamanan cyber

### Penjelasan

Empat tujuan itu bergerak dari umum ke khusus: arti "keamanan" dalam bahasa → manfaatnya di kehidupan nyata → versi "cyber"-nya → lalu 3 pilar kontrolnya. Urutan ini penting: kalau kamu langsung loncat ke alat/teknologi, kamu akan rancu — karena banyak kasus keamanan gagal bukan karena teknologinya jelek, tapi karena orang dan prosesnya lemah.

---

## 2 / Etimologi "security"

> Keamanan atau security berasal dari bahasa Latin, yaitu:
> - Se = without (tanpa)
> - cura = care, anxiety (khawatir)
>
> yang berarti bebas dari kekhawatiran atau was-was.

### Penjelasan (koreksi redaksi)

Rinciannya sedikit lebih presisi dari versi di draf:

| Elemen | Arti yang tepat | Catatan |
|---|---|---|
| **se-** | *free from* / "bebas dari" | bukan sekadar "without/tanpa", tapi nuansa "lepas dari" |
| **cura** | *care* (perhatian, kekhawatir, cemas) | akar kata yang sama dengan *cure* (penyembuhan) — menarik: "penyembuh" dan "khawatir" satu akar |
| **securus** | "bebas dari kekhawatiran; aman" | kata Latin utuh; *secure* (Inggris, abad 1530-an) berasal dari sini |

Jadi "security" = **bebas dari kekhawatiran/kecemasan** — persis seperti arti "aman" di KBBI (lihat bagian 3).

Detail menarik dari [Etymonline](https://www.etymonline.com/word/secure) **(tambahan)**: dalam bahasa Latin kuno, *securus* juga punya arti **buruk** — "careless, reckless" (teledor, sembrono). Artinya orang yang terlalu yakin diri ("*too sure*") juga disebut *securus*. Ironi bagus buat diingat: rasa "sudah aman" yang berlebihan itu sendiri adalah celah keamanan. Di dunia cyber: server yang "sudah di-hardening, tidak perlu dicek lagi" = *securus* versi Latin — dan justru itu yang sering dieksploitasi.

### Contoh

Koneksi ke istilah yang akan kamu jumpai di pertemuan berikutnya: **patching** dan **patch** (perbaikan keamanan dari vendor). Sikap *securus* versi sembrono = server Express yang sudah rilis 2 tahun tapi dependensinya tidak pernah di-update → celah seperti **Log4Shell** (`CVE-2021-44228`) jadi masuk. Bebas dari kekhawatiran yang *sehat* = tahu celahnya sudah ditutup; *securus* yang *sembrono* = tidak peduli ada celah atau tidak.

---

## 3 / Definisi keamanan menurut KBBI (koreksi)

> Menurut KBBI dapat diartikan sebagai bebas dari bahaya, bebas dari gangguan (pencuri, penjahar, dll). Tidak mengandung resiko, terlindungi dan tidak merasa takut atau khawatir.

### Penjelasan (koreksi)

Draf mencampur dua entri KBBI. Yang tepat:

- Entri **"aman"** (kata dasar, jenis: adjektiva) — inilah yang memuat daftar "bebas dari bahaya; bebas dari gangguan (pencuri, hama, dsb); terlindung atau tersembunyi; tidak mengandung risiko; tenteram, tidak merasa takut atau khawatir".
- Entri **"keamanan"** (nomina, ke- + aman + -an) = **keadaan aman; ketenteraman**. Contoh: "polisi bertugas menjaga (memelihara) keamanan dan ketertiban".

| Koreksi | Draf | Yang benar |
|---|---|---|
| "penjahar" | ❌ typo | **penjahat** |
| Subjek definisi | "Menurut KBBI dapat diartikan…" (mengacu *keamanan*) | Kalimat "bebas dari bahaya…" adalah definisi **"aman"**, bukan *keamanan*. *Keamanan* = keadaan aman |
| "resiko" | ❌ serapan tidak baku | **risiko** (baku KBBI) |

Jadi alurnya: *aman* (bebas dari bahaya → tenteram) → *keamanan* (keadaan/tanpa-nya aman itu). Contoh kalimat KBBI: "keadaan aman; ketenteraman: polisi bertugas menjaga (memelihara) **keamanan** dan ketertiban".

---

## 4 / Analogi sepeda motor: KHAWATIR → TINDAKAN

> Diagram ini menggambarkan bagaimana rasa **khawatir** mendorong seseorang melakukan **tindakan** tertentu untuk menjaga aset (sepeda motor) agar tetap aman, berfungsi baik, dan terhindar dari kehilangan.

**Peta diagram** (diagram aslinya: `ss/assets/image.png`, watermark "CYBER ACADEMY"):

```
                 KHAWATIR                        KHAWATIR
   motor rusak/mogok/performa turun        motor dicuri/"TELAH HILANG"
                    ↑                               ↑
                 TINDAKAN                      TINDAKAN
        ┌──────────────────────┐        ┌──────────────────────┐
        │ • Service            │        │ • Kunci Ganda        │
        │ • Cuci Motor         │        │ • Kunci Rahasia      │
        │ • Ganti Oli, dll.    │        │ • Alarm, dll.        │
        └──────────────────────┘        └──────────────────────┘
                    \                             /
                     \                           /
                          🏍️  SEPEDA MOTOR
                           (aset yang dijaga)
```

| Elemen diagram | Arah kiri | Arah kanan |
|---|---|---|
| Rasa khawatir | motor rusak, mogok, performa turun | motor dicuri / hilang ("TELAH HILANG") |
| Tindakan | Service · Cuci Motor · Ganti Oli, dll. | Kunci Ganda · Kunci Rahasia · Alarm, dll. |
| Yang dijaga | kondisi & keandalan (performa tetap prima) | keberadaan aset (tidak dicuri) |
| Padanan keamanan (slide) | *Reliability / Availability* | *Protection / Confidentiality & Integrity Aset* |
| Kalau tidak ada tindakan | motor cepat rusak & tidak bisa dipakai | motor "TELAH HILANG" |

### Penjelasan

Inti diagram: **rasa khawatir (pengenalan risiko) + tindakan (kontrol) = aset tetap aman.** Tanpa khawatir yang diindahkan, kedua sisi itu berujung pada kerugian: sisi kiri aset jadi tidak bisa dipakai (rusak), sisi kanan aset tidak ada lagi (hilang).

Padanan yang diberi slide — sisi kiri = **Reliability/Availability** (aset tetap bisa dipakai saat dibutuhkan), sisi kanan = **Protection / Confidentiality & Integrity** (aset tidak diambil alih orang lain) — sejalan dengan tiga properti inti keamanan informasi yang lazim disebut **CIA triad** (lihat bagian 6). Slide sengaja memakai "reliability" di kiri karena untuk benda fisik, "tetap berfungsi" adalah bentuk *availability*-nya.

### Contoh

- Sisi kiri tanpa tindakan: motor tidak pernah ganti oli → mesin cepat aus → mogok saat lagi dibutuhkan (karena *reliability*-nya sudah hilang).
- Sisi kanan tanpa tindakan: motor diparkir semalam tanpa kunci ganda → pagi hari "TELAH HILANG".

---

## 5 / Kaitan analogi dengan keamanan cyber

> - **Perawatan rutin (Service, Cuci Motor, Ganti Oli)** ≈ *patching* sistem/dependensi, pembersihan *log*/data usang, *backup* rutin, dan pemantauan kesehatan server agar sistem tetap tersedia dan andal.
> - **Pengamanan berlapis (Kunci Ganda, Kunci Rahasia, Alarm)** ≈ autentikasi kuat (seperti MFA), manajemen *secret/API key* yang aman, *firewall*/pembatasan akses, serta sistem deteksi/peringatan aktivitas mencurigakan agar aset digital tidak "hilang" (dicuri, bocor, atau diambil alih).

### Penjelasan

Dua kelompok tindakan di analogi motor memetakan ke dua keluarga aktivitas di dunia cyber:

| Kelompok tindakan motor | Keluarga di cyber | Contoh konkret (stack Node/Express + PostgreSQL) |
|---|---|---|
| Service, Cuci Motor, Ganti Oli | **Perawatan & keandalan** (sisi kiri) | `npm audit` / `npm outdated` + update dependensi; hapus log & data yang sudah lewat retensi; `pg_dump` terjadwal + uji restore; cek disk/CPU/mem via monitoring (mis. health endpoint `/health`) |
| Kunci Ganda, Kunci Rahasia, Alarm | **Perlindungan berlapis** (sisi kanan) | MFA untuk admin (mis. `jsonwebtoken` + kode OTP); simpan secret di env/secret manager, jangan di-commit; `helmet` + CORS ketat + rate limit (mis. `express-rate-limit`); akses DB dari app saja (bukan publik) + log akses untuk deteksi |

Prinsip di balik "Kunci Ganda + Kunci Rahasia + Alarm" adalah **defense-in-depth** — berlapis, bukan satu kunci. Analogi motor-nya: satu kunci biasa (gembok satu) vs. gembok + rantai + kunci setir tersembunyi + alarm + CCTV. Kalau satu lapis tembus (mis. gembok dipatahkan), lapis lain masih menahan.

Istilah yang baru muncul:
- **patching** — menerapkan perbaikan (patch) dari vendor untuk menutup celah di software/dependensi.
- **dependensi** — paket pihak ketiga yang dipakai aplikasi (di Node: isi `node_modules` / `package.json`).
- **MFA** (*Multi-Factor Authentication*) — login dengan lebih dari satu bukti: sesuatu yang kamu tahu (password), sesuatu yang kamu punya (HP/token), sesuatu yang kamu adalah (biometrik).
- **secret / API key** — string rahasia yang memberi akses (mis. `NUTARALINE_API_KEY`, `JWT_SECRET`, kredensial DB). Kalau bocor, orang lain bisa bertindak atas namamu.
- **firewall** — pembatasan lalu lintas jaringan (yang boleh masuk/keluar port mana).
- **backup** — salinan data yang bisa dikembalikan kalau data asli rusak/hilang.
- **defense-in-depth** — keamanan berlapis; satu lapis tembus, lapis lain masih menjaga.

### Contoh (skenario "sepeda motor" versi Node/Express)

Aplikasi `simda` (Express + PostgreSQL):

**Sisi kiri (perawatan/keandalan):**

```bash
# "ganti oli": periksa dependensi rentan
npm audit
npm outdated

# "service": cek kesehatan server
curl -s http://localhost:3000/health   # -> {"status":"ok","db":"connected"}

# "cuci motor": log 6 bulan, hapus yang lewat retensi (hanya di lab!)
# (di produksi: policy rotasi log, jangan delete manual)
```

**Sisi kanan (perlindungan berlapis):**

```js
// 1. "kunci ganda": MFA di layer auth (token JWT + OTP di DB)
//    contoh pola, bukan kode lengkap:
app.post('/login', (req, res) => {
  const { email, password, otp } = req.body;
  // cek 1: password cocok (bcrypt.compare)
  // cek 2: OTP yang dikirim ke HP cocok & belum kedaluwarsa
  // hanya jika DUA-duanya cocok -> keluarkan token
});

// 2. "kunci rahasia": secret TIDAK di hardcode / tidak di-commit
const dbUrl = process.env.DATABASE_URL;   // bukan: const dbUrl = 'postgres://...'
```

```yaml
# 3. "alarm": deteksi aktivitas mencurigakan
# contoh: alert jika 1 IP mencoba login gagal > 5 kali dalam 1 menit
```

Kalau lapis 1 (password) bocor tapi MFA aktif, penyerang tetap tidak bisa login. Kalau lapis 2 (secret) bocor, `helmet`/rate limit + monitoring (lapis 3) masih memberi waktu untuk merespons. Itulah "Kunci Ganda + Kunci Rahasia + Alarm" di versi server.

---

## 6 / Manfaat keamanan

> - Terhindar dari bahaya
> - Terhindar dari kerusakan
> - Menjaga kerahasiaan
> - Menjaga kondisi pikira

### Penjelasan (koreksi + penajaman)

**Koreksi penulisan:** "kondisi pikira" → **kondisi pikiran** (keadaan tenteram/tidak was-was — sesuai akar *securus*: "bebas dari kekhawatiran").

Keempat manfaat itu, jika dipetakan ke properti keamanan informasi (CIA triad) **(tambahan)**:

| Manfaat (slide) | Dipetakan ke | Bentuk di dunia cyber |
|---|---|---|
| Terhindar dari bahaya | (tujuan umum) | sistem tidak menjadi target/korban serangan |
| Terhindar dari kerusakan | **Integrity** + **Availability** | data tidak dirusak/altered; layanan tetap jalan |
| Menjaga kerahasiaan | **Confidentiality** | data tidak bocor ke pihak tidak berwenang |
| Menjaga kondisi pikiran | (manfaat non-teknis) | kamu/organisasi tidak terus-menerus was-was karena sudah ada kontrol |

### CIA triad **(tambahan)**

Tiga properti yang menjadi inti "keamanan informasi" di standar **ISO/IEC 27000** dan **NIST**:

| Properti | Definisi (ISO/IEC 27000) | Gagal karena… (contoh) |
|---|---|---|
| **Confidentiality** | properti bahwa informasi tidak dibuat tersedia/dibongkar ke individu, entitas, atau proses yang tidak berwenang | laptop hilang tanpa enkripsi; email sensitif terkirim ke orang salah; bocornya DB pelanggan |
| **Integrity** | properti yang menjaga **akurasi dan kelengkapan** aset | file pembayaran diubah di tengah transit; config diubah tanpa jejak log; data "tertukar" karena bug |
| **Availability** | properti bahwa informasi **bisa diakses & dipakai** oleh entitas yang berwenang **saat dibutuhkan** | DDoS; ransomware mengenkripsi file server; outage DC; dependensi yang crash karena bug |

Catatan penting dari standar: ISO/IEC 27000 mencatat properti lain pun bisa terlibat — **authenticity, accountability, non-repudiation, reliability** — jadi CIA triad itu "intinya", bukan "segalanya".

### Contoh

Stack Node/Express + PostgreSQL, satu insiden yang memetakan ke tiga properti sekaligus:

> Serangan SQLi ke endpoint login (query concat, lihat Pertemuan 03).

- **Confidentiality gagal:** payload UNION dump tabel `users` → password hash & email semua user terekspos.
- **Integrity gagal:** payload `UPDATE` mengubah saldo/koleksi; data "tertukar" diam-diam.
- **Availability gagal:** serangan DoS bikin Express tidak respons → user tidak bisa login/pesan.

Satu kerentanan, tiga properti jatuh — ini kenapa laporan temuan (Pertemuan 03, bagian "Kerentanan, Eksploitasi, Risiko & Dampak") selalu menyebut dampak per properti, bukan cuma "ada bug-nya".

---

## 7 / 3 kontrol / pilar keamanan cyber

> - people
> - proses
> - Tecnology

### Penjelasan (koreksi + perluasan)

**Koreksi penulisan:** "Tecnology" → **Technology**.

| Pilar | Artinya | Contoh (stack Node/Express + PostgreSQL) |
|---|---|---|
| **People** | manusia: pengguna, admin, developer, manajemen — termasuk perilaku & keputusannya | developer yang paham SQLi; admin yang pakai MFA; kebijakan "lapor insiden ke channel X dalam 30 menit" |
| **Process** | prosedur & cara kerja: kebijakan, SOP, checklist, siklus | SOP onboarding/offboarding akun; proses rilis & review kode; runbook incident response; review dependensi tiap sprint |
| **Technology** | alat & sistem teknis: firewall, enkripsi, MFA, logging, backup | `helmet`, rate limit, secret manager, `pg_dump` terjadwal, log terpusat, monitoring |

Kenapa harus tiga (bukan cuma teknologi)? Karena kegagalan keamanan jarang "teknologinya jelek" — lebih sering:

- **People gagal** tanpa teknologi: admin yang mau, tapi tidak ada orang yang terlatih → insiden tidak ketahuan/tangani.
- **Process gagal** tanpa people: tim paham, tapi tidak ada SOP offboarding → mantan karyawan tetap bisa akses DB produksi.
- **Technology gagal** tanpa process: alat lengkap, tapi tidak ada yang periksa alert-nya → alarm menyala tapi tidak ada yang dengar.

Referensi resmi yang memakai framing "people, process, technology" ini: [People, Process, and Technology: A Navigational Guide (California SAM 5300, 2022)](https://cdt.ca.gov/wp-content/uploads/2022/09/SAM5300-People_Process_Technology-Navigational-Guide_September-2022.pdf) — *"Information security is an entity-wide responsibility and achieved through a combination of people, process and technology."* (dicek 15 Des 2026).

**Catatan (tambahan):** beberapa framework memisahkan **data** menjadi elemen ke-4 (people, process, technology, data), karena data-nya sendiri (klasifikasi, handling, sharing) adalah obyek yang dilindungi oleh tiga pilar lainnya. Kalau di ujian/materi dosen cuma 3 pilar, pakai versi 3 ini.

### Contoh (satu risiko, tiga pilar)

Risiko: **password admin bocor / disalahgunakan** di `simda`.

| Pilar | Kontrol konkret |
|---|---|
| People | admin pakai MFA; pelatihan "jangan share password"; komitmen lapor kalau ada anomali |
| Process | SOP offboarding: akses dicabut dalam 24 jam setelah resign; review akses tiap kuartal; runbook "apa yang dilakukan kalau ada login gagal massal" |
| Technology | MFA di layer auth; secret di env/secret manager (bukan di repo); rate limit login; log login ke log terpusat + alert |

Kalau satu pilar lemah (mis. teknologi MFA ada, tapi process offboarding bolong → mantan karyawan masih punya token), celahnya tetap terbuka. Itulah kenapa 3 pilar ini disebut "pilr"/tiga kaki — satu kaki patah, meja miring.

---

## 8 / Ringkasan & koreksi draf

| # | Draf | Koreksi / klarifikasi |
|---|---|---|
| 1 | "Se = without (tanpa)" | **se-** = *free from* / "bebas dari" (nuansa "lepas dari", bukan sekadar "tanpa") |
| 2 | "cura = care. Anxiety (khawatir)" | benar; *cura* = care (perhatian/kecemasan) — akar yang sama dengan *cure* |
| 3 | "Menurut KBBI … bebas dari bahaya … (penjahar, dll)" | daftar itu definisi **"aman"**, bukan *keamanan*; "penjahar" → **penjahat**; "resiko" → **risiko** (baku) |
| 4 | "Menjaga kondisi pikira" | → **kondisi pikiran** (tenteram, sesuai akar *securus*) |
| 5 | "3 kontrol / pilar: people, proses, Tecnology" | → **people, process, technology** ("Tecnology" typo); sebagian framework menambah **data** sebagai elemen ke-4 |
| 6 | Analogi: kiri = Reliability/Availability, kanan = Protection/Confidentiality & Integrity | dipertahankan (sudah sejalan dengan CIA triad); ditambahkan penjelasan CIA triad di bagian 6 |

---

## Tugas pertemuan 04 (mini-challenge)

1. **Etimologi → kebiasaan kerja**: tulis 1 kalimat: bagaimana "securus yang sembrono" (terlalu yakin diri) terlihat di proyek `simda` atau proyekmu yang lain, dan 1 tindakan kecil untuk mengatasinya.
2. **CIA triad mapping**: ambil 1 kerentanan dari DVWA (Pertemuan 03) — jelaskan properti CIA mana yang **gagal** dan bagaimana.
3. **3 pilar, 1 risiko**: pilih risiko "password admin bocor" (atau risiko lain di stackmu). Buat tabel People / Process / Technology seperti di bagian 7, masing-masing minimal 2 kontrol.
4. **Analogi motor versi aplikasimu**: gambar/ulangi diagram KHAWATIR → TINDAKAN untuk **aplikasi webmu** (bukan motor) — 2 khawatir (kiri: keandalan, kanan: pencurian/bocor) + 3 tindakan per sisi.

---

## Quiz

<details>
<summary>Kerjakan dulu, baru buka kunci</summary>

1. Apa arti Latin *se-* + *cura* secara gabungan, dan mengapa "bebas dari kekhawatiran" itu definisi *security*?
2. Apa bedanya entri KBBI **"aman"** dan **"keamanan"**? Berikan 1 contoh kalimat untuk *keamanan*.
3. Sebutkan 3 properti CIA triad dan apa yang dimaksud "gagal" di masing-masing (beri 1 contoh per properti).
4. Sebutkan 3 pilar keamanan cyber dan beri 1 contoh kontrol untuk pilar **Process** pada aplikasi Node/Express.
5. Mengapa "teknologi lengkap" saja tidak cukup? Jelaskan dengan 1 skenario kegagalan di mana technology-nya ada tapi security-nya tetap bolong.
6. Apa itu *defense-in-depth* dan bagaimana analogi "Kunci Ganda + Kunci Rahasia + Alarm" memetakannya?
7. Sebutkan 1 contoh "patching" dan 1 contoh "manajemen secret" di stack Node/Express.
8. Sebutkan 1 sifat *securus* yang punya arti **buruk** dalam bahasa Latin kuno, dan kaitkan dengan satu kebiasaan buruk di dunia cyber.

</details>

<details>
<summary>Kunci jawaban</summary>

1. *se-* = bebas dari; *cura* = care/kecemasan. Gabungan = "bebas dari kekhawatiran" — itulah inti *security*: keadaan tenteram karena risiko sudah ditangani, bukan sekadar "tidak ada serangan" (karena serangan bisa ada tapi sudah di-mitigasi).
2. **aman** = adjektiva: bebas dari bahaya, bebas dari gangguan, terlindung, tidak mengandung risiko, tenteram. **keamanan** = nomina: *keadaan* aman; ketenteraman. Contoh: "polisi bertugas menjaga (memelihara) keamanan dan ketertiban".
3. **Confidentiality** — informasi tidak dibongkar ke pihak tidak berwenang; gagal = DB pelanggan bocor. **Integrity** — akurasi & kelengkapan; gagal = data "tertukar"/diubah diam-diam. **Availability** — bisa diakses saat dibutuhkan oleh yang berwenang; gagal = DDoS/ransomware bikin layanan down.
4. People, Process, Technology. Contoh kontrol Process: SOP offboarding akun (akses dicabut ≤24 jam setelah resign) + review akses tiap kuartal.
5. Contoh: MFA & firewall (technology) lengkap, tapi tidak ada SOP offboarding (process bolong) → mantan karyawan masih punya token valid → bisa akses DB produksi. Teknologi tidak bisa menutup lubang proses.
6. *Defense-in-depth* = keamanan berlapis; satu lapis tembus, lapis lain masih menjaga. Analogi: gembok (kunci ganda) + rantai (kunci rahasia) + alarm (deteksi) — kalau gembok dipatahkan, rantai menahan; kalau rantai putus, alarm memberi waktu untuk merespons.
7. Patching: `npm audit` + `npm update` dependensi yang ada CVE-nya. Manajemen secret: `process.env.DATABASE_URL` (bukan hardcode) + secret manager + jangan commit ke repo.
8. *Securus* juga berarti "careless, reckless" (sembrono/terlalu yakin). Kaitan: server "sudah di-hardening, tidak perlu dicek lagi" → dependensi tidak di-update → celah seperti Log4Shell (`CVE-2021-44228`) jadi masuk.

</details>

---

## Glosarium

| Istilah | Kepanjangan / asal | Catatan |
|---|---|---|
| **CIA triad** | Confidentiality, Integrity, Availability | 3 properti inti keamanan informasi (ISO 27000, NIST) |
| **Confidentiality** | — | informasi tidak dibongkar ke pihak tidak berwenang |
| **Integrity** | — | akurasi & kelengkapan data dijaga |
| **Availability** | — | bisa diakses & dipakai saat dibutuhkan oleh yang berwenang |
| **MFA** | Multi-Factor Authentication | login dengan >1 bukti (password + OTP + biometrik, dll.) |
| **Secret / API key** | — | string rahasia memberi akses; jangan di-hardcode / di-commit |
| **Patching** | — | menerapkan perbaikan dari vendor untuk menutup celah |
| **Dependensi** | — | paket pihak ketiga yang dipakai aplikasi (`node_modules`) |
| **Firewall** | — | pembatasan lalu lintas jaringan (port mana yang boleh) |
| **Backup** | — | salinan data yang bisa di-restore |
| **Defense-in-depth** | — | keamanan berlapis; satu lapis tembus, lapis lain masih menjaga |
| **People, Process, Technology** | — | 3 pilar keamanan cyber (beberapa framework menambah **data** ke-4) |
| **securus** | Latin | "bebas dari kekhawatiran; aman" — juga "careless, reckless" (sembrono) |
| **se- / cura** | Latin | *free from* / *care* (kecemasan) |
| **ISO/IEC 27000** | — | standar kosakata keamanan informasi; mendefinisikan *information security* = pelestarian CIA |
| **NIST** | National Institute of Standards and Technology | lembaga standar AS; source untuk banyak definisi keamanan |
| **CVE** | Common Vulnerabilities and Exposures | ID kerentanan publik (mis. `CVE-2021-44228`) |
| **Log4Shell** | CVE-2021-44228 | celah di library logging Java; contoh "securus sembrono" |

---

## Sumber & status verifikasi

| Klaim | Sumber | Status |
|---|---|---|
| Etimologi *se-* + *cura* → *securus* → *secure*; *securus* juga bermakna "careless, reckless" | [Etymonline — "secure"](https://www.etymonline.com/word/secure) | ✅ dicek 15 Des 2026 |
| Definisi KBBI **"aman"** (bebas dari bahaya/gangguan, terlindung, tidak mengandung risiko, tenteram) & **"keamanan"** (keadaan aman; ketenteraman) | KBBI Daring — entri [aman](https://kbbi.web.id/aman) & [keamanan](https://kbbi.web.id/keamanan) (mirror tidak resmi; situs resmi: [kbbi.kemdikbud.go.id](https://kbbi.kemdikbud.go.id)) | ✅ dicek 15 Des 2026 (via mirror) |
| Definisi **Confidentiality / Integrity / Availability** (ISO/IEC 27000) & *information security* = "preservation of confidentiality, integrity and availability of information" | [Wikipedia — CIA triad](https://en.wikipedia.org/wiki/CIA_triad) (menyiapkan ISO/IEC 27000) | ✅ dicek 15 Des 2026 |
| "Information security is an entity-wide responsibility and achieved through a combination of **people, process and technology**" | [California SAM 5300 — People, Process, and Technology: A Navigational Guide (2022)](https://cdt.ca.gov/wp-content/uploads/2022/09/SAM5300-People_Process_Technology-Navigational-Guide_September-2022.pdf) | ✅ dicek 15 Des 2026 |
| Diagram analogi motor (KHAWATIR → TINDAKAN, "TELAH HILANG", watermark CYBER ACADEMY) | `ss/assets/image.png` (file lokal) | ✅ ada di repo |
| "Beberapa framework menambah **data** sebagai elemen ke-4 (people, process, technology, data)" | — | 📄 belum diverifikasi (catatan tambahan, bukan dari materi asli) |
| Contoh kontrol per pilar (MFA, `pg_dump`, `npm audit`, rate limit, dsb.) | — | 📄 dari pengetahuan umum, bukan dari materi; semua contoh **hanya untuk lab sendiri / target dengan izin** |

Aturan main: semua contoh serangan & payload di catatan ini **hanya untuk lab milikmu sendiri** (DVWA lokal, container milikmu, repo pribadi). Di luar itu, menguji tanpa izin tertulis = ilegal — Pasal 30 UU ITE tidak peduli niatmu (lihat Pertemuan 03).
