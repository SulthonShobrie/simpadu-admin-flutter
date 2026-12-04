# Simpadu Admin — Panel Admin Akademik (Flutter)

Aplikasi admin untuk mengelola data mahasiswa dan program studi pada sistem
akademik Simpadu. Terpisah dari aplikasi mahasiswa
([simpadu-mahasiswa-flutter](https://github.com/SulthonShobrie/simpadu-mahasiswa-flutter)), memakai kontrak API
yang sama. Data demonya dilayani mock lokal karena server aslinya sudah tidak
aktif.

> Proyek akademik (Project Based Learning).

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)

<p align="center">
  <img src="docs/screenshots/01-login.png" width="215">
  <img src="docs/screenshots/02-beranda.png" width="215">
  <img src="docs/screenshots/03-mahasiswa.png" width="215">
</p>

## Fitur

| Fitur | Keterangan |
|---|---|
| Login | Autentikasi admin via API, token Bearer disimpan di memory |
| Beranda admin | Ringkasan data |
| Daftar mahasiswa | Tabel data mahasiswa |
| Detail mahasiswa | Biodata, alamat, data orang tua/wali |
| Form tambah/edit | Validasi input sebelum kirim ke API |
| Program studi | Daftar prodi untuk relasi data mahasiswa |

## Stack

- **Flutter / Dart**, Material 3
- **Provider** — state global (`lib/providers/app_provider.dart`)
- **http** — request ke dua API (auth & data mahasiswa)
- **flutter_dotenv** — base URL per environment

## Menjalankan

Backend asli proyek ini sudah tidak aktif (server kelas sudah dimatikan), jadi
aplikasi default mengarah ke mock API `http://127.0.0.1:8874`:

```bash
python tools\mock_api.py   # terminal 1
flutter pub get && flutter run -d chrome   # terminal 2
```

Mock-nya ada di `tools/mock_api.py` — login menerima email & password apa saja.
Jalankan di Chrome karena mock mengirim header CORS.

Kalau mau menunjuk server lain, salin `.env.example` jadi `.env` lalu isi
`BASE_URL` dan `BASE_URL_MAHASISWA`.

Login mock menerima email & password apa saja. Lebih baik jalankan di Chrome
(`flutter run -d chrome`) karena mock mengirim header CORS.

## Catatan teknis

- Model `Mahasiswa`/`Prodi` punya parser defensif: field yang tidak dikirim API
  diisi nilai default, jadi UI tidak crash saat data tidak lengkap.
- `_safeListFromJson` menangani bentuk respons `{data: [...]}`, `{results: [...]}`,
  maupun list polos.
- `flutter analyze` bersih dari error (hanya info deprecation bawaan SDK).

## Lisensi

MIT - lihat [LICENSE](LICENSE). Proyek akademik, dipublikasikan sebagai portofolio.
