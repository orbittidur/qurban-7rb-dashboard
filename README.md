# Qurban 7rb Sehari — Dashboard

Dashboard recap tabungan Qurban Idul Adha 1448 Hijriah (2027), Rp7.000 per hari.

- `index.html` adalah dashboard-nya, satu file, tanpa build.
- Angka diambil live dari spreadsheet "QURBAN 7RB SEHARI" lewat endpoint publik Google Sheets, jadi update sheet = dashboard ikut berubah. Syaratnya spreadsheet tetap dibagikan "siapa saja yang punya link bisa melihat".
- Kalau data live gagal diambil, dashboard menampilkan data terakhir yang tersimpan di dalam file.

## Publish ke GitHub Pages

1. Buat repo baru di GitHub, misalnya `qurban-7rb-dashboard` (publik, supaya Pages gratis).
2. Upload `index.html` dan `.nojekyll` ke repo itu.
3. Buka repo → Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
4. Tunggu 1–2 menit, dashboard live di `https://<username>.github.io/qurban-7rb-dashboard/`.

Catatan: GitHub Pages itu publik. Nama peserta dan jumlah setoran akan bisa dilihat siapa pun yang punya link dashboard.
