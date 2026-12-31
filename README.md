# MATRIS — Official Releases

Repository ini khusus berisi **file installer resmi MATRIS** untuk **Windows** dan **macOS** (tanpa source code), serta menjadi endpoint fitur **Cek Pembaruan (Check for Updates)** bawaan di dalam aplikasi MATRIS.

## Download & Instalasi

### macOS (Apple Silicon M1–M4) — Tanpa Popup Gatekeeper (Disarankan)
Buka **Terminal** di Mac, lalu tempel & jalankan 1 baris perintah ini:

```bash
curl -fsSL https://github.com/yasykurys-coder/matris-releases/releases/latest/download/install-mac.sh | bash
```

Atau unduh manual dari halaman **[Releases → Latest](https://github.com/yasykurys-coder/matris-releases/releases/latest)** (`MATRIS-x.x.x-Installer.pkg` / `MATRIS-x.x.x-arm64.dmg`). Jika muncul peringatan *"Apple could not verify"*, klik **Done → System Settings → Privacy & Security → Open Anyway**.

### Windows (64-bit)
Unduh dan jalankan `MATRIS-Setup-x.x.x.exe` dari halaman **[Releases → Latest](https://github.com/yasykurys-coder/matris-releases/releases/latest)** (otomatis menimpa versi lama).

## Fitur Utama
- 100% Offline Desktop Studio (DTF Halftone 300 DPI, Sablon Manual Pisah Warna, Editor Gambar, Penyusun Roll DTF)
- Akselerasi GPU penuh (**WebGPU AI** `RMBG-1.4 FP16` + `Swin2SR-x2`, **WebGL2** CMYK/Halftone/Sablon)
- Sistem **Check for Updates** bawaan dengan verifikasi **SHA-256** (di macOS langsung mengganti `MATRIS.app` di dalam aplikasi tanpa popup `.pkg` lagi)

---
*Crafted for Yasykury Sulistyo & Aulia Millatina Tasya.*
