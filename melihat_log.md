Kalau proses scan ClamAV masih berjalan dan lognya terus ditulis ke `/var/log/clamav/scan.log`, kamu bisa memantau **real-time** pakai perintah ini:

```bash
tail -f /var/log/clamav/scan.log
```

👉 Itu akan menampilkan baris baru begitu ditambahkan ke log. Tekan `Ctrl + C` untuk berhenti.

---

Kalau ingin tampilkan dengan jumlah baris terakhir dulu, misalnya 20 baris terakhir + lanjut real-time:

```bash
tail -n 20 -f /var/log/clamav/scan.log
```

---

Atau kalau ingin hanya memantau entri yang berisi virus terdeteksi (`FOUND`) saja:

```bash
tail -f /var/log/clamav/scan.log | grep "FOUND"
```

---
