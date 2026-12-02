# SIM-JUDGE REPORT — u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e

- Model proxy: deepseek/deepseek-v4.1-flash:free (deepseek; BUKAN juri asli z-ai/glm-5.3-flash — sinyal RELATIF, bukan prediksi rank)
- NEW: /tmp/sim-new
- OLD: /tmp/sim-old
- REF: REF-Donut-Pro — known result: Referensi eksternal kuat (bukan entry orang lain): resep donat brioche gaya profesional — cold ferment 8-12 jam, autolyse 30 mnt, hidrasi 65%, semua gram, 2 topping, 3 tips spesifik. Ditulis sebagai benchmark, bukan disalin.
- REF: REF-FriedRice-Generic-Baseline — known result: Authored calibration baseline (original text, generic soy-and-egg formula: no grams, no times, no heat levels, vague tips). NOT another entrant entry; never to be copied.
- Panggilan deepseek: 6 (max 8/run) | token total: 16511
- Panel win rate NEW: 1.00 (3.0/3 duel)

## Verdict: WORTH SUBMIT

new beats old and wins a majority of the panel; submit, then keep the reasons below for the next round

## Duel

### NEW vs OLD

- call order NEW-first: winner NEW margin +2, deciding criterion #1; reason: A is the more complete and beginner-clear fried rice recipe, especially by listing lime and oil and giving exact variation quantities. B's charred sweetcorn is a minor flavor/inventive plus, but it does not outweigh A's first-criterion completeness advantage.
  - k1: A — A lists oil, lime, and serves 2; B omits lime from the ingredient list, making A more complete.
  - k2: B — B's charred sweetcorn adds a slightly more roasted flavor, though both are balanced.
  - k3: B — B's charred sweetcorn is a small real upgrade; A's variations are more precise but not more inventive.
  - k4: A — A gives clearer quantities for oil, lime, and chilli crisp; B leaves some amounts vague.
  - k5: A — A's two variations include exact quantities, while B's variations are less complete.
- call order OLD-first: winner NEW margin +2, deciding criterion #2; reason: B wins on the first meaningful difference: its final step explicitly includes the eggs and its ingredient list includes oil and lime, making the recipe clearer and more complete. A is slightly more inventive with charred sweetcorn, but that does not outweigh B's clarity and completeness.
  - k1: tie — Both are complete fried-rice recipes from plain rice.
  - k2: B — B explicitly returns the eggs and lists lime, giving a fully realized savory balance; A omits eggs from the final fold.
  - k3: A — A's charred sweetcorn and crackling framing add a more distinctive upgrade.
  - k4: B — B lists oil and lime, returns eggs explicitly, and gives a final toss, so beginners need less inference.
  - k5: tie — Both provide two variations and the same three targeted tips.
- **hasil duel: NEW (avg margin +2.0)**

### NEW vs REF-Donut-Pro

- call order NEW-first: winner NEW margin +5, deciding criterion #1; reason: Criterion 1 is decisive: A is a complete fried rice recipe from plain rice, while B is a brioche doughnut recipe, so B loses under the first rule.
  - k1: A — A is a complete fried rice recipe; B is not fried rice at all.
  - k2: A — A combines sauce, prawns, egg, veg, aromatics, and salted egg into a savory balanced fried rice; B is a sweet doughnut recipe.
  - k3: A — A's salted-egg yolk and prawn upgrade plus variations are real fried-rice innovations; B does not upgrade plain rice.
  - k4: B — B gives more exact temperatures and timings, though A is still followable.
  - k5: A — A supplies two variations and three texture-specific tips for separate, smoky, non-soggy rice; B's tips are for doughnuts.
- call order REF-Donut-Pro-first: winner NEW margin +5, deciding criterion #1; reason: Criterion 1 is decisive: B is a complete fried rice recipe, while A is not fried rice at all. B also better satisfies the fried-rice-specific taste, upgrade, and texture-completeness criteria.
  - k1: B — B is a complete fried rice recipe from plain white rice; A is a doughnut recipe, so it fails the primary category.
  - k2: B — B layers soy, oyster sauce, prawns, egg, vegetables, and aromatics into a savory, balanced fried rice; A is not fried rice.
  - k3: B — B offers a real salted-egg upgrade with variations, while A is inventive but outside the fried rice brief.
  - k4: tie — Both give clear quantities, heat levels, times, and ordered steps for a beginner.
  - k5: B — B includes two variations and three tips specifically for separate, smoky, non-soggy rice; A's tips are for doughnuts.
- **hasil duel: NEW (avg margin +5.0)**

### NEW vs REF-FriedRice-Generic-Baseline

