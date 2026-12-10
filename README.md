# FENDY Workstation --- MX Linux

Panduan persediaan MX Linux sebagai workstation untuk **software
development** dan **multimedia editing**.

> Nota: Arahan ini disediakan untuk MX Linux berasaskan Debian. Semak
> spesifikasi komputer dan ruang storan sebelum memasang aplikasi yang
> besar.

## Kandungan

-   [1. Persediaan sistem](#1-persediaan-sistem)
-   [2. Developer environment](#2-developer-environment)
-   [3. Code editor](#3-code-editor)
-   [4. Multimedia editing](#4-multimedia-editing)
-   [5. Struktur folder projek](#5-struktur-folder-projek)
-   [6. Semakan sistem](#6-semakan-sistem)
-   [7. Nota keselamatan dan
    troubleshooting](#7-nota-keselamatan-dan-troubleshooting)

## 1. Persediaan sistem

Kemas kini senarai pakej:

``` bash
sudo apt update
```

Naik taraf pakej yang dipasang:

``` bash
sudo apt full-upgrade -y
```

**Penting:** Jika APT memaparkan ralat `Could not get lock`, jangan
padam fail lock secara manual. Periksa proses yang memegang lock dan
tunggu proses kemas kini selesai.

Contoh semakan:

``` bash
ps -ef | grep -E 'apt|dpkg|packagekit'
```

## 2. Developer environment

Pasang tool asas untuk programming, web development, kompilasi dan
pengurusan projek:

``` bash
sudo apt install -y \
  git \
  curl \
  wget \
  unzip \
  zip \
  build-essential \
  cmake \
  pkg-config \
  python3 \
  python3-pip \
  python3-venv \
  pipx \
  nodejs \
  npm \
  php-cli \
  php-mbstring \
  php-xml \
  php-curl \
  composer \
  sqlite3 \
  jq \
  shellcheck \
  neovim \
  geany \
  htop \
  fastfetch
```

### Kegunaan utama

  Tool                                  Kegunaan
  ------------------------------------- ---------------------------------------------------
  Python 3                              Scripting, automation dan aplikasi Python
  `venv`                                Persekitaran Python berasingan bagi setiap projek
  Node.js dan npm                       JavaScript dan pembangunan web
  PHP dan Composer                      PHP serta pengurusan dependency
  GCC / G++ melalui `build-essential`   Kompilasi C dan C++
  Git                                   Version control
  CMake                                 Konfigurasi build projek
  SQLite                                Database ringan
  Neovim / Geany                        Editor kod
  htop                                  Pemantauan proses

### Tetapan Git

Gantikan nilai contoh dengan identiti Git sendiri:

``` bash
git config --global user.name "Nama Kau"
git config --global user.email "email@example.com"
```

Semak konfigurasi:

``` bash
git config --global --list
```

### Python virtual environment

Contoh mencipta projek Python:

``` bash
mkdir -p ~/Projects/Development/Python/demo
cd ~/Projects/Development/Python/demo

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
```

Keluar daripada virtual environment:

``` bash
deactivate
```

Elakkan memasang pakej Python projek terus ke sistem global. Gunakan
`venv` atau kaedah pemasangan yang sesuai.

## 3. Code editor

### Visual Studio Code

VS Code ialah pilihan editor utama yang dicadangkan untuk Python, HTML,
CSS, JavaScript dan pelbagai bahasa lain.

Muat turun pakej Linux yang sesuai daripada:

-   https://code.visualstudio.com/

Ikut arahan pemasangan rasmi untuk Debian/Ubuntu. Jangan gunakan pakej
daripada sumber yang tidak dipercayai.

### Alternatif ringan

-   **Geany** --- editor grafik yang ringan.
-   **Neovim** --- editor berasaskan terminal dan boleh dikonfigurasi.

## 4. Multimedia editing

Pasang aplikasi editing yang tersedia melalui repositori MX Linux:

``` bash
sudo apt install -y \
  kdenlive \
  gimp \
  inkscape \
  krita \
  audacity \
  obs-studio \
  ffmpeg \
  handbrake \
  fonts-noto-core \
  fonts-liberation
```

  Aplikasi     Kegunaan
  ------------ -------------------------------------------------------
  Kdenlive     Penyuntingan video, timeline, transition dan keyframe
  GIMP         Manipulasi dan retouch gambar
  Inkscape     Reka bentuk vector, logo dan typography
  Krita        Lukisan digital dan ilustrasi
  Audacity     Penyuntingan audio dan pengurangan noise
  OBS Studio   Rakaman skrin dan video
  FFmpeg       Penukaran, pemprosesan dan pemeriksaan media
  HandBrake    Transcoding video

Jika pakej tidak ditemui, semak repositori yang aktif dan dokumentasi
rasmi aplikasi. Jangan tambah repositori rawak.

### Nota prestasi video

-   Gunakan resolusi proxy atau preview lebih rendah jika timeline
    tersekat.
-   Simpan fail media sumber dan projek di lokasi yang mudah dikenal
    pasti.
-   Pastikan ruang kosong mencukupi untuk cache, proxy dan fail eksport.
-   Hardware acceleration bergantung pada GPU, driver dan format video;
    semak sokongan perkakasan sebelum mengaktifkannya.

## 5. Struktur folder projek

Cipta struktur folder yang memisahkan kerja development dan editing:

``` bash
mkdir -p ~/Projects/Development/{Python,Web,JavaScript,PHP,C-Cpp}
mkdir -p ~/Projects/Editing/{Video,Photos,Typography,Audio,Assets}
mkdir -p ~/Projects/Resources/{Fonts,Presets,Textures,Templates}
```

Struktur yang terhasil:

``` text
~/Projects/
├── Development/
│   ├── Python/
│   ├── Web/
│   ├── JavaScript/
│   ├── PHP/
│   └── C-Cpp/
├── Editing/
│   ├── Video/
│   ├── Photos/
│   ├── Typography/
│   ├── Audio/
│   └── Assets/
└── Resources/
    ├── Fonts/
    ├── Presets/
    ├── Textures/
    └── Templates/
```

## 6. Semakan sistem

Jalankan arahan ini untuk mendapatkan maklumat perkakasan:

### RAM

``` bash
free -h
```

### CPU

``` bash
lscpu | grep -E 'Model name|CPU\\(s\\)'
```

### GPU

``` bash
lspci | grep -Ei 'vga|3d|display'
```

### Ruang storan

``` bash
df -h
```

### Versi sistem

``` bash
cat /etc/os-release
```

Simpan output arahan ini apabila meminta bantuan untuk konfigurasi
prestasi atau troubleshooting.

## 7. Nota keselamatan dan troubleshooting

1.  Buat backup sebelum mengubah partition, bootloader atau konfigurasi
    sistem.
2.  Jangan jalankan arahan `sudo` yang tidak difahami.
3.  Jangan padam fail APT lock ketika proses `apt`, `dpkg` atau
    PackageKit masih berjalan.
4.  Kemas kini sistem secara berkala, tetapi elakkan menjalankan
    beberapa pengurus pakej serentak.
5.  Muat turun aplikasi daripada laman rasmi atau repositori yang
    dipercayai.
6.  Semak penggunaan RAM, CPU dan ruang storan sebelum memasang banyak
    aplikasi.
7.  Jangan anggap semua aplikasi editing akan berjalan lancar; prestasi
    bergantung pada CPU, RAM, GPU, driver dan jenis storan.

------------------------------------------------------------------------

## Checklist pemasangan

-   [ ] `apt update` berjaya
-   [ ] Sistem berjaya dinaik taraf
-   [ ] Git dipasang dan dikonfigurasi
-   [ ] Python, `venv` dan pip tersedia
-   [ ] Node.js dan npm tersedia
-   [ ] PHP dan Composer tersedia
-   [ ] Code editor dipasang
-   [ ] Kdenlive dipasang
-   [ ] GIMP dan Inkscape dipasang
-   [ ] Krita dipasang
-   [ ] Audacity dan OBS Studio dipasang
-   [ ] Struktur folder projek dicipta
-   [ ] RAM, CPU, GPU dan storan diperiksa

**FENDY Workstation**\
MX Linux • Development • Multimedia Editing
