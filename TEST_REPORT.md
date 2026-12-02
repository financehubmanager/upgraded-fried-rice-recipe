# TEST_REPORT — The Seriously Upgraded Fried Rice Recipe (v1)

- **Bounty:** `u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e` — "The Seriously Upgraded Fried Rice Recipe" ($2, winner-take-all)
- **Entry yang diuji:** v1 di `main.py` (repo lokal `/home/hatch/workspace/makefun/upgraded-fried-rice/`)
- **Tester:** independen, dari nol (baca `main.py` + `BUILD_REPORT.md` + `README.md`, jalankan program sendiri, bandingkan dengan `RULES.txt` kit)
- **Tanggal uji:** 3 Des 2026, ~01:20 WIB (sebelum cutoff R1 06:23 WIB)
- **Verdict akhir: ADA CACAT — JANGAN SUBMIT sebelum fixer memperbaiki cacat mayor #1, #2, #3.**

---

## 1. Verifikasi independen (angka-angka)

Dilakukan dengan menjalankan `python3 main.py` 2× dan memeriksa `/output/entry.txt` sendiri:

| Pemeriksaan | Hasil | Klaim BUILD_REPORT.md | Cocok? |
|---|---|---|---|
| Run 1 sha256 | `0f9f182692e18c38b3f79a36a8d59984ebd618495c413bc741b16efac768f9c5` | sama | ✅ YA |
| Run 2 sha256 | `0f9f182692e18c38b3f79a36a8d59984ebd618495c413bc741b16efac768f9c5` | sama | ✅ YA |
| Byte-identik 2 run (`cmp`) | IDENTIK | byte-identik | ✅ YA |
| Panjang | **993 byte = 993 karakter** | 993 | ✅ YA |
| Gate 1–1000 karakter | LULUS (7 karakter tersisa) | LULUS | ✅ YA |
| UTF-8 valid | YA | YA | ✅ YA |
| ASCII murni | YA (semua byte < 128) | YA | ✅ YA |
| Bukan whitespace saja | YA (993 karakter non-whitespace) | YA | ✅ YA |
| Baris | 9 baris (8 newline, **tanpa trailing newline**, diakhiri `.`) | 9 baris | ✅ YA |
| Mode file output | `0644` | 0644 | ✅ YA |
| Dependensi main.py | stdlib saja (`os`), tanpa network/clock/random/env | sama | ✅ YA |
| Isi entry di `main.py` = isi `BUILD_REPORT.md` §5 | Sama persis (dibandingkan baris per baris) | — | ✅ YA |

Panjang per baris (karakter): L1 judul 94, L2 bahan 297, L3 langkah 1: 65, L4 langkah 2: 67, L5 langkah 3: 64, L6 langkah 4: 74, L7 langkah 5: 74, L8 variasi 101, L9 tips 149.

