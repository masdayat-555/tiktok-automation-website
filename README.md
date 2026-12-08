# TIKTOK AUTOMATION — Website (3 halaman statis)

Website sederhana untuk app TikTok Developer "TIKTOK AUTOMATION".
Taylor tidak punya website, dan TikTok mewajibkan Website URL + Terms of
Service URL + Privacy Policy URL — ketiganya harus satu domain yang sama.

## File

- `index.html` — landing page app (nama, deskripsi, fitur Login Kit +
  Content Posting API mode inbox, kontak noobstank555@gmail.com,
  link ke Terms dan Privacy)
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy

Semua halaman: HTML statis murni, tanpa JS eksternal, tanpa kredensial /
token / nilai rahasia apa pun, bahasa Inggris.

## Cara publish tercepat (pilih satu)

### Opsi A — Google Sites (paling cepat, tanpa akun baru)
1. Buka sites.google.com, buat site baru.
2. Buat 3 halaman: Home, Terms of Service, Privacy Policy.
3. Copy-paste isi dari `index.html`, `terms.html`, `privacy.html`
   (teksnya saja) ke masing-masing halaman.
4. Publish. URL yang dihasilkan, misal
   `https://sites.google.com/view/tiktok-automation` — pakai domain
   itu untuk ketiga URL di portal TikTok.

### Opsi B — GitHub Pages (upload 3 file, gratis)
1. Buat repo publik baru di GitHub, upload ketiga file ini ke root repo.
2. Settings → Pages → Source: Deploy from a branch → branch main.
3. URL yang dihasilkan, misal `https://<username>.github.io/<repo>/`
   — pakai domain itu untuk ketiga URL di portal TikTok.

### Opsi C — Netlify Drop (drag-and-drop, gratis)
1. Buka app.netlify.com/drop, drag folder berisi ketiga file ini.
2. Netlify memberi URL, misal `https://tiktok-automation-xxxx.netlify.app`
   — pakai domain itu untuk ketiga URL di portal TikTok.

## URL yang dipakai di portal TikTok (ketiganya satu domain)

Ganti `<BASE>` dengan domain hasil publish di atas:

- Website URL: `<BASE>/` (atau `<BASE>/index.html`)
- Terms of Service URL: `<BASE>/terms.html`
- Privacy Policy URL: `<BASE>/privacy.html`

## Teks yang sudah disiapkan untuk portal TikTok

### Description (max 120 karakter)
> Tool automation untuk mengunggah draft video ke inbox TikTok, lalu
> kreator menyelesaikan dan memposting manual dari aplikasi TikTok.

### App review — penjelasan alur (max 1000 karakter)
> User login via Login Kit, lalu memilih video dari tool kami. Tool
> memanggil Content Posting API mode inbox (scope video.upload) untuk
> mengirim video sebagai draft ke inbox TikTok user. User membuka
> aplikasi TikTok, mengedit judul dan privasi, lalu memposting manual.
> Scope user.info.basic dipakai untuk menampilkan nama akun yang
> terhubung.

## Catatan

- Jangan submit app untuk review Production: app ini tool automation
  pribadi, bukan app publik, dan Direct Post untuk akun sendiri tidak
  dapat diterima TikTok. Jalur yang dipakai adalah Sandbox (target user
  akun TikTok Riris) + mode inbox/draft.
- Setelah publish, isi ketiga URL di atas di portal TikTok
  (App details → Website URL / Terms of Service URL / Privacy Policy
  URL), lalu klik Save.
