# Kelas Interaktif

Kumpulan kelas interaktif berupa HTML statis. Dipublikasikan lewat ftiuby.cloud
(website statis: `index.html` di folder utama, tanpa proses build).

```
kelas_interaktif/
├── index.html          # halaman depan, membaca kelas.json
├── kelas.json          # DAFTAR KELAS: edit di sini
├── kelas-iot/index.html
├── kelas-pcd/index.html
├── kelas-excel/index.html
├── kelas-administrasi/index.html
├── kelas-game-development/index.html
└── unduhan/            # zip praktikum, notebook, dsb.
```

## Menambah kelas baru

1. Taruh kelas baru di folder sendiri, misalnya `kelas-basis-data/index.html`.
2. Tambahkan entri di `kelas.json`:

```json
{
  "judul": "Basis Data",
  "kode": "TI60xxx",
  "deskripsi": "Kalimat singkat tentang isi kelas.",
  "url": "kelas-basis-data/",
  "label": "Pertemuan 1–4",
  "unduhan": [
    {"nama": "Modul praktikum", "url": "unduhan/modul_basis_data.zip"}
  ]
}
```

3. Commit dan push ke `main`.

Aturan nama folder: huruf kecil, angka, dan tanda hubung saja (`kelas-basis-data`), tanpa spasi.
`url` selalu diakhiri `/`.

Agar pembaruan tidak tertahan tinjauan admin ftiuby, jangan menambahkan `package.json`,
`Dockerfile`, file `.js` di folder utama, atau folder `scripts/`. JavaScript cukup ditulis
di dalam file HTML masing-masing kelas.

## Uji di komputer sendiri

```bash
python3 -m http.server 8080
# buka http://localhost:8080
```

## Catatan

- Semua kelas berjalan sepenuhnya di browser. Tidak ada database atau server aplikasi.
- Huruf dimuat dari Google Fonts; tanpa internet, web tetap berfungsi dengan huruf bawaan perangkat.
- Kemajuan belajar (tanda selesai) disimpan di browser masing-masing mahasiswa, tidak ke server.
- Foto yang diunggah di kelas Pengolahan Citra diolah di browser dan tidak dikirim ke server.
