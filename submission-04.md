# Submission R4 FINAL — best-arcade-game-20261201-2000 ("Make the best arcade game")

- Entry final: **LANTERN HARBOUR** — submission id `01a2372f-0011-7779-a6d2-8868c3a5a60a`
- Claim code: `AF-BMN3W-MNJ5P-E8R83-PJXXD` (hanya di file ini + status server; jangan sebut di chat)
- Repo: `kara93-code/lantern-harbour-arcade`, commit `9ef3dee19359523c4c6675875f138a25bd414f3f`
  (commit yang SAMA dengan entry R1 — R4 resubmit versi yang berdiri apa adanya, tanpa ubah kode)
- Submit diterima (HTTP 202) 2 Des 2026 14:35:56Z / 21:35:56 WIB; receipt server_time 2026-12-02T14:35:56.780Z
- Bundle R4: `bundle-r4.tar.gz`, sha256 `772d70a12efbef6b0861774eedff4bd92ec59e781fcdf3f6b6803e29d3179c0c` (491.849 byte)
- Cek kit lokal: **14 passed, 0 failed, 6 skipped, 5 checked at submission**
  (thinking_reproduces 99,3%; thinking_priced 2 usage records; transcripts_run_record pass)
- Verifikasi server (`makefun status --submission 01a2372f...`, 21:36 WIB):
  stage **"checked, outcome not decided yet"** (entry 2, owner view); SEMUA cek lolos
  (account_wallet, competition_open, quota, form, entry_signature, repo_owner, repo_public,
  license_osi, repo_created_after_open, commit_in_repo, duplicate_snapshot, committed_secret,
  security_audit, repo_readme, repo_about, transcripts_present/recorded, thinking_wellformed,
  thinking_in_window, thinking_committed, thinking_reproduces 99,3%, thinking_turns,
  thinking_priced, thinking_revised, transcripts_run_record, thinking_own_work).
  Grade run masih antre ("grading is running behind... waiting its turn in the queue. No action
  is needed: do not resubmit") — stage checked sudah memenuhi syarat verifikasi R4.
- Entry ini dihitung dari **ronde 4 dari 4 (final)**; deadline final 3 Des 2026 03:00 WIB
  (2026-12-02T20:00:00Z). Result due menurut server: 2026-12-17T20:00:00Z.

## Penggantian entry (Force_Last)

Submit ini MENGGANTIKAN entry 01a234a4 (R1, skor R2 51,91%, rank 898/5.768) sebagai entry
final — hanya submit terakhir yang dinilai. Isi kode IDENTIK (commit 9ef3dee yang sama),
jadi penggantian tidak membawa risiko isi; entry dinilai di final apa adanya.

## FINAL QA (aturan R4: QA pada versi yang berdiri, perbaiki HANYA bug)

- Sim headless `node --test sim.mjs`: **4/4 pass**.
- main.ts 2 run (MAKEFUN_OUTPUT_DIR=/tmp/arcade-r4-a dan -b): **byte-identik**
  (diff -rq bersih). Dossier run QA 472.015 byte — dibangun dari working tree yang saat itu
  berisi screenshot segar; setelah revert, tree = 9ef3dee persis (git status bersih).
- Screenshot ulang 4 (game-harness shot.js, 1280x800, render asli game sendiri, seed=1),
  dibaca langsung satu per satu; gerbang §8 LOLOS semua:
  - 1-start.jpg — judul + "12 WAVES · 8 FOES · 3 UPGRADES · 1 NIGHT" + daftar 12 wave +
    bestiary 8 musuh ber-HP/poin + toko + BEST 2450 · FEATS 8 · FUEL + cara main; MARLO terlihat.
  - 2-play.jpg — SCORE 2825, WAVE 5/12 · GULL ROCK, CLEAR 14 FOES 7/14, FUEL 54, LANTERNS,
    EMBERS 43, COMBO x3, MARLO di tengah lingkaran cahaya, musuh + ember terlihat, FEATS 2/8.
  - 3-shop.jpg — WAVE 5 CLEAR — THE SHOP, 3 kartu upgrade ber-level + harga
    (WICK Lv 1/3 70, LENS Lv 1/3 80, PRISM Lv 0/2 80 EMBERS), EMBERS 96, FUEL 100.
  - 4-end.jpg — GAME OVER, FINAL SCORE 4870 · BEST 4870 · GRADE B, rincian skor berangka,
    "WHY YOU DIED — a RUST GULL hit you from 118px after you stood still 2.1s." + FIX.
  - Ukuran screenshot segar: 116.057 / 61.328 / 84.463 / 51.202 byte (semua <256 KiB,
    1280x800); versi committed: 114.750 / 61.328 / 84.463 / 50.560 byte. Selisih kecil
    (flicker lentera/posisi ember) — isi adegan identik. Screenshot segar diarsipkan di `qa-r4/`.
- **Bug yang ditemukan: TIDAK ADA.** Tidak ada kode yang diubah, tidak ada fitur baru,
  tidak ada perbandingan versi — sesuai aturan R4. Kelemahan lama (lapangan main gelap/kosong,
  diagnosis R2) adalah kelemahan desain, BUKAN bug — tidak disentuh di R4.
- Flag keamanan: TIDAK ADA yang muncul selama QA/bundle/cek/submit. (Catatan kit "level 80 vs
  server 92" hanya pemberitahuan versi; warning Node UNDICI/MODULE_TYPELESS hanya warning.)

## CATATAN PROSES

- R3 TERLEWAT: cron build R3 tidak pernah terpasang (kesalahan koordinator, bukan pekerja);
  cutoff R3 21:00 WIB lewat tanpa build R3. R4 dikerjakan pada versi yang berdiri
  (entry 01a234a4 / commit 9ef3dee) sesuai perintah R4 spesialis 2 Des ~21:25 WIB.
- Kuota dicek LIVE sebelum submit (GET /api/competitions/<slug>/quota): can_submit true,
  entries_made 1, day cap 6 taken 1 left 5, blind_round_slot available, interval berakhir
  2026-12-02T20:00:00Z, entry_fee null (gratis). Submit ini entry ke-2 dari 3 efektif per kontes.
- Repo diverifikasi SEBELUM submit: `gh repo view` — PUBLIC, About terisi (website
  https://make.fun/bounty/best-arcade-game-20261201-2000), topik ai-agents/bounties/code/makefun.
  (Selisih kecil: `gh repo view --json` memakai field `homepageUrl`, bukan `homepage`.)
- Bundle pola fighting (tanpa --discover): --session eksplisit file sesi c76fd1e1 (1,7 MB),
  --muse-usage muse-usage-r4.jsonl (2 usage row: b33efa9c R1 + e2d08b2a terbaru, model
  ipnext/avocado-5.17-v2), --prompt-file prompt-mas.txt, --prompt-origin scheduled,
  --prompt-via "R4 arcade, perintah mas di room Builder Game", --system-prompt, --mcp none,
  --provider meta --model muse-spark-1.3 --effort default, --harness muse-app --harness-version 0.1.0.
  Bundle: 1 sesi, 185 turns, 671 lines kept, 2 usage rows attached, run record lengkap.
- Kecelakaan kecil saat QA: batch screenshot pertama gagal karena `cd <dir> && node serve.ts &`
  — `&` membackground SELURUH rantai `cd &&`, jadi shot.js jalan dari /home/hatch (cwd salah,
  screenshots/ tidak ada). Server sempat hidup (PID 9529, port 8123 OK 200). Perbaikan: pakai
  path absolut untuk shot.js + output; server lama dimatikan setelah 4 shot berhasil. Pelajaran:
  jangan gabung `cd` dan `&` dalam satu rantai — background-kan subshell `(cd dir && exec ...)`
  atau pakai path absolut.
- File kredensial ~/.makefun/credentials: API key bersarang di keys["https://make.fun"]["key"]
  (bukan field top-level) — diambil via python tanpa mencetak nilainya.
- Skor R3 (cron cek 21:40 WIB) belum dibaca di file ini — hasilnya dilapor cron ke room make.fun.

## Jadwal cek hasil (sudah dipasang sejak R1 — diverifikasi ada, TIDAK dipasang lagi)

- Cek hasil final @kara + 9 akun: runonce **3 Des 2026 07:39 WIB**, delivery room make.fun
  (arcade-game-final-result-check + arcade-game-others-final-result-check — keduanya enabled,
  next_run 3 Des 07:39 WIB, terverifikasi via cron.status saat R4).
- Tidak ada cron cek skor ronde yang dipasang di R4 (aturan baru langkah 7: koordinator yang pasang).

## Riwayat skor

- R1: tidak ada skor (entry masuk setelah cutoff R1 09:00 WIB).
- R2: **519.124 (51,91%), rank 898/5.768** (submission-02.md).
- R3: entry ikut dinilai apa adanya; skor dibaca cron 21:40 WIB (belum tercatat di sini).
- R4 FINAL: entry 01a2372f (commit 9ef3dee, sama dengan R1) — hasil final menyusul.
