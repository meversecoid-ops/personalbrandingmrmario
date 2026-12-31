# Mario Matt — Personal Branding DNA 2027

Dashboard monitoring & master brand guideline interaktif.
**Satu file HTML**, tanpa dependency eksternal, siap dihosting di GitHub Pages.

> GROW WITHOUT AGE LIMITS. — Entrepreneur. Family Man. Growth Enthusiast.

---

## Isi

| File | Keterangan |
|---|---|
| `index.html` | Seluruh dashboard (HTML + CSS + JS dalam satu file) |
| `README.md` | Panduan deploy ini |

## Fitur

- **5 bottom tab** (mobile friendly, aman untuk iPhone notch / safe-area): DNA · Konten · Visual · Tracker · Eksekusi
- **Seluruh 15 section PDF + Creative Reference Library** masuk sebagai guideline
- **Progress ring** di header = total penyelesaian seluruh checklist guideline
- **Checklist interaktif**: Thumbnail Quality (5), Production Standards (6), Roadmap 90 hari (16 milestone), Creative Team Checklist (12)
- **My Growth Tracker**: 5 area harian, mood rating, 3 pertanyaan refleksi, weekly review, day-streak, grafik 7 hari terakhir
- **KPI log mingguan** (10 metrik) tersimpan otomatis
- **Pillar switcher** — porsi, core message, focus, contoh judul, visual & editing signature per pilar
- **Palette swatch** — ketuk untuk menyalin HEX
- **Pencarian** seluruh guideline (ikon 🔍 di header)
- Semua isian tersimpan di `localStorage` perangkat (tidak ada server, tidak ada data keluar)
- Siap **print / export PDF** (semua tab & accordion terbuka otomatis saat dicetak)

## Palet

| Warna | HEX | Peran di dashboard |
|---|---|---|
| Dark Brown | `#3B2A1D` / `#2B1D13` | Header, bottom nav, panel gelap |
| Beige | `#F7F1E7` / `#F1E8D9` / `#E4D7C1` | Canvas, tabel, aksen |
| White | `#FFFFFF` | Kartu konten |
| Muted Gold | `#C5A46D` | Aksen, highlight, progress |

Master palette brand asli (Deep Charcoal, Warm Cream, Muted Gold, Soft White, Dark Ink) tetap ditampilkan utuh di tab **Visual → Section 05**.

---

## Cara deploy ke GitHub Pages

### Opsi A — Lewat web (tanpa Git)

1. Buat repository baru di GitHub, misal `mariomatt-dna-2027` (Public).
2. Klik **Add file → Upload files**, unggah `index.html` dan `README.md`, lalu **Commit changes**.
3. Masuk ke **Settings → Pages**.
4. Bagian *Build and deployment* → **Source: Deploy from a branch**, **Branch: `main` / `(root)`** → **Save**.
5. Tunggu 1–2 menit. Alamat dashboard:
   `https://<username>.github.io/mariomatt-dna-2027/`

### Opsi B — Lewat Git

```bash
git init
git add .
git commit -m "Mario Matt Personal Branding DNA 2027 dashboard"
git branch -M main
git remote add origin https://github.com/<username>/mariomatt-dna-2027.git
git push -u origin main
```

Lalu aktifkan **Settings → Pages** seperti langkah 3–5 di atas.

### Tips

- Ingin alamat `https://<username>.github.io/` (tanpa sub-folder)? Beri nama repo persis `<username>.github.io`.
- Tambahkan ke Home Screen ponsel (Share → *Add to Home Screen*) agar terasa seperti aplikasi.
- Domain sendiri: **Settings → Pages → Custom domain**.

## Catatan

- Data checklist, tracker, dan KPI disimpan **lokal per perangkat/browser**. Membuka dari HP dan laptop = data terpisah. Bersihkan lewat *Clear site data* di browser.
- Tidak ada backend, analytics, atau pengiriman data ke luar.

---

MARIO MATT / Growing People, Building Business.
