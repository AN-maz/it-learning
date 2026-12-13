# Pertemuan 02 — Networking & Linux Fundamentals

> **Sumber:** `pdf/02-Networking_Linux_Fundamentals.pptx.pdf` — Fundamental Cybersecurity, 12 topik + 2 lab
> **Dicatat:** 12 Desember 2026 · progres belajar security, pertemuan 2
> **Cara baca:** tiap `##` = satu topik slide. Poin asli slide dikutip dulu, lalu **Penjelasan** dan **Contoh**.
> **Lab:** semua command di bagian *Lab* sudah aku jalankan & verifikasi di container Kali Docker (`kali-full:latest`), jadi output yang ditulis di sini bukan karangan. Screenshot-nya masuk ke folder [`ss/`](ss/README.md).

**Target pertemuan ini (dari slide):** mampu membaca konfigurasi jaringan, menjalankan perintah Linux dasar, dan menjelaskan risiko keamanan sederhana.

---

## Peta 12 topik

| # | Topik | Inti |
|---|---|---|
| 1 | Networking Fundamentals | komponen & jenis jaringan |
| 2 | TCP/IP | aturan komunikasi, TCP vs UDP |
| 3 | IP Address | IPv4, private IP, subnet, CIDR |
| 4 | OSI Layer | 7 lapisan + enkapsulasi |
| 5 | Ancaman jaringan | serangan per layer + mitigasi |
| 6 | Mengenal Linux | kernel, shell, terminal, distro |
| 7 | User & privilege | root, user biasa, sudo |
| 8 | Linux CLI | navigasi, file, baca, cari |
| 9 | Error handling | 3 error umum + exit status |
| 10 | File permission | rwx, owner/group/others, 640 |
| 11 | DNS, DHCP, port | nama→IP, IP otomatis, port umum |
| 12 | Troubleshooting | urutan diagnosis berbasis bukti |

Urutan deck-nya bagus: konsep jaringan → sistem operasi → praktik. Dua lab di akhir (Networking + Linux) langsung memakai semua topik itu.

---

## 1 / Networking Fundamentals

> **Sekumpulan perangkat yang saling terhubung untuk bertukar data dan berbagi sumber daya.**
> **Komponen utama:** Client • Server • Switch • Router • Access Point • Firewall • Media transmisi
> **Jenis jaringan:** LAN (area lokal) • MAN (area metropolitan) • WAN (area geografis luas)
> **Topologi umum:** star, bus, ring, mesh

### Penjelasan

Jaringan itu **lapisan-lapisan yang saling melengkapi**, bukan satu kotak. Yang perlu kamu hafal perannya:

| Komponen | Lapisan | Tugas | Ciri yang perlu diingat |
|---|---|---|---|
| **Client** | endpoint | minta data | laptop, HP, browser |
| **Server** | endpoint | menyediakan data/layanan | punya port terbuka |
| **Switch** | L2 | meneruskan frame berdasarkan **MAC address** | satu broadcast domain |
| **Router** | L3 | meneruskan paket antar jaringan berdasarkan **IP** | default gateway |
| **Access Point** | L2 | menghubungkan Wi-Fi ke jaringan kabel | bridge wireless↔ethernet |
| **Firewall** | L3–L7 | menyaring traffic sesuai aturan | stateful, NAT |
| **Media** | L1 | kabel (UTP/fiber) / gelombang radio | kecepatan & jarak |

**Jenis jaringan** dibedakan dari *jangkauan*: LAN (satu gedung, biasanya satu subnet), MAN (antar kampus/kota, sering pakai fiber), WAN (antar kota/negara, lewat ISP). Internet = WAN terbesar.

**Topologi** dibedakan dari *pola sambungan*:

- **Star** — semua node ke satu switch. Paling umum di LAN modern. Plus: gampang diisolasi per port; minus: switch jadi single point of failure.
- **Bus** — satu kabel bersama. Klasik, rawan tabrakan, hampir punah.
- **Ring** — tiap node terhubung ke dua tetangga. Kalau satu putus, bisa ganggu loop (kecuali ada redundansi).
- **Mesh** — banyak jalur antar node. Paling tahan gagal (Wi-Fi mesh, jaringan antar-router), paling mahal.

### Contoh

Kos-kosanmu: 1 router ISP (sekaligus firewall + DHCP) → 1 switch 8 port → 3 laptop + 1 TV + 1 AP Wi-Fi. Itu **LAN dengan topologi star**. Kalau switch mati, semua perangkat mati koneksinya walau router masih hidup → contoh nyata "single point of failure". Kalau kamu nambah AP mode **mesh** ke lantai 2, jalur datanya jadi dua (lewat kabel & lewat Wi-Fi antar-node) → lebih tahan gangguan.

---

## 2 / TCP/IP — aturan komunikasi data

> **4 lapisan:** APPLICATION (HTTP • HTTPS • DNS • SSH) · TRANSPORT (TCP • UDP) · INTERNET (IPv4 • IPv6 • ICMP) · NETWORK ACCESS (Ethernet • Wi-Fi)
>
> - **TCP** — connection-oriented; menyediakan pengurutan, acknowledgment, dan retransmission.
> - **UDP** — connectionless; overhead lebih kecil, tidak menjamin pengiriman atau urutan paket.

### Penjelasan

TCP/IP itu **model praktis** yang dipakai internet (OSI cuma model konseptual untuk belajar). Cara bacanya: setiap lapisan menambahkan "amplop" (enkapsulasi), dan penerima membuka amplop itu dari luar ke dalam.

| Lapisan | Data unit (PDU) | Contoh protokol | Alamat yang dipakai |
|---|---|---|---|
| Application | data/message | HTTP, HTTPS, DNS, SSH, FTP | nama domain / URL |
| Transport | segment (TCP) / datagram (UDP) | TCP, UDP | **port** |
| Internet | packet | IPv4, IPv6, ICMP | **IP address** |
| Network access | frame | Ethernet, Wi-Fi (802.11), ARP | **MAC address** |

**TCP vs UDP** — beda desain, bukan beda kualitas:

| Aspek | TCP | UDP |
|---|---|---|
| Koneksi | 3-way handshake (SYN → SYN-ACK → ACK) | tidak ada handshake |
| Keandalan | ACK + retransmission | tidak dijamin |
| Urutan | diurutkan pakai sequence number | tidak dijamin |
| Overhead | header 20+ byte, state per koneksi | header 8 byte, tanpa state |
| Dipakai untuk | HTTP/HTTPS, SSH, database | DNS (biasanya), DHCP, VoIP, game, streaming |

TCP cocok kalau **kehilangan 1 byte bikin rusak** (file, halaman web, query DB). UDP cocok kalau **kecepatan lebih penting daripada kelengkapan** (video call: frame hilang lebih baik daripada delay).

Catatan yang sering kelewat: **DNS pakai UDP untuk query biasa** (port 53), tapi pindah ke TCP kalau responsnya besar (DNSSEC, zone transfer). **ICMP** bukan TCP/UDP — dia protokol kontrol di lapisan internet, dipakai `ping` (echo request/reply) dan `traceroute` (TTL expired).

