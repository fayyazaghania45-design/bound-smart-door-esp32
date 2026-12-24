# ⬡ BOUND Smart Door

**Intelligence Layer Dashboard — BOUND Ecosystem**

BOUND Smart Door adalah sistem akses pintu cerdas berbasis IoT yang mengintegrasikan hardware ESP32 dengan ekosistem BOUND (Boundary-Oriented Unified Notation for Deterministic Systems). Sistem ini memungkinkan kontrol akses berbasis RFID dan PIN dengan monitoring realtime melalui Firebase dan dashboard web.

---

## 📁 Struktur Project

```
BOUND_SMART_DOOR/
├── main.py                          # Entry point utama
├── config/
│   ├── settings.py                  # Konfigurasi Firebase, database, policy
│   └── serviceAccountKey.json       # Firebase credentials (jangan di-share!)
├── firebase/
│   └── firebase_bridge.py           # Koneksi Firebase Realtime Database
├── database/
│   └── db.py                        # SQLite lokal (fallback)
├── bound_sentinel/
│   └── sentinel.py                  # Layer monitoring anomali
├── bound_aegis/
│   └── engine.py                    # Rule engine & policy
├── bound_guardian/
│   ├── guardian.py                  # Background monitor & intelligence layer
│   ├── dashboard.py                 # Flask dashboard routes
│   ├── templates/
│   │   └── index.html               # Halaman dashboard
│   └── static/
│       ├── css/style.css            # Styling dashboard
│       └── js/dashboard.js          # Logic frontend dashboard
├── simulator/
│   ├── firebase_mock.py             # Mock Firebase untuk mode simulate
│   ├── esp32_simulator.py           # Simulator ESP32
│   └── scenario.py                  # Skenario pengujian otomatis
├── logs/                            # Log sistem
├── firmware/
│   └── BOUND_SmartDoor_Fixed_v5.ino # Firmware Arduino ESP32
└── README.md
```

---

## 🔧 Hardware yang Digunakan

| Komponen | Fungsi | Pin ESP32 |
|---|---|---|
| ESP32 Dev Module | Mikrokontroler utama | - |
| RFID RC522 | Scan kartu akses | SDA: 5, RST: 4 (SPI) |
| Keypad 4x4 + PCF8574 | Input PIN | I2C: SDA 21, SCL 22 (addr 0x20) |
| LCD 20x4 I2C | Tampilan antarmuka | I2C: SDA 21, SCL 22 (addr 0x27) |
| L298N Motor Driver #1 | Pintu kanan | ENA: 27, IN1: 16, IN2: 17 |
| L298N Motor Driver #2 | Pintu kiri | ENB: 25, IN3: 26, IN4: 33 |
| Buzzer | Notifikasi suara | GPIO 13 |
| LED Hijau | Indikator akses diterima | GPIO 12 |
| LED Merah | Indikator akses ditolak | GPIO 14 |

---

## 👥 Role & Hak Akses

| Role | UID Kartu | PIN | Pintu |
|---|---|---|---|
| Supervisor | 07 7B 35 25 | 1234 | Kedua pintu |
| Teknisi | 61 5A 06 17 | 5678 | Kedua pintu |
| Operator 1 | 49 7D 3F 14 | 1111 | Pintu kanan |
| Operator 2 | 35 06 FC E0 | 2222 | Pintu kiri |

---

## 🔄 Alur Sistem

```
Scan Kartu RFID
      ↓
Kartu valid? → TIDAK → LCD: Akses Ditolak + Buzzer 2x + LED Merah
      ↓ YA
LCD: Kartu Terdeteksi + nama user
      ↓
Input PIN via Keypad → Tekan # untuk submit
      ↓
PIN benar? → TIDAK → Buzzer 2x + LED Merah + sisa percobaan
      ↓               3x salah → LOCKOUT + Buzzer 3x panjang
      ↓ YA
LCD: Akses Diterima
      ↓
Buka pintu sesuai role (Motor L298N)
      ↓
Kirim log ke Firebase
      ↓
Kembali ke Home
```

---

## 🏗️ Ekosistem BOUND

```
ESP32 Hardware (Sentinel)
        ↓ kirim log
Firebase Realtime Database
        ↓ baca data
BOUND Aegis (Rule Engine)
        ↓
BOUND Guardian (Intelligence Layer)
        ↓
Dashboard Web (Flask)
```

| Layer | Fungsi |
|---|---|
| **BOUND Sentinel** | Hardware layer — ESP32, sensor, aktuator |
| **BOUND Aegis** | Rule engine — evaluasi policy akses |
| **BOUND Guardian** | Intelligence layer — monitoring, dashboard, override |

---

## 🚀 Cara Menjalankan

### 1. Install dependencies Python
```bash
pip install flask firebase-admin
```

