# Catur Marga LMS — Frontend

Frontend aplikasi Learning Management System dengan sistem penilaian holistik berbasis Catur Marga Yoga untuk Pendidikan Agama Hindu.

## Struktur

- `index.html` — Landing page
- `dosen/kelola-pertemuan.html` — Portal dosen untuk mengelola pertemuan & video
- `mahasiswa/pertemuan.html` — Portal mahasiswa untuk aktivitas & pembelajaran
- `vercel.json` — Konfigurasi Vercel deployment

## Deploy ke Vercel

1. Push repository ke GitHub
2. Buka https://vercel.com/new
3. Import repository ini
4. Deploy otomatis ✓

## Features

- ✅ Landing page responsif
- ✅ Portal dosen: Edit topik, embed video YouTube, set bobot Catur Marga
- ✅ Portal mahasiswa: Checklist aktivitas per marga, video player, progress tracking
- ✅ LocalStorage persistence untuk sinkronisasi dosen-mahasiswa
- ✅ Responsive design untuk mobile & desktop

## URL Deployment

- **Landing**: https://catur-marga-frontend.vercel.app
- **Dosen**: https://catur-marga-frontend.vercel.app/dosen/kelola-pertemuan.html
- **Mahasiswa**: https://catur-marga-frontend.vercel.app/mahasiswa/pertemuan.html

## Tech Stack

- Pure HTML5
- CSS3 (Flexbox, Grid)
- Vanilla JavaScript
- localStorage API
- YouTube Embed API

## Backend Integration

Frontend terhubung ke backend di:
```
https://catur-marga-backend-production.up.railway.app/api
```

Bisa diubah di konsol browser:
```javascript
localStorage.setItem('apiUrl', 'https://your-api-url.com')
```

## License

MIT
