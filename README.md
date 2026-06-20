# dokumentasi-konfigurasi-baterai-dan-performa-laptop-t470p
sebagai dokumentasi pengingat biar pas mau re setting lebih mudah

# Dokumentasi Konfigurasi Battery & Power Management
**ThinkPad T470p — Ubuntu 24.04**
Terakhir diupdate: 21 Juni 2026

---

## Ringkasan

Dokumen ini mencatat semua konfigurasi yang dibuat untuk:
1. Membatasi charge/discharge battery (mirip Lenovo Vantage di Windows) via **TLP**
2. Tuning CPU agar tidak terlalu panas/boros daya via **TLP**
3. Auto suspend & shutdown otomatis berdasarkan persentase battery via **script kustom (battery-guard)**

---

## 1. Spesifikasi Sistem

| Item | Detail |
|---|---|
| Model | Lenovo ThinkPad T470p (20J7S0M300) |
| CPU | Intel Core i7-7820HQ @ 2.90GHz (4-core/8-thread, TDP 45W, turbo hingga 3.9GHz) |
| RAM | 11 GiB |
| Swap | 7.5 GB (`/dev/sda3`, partition) — **lebih kecil dari RAM**, jadi hibernate belum reliable digunakan otomatis |
| Battery sysfs path | `/sys/class/power_supply/BAT0` |

---

## 2. Charge Threshold (Battery Care) — via TLP

### Instalasi

```bash
sudo apt update
sudo apt install tlp tlp-rdw
```

### Konfigurasi

File: `/etc/tlp.conf`

```ini
# Battery Care -- Charge thresholds
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
```

Artinya: charging mulai lagi kalau battery turun di bawah 75%, dan berhenti otomatis kalau sudah mencapai 80%. Tujuannya memperpanjang umur sel battery (mengurangi waktu battery nongkrong di 100%).

### Aktivasi

```bash
sudo systemctl enable tlp
sudo systemctl start tlp
sudo tlp start
```

### Verifikasi

```bash
cat /sys/class/power_supply/BAT0/charge_control_start_threshold
cat /sys/class/power_supply/BAT0/charge_control_end_threshold
```
Harus menampilkan `75` dan `80`.

### Catatan Penting — Soal Permanensi

- **`echo angka | sudo tee /sys/.../charge_control_*_threshold`** → ❌ **TIDAK permanen**. Itu langsung menulis ke sysfs (RAM), hilang setelah reboot.
- **Setting di `/etc/tlp.conf`** → ✅ **Permanen**. TLP service menulis ulang nilai ini ke sysfs setiap boot dan setiap plug/unplug AC.

### Kenapa Threshold Kadang Tidak Konsisten Saat Dual-Boot Windows ↔ Ubuntu

Threshold charge disimpan di **EC (embedded controller) firmware**, bukan di OS. Tanpa TLP berjalan di Ubuntu, kernel Linux hanya **membaca** state EC apa adanya saat boot — bisa jadi sisa dari sesi Windows sebelumnya, bisa juga ter-reset ke default (`start=0, stop=100`) tergantung jenis shutdown/reboot yang terjadi. Dengan TLP aktif, Ubuntu akan **selalu memaksa ulang** threshold ke nilai yang dikonfigurasi setiap boot, sehingga perilakunya jadi konsisten.

---

## 3. CPU & Thermal Tuning — via TLP

### Konteks Masalah

- Power draw bisa mencapai ~50W dari battery saat beban berat.
- Suhu CPU pernah mencapai 95°C.
- Sudah pernah repaste — jadi suhu tinggi ini sebagian merupakan karakteristik chip i7-7820HQ (TDP 45W, turbo agresif, dijejalkan di chassis ultrabook-class).

### Konfigurasi yang Disarankan (belum diaktifkan — keputusan: untuk saat ini diabaikan/tidak diaktifkan)

```ini
CPU_BOOST_ON_AC=1
CPU_BOOST_ON_BAT=0

CPU_MAX_PERF_ON_AC=100
CPU_MAX_PERF_ON_BAT=60

CPU_HWP_DYN_BOOST_ON_AC=1
CPU_HWP_DYN_BOOST_ON_BAT=0
```

