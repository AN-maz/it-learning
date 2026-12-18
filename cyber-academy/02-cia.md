# **Modul 2 — CIA Triangle**

## **1. Pengertian CIA Triangle**

CIA Triangle adalah tiga prinsip dasar keamanan informasi yang menjadi tujuan utama Cyber Security.

CIA merupakan singkatan dari:

- **Confidentiality** = Kerahasiaan.
- **Integrity** = Keutuhan data.
- **Availability** = Ketersediaan.

## **2. Confidentiality (Kerahasiaan)**

**Pengertian:** Melindungi data atau informasi agar hanya dapat diakses oleh pihak yang memiliki izin.

### **Klasifikasi data**

| Klasifikasi   | Pengertian                                                            |
| ------------- | --------------------------------------------------------------------- |
| Public        | Boleh diketahui siapa saja.                                           |
| Internal Only | Hanya untuk lingkungan internal organisasi.                           |
| Confidential  | Informasi rahasia yang aksesnya dibatasi.                             |
| Restricted    | Informasi sangat sensitif, hanya pihak tertentu yang boleh mengakses. |

### **Mekanisme keamanan**

- Username & Password.
- Two-Factor Authentication (2FA).
- Biometric Verification (sidik jari/wajah).
- Security Token.
- Access Control List (ACL).

**Contoh:** Data pelanggan dalam database tidak boleh diakses oleh pengguna yang tidak memiliki hak akses.

## **3. Integrity (Keutuhan Data)**

**Pengertian:** Menjaga data agar tetap akurat, lengkap, konsisten, dan tidak berubah tanpa izin.

### **Data Integrity**

Integritas data memastikan data tetap benar dan tidak mengalami perubahan yang tidak sah, mulai dari proses pembuatan hingga diterima atau digunakan.

Tiga aspek integritas:

- **Proses:** Memastikan data tidak berubah selama pengiriman.
- **Kondisi:** Mengukur validitas dan ketepatan data.
- **Fungsi:** Memastikan informasi tetap sesuai dengan data aslinya dan dapat diaudit.

### **Ancaman terhadap Integrity**

1. Data Corruption = Data rusak.
2. Data Modification = Data diubah tanpa izin.
3. Unauthorized Disclosure = Informasi dibuka kepada pihak yang tidak berwenang.

### **Cara melindungi data**

- Data Encryption.
- Data Backup.
- Access Control.
- Input Validation.
- Data Validation.

**Contoh:** Saldo rekening tidak boleh berubah tanpa transaksi yang sah.

## **4. Availability (Ketersediaan)**

**Pengertian:** Memastikan sistem, jaringan, dan data selalu dapat diakses oleh pengguna yang memiliki otorisasi ketika dibutuhkan.

### **Dampak jika sistem tidak tersedia**

1. Kerugian finansial.
2. Masalah kepatuhan (compliance).
3. Kehilangan peluang bisnis.
4. Penurunan reputasi organisasi.

### **Solusi menjaga Availability**

- Optimize Network Design = Mengoptimalkan desain jaringan.
- Redundant Storage = Menyediakan penyimpanan cadangan.
- Automated Failover = Mengalihkan layanan secara otomatis ketika sistem utama gagal.
- Data Maintenance = Pemeliharaan data secara berkala.
- Virtualization = Menggunakan teknologi virtualisasi untuk pengelolaan sumber daya.

### **Tingkat Availability**

Semakin tinggi persentase availability, semakin sedikit waktu sistem mengalami downtime.

| Availability | Downtime per tahun |
| ------------ | ------------------ |
| 99,8%        | 17,52 jam          |
| 99,9%        | 8,76 jam           |
| 99,95%       | 4,38 jam           |
| 99,99%       | 52,56 menit        |
| 99,999%      | 5,26 menit         |
| 99,9999%     | 31,5 detik         |
| 99,99999%    | 3,15 detik         |

**Catatan:** Istilah *Five Nines* berarti availability 99,999%, dengan downtime sekitar 5,26 menit per tahun.

## **5. Smishing**

**Pengertian:** Smishing adalah salah satu bentuk Phishing yang menggunakan SMS untuk menipu korban agar mengklik link, memberikan informasi pribadi, atau melakukan transfer uang.

### **Cara kerja Smishing**

1. **Penyerang mengirim SMS**

   Contoh: pesan hadiah, penawaran, atau aktivasi kartu kredit.
2. **Korban mengikuti instruksi**

   Mengklik link, membalas SMS, menelepon nomor, atau mentransfer uang.
3. **Korban menjadi sasaran**

   Data pribadi atau uang korban dapat dicuri.

### **Mengapa Smishing populer?**

- SMS cenderung sering dibuka pengguna.
- Identitas nomor pengirim bisa sulit diverifikasi.
- Pesan dapat menggunakan website palsu yang terlihat resmi.

### **Cara menghindari Smishing**

1. Jangan merespons SMS mencurigakan.
2. Verifikasi informasi melalui website atau Contact Center resmi.
3. Hapus dan blokir nomor mencurigakan.
4. Jangan mudah tergiur hadiah atau penawaran.

## **Ringkasan Hafalan**

**CIA Triangle**

| Prinsip         | Fokus                          | Contoh             |
| --------------- | ------------------------------ | ------------------ |
| Confidentiality | Siapa yang boleh melihat data? | Password, 2FA      |
| Integrity       | Apakah data tetap benar?       | Validation, backup |
| Availability    | Apakah sistem bisa diakses?    | Redundant storage  |

**Smishing**

Penipuan melalui SMS untuk mencuri data atau uang dengan menyamar sebagai pihak terpercaya.

**Tips mengingat CIA:**

- Confidentiality → Data tidak boleh bocor.
- Integrity → Data tidak boleh dimanipulasi.
- Availability → Data harus tersedia.

Ketiganya saling melengkapi. Sistem yang aman bukan hanya menjaga data agar tidak bocor, tetapi juga memastikan datanya benar dan tetap bisa digunakan.