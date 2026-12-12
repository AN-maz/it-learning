# ss/ — screenshot evidence

Folder bukti screenshot buat lab pertemuan 02 (dan pertemuan berikutnya). Screenshot harus **memuat command + output-nya**, bukan cuma output, supaya bisa dicek tanpa nebak.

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
