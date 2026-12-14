OPERATOR OBSERVATION HARVESTER PWA - SETUP

ISI PACKAGE
- index.html: aplikasi dan formula checklist yang dipertahankan, plus grafik, antrean offline, sinkronisasi.
- manifest.json, service-worker.js, icon.svg: aset PWA install/offline cache.
- Code.gs: penerima data Google Apps Script untuk Google Spreadsheet.

PWA / OFFLINE
1. Upload seluruh file ke satu folder GitHub repository (jangan hanya index.html).
2. Aktifkan GitHub Pages (Settings > Pages > deploy dari branch/folder yang dipilih).
3. Buka URL HTTPS di Chrome/Edge/Android, tunggu halaman pertama selesai dimuat online.
4. Pilih Install app / Add to Home Screen. Setelah cache pertama, aplikasi dan draft dapat dipakai offline.
Catatan: Service Worker tidak berjalan saat membuka HTML langsung dengan file://. Harus lewat HTTPS atau localhost.

GOOGLE SHEETS
1. Buat Google Spreadsheet baru. Dari Extensions > Apps Script, masukkan isi Code.gs.
2. Save, lalu Deploy > New deployment > Web app. Execute as: Me. Who has access: pilih sesuai kebijakan perusahaan (Anyone untuk endpoint publik; organisasi jika memungkinkan).
3. Copy URL Web App yang berakhiran /exec.
4. Di index.html cari GOOGLE_SHEETS_WEB_APP_URL dan ganti nilai PASTE_APPS_SCRIPT_WEB_APP_URL_HERE dengan URL tadi.
5. Upload ulang index.html ke GitHub Pages dan refresh PWA.
6. Isi observasi lalu klik Kirim ke Spreadsheet. Saat offline, data disimpan dalam antrean lokal. Saat online, klik Kirim Data Tertunda.

DATA UNTUK LOOKER STUDIO
Sheet "Operator Observation Data" dibuat otomatis dengan satu baris per checklist item, dan kolom identitas + Pass 1-7 + COUNT + RESULT + Suggest Improvement + Catatan Operator + SUBMISSION ID + SUBMITTED AT. Hubungkan Looker Studio ke Google Sheets dan pilih sheet tersebut.

PERHATIAN
- Jangan publikasikan URL Apps Script jika data operator bersifat rahasia. Atur akses sesuai kebijakan UT/customer/site.
- Data offline tersimpan di browser perangkat itu (localStorage); jangan hapus data situs/cache sebelum sinkronisasi.
- Formula RESULT tetap seperti versi saat ini: jumlah Pass bernilai 1 <=2 = HIGH IMPROVEMENT; 3-5 = MEDIUM IMPROVEMENT; 6-7 = MAINTENANCE CONDITION.