- call order NEW-first: winner NEW margin +5, deciding criterion #1; reason: A wins the first criterion decisively because it is a complete fried rice recipe, while B is an incomplete outline; A also wins every later criterion by a wide margin.
  - k1: A — A is a complete fried rice recipe with quantities, ingredients, and steps; B is only a vague outline.
  - k2: A — A balances sauce, protein, vegetables, egg, and aromatics with specific amounts; B is flat and generic.
  - k3: A — A upgrades plain rice with salted egg, prawns, and real variations; B relies on the basic soy-and-egg formula.
  - k4: A — A gives clear quantities, heat levels, times, and order; B leaves beginners guessing.
  - k5: A — A provides two distinct variations and three tips specifically for separate, smoky, non-soggy grains; B's tips are generic.
- call order REF-FriedRice-Generic-Baseline-first: winner NEW margin +5, deciding criterion #1; reason: B wins the first criterion because it is a complete, measured fried rice recipe from plain rice, while A is too vague and incomplete. B also wins every later criterion clearly.
  - k1: B — B is a complete measured fried rice recipe; A is vague and lacks quantities and aromatics.
  - k2: B — B balances sauce, protein, vegetables, egg, and aromatics; A is flat soy-and-egg rice.
  - k3: B — B's salted-egg, prawn, and crust technique is a real upgrade; A is the basic formula.
  - k4: B — B gives exact amounts, heat levels, times, and order; A leaves amounts and heat vague.
  - k5: B — B has two specific variations and three tips aimed at separate, smoky, non-soggy rice; A's tips are generic.
- **hasil duel: NEW (avg margin +5.0)**

## Framing yang direplikasi (RULES.txt kit, dossier-view/v1)

- Contact sheet: cover di atas muat 768x480, sisanya sebaris di bawah di sel kecil (140px), tidak pernah diperbesar; satu JPEG per entry.
- Outline: outline.txt bila ada, else teks dossier.json dipotong ~3.500 karakter, else daftar file + deklarasi pertama.
- Duel: tanpa seri, margin 1-5, 2 panggilan (dua urutan), skor = rata-rata; kriteria pertama yang berbeda memutuskan kecuali kriteria berikut berbeda jauh lebih besar.

## Batasan jujur

- Model proxy (deepseek) seleranya BERBEDA dari juri asli (GLM-5.3-flash). Sim mengukur 'apakah revisi mengalahkan versi lama / referensi DI MATA MODEL INI', bukan rank asli.
- 4 anchor house tidak diketahui (screenshot/dossier mereka tidak tersedia), jadi tidak ada kalibrasi win rate absolut.
- Dinamika playoff/Swiss (Thankful: 3 game Swiss tidak cukup masuk playoff) tidak bisa disimulasikan dari duel.
- 1-2 duel per pasangan = sampel kecil; ulangi panel bila hasilnya split/imbang sebelum mengambil keputusan submit.
## Baca jujur (koordinator — WAJIB dibaca sebelum submit)

- Provider: **DeepSeek** (`deepseek/deepseek-v4.1-flash:free`, 6 panggilan, 16.511 token) — BUKAN Gemini primer. **Gemini gemini-3.5-flash 503** (no retry left) saat panel dijalankan. Per skill, DeepSeek adalah opini kedua/cadangan saat Gemini 429/503; kalibrasi TIDAK mentransfer 1:1 antar provider. Verdict DeepSeek ini adalah gerbang yang tersedia, bukan verdict Gemini.
- **Margin +5,0 vs REF-Donut-Pro TERINFLASI mismatch subjek dan TIDAK BOLEH dibaca sebagai "kita mengalahkan resep top":** referensi itu resep DONAT, jadi ia kalah k1 otomatis (brief k1: resep non-fried-rice kalah dari resep fried rice lengkap mana pun). Model juga memberi k2/k3/k5 ke NEW atas dasar subjek. Sinyal ini hanya mengonfirmasi k1 lengkap, bukan kekuatan vs resep fried rice top.
- **Sinyal bermakna #1: NEW vs OLD +2,0** (k1/k2, kedua urutan) — perbaikan fixer nyata dan terkonfirmasi model: telur kembali di langkah 5, minyak + jeruk nipis terdaftar, jumlah variasi eksak. Nuansa: di satu panggilan model memberi k2/k3 ke OLD karena "charred sweetcorn" — v2 sengaja menghapus "charred" (cacat tester #5: tanpa langkah menghanguskan). Trade-off yang diterima: kejujuran resep di atas satu kata rasa.
- **Sinyal bermakna #2: NEW vs baseline generik sesubjek +5,0** (semua kriteria, kedua urutan) — resep kita mengalahkan formula kecap-dan-telur generik secara telak, tepat seperti yang dituntut k3. Ini duel sesubjek yang paling informatif di panel ini.
- **Kekuatan resep kita vs resep fried rice top yang sesubjek TETAP BELUM teruji** (tidak ada referensi top fried rice terpublikasi; Donut Duel adalah bounty resep terdekat, dan itu donat). Kriteria terlemah menurut tester: k4 (panas langkah 2 + alat "press flat" masih mengandalkan konteks).
- Verdict panel: **WORTH SUBMIT, win rate 1,00** — lanjut ke repo/push/bundle/submit. Tidak ada putaran fixer tambahan (NEW mengalahkan OLD; cutoff R1 <12 jam).
