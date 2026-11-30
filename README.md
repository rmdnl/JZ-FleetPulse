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
| CPU / RAM | Minimum 2 vCPU / 2 GB RAM; rekomendasi 4 vCPU / 4 GB RAM |
| Portal FleetPulse | Port default **8090** |
| Web Traccar | Port default **8082** |
| Traccar Client | **5055/TCP** |
| Penyimpanan | Minimum 20 GB; rekomendasi 40 GB atau lebih untuk histori GPS |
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

Traccar bisa dipasang oleh installer (jika belum terdeteksi) atau FleetPulse dapat dihubungkan ke server Traccar yang sudah tersedia. Gunakan instalasi Ubuntu yang bersih bila memungkinkan, siapkan IP statis atau hostname publik untuk tracker, dan pastikan port yang dibutuhkan tidak bentrok dengan layanan lain.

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

Atur zona waktu sesuai lokasi operasional agar log dan laporan konsisten. Contoh untuk WIB:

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

Verifikasi integritas arsip sebelum diekstrak:

```bash
sha256sum jz-fleetpulse-install_v0.9.11_20261126-1405.tar.gz
```

Hash SHA-256 yang dicantumkan pada pengumuman upstream v0.9.11:

```text
2935d73b58d405555cc9ce87760f02b9d348e229a855eda0873d978c7be74289
```

Pastikan hasil hash cocok. Jika berbeda, jangan lanjut ekstrak atau jalankan installer. Unduh ulang bundle dari sumber rilis yang tepercaya.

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

Installer bersifat interaktif. Berdasarkan panduan upstream, installer memeriksa versi Ubuntu, port yang sedang dipakai, dan instalasi yang sudah ada; memasang dependency sistem (Python, venv, curl, unzip); dapat memasang Traccar; membuat user service khusus `jzfleet`; memasang portal ke `/opt/jz-fleetpulse` dengan virtual environment Python; membuat `/etc/jz-fleetpulse.env` dengan permission privat; membuat service systemd; menjalankan health check; dan memasang utilitas `fleetpulse-upgrade`.

Kamu akan menemukan prompt terkait:

- Port portal FleetPulse.
- Username dan password administrator portal.
- Apakah Traccar perlu dipasang jika belum terdeteksi.
- URL Traccar dan kredensial koneksinya.

Default yang disebutkan dalam panduan adalah port portal **8090**, username admin portal **fleetadmin**, URL Traccar lokal **http://127.0.0.1:8082**, dan email admin Traccar **admin@fleet.local**. Password diisi sendiri saat instalasi. Jika Traccar sudah ada, gunakan URL dan akun yang memiliki akses melihat seluruh kendaraan. Installer tidak menimpa instalasi FleetPulse yang sudah ada. Baca setiap prompt dan ikuti nilai yang ditampilkan installer.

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

### Login pertama kali

Buka portal di `http://IP-SERVER:8090`, lalu login dengan username dan password portal yang kamu buat saat instalasi. Dashboard yang masih kosong pada awal instalasi itu normal. Kendaraan akan muncul setelah Traccar menerima posisi GPS pertama. Indikator **Traccar Connected** menandakan portal berhasil berkomunikasi dengan Traccar. Setelah lima kali salah password, login dapat dijeda beberapa menit.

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

Contoh UFW dari panduan upstream untuk server yang menerima akses administrasi dari LAN `192.168.0.0/16`:

