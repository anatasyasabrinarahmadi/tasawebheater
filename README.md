# Heater Siklus Otomatis (IoT & Smart Camera Presence)

Sistem kontrol pemanas (heater) berbasis siklus yang menggabungkan **Arduino Uno**, **ESP32**, dan **Sensor Kamera Web (MediaPipe Face Detection)** melalui koneksi **Web Bluetooth (BLE)**.

---

## Arsitektur Sistem

1. **Arduino Uno (Otak Kontrol & Keamanan):**
   - Membaca sensor suhu **DS18B20** dan mengendalikan **SSR (Solid State Relay)**.
   - Menampilkan status di **LCD I2C 16x2** serta menerima input dari **Keypad I2C 4x4** (Mode 1).
   - Menjalankan timer siklus, menyimpan konfigurasi di EEPROM, dan menjaga batas suhu aman (*fail-safe*).
2. **ESP32 (Komunikasi Nirkabel):**
   - Memancarkan WiFi Access Point (`Heater-ESP32`) dan menyajikan halaman antarmuka web (`http://192.168.4.1`).
   - Mengatur jadwal kerja (*shift*) dan fitur *override* manual.
   - Menerima data jarak wajah dari HP melalui **Bluetooth Low Energy (BLE)** pada Mode 3, lalu meneruskannya ke Arduino Uno via komunikasi Serial UART.
3. **Sensor Kamera Web (GitHub Pages):**
   - Berjalan langsung di browser Google Chrome Android tanpa perlu instal aplikasi tambahan.
   - Mendeteksi keberadaan dan perkiraan jarak wajah secara *real-time* menggunakan **MediaPipe Face Detection**, lalu mengirimkannya ke ESP32 melalui Web Bluetooth.

---

## Daftar Komponen & Rangkaian Pin

### 1. Arduino Uno
| Komponen | Pin Arduino Uno | Keterangan |
| :--- | :--- | :--- |
| **Sensor Suhu DS18B20** | `D4` | Pasang resistor *pull-up* $4.7\text{ k}\Omega$ antara `D4` dan `5V` |
| **SSR (Pemanas)** | `D8` | Kutub `(+)` ke `D8`, kutub `(-)` ke `GND` |
| **LCD I2C (0x27)** | `A4` (SDA), `A5` (SCL) | Tegangan `5V` dan `GND` |
| **Keypad I2C (0x21)** | `A4` (SDA), `A5` (SCL) | Tegangan `5V` dan `GND` |

### 2. Komunikasi Serial (Arduino Uno $\leftrightarrow$ ESP32)
| Arduino Uno | ESP32 | Keterangan |
| :--- | :--- | :--- |
| `D2` (RX) | `GPIO 17` (TX2) | Hubungkan langsung |
| `D3` (TX) | `GPIO 16` (RX2) | **Wajib** melewati pembagi tegangan ($1\text{ k}\Omega + 2\text{ k}\Omega$) untuk menurunkan $5\text{V}$ ke $3.3\text{V}$ |
| `GND` | `GND` | Ground wajib disatukan |

---

## Mode Operasi

* **Mode 0 (Standby):** Menunggu pemilihan mode dari web. Pemanas dipastikan mati (`SSR OFF`).
* **Mode 1 (Tombol / Manual):** Kontrol penuh menggunakan keypad fisik di alat. WiFi web hanya digunakan untuk memantau atau mengakhiri mode.
* **Mode 2 (IoT / Web):** Pengaturan target suhu (`SP`), toleransi (`Diff`), durasi siklus, dan jadwal kerja dilakukan sepenuhnya lewat halaman web ESP32.
* **Mode 3 (Smart Camera):** Pemanas menyesuaikan suhu target secara otomatis berdasarkan jarak wajah pengguna di depan kamera HP:
  * **DEKAT:** Menjalankan suhu target utama (`SP Dekat`).
  * **MENJAUH:** Menurunkan suhu target ke mode hemat (`SP Menjauh`).
  * **SLEEP:** Menghentikan siklus dan mematikan pemanas (`SSR OFF`) jika tidak ada wajah terdeteksi.

---

## Cara Penggunaan

### 1. Upload Firmware
* **Arduino Uno:** Upload file `ARDUINOUNOHEATERBARU.ino` menggunakan Arduino IDE (pastikan library `I2CKeyPad`, `LiquidCrystal_I2C`, `OneWire`, dan `DallasTemperature` sudah terinstal).
* **ESP32:** Buka file `ESP32HEATERTERBARU.ino`, sesuaikan `CAM_URL` dengan alamat GitHub Pages repositori ini, pilih **Tools > Partition Scheme > `Huge APP (3MB No OTA)`**, lalu upload ke board **ESP32 Dev Module**.

### 2. Pengaturan Awal
1. Hubungkan HP/laptop ke WiFi **`Heater-ESP32`** (password: **`heater1234`**).
2. Buka browser dan akses **`http://192.168.4.1`**.
3. Masuk ke **Mode 2** untuk mengatur parameter siklus dan `Diff`, lalu akhiri mode untuk kembali ke menu utama.
4. Atur **Pengaturan Smart** (batas jarak & suhu target) serta **Jadwal Kerja**, lalu pilih **Mode 3 · Smart (kamera)**.

### 3. Menjalankan Sensor Kamera
1. Pada HP yang akan digunakan sebagai sensor kamera, matikan WiFi ESP32 dan gunakan koneksi **internet / data seluler**.
2. Aktifkan **Bluetooth** dan **Lokasi (GPS)** di HP.
3. Buka halaman web GitHub Pages repositori ini menggunakan **Google Chrome**.
4. Klik tombol **Sambungkan ke alat** dan pilih **`HEATER-ESP32`**, lalu klik **Nyalakan kamera**.
5. Lakukan kalibrasi dengan berdiri sejauh $1\text{ meter}$ di depan kamera dan geser *slider* kalibrasi hingga pembacaan jarak menunjukkan `1.00 m`.
