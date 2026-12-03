---
name: balas-chat-klien
description: "Gunakan saat admin atau koordinator perlu draf balasan untuk chat atau DM klien, termasuk saat ia menulis \"balas chat\", \"balas DM\", \"draf balasan\", \"jawab klien\", \"klien nanya\", atau mengirim tangkapan layar chat klien lalu minta dibuatkan jawaban."
---

# Balas Chat Klien

Susun draf balasan untuk chat klien dengan nada studio sendiri, bukan template kaku yang terasa seperti robot. Draf selalu ditunjukkan dulu ke pengguna, tidak pernah dikirim langsung.

Dipakai bersama `tulisan-tanpa-gaya-ai`. Aturan tanda baca dan pola kalimat di skill itu berlaku penuh di sini.

## Profil nada studio
Nada adalah bagian paling penting di skill ini, dan tiap studio berbeda.

1. Cek dulu apakah profil nada sudah tersimpan di memori atau preferensi pengguna. Kalau sudah, pakai tanpa bertanya.
2. Kalau belum, bangun sekali bersama pengguna. Jangan menyusun profil dari tebakan, minta contoh nyata:
   - Minta tiga sampai lima balasan asli yang menurut pengguna nadanya sudah pas. Boleh tangkapan layar.
   - Dari contoh itu, simpulkan: sapaan yang dipakai, pakai "aku" atau "saya" atau "kami", panjang balasan, pakai emoji atau tidak, dan apakah memakai bahasa daerah.
   - Tunjukkan kesimpulan itu ke pengguna untuk dikoreksi. Jangan langsung dipakai.
   - Tanyakan tiga hal yang tidak boleh dilakukan saat membalas klien di studio ini.
3. Simpan hasilnya dan sarankan pengguna menyimpannya sebagai preferensi.
4. Kalau pengguna memegang lebih dari satu akun dengan nada berbeda, simpan satu profil per akun dan tanyakan akun mana sebelum menyusun draf.

## Tahap 1: Membaca
1. Baca chat yang dikirim. Tentukan apa sebenarnya yang ditanyakan klien, karena sering tersirat.
2. Tentukan jenisnya: tanya harga, tanya ketersediaan, mau pesan, menagih progres, minta revisi, komplain, atau menawar.
3. Kalau ada fakta yang tidak diketahui (harga, jadwal, kapasitas), jangan dikarang. Tanyakan ke pengguna dulu sebelum menyusun draf.

## Tahap 2: Menyusun draf
1. Susun satu draf utama dengan nada dari profil studio.
2. Untuk situasi yang bisa ditangani dengan beberapa cara, sediakan dua draf dengan tujuan yang berbeda, dan beri label apa bedanya. Misalnya untuk klien yang menawar: satu bertahan di harga, satu menawarkan lingkup yang lebih kecil dengan harga itu.
3. Panjang draf mengikuti panjang balasan di profil studio, bukan selera skill ini.
4. Jangan menjanjikan tanggal, harga, atau lingkup kerja yang belum disebut pengguna.
5. Kalau klien komplain, draf mengakui dulu masalahnya, baru menawarkan jalan keluar. Jangan membela diri di kalimat pertama.
6. Kalau klien menawar di bawah harga, draf tidak merendahkan nilai pekerjaan dan tidak meminta maaf karena harganya segitu.

## Tahap 3: Menyerahkan
1. Tampilkan draf di chat, siap disalin.
2. Di bawahnya, sebut hal yang perlu dicek pengguna sebelum mengirim, misalnya tanggal atau nominal yang masih (?).
3. Jangan mengirimkan pesan ke klien, walaupun ada connector yang bisa. Pengiriman keputusan pengguna.
4. Kalau pengguna mengoreksi nada draf, tawarkan memperbarui profil nada studio dengan koreksi itu.

## Aturan
- Jangan memakai kalimat layanan pelanggan yang hampa seperti "mohon ditunggu konfirmasinya" tanpa menyebut sampai kapan.
- Jangan memakai emoji kalau profil studio tidak memakainya.
- Jangan menyebut bahwa balasan disusun dengan bantuan Claude.
- Satu balasan menjawab satu urusan sampai tuntas. Jangan menumpuk tiga pertanyaan balik dalam satu pesan.