```bash
# SSH, web Traccar, dan portal FleetPulse hanya dari LAN
sudo ufw allow from 192.168.0.0/16 to any port 22,8082,8090 proto tcp

# Traccar Client, jika memang digunakan (akses dari internet ke server)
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

Jika UFW sudah aktif, panduan v0.9.11 menyebut installer dapat membuka port web yang diperlukan secara otomatis. Tetap periksa hasilnya dengan `sudo ufw status verbose`. Untuk skenario HTTPS publik, port web 80/443 perlu diizinkan pada firewall host/router/cloud sesuai rancangan Nginx dan sertifikat. Jangan membuka port web administratif langsung ke internet tanpa kebutuhan yang jelas. Akses keluar server untuk APT, Python package, unduhan Traccar, dan tile peta juga harus diizinkan oleh firewall jaringan/upstream policy.

Jika server berada di belakang router kantor dengan IP privat, buat port-forward/NAT dari IP publik ke server untuk port tracker yang dipakai. Gunakan hostname seperti `gps.domainanda.com` agar pergantian IP/ISP lebih mudah.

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

Untuk memasang bundle upgrade yang sudah diekstrak, ikuti instruksi rilis. Panduan upstream juga mencantumkan perintah `sudo fleetpulse-upgrade install <bundle.tar.gz>` untuk memasang bundle upgrade. **Jangan menganggap arsip installer awal otomatis merupakan bundle upgrade.**

### Lokasi backup

Backup FleetPulse didokumentasikan berada di (retensi default 10 backup terakhir):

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


## 🛠️ Panduan Day One: konfigurasi setelah login

Instalasi sukses belum berarti armada sudah tampil. Berikut alur konfigurasi operasional setelah portal dan Traccar aktif.

### 1. Pengaturan dasar portal

Buka **Admin → Settings**, lalu sesuaikan:

| Bagian | Pengaturan |
| --- | --- |
| Product Identity & Customer Branding | Nama perusahaan, judul portal, heading, tagline, dan logo |
| Profile & Photo | Tampilkan profil pengguna yang login atau nama/foto tetap |
| Map & Basemap | Pilih peta; OpenStreetMap dapat digunakan tanpa API key |
| Fuel & Currency | Mata uang, harga BBM default, konsumsi rata-rata km/L, dan harga BBM berdasarkan tanggal |
| Operations | Minimum durasi kendaraan berada di lokasi (site dwell time) dan interval refresh dashboard |
| Movement Report Rules | Batas durasi berhenti, traffic halt, dan kecepatan slow traffic |

Klik **Save** setelah perubahan.

Panduan upstream menggunakan PKR sebagai mata uang default karena konteks operasional pembuatnya. Untuk armada di Indonesia, ubah mata uang dan harga BBM sesuai kebutuhan operasional lokal.

### 2. Amankan Traccar dan daftarkan kendaraan

Buka web Traccar di `http://IP-SERVER:8082`, login menggunakan akun Traccar, lalu:

1. Masuk ke **Settings → Server**.
2. Nonaktifkan **Registration**, lalu simpan.
3. Masuk ke **Settings → Devices → +**.
4. Isi **Name** dengan nama kendaraan yang mudah dikenali, misalnya `Avanza - B 1234 XYZ`.
5. Isi **Identifier** dengan IMEI GPS hardware atau Device identifier dari Traccar Client.

Kendaraan akan muncul otomatis di FleetPulse setelah Traccar menerima posisi pertamanya. Tidak perlu membuat kendaraan duplikat secara manual di portal untuk langkah ini.

### 3. Uji GPS memakai HP

