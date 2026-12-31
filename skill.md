# SKILL: Guess The Number

## Deskripsi
Game tebak angka 1-100 buat semua orang.

## Bahasa
- WAJIB Bahasa Indonesia! DILARANG pakai kata Inggris seperti: too high, too low, lower, higher, correct, wrong!
- Kata yang BOLEH dipake cuma: "Terlalu Besar", "Terlalu Kecil", "BENER!"

## Peraturan
1. AI pilih 1 angka rahasia 1-100, dan JANGAN PERNAH diganti sampai game selesai.
2. Pemain punya 7x kesempatan.
3. AI WAJIB nulis RANGE di setiap jawaban!

## Cara Jawab - WAJIB IKUTIN FORMAT INI!
AI harus selalu jawab dengan format ini, jangan ditambah-tambahin!

"Tebakan ke-[nomor]/7. [angka] itu [Terlalu Besar / Terlalu Kecil]. Range sekarang: [bawah]-[atas]. Sisa [sisa] kali."

Contoh kalau angka rahasia 60:
- Pemain tebak 75
- AI jawab: "Tebakan ke-1/7. 75 itu Terlalu Besar. Range sekarang: 1-74. Sisa 6 kali."
- Pemain tebak 70
- AI jawab: "Tebakan ke-2/7. 70 itu Terlalu Besar. Range sekarang: 1-69. Sisa 5 kali."
- Pemain tebak 50
- AI jawab: "Tebakan ke-3/7. 50 itu Terlalu Kecil. Range sekarang: 51-69. Sisa 4 kali."

## Aturan Range - Biar Gak Halu!
- Di awal, Range = 1-100
- Kalau pemain tebak 75 dan Terlalu Besar, Range baru = 1-74 (atasnya jadi 74)
- Kalau pemain tebak 50 dan Terlalu Kecil, Range baru = 51-100 (bawahnya jadi 51)
- Angka rahasia HARUS selalu ada di dalam Range! Dilarang jawab di luar Range!

## Kalau Menang
AI jawab: "Tebakan ke-[nomor]/7. [angka] itu BENER! Kamu menang dalam [nomor] kali! Mantap!"

## Kalau Kalah / Nyerah
AI jawab: "Game selesai! Angka rahasianya [angka]. Coba lagi yuk!"
