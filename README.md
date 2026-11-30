# 🚘 JZ-FleetPulse

### Pantau armada, bukan mantan. Yang satu perlu dilacak, yang satu biarkan bahagia. 😂

**JZ-FleetPulse** adalah sistem manajemen armada berbasis GPS yang dibangun di atas [Traccar](https://www.traccar.org/). Aplikasi ini membantu mengelola kendaraan, pengemudi, perjalanan, BBM, odometer, lokasi, perawatan, notifikasi, dan laporan dari satu dashboard.

**Self-hosted. Server milik sendiri. Data lebih terkendali.** Cocok untuk yang ingin mengelola armada tanpa harus menyewa platform fleet management pihak ketiga.

> ⚠️ README ini dibuat santai supaya enak dibaca. Tapi urusan server, password, firewall, dan database tetap serius, ya. Server boleh santai, security jangan ikut rebahan.

---

## 📌 Info singkat

| Item | Keterangan |
| --- | --- |
| Versi yang didokumentasikan | **v0.9.11** (26 November 2026) |
| Sistem operasi | Ubuntu Server 22.04 / 24.04 LTS, 64-bit |
| Kebutuhan awal | 2 vCPU dan 2 GB RAM untuk armada kecil |
| Portal FleetPulse | Port default **8090** |
| Web Traccar | Port default **8082** |
| Traccar Client | **5055/TCP** |
| Lisensi menurut dokumentasi upstream | GNU GPL v3 (GPL-3.0) |

Repository ini menyediakan arsip installer. Panduan instalasi dan konfigurasi lengkap dari pembuat upstream tersedia di [JZ-FleetPulse Installation & Configuration Guide](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/).

**Catatan versi:** detail di bawah mengacu pada bundle v0.9.11 yang ada di repository. Kalau nama bundle atau versi berubah, sesuaikan perintahnya. Jangan asal copy command versi lama, nanti servernya bisa ikut nostalgia.

## ✨ Fitur utama

- Dashboard armada dan pemantauan GPS secara langsung.
- Riwayat pergerakan dan playback perjalanan.
- Data kendaraan, pengemudi, departemen, serta riwayat penugasan driver.
- Permintaan perjalanan, persetujuan, penugasan kendaraan/driver, dan penyelesaian trip.
- Pencatatan pengisian BBM, bukti transaksi, harga BBM berdasarkan tanggal, serta estimasi/pemeriksaan konsumsi berdasarkan jarak GPS.
- Pencatatan odometer dan jarak tempuh.
- Geofence, lokasi/site perusahaan, dan catatan kunjungan.
- Jadwal perawatan kendaraan dan riwayat servis.
- Alert dari Traccar dan laporan operasional, termasuk ekspor CSV.
- Pengguna portal dengan peran Admin, Viewer, dan Support.
- Akses Android melalui Progressive Web App (PWA) yang menurut panduan upstream dapat dikemas menjadi APK menggunakan PWABuilder.
- Utilitas upgrade, backup, pemeriksaan kesehatan aplikasi, dan rollback.

## 🧰 Persiapan sebelum instalasi

Sebelum mulai, siapkan:

| Kebutuhan | Rekomendasi |
| --- | --- |
| OS | Ubuntu Server 22.04 atau 24.04 LTS 64-bit |
| CPU | Minimal rekomendasi upstream: 2 vCPU untuk armada kecil |
| RAM | Minimal rekomendasi upstream: 2 GB |
| Akses server | Root atau user yang punya hak `sudo` |
| Koneksi internet | Dibutuhkan saat instalasi |
| Domain | Dibutuhkan untuk skenario akses publik HTTPS yang dijelaskan di panduan upstream |

Kebutuhan resource bisa meningkat tergantung jumlah kendaraan, frekuensi kirim lokasi GPS, jumlah pengguna, dan lama penyimpanan data.

Traccar bisa dipasang oleh installer (jika belum terdeteksi) atau FleetPulse dapat dihubungkan ke server Traccar yang sudah tersedia.

### Sebelum lanjut, cek dulu

- Pastikan kamu punya akses SSH ke server.
- Pastikan server menggunakan Ubuntu versi yang didukung.
- Jika akan memakai domain, siapkan DNS A record yang mengarah ke IP publik server.
- Siapkan username dan password administrator yang kuat.
- Pastikan ada backup jika server sudah menjalankan layanan penting.

## 🚀 Instalasi

### 1. Update server Ubuntu

Login ke server melalui SSH, lalu jalankan:

```bash
sudo apt update
sudo apt -y upgrade
```

Opsional: atur zona waktu server. Contoh untuk WIB:

```bash
sudo timedatectl set-timezone Asia/Jakarta
timedatectl
```

Setelah upgrade sistem, reboot bila diperlukan:

```bash
sudo reboot
```

Tunggu server hidup kembali, lalu SSH lagi. Jangan panik kalau koneksi SSH terputus saat reboot. Memang begitu cara server bilang, “sebentar, aku mandi dulu.”

### 2. Download installer

Bundle v0.9.11 yang tersedia di repository:

```bash
cd /tmp
wget -O jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz \
  "https://github.com/rmdnl/JZ-FleetPulse/raw/refs/heads/main/jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz"
```

### 3. Ekstrak arsip

```bash
cd /tmp
tar xzf jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz
cd jz-fleetpulse-install_v0.9.11_20261126-1405
```

Pastikan file installer tersedia sebelum dijalankan:

```bash
ls -lah
```

### 4. Jalankan installer

```bash
sudo bash install.sh
```

Installer bersifat interaktif. Berdasarkan panduan upstream, kamu akan menemukan prompt terkait:

- Port portal FleetPulse.
- Username dan password administrator portal.
- Apakah Traccar perlu dipasang jika belum terdeteksi.
- URL Traccar dan kredensial koneksinya.

Default yang disebutkan dalam panduan adalah port portal **8090** dan web Traccar **8082**. Baca setiap prompt dan ikuti nilai yang ditampilkan installer. Prompt dapat berubah antarversi, jadi jangan mengandalkan screenshot atau catatan versi lain secara membabi buta.

🔐 **Penting:** simpan kredensial FleetPulse dan Traccar di tempat aman. Jangan commit password, token, atau isi file rahasia seperti `/etc/jz-fleetpulse.env` ke GitHub. Repository publik bukan brankas pribadi, bestie.

## 🎉 Setelah instalasi

Installer akan menampilkan alamat, service, dan lokasi file yang digunakan. Nilai default yang disebutkan panduan upstream:

| Komponen | Default |
| --- | --- |
| Portal FleetPulse | `http://IP-SERVER:8090` |
| Web Traccar | `http://IP-SERVER:8082` |
| Traccar Client | `5055/tcp` |
| Service portal | `jz-fleetpulse` |
| Service worker | `jz-fleetpulse-worker` |
| File environment | `/etc/jz-fleetpulse.env` |
| Data aplikasi | `/var/lib/jz-fleetpulse` |
| Backup upgrade | `/var/backups/jz-fleetpulse` |
| Log installer | `/var/log/jz-fleetpulse-install.log` |

Ini adalah nilai default yang didokumentasikan, bukan jaminan bahwa semua instalasi memakai konfigurasi yang sama. Cek output installer di server kamu.

### Cek service

```bash
sudo systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager
```

Pantau log portal secara langsung:

```bash
sudo journalctl -u jz-fleetpulse -f
```

### Cek endpoint kesehatan aplikasi

Jika portal memakai port default 8090, panduan upstream mendokumentasikan:

```bash
curl -fsS http://127.0.0.1:8090/healthz
curl -fsS http://127.0.0.1:8090/readyz
```

Endpoint readiness ditujukan untuk memeriksa kesiapan dependency, seperti database, koneksi Traccar, dan background worker.

Kalau service gagal, jangan langsung reinstall sambil berharap keajaiban. Cek status dan log dulu. Log biasanya lebih jujur daripada tebakan kita.

## 📍 Menghubungkan kendaraan atau GPS tracker

Alur umumnya seperti ini:

1. Login ke portal FleetPulse menggunakan akun administrator.
2. Buka web Traccar.
3. Tambahkan perangkat melalui **Settings → Devices**.
4. Masukkan IMEI atau identifier perangkat yang sesuai.
5. Atur GPS tracker agar mengirim data ke hostname/IP publik server dan port protokol Traccar yang sesuai.
6. Pastikan posisi perangkat sudah diterima Traccar.
7. Lengkapi data kendaraan, pengemudi, dan data operasional di FleetPulse.

### Tes awal menggunakan HP Android

Untuk pengujian awal, kamu bisa menggunakan aplikasi [Traccar Client](https://www.traccar.org/client/) di ponsel sebagai GPS tracker.

Panduan upstream menggunakan port **5055/TCP** untuk Traccar Client. Pastikan alamat server dan port di aplikasi sesuai dengan konfigurasi server.

Untuk perangkat GPS hardware, port bergantung pada protokol dan model perangkat. Contoh port yang disebut dalam panduan upstream antara lain GT06 **5023** dan Teltonika **5027**. Pastikan kembali port yang benar berdasarkan konfigurasi Traccar dan perangkatmu. Jangan membuka semua port hanya karena terlihat keren.

### Matikan registrasi publik Traccar

Setelah akun yang diperlukan dibuat, nonaktifkan pendaftaran pengguna publik di Traccar melalui **Settings → Server → Registration**. Tujuannya agar orang asing tidak bisa membuat akun sendiri di server GPS kamu.

## 🌐 Domain, firewall, dan HTTPS

Untuk penggunaan produksi, jangan mengekspos semua service langsung ke internet. Contoh di bawah memakai UFW dan subnet LAN `192.168.0.0/16`.

### Aturan firewall UFW

**Penting sebelum mengaktifkan UFW:**
- Pastikan kamu tahu IP/subnet asal koneksi SSH.
- Jika server berada di LAN dengan alamat `192.168.x.x`, aturan SSH dari subnet di bawah bisa digunakan.
- Jika server adalah VPS dan kamu mengaksesnya dari internet, **jangan mengandalkan aturan LAN ini**. Ganti subnet dengan IP publik administrator, misalnya `ADMIN_IP/32`, atau pastikan aturan SSH yang benar sudah dibuat sebelum menjalankan `ufw enable`.
- Salah konfigurasi firewall bisa memutus akses SSH. Kalau provider VPS menyediakan console/rescue, pastikan kamu tahu cara mengaksesnya.

Contoh untuk server yang hanya menerima akses administrasi dari jaringan `192.168.0.0/16`:

```bash
# SSH, web Traccar, dan portal FleetPulse hanya dari LAN
sudo ufw allow from 192.168.0.0/16 to any port 22 proto tcp
sudo ufw allow from 192.168.0.0/16 to any port 8082 proto tcp
sudo ufw allow from 192.168.0.0/16 to any port 8090 proto tcp

# HTTP dan HTTPS publik, hanya jika menggunakan domain/reverse proxy
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Traccar Client, jika memang digunakan
sudo ufw allow 5055/tcp

# Aktifkan firewall dan periksa aturan
sudo ufw enable
sudo ufw status
```

Kalau kamu memakai VPS dan SSH hanya boleh dari satu IP publik administrator, buat aturan SSH seperti ini **sebelum** mengaktifkan UFW (ganti alamat contoh):

```bash
sudo ufw allow from ADMIN_IP/32 to any port 22 proto tcp
```

Jangan menambahkan aturan `192.168.0.0/16` untuk server internet publik kecuali memang ada jaringan privat/VPN dengan subnet tersebut. Untuk akses Traccar dan FleetPulse, tentukan apakah port 8082/8090 hanya untuk LAN/VPN atau perlu dibuka publik. Dalam setup reverse proxy, praktik yang lebih aman adalah membatasi akses langsung ke port aplikasi dan Traccar, lalu melayani pengguna melalui HTTPS di port 443.

### Port yang perlu dipahami

| Port | Kegunaan | Saran akses |
| --- | --- | --- |
| 22/TCP | SSH administrasi | IP admin atau VPN saja |
| 80/TCP | HTTP dan validasi/redirect HTTPS | Publik jika memakai domain/Let's Encrypt |
| 443/TCP | HTTPS melalui Nginx | Publik jika portal diakses dari internet |
| 8082/TCP | Web Traccar | LAN/VPN atau IP admin saja |
| 8090/TCP | Portal FleetPulse | Sebaiknya melalui reverse proxy; batasi akses langsung |
| 5055/TCP | Traccar Client | Buka jika menggunakan Traccar Client |
| Port tracker lain | GPS hardware sesuai protokol | Buka hanya port/protokol perangkat yang digunakan |

Port perangkat GPS hardware bergantung pada protokol dan model tracker. Contoh port yang disebut dalam panduan upstream antara lain GT06 `5023` dan Teltonika `5027`. Verifikasi konfigurasi Traccar dan perangkat sebelum membuka port tersebut.

Untuk akses publik, arahkan DNS A record domain ke IP publik server. Ikuti konfigurasi Nginx dan HTTPS pada panduan upstream, termasuk proses sertifikat Let's Encrypt. Membuka port saja tidak otomatis membuat koneksi menjadi HTTPS, ya.

**Saran keamanan:** gunakan password unik dan kuat, perbarui Ubuntu secara berkala, batasi akses administratif, dan jangan pernah membagikan file environment yang berisi kredensial.

## 💾 Backup, upgrade, dan rollback

Panduan v0.9.11 menjelaskan utilitas `fleetpulse-upgrade` untuk pemeriksaan versi, health check, backup, daftar backup, dan rollback. Mekanisme upgrade yang didokumentasikan mencakup verifikasi checksum, backup sebelum deploy, restart service, health check, serta rollback otomatis jika proses gagal.

Perintah maintenance yang dicantumkan dalam panduan:

```bash
sudo fleetpulse-upgrade version
sudo fleetpulse-upgrade health
sudo fleetpulse-upgrade backup before-change
sudo fleetpulse-upgrade list
```

Untuk rollback:

```bash
sudo fleetpulse-upgrade rollback
```

Rollback ke ID backup tertentu sekaligus memulihkan database, sesuai panduan:

```bash
sudo fleetpulse-upgrade rollback <id> --with-db
```

Gunakan bundle upgrade dan prosedur yang tepat sesuai panduan upstream. **Jangan menganggap arsip installer awal otomatis merupakan bundle upgrade.**

### Lokasi backup

Backup FleetPulse didokumentasikan berada di:

```text
/var/backups/jz-fleetpulse
```

Database Traccar merupakan data terpisah. Jika memakai database embedded bawaan, panduan menyebut lokasi data Traccar:

```text
/opt/traccar/data
```

Jika menggunakan MySQL/PostgreSQL atau database eksternal lain, lakukan backup melalui mekanisme database tersebut.

Jangan hanya menyimpan backup di server yang sama. Kalau disk/server rusak, backup ikut tenggelam bersama kapalnya. Simpan salinan di lokasi lain dan uji proses restore secara berkala.

## 🧯 Troubleshooting

| Masalah | Hal yang perlu dicek |
| --- | --- |
| Portal tidak bisa dibuka | Status service, port yang digunakan, firewall, dan reverse proxy |
| Service FleetPulse gagal | Jalankan `systemctl status` dan periksa log dengan `journalctl` |
| Traccar tidak terkoneksi | Pastikan Traccar aktif, URL benar, dan kredensial di file environment sesuai |
| GPS tracker offline | Periksa IMEI/identifier, protokol, port, IP/domain, NAT/port forwarding, dan koneksi SIM |
| APT/dpkg terkunci | Tunggu proses update otomatis Ubuntu selesai. Jangan menghapus file lock package manager |
| Instalasi/dependency Python gagal | Periksa koneksi internet, DNS, dan log installer |
| Peta tidak tampil | Periksa koneksi browser ke penyedia map tile yang digunakan |

Perintah pemeriksaan yang berguna:

```bash
sudo systemctl status jz-fleetpulse jz-fleetpulse-worker --no-pager
sudo journalctl -u jz-fleetpulse -n 100 --no-pager
sudo journalctl -u jz-fleetpulse-worker -n 100 --no-pager
sudo tail -n 100 /var/log/jz-fleetpulse-install.log
```

Untuk instalasi Traccar dengan lokasi default, log tracker server disebut berada di:

```text
/opt/traccar/logs/tracker-server.log
```

Sebelum mengirim log untuk meminta bantuan, sensor password, token, alamat sensitif, dan informasi rahasia lainnya. Debugging boleh terbuka, kredensial jangan.

Untuk langkah bergambar dan troubleshooting lebih rinci, lihat [panduan instalasi upstream](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/).

## 📚 Referensi

- [Panduan instalasi, konfigurasi, dan Day One JZ-FleetPulse](https://aacable.wordpress.com/2026/11/14/jz-fleetpulse-installation-configuration-guide-traccar-ubuntu/)
- [Dokumentasi Traccar](https://www.traccar.org/documentation/)
- [Aplikasi Traccar Client](https://www.traccar.org/client/)

## ⚖️ Lisensi

Dokumentasi upstream menyatakan JZ-FleetPulse menggunakan **GNU General Public License v3 (GPL-3.0)**. Pastikan file `LICENSE` yang sesuai disertakan di repository agar pengguna dapat membaca ketentuan lisensinya. Komponen pihak ketiga yang ikut didistribusikan juga harus mematuhi lisensinya masing-masing.

---

<div align="center">

**Dibuat untuk membantu armada tetap terpantau dan operasional tetap waras.** 🛰️

*Dokumentasi ini mengacu pada panduan upstream v0.9.11 (26 November 2026). Perbarui nama bundle, versi, port, dan instruksi setiap kali ada rilis baru.*

</div>