**Hitung ulang angka bahan (dari teks entry, bukan dari laporan):**
- Nasi: 400g cold day-old jasmine rice ✅
- Saus: 15 + 10 + 10 + 5 = **40 ml** cairan (light soy, oyster, Shaoxing, sesame oil) + 1/2 tsp white pepper — total **5 komponen saus**, 4 di antaranya ber-ml. Klaim laporan "saus 4 komponen ber-ml" benar untuk komponen ml-nya; total komponen saus adalah 5.
- Protein: 150g prawns + 2 eggs ✅
- Sayur: 100g sweetcorn + 80g peas ✅
- Aromatik: 4 garlic cloves, 15g ginger, 3 spring onions, 1 red chilli, 2 salted egg yolks ✅
- Minyak masak langkah 1: 15ml (jenis tidak disebut) — lihat cacat #2.
- Total waktu masak eksplisit: 30 + 30 + 90 dtk + 2 mnt + 1 mnt = **6 menit** (+ waktu langkah 5 yang tidak diberi waktu — lihat cacat #3).

**Kesimpulan verifikasi teknis:** semua klaim numerik BUILD_REPORT.md (993 karakter, sha256, determinisme, ASCII, 9 baris, chmod) **terverifikasi benar**. Yang TIDAK terverifikasi oleh laporan builder adalah konsistensi isi resep (bahan vs langkah) — di situlah cacat ditemukan (bagian 3).

---

## 2. Skor per kriteria juri (berurut, dari RULES.txt)

Kriteria dibaca langsung dari RULES.txt baris 20–35 (brief juri "wok-seasoned food editor", kriteria 1–5 berurut, kriteria pertama yang berbeda yang memutuskan). Skala 1–5 per kriteria. Skor builder di BUILD_REPORT.md (25/25, semua 5) **tidak dipertahankan** — skor independen di bawah ini.

### k1 — Resep fried rice LENGKAP dari semangkuk nasi putih polos: **5/5**
Entry ini jelas dan tidak ambigu adalah satu resep fried rice lengkap: judul resep, 5 kelompok bahan (nasi, saus, protein, sayur, aromatik), 5 langkah berurutan, dari nasi putih masak polos ("400g cold day-old jasmine rice"). Tidak ada teks meta ke juri, tidak ada narasi non-resep. Risiko k1 (dibaca bukan resep fried rice) praktis nol. Cacat telur/jeruk/minyak adalah cacat internal resep, bukan kegagalan k1 — hukumannya jatuh di k4/k2.

### k2 — Rasa di halaman (saus + protein + sayur + telur + aromatik = gurih seimbang, tidak datar/keruh): **4/5**
Yang kuat: saus 4 cairan + white pepper, udang 150g, kuning telur asin, aromatik lengkap (bawang putih, jahe, daun bawang, cabai), penutup jeruk nipis — profil gurih-asam yang terbaca seimbang dan layak dimasak. Yang mengurangi: (a) telur — salah satu dari lima pilar rasa yang disebut brief — dimasak di langkah 1 lalu **tidak pernah kembali ke hidangan** (cacat #1), jadi pilar "egg" hilang dari hasil akhir; (b) peas + corn dilipat di akhir tanpa waktu/panas (cacat #3), sehingga terbaca mentah/dingin dan melemahkan kesan "worth cooking". Bukan datar/keruh, tapi profil rasanya tidak sepenuhnya terealisasi di halaman.

### k3 — Inventivitas upgrade (ide nyata, BUKAN formula kecap-dan-telur): **4/5**
Yang kuat: teknik kerak wajan ("press flat, leave 2 min untouched till it crackles") adalah ide teknik nyata, dan kuning telur asin yang diremuk adalah twist rasa yang spesifik — kombinasi ini bukan formula kecap-telur generik. Yang mengurangi: hanya ada **satu** ide struktural (kerak) + satu twist (yolk); arsitektur rasa lainnya (soy/oyster/Shaoxing/sesame + udang + telur) tetap dekat dengan formula klasik; dan eksekusi teknik kerak itu sendiri adalah langkah yang paling kurang spesifik di resep (tanpa minyak, tanpa level panas — cacat #4), sehingga ide terkuatnya terbaca paling tipis saat dibayangkan dimasak. "Charred sweetcorn" (cacat #5) adalah kata sifat tanpa teknik, bukan ide kedua.

### k4 — Kejelasan pemula (jumlah, panas, waktu, urutan): **3/5 — kriteria terlemah**
Yang kuat: jumlah eksak untuk semua bahan yang terdaftar, waktu di langkah 1–4 (30/30/90 dtk, 2 mnt, 1 mnt), isyarat panas ("till smoking", "full heat"), urutan langkah logis. Yang mengurangi — dan ini daftar panjang untuk satu kriteria: telur tidak pernah dikembalikan (pemula yang mengikuti harfiah menyajikan nasi goreng tanpa telur, atau bingung); jeruk nipis dan minyak dipakai tapi tidak ada di daftar bahan (pemula yang belanja dari daftar akan kekurangan dua item); jenis minyak tidak disebut; level panas langkah 3 tidak disebut; langkah 5 tanpa waktu/panas setelah melipat peas dan corn; kuning telur asin mentah atau matang tidak dijelaskan; tidak ada jumlah porsi. Seorang first-time cook **harus menebak di 6+ titik**. Skor 3, bukan 2, karena kerangka dasarnya (jumlah + waktu + urutan) sudah benar.

### k5 — Dua variasi + tiga tips KHUSUS soal separate/smoky/never soggy: **4/5**
Variasi benar-benar berbeda satu sama lain dan dari base: (1) smoked tofu + extra egg, same crust (jalur vegetarian, teknik sama); (2) kimchi 100g + chilli crisp instead of yolks (jalur asam-pedas, ganti yolk). Tips ketiganya beralasan dan tepat tema: 1. "Cold rice only — warm rice steams and clumps" (separate, beralasan); 2. "Don't crowd the wok or no crust forms" (crust/smoky, beralasan); 3. "Sauce at the edges keeps grains separate and dry" (separate + soggy, beralasan). Yang mengurangi: jumlah di variasi tidak lengkap ("extra egg" tanpa angka, chilli crisp tanpa takaran, waktu penambahan kimchi tidak disebut); "smoky" hanya tercakup tidak langsung lewat kerak (tidak ada tips yang menyebut asap/wok hei secara eksplisit); tips 3 sebagian besar mengulang langkah 4 (lihat cacat minor #8).

**Total independen: 5 + 4 + 4 + 3 + 4 = 20/25** (builder mengklaim 25/25).

---

## 3. DAFTAR CACAT

### MAYOR

**#1 — MAYOR (k2/k4): Telur tidak pernah kembali ke hidangan.**
- Bukti: langkah 1 — *"Scramble eggs 30 sec, remove."* Langkah 5 — *"Fold in corn, peas, crumbled yolks, spring onions; squeeze half a lime."* — telur orak-arik tidak disebut lagi di langkah mana pun.
- Dampak: 2 telur (salah satu dari lima pilar rasa di brief juri) dimasak lalu hilang dari narasi. Pembaca harfiah mendapat nasi goreng tanpa telur; pembaca lain harus menebak sendiri kapan mengembalikannya. Ini cacat paling besar di entry: bahan yang dipakai lalu dibuang dari cerita.
- Perbaikan: tambahkan telur ke langkah 5, mis. *"Fold in eggs, corn, peas, …"* (±6 karakter).

**#2 — MAYOR (k4/k1-kelengkapan): Dua bahan dipakai tapi tidak terdaftar di daftar bahan — jeruk nipis dan minyak.**
- Bukti: langkah 1 — *"Heat wok till smoking, 15ml oil"* (minyak tidak ada di baris bahan; jenisnya juga tidak disebut — minyak sayur? kacang?). Langkah 5 — *"squeeze half a lime"* ("lime" muncul **1×** di seluruh teks, hanya di langkah 5; tidak ada di baris bahan).
- Dampak: daftar bahan — yang menurut brief harus "exact amounts for the sauce, the protein, the vegetables, the egg and the aromatics" — tidak lengkap sebagai daftar belanja. Pemula yang belanja dari daftar akan kekurangan jeruk nipis dan minyak.
- Perbaikan: tambahkan "1 lime" ke baris bahan dan "15ml oil" (dengan jenisnya) ke daftar; perlu ±20–30 karakter — lihat catatan anggaran di bawah.

**#3 — MAYOR (k2/k4): Langkah 5 tanpa waktu dan tanpa panas setelah melipat peas dan corn.**
- Bukti: langkah 5 — *"Fold in corn, peas, crumbled yolks, spring onions; squeeze half a lime."* Tidak ada durasi, tidak ada level panas, tidak ada "toss" penutup.
- Dampak: 80g peas (mentah/beku — tidak dijelaskan) dan 100g corn dilipat di akhir tanpa pemanasan lanjutan; hidangan selesai dengan peas yang berpotensi mentah/dingin. Semua langkah lain punya waktu; langkah penutup justru tidak punya.
- Perbaikan: tambahkan waktu toss penutup, mis. *"…; toss 30 sec."* (±12 karakter).

**#4 — MAYOR (k3/k4): Langkah kerak (langkah 3) tanpa minyak dan tanpa level panas; risiko gosong tidak diatasi.**
- Bukti: langkah 3 — *"Add rice, press flat, leave 2 min untouched till it crackles."* Minyak 15ml dari langkah 1 sudah dipakai untuk telur lalu aromatik/udang; saat nasi masuk, wajan praktis kering. Level panas langkah 3 tidak disebut (langkah 4 baru menyebut "full heat").
- Dampak: teknik andalan k3 (kerak) adalah langkah yang eksekusinya paling kabur: nasi ditekan di wajan berasap yang kering selama 2 menit tanpa disentuh dapat menempel/gosong, bukan berkerak. Pemula tidak tahu panas apa yang dipakai dan apakah perlu menambah minyak. Ini melemahkan kredibilitas ide terkuat entry.
- Perbaikan: sebutkan panas ("on full heat") dan/atau minyak untuk langkah 3, mis. *"Add rice, press flat on full heat, leave 2 min …"* (±13 karakter).

### MINOR

**#5 — MINOR (k4): "charred sweetcorn" tanpa langkah menghanguskan.**
- Bukti: bahan — *"100g charred sweetcorn"*; tidak ada langkah yang menghanguskan jagung (langkah 5 hanya "Fold in corn").
- Dampak: pemula tidak tahu apakah jagung dibeli sudah hangus, atau harus dihanguskan sendiri (kapan? dengan apa?). Kata "charred" menghabiskan 8 karakter untuk atribut yang tidak dieksekusi.
- Perbaikan: hapus "charred" (hemat 8 karakter) atau tambahkan langkah singkat menghanguskan.

**#6 — MINOR (k4): Jumlah tidak lengkap di variasi + kuning telur asin mentah/matangkah tidak jelas.**
- Bukti: variasi (1) *"Smoked tofu + extra egg"* — "extra egg" tanpa angka (1 butir lagi? total 3?). Variasi (2) *"Kimchi 100g + chilli crisp instead of yolks"* — chilli crisp tanpa takaran, waktu penambahan tidak disebut. Bahan — *"2 salted egg yolks"* — tidak dijelaskan apakah yolk asin yang dibeli sudah matang atau perlu dimasak; langkah 5 hanya "crumbled yolks" tanpa panas (terkait cacat #3).
- Dampak: variasi yang dinilai k5 jadi kurang bisa diikuti harfiah; yolk mentah yang diremuk di akhir tanpa dimasak adalah ambiguitas keamanan/rasa.
- Perbaikan: beri angka ("+1 egg", "1 tsp chilli crisp") dan/atau sebut "cooked salted egg yolks".

**#7 — MINOR (k4): Tidak ada jumlah porsi; panas langkah 2 dan 5 tidak disebut; "press flat" tanpa alat.**
- Bukti: 400g nasi + 150g udang ≈ 2 porsi, tapi teks tidak pernah menyebut porsi ("Serves" tidak muncul — 0×). Langkah 2 ("Fry garlic, ginger, chilli 30 sec") dan langkah 5 tidak menyebut level panas. "press flat" — dengan spatula? tersirat saja.
- Dampak: pemula tidak tahu resep ini untuk berapa orang (menggandakan/membagi jadi tebakan); panas di 2 dari 5 langkah harus ditebak.
- Perbaikan (bila ada anggaran karakter): tambahkan "Serves 2" (±9 karakter).

**#8 — MINOR (k5/efisiensi): Tips 3 mengulang langkah 4; judul mengulang langkah 3; "yesterday's" mengulang "day-old".**
- Bukti: langkah 4 — *"Splash sauce round the edges, not on the rice"* vs tips 3 — *"Sauce at the edges keeps grains separate and dry"* (52 karakter, sebagian besar pengulangan dengan tambahan alasan). Judul — *"pressed in a smoking wok till it crackles"* vs langkah 3 — *"press flat, leave 2 min untouched till it crackles"* ("crackle" muncul 2×). Judul — *"yesterday's rice"* vs bahan — *"cold day-old jasmine rice"*.
- Dampak: bukan cacat rasa — pengulangan ini retoris dan tips 3 memang menambah alasan. Tapi di anggaran 993/1000 karakter, ini adalah **sumber karakter untuk perbaikan**: memangkas judul (±20–30 karakter, mis. hapus "yesterday's rice, pressed in a smoking wok till it crackles" → frasa lebih pendek) dapat membiayai perbaikan cacat #1–#3 tanpa melampaui 1000.
- Perbaikan: pangkas hook judul, bukan isi resep.

---

## 4. Catatan anggaran karakter untuk fixer (penting)

- Sisa anggaran: **hanya 7 karakter** (993/1000).
- Biaya perbaikan mayor: #1 ≈ +6 karakter; #2 ≈ +20–30 karakter (lime + minyak + jenis); #3 ≈ +12 karakter; #4 ≈ +13 karakter. **Total ≈ +50 karakter — TIDAK MUAT tanpa pemangkasan.**
- Sumber pemangkasan yang tersedia tanpa kehilangan nilai juri: hook judul L1 (94 karakter — bisa dipangkas 25–35 karakter), "charred" (8 karakter, cacat #5), "yesterday's" (12 karakter, cacat #8). Fixer WAJIB memangkas dulu, lalu menambahkan perbaikan — dan menghitung ulang total ≤1000.
- Peringatan: JANGAN memangkas jumlah bahan, waktu langkah, variasi, atau tips untuk membiayai perbaikan — itu justru merusak k4/k5.

---

## 5. Verdict

**ADA CACAT — JANGAN SUBMIT v1.**

Alasan: cacat #1 (telur hilang) saja sudah cukup untuk menahan submit — itu bahan yang dimasak lalu lenyap, dan juri yang membaca dua resep berdampingan akan melihat pilar "egg" tidak terealisasi di hidangan. Ditambah cacat #2 (dua bahan tak terdaftar) dan #3/#4 (langkah penutup dan langkah kerak tanpa waktu/panas/minyak), k4 jatuh ke 3/5 — kriteria kejelasan adalah titik yang paling mudah dieksploitasi lawan di duel berpasangan, karena kriteria diurutkan dan k4 diputuskan sebelum k5.

**Yang harus diperbaiki fixer (minimal, berurutan):**
1. Kembalikan telur di langkah 5 (cacat #1).
2. Daftarkan jeruk nipis + minyak (dengan jenis) di baris bahan (cacat #2).
3. Beri waktu/panas penutup di langkah 5 (cacat #3).
4. Beri panas/minyak di langkah 3 (cacat #4).
5. Putuskan nasib "charred" (cacat #5) dan lengkapi angka variasi (cacat #6).
6. Pangkas hook judul untuk membiayai 1–5; hitung ulang total ≤1000 karakter; jalankan ulang 2× dan verifikasi sha256 baru.

**Yang sudah benar dan JANGAN diubah:** struktur keseluruhan (judul → 5 kelompok bahan → 5 langkah → 2 variasi → 3 tips), ide kerak + kuning telur asin (k3), saus 4 cairan + white pepper, waktu langkah 1–4, dan ketiga tips (kerangka + alasan sudah tepat tema).
