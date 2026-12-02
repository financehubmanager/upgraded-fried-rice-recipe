# FIX_REPORT — The Seriously Upgraded Fried Rice Recipe (v1 → v2)

- **Bounty:** `u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e` — "The Seriously Upgraded Fried Rice Recipe" ($2, winner-take-all)
- **Repo lokal:** `/home/hatch/workspace/makefun/upgraded-fried-rice/`
- **Fixer:** dari TEST_REPORT.md (3 Des 2026, ~01:20 WIB; verdict v1: ADA CACAT — JANGAN SUBMIT)
- **Tanggal fix:** 3 Des 2026, ~01:30 WIB (sebelum cutoff R1 06:23 WIB)
- **Yang diubah:** `main.py` saja (konstanta RECIPE + docstring, konsisten dengan teks baru). Struktur program TIDAK diubah (tulis `/output/entry.txt`, chmod 0644, stdlib saja, deterministik). BUILD_REPORT.md TIDAK disentuh. README.md hanya angka karakter (993 → 995).
- **v1:** 993 karakter, sha256 `0f9f182692e18c38b3f79a36a8d59984ebd618495c413bc741b16efac768f9c5`
- **v2:** **995 karakter**, sha256 **`67faa98d25bc830095d1fa1cbbc8e46b34e5c2e9c661e8b1d58b9e42ccebe5ff`**

## 1. Anggaran karakter (kenapa judul dipangkas)

Perbaikan mayor butuh ~+86 karakter di atas v1 (993) sementara sisa hanya 7. Pemangkasan yang dilakukan — semuanya dari elemen yang TIDAK mengurangi nilai juri (bukan dari jumlah bahan, waktu langkah, variasi, atau tips):