### Contoh — satu klik `https://example.com` itu apa saja

1. **DNS** (UDP 53): `example.com` → `104.20.23.154`
2. **TCP handshake** (SYN, SYN-ACK, ACK) ke `104.20.23.154:443`
3. **TLS handshake** (Application): tukar sertifikat, sepakat cipher
4. **HTTP GET /** di dalam TLS
5. Respons `200 OK` + HTML
6. Koneksi ditutup (FIN/ACK) atau di-keep-alive

Kalau kamu lihat di `tshark`, urutannya persis begitu — itu isi lab A nanti.

---

## 3 / IP Address — identitas pada jaringan

> **Contoh IPv4:** `192.168.10.25/24` — alamat 32-bit yang ditulis dalam empat oktet.
> **Makna /24:** subnet mask `255.255.255.0`; network `192.168.10.0`
> **Private IPv4:** `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16`
> **Istilah penting:** public IP, private IP, subnet mask, gateway, CIDR

### Penjelasan

IPv4 = 32 bit = 4 oktet × 8 bit (0–255). Dua bagian: **network** (prefiks) + **host**. `/24` artinya 24 bit pertama = network, sisa 8 bit = host.

```
192.168.10.25/24
├─ network : 192.168.10.0   (24 bit)
└─ host    : .25            (8 bit → 254 host bisa dipakai)
   subnet mask : 255.255.255.0
   broadcast   : 192.168.10.255
   range host  : 192.168.10.1 – 192.168.10.254
   gateway     : biasanya .1 atau .254
```

**Private IP** (RFC 1918) dipakai di dalam jaringan, nggak bisa dirutekan di internet — keluar lewat **NAT** di router yang punya **public IP**. Itu sebabnya container-mu dapat `172.17.0.x` (range `172.16/12`) dan bisa internet tanpa IP publik.

**CIDR** = cara nulis prefix: `/24` = 256 alamat, `/25` = 128, `/26` = 64, `/30` = 4 (2 host, buat link point-to-point). Angka host = `2^(32-prefix) - 2` (buang network & broadcast).

Istilah yang harus bisa dibedakan:

| Istilah | Arti |
|---|---|
| public IP | alamat yang bisa dijangkau dari internet |
| private IP | alamat internal, butuh NAT |
| subnet mask | penanda batas network vs host |
| gateway | router yang dipakai keluar dari subnet |
| CIDR | notasi prefix (`/24`) |

### Contoh

Kantor punya `192.168.10.0/24` dengan gateway `192.168.10.1`. Laptop `192.168.10.25` ping ke `192.168.10.40` → **langsung** (satu subnet, lewat switch/ARP). Ping ke `8.8.8.8` → dikirim ke gateway dulu → NAT → internet.

Kalau laptop dikasih `/25` (`255.255.255.128`), maka `192.168.10.200` dianggap **beda jaringan** dan dikirim ke gateway — padahal tetangga sendiri. Ini contoh misconfig subnet yang bikin "ping tetangga gagal tapi internet jalan". Di Docker: `/16` di `172.17.0.0/16` artinya ribuan alamat satu subnet — makanya `nmap` ke seluruh subnet bisa lama banget (lihat catatan lab).

---

## 4 / OSI Layer — 7 lapisan komunikasi

> | Layer | Nama | Fungsi |
> |---|---|---|
> | 7 | Application | layanan aplikasi |
> | 6 | Presentation | representasi / encoding |
> | 5 | Session | pengelolaan sesi |
> | 4 | Transport | komunikasi antarproses |
> | 3 | Network | IP & routing |
> | 2 | Data Link | frame & MAC |
> | 1 | Physical | sinyal & media |

### Penjelasan

OSI = model **konseptual** 7 lapisan. Fungsinya bukan "dihafal buat ujian", tapi jadi **kosakata** buat bilang "masalahnya di layer berapa" — dan buat motong serangan per layer.

| Layer | PDU | Contoh nyata | Kalau rusak, gejalanya |
|---|---|---|---|
| 7 Application | data | HTTP, DNS, SMTP | web error 500, DNS salah |
| 6 Presentation | data | TLS, JPEG, UTF-8 | sertifikat error, encoding rusak |
| 5 Session | data | cookie/session, RPC | login putus, sesi hilang |
| 4 Transport | segment/datagram | TCP, UDP | port ditolak, retransmisi |
| 3 Network | packet | IP, ICMP, routing | ping gagal, salah gateway |
| 2 Data Link | frame | Ethernet, ARP, MAC | satu switch mati, ARP aneh |
| 1 Physical | bit | kabel, Wi-Fi signal | link down, kabel lepas |

**Enkapsulasi**: kirim dari atas ke bawah, tiap lapisan nambah header (dan kadang trailer). Terima dari bawah ke atas, tiap lapisan buka header-nya. Itu sebabnya di `tshark` kamu lihat satu frame berisi Ethernet + IP + TCP + HTTP sekaligus.

**Cara pakai praktis**: troubleshooting bisa bottom-up (cek kabel → IP → gateway → DNS → aplikasi) atau top-down (aplikasi error → cek port → DNS). Yang penting konsisten dan berbasis bukti (topik 12).

### Contoh

Web kamu error "connection refused". Telusuri layer:

- L1: kabel/Wi-Fi nyala? `ip link` → UP
- L2: sampai ke gateway? `ip neigh` → ada MAC
- L3: IP & route bener? `ip route` → ada default via 172.17.0.1
- L4: port kebuka? `nc -vz host 5432` → refused → **ini masalahnya**: service DB nggak jalan
- L7: kalau port kebuka tapi 500 → baru cek aplikasi/log

Satu gejala, lima layer yang dicek berurutan — bukan langsung "restart server".

---

## 5 / Ancaman keamanan pada jaringan

> | Layer | Serangan |
> |---|---|
> | L2 Data Link | ARP Spoofing, MAC Flooding |
> | L3 Network | IP Spoofing, ICMP Flood |
> | L4 Transport | SYN Flood, UDP Flood |
> | L5–L6 | Session Hijacking, Downgrade |
> | L7 Application | SQL Injection, Cross-Site Scripting |
>
> **Mitigasi:** Filtering • Patch • Segmentation • Monitoring
> *Pemetaan OSI bersifat konseptual; satu serangan dapat melibatkan lebih dari satu layer.*

### Penjelasan

Yang bikin serangan jaringan jalan biasanya **protokol lama yang percaya begitu saja**. Per layer:

**L2 — ARP Spoofing.** ARP nggak punya autentikasi: siapa pun bisa jawab "IP 192.168.1.1 itu MAC saya". Penyerang mengirim ARP reply palsu terus-menerus → korban kirim traffic gateway ke MAC penyerang → **MITM** (bisa sniff, ubah, atau inject). Gejala: MAC gateway berubah, latency naik. Mitigasi: dynamic ARP inspection (switch), port security, static ARP untuk host kritis, segmentasi VLAN, monitoring `ip neigh`.

**L2 — MAC Flooding.** Banjiri tabel MAC switch sampai penuh → switch fallback ke mode hub (flood semua frame) → penyerang bisa sniff. Mitigasi: port security (batas MAC per port), VLAN, monitoring.

**L3 — IP Spoofing.** Kirim paket dengan source IP palsu. Dipakai buat refleksi/amplifikasi (mis. ICMP flood dengan source korban) atau bypass filter yang percaya IP. Mitigasi: ingress/egress filtering (uRPF), jangan auth berbasis IP saja.

**L3 — ICMP Flood.** Banjir echo request → CPU/bandwidth habis. Mitigasi: rate limit ICMP, firewall, monitoring.

**L4 — SYN Flood.** Kirim banyak SYN tanpa menyelesaikan handshake → tabel koneksi penuh → koneksi sah ditolak. Mitigasi: **SYN cookies** (`net.ipv4.tcp_syncookies=1`), backlog tuning, firewall/rate limit, anti-DDoS. Catatan penting: kalau SYN cookies aktif, `SYN_RECV` kecil itu **bukti mitigasi bekerja**, bukan bukti serangan gagal.

**L4 — UDP Flood.** Banjir datagram (sering spoofed) → bandwidth/CPU. Mitigasi: rate limit, filter, monitoring.

**L5–L6 — Session Hijacking / Downgrade.** Ambil session token (cookie, session id) lewat sniffing/XSS, atau paksa protokol turun ke versi lemah (TLS downgrade, cipher lemah). Mitigasi: TLS kuat, HSTS, cookie `Secure`+`HttpOnly`, rotasi session setelah login, mTLS untuk internal.

**L7 — SQLi / XSS.** Bukan serangan jaringan, tapi lewat jaringan. Mitigasi: parameterized query, escaping/CSP, WAF, patch.

**Mitigasi di slide** cuma 4 kata, tapi itu kerangkanya: **filtering** (batasi siapa boleh apa), **patch** (tutup bug), **segmentation** (batasi jangkauan kalau satu host kena), **monitoring** (deteksi yang lolos).

### Contoh

Lab ARP spoof sederhana di Docker (dua container satu network): attacker kirim ARP reply "gw gateway"-nya, korban jadi kirim semua paket ke attacker. Bukti yang diambil: `ip neigh` di korban (MAC gateway berubah) + `tcpdump` di attacker (paket korban kelihatan). Ini yang bikin kamu paham kenapa **HTTPS tetap penting** walau jaringan sudah "internal": MITM bisa lihat metadata & mencoba downgrade, tapi isi TLS nggak kebaca tanpa cert palsu yang dipercaya.

---

## 6 / Mengenal Linux

> **Linux = kernel yang menjadi inti sistem operasi dan mengelola proses, memori, perangkat, serta sumber daya.**
> **Distribusi:** Ubuntu • Debian • Fedora • Arch Linux — tiap distro punya ekosistem & pengelolaan paket.
> **Kernel = inti sistem • Shell = pemroses perintah • Terminal = antarmuka untuk berinteraksi dengan shell.**

### Penjelasan

Tiga istilah yang sering dicampur:

| Istilah | Apa itu | Contoh |
|---|---|---|
| **Kernel** | program inti: jadwal CPU, memori, driver, syscall, network stack | Linux 6.x, `uname -r` |
| **Shell** | program yang membaca perintahmu dan menjalankannya | bash, zsh, fish, sh |
| **Terminal** | aplikasi/window yang menampilkan shell | GNOME Terminal, tmux, SSH session |
| **Distro** | kernel + userland + package manager + kebijakan | Ubuntu, Debian, Kali, Fedora, Arch |

Distro beda **package manager** (apt/dpkg, dnf/rpm, pacman), versi paket, dan default config. Konsepnya sama; yang berubah cuma cara install.

Kali itu Debian-based, package manager **apt**, dan default-nya banyak tool security. Untuk belajar, container Kali cukup: filesystem terisolasi, bisa dihapus tanpa merusak host.

### Contoh

```bash
uname -r                 # versi kernel
cat /etc/os-release      # distro & versi
echo $SHELL              # shell yang dipakai
ps aux | head            # proses yang jalan
```

Satu baris `echo $SHELL` langsung menjawab "kenapa `VAR=$(cmd)` error di fish tapi jalan di bash" — beda shell, beda sintaks.

---

## 7 / User hierarchy & privilege

> - **ROOT** — UID 0, hak administratif penuh.
> - **REGULAR USER** — akun harian dengan hak akses terbatas.
> - **SUDO** — menjalankan perintah tertentu dengan privilege administratif.
>
> **Prinsip Least Privilege:** gunakan hak akses minimum yang diperlukan. Hindari bekerja sebagai root tanpa kebutuhan.

### Penjelasan

Linux mengidentifikasi user dengan **UID** dan group dengan **GID**. `root` = UID 0; user biasa biasanya UID ≥ 1000. Nama user cuma label — yang dicek kernel adalah angka ID-nya.

| Peran | UID | Boleh apa | Kenapa dipakai |
|---|---|---|---|
| root | 0 | semua (termasuk hapus sistem) | administrasi, bukan kerja harian |
| user biasa | 1000+ | file & proses miliknya | kerja harian, batasi blast radius |
| sudo | user biasa + aturan | perintah tertentu sebagai root | jejak audit, least privilege |

**Kenapa jangan kerja sebagai root:** satu typo (`rm -rf /`) atau satu script jahat bisa menghapus sistem; malware yang jalan sebagai root dapat kontrol penuh; log jadi ambigu (semua aksi tercatat sebagai root). **Sudo** lebih baik karena: perintah terbatas (`/etc/sudoers`), password diminta ulang, dan tiap pemakaian tercatat di `/var/log/auth.log`.

Cek identitas & hak:

```bash
whoami            # nama user efektif
id                # UID, GID, group
sudo -l           # perintah apa yang boleh di-sudo
```

> **Catatan Docker:** container Kali yang kamu jalankan **default-nya root** (`whoami` → `root`). Itu praktis buat lab, tapi justru contoh nyata kenapa "root by default" berbahaya: kalau ada satu bug di aplikasi yang jalan di container itu, penyerang dapat root *di dalam container*. Di produksi biasakan `USER nonroot` + `--read-only` + capability terbatas.

### Contoh

Di container, bikin user biasa lalu lihat bedanya:

```bash
useradd -m -s /bin/bash labuser
su - labuser -c 'whoami'
su - labuser -c 'id'
su - labuser -c 'cat /root/lab-linux/catatan.txt'
```

Output yang aku dapat (bukan karangan):

```
labuser
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser)
cat: /root/lab-linux/catatan.txt: Permission denied
```

User yang sama juga nggak bisa `ls /root` → `Permission denied`. Bandingkan: sebagai root, perintah itu sukses. **Ini least privilege dalam satu layar.**

---

## 8 / Linux CLI — perintah dasar

> | Kategori | Perintah |
> |---|---|
> | Navigasi | `pwd` • `ls` • `cd` |
> | Kelola file | `mkdir` • `touch` • `cp` • `mv` • `rm` |
> | Baca isi file | `cat` • `less` • `head` • `tail` |
> | Pencarian | `grep` • `find` |

### Penjelasan

Kunci CLI Linux: **perintah + opsi + argumen**, dan semuanya berupa teks yang bisa di-pipe.

| Perintah | Fungsi | Opsi yang paling kepakai |
|---|---|---|
| `pwd` | lokasi sekarang | — |
| `ls` | daftar isi | `-l` detail, `-a` hidden, `-h` ukuran human, `-t` urut waktu |
| `cd` | pindah direktori | `cd -` balik, `cd ~` home |
| `mkdir` | buat folder | `-p` buat parent sekaligus |
| `touch` | buat file kosong / update timestamp | — |
| `cp` | salin | `-r` rekursif, `-p` preserve permission |
| `mv` | pindah / rename | — |
| `rm` | hapus | `-r` rekursif, `-f` paksa (hati-hati!) |
| `cat` | cetak seluruh isi | `-n` nomor baris |
| `less` | baca per halaman | `/kata` cari, `q` keluar |
| `head` / `tail` | awal / akhir file | `-n 20`, `tail -f` ikuti log |
| `grep` | cari teks | `-i` ignore case, `-r` rekursif, `-n` nomor baris, `-v` invert |
| `find` | cari file | `-name`, `-type f/d`, `-size`, `-perm` |

Tiga kebiasaan yang bikin cepat:

1. **Pipe** `|` — output satu perintah jadi input berikutnya: `ps aux | grep ssh`
2. **Redirect** `>`, `>>`, `2>` — simpan output / error ke file
3. **`--help` / `man`** — `man ls`, `ls --help`; jangan hafal semua opsi

### Contoh

```bash
mkdir -p ~/lab-linux/docs && cd ~/lab-linux/docs
touch catatan.txt
echo "baris 1: tes permission" > catatan.txt
ls -l
cat catatan.txt
tail -n 1 catatan.txt
grep -rn "permission" ~/lab-linux
find ~/lab-linux -type f -name "*.txt"
```

Hasil `find` cuma file `.txt`; `grep -rn` kasih nomor baris + nama file. Kombinasi `grep` + `find`/`ps`/`ss` itu 80% kerja harian di Linux.

---

## 9 / Error handling & exit status

> **Pesan error umum:** `Command not found` · `No such file or directory` · `Permission denied`
> **Exit status 0 umumnya berarti berhasil.**

### Penjelasan

Tiap perintah mengembalikan **exit status** (0 = sukses, ≠0 = gagal). Ini yang dipakai script/CI buat nentuin lanjut atau berhenti — bukan warna teks di terminal.

| Error | Exit code khas | Arti | Penyebab umum | Cara cek |
|---|---|---|---|---|
| `command not found` | 127 | programnya nggak ada | belum install, salah nama, `PATH` salah | `command -v nama` |
| `No such file or directory` | 1 | path/file nggak ada | typo, salah direktori, file belum dibuat | `ls -l path`, `pwd` |
| `Permission denied` | 1 (atau 2) | ada tapi nggak boleh | permission file, bukan owner, butuh root | `ls -l`, `id` |

Cek status: `echo $?` **tepat setelah** perintah (variabel ini ketimpa perintah berikutnya). Di script: `if ! cmd; then ...` atau `set -e` (berhenti kalau ada yang gagal).

Pemisahan stream juga penting: **stdout** (hasil normal) vs **stderr** (error). `2>` mengalihkan error; `&>` dua-duanya.

### Contoh — output asli dari container

```bash
sl
# bash: sl: command not found
echo $?          # 127

cat file-yang-tidak-ada
# cat: file-yang-tidak-ada: No such file or directory
echo $?          # 1

su - labuser -c 'cat /root/lab-linux/catatan.txt'
# cat: /root/lab-linux/catatan.txt: Permission denied
echo $?          # 1
```

Tiga error, tiga penyebab beda: **nggak ada program** vs **nggak ada file** vs **nggak punya izin**. Jangan asal `sudo` — `sudo` nggak nolongin `command not found`, dan nggak boleh dipakai buat menutupi masalah permission yang seharusnya diperbaiki.

Simpan error buat laporan/lab:

```bash
sl 2> error-command.txt
cat error-command.txt
```

---

## 10 / File permission

> **r = Read (4) • w = Write (2) • x = Execute (1)** — **Owner • Group • Others**
> **Contoh: 640 = owner read/write, group read, others tidak memiliki akses.**

### Penjelasan

`ls -l` menampilkan 10 karakter pertama: tipe file + 3 triplet permission.

```
-rw-r----- 1 root root 0 Dec 12 18:20 catatan.txt
│└┬┘└┬┘└┬┘
│ │  │  └── others : ---  (0)
│ │  └───── group  : r--  (4)
│ └──────── owner  : rw-  (6)
└────────── tipe   : - file biasa (d = direktori, l = symlink)
```

Hitung oktal: **r=4, w=2, x=1**, jumlahkan per triplet.

| Mode | Owner | Group | Others | Kapan dipakai |
|---|---|---|---|---|
| `600` | rw | – | – | file rahasia (kunci, token) |
| `640` | rw | r | – | catatan/laporan: group boleh baca, publik tidak |
| `644` | rw | r | r | file publik (HTML statis) |
| `755` | rwx | rx | rx | direktori & script executable |
| `777` | rwx | rwx | rwx | **hindari** — semua orang bisa ubah |

Detail yang sering bikin bingung:

- **Direktori butuh `x` buat "masuk"** — `r` cuma buat list nama. Tanpa `x`, `cd` gagal walau `r` ada.
- **`umask`** menentukan permission default file baru. `umask 022` → file `644`, folder `755`. Cek: `umask`.
- **Ubah permission**: `chmod 640 file` (numerik) atau `chmod u+x,g-w file` (simbolik).
- **Ubah owner**: `chown user:group file` (butuh root).
- **SUID/SGID/sticky** (`4755`, `2775`, `1777`) — mekanisme khusus; `find / -perm -4000` buat audit.

### Contoh

```bash
cd ~/lab-linux
touch catatan.txt
ls -l catatan.txt            # -rw-r--r--  (644 default)
chmod 640 catatan.txt
ls -l catatan.txt            # -rw-r-----  (640)
stat catatan.txt             # octal + owner + timestamp
stat -c '%a %U:%G %n' catatan.txt   # 640 root:root catatan.txt
```

Maksud `640` di slide: **kamu** bisa baca & tulis, **grup** cuma baca, **orang lain** nggak bisa apa-apa. Cocok buat catatan lab: teman satu grup boleh baca, publik nggak.

---

## 11 / DNS, DHCP & port umum

> - **DNS** — menerjemahkan nama domain menjadi informasi alamat jaringan.
> - **DHCP** — memberikan konfigurasi IP secara otomatis kepada perangkat.
> - **Port umum:** 22 SSH • 53 DNS • 67/68 DHCPv4 • 80 HTTP • 443 HTTPS

### Penjelasan

**DNS** itu "buku telepon" internet, hirarkis: root → TLD (`.com`) → authoritative (`example.com`). Record yang perlu dikenal:

| Record | Fungsi | Contoh |
|---|---|---|
| `A` | nama → IPv4 | `example.com → 104.20.23.154` |
| `AAAA` | nama → IPv6 | `example.com → 2606:4700:10::…` |
| `CNAME` | alias ke nama lain | `www → example.com` |
| `MX` | server email | `10 mail.example.com` |
| `NS` | nameserver domain | `ns1.example.com` |
| `TXT` | teks bebas (SPF, verifikasi) | `v=spf1 …` |

Alur query: aplikasi → **resolver** (di `/etc/resolv.conf`, atau Docker's `127.0.0.11`) → kalau cache kosong, tanya recursive resolver → root → TLD → authoritative → jawaban di-cache sesuai TTL.

**DHCP** = IP otomatis, 4 langkah **DORA**: **D**iscover (client broadcast) → **O**ffer (server kasih IP) → **R**equest (client minta IP itu) → **A**ck (server konfirmasi). Yang dikasih: IP, subnet mask, gateway, DNS, lease time. Port: server 67/UDP, client 68/UDP.

**Port** = alamat layanan di dalam host (16-bit, 0–65535). Yang wajib hafal:

| Port | Layanan | Catatan security |
|---|---|---|
| 22 | SSH | target brute force; matikan password auth, pakai key |
| 53 | DNS | amplifikasi DDoS; jangan open resolver |
| 67/68 | DHCP | rogue DHCP bisa kasih gateway palsu |
| 80 | HTTP | plaintext; redirect ke 443 |
| 443 | HTTPS | TLS; cek versi/cipher |
| 3306 | MySQL | sering salah kebuka ke publik |
| 5432 | PostgreSQL | idem (contoh di lab Docker) |
| 6379 | Redis | sering tanpa auth |
| 8080 | HTTP alternatif | dev server; jangan dipublikasi |

Cek port yang **listen** di host: `ss -tulpn` (t=TCP, u=UDP, l=listen, p=proses, n=numerik).

### Contoh

```bash
getent hosts example.com        # resolusi via resolver sistem
dig +short example.com          # tanya DNS default
dig @1.1.1.1 example.com +short # tanya DNS tertentu (Cloudflare)
dig example.com MX +short       # record email
cat /etc/resolv.conf            # resolver yang dipakai
ss -tulpn                       # port yang kebuka
```

Kalau `ping 1.1.1.1` sukses tapi `ping example.com` gagal, berarti **IP jalan, DNS bermasalah** — bukan jaringan mati. Itu langkah diagnosa nomor 4 di topik 12.

---

## 12 / Network troubleshooting

> **Urutan: 1) interface aktif? → 2) IP & subnet benar? → 3) gateway dapat dijangkau? → 4) DNS berhasil resolve? → 5) port/layanan merespons?**
> *Troubleshooting dilakukan bertahap berdasarkan bukti, bukan menebak-nebak penyebab.*

### Penjelasan

Prinsipnya: **eliminasi dari yang paling dekat ke yang paling jauh**. Tiap langkah punya command + bukti, dan kamu berhenti di langkah pertama yang gagal.

| # | Pertanyaan | Command | Kalau gagal, artinya |
|---|---|---|---|
| 1 | interface aktif? | `ip link` / `ip -br addr` | link down / nggak ada IP (DHCP gagal) |
| 2 | IP & subnet benar? | `ip -br addr` | salah subnet/mask → nggak bisa capai tetangga |
| 3 | gateway dapat dijangkau? | `ip route` + `ping <gw>` | routing salah / kabel / VLAN |
| 4 | DNS resolve? | `getent hosts`, `dig` | DNS server mati / resolv.conf salah |
| 5 | port/layanan merespons? | `nc -vz host port`, `ss -tulpn`, `curl -I` | service mati / firewall drop |
| 6 | (opsional) jalur & paket | `traceroute`, `tcpdump`/`tshark` | di hop mana hilang / apa yang dikirim |

Jangan lompat ke "restart semua". Tiap langkah menghasilkan **bukti** yang bisa ditulis di laporan: "langkah 3 gagal, ping gateway 100% loss, `ip route` kosong".

### Contoh

Kasus: "internet mati".

```
ip -br addr      → eth0 UP 172.17.0.2/16            ✅ ada IP
ip route         → default via 172.17.0.1            ✅ ada gateway
ping -c 2 172.17.0.1 → 2 received                    ✅ gateway hidup
ping -c 2 1.1.1.1    → 2 received                    ✅ keluar ke internet
getent hosts x.com   → kosong                          ❌ DNS gagal
cat /etc/resolv.conf → nameserver 203.0.113.9         ← penyebabnya
```

Kesimpulan: jaringan fisik & routing **sehat**, masalahnya resolver. Fix: ganti nameserver, tes ulang `dig`. Itu laporan troubleshooting yang benar: gejala → 6 bukti → 1 akar masalah → 1 perbaikan → verifikasi.

---

## Lab — persiapan container Kali

Deck-nya pakai Wireshark GUI, tapi kamu pakai Kali **Docker** (tanpa GUI). Solusinya: **`tshark`** (versi CLI Wireshark, output-nya sama-sama dari engine Wireshark) di dalam container. Semua command di bawah sudah aku jalankan di `kali-full:latest` dan hasilnya persis seperti yang kutulis.

### 0.1 Jalankan container

Dari host (fish/bash sama-sama jalan, satu baris):

```bash
docker run -it --rm --name kali-lab --cap-add NET_RAW --cap-add NET_ADMIN -v "$HOME/Documents/it-learning/lab:/work" kali-full:latest
```

- `--cap-add NET_RAW --cap-add NET_ADMIN` → wajib buat `nmap` & capture paket (tanpa ini `nmap` error `Operation not permitted`).
- `-v ...:/work` → folder `lab/` di repo muncul sebagai `/work`, jadi transcript bisa disimpan ke host.
- `--rm` → container hilang saat keluar (lab bersih).

### 0.2 Cek tool

```bash
cd /work
for c in ip ping dig tshark tcpdump nmap ss whoami id chmod stat curl python3; do printf '%-9s %s\n' "$c" "$(command -v $c || echo MISSING)"; done
```

Semua harus keluar path (`/usr/bin/...`). Kalau ada `MISSING`, kamu pakai image `kalilinux/kali-rolling` (base kosong, ~190 MB tanpa tool) — ganti ke `kali-full`.

> **Catatan:** IP container (`172.17.0.x`) & hostname berubah tiap kali `docker run`. Itu normal — justru bagus buat latihan "baca IP sendiri".

---

## Lab A — Networking (deck: lab A)

Tiap langkah: **command → apa yang harus kelihatan → file SS**.

### A1. Interface & IP

```bash
ip -br addr
```

Harus kelihatan: `lo` (127.0.0.1/8) dan `eth0` dengan IP `172.17.0.x/16` + state `UP`.

![A1 — `ip -br addr`: eth0 172.17.0.x/16, state UP](ss/02-a1-ip-addr.png)

### A2. Routing / default gateway

```bash
ip route
```

Harus kelihatan: baris `default via 172.17.0.1 dev eth0` (gateway = host Docker) dan baris `172.17.0.0/16 ... src 172.17.0.x`.

![A2 — `ip route`: default via 172.17.0.1 dev eth0](ss/02-a2-ip-route.png)

### A3. ARP cache / neighbor

```bash
ip neigh
ping -c 2 172.17.0.1
ip neigh
```

`ip neigh` pertama bisa **kosong** (belum ada traffic). Setelah ping, muncul `172.17.0.1 dev eth0 lladdr xx:xx:... REACHABLE` — itu bukti ARP bekerja (dan di sinilah ARP spoofing mengubah MAC).

![A3 — `ip neigh` setelah ping: MAC gateway + REACHABLE](ss/02-a3-ip-neigh.png)

> screenshot yang **sudah ada** MAC-nya, bukan yang kosong

### A4. Ping IP vs ping domain

```bash
ping -c 4 1.1.1.1
ping -c 4 example.com
```

Bandingkan: yang kedua menampilkan `PING example.com (104.20.23.154)` — artinya domain **di-resolve dulu** ke IP, baru ping. Kalau ping IP sukses tapi ping domain gagal → DNS bermasalah.

![A4 — ping 1.1.1.1 vs ping example.com (domain di-resolve dulu)](ss/02-a4-ping-ip-domain.png)

### A5. DNS: resolver sistem vs query langsung

```bash
getent hosts example.com
dig +short example.com
dig @1.1.1.1 example.com +short
cat /etc/resolv.conf
```

`getent` pakai resolver sistem (`/etc/resolv.conf`); `dig @1.1.1.1` nanya langsung ke Cloudflare — hasil bisa beda (cache/TTL/GeoDNS).

![A5 — getent, dig, dig @1.1.1.1, /etc/resolv.conf](ss/02-a5-dns.png)

### A6. Capture ICMP di tshark

```bash
tshark -i eth0 -f icmp -T fields -e frame.number -e ip.src -e ip.dst -e icmp.type -e frame.len > /tmp/icmp.txt 2>/dev/null &
TP=$!
sleep 1; ping -c 4 1.1.1.1 >/dev/null; sleep 1
kill -INT $TP; wait $TP 2>/dev/null
cat /tmp/icmp.txt
```

Harus kelihatan 8 baris (4 request + 4 reply). `icmp.type 8` = echo request, `0` = echo reply. **Ini bukti "ping itu ICMP"**, bukan TCP.

![A6 — tshark: icmp.type 8 (request) & 0 (reply)](ss/02-a6-tshark-icmp.png)

> Kenapa `TP=$!` + `kill -INT` + `wait`: tshark nulis ke file dengan buffer, jadi kalau langsung `cat` hasilnya kosong. SIGINT bikin dia flush + tutup file. (Ini pitfall nyata yang aku kena waktu nyiapin lab.)

### A7. Capture DNS (UDP 53)

```bash
tshark -i eth0 -f "udp port 53" -T fields -e frame.number -e ip.src -e ip.dst -e dns.qry.name -e dns.a > /tmp/dns.txt 2>/dev/null &
TP=$!
sleep 2; dig @1.1.1.1 example.com +short; sleep 2
kill -INT $TP; wait $TP 2>/dev/null
cat /tmp/dns.txt
```

Harus kelihatan minimal 2 baris: query (dst 1.1.1.1, `example.com`) dan response (src 1.1.1.1, `dns.a` = IP hasil).

![A7 — tshark: DNS query + dns.a response](ss/02-a7-tshark-dns.png)

### A8. Capture TCP + HTTP

```bash
tshark -i eth0 -f "tcp port 80" -T fields -e frame.number -e ip.src -e ip.dst -e tcp.flags.str -e http.request.method -e http.host > /tmp/tcp.txt 2>/dev/null &
TP=$!
sleep 2; curl -s -o /dev/null http://example.com; sleep 2
kill -INT $TP; wait $TP 2>/dev/null
cat /tmp/tcp.txt | head -12
```

Yang harus kelihatan: `S` (SYN) → `AS` (SYN-ACK) → `A` (ACK) = **3-way handshake**, lalu baris `GET` + `example.com` = request HTTP, dan `F` di akhir = koneksi ditutup.

![A8 — tshark: SYN / SYN-ACK / ACK + GET example.com](ss/02-a8-tshark-tcp-http.png)

### A9. Port yang listen

```bash
ss -tulpn
python3 -m http.server 8080 >/dev/null 2>&1 &
sleep 1
ss -tulpn | grep 8080
curl -sI http://localhost:8080 | head -3
```

`ss` pertama kosong/nyaris kosong (nggak ada service). Setelah HTTP server jalan: `tcp LISTEN 0.0.0.0:8080 users:(("python3",...))`. Ini cara ngecek port kebuka **dan** proses pemiliknya.

![A9 — `ss -tulpn`: :8080 LISTEN milik python3](ss/02-a9-ss-port.png)

### A10. Scan port dengan nmap

```bash
nmap -Pn -p 22,80,443 --open example.com
```

Harus kelihatan `80/tcp open http` dan `443/tcp open https`. `-Pn` = jangan ping dulu (banyak host blokir ICMP), `--open` = tampilkan yang terbuka saja.

![A10 — nmap: 80/tcp & 443/tcp open](ss/02-a10-nmap.png)

---

## Lab B — Linux (deck: lab B)

### B1. Buat folder & file

```bash
mkdir -p ~/lab-linux && cd ~/lab-linux
touch catatan.txt
ls -l
```

Harus kelihatan `-rw-r--r-- 1 root root 0 ... catatan.txt` → default 644 (karena `umask 022`).

![B1 — `ls -l`: catatan.txt default 644](ss/02-b1-file.png)

### B2. Identitas user

```bash
whoami
id
```

Di container: `root` dan `uid=0(root) gid=0(root)`. Ini contoh "kerja sebagai root" — nyambung ke least privilege.

![B2 — `whoami` & `id`: uid=0(root)](ss/02-b2-whoami-id.png)

### B3. Permission 640 + verifikasi

```bash
chmod 640 catatan.txt
ls -l catatan.txt
stat catatan.txt
stat -c '%a %U:%G %n' catatan.txt
```

`ls -l` harus jadi `-rw-r-----`, `stat` nunjukin `(0640/-rw-r-----)` + `Uid: (0/root) Gid: (0/root)`. Baris terakhir mempersingkat jadi `640 root:root catatan.txt`.

![B3 — chmod 640 + `ls -l` + `stat`](ss/02-b3-chmod-stat.png)

### B4. Bukti "Permission denied" (least privilege)

```bash
useradd -m -s /bin/bash labuser
su - labuser -c 'whoami; id'
su - labuser -c 'cat /root/lab-linux/catatan.txt'
```

Harus kelihatan `uid=1001(labuser)` lalu `cat: /root/lab-linux/catatan.txt: Permission denied` — user biasa nggak bisa nembus home root.

![B4 — `su labuser` → Permission denied](ss/02-b4-permission-denied.png)

### B5. Dua pesan error + exit code

```bash
sl; echo "exit=$?"
cat file-yang-tidak-ada; echo "exit=$?"
sl 2> error-command.txt
cat error-command.txt
```

Harus kelihatan: `command not found` dengan `exit=127`, lalu `No such file or directory` dengan `exit=1`, lalu isi file error.

![B5 — exit 127 (command not found) & exit 1 (No such file)](ss/02-b5-error-exit.png)

### B6. Cari isi & file

```bash
echo "catatan permission 640" > catatan.txt
grep -n "permission" catatan.txt
find ~ -type f -name "*.txt" 2>/dev/null
ls -l /root/lab-linux
```

`grep -n` kasih nomor baris; `find` nemu semua `.txt`; `2>/dev/null` buang error permission dari folder lain (biar output bersih buat SS).

![B6 — `grep -n` & `find ~ -name '*.txt'`](ss/02-b6-grep-find.png)

### B7. Baca sebagian file

```bash
head -n 1 catatan.txt
tail -n 1 catatan.txt
wc -l catatan.txt
```

`head` = awal, `tail` = akhir, `wc -l` = jumlah baris. Ini yang dipakai buat baca log panjang tanpa `cat` semua.

![B7 — `head` / `tail` / `wc -l`](ss/02-b7-head-tail.png)

---

## Checklist screenshot (folder `ss/`)

| # | File | Perintah | Yang wajib kelihatan |
|---|---|---|---|
| 1 | `02-a1-ip-addr.png` | `ip -br addr` | eth0 + IP |
| 2 | `02-a2-ip-route.png` | `ip route` | default via 172.17.0.1 |
| 3 | `02-a3-ip-neigh.png` | `ip neigh` setelah ping | MAC + REACHABLE |
| 4 | `02-a4-ping-ip-domain.png` | `ping 1.1.1.1` & `ping example.com` | domain → IP |
| 5 | `02-a5-dns.png` | `getent`, `dig`, `resolv.conf` | hasil resolusi |
| 6 | `02-a6-tshark-icmp.png` | tshark + ping | type 8 & 0 |
| 7 | `02-a7-tshark-dns.png` | tshark + dig | query & response |
| 8 | `02-a8-tshark-tcp-http.png` | tshark + curl | SYN/ACK + GET |
| 9 | `02-a9-ss-port.png` | `ss -tulpn` | 8080 LISTEN |
| 10 | `02-a10-nmap.png` | `nmap -p 22,80,443` | 80/443 open |
| 11 | `02-b1-file.png` | `mkdir/touch/ls -l` | file 644 |
| 12 | `02-b2-whoami-id.png` | `whoami`, `id` | uid=0 |
| 13 | `02-b3-chmod-stat.png` | `chmod 640`, `stat` | 640 root:root |
| 14 | `02-b4-permission-denied.png` | `su labuser` | Permission denied |
| 15 | `02-b5-error-exit.png` | `sl`, `cat` | 127 & 1 |
| 16 | `02-b6-grep-find.png` | `grep`, `find` | hasil pencarian |
| 17 | `02-b7-head-tail.png` | `head`, `tail` | potongan file |

Aturan penamaan: `02-<langkah>-<slug>.png`, taruh di `ss/`, commit sekali di akhir. Screenshot harus **memuat command-nya** (bukan cuma output) — biar bisa diverifikasi tanpa nebak.

---

## Pitfalls Docker (yang aku temuin waktu nyiapin lab)

- **`kalilinux/kali-rolling` = base kosong.** Nggak ada `ip`, `ping`, `tshark`, `nmap`. Pakai `kali-full` (atau `uts-kali-tools` kalau nggak butuh tshark/nmap).
- **`nmap` butuh capability.** Tanpa `--cap-add NET_RAW --cap-add NET_ADMIN` → `/usr/lib/nmap/nmap: Operation not permitted`. tshark biasanya jalan tanpa itu, tapi aman pakai caps dua-duanya.
- **Output tshark ke file ke-buffer.** `cat` langsung setelah capture = kosong. Selalu `kill -INT` + `wait` dulu.
- **`ping` ke domain butuh DNS; `ping` ke IP nggak.** Kalau `ip neigh` kosong, ping dulu gateway.
- **Docker DNS bisa beda.** Di mesin ini `/etc/resolv.conf` container ikut resolver host; di setup lain bisa `127.0.0.11` (embedded DNS Docker). Selalu cek `cat /etc/resolv.conf`.
- **Container default root.** `whoami` = root. Jangan kira itu sama dengan "user biasa" — justru dipakai buat demo permission.
- **IP/hostname container berubah tiap run.** Catat IP saat SS, jangan bingung kalau besok beda.
- **Jangan scan subnet `/16`.** `nmap -sn 172.17.0.0/16` bisa jalan lama; scan IP spesifik (`172.17.0.1`) atau target kecil.

---

## Tugas — Linux Network Investigation

Dari slide, yang harus dikerjakan & dikumpulkan:

- Uji konektivitas dan DNS
- Temukan DNS + TCP di Wireshark (di Docker: **tshark**, bagian A6–A8)
- Buat file Linux dan atur permission (B1–B3)
- Dokumentasikan 2 pesan error + solusinya (B5)
- Form pengumpulan: link Google Form ada di slide terakhir deck (URL-nya kepotong jadi 3 baris di PDF — copy dari file aslinya, jangan diketik ulang).
- Lab tambahan: **TryHackMe — Network Fundamentals** (`tryhackme.com/module/network-fundamentals`) dan **OverTheWire Bandit** (`overthewire.org/wargames/bandit/bandit0.html`).

Template laporan:

```md
### Linux Network Investigation — <nama>
1. Interface & IP: <eth0 172.17.0.x/16> — bukti: ss/02-a1-ip-addr.png
2. Gateway & route: <default via 172.17.0.1> — ss/02-a2-ip-route.png
3. Ping IP vs domain: <hasil + kesimpulan DNS> — ss/02-a4-...
4. DNS di tshark: <query example.com → 104.x> — ss/02-a7-...
5. TCP handshake di tshark: <SYN/SYN-ACK/ACK + GET> — ss/02-a8-...
6. File & permission: <640 root:root, arti per triplet> — ss/02-b3-...
7. Error 1: `sl` → command not found (exit 127) → penyebab & solusi
8. Error 2: `cat file` → No such file (exit 1) → penyebab & solusi
9. Kesimpulan: apa yang membuktikan DNS/TCP/permission bekerja
```

---

## Cek pemahaman

<details><summary>1. Kenapa ping ke 1.1.1.1 bisa sukses tapi ping ke example.com gagal?</summary>

Karena ping ke IP nggak butuh DNS; ping ke domain butuh resolusi nama dulu. Kalau IP jalan dan domain gagal, masalahnya di DNS (resolver mati, `/etc/resolv.conf` salah, atau record-nya nggak ada) — bukan konektivitas.
</details>

<details><summary>2. Apa beda switch dan router, dan di layer mana masing-masing?</summary>

Switch L2 meneruskan frame berdasarkan MAC di dalam satu jaringan/broadcast domain. Router L3 meneruskan paket antar jaringan berdasarkan IP dan jadi default gateway. Switch nggak bisa nyambungin dua subnet beda tanpa router/VLAN routing.
</details>

<details><summary>3. TCP vs UDP — kapan milih yang mana?</summary>

TCP kalau kehilangan/urutan data bikin rusak: HTTP, SSH, database. UDP kalau latency lebih penting daripada kelengkapan: DNS query, DHCP, VoIP, game, streaming.
</details>

<details><summary>4. Arti `192.168.10.25/24` — network, range host, broadcast?</summary>

Network `192.168.10.0`, mask `255.255.255.0`, range host `.1`–`.254`, broadcast `.255`. Total 256 alamat, 254 bisa dipakai host.
</details>

<details><summary>5. Kenapa `640` bukan `644` buat catatan?</summary>

640 = owner rw, group r, others none. 644 = others juga bisa baca. Buat catatan/laporan yang nggak perlu publik, 640 membatasi pembacaan ke owner + grup saja.
</details>

<details><summary>6. Exit code 127 vs 1 — bedanya?</summary>

127 = perintahnya nggak ditemukan (program belum ada/salah nama/PATH). 1 = perintah jalan tapi gagal (file nggak ada, permission, dsb). Cek dengan `echo $?` tepat setelah perintah.
</details>

<details><summary>7. Kenapa `ip neigh` kosong di awal?</summary>

ARP cache baru terisi setelah ada komunikasi. Ping gateway dulu, baru entri MAC muncul. Kalau setelah ping tetap kosong, berarti L2/L3 belum nyambung.
</details>

<details><summary>8. Apa yang dibuktikan SYN, SYN-ACK, ACK di capture?</summary>

3-way handshake TCP: client minta koneksi (SYN), server setuju (SYN-ACK), client konfirmasi (ACK). Setelah itu baru data (HTTP GET) dikirim. Kalau cuma SYN berulang tanpa SYN-ACK, biasanya port tertutup/firewall drop.
</details>

<details><summary>9. Kalau `whoami` = root di container, apakah itu aman?</summary>

Bukan "aman", tapi konsekuensi default. Root di container = penuh di dalam container; kalau ada bug RCE, penyerang dapat root. Praktik produksi: user non-root, read-only filesystem, capability minimal, jangan mount socket Docker.
</details>

---

## Glosarium

| Istilah | Arti |
|---|---|
| **LAN / MAN / WAN** | jaringan lokal / metropolitan / luas |
| **switch** | perangkat L2, meneruskan frame by MAC |
| **router** | perangkat L3, routing antar jaringan, gateway |
| **AP** | access point Wi-Fi |
| **topologi star/bus/ring/mesh** | pola sambungan jaringan |
| **TCP/IP** | model 4 lapisan yang dipakai internet |
| **PDU** | data unit per layer (frame/packet/segment) |
| **handshake** | negosiasi awal koneksi (TCP 3-way, TLS) |
| **ICMP** | protokol kontrol (ping, traceroute) |
| **IPv4 / IPv6** | alamat 32-bit / 128-bit |
| **oktet** | 8 bit; IPv4 = 4 oktet |
| **subnet mask** | batas network vs host |
| **CIDR** | notasi prefix (`/24`) |
| **private IP** | RFC 1918: 10/8, 172.16/12, 192.168/16 |
| **NAT** | terjemahan private ↔ public IP |
| **gateway** | pintu keluar subnet |
| **ARP** | pemetaan IP → MAC (tanpa autentikasi) |
| **MAC address** | alamat fisik L2 |
| **OSI** | model referensi 7 lapisan |
| **enkapsulasi** | penambahan header per layer |
| **MITM** | man-in-the-middle |
| **ARP spoofing** | ARP reply palsu → traffic dibelokkan |
| **SYN flood** | banjir SYN tanpa ACK → tabel koneksi penuh |
| **SYN cookies** | mitigasi SYN flood |
| **session hijacking** | pengambilalihan sesi/token |
| **kernel** | inti OS: proses, memori, driver |
| **shell** | pemroses perintah (bash/zsh/fish) |
| **distro** | kernel + userland + package manager |
| **UID / GID** | ID user / group |
| **root** | UID 0, akses penuh |
| **sudo** | jalankan perintah sebagai root sesuai aturan |
| **least privilege** | akses minimum yang cukup |
| **exit status** | kode hasil perintah (0 = sukses) |
| **stdout / stderr** | stream output normal / error |
| **permission rwx** | read 4, write 2, execute 1 |
| **umask** | mask permission default file baru |
| **chmod / chown** | ubah permission / owner |
| **DNS** | nama → alamat |
| **resolver** | komponen yang menjawab query DNS |
| **A / AAAA / CNAME / MX / NS / TXT** | tipe record DNS |
| **DHCP / DORA** | pemberian IP otomatis & 4 langkahnya |
| **port** | alamat layanan (16-bit) |
| **listen** | state socket menunggu koneksi |
| **tshark / tcpdump** | capture paket CLI |
| **Wireshark** | analyzer paket (GUI, engine sama dengan tshark) |

---

## Sumber & catatan verifikasi

**Dicek langsung (12 Des 2026, di container `kali-full:latest`):**
- Semua command Lab A & Lab B di atas — output di catatan ini hasil eksekusi nyata (IP `172.17.0.x`, `icmp.type` 8/0, SYN/ACK/GET, `640 root:root`, exit 127/1, `Permission denied`).
- `nmap` diverifikasi dengan `--cap-add NET_RAW --cap-add NET_ADMIN`.

**Rujukan (dari slide, belum semua aku buka):**
- Cisco Networking Academy — Networking Basics
- Ubuntu Documentation — Networking & Command Line
- IETF RFC 791 (IP) · RFC 9293 (TCP)
- MITRE ATT&CK — Network Sniffing, Adversary-in-the-Middle
- Wireshark User Guide — Packet Analysis
- Linux man-pages (`man ip`, `man ss`, `man tshark`)

**Belum diverifikasi:**
- URL Google Form di slide terakhir (di PDF kepotong jadi 3 baris) — ambil dari deck asli.
- Detail modul TryHackMe & OverTheWire (isi/level bisa berubah).

> Semua command di sini untuk container lab milik sendiri. Jangan scan/capture jaringan orang lain tanpa izin.
