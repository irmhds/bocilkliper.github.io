# Tutorial Mengisi Formulir Aplikasi Bocil Kliper di TikTok Developers

Aplikasi: **Bocil Kliper** (Autoclip)
Situs: https://irmhds.github.io/bocilkliper.github.io/
Status saat tutorial ini dibuat: Draft, URL sudah Verified, GitHub Pages sudah live.

## 1. Buka aplikasinya

1. Buka https://developers.tiktok.com/ dan masuk dengan akun irmhds@gmail.com.
2. Buka organisasi **Irmhds**, lalu buka aplikasi **Bocil Kliper**.
3. Kamu akan melihat formulir aplikasi (App details).

## 2. Hapus Client secret B (penting, lakukan dulu)

Di bagian **Credentials**, saat ini ada dua secret: **A** (yang asli) dan **B** (tidak sengaja terbuat).

1. Cari **Client secret B**.
2. Klik **Disable**, lalu klik **Delete**.
3. Pastikan yang tersisa hanya **Client secret A**.
4. Jangan hapus secret A, dan jangan bagikan isi secret apa pun ke siapa pun.

## 3. Upload App icon

1. Di kolom **App icon**, klik **Upload**.
2. Pilih file `bocil-kliper-icon-1024.png` (logo Bocil Kliper, 1024×1024 px).
3. Tunggu sampai ikonnya tampil di formulir.

Syarat TikTok: 1024×1024 px, maks 5 MB, JPG/PNG.

## 4. Isi App details

Isi persis seperti di bawah ini:

**Category**
> Tools

**Description**
> Autoclip turns your videos into short vertical clips with captions and hashtags, ready to post to TikTok.

**Terms of Service URL**
> https://irmhds.github.io/bocilkliper.github.io/terms.html

**Privacy Policy URL**
> https://irmhds.github.io/bocilkliper.github.io/privacy.html

**Platforms**
> Centang **Web** saja.

**Web/Desktop URL** (kalau ada kolomnya)
> https://irmhds.github.io/bocilkliper.github.io/

## 5. Isi Redirect URI

Di bagian Login Kit / Redirect URI, isi:
> https://irmhds.github.io/bocilkliper.github.io/

Kolom ini sebelumnya kosong dan menyebabkan error "This form has 1 error".

## 6. App review — penjelasan produk

Di kolom penjelasan App review (0/1000 karakter), isi:
> Autoclip is a personal automation tool. The operator signs in with TikTok via Login Kit (OAuth) to authorize only their own TikTok account. They provide a video, Autoclip cuts it into short vertical clips, adds captions and hashtags, then publishes the clips to their authorized TikTok account via the Content Posting API. No other accounts are accessed, and access can be revoked anytime from TikTok settings. The demo video shows this end-to-end flow: login, upload a video, create a clip, and publish it.

Video demo sudah diunggah sebelumnya. Kalau diminta upload ulang, rekam alur lengkapnya: login → upload video → jadi klip → ter-posting ke TikTok.

## 7. Simpan dan periksa

1. Klik **Save**.
2. Periksa bagian atas formulir: pastikan sudah tidak ada tulisan "This form has 1 error".
3. Periksa **URL properties**: `https://irmhds.github.io/bocilkliper.github.io/` harus ada di **Verified properties**, bukan di Unverified.
4. Aplikasi masih berstatus **Draft** — itu normal sebelum submit.

## 8. Submit for review (langkah terakhir, hanya kalau semua sudah benar)

1. Kalau semua kolom terisi dan tidak ada error, klik **Submit for review**.
2. Tunggu hasil review dari TikTok. Jangan ubah Client Key/Secret selama review berjalan.

## Kalau ada yang gagal

- **Verify gagal**: pastikan GitHub Pages masih live dengan membuka https://irmhds.github.io/bocilkliper.github.io/tiktokxoNK10hfHWqSLIPXOzULEkUdGjdpFAtU.txt di browser — isinya harus `tiktok-developers-site-verification=xoNK10hfHWqSLIPXOzULEkUdGjdpFAtU`.
- **Login ditolak**: pastikan memakai password TikTok Developers yang benar untuk irmhds@gmail.com, bukan password GitHub.
- **Tombol Verify tidak bisa diklik**: dialognya kadang lebih lebar dari layar di HP — coba geser/scroll dialognya, atau buka dari laptop.