| Pemangkasan | Hemat | Alasan aman |
|---|---|---|
| Hook judul dihapus total: `" - yesterday's rice, pressed in a smoking wok till it crackles."` → judul polos | 62 | Kata `CRACKLING` di judul sudah membawa tekniknya; hook hanya mengulang langkah 3 (cacat #8). Judul tetap `"Crackling Salted-Egg Fried Rice"` — TIDAK diubah ke judul entrant lain |
| `"charred "` dihapus dari sweetcorn | 8 | Cacat #5 — atribut tanpa langkah eksekusi |
| `"light "` dihapus dari soy | 6 | `"soy"` = kecap asin; konteks saus sudah jelas |
| `"vegetable oil"` → `"veg oil"` | 6 | Singkatan resep standar |
| `"cold "` dihapus dari baris nasi | 5 | `"Cold rice only"` tetap dinyatakan di tips 1 |
| `"spring "` dihapus dari langkah 5 saja (`"spring onions"` → `"onions"`) | 7 | Bahan terdaftar sebagai `"3 spring onions"`; rujukan di langkah 5 tidak ambigu |
| `"instead of yolks"` → `", no yolks"` | 7 | Arti sama, lebih ringkas |
| Langkah 1: `"Heat wok till smoking, 15ml oil"` → `"Heat oil in wok till smoking"` | 3 | Minyak kini terdaftar di bahan; jumlah tidak perlu diulang di langkah |

Total dihemat ≈ 104 karakter; total ditambah perbaikan ≈ 106 karakter → **995 karakter (sisa 5)**.

## 2. Cacat demi cacat

### MAYOR #1 — Telur tidak pernah kembali — DIPERBAIKI ✅
- Sebelum (langkah 5): *"Fold in corn, peas, crumbled yolks, spring onions; squeeze half a lime."*
- Sesudah (langkah 5): *"Fold in eggs, corn, peas, crumbled yolks, onions; toss 1 min on full heat, squeeze half a lime."*
- Telur orak-arik dari langkah 1 kini dilipat kembali di langkah 5 sebelum toss penutup. Pilar "egg" terealisasi di hidangan akhir (k2).

### MAYOR #2 — Minyak dan jeruk nipis dipakai tapi tak terdaftar — DIPERBAIKI ✅
- Sebelum (baris bahan): *"RICE: 400g cold day-old jasmine rice. SAUCE: … PROTEIN: 150g prawns, 2 eggs. VEG: 100g charred sweetcorn, 80g peas. AROMATICS: 4 garlic cloves, 15g ginger, 3 spring onions, 1 red chilli, 2 salted egg yolks."* — minyak (jenis tak disebut) dan jeruk nipis tidak ada.
- Sesudah (baris bahan): *"RICE: 400g day-old jasmine rice, serves 2. OIL: 15ml veg oil. SAUCE: … AROMATICS: 4 garlic cloves, 15g ginger, 3 spring onions, 1 red chilli, 2 salted egg yolks, 1 lime."*
- Minyak kini terdaftar dengan jenis (veg oil) + jumlah (15ml) sebagai kelompok OIL sendiri; jeruk nipis terdaftar (`1 lime`) di AROMATICS. Daftar bahan kini lengkap sebagai daftar belanja — setiap bahan yang dipakai di langkah ada di baris bahan.

### MAYOR #3 — Langkah 5 tanpa waktu/panas — DIPERBAIKI ✅
- Sebelum: *"Fold in corn, peas, crumbled yolks, spring onions; squeeze half a lime."* (tanpa durasi/panas)
- Sesudah: *"Fold in eggs, corn, peas, crumbled yolks, onions; toss 1 min on full heat, squeeze half a lime."*
- Peas + corn + yolk kini dipanaskan 1 menit di full heat sebelum jeruk nipis; tidak ada lagi bahan yang dilipat mentah/dingin di akhir.

### MAYOR #4 — Langkah kerak tanpa minyak/panas — DIPERBAIKI ✅
- Sebelum (langkah 3): *"Add rice, press flat, leave 2 min untouched till it crackles."*
- Sesudah (langkah 3): *"Add rice, press flat in the oil, leave 2 min untouched on full heat till it crackles."*
- Panas dinyatakan (`on full heat`) dan minyak dinyatakan (`in the oil` — minyak 15ml dari langkah 1 tetap di wajan; telur yang diangkat, minyaknya tidak). Teknik andalan k3 kini bisa diikuti harfiah tanpa risiko wajan kering.

### MINOR #5 — "charred sweetcorn" tanpa langkah menghanguskan — DIPERBAIKI ✅
- Sebelum: *"100g charred sweetcorn"*.
- Sesudah: *"100g sweetcorn"*.
- Kata sifat tanpa teknik dihapus (sekaligus menghemat 8 karakter untuk perbaikan mayor). Tidak ada klaim yang tidak dieksekusi.

### MINOR #6 — Angka variasi tak lengkap + yolk mentah/matangkah tak jelas — DIPERBAIKI SEBAGIAN ✅ (angka lengkap; yolk dijelaskan lewat langkah 5)
- Sebelum (variasi): *"(1) Smoked tofu + extra egg, same crust. (2) Kimchi 100g + chilli crisp instead of yolks."*
- Sesudah (variasi): *"(1) Smoked tofu + 1 extra egg, same crust. (2) Kimchi 100g + 1 tsp chilli crisp, no yolks."*
- Angka kini lengkap: `1 extra egg`, `1 tsp chilli crisp`.
- Yolk: kata `"cooked"` TIDAK ditambahkan ke bahan — alasannya: (a) kuning telur asin yang dijual adalah yolk yang sudah diawetkan/dimasak (cured), bukan yolk mentah; (b) langkah 5 yang baru melipat yolk lalu me-`toss 1 min on full heat`, jadi yolk ikut dipanaskan sampai matang sebelum disajikan. Menambah `"cooked "` (+7 karakter) akan melampaui sisa anggaran (5 karakter) tanpa menambah informasi yang belum tercakup langkah 5.

### MINOR #7 — Tanpa jumlah porsi; panas langkah 2 & 5 tak disebut; "press flat" tanpa alat — DIPERBAIKI SEBAGIAN ⚠️
- **Porsi — DIPERBAIKI ✅:** baris bahan kini *"RICE: 400g day-old jasmine rice, serves 2."*
- **Panas langkah 5 — DIPERBAIKI ✅:** langkah 5 kini *"toss 1 min on full heat"*.
- **Panas langkah 2 — TIDAK DIPERBAIKI, alasan eksplisit:** menambahkan `"on high heat"` ke langkah 2 butuh +13 karakter; sisa anggaran hanya 5 karakter. Panas langkah 2 tersirat kuat dari langkah 1 yang mendahuluinya langsung (*"Heat oil in wok till smoking"*) — wajan masih berasap saat aromatik masuk, dan langkah 4–5 menegaskan `full heat` sesudahnya. Ini satu-satunya titik panas yang masih mengandalkan konteks, bukan penyebutan eksplisit.
- **Alat "press flat" — TIDAK DIPERBAIKI, alasan eksplisit:** menambahkan `"with a spatula"` butuh +16 karakter; sisa anggaran hanya 5 karakter. `"Press flat"` dalam konteks wajan dibaca standar sebagai menekan dengan spatula; kata kunci tekniknya (`"press flat"`, `"leave 2 min untouched"`) dipertahankan utuh karena itulah inti k3. Menambah alat akan memaksa memotong elemen bernilai juri yang lebih tinggi (mis. `"crumbled"` atau `"not on the rice"`).

### MINOR #8 — Pengulangan (tips 3 vs langkah 4; judul vs langkah 3; "yesterday's" vs "day-old") — DIPERBAIKI SEBAGIAN ✅
- **Judul vs langkah 3 — DIPERBAIKI ✅:** hook judul dihapus total; `"crackles"` kini muncul 1× (hanya di langkah 3). `"yesterday's"` hilang bersama hook — tidak ada lagi pengulangan `"day-old"`.
- **Tips 3 vs langkah 4 — SENGAJA DIPERTAHANKAN, alasan eksplisit:** langkah 4 *"Splash sauce round the edges, not on the rice"* vs tips 3 *"Sauce at the edges keeps grains separate and dry"* memang mengulang teknik yang sama, tetapi tips 3 menambahkan ALASAN (`"keeps grains separate and dry"`) — dan alasan itulah yang dinilai k5 (tips harus beralasan dan spesifik soal separate/soggy). Menghapus tips 3 akan merusak k5 lebih besar daripada yang dihemat (52 karakter tidak dibutuhkan lagi karena anggaran sudah cukup).

## 3. Yang TIDAK dikorbankan (sesuai kendala tugas)

- **k3 utuh:** teknik kerak wajan (`"press flat in the oil, leave 2 min untouched on full heat till it crackles"`) + kuning telur asin (`"crumbled yolks"`) dipertahankan dan justru diperkuat (minyak + panas kini eksplisit).
- **k1 utuh:** struktur judul → 5 kelompok bahan (kini 6 dengan OIL) → 5 langkah → 2 variasi → 3 tips tidak berubah; semua jumlah bahan, waktu langkah, dan tips dipertahankan.
- **Judul:** tetap `"CRACKLING SALTED-EGG FRIED RICE"` — bukan `"Salted-Egg Crispy Fried Rice"` (judul entrant lain di feed).

## 4. Teks final lengkap (v2, 995 karakter)

> CRACKLING SALTED-EGG FRIED RICE.
> RICE: 400g day-old jasmine rice, serves 2. OIL: 15ml veg oil. SAUCE: 15ml soy, 10ml oyster sauce, 10ml Shaoxing wine, 5ml sesame oil, 1/2 tsp white pepper. PROTEIN: 150g prawns, 2 eggs. VEG: 100g sweetcorn, 80g peas. AROMATICS: 4 garlic cloves, 15g ginger, 3 spring onions, 1 red chilli, 2 salted egg yolks, 1 lime.
> 1. Heat oil in wok till smoking. Scramble eggs 30 sec, remove.
> 2. Fry garlic, ginger, chilli 30 sec; add prawns, 90 sec till pink.
> 3. Add rice, press flat in the oil, leave 2 min untouched on full heat till it crackles.
> 4. Splash sauce round the edges, not on the rice; toss 1 min on full heat.
> 5. Fold in eggs, corn, peas, crumbled yolks, onions; toss 1 min on full heat, squeeze half a lime.
> VARIATIONS: (1) Smoked tofu + 1 extra egg, same crust. (2) Kimchi 100g + 1 tsp chilli crisp, no yolks.
> TIPS: 1. Cold rice only - warm rice steams and clumps. 2. Don't crowd the wok or no crust forms. 3. Sauce at the edges keeps grains separate and dry.

- **995 karakter / 995 byte** (gate 1–1000, sisa 5), ASCII murni, UTF-8 valid, 9 baris, tanpa trailing newline, bukan whitespace saja.
- **sha256 baru:** `67faa98d25bc830095d1fa1cbbc8e46b34e5c2e9c661e8b1d58b9e42ccebe5ff`
- **Determinisme:** `python3 main.py` 2× → byte-identik (`cmp` lolos), sha256 sama di kedua run, mode file output 0644.

## 5. Penilaian akhir

**LAYAK SUBMIT** (dengan dua catatan minor yang tercatat eksplisit di atas, bukan disembunyikan).

Keempat cacat mayor tester (#1 telur kembali, #2 minyak + jeruk terdaftar, #3 waktu/panas langkah 5, #4 minyak + panas langkah kerak) semuanya diperbaiki dengan kutipan sebelum/sesudah di §2. Cacat minor #5 dan angka variasi #6 diperbaiki; porsi #7 diperbaiki. Yang tersisa hanya dua sub-poin minor #7 — panas langkah 2 dan alat "press flat" — yang TIDAK bisa diperbaiki dalam batas 1000 karakter tanpa memotong elemen bernilai juri yang lebih tinggi; keduanya mengandalkan konteks yang sudah ada di teks (wajan berasap dari langkah 1; "press flat" = spatula) dan masing-masing dicatat dengan alasan eksplisit di atas. Penilaian k4 naik dari 3/5 (v1) karena 6+ titik tebakan pemula kini tinggal 2 titik kontekstual; k2 naik karena pilar telur terealisasi dan peas/corn dipanaskan; k3 naik karena langkah kerak kini menyebut minyak + panas. Tidak ada cacat mayor yang tersisa.
