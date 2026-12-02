# OpenBekenFirmware — Sonoff WS01TPF-E (BK7238 + BL0937)

Fork **standalone** dari [`openshwprojects/OpenBK7231T_App`](https://github.com/openshwprojects/OpenBK7231T_App) untuk membangun dan menguji firmware **OpenBK7238** pada **Sonoff WS01TPF-E (Orb Socket)** secara mandiri, terpisah dari ekosistem MQTT/mTLS SpartaEnergy.

## Konfigurasi Build Aktif
- **Target Chip:** `OpenBK7238` (`PLATFORM_BK7238` / `PLATFORM_BEKEN`)
- **Sensor Metering:** `#define ENABLE_DRIVER_BL0937 1` aktif di `src/obk_config.h`
- **Otomatisasi Build:** `.github/workflows/build_bk7238.yml` (berjalan tiap `push` ke `main` atau via `workflow_dispatch`)

## Output Binary (2M vs 4M)
Setiap workflow build menghasilkan dua paket artifact terpisah:
1. **`OpenBK7238_2M_<version>`** — untuk modul BK7238 dengan flash **2 MB** (standar BK7238).
2. **`OpenBK7238_4M_<version>`** — untuk modul BK7238/Sonoff Matter varian flash **4 MB** (`FLASH_SIZE=4M`, menyesuaikan letak partisi OTA, config, dan kalibrasi RF).

Di dalam masing-masing artifact terdapat:
- **`*_QIO_*.bin`** — Full flash image (QIO) untuk flashing awal via UART (**wajib backup 2 MB / 4 MB asli terlebih dahulu** agar partisi kalibrasi Wi-Fi/RF tetap aman).
- **`*_UA_*.bin`** — User Application saja (berguna jika flashing UART perlu mempertahankan bootloader pabrik).
- **`*.rbl`** — Firmware update OTA via Web UI OpenBeken (setelah OpenBeken sukses terpasang di device, update selanjutnya cukup lewat browser tanpa UART).
- **`*.bin`** — Raw application binary.
- **`SHA256SUMS.txt`** — Checksum verifikasi file hasil build.

## Cara Mengunduh Hasil Build GitHub Actions
- **Via Browser:** Buka tab **Actions** pada repo GitHub `rohidfkra777/OpenBekenFirmware` → pilih run **`Build OpenBK7238 (WS01TPF-E)`** → unduh artifact `OpenBK7238_2M_...` atau `OpenBK7238_4M_...` di bagian bawah halaman.
- **Via GitHub CLI:**
  ```powershell
  gh run download -R rohidfkra777/OpenBekenFirmware -D .\dist_artifacts
  ```

## Pengingat Keselamatan Flashing UART (Wajib!)
- **DILARANG keras menyambungkan adaptor USB-to-TTL saat unit WS01TPF-E tercolok ke listrik PLN AC 220V!** Sirkuit pengukur daya BL0937 tidak terisolasi (*non-isolated*) dari jalur AC — menyambungkan PC/laptop saat terhubung ke listrik PLN berisiko merusak perangkat dan membahayakan keselamatan.
- Selalu lepas total dari listrik PLN, suplai murni dengan sumber **3.3V DC yang stabil** ke PCB (`TX1`, `RX1`, `GND`, `3.3V`, `CEN`), dan **backup full flash asli** sebelum menulis firmware baru.
