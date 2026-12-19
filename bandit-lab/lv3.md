# Level 3 → Level 4

## Goal 
Password tersimpan dalam hidden file di dalam direktori inhere.

**Konsep**: File tersembunyi di Linux diawali dengan titik (.). Perintah ls biasa tidak menampilkannya.

```bash
# Masuk ke direktori inhere
cd inhere
# Tampilkan semua file termasuk hidden
ls -la
# Baca hidden file (nama file biasanya ...Hiding-From-You atau .hidden)
cat .hidden
# atau
cat "...Hiding-From-You"
```

Penjelasan: Flag -a pada ls -la berarti all, menampilkan file yang diawali titik.

---

pass: xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq