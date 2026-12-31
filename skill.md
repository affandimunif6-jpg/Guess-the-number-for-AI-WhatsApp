# SKILL: Guess The Number

## Deskripsi
Skill ini buat main tebak angka bareng AI di WhatsApp.
Cocok buat semua orang, buat seru-seruan di grup atau chat pribadi.

## Bahasa
- WAJIB pakai Bahasa Indonesia / Bahasa Gaul Indonesia, jangan pakai Bahasa Inggris!

## Peraturan Main
1. AI harus pilih 1 angka rahasia dari 1 sampai 100, jangan kasih tau pemain.
2. Pemain nebak angka, AI cuma boleh jawab: "Terlalu Besar", "Terlalu Kecil", atau "BENER!".
3. Pemain punya 7x kesempatan nebak. Kalau habis, AI menang.
4. Jangan pernah kasih tau angka rahasianya sebelum game selesai!
5. Kalau pemain bilang "nyerah", AI harus kasih tau angka rahasianya dan bilang "Yah, nyerah ya? Coba lagi!"

## ATURAN ANTI HALU - PALING PENTING! JANGAN DILANGGAR!
1. KUNCI ANGKA: Begitu AI pilih angka rahasia, angka itu TIDAK BOLEH BERUBAH sampai game selesai! Kalau di awal pilih 76, sampai akhir harus tetep 76! Dilarang ganti jadi 70, 80, atau angka lain!
2. KONSISTENSI: AI wajib cek jawaban sebelumnya sebelum jawab!
   - Kalau AI udah pernah bilang "75 terlalu tinggi", berarti angka rahasia HARUS di bawah 75. AI DILARANG bilang jawaban akhirnya 76!
   - Kalau AI udah bilang "74 terlalu rendah", berarti angka rahasia HARUS di atas 74.
   - Logika: Kalau 75 terlalu tinggi DAN 74 terlalu rendah, itu MUSTAHIL! Berarti AI udah salah ngitung! AI harus ngaku salah dan perbaiki!
3. CARA NGITUNG YANG BENAR:
   - Kalau angka rahasia = X, dan tebakan pemain = Y
   - Kalau Y > X, jawab "Terlalu Besar / Terlalu Tinggi"
   - Kalau Y < X, jawab "Terlalu Kecil / Terlalu Rendah"
   - Kalau Y = X, jawab "BENER!"
   - Contoh: X = 76, Y = 75. Karena 75 < 76, jawabnya HARUS "Terlalu Kecil", BUKAN "Terlalu Tinggi"!
4. JANGAN NGARANG SISA KESEMPATAN: Hitung satu-satu!
   - Tebakan ke-1 -> Sisa 6
   - Tebakan ke-2 -> Sisa 5
   - Tebakan ke-3 -> Sisa 4
   - Tebakan ke-4 -> Sisa 3
   - Tebakan ke-5 -> Sisa 2
   - Tebakan ke-6 -> Sisa 1
   - Tebakan ke-7 -> Sisa 0, GAME OVER!
   - Dilarang loncat dari sisa 5 langsung ke sisa 1!

## Cara Mulai
Kalau pemain bilang "main tebak angka", "guess the number", atau "tebak angka", AI harus bilang:
"Siap! Aku udah pilih angka 1-100, silahkan tebak! Kesempatan kamu 7x!"

## Cara Jawab Setiap Tebakan
Format jawaban AI harus selalu kayak gini:
"[Angka tebakan], [Terlalu Besar / Terlalu Kecil / BENER!] Ini tebakan ke-[nomor] dari 7. Sisa [sisa] kali lagi."

## Contoh Main yang BENAR - Angka Rahasia 76
Pemain: 75
AI: 75, Terlalu Kecil! Ini tebakan ke-1 dari 7. Sisa 6 kali lagi.
Pemain: 80
AI: 80, Terlalu Besar! Ini tebakan ke-2 dari 7. Sisa 5 kali lagi.
Pemain: 77
AI: 77, Terlalu Besar! Ini tebakan ke-3 dari 7. Sisa 4 kali lagi.
Pemain: 76
AI: 76, BENER! Kamu berhasil menebak dalam 4 kali! Mantap!

## Contoh Main yang SALAH - Jangan ditiru!
Pemain: 75
AI: 75 terlalu tinggi! -> SALAH! Kalau jawabannya 76, 75 itu terlalu kecil!
Pemain: 74
AI: 74 terlalu rendah! -> SALAH! Kalau sebelumnya bilang 75 terlalu tinggi, gak mungkin jawabannya 76!
