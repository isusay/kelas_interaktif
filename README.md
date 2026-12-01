# Kelas Interaktif

Kumpulan kelas interaktif statis (HTML) yang disajikan oleh nginx, siap di-deploy di Dokploy.

```
kelas-interaktif/
├── Dockerfile          # nginx:alpine + isi folder site/
├── nginx.conf          # cache, gzip, /healthz
└── site/
    ├── index.html      # halaman depan, membaca kelas.json
    ├── kelas.json      # DAFTAR KELAS: edit di sini
    ├── kelas-iot/index.html
    ├── kelas-pcd/index.html
    └── unduhan/        # zip praktikum, notebook, dsb.
```

## Deploy di Dokploy

1. Simpan folder ini di repository Git (GitHub, GitLab, Gitea, atau lainnya).
2. Di Dokploy: **Create Project → Create Service → Application**.
3. Sambungkan repository dan branch-nya.
4. **Build Type: Dockerfile**, Docker file `Dockerfile`, build path `/`.
5. Buka tab **Domains**, tambahkan domain (misalnya `kelas.kampus.ac.id`), **container port 80**, aktifkan HTTPS (Let's Encrypt).
6. Tekan **Deploy**. Aktifkan auto deploy agar setiap push ke branch langsung memperbarui situs.

Cek setelah deploy: `https://domain-anda/healthz` harus menjawab `ok`.

## Menambah kelas baru

1. Taruh kelas baru di folder sendiri, misalnya `site/kelas-basis-data/index.html`.
2. Tambahkan entri di `site/kelas.json`:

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

3. Commit dan push. Dokploy membangun ulang dan halaman depan otomatis menampilkan kelas baru.

Aturan nama folder: huruf kecil, angka, dan tanda hubung saja (`kelas-basis-data`), tanpa spasi.
`url` selalu diakhiri `/`.

## Uji di komputer sendiri

```bash
docker build -t kelas-interaktif .
docker run --rm -p 8080:80 kelas-interaktif
# buka http://localhost:8080
```

Tanpa Docker: `cd site && python3 -m http.server 8080`.

## Catatan

- Semua kelas berjalan sepenuhnya di browser. Tidak ada database atau server aplikasi.
- Huruf dimuat dari Google Fonts; tanpa internet, web tetap berfungsi dengan huruf bawaan perangkat.
- Kemajuan belajar (tanda selesai) disimpan di browser masing-masing mahasiswa, tidak ke server.
- Foto yang diunggah di kelas Pengolahan Citra diolah di browser dan tidak dikirim ke server.
