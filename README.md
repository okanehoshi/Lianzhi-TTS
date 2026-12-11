# Lianzhi-TTS

Notebook Google Colab untuk melatih model suara pribadi dengan RVC dan mengubah audio menjadi MP3.

## Status dan batasan
Repository ini menyediakan alur kerja dan notebook. Pelatihan model suara belum dapat dilakukan otomatis sampai pemilik menjalankan notebook di runtime Google Colab dan menyediakan rekaman suara miliknya. GitHub Actions tidak menyediakan GPU Colab, dan koneksi Google Drive tidak dengan sendirinya memberi sesi Colab jarak jauh kepada notebook ini.

## Cara menggunakan
1. Buka notebook **Lianzhi_TTS_RVC_Colab.ipynb** di Google Colab.
2. Jalankan sel secara berurutan dan izinkan akses Google Drive saat diminta.
3. Siapkan rekaman suara milik sendiri, idealnya 5 menit atau kurang, satu pembicara, tanpa musik atau kebisingan berat. Format WAV disarankan.
4. Pada antarmuka RVC yang dibuka notebook, unggah audio, lakukan preprocessing dan feature extraction, lalu latih model.
5. Setelah model selesai, gunakan tab inferensi untuk mengubah audio sumber. Simpan hasil sebagai WAV, lalu konversi ke MP3 melalui sel konversi notebook.

## Catatan
- Gunakan hanya suara yang kamu miliki atau yang penggunaannya sudah mendapat izin.
- Runtime gratis Colab dapat terputus atau membatasi GPU; simpan checkpoint ke Google Drive.
- Waktu pelatihan dan kualitas hasil bergantung pada GPU, durasi/kualitas rekaman, dan pengaturan training.
- Notebook tidak mengandung model suara terlatih maupun rekaman pribadi.
