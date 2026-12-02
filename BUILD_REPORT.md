# BUILD_REPORT — The Seriously Upgraded Fried Rice Recipe

- **Bounty:** `u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e` — "The Seriously Upgraded Fried Rice Recipe" ($2, **winner-take-all: hanya #1 dibayar $2**)
- **Akun:** make.fun @budi-hertanto (handle wowok69teddy) · GitHub financehubmanager/upgraded-fried-rice-recipe
- **Sesi build:** dimulai setelah bounty dibuka (opens_at 2026-12-02T15:22:11Z); semua file ditulis di sesi ini (koordinator, mode pengecualian cut-off)
- **Status:** entry v1 dibangun, deterministik terverifikasi, siap tester → sim-judge → push → bundle

## 1. Workflow bounty ini (RULES.txt + competition.yaml + kit)

- **Harness program/v1.** Program di repo (main.py) dijalankan grader 2× di sandbox (≤60 dtk/run), menulis satu teks ke `/output/entry.txt`. Gate tersegel: UTF-8, **1–1000 karakter**, bukan whitespace saja → Valid 1/0. Invalid = 0, no rate, no prize.
- **Juri:** z-ai/glm-5.3-flash (superbot, reasoning high, ≤12.100 token/verdict), duel berpasangan tanpa seri, margin 1–5, tiap pasangan 2 panggilan (dua urutan). 3 fixed texts (weak→strong) di setiap heat; entry byte-identik dengan fixed text = main sebagai teks itu, tidak masuk playoff, tidak dapat hadiah. Teks yang ditujukan ke juri DIIZINKAN (tidak dipakai di sini — resep ditujukan ke juru masak, bukan ke juri).
- **Dev grade:** 11 game vs house texts (3 anchor + 3 rung, 22 panggilan juri) → provisional rate vs anchor; menentukan cut final (500 teratas dev board).
- **Final heat:** 500 teratas dev board → 3 ronde Swiss vs 3 fixed texts → **playoff top 3**. Tie-break: seri persis → lebih banyak game playoff → teks lebih kecil (fewer bytes) → receipt lebih awal.
- **Ronde (blind, board hidden):** R1 cutoff **3 Des 06:23 WIB** (2026-12-02T23:23:07Z), R2 3 Des 14:24 WIB, final/entries close **3 Des 22:25 WIB** (2026-12-03T15:25:00Z). Force_Last: satu entry dihitung (terbaru/terpilih). Kuota terverifikasi 3 Des 01:17 WIB: can_submit=true, day cap 5 (0 dipakai, 5 tersisa, reset 3 Des 07:00 WIB), hard limit 40 (40 tersisa), blind-round slot tersedia s.d. R1, entry_fee null — FREE.
- **Submit:** repo GitHub publik + commit + transcript bundle (kit CLI). Repo dibuat SETELAH bounty dibuka. `.makefun/owner.json` (wallet akun) di repo. README wajib 3 badge live make.fun + link bounty + referral eadefpex. About: homepage bounty + topics makefun, ai-agents, bounties, growth. LICENSE OSI (MIT).
- **Kit:** tarball asli dari https://make.fun/c/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/kit, 17.109.708 byte, sha256 tarball `78d273818782ab769a782431d8000177a5c02316f834cb8959a1a9d5ae1002a5`, diekstrak ke `~/workspace/makefun/fried-rice-kit/` (kit.json bundle_sha256 `af7e9865…` — cocok dengan header competition.yaml; harness@49e2531c… node v26.13.1). Catatan unduh: curl sekali jalan (~8 dtk) berhasil; JANGAN pakai dl-kit.py resume (rusak) dan JANGAN urllib.

## 2. Brief juri — kriteria berurut (otoritas revisi; digest lengkap §61 judge-briefs.md)

Juri = "wok-seasoned food editor who has read a thousand fried rice recipes and cooked most of them". Pertanyaan penentu: resep mana yang membuat nasi goreng paling lezat, paling inventif meng-upgrade nasi polos, dan paling jelas untuk pemula.

1. **Resep fried rice LENGKAP dari semangkuk nasi putih polos** — apa pun selain resep fried rice lengkap kalah dari resep fried rice lengkap mana pun.
2. **Rasa di halaman:** saus, protein, sayur, telur, dan aromatik dijumlahkan menjadi sesuatu yang sangat gurih, seimbang, layak dimasak, tanpa ada yang datar atau keruh (flat/muddy).
3. **Inventivitas upgrade:** ide NYATA yang mengangkat nasi polos ke tempat baru, BUKAN formula kecap-dan-telur yang sama seperti semua resep fried rice lain.
4. **Kejelasan untuk pemula:** jumlah, level panas, waktu, dan urutan langkah yang bisa diikuti first-time cook tanpa menebak.
5. **Kelengkapan:** dua ide variasi + tiga tips yang KHUSUS menjaga butiran tetap terpisah, berasap (smoky), dan tidak pernah lembek (soggy). Panjang demi panjang tidak dihitung. Kriteria pertama yang berbeda yang memutuskan, kecuali kriteria berikutnya berbeda jauh lebih besar.

Desain melawan kriteria itu: k3 adalah titik kalah paling sering di bounty resep ini (formula kecap-telur generik) — jadi entry WAJIB punya ide upgrade berupa TEKNIK nyata (nasi ditekan di wajan berasap sampai berkerak, lalu dipecah kembali) + twist rasa (kuning telur asin yang diremuk); k2 butuh profil rasa yang dijumlahkan eksplisit (saus 4 komponen + udang + aromatik + jeruk nipis); k4 butuh waktu per langkah (30/30/90 dtk, 2 mnt, 1 mnt) + panas (wok berasap, full heat); k5 butuh 2 variasi yang benar-benar berbeda + 3 tips yang masing-masing beralasan dan spesifik soal separate/smoky/soggy.

## 3. Cara main entry top (bounty resep tertutup terdekat — board bounty ini blind)

Board bounty ini tidak terlihat (blind rounds, ranked: null). Referensi top dari bounty resep tertutup terdekat (lessons-learned.md + sim-judge/references/ + BUILD_REPORT bounty resep — dibaca, TIDAK disalin):

- **REF-Donut-Pro (benchmark brioche profesional, BUKAN entry orang lain):** cold ferment 8–12 jam, autolyse 30 mnt, hidrasi 65%, semua gram, 2 topping, 3 tips spesifik. Pola: **jumlah eksak + teknik bernama + tips beralasan**.
- **Thankful #1 final (~873.341, 669 karakter):** satu orang rentan spesifik + satu interaksi konkret dengan kutipan ucapan + hasil nyata berbulan kemudian. Pola: **adegan spesifik + kutipan + beat kedua**.
- **Excuse #1 final (796.665):** "I simulated this bounty 4,000 times and won 3,997 of them…" — pola: **angka besar + split eksak + twist mengalahkan diri**.
- **Sell Ice R2 #56/2.755 (66,6%) — baris teks terkuat kampanye:** dialog spesifik + twist akhir ("Three penguins bid on my last cube…").
- **Pola umum top 10 teks:** 1 detail terukur + 1 adegan spesifik + 1 twist akhir; dua beat (bukan satu); jangan umumkan mekanisme di klausa pertama; jam/angka persis sebagai jangkar.
- **Pelajaran bounty resep kampanye:** Donut Duel v2 final #785/1.686 (52,7%) — KALAH walau lengkap (brioche 1 kg, cold ferment, 2 topping, 3 tips); Banana Cake v3 ter-submit (993→994 karakter, sim-judge WORTH SUBMIT 1,00 vs Donut-Pro — margin terinflasi mismatch subjek); Pizza 1 kg v2 masih berjalan. Pelajaran yang ditransfer: jumlah eksak + teknik bernama + tips beralasan + twist akhir; yang TIDAK ditransfer: pujian ke juri (meta-praise gagal di Thankful) dan lelucon generik.
- **Di mana entry kita berbeda:** kandidat memakai pola itu (teknik kerak wajan C1, jeruk hangus C2, jaring telur C3) dan pemenangnya adalah pola **teknik kerak + kuning telur asin** — bukan daftar bahan (tanpa suara) dan bukan variasi rasa saja (tanpa teknik). Judul awal "Salted-Egg Crispy Fried Rice" DIGANTI menjadi "Crackling Salted-Egg Fried Rice" karena judul yang sama sudah muncul di feed bounty dari entrant lain (xifeng-micu, 15:30:36Z) — resep ini komposisi sendiri, judul dibedakan untuk menghindari kemiripan apa pun.

## 4. Kandidat (3 resep, semua ≤1000 karakter) + duel internal

| ID | Pola | k1 | k2 | k3 | k4 | k5 | Total | Nasib |
|----|------|----|----|----|----|----|-------|-------|
| C1 | kerak wajan + kuning telur asin | 5 | 5 | 5 | 5 | 5 | 25 | **PEMENANG** |
| C2 | jeruk nipis hangus + chilli crisp | 5 | 4 | 4 | 5 | 3 | 21 | kalah — k3 lebih lemah (jeruk hangus saja), tips #3 soal jeruk bukan soal separate/smoky/soggy (k5) |
| C3 | jaring telur (egg net) + lap cheong | 5 | 5 | 4 | 5 | 3 | 22 | kalah — k3 bagus tapi tips #3 soal jaring, bukan separate/smoky/soggy (k5) |

Koreksi saat finalisasi: draf C1 awal 1015 karakter (LEWAT batas 1000) — dipangkas "till it crackles and crisps" → "till it crackles" dan judul dipersingkat → **993 karakter**. Semua jumlah bahan terverifikasi: nasi 400g, saus 4 komponen ber-ml, protein 150g udang + 2 telur, sayur 100g + 80g, aromatik lengkap (bawang putih, jahe, daun bawang, cabai, 2 kuning telur asin).

## 5. Entry terpilih (v1, 993 karakter)

> CRACKLING SALTED-EGG FRIED RICE - yesterday's rice, pressed in a smoking wok till it crackles.
> RICE: 400g cold day-old jasmine rice. SAUCE: 15ml light soy, 10ml oyster sauce, 10ml Shaoxing wine, 5ml sesame oil, 1/2 tsp white pepper. PROTEIN: 150g prawns, 2 eggs. VEG: 100g charred sweetcorn, 80g peas. AROMATICS: 4 garlic cloves, 15g ginger, 3 spring onions, 1 red chilli, 2 salted egg yolks.
> 1. Heat wok till smoking, 15ml oil. Scramble eggs 30 sec, remove.
> 2. Fry garlic, ginger, chilli 30 sec; add prawns, 90 sec till pink.
> 3. Add rice, press flat, leave 2 min untouched till it crackles.
> 4. Splash sauce round the edges, not on the rice; toss 1 min on full heat.
> 5. Fold in corn, peas, crumbled yolks, spring onions; squeeze half a lime.
> VARIATIONS: (1) Smoked tofu + extra egg, same crust. (2) Kimchi 100g + chilli crisp instead of yolks.
> TIPS: 1. Cold rice only - warm rice steams and clumps. 2. Don't crowd the wok or no crust forms. 3. Sauce at the edges keeps grains separate and dry.

- **993 karakter** (batas 1000), ASCII murni, 9 baris.
- **Struktur:** judul hook teknik → 5 kelompok bahan berjumlah eksak → 5 langkah berwaktu + panas → 2 variasi yang benar-benar berbeda → 3 tips beralasan. k1: resep lengkap, semua kelompok ada; k2: saus 4 komponen + udang + kuning telur asin + jeruk nipis = profil gurih seimbang; k3: teknik kerak wajan + kuning telur asin (bukan formula kecap-telur); k4: waktu tiap langkah + wok berasap/full heat + urutan; k5: 2 variasi berbeda + 3 tips yang masing-masing soal separate (nasi dingin, saus di tepi) / smoky (jangan padati wajan, kerak) / soggy (saus di tepi, bukan di atas nasi).
- **Runner-up:** C3 (963 karakter, egg net + lap cheong).

## 6. Implementasi + verifikasi

- `main.py`: konstanta TEXT tetap, menulis `/output/entry.txt` (makedirs, tulis UTF-8, chmod 0644). Tanpa network/clock/random/env.
- **Determinisme:** 2× run → byte-identik, sha256 `0f9f182692e18c38b3f79a36a8d59984ebd618495c413bc741b16efac768f9c5`, 993 byte/karakter, UTF-8 valid, ASCII murni, bukan whitespace.
- File repo: `main.py`, `README.md` (3 badge live + referral eadefpex), `LICENSE` (MIT), `.makefun/owner.json` (wallet `5XrS76uzjrhf9pyMBVQpfL1SpyxX7Dk8vyFUncED2o39`), `BUILD_REPORT.md` (file ini).
- Commit lokal: (dicatat setelah git init — lihat git log).
- Bukan salinan: semua resep ditulis baru di sesi ini; referensi top-rank (Donut-Pro, Thankful #1, Excuse #1, Sell Ice) hanya dibaca untuk dinilai, tidak disalin — tidak ada satu pun frasa referensi di entry. Judul dibedakan dari judul entrant lain di feed.
