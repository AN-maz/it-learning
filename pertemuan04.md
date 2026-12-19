# Pertemuan 04 — Bandit Lab (Level 0 → 15)

## Cara main

```bash
ssh banditN@bandit.labs.overthewire.org -p 2220
```

Setiap kali nemu password baru → login ke level berikutnya, terus begitu sampai tamat. Password tiap level **berubah-ubah** antar akun — simpan di `bandit-lab/pass.md` begitu ketemu.

---

## Peta 3 fase (lab 0–15)

| Fase | Level | Tema | Tools utama |
|---|---|---|---|
| **Fase 1** — Dasar file & navigasi | 0 → 5 | baca file, nama aneh, hidden, tipe file | `cat`, `ls`, `file` |
| **Fase 2** — Pencarian & manipulasi teks | 5 → 10 | saring file, saring baris, ekstrak string | `find`, `grep`, `sort`, `uniq`, `strings` |
| **Fase 3** — Kripto & jaringan | 10 → 15 | decode, unpack berlapis, SSH key, netcat, SSL | `base64`, `tr`, `xxd`, `gunzip`, `ssh -i`, `nc`, `openssl` |

### Logbook password (akun lo)

Kunci baca `pass.md`: baris `lvN: X` artinya **X = password untuk login ke `banditN`**.

| Level | Pass | Status |
|---|---|---|
| 0 | `bandit0` | default dari halaman game |
| 1 | — | **belum tersimpan** (isi `readme` bandit0) |
| 2 | `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` | ✓ terverifikasi (SSH) |
| 3 | `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME` | ✓ terverifikasi (SSH) |
| 4 | `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq` | dari lv3.md |
| 5 | `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` | dari lv4.md |
| 6 | `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` | dari lv5.md |
| 7 | `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` | ✓ terverifikasi (SSH) |
| 8 | `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` | ✓ terverifikasi (SSH) |
| 9 | `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` | dari pass.md |
| 10 | `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` | dari pass.md |
| 11 | `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` | dari pass.md |
| 12 | `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` | dari pass.md |
| 13 | `qQYQiHOBPR8zR61qxYqX45quvihF2uzk` | dari pass.md |
| 14 | `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65` | dari pass.md |
| 15 | `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7` | ✓ terverifikasi (SSH) |

---

# FASE 1 — Dasar File & Navigasi (0 → 5)

## Lab 1 / Level 0 → Level 1

**Goal:** password level berikutnya ada di file `readme` di home directory.

**Konsep:** login SSH pertama + navigasi dasar. `ls` untuk daftar isi direktori, `cat` untuk membaca isi file.

**Step-by-step:**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220   # pass: bandit0
ls
cat readme
```

**Penjelasan:** level 0 murni uji koneksi SSH — belum ada jebakan. Setelah `cat readme`, salin password-nya dan login ke bandit1.

**Pass:** `<pass bandit1 — belum tersimpan, isi dari cat readme>`

---

## Lab 2 / Level 1 → Level 2

**Goal:** password ada di file bernama `-` di home directory.

**Konsep:** nama file dengan karakter khusus. `cat -` akan **gagal** karena bash menginterpretasi `-` sebagai flag "baca dari stdin", bukan nama file.

**Step-by-step:**

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
# Cara 1: path relatif
cat ./-
# Cara 2: full path
cat /home/bandit1/-
```

**Penjelasan:** dengan `./` di depan, bash paham bahwa `-` itu **path file**, bukan option command. `./-` = "file `-` di direktori ini".

**Pass:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

---

## Lab 3 / Level 2 → Level 3

**Goal:** password ada di file yang **namanya mengandung spasi** di home directory.

**Konsep:** spasi adalah pemisah argumen di shell. Tanpa handling, `cat --spaces in this filename--` dipecah shell jadi beberapa argumen.

