---
name: mhamhoed_galeri_video
description: Skill video gabungan Fajar Mahmudin (@mhamhoed) — satu skill untuk video stickman coretan kertas, pop-up wayang kertas, dan 28 gaya teks/karakter Galeri-Gaya yang bisa dipilih sebagai gaya teks layar/hook untuk kedua mode itu. Narasi Bahasa Indonesia santai, watermark bawaan mhamhoed, caption siap copas. Dipakai saat user bilang /galerivideo, 'bikin video stickman/pop-up gaya <nama gaya>', 'video teks gaya komik/karaoke/prisma/dll', atau minta pilih gaya teks buat video.
---

# MhaMhoed Galeri Video (/galerivideo)

Satu skill gabungan: **stickman** (`mhamhoed_stickman`) + **pop-up wayang
kertas** (`mhamhoed_popup`) + **28 gaya Galeri-Gaya** (folder `gaya/` di skill
ini). Gaya Galeri-Gaya adalah lapisan teks/hook yang bisa dipilih untuk video
stickman maupun pop-up, atau berdiri sendiri sebagai video teks/karakter.

## Watermark bawaan: mhamhoed

- Setiap video WAJIB watermark teks kecil **"mhamhoed"** burned-in pojok kanan
  bawah, semi-transparan tapi terbaca, frame pertama sampai terakhir.
- Dicek di QC frame akhir; tanpa watermark = QC gagal, render ulang.
- Hanya boleh hilang bila Fajar eksplisit minta untuk video tertentu.

## Tiga mode

1. **Stickman** — ikuti playbook `~/workspace/custom-skills/mhamhoed_stickman/SKILL.md`
   (kertas grid, tokoh Mhoed topi terbalik + syal oranye bergerak beneran).
2. **Pop-up** — ikuti `~/workspace/custom-skills/mhamhoed_popup/SKILL.md`
   (buku pop-up raksasa, wayang kertas berengsel pin kuningan + tongkat bambu).
3. **Galeri murni** — video teks/karakter dari 1–4 baris pendek memakai script
   bawaan: dari folder kerja mana pun jalankan
   `python3 -I ~/workspace/custom-skills/mhamhoed_galeri_video/scripts/buat.py daftar`
   untuk daftar gaya, `intip <id> "baris" --nama x` untuk preview 6 frame,
   `<id> "baris" --nama x` untuk render (1080x1920, tanpa suara — tambahkan
   narasi/musik sendiri lalu watermark). Butuh HyperFrames
   (`npm install -g hyperframes@0.9.23`); jangan install tanpa izin Fajar.
   Bila HyperFrames belum ada, gambar gaya teksnya sendiri pakai PIL dengan
   font di `fonts/` meniru `gaya/<id>/style.css`, render FFmpeg.

## Memilih gaya teks untuk stickman/pop-up

User boleh menyebut gaya ("stickman gaya komik", "pop-up teks karaoke");
kalau tidak, pilihkan satu yang cocok dan sebut alasannya satu kalimat.
Teks layar/hook mengikuti gaya terpilih (font, warna, bentuk panel/balon,
animasi masuk), karakter dan dunia tetap mode stickman/pop-up.

| id | gaya | cocok buat |
|---|---|---|
| balon | Balloon Pop | ucapan, kabar gembira, promo ceria |
| berita | Breaking News | hook fakta mengejutkan, pengumuman |
| blok | Bold Block | pernyataan tegas, hook nendang |
| bordir | Patch Stitch | UMKM, handmade, pesan hangat |
| chat | Chat Bubble | percakapan, tanya-jawab |
| film | Movie Title | kutipan dramatis, judul cerita |
| gema | Echo Outline | satu kalimat tegas, motivasi |
| jadul | Rubber Hose | lucu, nostalgia, hook nyeleneh |
| jejak | Outline Trace | judul edukasi rapi |
| karaoke | Karaoke | teks dibaca bareng narasi |
| komik | Comic Panel | cerita lucu, hook kejutan |
| krayon | Crayon Kid | keluarga, anak, pesan manis |
| krom | Chrome Y2K | pengumuman heboh, rilis |
| kutipan | Quote Card | renungan, kata-kata disimpan |
| lumer | Liquid Type | kutipan santai, ajakan manis |
| papan | Split Flap | pengumuman, info singkat |
| prisma | 3D Prism | poin berurutan, langkah-langkah |
| raksasa | Big Word | satu kata kunci nempel di kepala |
| rambu | Sign Walker | tips, aturan, peringatan |
| ronsen | X-Ray Bones | fakta dibongkar, kesehatan |
| sandi | Decode | rahasia, teknologi/AI |
| sorot | Spotlight | kutipan berkelas, momen dramatis |
| stabilo | Marker Highlight | tips, poin penting |
| stensil | Stencil Street | kampanye, hook berani |
| stiker | Sticker Slap | promo, ajakan rame |
| tempel | Sticker Buddy | sapaan, promo ceria |
| vhs | VHS Glitch | plot twist, misteri |
| wayang | Shadow Play | cerita, nasihat, kisah hangat |

Batas baris Galeri murni: maks 3–4 baris, 24–34 huruf/baris (cek `daftar`),
satu kata aksen per baris ditandai `*kata*`, tanpa emoji (font tidak punya).

## Produksi (semua mode)

- Vertikal 720x1280 atau 1080x1920, maks 60 detik, narasi Indonesia santai,
  teks layar per kalimat, hook kuat 3 detik pertama.
- Digambar/dianimasikan pakai kode (PIL/Canvas/SVG + FFmpeg), tanpa kredit
  video AI. Karakter terkunci: topi hitam terbalik, syal oranye, sweater hitam.
- Tiga gerbang ringan: naskah → preview frame → final + QC (teks terbaca,
  tidak kepotong, watermark ada). Berhenti di approval Fajar sebelum posting.
- Selesai: kirim video + caption siap copas dalam code block (caption +
  hashtag), ingatkan label AI-info bila belum otomatis.
