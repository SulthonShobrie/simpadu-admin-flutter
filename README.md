# Simpadu Admin — Panel Admin Akademik (Flutter)

Aplikasi admin untuk mengelola data mahasiswa dan program studi pada sistem
akademik Simpadu. Terpisah dari aplikasi mahasiswa
([pbl-mahasiswa-kelompok-3](../pbl-mahasiswa-kelompok-3)), memakai API yang sama.

> Proyek akademik (Project Based Learning).

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)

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

```bash
flutter pub get
cp .env.example .env        # opsional
flutter run
```

Konfigurasi base URL (`lib/services/api_service.dart`). Default-nya mock lokal;
isi `.env` (tidak di-commit) untuk menunjuk server tim kalian:

```
BASE_URL=http://127.0.0.1:8874
BASE_URL_MAHASISWA=http://127.0.0.1:8874
```

### Demo tanpa server kampus

```bash
python ..\..\tools\mock_api.py   # http://127.0.0.1:8874
```

Lalu di `.env`:

```
BASE_URL=http://127.0.0.1:8874
BASE_URL_MAHASISWA=http://127.0.0.1:8874
```

Login mock menerima email & password apa saja. Lebih baik jalankan di Chrome
(`flutter run -d chrome`) karena mock mengirim header CORS.

## Catatan teknis

- Model `Mahasiswa`/`Prodi` punya parser defensif: field yang tidak dikirim API
  diisi nilai default, jadi UI tidak crash saat data tidak lengkap.
- `_safeListFromJson` menangani bentuk respons `{data: [...]}`, `{results: [...]}`,
  maupun list polos.
- `flutter analyze` bersih dari error (hanya info deprecation bawaan SDK).