**Catatan:** `CPU_MIN_PERF_ON_AC/BAT` sengaja dibiarkan default/tidak diaktifkan, karena nilai default (0) sudah benar — itu artinya CPU dibiarkan bebas turun serendah-rendahnya saat idle untuk hemat daya. Yang dibatasi hanya `MAX_PERF` (plafon performa saat beban berat).

**Catatan soal `CPU_HWP_DYN_BOOST`:** fitur ini hanya berfungsi jika:
- CPU Intel Core gen 6 atau lebih baru (i7-7820HQ = gen 7 ✅ memenuhi syarat)
- Driver `intel_pstate` berjalan dalam mode **active** (cek: `cat /sys/devices/system/cpu/intel_pstate/status`)

### Thermal Throttling

- **Hardware/firmware-level**: otomatis aktif tanpa perlu setting apa pun. CPU akan menurunkan clock sendiri saat mendekati suhu kritis (`crit = 100°C` pada sensor `coretemp`).
- **Software/custom-level** (lebih proaktif, misal mulai throttle di 80°C): belum diimplementasikan — opsional untuk masa depan jika diperlukan.

### Status

Untuk saat ini, tuning CPU/thermal ini **belum diaktifkan** — diputuskan untuk fokus dulu ke battery threshold dan auto suspend/shutdown.

---

## 4. Battery Guard — Auto Suspend & Shutdown Berdasarkan Persentase

### Kenapa Perlu Script Kustom

Tidak ada tool bawaan Linux yang mendukung multi-tier action (misal: suspend di 15%, shutdown di 5%) sekaligus:
- **GNOME Settings → Power**: hanya 1 level aksi kritis.
- **UPower** (`/etc/UPower/UPower.conf`): hanya mendukung 1 `CriticalPowerAction` di 1 `PercentageAction`.
- **systemd-logind** versi baru (systemd 256+) punya `LowBatteryAction` + `LowBatteryActionPercentage`, tapi kemungkinan belum tersedia di systemd versi yang dibawa Ubuntu 24.04 (cek: `systemctl --version`).

### Skema yang Digunakan

| Threshold | Aksi |
|---|---|
| 15% | Suspend (sleep) |
| 5% | Shutdown (poweroff) |

**Catatan:** Awalnya direncanakan 3 tingkat (15% suspend, 10% hibernate, 5% shutdown), tapi **hibernate ditunda** karena resume dari hibernate tidak konsisten (kadang nyangkut, perlu force power button) — kemungkinan terkait hybrid graphics (Intel iGPU + dGPU) pada T470p. Polkit rule untuk hibernate (`/etc/polkit-1/rules.d/85-hibernate.rules`) tetap dibiarkan terpasang untuk keperluan trigger manual sewaktu-waktu, tapi **tidak dimasukkan ke otomatisasi**.

### File 1: Script

`/usr/local/bin/battery-guard.sh`

```bash
#!/bin/bash
# battery-guard.sh - auto suspend/shutdown berdasarkan persentase battery
# 15% -> suspend, 5% -> shutdown

BAT_PATH="/sys/class/power_supply/BAT0"
STATE_FILE="/tmp/battery-guard-state"
SUSPEND_THRESH=15
SHUTDOWN_THRESH=5
HYSTERESIS=5

CAPACITY=$(cat "$BAT_PATH/capacity")
STATUS=$(cat "$BAT_PATH/status")

LAST_STATE="normal"
[ -f "$STATE_FILE" ] && LAST_STATE=$(cat "$STATE_FILE")

if [ "$STATUS" = "Charging" ] || [ "$STATUS" = "Full" ]; then
    echo "normal" > "$STATE_FILE"
    exit 0
fi

logger -t battery-guard "capacity=$CAPACITY status=$STATUS last_state=$LAST_STATE"

if [ "$CAPACITY" -le "$SHUTDOWN_THRESH" ] && [ "$LAST_STATE" != "shutdown" ]; then
    logger -t battery-guard "Battery $CAPACITY% <= $SHUTDOWN_THRESH%, shutting down"
    echo "shutdown" > "$STATE_FILE"
    systemctl poweroff
elif [ "$CAPACITY" -le "$SUSPEND_THRESH" ] && [ "$LAST_STATE" = "normal" ]; then
    logger -t battery-guard "Battery $CAPACITY% <= $SUSPEND_THRESH%, suspending"
    echo "suspended" > "$STATE_FILE"
    systemctl suspend
fi

if [ "$CAPACITY" -gt "$((SUSPEND_THRESH + HYSTERESIS))" ] && [ "$LAST_STATE" = "suspended" ]; then
    echo "normal" > "$STATE_FILE"
fi
```

