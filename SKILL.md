---
name: gemini-kartun-pack
description: Paket skill Kartun untuk Gemini. Saat dipanggil, tampilkan pilihan unit di bawah ini, lalu muat hanya folder unit yang dipilih pengguna.
---

# Pilih unit Kartun

- voggle-neon — folder `voggle-neon/`
- voggle-with-shane — folder `voggle-with-shane/`
- voggle-short-claude — folder `voggle-short-claude/`
- what-if-cartoon — folder `what-if-cartoon/`
- wojak-character — folder `wojak-character/`
- rick-sheet — folder `rick-sheet/`
- ricksclips-style — folder `ricksclips-style/`
- billions-paper — folder `billions-paper/`

Aturan: tampilkan pilihan di atas, tunggu pilihan pengguna, lalu baca hanya folder unit terpilih. File biner asli tersedia sebagai release assets repo ini; data peta besar ada di ZIP asli release.
## Mode Ringan Neon

- Satu tugas = satu unit skill aktif. Baca hanya folder unit yang dipilih pengguna.
- Baca SKILL.md unit terpilih dulu; buka references hanya saat langkah itu membutuhkannya.
- Jangan baca repo gabungan, release, ZIP besar, frame contoh, atau file data peta kecuali tugas ini memang render peta.
- GeoJSON/JSON peta besar jangan dimuat untuk tugas non-peta. File biner tetap di release; jangan ekstrak semua ZIP.
- Laporan singkat: unit aktif, file yang dibaca, hasil, blocker. Kalau konteks mulai penuh, berhenti dan ringkas state sebelum lanjut.

## Jawaban Cepat

- Pertanyaan ringan dijawab langsung dari picker/README/SKILL.md yang sudah terlihat. Jangan membuka atau membandingkan semua folder/file hanya untuk menjawab pertanyaan sederhana.
- Buka file tambahan hanya bila jawaban memang tidak bisa dipastikan dari konteks yang sudah ada, dan sebutkan file spesifik yang dibuka.
- Targetnya jawaban pertama cepat; jangan membuat pengguna menunggu lama untuk satu jawaban sederhana.
## Aturan Voggle

- Caption Voggle memakai Montserrat ExtraBold. Untuk Voggle, satu kata per caption boleh dipakai.
- Watermark “GERONIMOLOGI” dipasang di bagian atas bila diperintahkan: Bebas Neue, sekitar 30px pada frame 1080×1920, tengah horizontal, di tengah zona atas 15%.
- Kontras watermark adaptif: background terang memakai abu gelap opacity 20%; background gelap memakai abu terang opacity 30–35%. Watermark terlihat saat dizoom, tetapi tidak mengganggu visual.