**Step-by-step:**

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
ls
# Cara 1: quotes
cat "./--spaces in this filename--"
# Cara 2: escape tiap spasi
cat ./--spaces\ in\ this\ filename--
# Cara 3: tab completion (ketik awal nama, tekan TAB)
cat --sp[TAB]
```

**Penjelasan:** dua jebakan sekaligus — ada **spasi** (wajib di-quote/escape) dan nama mulai dengan `--` (bisa dianggap flag, diatasi dengan `./`). Quotes bikin spasi jadi satu argumen utuh; `./` bikin `--` tidak dianggep option.

**Pass:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

---

## Lab 4 / Level 3 → Level 4

**Goal:** password ada di **hidden file** di dalam direktori `inhere`.

**Konsep:** file tersembunyi di Linux diawali titik (`.`). `ls` biasa **tidak** menampilkannya.

**Step-by-step:**

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
cd inhere
ls -la                 # flag -a = all, termasuk hidden
cat .hidden
# (nama file-nya bisa juga "...Hiding-From-You" — cek hasil ls -la)
```

**Penjelasan:** `-a` dari `ls -la` = *all*, menampilkan file yang diawali titik. Hidden file itu bukan di-hide dari filesystem — hanya tidak ditampilkan oleh `ls` default.

**Pass:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

---

## Lab 5 / Level 4 → Level 5

**Goal:** password ada di **satu-satunya file human-readable** di direktori `inhere`.

**Konsep:** perintah `file` menentukan tipe data suatu file (ASCII text, binary, dll).

