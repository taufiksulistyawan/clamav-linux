Panduan **step by step** dari awal sampai ClamAV otomatis scan setiap hari jam 9 pagi, hasil scan masuk ke log, file terinfeksi dipindahkan ke `/srv/data/karantina/`, dan laporan dikirim ke email `taufikmediatama@gmail.com`.

---

# 🔹 1. Hapus Installasi Lama (opsional kalau masih ada sisa konfigurasi)

```bash
sudo systemctl stop clamav-freshclam
sudo systemctl stop clamav-daemon
sudo apt purge --auto-remove clamav clamav-daemon clamav-freshclam -y
sudo rm -rf /var/log/clamav
sudo rm -rf /var/lib/clamav
sudo rm -rf /etc/clamav
```

---

# 🔹 2. Install ClamAV + Mail

```bash
sudo apt update
sudo apt install clamav clamav-daemon mailutils -y
```

Update database virus:

```bash
sudo freshclam
```

---

# 🔹 3. Siapkan Folder

```bash
sudo mkdir -p /srv/data/karantina
sudo mkdir -p /var/log/clamav
sudo chown -R clamav:clamav /var/log/clamav
```

---

# 🔹 4. Script Scan

Buat file:

```bash
sudo nano /usr/local/bin/scan_clamav.sh
```

Isi dengan script berikut:

```bash
#!/bin/bash

# === Konfigurasi ===
SCAN_DIR="/srv/data/"
EXCLUDE_DIR="/srv/data/karantina/"
KARANTINA="/srv/data/karantina/"
LOG="/var/log/clamav/scan.log"
EMAIL="taufikmediatama@gmail.com"

# Pastikan folder ada
mkdir -p "$KARANTINA"
mkdir -p "$(dirname "$LOG")"

# Jalankan scan
clamscan -r \
  --exclude-dir="^$EXCLUDE_DIR" \
  --move="$KARANTINA" \
  "$SCAN_DIR" > "$LOG"

# Cek apakah ada virus
if grep -q "Infected files: 0" "$LOG"; then
    echo "Bersih ✅ - Tidak ada virus ditemukan pada $(date)" | mail -s "Laporan ClamAV: Bersih" "$EMAIL"
else
    mail -s "⚠️ Laporan ClamAV: Ada Virus" "$EMAIL" < "$LOG"
fi
```

Simpan dan keluar (`CTRL+O`, lalu `CTRL+X`).

Beri izin eksekusi:

```bash
sudo chmod +x /usr/local/bin/scan_clamav.sh
```

---

# 🔹 5. Uji Coba Script

Jalankan manual:

```bash
/usr/local/bin/scan_clamav.sh
```

👉 Kalau ada virus, file dipindahkan ke `/srv/data/karantina/`.
👉 Kalau tidak ada virus, kamu akan dapat email "Bersih ✅".

---

# 🔹 6. Jadwalkan via Cron

Edit crontab:

```bash
crontab -e
```

Tambahkan baris:

```
0 10 * * * /usr/local/bin/scan_clamav.sh
```

Artinya: setiap hari jam 10 pagi script dijalankan.

---

✅ Dengan langkah ini:

* Folder yang discan: `/srv/data/`
* Folder yang di-skip: `/srv/data/karantina/`
* Virus dipindahkan ke: `/srv/data/karantina/`
* Hasil log: `/var/log/clamav/scan.log`
* Email dikirim ke: `taufikmediatama@gmail.com`
* Jadwal otomatis: jam **09:00 setiap hari**

---
