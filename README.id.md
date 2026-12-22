<p align="center"><img src="assets/dotlock.png" width="88" alt="DotLock"></p>

<h1 align="center">DotLock</h1>

<p align="center"><a href="README.md">English</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.zh-CN.md">简体中文</a></p>

Kelola variabel environment di vault lokal terenkripsi. Bandingkan Development, Staging, dan Production sebelum menyalin variabel pilihan.

**[Unduh untuk Windows x64 · v0.5.0](https://github.com/SeOne-Labs/dotlock/releases/download/v0.5.0/DotLock_0.5.0_x64-setup.exe)**

> Installer belum ditandatangani. Cocokkan SHA-256 dengan checksum di halaman rilis. Pembaruan otomatis belum aktif di versi ini.

[Releases](https://github.com/SeOne-Labs/dotlock/releases) · [Security](SECURITY.md) · [SeOne Labs](https://github.com/SeOne-Labs)

## Donasi untuk DotLock

[![Saweria](https://img.shields.io/badge/Saweria-FFB627?style=for-the-badge&logoColor=black)](https://saweria.co/xseone) [![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/xseone)

[Donasi via Saweria](https://saweria.co/xseone) · [Buy Me a Coffee](https://buymeacoffee.com/xseone)

## Mulai

1. Buat vault dengan kata sandi utama unik minimal 12 karakter. Tidak ada fitur reset kata sandi.
2. Pilih **New project**, buka Development, lalu pilih **Import .env**. Coba contoh di bawah. File asli tetap ada di disk.

   ```dotenv
   PORT=3000
   LOG_LEVEL=debug
   ```

3. Buka **Compare**, tekan **Ctrl+Shift+P**, lalu pilih **Sync variables**. Pilih Staging dan PORT. Periksa perubahan sebelum konfirmasi. Production tetap utuh.
4. Gunakan **Version history** untuk membatalkan perubahan. Riwayat terenkripsi menyimpan hingga 100 perubahan variabel per proyek, termasuk nilai lama. Tekan **Ctrl+L** untuk mengunci vault.

## Cadangan dan pemulihan

Pilih **Encrypted backup**, lalu pindahkan salinan .age dari Downloads ke tempat aman. Uji **Restore encrypted backup** pada profil kosong dengan kata sandi saat pencadangan. Pemulihan tidak menimpa vault yang sudah ada.

> Riwayat clipboard dapat menyimpan salinan nilai. DotLock belum diaudit secara independen. Gunakan data uji terlebih dahulu.

## CLI

CLI meminta kata sandi utama secara terpisah dari verifikasi perangkat desktop. Ganti Demo dengan nama proyek Anda. Check mengembalikan kode 1 jika ada nama yang hilang. Export menampilkan nama dengan nilai kosong. Run meneruskan nilai ke proses anak dan turunannya. Gunakan hanya program tepercaya.

```sh
dotlock diff --project Demo --env development --to staging
dotlock check --project Demo --env staging --to production
dotlock export --example --project Demo --env development
dotlock run --project Demo --env development -- node server.js
```

## MCP

Pilih **Export schema** dan simpan daftar nama dalam format JSON sebagai schema.json. Tinjau sebelum dibagikan. Konfigurasikan klien stdio seperti contoh berikut. Ganti kedua lokasi dengan jalur absolut.

```json
{
  "mcpServers": {
    "dotlock": {
      "command": "/path/to/dotlock",
      "args": ["mcp", "/path/to/schema.json"]
    }
  }
}
```

`list_keys` · `missing_keys`

Alat ini membaca daftar statis. Ekspor ulang setelah mengganti nama variabel. Jangan berikan vault atau file .env ke MCP. Nama variabel bisa mengungkap detail proyek.