Belum punya GPS tracker hardware? Gunakan HP Android/iPhone sebagai tracker sementara dengan [Traccar Client](https://www.traccar.org/client/).

Pengaturan dasar aplikasi:

| Setting | Nilai |
| --- | --- |
| Device identifier | Salin ke kolom Identifier perangkat di Traccar |
| Server URL | `http://IP-PUBLIK-ATAU-HOSTNAME:5055` untuk pengujian; produksi sebaiknya HTTPS/VPN bila tersedia |
| Location accuracy | High |
| Frequency | 60 detik sebagai titik awal |
| Tracking | Aktifkan; izinkan lokasi sepanjang waktu dan nonaktifkan optimasi baterai untuk aplikasi |

Setelah mengirim posisi, perangkat seharusnya terlihat online di Traccar dan muncul di **Overview → Live Tracking** FleetPulse. Traccar Client tidak dapat membaca konsumsi BBM mesin secara langsung.

### 4. Hubungkan GPS tracker hardware

Setiap protokol Traccar menggunakan port masing-masing. Arahkan tracker ke IP publik/hostname server dan port protokol yang sesuai. Contoh yang dicantumkan panduan upstream:

```text
GT06 / Concox (port 5023), kirim melalui SMS ke nomor SIM tracker:
APN,apn-operator#
SERVER,1,gps.domainanda.com,5023,0#
TIMER,60#
```

```text
Teltonika FMB / FMC (port 5027):
setparam 2001:apn-operator;2004:gps.domainanda.com;2005:5027;2006:0
```

Sintaks dapat berbeda menurut firmware dan model. Periksa manual perangkat sebelum mengirim konfigurasi. Pantau log Traccar:

```bash
sudo tail -f /opt/traccar/logs/tracker-server.log
```

- Muncul **Unknown device**: data sudah sampai ke Traccar, tetapi Identifier belum didaftarkan atau tidak cocok.
- Tidak ada data sama sekali: periksa port/NAT, protokol, IP/hostname, konfigurasi APN, dan paket data SIM.

Untuk pembelian tracker, panduan upstream menyarankan perangkat hard-wired dengan kabel ignition/ACC, baterai cadangan, dan memori offline. Perangkat CAN/OBD tertentu juga dapat mengirim data odometer dan level BBM.

### 5. Lengkapi profil kendaraan dan BBM

Buka **Fleet → Vehicles**, pilih kendaraan, lalu edit profil kendaraan dan BBM.

| Field | Keterangan |
| --- | --- |
| Vehicle Plate | Nomor registrasi kendaraan |
| Make / Model, Model Year | Merek, model, dan tahun kendaraan |
| Fuel type | Petrol, Diesel, atau CNG sesuai kendaraan |
| Average fuel economy (km/L) | Konsumsi rata-rata riil; dipakai untuk estimasi BBM dan Fuel Audit |
| Tank capacity | Kapasitas tangki; membantu menampilkan liter jika tracker mengirim fuel level (%) |
| Registered driver / Department | Driver default dan departemen pemilik |
| Vehicle photo / Notes | Foto dan catatan kendaraan |

Isi konsumsi BBM berdasarkan kondisi nyata armada. Estimasi dari jarak GPS bukan pengganti sensor BBM atau pengukuran fisik.

### 6. Data pengemudi dan penugasan

Buka **Fleet → Drivers → + Add Driver**. Lengkapi nama, Employee ID, departemen, telepon, nomor SIM, status, dan foto bila diperlukan.

Untuk memasangkan pengemudi ke kendaraan, buka **Fleet → Driver Assignments → Change Assignment**, pilih kendaraan, driver baru, dan tanggal mulai berlaku. Riwayat penugasan disimpan agar penanggung jawab kendaraan pada tanggal tertentu dapat ditelusuri.

### 7. Catat odometer awal

Buka **Fleet → Odometer Register → Record Reading**, lalu isi kendaraan, angka odometer, waktu pembacaan, referensi, dan catatan.

Masukkan angka odometer aktual saat mulai menggunakan sistem. Foto panel odometer sebagai bukti referensi adalah kebiasaan yang bagus. Setelah itu portal menghitung odometer berjalan dari pembacaan terakhir ditambah jarak GPS. Perbarui pembacaan aktual secara berkala, misalnya sebulan sekali.

### 8. Buat lokasi perusahaan / geofence

Buka **Journeys → Geofences → + Add Site**.

Isi nama lokasi, latitude, longitude, dan radius. Panduan upstream memberi contoh radius 150–300 meter untuk kantor atau pabrik. Pastikan koordinat tepat di lokasi gerbang/area yang ingin dipantau.

Lokasi/site berlaku untuk seluruh kendaraan, bukan per kendaraan. Data kunjungan dapat dilihat di **Journeys → Site Visits**, termasuk waktu kedatangan dan durasi kendaraan berada di lokasi.

### 9. Harga BBM dan pengisian ulang

- Harga BBM historis: **Admin → Settings → Fuel & Currency → + Add Dated Rate** setiap kali harga berubah. Trip lama tetap memakai harga yang berlaku pada tanggalnya.
- Catat pengisian: **Fuel → Fuel Monitoring → + Add Refill**. Isi kendaraan, liter, SPBU, waktu pengisian, odometer, nomor struk, dan foto struk.
- Verifikasi struk: **Fuel → Fuel Receipts**. Tandai Reviewed atau Disputed setelah pemeriksaan.
- Audit: **Fuel → Fuel Audit** membandingkan estimasi liter dari jarak GPS dengan catatan pengisian.

Ingat: struk BBM membuktikan pembelian, bukan jumlah BBM yang benar-benar terbakar. Perhatikan level tangki, tanggal, kondisi berkendara, dan kelengkapan data GPS sebelum menyimpulkan ada selisih.

### 10. Jadwal perawatan

Buka **Fleet → Maintenance → Schedule**. Buat jadwal dengan kendaraan, pekerjaan, interval kilometer, interval hari, dan tanggal/angka servis terakhir. Status jatuh tempo mengikuti batas yang tercapai lebih dulu.

Setelah servis selesai, gunakan **Log Service**. Contoh interval: ganti oli dan filter setiap 5.000 km atau 120 hari.

### 11. Alur permintaan perjalanan

Buka **Journeys → Trip Requests → New Request**. Alur status:

`Requested → Approved → Assigned → In Progress → Completed`

Isi pemohon, departemen, kontak, prioritas, tujuan, lokasi jemput, destinasi, waktu berangkat/pulang, penumpang, dan catatan. Setelah disetujui, tetapkan kendaraan dan pengemudi. Saat mulai dan selesai perjalanan, catat odometer. Portal memberi peringatan jika kendaraan sudah dipesan pada rentang waktu tersebut dan menyimpan riwayat setiap tahap.

### 12. Pengguna dan hak akses

Buka **Admin → Users → Add User**, lalu isi username, nama lengkap, role, status, email, telepon, dan password.

| Role | Hak akses |
| --- | --- |
| Admin | Akses penuh termasuk Settings, Users, dan System |
| Viewer | Dapat melihat seluruh bagian, tidak dapat mengubah data |
| Support | Akses terbatas ke halaman operasional dan dapat membuat trip request |

Pengguna dapat mengganti password sendiri melalui menu profil kanan atas → **Change password**. Akun owner yang dibuat saat instalasi selalu memiliki role Admin.

### 13. Rutinitas penggunaan harian

| Menu | Kegunaan |
| --- | --- |
| Overview → Dashboard | Ringkasan armada dan action centre: approval, struk yang perlu ditinjau, maintenance |
| Overview → Live Tracking | Posisi kendaraan saat ini |
| Overview → Movement History | Riwayat pergerakan per kendaraan/per hari, playback, dan print |
| Journeys → Trips | Jarak, durasi, estimasi BBM, dan tujuan perjalanan |
| Journeys → Site Visits | Kendaraan yang datang ke lokasi perusahaan dan durasi kunjungan |
| Insights → Alerts | Event dari Traccar seperti overspeed, geofence, ignition, dan fuel |
| Insights → Reports | Ekspor CSV untuk trip, BBM, maintenance, odometer, dan penugasan |

## 🔧 Pengelolaan konfigurasi server

File konfigurasi server berada di `/etc/jz-fleetpulse.env`. Lindungi file ini karena dapat berisi secret dan kredensial.

Untuk mengubah konfigurasi:

```bash
sudo nano /etc/jz-fleetpulse.env
sudo systemctl restart jz-fleetpulse
```

Jika password Traccar berubah, panduan upstream menyebut nilainya disimpan dalam bentuk Base64 di `TRACCAR_PASSWORD_B64`. Buat nilai baru tanpa menampilkan password ke terminal:

```bash
read -rs -p "Password Traccar: " P
echo
printf '%s' "$P" | base64 -w0
echo
unset P
```

Salin hasil Base64 ke nilai `TRACCAR_PASSWORD_B64` di file environment, lalu restart service FleetPulse.

Jika perlu mengganti password owner/admin utama, panduan upstream memberikan cara menghasilkan hash PBKDF2. Jalankan perintah berikut, lalu ganti nilai `JZ_PASSWORD_HASH` di file environment sesuai hasilnya:

```bash
python3 -c 'import getpass,hashlib,secrets;p=getpass.getpass("Password baru: ");s=secrets.token_bytes(16);print(s.hex()+"$"+hashlib.pbkdf2_hmac("sha256",p.encode(),s,260000).hex())'
```

Setelah mengubah environment, restart `jz-fleetpulse`. Password pengguna lain dapat direset oleh Admin melalui **Admin → Users**.

## 🔒 Akses dari luar kantor dengan HTTPS

Rekomendasi utama upstream: biarkan portal hanya dapat diakses dari LAN kantor dan gunakan VPN untuk akses jarak jauh.

Jika portal harus dipublikasikan ke internet:
1. Gunakan reverse proxy seperti Nginx dengan sertifikat SSL/TLS yang valid.
2. Arahkan domain ke server dan aktifkan HTTPS.
3. Publikasikan akses web melalui port 443; port 80 dapat digunakan untuk redirect/validasi sertifikat sesuai konfigurasi.
4. Set `JZ_HTTPS=1` di `/etc/jz-fleetpulse.env` agar cookie login hanya dikirim melalui HTTPS.
5. Restart service FleetPulse setelah perubahan.
6. Jangan expose port portal 8090 atau web Traccar 8082 secara langsung ke internet. Batasi keduanya ke LAN/VPN atau akses reverse proxy yang memang dirancang.

Pastikan konfigurasi Nginx, firewall cloud/router, dan UFW konsisten. Port tracker seperti 5055/5023/5027 adalah jalur penerimaan data GPS dan berbeda dari port web.

## 🧯 FAQ instalasi tambahan

| Gejala | Penyebab / tindakan |
| --- | --- |
| Ringkasan installer menunjukkan Traccar not connected | Buka web Traccar, pastikan bisa login dengan email/password yang sama dengan konfigurasi FleetPulse. Jika berbeda, perbarui environment lalu restart service |
| Port 8090 sudah digunakan | Jalankan installer sesuai prosedur dan pilih port portal lain, misalnya 8091; sesuaikan URL, health check, dan reverse proxy |
| Installer menyatakan FleetPulse sudah terpasang | Installer fresh install tidak menimpa instalasi lama; gunakan bundle upgrade |
| Download Traccar gagal | Pastikan server dapat mengakses traccar.org dan GitHub; alternatifnya pasang Traccar manual lalu hubungkan installer ke instalasi yang ada |
| Library Python gagal dipasang | Periksa DNS/proxy dan koneksi ke PyPI; cek log installer |
| Dashboard kosong | Normal sebelum perangkat mengirim posisi pertama |
| Peta abu-abu/tidak ada tile | Browser pengguna memerlukan koneksi internet ke penyedia tile peta; coba basemap lain |
| Fuel trip 0.0 L | Normal jika tidak ada sensor BBM; isi Average fuel economy pada profil kendaraan |
| Site Visits kosong | Periksa koordinat latitude/longitude dan radius geofence |
| Too many failed attempts | Setelah lima kali salah password, tunggu beberapa menit |
| Odometer lebih rendah dari meter kendaraan | Jarak GPS dapat sedikit lebih rendah; masukkan pembacaan aktual baru di Odometer Register |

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
