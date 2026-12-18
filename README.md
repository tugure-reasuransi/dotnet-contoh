# dotnet-contoh

Aplikasi contoh **ASP.NET Core .NET 10** yang sudah tersambung ke Autore
sebagai acuan tim yang mau pindah dari .NET Framework (net48/IIS) ke
container Linux.

## Isinya

| Berkas | Isi |
|---|---|
| `Program.cs` | Minimal API: `GET /` (sapaan) dan `GET /health` -> `{"status":"ok"}` |
| `Api.csproj` | Target `net10.0`, `Microsoft.NET.Sdk.Web` |
| `Dockerfile` | Multi-stage: `dotnet publish` di SDK 10.0, runtime `aspnet:10.0`, jalan sebagai `appuser` |
| `Jenkinsfile` | Pipeline Autore (10 gate), staging port 8302, production 8303 |
| `VERSION` | Versi aplikasi yang dibaca gerbang sebelum promosi production |

## Jalur di Autore

- Push ke `main` -> build -> deploy **staging** (`http://<host>:8302`)
- Rilis staging menunggu persetujuan QA, lalu promosi production oleh admin lain
- Rollback production selalu ke digest image staging yang disetujui

## Buat aplikasi baru dari contoh ini

1. Salin struktur `Program.cs`, `Api.csproj`, `Dockerfile`, dan `Jenkinsfile`.
2. Ganti nama assembly/namespace dan isi `Program.cs` (zona 3 bebas diubah,
   zona 1 kerangka server dan zona 2 `/health` jangan dihapus).
3. Daftarkan repo: `autore connect --repo <owner>/<repo> --stack dotnet`
   (atau `autore quick-start --stack dotnet` untuk repo baru).
4. Pastikan `ASPNETCORE_URLS` di Dockerfile cocok dengan `appPort` Jenkinsfile
   (contoh ini: 8080).

## Catatan migrasi dari net48

- .NET Framework (WebForms, MVC + IIS) butuh Windows; Autore hanya punya
  agent Jenkins Linux, jadi app harus jadi ASP.NET Core dulu.
- Ganti label `TargetFramework` ke `net10.0`, pindahkan controller/endpoint
  ke ASP.NET Core (`Program.cs` atau controller), lalu jalankan di container.
- Simpan connection string/secret di environment container, jangan di repo.
