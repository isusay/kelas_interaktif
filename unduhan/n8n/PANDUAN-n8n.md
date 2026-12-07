# Panduan n8n untuk Pelatihan Administrasi Perkantoran Digital

Server n8n: **https://n8n.uby.ac.id/**

Panduan ini untuk panitia atau admin (bagian A dan B) dan untuk peserta (bagian C dan D). File workflow `.json` diuji impor di n8n versi 2.49. Nama menu bisa sedikit berbeda di versi lain.

---

## A. Kredensial Google (sekali, oleh admin)

Tata cara bergambar ada di kelas interaktif: **Lampiran · Kredensial Google OAuth2 di n8n** (`kelas-administrasi/#sesi-11`).

Dipakai oleh node Gmail, Gmail Trigger, Google Drive, Google Sheets, dan Google Sheets Trigger.

1. Buka **console.cloud.google.com**, buat project baru, misalnya `n8n-pelatihan-tu`.
2. **APIs & Services → Library**, aktifkan: **Gmail API**, **Google Drive API**, **Google Sheets API**.
3. **APIs & Services → OAuth consent screen** (terbuka sebagai *Google Auth Platform*, klik *Get started*). Di menu **Branding → Authorized domains** tambahkan `uby.ac.id`.
   - Bila akun sekolah memakai Google Workspace (misalnya domain `sch.id`), pilih **Internal**.
   - Bila memakai akun Gmail biasa, pilih **External**. Tambahkan alamat email peserta di **Test users**.
     Pada status *Testing*, izin login Google kedaluwarsa setelah 7 hari. Ini cukup untuk pelatihan. Untuk pemakaian sungguhan, ajukan *Publish app*.
4. **Credentials → Create credentials → OAuth client ID**:
   - Application type: **Web application**
   - Authorized redirect URI: `https://n8n.uby.ac.id/rest/oauth2-credential/callback`
5. Catat **Client ID** dan **Client Secret**, lalu bagikan ke peserta lewat jalur yang aman. Jangan dibagikan di grup terbuka.

## B. Kredensial WhatsApp (sekali, oleh admin)

1. Buka **developers.facebook.com → My Apps → Create App**. Pilih jenis bisnis, lalu hubungkan ke **Meta business portfolio** sekolah.
2. Tambahkan produk **WhatsApp**.
3. Di **WhatsApp → API Setup**:
   - Gunakan **nomor uji** yang disediakan Meta.
   - Tambahkan nomor ponsel peserta sebagai penerima uji (*To*).
   - Catat **Phone number ID** dan **WhatsApp Business Account ID**.
4. Buat **access token**. Token sementara dari dasbor berlaku singkat. Untuk pemakaian terus-menerus, buat *System User* dengan token permanen di Business Settings.
5. Di **App settings → Basic**, catat **App ID** dan **App Secret**. Keduanya dipakai untuk WhatsApp Trigger.
6. Ajukan template di **WhatsApp Manager**, bahasa *Indonesian*, kategori *Utility*:

| Nama | Isi |
|---|---|
| `surat_masuk_baru` | Surat masuk baru di TU. Asal: {{1}} Perihal: {{2}} Silakan cek buku agenda untuk disposisi. |
| `pengingat_rapat` | Yth. Bapak/Ibu {{1}}, kami mengingatkan rapat orang tua siswa pada {{2}} di SMK Negeri Contoh. Terima kasih. |
| `pengingat_kegiatan` | Pengingat: {{1}} dijadwalkan besok, {{2}}. Mohon persiapannya. (Pesan otomatis TU) |

7. **Agar WhatsApp Trigger menerima pesan**, aplikasi Meta harus berlangganan (*subscribe*) ke WhatsApp Business Account. n8n mendaftarkan URL webhook saat workflow di-*Publish*, tetapi tidak melakukan langganan ini. Jalankan sekali dengan access token aplikasi yang sama:

```
curl -X POST "https://graph.facebook.com/v21.0/<WHATSAPP_BUSINESS_ACCOUNT_ID>/subscribed_apps" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

## B2. Kredensial Google Gemini (untuk sesi 10, nota ke buku kas)

1. Buka **aistudio.google.com**, masuk dengan akun Google, lalu pilih **Get API key → Create API key**.
2. Di n8n: **Credentials → Create → Google Gemini (PaLM) API**. Isi API Key, Host biarkan bawaan.
3. Di node **Baca nota (AI)**, pilih model Gemini jenis *Flash* dari daftar.
4. Perhatikan privasi. Pada kuota gratis Gemini API, Google memakai isi yang dikirim dan jawabannya untuk meningkatkan produknya. Setelah akun penagihan Cloud diaktifkan, pemakaian diperlakukan sebagai layanan berbayar. Kirim hanya dokumen yang aman, seperti nota belanja, dan jangan kirim KK, KTP, atau rapor.

## C. Membuat kredensial di n8n (peserta)

Buka **Credentials → Create credential**, lalu buat:

| Kredensial | Isi |
|---|---|
| Gmail OAuth2 API | Client ID dan Secret dari admin, lalu **Sign in with Google** dengan akun TU |
| Google Drive OAuth2 API | idem |
| Google Sheets OAuth2 API | idem |
| Google Sheets Trigger OAuth2 API | idem (khusus node Google Sheets Trigger, workflow 03) |
| WhatsApp API | Access Token, Business Account ID |
| WhatsApp OAuth API | Client ID = App ID, Client Secret = App Secret |
| Google Gemini (PaLM) API | API key dari aistudio.google.com |

## D. Mengimpor workflow

1. **Create workflow**, lalu pilih menu **⋯ → Import from File**. Pilih file `.json`. Cara lain: buka file dengan Notepad, salin seluruh isinya, lalu tempel (Ctrl+V) di kanvas.
2. Node dengan segitiga merah belum lengkap. Buka setiap node, lalu:
   - pilih kredensial;
   - pilih spreadsheet/sheet (Google Sheets) atau folder (Google Drive);
   - pilih **Sender Phone Number** (WhatsApp).
3. Baca catatan kuning di kanvas setiap workflow.
4. Uji dengan **Execute workflow**. Periksa OUTPUT setiap node.
5. Bila sudah benar, **Publish** (di versi lama: tombol *Active*).

| File | Isi | Sesi |
|---|---|---|
| `01-latihan-kenalan-n8n.json` | Data contoh → Edit Fields → If | 6 |
| `02-surat-masuk-otomatis.json` | Gmail → Drive → Buku agenda → balasan | 7 |
| `03-notifikasi-wa-surat-masuk.json` | Baris baru di agenda → WhatsApp kepala TU | 9 |
| `04-bot-wa-kata-kunci.json` | Pesan WA → Switch → balasan otomatis | 9 |
| `05-pengingat-kegiatan-terjadwal.json` | Setiap 07.00 → agenda kegiatan → pengingat WA | 9 |
| `06-nota-ke-buku-kas.json` | Formulir foto nota → Gemini → buku kas | 10 |
| `07-nota-lewat-whatsapp.json` | Foto nota via WhatsApp → Gemini → buku kas → balasan | 10 |

### Kolom spreadsheet yang dipakai

- **Buku agenda**, sheet *Surat Masuk*, baris 1: `Tanggal terima | Asal surat | Email pengirim | Perihal | Tautan file`. Kolom lain, misalnya No. agenda, Kode, dan Disposisi, boleh ditambahkan di sebelah kanan.
- **Buku kas**, baris 1: `Tanggal nota | Toko | Nomor nota | Rincian | Total | Sumber dana | Dicatat oleh | Status`.
- **Agenda kegiatan**: `kegiatan | tanggal | pj | hp`.
  Tulis tanggal sebagai teks `2026-12-02`, dan nomor HP diawali `62`.

## E. Masalah yang sering muncul

| Pesan / gejala | Penyebab | Perbaikan |
|---|---|---|
| `expects ... binary file 'data', but none was found` | Nama data biner Gmail adalah `attachment_0` | Input Data Field Name: `attachment_0`; di Gmail Trigger matikan Simplify dan nyalakan Download Attachments |
| Hasil ekspresi kosong | Nama field salah ketik atau beda huruf besar-kecil | Seret field dari panel INPUT |
| `Cannot read properties of undefined` | `$json` berisi output node sebelumnya, bukan Gmail Trigger | Pakai `$('Gmail Trigger').item.json...` |
| WhatsApp `(#131047) Re-engagement message` | Lebih dari 24 jam sejak pesan terakhir penerima | Gunakan Send Template |
| WhatsApp `(#131030)` atau nomor ditolak | Nomor belum terdaftar sebagai penerima uji, atau formatnya salah | Daftarkan di API Setup; format `62…` tanpa + dan spasi |
| WhatsApp Trigger tidak pernah jalan | Aplikasi belum *subscribe* ke WABA, atau workflow belum di-Publish | Lihat B.7, lalu Publish |
| Login Google gagal setelah seminggu | OAuth consent screen masih *Testing* (External) | Login ulang, atau Publish app / gunakan Internal |
| `Unexpected token` di Rapikan JSON | AI membungkus jawaban dengan ```json | Pakai `.replace(/```json\|```/g, '').trim()` sebelum `JSON.parse` |
| Binary 'data' tidak ditemukan di node Gemini | Nama data biner dari formulir adalah `Foto_nota` | Isi Input Data Field Name: `Foto_nota` |
| Gemini error: binary 'data' tidak ada (varian WhatsApp) | Node WhatsApp *Media → Download* hanya memberi URL | Tambahkan HTTP Request: URL `{{ $json.url }}`, kredensial WhatsApp API, Response Format **File** |
| HTTP Request ke URL media gagal (401/404) | URL media kedaluwarsa atau kredensial salah | Unduh langsung di workflow yang sama; pakai kredensial WhatsApp API |
| Pengingat terkirim jam yang salah | Zona waktu | Workflow → Settings → Timezone: Asia/Jakarta |

## Keamanan

- Kredensial dan token hanya disimpan di menu **Credentials** n8n. Jangan ditulis di node, dokumen, atau tangkapan layar.
- Kirim WhatsApp hanya ke orang yang setuju dihubungi (opt-in). Perhatikan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.
- Hindari layanan WhatsApp tidak resmi berbasis pindai kode QR, karena nomor bisa diblokir.
