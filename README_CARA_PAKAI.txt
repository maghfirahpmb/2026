PANDUAN UPDATE - PORTAL UJIAN PMB STIPI MAGHFIRAH 2026
Versi: Pilihan Bebas 3 Mata Ujian + Reset per Mata Pelajaran
Tanggal pembaruan: 23 Juli 2026

PERUBAHAN UTAMA
1. Sistem Paket 1 dan Paket 2 dihapus dari tampilan peserta.
2. Peserta dapat memilih langsung mata ujian berikut:
   - Bahasa Inggris
   - Bahasa Arab
   - Matematika
3. Peserta boleh mengerjakan satu, dua, atau seluruh mata ujian.
4. Urutan pengerjaan bebas. Peserta dapat kembali ke dashboard setelah menyelesaikan satu mata ujian.
5. Setiap mata ujian hanya dapat disubmit satu kali, kecuali panitia melakukan reset mata pelajaran.
6. Hasil Paket 1 dan Paket 2 yang sudah tersimpan tetap kompatibel. Sistem membacanya sebagai mode pilihan bebas tanpa menghapus nilai lama.
7. Reset satu mata pelajaran tidak menghapus hasil mata pelajaran lain.
8. Reset seluruh peserta menghapus seluruh progres dan membuka kembali ketiga mata ujian.
9. Tombol Submit Ujian hanya muncul ketika peserta berada pada soal terakhir.
10. Jawaban disimpan sebagai draft secara berkala di perangkat peserta.
11. Jika koneksi bermasalah saat submit, hasil masuk ke antrean lokal dan dikirim kembali saat koneksi stabil.
12. Monitoring tetap ringan: tanpa kamera, tanpa mikrofon, dan tanpa upload media.

STRUKTUR FILE YANG DIUPLOAD KE GITHUB
- index.html
- styles.css
- app.js
- config.js
- google-apps-script.gs
- database/users.js
- assets/logo-stipi-maghfirah.png
- assets/banner-kampus-pemimpin.webp
- assets/banner-pendidikan-5-tahun.webp
- assets/banner-ujian-tulis-2026.webp

CARA MEMASANG FRONTEND TERBARU
1. Ekstrak file ZIP.
2. Ganti file lama di repository GitHub dengan file dari folder ini.
3. Pastikan config.js berisi URL Web App Google Apps Script yang aktif.
4. Commit dan push perubahan ke GitHub.
5. Tunggu GitHub Pages memperbarui situs.
6. Uji melalui mode incognito agar cache versi lama tidak terbaca.

CARA MEMASANG BACKEND GOOGLE APPS SCRIPT TERBARU
1. Buka Google Sheet rekap PMB.
2. Klik Extensions > Apps Script.
3. Hapus script lama.
4. Tempel seluruh isi google-apps-script.gs versi terbaru.
5. Pastikan Script Property ADMIN_PASSWORD sesuai dengan adminPassword pada config.js.
6. Klik Deploy > Manage deployments.
7. Pilih deployment aktif > Edit.
8. Pilih New version > Deploy.
9. URL Web App dapat tetap sama.

PENTING UNTUK PERBAIKAN SINKRONISASI 26 JULI 2026
--------------------------------------------------
1. Mengunggah app.js ke GitHub saja tidak memperbarui backend Google Sheets.
2. Buka Apps Script yang terhubung ke spreadsheet tujuan.
3. Ganti seluruh kode dengan google-apps-script.gs dari paket ini.
4. Klik Deploy > Manage deployments > Edit.
5. Pilih New version, lalu Deploy. Jangan hanya menekan Save.
6. Execute as: Me. Who has access: Anyone.
7. Pastikan URL /exec hasil deployment sama dengan sheetsWebAppUrl di config.js.
8. Buka URL berikut di browser:
   [URL_EXEC]?action=ping
   Respons yang benar berisi: "ok":true dan "type":"ping".
9. Setelah upload GitHub selesai, lakukan hard refresh (Ctrl+F5).

Versi ini tidak lagi menghapus antrean hasil hanya karena request POST selesai.
Hasil baru dianggap tersimpan setelah dapat dibaca kembali dari Google Sheets.
Dashboard admin mengambil pembaruan otomatis setiap 15 detik.

KOMPATIBILITAS DATA LAMA
- Kolom Paket pada Google Sheets tetap dipertahankan agar struktur sheet lama tidak rusak.
- Nilai arabic_math dan english_math otomatis diterjemahkan menjadi free_choice oleh backend.
- Nilai dan detail jawaban lama tidak dihapus.
- Peserta yang sebelumnya hanya mengerjakan dua mata ujian dapat mengerjakan mata ujian ketiga setelah versi baru dipasang.

CARA RESET SATU MATA PELAJARAN
1. Login sebagai admin.
2. Masukkan nomor ujian peserta pada Kontrol Reset Peserta.
3. Pilih Bahasa Inggris, Bahasa Arab, atau Matematika.
4. Klik Reset Mata Pelajaran.
5. Minta peserta refresh halaman dan login ulang.
6. Hanya mata ujian yang dipilih yang terbuka kembali. Hasil mata ujian lain tetap aman.

CARA RESET SELURUH PESERTA
1. Login sebagai admin.
2. Masukkan nomor ujian peserta.
3. Klik Reset Seluruh Peserta.
4. Konfirmasi tindakan.
5. Minta peserta refresh halaman dan login ulang.
6. Ketiga mata ujian akan terbuka kembali.

CHECKLIST UJI COBA SEBELUM UJIAN RESMI
1. Deploy ulang Google Apps Script sebagai versi baru.
2. Upload app.js, index.html, dan file pendukung terbaru ke GitHub.
3. Login sebagai peserta uji, misalnya PMB001.
4. Pastikan tiga kartu ujian tampil sekaligus.
5. Kerjakan dan submit Bahasa Inggris.
6. Pastikan Bahasa Inggris terkunci, sedangkan Bahasa Arab dan Matematika tetap terbuka.
7. Login dari perangkat lain menggunakan nomor ujian yang sama.
8. Pastikan status Bahasa Inggris tetap selesai.
9. Reset Bahasa Inggris dari dashboard admin.
10. Login ulang sebagai PMB001 dan pastikan Bahasa Inggris terbuka kembali.
11. Pastikan hasil Bahasa Arab atau Matematika tidak terhapus.
12. Uji tombol Submit: tidak tampil pada soal 1 sampai soal sebelum terakhir dan tampil pada soal terakhir.

CATATAN KEAMANAN
Website ini tetap berupa website statis di GitHub Pages. Status pengerjaan lintas perangkat diperkuat melalui Google Apps Script dan Google Sheets. Password dan bank soal yang dikirim ke browser masih dapat dibaca oleh pengguna yang sangat memahami source code. Untuk keamanan tingkat tinggi, autentikasi dan bank soal perlu dipindahkan ke backend khusus.

WAKTU DAN URUTAN HASIL
- Seluruh waktu menggunakan zona Asia/Jakarta atau WIB.
- Hasil diurutkan berdasarkan Nomor Ujian, lalu Bahasa Inggris, Bahasa Arab, dan Matematika.
- Jika admin pernah memindahkan baris secara manual, jalankan fungsi rapikanUrutanHasilPMB() satu kali dari Apps Script.