### 2. Konfigurasi Firebase
Pastikan file `config/serviceAccountKey.json` sudah ada dan `config/settings.py` sudah diisi:
```python
FIREBASE_CONFIG = {
    "serviceAccountKey": "config/serviceAccountKey.json",
    "databaseURL": "https://bound-smart-door-default-rtdb.asia-southeast1.firebasedatabase.app"
}
```

### 3. Jalankan dashboard

**Mode Simulate** (tanpa hardware, tanpa internet):
```bash
python main.py --mode simulate
```

**Mode Firebase** (Firebase nyata, ESP32 simulator):
```bash
python main.py --mode firebase
```

**Mode Production** (hardware ESP32 nyata + Firebase):
```bash
python main.py --mode production
```

### 4. Buka dashboard
```
http://localhost:5000
```

---

## 📟 Upload Firmware Arduino

1. Buka `firmware/BOUND_SmartDoor_Fixed_v5.ino` di Arduino IDE
2. Install library yang dibutuhkan:
   - `MFRC522 by GithubCommunity`
   - `LiquidCrystal I2C by Frank de Brabander`
   - `PCF8574 by Renzo Mischianti`
   - `Firebase ESP32 Client by Mobizt`
3. Pilih board: **ESP32 Dev Module**
4. Upload ke ESP32

---

## 📊 Fitur Dashboard

| Tab | Fitur |
|---|---|
| **Overview** | Status pintu, status sistem, statistik harian, chart per role |
| **Log Akses** | Riwayat akses lengkap dari Firebase, filter & search |
| **Grafik** | Tren akses mingguan, distribusi status, akses per jam |
| **Sentinel** | Anomaly detection report |
| **Simulator** | Simulasi akses tanpa hardware |
| **Kontrol** | Override command ke ESP32 (buka/kunci pintu) |
| **Policy** | Tampilan kebijakan akses per role |

---

## 🔌 Firebase Realtime Database Structure

```
smart_door/
├── access_log/
│   ├── log_1/
│   │   ├── uid: "07 7B 35 25"
│   │   ├── name: "Supervisor"
│   │   ├── role: "Supervisor"
│   │   ├── status: "GRANTED"
│   │   ├── pintu: "KEDUA"
│   │   └── uptime: "53179"
│   └── log_2/ ...
└── status/
    ├── system_state: "ONLINE"
    ├── door_state: "LOCKED"
    ├── last_access: "Supervisor"
    └── last_status: "GRANTED"
```

---

## 👩‍💻 Software Development, BOUND Policy Integration & System Integration

**Fayyaza Ghania Jaanaan Aziz** — D4 Teknologi Rekayasa Mekatronika  
Politeknik Negeri Cilacap

##🔌 Electrical 

*Haidar Arief Prasetiyo* -D4 Teknologi Rekayasa Mekatronika-Politeknik Negeri Cilacap 

##⚒️Mechanical 

*Tyo Fajar Lazuardi*
*Rifan Ali Fachrezi*
-D4 Teknologi Rekayasa Mekatronika-Politeknik Negeri Cilacap 

## Academic Acknowledgment
*BOUND policy development and integration were carried out with academic guidance from Dr. Ir. Arif Ainur Rafiq, M.T., M.Sc.*
---

## 📄 Lisensi

Project ini merupakan bagian dari ekosistem **BOUND (Boundary-Oriented Unified Notation for Deterministic Systems)**.  

PROPRIETARY SOFTWARE LICENSE

Copyright (c) 2026 Fayyaza Ghania Jaanaan Aziz 
All Rights Reserved.

This software and its source code are the intellectual property of
Fayyaza Aghania and are protected under Indonesian copyright law
(Hak Kekayaan Intelektual / HKI) as registered with DJKI
(Direktorat Jenderal Kekayaan Intelektual).

BOUND Smart Door is part of the BOUND Ecosystem
(Boundary-Oriented Unified Notation for Deterministic Systems).

RESTRICTIONS:
- You may NOT copy, modify, merge, publish, distribute, sublicense,
  or sell copies of this software without explicit written permission
  from the copyright holder.
- You may NOT use this software or any part of it for commercial
  purposes without explicit written permission.
- You may NOT claim ownership or authorship of this software.

PERMISSIONS:
- Viewing and studying the source code for educational purposes only.
- Citing this work in academic papers with proper attribution.

For permissions, licensing inquiries, or collaboration:
GitHub : https://github.com/fayyazaghania45-design
Project: BOUND Smart Door — Intelligence Layer Dashboard

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
THE COPYRIGHT HOLDER SHALL NOT BE LIABLE FOR ANY CLAIM, DAMAGES,
OR OTHER LIABILITY ARISING FROM THE USE OF THIS SOFTWARE.
