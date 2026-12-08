# DEPLOY GITHUB + VERCEL — Jalur Fallback (HANYA bila Netlify Drop gagal)

Website TIKTOK AUTOMATION: `index.html`, `terms.html`, `privacy.html` (statis
murni, CSS inline, tanpa JS eksternal, tanpa build step) + `vercel.json`.
File-file ini SAJA yang di-deploy. Jangan upload/publish apa pun sebelum
Netlify Drop dinyatakan gagal.

## Yang masih butuh Taylor (dicek di vault, keduanya BELUM tersimpan)

- Login GitHub — `credentials.list` untuk `github.com`: **kosong, tidak ada
  login tersimpan**.
- Login Vercel — `credentials.list` untuk `vercel.com`: **kosong, tidak ada
  login tersimpan**.

Kedua login itu harus disiapkan Taylor saat langkah di bawah dijalankan
(kartu aman / login di browser). Jangan tulis username/password/token apa
pun ke file, log, atau chat.

## Langkah 1 — Buat repo GitHub baru

1. Buka https://github.com/new (login GitHub Taylor).
2. Repository name: `tiktok-automation-website`
3. Visibility: **Public** (Vercel butuh repo yang bisa dibaca; GitHub Pages
   juga butuh Public untuk akun gratis).
4. Jangan centang "Add a README file" (README sudah ada di folder ini).
5. Klik **Create repository**.

## Langkah 2 — Push 4 file ke repo

Dari folder website ini di VM:

```bash
cd ~/workspace/goals/reverse-api-clients-for-tiktok-youtube-and-instagram/files/tiktok-automation-website/
git init
git add index.html terms.html privacy.html vercel.json README.md
git commit -m "TIKTOK AUTOMATION website: landing, Terms, Privacy"
git branch -M main
git remote add origin https://github.com/<username-github-taylor>/tiktok-automation-website.git
git push -u origin main
```

Ganti `<username-github-taylor>` dengan username GitHub Taylor yang benar.
Jangan push file lain dari workspace (terutama file kredensial/session).

## Langkah 3 — Import repo di Vercel

1. Buka https://vercel.com/new (login Vercel Taylor, hubungkan akun GitHub
   bila diminta).
2. Pilih repo `tiktok-automation-website` → **Import**.
3. Project settings — isi persis ini:
   - Framework Preset: **Other** (static, bukan Next.js/React).
   - Root Directory: `.` (titik, folder repo itu sendiri).
   - Build Command: **kosongkan** (tidak ada build — file HTML sudah jadi).
   - Output Directory: `.` (titik — Vercel menyajikan file statis dari root).
   - Install Command: kosongkan / biarkan default (tidak ada dependensi).
4. Klik **Deploy**. Tunggu sampai status "Ready".

## Langkah 4 — Verifikasi URL hasil deploy

Vercel memberi URL seperti `https://tiktok-automation-website.vercel.app`
(nama persisnya tampil di dashboard Vercel setelah deploy). Buka ketiganya
di browser dan pastikan semuanya memuat:

- `<BASE>/` → landing page TIKTOK AUTOMATION
- `<BASE>/terms.html` → Terms of Service
- `<BASE>/privacy.html` → Privacy Policy

`vercel.json` di repo berisi `{"cleanUrls": false}` supaya path
`/terms.html` dan `/privacy.html` tetap terbuka apa adanya, tidak
di-redirect ke `/terms` / `/privacy`.

## Langkah 5 — Tempel URL ke portal TikTok for Developers

Di App details app TIKTOK AUTOMATION, isi dengan SATU domain yang sama:

- Website URL: `<BASE>/`
- Terms of Service URL: `<BASE>/terms.html`
- Privacy Policy URL: `<BASE>/privacy.html`

Lalu **Save**. Jangan Submit for review — jalur yang dipakai adalah
Sandbox (target user akun TikTok Riris), bukan Production.

## Status

- [ ] Netlify Drop gagal (baru jalankan langkah ini bila gagal)
- [ ] Repo GitHub `tiktok-automation-website` dibuat
- [ ] 4 file ter-push (index.html, terms.html, privacy.html, vercel.json)
- [ ] Deploy Vercel "Ready", 3 URL terverifikasi memuat
- [ ] 3 URL ditempel ke portal TikTok + Save
