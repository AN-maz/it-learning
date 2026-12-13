# ss/ — screenshot evidence

Folder bukti screenshot buat lab pertemuan 02 (dan pertemuan berikutnya). Screenshot harus **memuat command + output-nya**, bukan cuma output, supaya bisa dicek tanpa nebak.

Semua screenshot pertemuan 02 sudah di-embed langsung di [../pertemuan02.md](../pertemuan02.md) (satu gambar per langkah A1–A10 dan B1–B7), jadi checklist di bawah ini statusnya = terpasang. PNG disimpan dalam palet 128 warna (lossless-visible: PSNR > 40 dB, ~200 KB total untuk 17 file) supaya repo tetap ringan.

## Checklist pertemuan 02

| # | File | Langkah | Yang wajib kelihatan |
|---|------|---------|---------------------|
| 1 | `02-a1-ip-addr.png` | A1 | `eth0` + IP 172.17.0.x/16 |
| 2 | `02-a2-ip-route.png` | A2 | `default via 172.17.0.1` |
| 3 | `02-a3-ip-neigh.png` | A3 | MAC gateway + `REACHABLE` |
| 4 | `02-a4-ping-ip-domain.png` | A4 | ping IP vs ping domain |
| 5 | `02-a5-dns.png` | A5 | `getent` + `dig` + resolv.conf |
| 6 | `02-a6-tshark-icmp.png` | A6 | `icmp.type` 8 & 0 |
| 7 | `02-a7-tshark-dns.png` | A7 | query + `dns.a` |
| 8 | `02-a8-tshark-tcp-http.png` | A8 | SYN/SYN-ACK/ACK + GET |
| 9 | `02-a9-ss-port.png` | A9 | `:8080 LISTEN` |
| 10 | `02-a10-nmap.png` | A10 | 80/443 open |
| 11 | `02-b1-file.png` | B1 | file default 644 |
| 12 | `02-b2-whoami-id.png` | B2 | `uid=0(root)` |
| 13 | `02-b3-chmod-stat.png` | B3 | `640 root:root` |
| 14 | `02-b4-permission-denied.png` | B4 | `Permission denied` |
| 15 | `02-b5-error-exit.png` | B5 | exit 127 & 1 |
| 16 | `02-b6-grep-find.png` | B6 | hasil grep/find |
| 17 | `02-b7-head-tail.png` | B7 | head/tail/wc |

## Aturan

- Format PNG, nama `02-<langkah>-<slug>.png` (pertemuan 03 pakai prefix `03-`).
- Terminal di-resize secukupnya biar teks nggak kepotong; jangan crop sampai command hilang.
- Commit sekali di akhir setelah semua langkah selesai (`git add ss/`).
- Jangan simpan screenshot yang berisi data sensitif (token, password, IP publik pribadi).

## Checklist pertemuan 03 (DVWA)

| # | File | Yang wajib kelihatan |
|---|------|---------------------|
| 1 | `03-a1-docker-run.png` | `docker run` + log `DVWA ready` |
| 2 | `03-a2-login.png` | halaman login DVWA |
| 3 | `03-a3-setup-db.png` | "Database has been created" |
| 4 | `03-a4-security-low.png` | DVWA Security = low |
| 5 | `03-a5-sqli-normal.png` | `id=1` → admin |
| 6 | `03-a6-sqli-union.png` | dump user + hash |
| 7 | `03-a7-md5-crack.png` | `printf 'password' \| md5sum` cocok |
| 8 | `03-a8-cmd-injection.png` | `uid=33(www-data)` |
| 9 | `03-a9-xss.png` | `Hello alert(1)` / popup |
| 10 | `03-a10-impossible.png` | payload ditolak di Impossible |
| 11 | `03-a11-view-source.png` | source low vs impossible |
| 12 | `03-a12-docker-ps.png` | `docker ps` / `docker logs` |