**Step-by-step:**

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
cd inhere
file ./*               # cek tipe semua file
cat ./-file07          # yang bertipe "ASCII text" itu
```

**Penjelasan:** `file` menganalisis content dan melaporin tipe datanya. Di antara banyak file binary, hanya satu yang *ASCII text* — itu tempat password-nya.

**Pass:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

---

# FASE 2 — Pencarian & Manipulasi Teks (5 → 10)

## Lab 6 / Level 5 → Level 6

**Goal:** password ada di file di bawah `inhere` dengan properti: human-readable, **1033 bytes**, **tidak executable**.

**Konsep:** `find` dengan multiple flag untuk menyaring file berdasarkan properties.

**Step-by-step:**

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```

**Penjelasan:**
- `-type f` → hanya file (bukan direktori)
- `-size 1033c` → ukuran tepat 1033 bytes (`c` = bytes)
- `! -executable` → bukan file executable

**Pass:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

---

## Lab 7 / Level 6 → Level 7

**Goal:** password ada di suatu tempat **di seluruh server**, file-nya: milik user `bandit7`, group `bandit6`, ukuran **33 bytes**.

**Konsep:** `find` dari root + filter owner/group/size + buang noise error.

**Step-by-step:**

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

**Penjelasan:**
- `2>/dev/null` → buang semua pesan "Permission denied" (error stream) biar output bersih
- `find /` = mulai dari root, jadi bisa nemu file di mana pun di server (selama lo punya akses baca)

**Pass:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

---

## Lab 8 / Level 7 → Level 8

**Goal:** password ada di file `data.txt` di sebelah kata **"millionth"**.

**Konsep:** `grep` memfilter baris berdasarkan pattern — efisien untuk file besar.

**Step-by-step:**

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
grep "millionth" data.txt
```

**Penjelasan:** file-nya ~3 juta baris — `cat` nggak akan ketemu. `grep "millionth"` langsung tunjukin baris yang mengandung kata kuncinya.

**Pass:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

---

## Lab 9 / Level 8 → Level 9

**Goal:** password adalah satu-satunya baris yang **hanya muncul sekali** di `data.txt`.

**Konsep:** pipeline `sort` + `uniq -u` untuk menemukan baris unik.

**Step-by-step:**

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
sort data.txt | uniq -u
```

**Penjelasan:**
- `sort` → mengurutkan agar baris duplikat berdekatan (prasyarat `uniq`)
- `uniq -u` → tampilkan hanya baris yang **tidak** punya duplikat

Urutan penting: `sort` dulu, baru `uniq`. `uniq` cuma membandingkan baris bersebelahan.

**Pass:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

---

## Lab 10 / Level 9 → Level 10

**Goal:** password ada di `data.txt` (file **binary**) sebagai string human-readable di antara karakter `=`.

**Konsep:** `strings` mengekstrak text yang bisa dibaca dari file binary.

**Step-by-step:**

```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
strings data.txt | grep "=="
```

**Penjelasan:** `data.txt` di level ini isinya binary — `cat` akan bikin terminal lo berantakan. `strings` memfilter byte yang membentuk teks terbaca, lalu `grep "=="` cari yang di antara tanda `=`.

**Pass:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

---

# FASE 3 — Kripto & Jaringan (10 → 15)

## Lab 11 / Level 10 → Level 11

**Goal:** password di `data.txt` di-encode dengan **Base64**.

**Konsep:** Base64 merepresentasikan data binary dalam bentuk ASCII 6-bit.

**Step-by-step:**

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
base64 -d data.txt
# atau
cat data.txt | base64 --decode
```

**Penjelasan:** Base64 itu **encoding**, bukan enkripsi — tidak ada kunci, tinggal decode. Output-nya langsung menampilkan password.

**Pass:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

---

## Lab 12 / Level 11 → Level 12

**Goal:** password di `data.txt` di-encode dengan **ROT13** (tiap huruf dirotasi 13 posisi).

**Konsep:** ROT13 = substitution cipher sederhana (Caesar cipher n=13). `tr` untuk transliterasi karakter.

**Step-by-step:**

```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Penjelasan:** `tr 'A-Za-z' 'N-ZA-Mn-za-m'` mengganti setiap huruf dengan pasangan ROT13-nya (A↔N, B↔O, dst). ROT13 bersifat simetris — encode dan decode-nya pakai rumus yang sama.

**Pass:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

---

## Lab 13 / Level 12 → Level 13

**Goal:** `data.txt` adalah **hexdump** dari file yang **berulang kali dikompresi**.

**Konsep:** mengenali & membuka berbagai format kompresi secara berlapis: gzip, bzip2, tar.

**Step-by-step (sesuai catatan lo di `bandit-lab/lv12.md`):**

```bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
# 1. siapkan direktori kerja terisolasi di /tmp
D=$(mktemp -d) && cp data.txt "$D" && cd "$D"
# 2. kembalikan hexdump ke bentuk biner
xxd -r data.txt > data.bin
# 3. cek tipe, lalu ekstrak sesuai deteksi (ulangi hingga dapat text)
file data.bin
mv data.bin data.gz && gunzip data.gz            # → gzip
file data
mv data data.bz2 && bzip2 -d data.bz2            # → bzip2
file data
mv data data.gz && gunzip data.gz                # → gzip lagi
tar -xf data                                    # → arsip tar → data5.bin
tar -xf data5.bin                               # → data6.bin
mv data6.bin data6.bz2 && bzip2 -d data6.bz2      # → bzip2
tar -xf data6                                   # → data8.bin
mv data8.bin data8.gz && gunzip data8.gz         # → selesai
cat data8
```

**Penjelasan:** siklusnya: `xxd -r` (hex → biner) → `file` (cek tipe) → ekstrak sesuai tipe → `file` lagi → ulangi. Bisa 5–10 lapis. Pitfall lo: sempat nyangkut di `data8.bz2` karena coba `bzip2 -d` padahal isinya gzip — cukup rename ke `.gz` dulu, baru `gunzip`.

**Pass:** `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

---

## Lab 14 / Level 13 → Level 14

**Goal:** tidak ada password biasa — yang ada **SSH private key** untuk login ke bandit14.

**Konsep:** autentikasi SSH dengan **private key** alih-alih password.

**Step-by-step:**

```bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
ls                          # → sshkey.private
ssh -i sshkey.private bandit14@localhost -p 2220
# setelah masuk sebagai bandit14:
cat /etc/bandit_pass/bandit14
```

**Penjelasan:** flag `-i` menentukan *identity file* (private key) untuk autentikasi. Mulai level ini ada pola baru: **bukan semua transisi pakai password** — kadang lo diberi key, kadang harus submit password ke port.

**Pass:** `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

---

## Lab 15 / Level 14 → Level 15

**Goal:** submit password bandit14 ke **port 30000 di localhost** untuk mendapat password berikutnya.

**Konsep:** komunikasi jaringan dasar dengan `nc` (netcat) — kirim/menerima data via TCP port.

**Step-by-step:**

```bash
# masih sebagai bandit14
echo "aaWecNkG4FhxJQxz07uiwzVP6bJiYS65" | nc localhost 30000
# atau interaktif:
nc localhost 30000   # lalu ketik password bandit14 + Enter
```

**Penjelasan:** di level ini "server" lo sendiri yang jadi judge — port 30000 di localhost menunggu password bandit14, dan kalau benar langsung membalas dengan password bandit15. `nc` = *netcat*, tool paling dasar untuk ngobrol via port: `nc host port` untuk connect, `nc -l -p port` untuk listen.

**Pass:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`
