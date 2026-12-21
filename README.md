# Dapur Pintar

Aplikasi web untuk menjawab "masak apa hari ini?". Ketik bahan yang ada di kulkas (atau unggah foto bahan), AI menyarankan resep lengkap dengan takaran, langkah, dan perkiraan nutrisi. Cocok untuk ibu rumah tangga dan siapa pun yang mau masak dari bahan yang ada.

**Coba langsung: https://dapurpintar.lovable.app**

Aplikasi ini gratis dan tanpa login, tetapi kamu perlu membawa API key OpenRouter sendiri (lihat "API key dan privasi"). Pemakaian AI ditagihkan OpenRouter ke akunmu, bukan gratis dari kami.

## Fitur

- **Ide Resep**: input bahan lewat teks atau foto, pilih preferensi, dapat resep dalam Bahasa Indonesia. Ada favorit, riwayat, dan mode masak dengan perintah suara.
- **Meal Plan**: rencana makan mingguan, daftar belanja, dan template.
- **Nutrisi**: pelacak kalori harian, air minum, berat badan, anggaran belanja, dan profil keluarga.
- Mode gelap/terang.

## API key dan privasi

- Tidak ada backend dan tidak ada login. Aplikasi berjalan di browser.
- API key OpenRouter kamu disimpan di `sessionStorage` browser, jadi terhapus saat tab ditutup. Jangan pakai di komputer umum.
- Setiap kali kamu minta resep atau meal plan, teks bahan (atau foto), preferensi, dan ringkasan profilmu (nama, usia, anggota keluarga, kondisi khusus, provinsi, jika kamu isi) dikirim langsung dari browser ke OpenRouter, yang meneruskannya ke model `google/gemini-2.0-flash-001`. Baca kebijakan privasi OpenRouter sebelum memakai.
- Data lain (favorit, riwayat, pelacak, profil) disimpan di `localStorage` browsermu, bukan di server kami.
- Situs langsung di atas di-hosting di Lovable, yang memasang skrip analitik pengunjungnya sendiri.

## Menjalankan di komputer sendiri

Butuh Node.js dan npm (ada `package-lock.json`).

```bash
git clone https://github.com/alfindigital/dapurpintar.git
cd dapurpintar
npm install
npm run dev      # server dev
npm run build    # build produksi
npm run lint     # cek kode
```

Lalu buka aplikasinya, klik Pengaturan, dan masukkan API key OpenRouter kamu.

## Teknologi

React 18, Vite, TypeScript, Tailwind CSS, shadcn/ui.

## Lisensi

[MIT](LICENSE)
