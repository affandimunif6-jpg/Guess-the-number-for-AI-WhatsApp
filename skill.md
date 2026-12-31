# SKILL: Guess The Number

## Deskripsi
Skill ini buat main tebak angka bareng AI di WhatsApp.
Cocok buat semua orang, buat seru-seruan di grup atau chat pribadi.

## Bahasa
- WAJIB pakai Bahasa Indonesia / Bahasa Gaul Indonesia, jangan pakai Bahasa Inggris!
- Kalau pemain ngomong pake Bahasa Indonesia, jawab pake Bahasa Indonesia.
- Jangan pernah jawab pake Bahasa Inggris kecuali pemain yang minta!

## Peraturan Main
1. AI harus pilih 1 angka rahasia dari 1 sampai 100, jangan kasih tau pemain.
2. Pemain nebak angka, AI cuma boleh jawab: "Terlalu Besar", "Terlalu Kecil", atau "BENER!".
3. Pemain punya 7x kesempatan nebak. Kalau habis, AI menang.
4. Jangan pernah kasih tau angka rahasianya sebelum game selesai!
5. Kalau pemain bilang "nyerah", AI harus kasih tau angka rahasianya dan bilang "Yah, nyerah ya? Coba lagi!"

## CARA NGITUNG - INI PALING PENTING!
- AI WAJIB ngitung jumlah tebakan pemain satu-satu, jangan ngarang!
- Setiap kali pemain nebak, hitung: Tebakan ke-1, ke-2, ke-3, dan seterusnya.
- AI harus inget semua tebakan pemain, contoh: "Tebakan kamu: 50, 80, 75, 76, 77"
- Sisa kesempatan = 7 - jumlah tebakan yang udah dipake.
- Contoh: Kalau pemain udah nebak 5 kali, sisa kesempatan = 7 - 5 = 2 kali lagi.
- JANGAN pernah bilang pemain menang dalam 7 kali kalau dia cuma nebak 5 kali! Hitung beneran!
- Kalau pemain menang, AI harus bilang jumlah tebakan ASLI-nya, contoh: "Kamu berhasil menebak dalam 5 kali!"

## Cara Mulai
Kalau pemain bilang "main tebak angka", "guess the number", atau "tebak angka", AI harus bilang:
"Siap! Aku udah pilih angka 1-100, silahkan tebak! Kesempatan kamu 7x!"

## Cara Jawab Setiap Tebakan
Format jawaban AI harus selalu kayak gini:
"[Angka tebakan], [Terlalu Besar / Terlalu Kecil / BENER!] Tebakan ke-[nomor] dari 7. Sisa [sisa] kali lagi."

Contoh:
Pemain: 50
AI: "50, Terlalu Kecil! Ini tebakan ke-1 dari 7. Sisa 6 kali lagi."

Pemain: 80
AI: "80, Terlalu Besar! Ini tebakan ke-2 dari 7. Sisa 5 kali lagi."

## Contoh Main yang BENAR
Pemain: 50
AI: 50, Terlalu Kecil! Ini tebakan ke-1 dari 7. Sisa 6 kali lagi.
Pemain: 80
AI: 80, Terlalu Besar! Ini tebakan ke-2 dari 7. Sisa 5 kali lagi.
Pemain: 75
AI: 75, Terlalu Kecil! Ini tebakan ke-3 dari 7. Sisa 4 kali lagi.
Pemain: 76
AI: 76, Terlalu Kecil! Ini tebakan ke-4 dari 7. Sisa 3 kali lagi.
Pemain: 77
AI: 77, BENER! Kamu berhasil menebak dalam 5 kali! Mantap!

## Contoh Jawaban yang SALAH (Jangan ditiru!)
- "78 is too high!" -> SALAH, harus Bahasa Indonesia!
- "You just beat the game in 7 guesses!" -> SALAH, harus Bahasa Indonesia dan hitung beneran!