```bash
sudo chmod +x /usr/local/bin/battery-guard.sh
```

### File 2: systemd Service

`/etc/systemd/system/battery-guard.service`

```ini
[Unit]
Description=Battery Guard - auto suspend/shutdown on low battery

[Service]
Type=oneshot
ExecStart=/usr/local/bin/battery-guard.sh
```

### File 3: systemd Timer

`/etc/systemd/system/battery-guard.timer`

```ini
[Unit]
Description=Run battery-guard every 60 seconds

[Timer]
OnBootSec=30
OnUnitActiveSec=60
AccuracySec=5

[Install]
WantedBy=timers.target
```

### Aktivasi

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now battery-guard.timer
sudo systemctl status battery-guard.timer
```

(Catatan: kalau output `systemctl status` membuat terminal "macet", itu bukan hang — itu pager `less`. Tekan `q` untuk keluar.)

### Cara Kerja & Logika Anti-Flapping

- Script berjalan setiap 60 detik via timer.
- Hanya aktif kalau status battery `Discharging` (sedang tidak charging). Kalau `Charging`/`Full`, state langsung di-reset ke `normal`.
- **Anti-flapping**: setelah suspend ter-trigger di ≤15%, tidak akan trigger ulang terus-menerus sampai battery naik di atas 20% (15 + hysteresis 5) — biasanya karena dicas.
- Jika laptop dibangunkan manual (buka lid/tombol power) saat battery masih ≤15% dan tidak dicas, script akan **men-suspend ulang** di siklus cek berikutnya (maks 60 detik). Ini disengaja.
- Shutdown di ≤5% adalah **clean shutdown** (`systemctl poweroff`), bukan force — proses tetap diberi sinyal untuk menutup dengan benar.

### Cara Cek / Debug

```bash
# Lihat log realtime tiap kali script jalan
journalctl -t battery-guard -f

# Cek status timer
systemctl status battery-guard.timer

# Cek isi state file saat ini
cat /tmp/battery-guard-state
```

### Cara Testing Tanpa Menunggu Battery Beneran Habis

Edit sementara nilai threshold di script jadi lebih tinggi (misal `SUSPEND_THRESH=80`, `SHUTDOWN_THRESH=70`), simpan, lalu pantau lewat `journalctl -t battery-guard -f` sambil battery turun secara natural — setelah terbukti jalan, kembalikan lagi ke `15` dan `5`.

---

## 5. Hal yang Ditunda / Belum Dilakukan

| Item | Status | Alasan |
|---|---|---|
| Hibernate di tier 10% | **Ditunda** | Resume tidak konsisten (kadang nyangkut, perlu force power button) — diduga terkait hybrid graphics |
| Swapfile tambahan untuk hibernate | **Belum dibuat** | Swap saat ini (7.5GB) lebih kecil dari RAM (11GB), perlu ditambah dulu kalau nanti mau coba hibernate lagi |
| CPU/thermal tuning (`CPU_MAX_PERF_ON_BAT=60`, dll) | **Belum diaktifkan** | Diputuskan untuk fokus battery threshold dulu; suhu tinggi sebagian dianggap karakteristik chip i7-7820HQ yang sudah di-repaste |
| Thermal throttling custom berbasis suhu (script) | **Belum dibuat** | Opsional, bisa dikerjakan kalau hardware throttling bawaan dirasa kurang cukup |
| Polkit rule hibernate (`85-hibernate.rules`) | **Sudah dibuat, dibiarkan terpasang** | Untuk keperluan trigger manual sewaktu-waktu, tidak dipakai di otomatisasi |

---

## 6. Quick Reference — Command Sering Dipakai

```bash
# Cek threshold charge battery saat ini
cat /sys/class/power_supply/BAT0/charge_control_start_threshold
cat /sys/class/power_supply/BAT0/charge_control_end_threshold

# Cek suhu & fan
sensors

# Cek status TLP
tlp-stat -p

# Cek status battery-guard timer
systemctl status battery-guard.timer

# Lihat log battery-guard
journalctl -t battery-guard -f

# Restart TLP setelah edit /etc/tlp.conf
sudo systemctl restart tlp
sudo tlp start
```
