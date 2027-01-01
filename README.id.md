<p align="center"><img src="assets/logo.png" alt="Flyght" width="72"></p>
<h1 align="center">Flyght SCADA untuk Windows</h1>
<p align="center">SCADA, OEE, dan pemeliharaan dalam satu program, di jaringan Anda sendiri.<br>
<a href="https://flyghtstack.com/id/download"><b>Unduh</b></a> · <a href="https://flyghtstack.com/id/products/scada">SCADA</a> · <a href="https://flyghtstack.com/id/products/oee">OEE</a> · <a href="https://flyghtstack.com/id/products/cmms">CMMS</a> · <a href="README.md">English</a></p>

![Lini produksi dalam 3D beserta nilainya](assets/scada-line.webp)

Repositori ini berisi **installer** Flyght SCADA, satu rilis untuk setiap versi. Tidak ada kode sumber di sini.

> **Versi uji pertama sudah terbit: 0.1.0-alpha.1.** Unduh di [halaman unduhan](https://flyghtstack.com/id/download) atau di [Releases](../../releases). Hanya untuk pengujian, dan belum dicoba dengan controller sungguhan.

## Fungsinya

| | |
|---|---|
| **SCADA** | Membaca controller dan menampilkan setiap lini di satu layar, 2D atau 3D, dengan alarm dan riwayat |
| **OEE** | Ketersediaan, kinerja, dan kualitas per shift, produk, dan lini, beserta alasan setiap henti |
| **CMMS** | Perintah kerja, pemeliharaan terencana, dan suku cadang |
| **Dasbor IoT** | Perangkat pabrik di jendelanya sendiri |

Berjalan tanpa internet. Interlock dan emergency stop tetap di PLC Anda: Flyght bukan sistem keselamatan.

## Pilih berkas

| Berkas | Untuk |
|---|---|
| `FlyghtSetup-<versi>.exe` | Satu komputer. Bertanya komputer itu untuk apa, lalu memasang yang perlu saja |
| `flyght-desktop-<versi>-win-x64.msi` | Banyak komputer, dipasang tim IT tanpa pertanyaan |
| `SHA256SUMS` | Memeriksa bahwa berkas diterima utuh |
| `SBOM.spdx.json` | Semua pustaka di dalamnya beserta versinya |

Butuh Windows 10 64-bit (1809) atau lebih baru, dan hak administrator untuk memasang.

## Alpha, beta, dan stable

| Channel | Untuk |
|---|---|
| **Alpha** | Mencoba hal baru. Semuanya bisa berubah, dan data mungkin tidak terbawa |
| **Beta** | Pabrik terpilih, di komputer di samping produksi |
| **Stable** | Semua pabrik |

**Jangan jalankan produksi dengan alpha atau beta.** Program yang terpasang hanya melihat channel-nya sendiri dan tidak pernah pindah sendiri ke yang kurang matang.

## Periksa berkas

Di PowerShell, di folder unduhan:

```powershell
(Get-FileHash .\FlyghtSetup-<versi>.exe -Algorithm SHA256).Hash.ToLower()
Select-String FlyghtSetup .\SHA256SUMS
```

Keduanya harus menampilkan 64 karakter yang sama. Program memeriksa sendiri tanda tangan setiap pembaruan sebelum memasangnya.

Versi alpha belum ditandatangani untuk Windows, jadi Windows bisa menyebut penerbitnya tidak dikenal. Ambil berkas hanya dari sini atau dari flyghtstack.com, lalu periksa seperti di atas.

## Bantuan

Tulis lewat [formulir kontak](https://flyghtstack.com/id/contact). Untuk celah keamanan, baca [SECURITY.md](SECURITY.md).

© Flyght Teknologi Indonesia. Hak cipta dilindungi, lihat [LICENSE](LICENSE.md).
