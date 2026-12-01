# Rapor Mental & Perkembangan Santri — Pondok Pesantren Al-Jauhar Tungkaran

Aplikasi web untuk mengisi rapor mental dan aktivitas santri. Guru cukup mengisi nilai **BS / B / S / K / KS**; aplikasi otomatis:

- mengubah huruf menjadi angka (BS = 95, B = 90, S = 75, K = 60, KS = 45 — bisa diubah di **Pengaturan**),
- menampilkan grafik per bidang dan grafik radar 15 aspek mental kepribadian,
- menyusun catatan perkembangan untuk wali santri,
- membuat lembar rapor 4 halaman yang bisa **dicetak**, diunduh sebagai **PDF**, atau **gambar PNG** untuk dikirim lewat WhatsApp.

Santri dikelompokkan per kelas: Kelas 1, 1 Intensif, 2, 3, 3 Intensif, 4, 5, dan 6.

## Penyimpanan data

Repo ini **hanya berisi kode aplikasi** — tidak ada data santri di dalamnya.
Data santri tersimpan di peramban (browser) perangkat yang dipakai mengisi rapor.

- Buat cadangan secara rutin lewat tombol **Cadangan → Unduh cadangan** (berkas `.json`).
- Untuk memindahkan data ke perangkat lain, buka aplikasi di perangkat itu lalu **Cadangan → Pulihkan dari .json**.
- Jangan unggah berkas cadangan ke repo ini, karena berisi data pribadi santri.

## Menjalankan

Aktifkan GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
Aplikasi akan tersedia di `https://<nama-akun>.github.io/rapot-santri-aljauhar/`.
