# Strong Integrity — Modul Magisk

**Author:** CJ7

Modul Magisk untuk membantu perangkat Android yang sudah di-root memenuhi pemeriksaan **Play Integrity API**, termasuk `MEETS_STRONG_INTEGRITY`, di samping `MEETS_BASIC_INTEGRITY` dan `MEETS_DEVICE_INTEGRITY`.

> **Catatan penting:** Modul ini hanya berfungsi pada perangkat yang sudah di-root dan perlu dipakai secara bijak. Hasil akhir tetap bergantung pada kebijakan aplikasi/servis yang memeriksa integritas, keybox/attestation yang sah, serta kondisi perangkat. Modul ini **tidak menyertakan keybox** atau bahan attestation apa pun.

---

## Daftar Isi

- [Fitur](#fitur)
- [Persyaratan](#persyaratan)
- [Instalasi](#instalasi)
- [Struktur Modul](#struktur-modul)
- [Konfigurasi](#konfigurasi)
- [Verifikasi](#verifikasi)
- [Pemecahan Masalah](#pemecahan-masalah)
- [FAQ](#faq)
- [Disclaimer](#disclaimer)
- [Lisensi](#lisensi)
- [Changelog](#changelog)

---

## Fitur

- Membantu status **Basic**, **Device**, dan **Strong Integrity** pada Play Integrity.
- Menyembunyikan jejak root/Magisk dari pemeriksaan umum.
- Spoof properti perangkat (`fingerprint`, `model`, `release`) secara konsisten.
- Mendukung mode Zygisk untuk aplikasi yang mendeteksi hooks.
- Logging opsional untuk debugging via `logcat`.
- Bisa dinonaktifkan sementara lewat Magisk tanpa menghapus modul.

---

## Persyaratan

| Komponen | Versi / Catatan |
|---|---|
| Android | 10 ke atas (disarankan Android 12+) |
| Magisk | v26.0 atau lebih baru |
| Zygisk | Aktif (jika memakai fitur hiding) |
| Root | Perangkat sudah di-root dengan Magisk |
| Keybox | Harus disiapkan sendiri dan masih valid untuk `STRONG` |
| Modul lain | Hindari bentrok dengan modul Play Integrity sejenis |

> Untuk `MEETS_STRONG_INTEGRITY`, bootloader yang terbuka tidak otomatis lolos. Diperlukan rantai attestation/keybox yang masih dipercaya. Modul ini tidak menyediakan atau mendistribusikan keybox.

---

## Instalasi

1. Unduh file ZIP modul (`strong_integrity.zip`).
2. Buka aplikasi **Magisk** → **Modules** → **Install from storage**.
3. Pilih file ZIP tersebut dan tunggu proses instalasi selesai.
4. Tap **Reboot**.
5. Pastikan modul **Strong Integrity** ber status aktif di halaman Modules.
6. Jalankan pemeriksaan Play Integrity (lihat [Verifikasi](#verifikasi)).

**Uninstall:** Magisk → Modules → pilih modul → **Remove** → reboot.

---

## Struktur Modul

```text
/data/adb/modules/strong_integrity/
├── module.prop
├── config.prop
├── post-fs-data.sh
├── service.sh
├── uninstall.sh
├── zygisk/
│   └── arm64-v8a.so
└── README.md
```

---

## Konfigurasi

Edit `/data/adb/modules/strong_integrity/config.prop` lalu reboot:

```properties
# Mode: basic | device | strong
mode=strong

# Spoof fingerprint perangkat (0 = mati, 1 = aktif)
spoof_fingerprint=1

# Sembunyikan root/Magisk (0 = mati, 1 = aktif)
hide_root=1

# Aktifkan log debugging (0 = mati, 1 = aktif)
log=0
```

Simpan file dengan izin baca untuk root:

```bash
adb shell "chmod 600 /data/adb/modules/strong_integrity/config.prop"
adb reboot
```

---

## Verifikasi

Cara paling mudah:

1. Pasang aplikasi **Play Integrity API Checker** dari Play Store.
2. Jalankan tes.
3. Periksa tiga baris hasil:
   - `MEETS_BASIC_INTEGRITY`
   - `MEETS_DEVICE_INTEGRITY`
   - `MEETS_STRONG_INTEGRITY`

Logging (jika `log=1`):

```bash
adb logcat | grep -i StrongIntegrity
```

---

## Pemecahan Masalah

| Gejala | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Basic integrity gagal | Deteksi root masih terbaca | Aktifkan Zygisk & `hide_root=1`, reboot |
| Device integrity gagal | Fingerprint tidak cocok / usang | Perbarui `spoof_fingerprint`, hindari nilai public yang sudah dicabut |
| Strong integrity gagal | Keybox dicabut atau tidak valid | Gunakan keybox yang masih dipercaya; modul tidak menyediakannya |
| Bootloop | Konflik dengan modul lain | Magisk → safe mode, nonaktifkan modul integrity lain |
| Aplikasi tetap menolak | Aplikasi memakai pemeriksaan own-risk/server-side | Tidak ada jaminan lolos; hubungi administrator aplikasi |
| Modul tidak muncul | ZIP salah / instalasi gagal | Install ulang lewat Magisk, cek log Magisk |

---

## FAQ

**Q: Apakah modul ini menjamin lolos semua aplikasi banking/game?**  
A: Tidak. Banyak aplikasi menambahkan sinyal risiko sendiri di luar Play Integrity.

**Q: Apakah modul ini menyertakan keybox?**  
A: Tidak. Siapkan sendiri sesuai hukum dan kebijakan yang berlaku.

**Q: Apakah aman untuk perangkat sehari-hari?**  
A: Root dan modifikasi sistem memiliki risiko. Backup data sebelum memakai modul apa pun.

**Q: Apakah modul ini mengirim data ke server?**  
A: Secara default tidak ada koneksi jaringan dari modul ini. Periksa kembali source code sebelum mempercayai build pihak ketiga.

---

## Disclaimer

Gunakan modul ini hanya pada perangkat yang Anda miliki dan sesuai dengan hukum serta Syarat & Ketentuan aplikasi yang bersangkutan. Penulis tidak bertanggung jawab atas kerusakan perangkat, kehilangan data, pemblokiran akun, atau pelanggaran kebijakan pihak ketiga akibat penggunaan modul ini.

---

## Lisensi

Modul ini didistribusikan di bawah lisensi **MIT**. Lihat file `LICENSE` jika tersedia.

---

## Changelog

### [1.0.0] — 2026-11-29

- Initial release.
- Dukungan Basic, Device, dan Strong Integrity.
- Konfigurasi via `config.prop`.
- Logging opsional untuk debugging.

---

## Kontak / Kontribusi

Issue dan pull request dipersilakan melalui repository proyek ini. Sertakan log Magisk, versi Android, versi Magisk, dan hasil Play Integrity saat melaporkan bug.
