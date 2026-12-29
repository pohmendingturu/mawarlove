# Surat Cinta dengan Python → React + Three.js

Website interaktif: amplop 3D yang bisa dibuka, surat berbahasa Indonesia,
dan mawar dari partikel yang bisa merangkai atau menyebar saat diklik.

## Cara menjalankan

```bash
npm install
npm run dev
```

Lalu buka alamat yang muncul di terminal (biasanya http://localhost:5173).

## Build untuk produksi

```bash
npm run build
npm run preview
```

## Interaksi

1. Klik amplop untuk membukanya.
2. Klik surat atau tombol "Lihat mawar" untuk masuk ke adegan mawar.
3. Klik mawar untuk merangkai atau menyebarkan partikelnya.
4. Tombol "Kembali ke surat" untuk kembali.

## Struktur

- `src/App.jsx`: state tahap (tertutup, surat, mawar) dan UI.
- `src/Scene.jsx`: adegan Three.js (amplop, surat, hati, mawar partikel).
- `src/styles.css`: tampilan overlay.
