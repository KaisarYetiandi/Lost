<div align="center">

# LostFuzzer
![KaisarYetiandi](https://raw.githubusercontent.com/KaisarYetiandi/Lost/refs/heads/main/Lost.jpg)

### Automated DAST & Bug Bounty Recon Pipeline

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-6E40C9)](LICENSE)
[![Version](https://img.shields.io/badge/Version-3.0.0-7E22CE)](#)
[![GitHub Stars](https://img.shields.io/github/stars/<username>/LostFuzzer?style=social)](https://github.com/<username>/LostFuzzer)

**All-in-One** automated recon-to-report pipeline with an interactive terminal menu & Telegram Bot control.

</div>

---

**Apa itu LostFuzzer?** LostFuzzer adalah tool yang saya bangun untuk mengotomasi bagian membosankan dari bug bounty dan web pentesting. Daripada menjalankan belasan tool satu per satu secara manual, LostFuzzer merangkainya jadi satu pipeline sekuensial 11 langkah — cukup masukkan domain target, pilih modul (atau jalankan full auto scan), dan biarkan berjalan sendiri.

Tool ini menangani subdomain enumeration, live host detection, crawling, klasifikasi URL per bug class, JS secret scanning, vulnerability scanning (Nuclei), subdomain takeover check, source leak quick wins, DNS/TLS audit, hingga laporan HTML — mulai dari awal sampai selesai dalam satu alur.

---

## 📑 Daftar Isi

- [Fitur Utama](#-fitur-utama)
- [Arsitektur Pipeline](#-arsitektur-pipeline)
- [Prasyarat](#-prasyarat)
- [Instalasi](#-instalasi)
- [Konfigurasi](#-konfigurasi)
- [Cara Penggunaan](#-cara-penggunaan)
- [Menu Interaktif](#-menu-interaktif)
- [Mode Telegram Bot](#-mode-telegram-bot)
- [Struktur Output](#-struktur-output)
- [Troubleshooting](#-troubleshooting)
- [Disclaimer & Legal](#-disclaimer--legal)
- [Lisensi](#-lisensi)

---

## ✨ Fitur Utama

| # | Modul | Tools yang Digunakan |
|---|-------|----------------------|
| 1 | **Subdomain Enumeration** | Chaos API, `subfinder`, `assetfinder`, crt.sh (fallback) |
| 2 | **Live Host Detection** | `dnsx` → `httpx` (status code, title, tech-detect), fallback probe Python murni |
| 3 | **URL Crawl** | `katana` (active crawl), `waybackurls`, `gau` (historical) |
| 4 | **URL Classification** | `gf` (9 bug class pattern) + regex tambahan (redirect, CORS/JSONP, host header, upload, API & auth endpoint) + Admin Panel Discovery |
| 5 | **JS File Discovery** | Ekstraksi otomatis file `.js` dari hasil crawl |
| 6 | **JS Secret Scan** | Regex key/secret, `trufflehog`, `SecretFinder` (opsional) |
| 7 | **Nuclei Scans** | Full (critical/high/medium), CVE-focused, misconfiguration, exposed panel/service, + scan tech-aware otomatis (WordPress, Laravel, Jenkins, dll) |
| 8 | **Subdomain Takeover** | `subzy` |
| 9 | **Source Leak Quick Wins** | `.env`, `.git/HEAD`, swagger/OpenAPI, Next.js build ID, source map, dll (30-detik critical check) |
| 9b | **Cloud Bucket Verification** | Deteksi & verifikasi S3 / GCS / Azure Blob yang terekspos |
| 10 | **DNS & TLS Checks** | SPF, DMARC, Zone Transfer (AXFR), HSTS |
| 11 | **HTML Report Generation** | Laporan dashboard per-domain, siap dibuka di browser |

**Fitur pendukung lain:**

- 🧠 **WAF Auto-Detection** — otomatis menurunkan thread & rate limit saat WAF terdeteksi agar scan tidak terblokir.
- 🤖 **Kontrol via Telegram Bot** (`/scan`, `/results`) — pantau & jalankan scan dari HP.
- 🔄 **Update Tools** — perbarui seluruh tool ProjectDiscovery (`subfinder`, `dnsx`, `httpx`, `katana`, `nuclei`, `naabu`, `gowitness`) beserta template Nuclei langsung dari menu.
- 🗂️ **Struktur output rapi** per-domain (`recon/<domain>/...`), mudah diintegrasikan ke tool lain.
- 🧵 **Multi-threaded** probing & admin panel discovery.
- 🛟 **Fallback otomatis** di setiap tahap bila tool eksternal tidak tersedia.

---

## 🧭 Arsitektur Pipeline

```mermaid
flowchart TD
    A[1. Subdomain Enumeration<br/>Chaos + subfinder + assetfinder] --> B[2. Live Host Detection<br/>dnsx → httpx]
    B --> C[3. URL Crawl<br/>katana + waybackurls + gau]
    C --> D[4. URL Classification<br/>gf + regex + admin panels]
    D --> E[5. JS File Discovery]
    E --> F[6. JS Secret Scan<br/>regex + trufflehog + secretfinder]
    F --> G[7. Nuclei Scans<br/>Full + CVE + Misconfig + Exposed]
    G --> H[8. Subdomain Takeover<br/>subzy]
    H --> I[9. Source Leak Quick Wins]
    I --> J[9b. Cloud Bucket Verification]
    J --> K[10. DNS & TLS Checks<br/>SPF/DMARC/AXFR/HSTS]
    K --> L[11. HTML Report Generation]
```

---

## 🧰 Prasyarat

| Kebutuhan | Versi Minimum | Keterangan |
|-----------|----------------|------------|
| Python    | 3.9+           | Runtime utama |
| Go        | 1.21+          | Diperlukan untuk meng-*install* tool ProjectDiscovery |
| `dig`, `curl` | —          | Dipakai untuk cek DNS/TLS (biasanya sudah ada di Linux) |

### Tool eksternal (wajib)

Tool-tool berikut akan dideteksi otomatis oleh LostFuzzer. Jika tidak terpasang, modul terkait akan otomatis *fallback* atau *skip* dengan peringatan — scan tetap berjalan.

```bash
# --- ProjectDiscovery suite ---
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest

# --- URL harvesting ---
go install -v github.com/tomnomnom/waybackurls@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/tomnomnom/assetfinder@latest

# --- Classification & takeover ---
go install -v github.com/tomnomnom/gf@latest
go install -v github.com/LukaSikic/subzy@latest

# --- Secret scanning ---
go install -v github.com/trufflesecurity/trufflehog/v3@latest

# --- Screenshot (opsional, dipakai NucleiScanner tech-aware) ---
go install -v github.com/sensepost/gowitness@latest
```

> 💡 Pastikan `$HOME/go/bin` sudah masuk `$PATH`:
> ```bash
> echo 'export PATH=$PATH:$HOME/go/bin' >> ~/.bashrc && source ~/.bashrc
> ```

### Tool eksternal (opsional)

- **`gf` patterns** — clone pattern bawaan agar step klasifikasi (XSS, SSRF, IDOR, dll) berfungsi:
  ```bash
  git clone https://github.com/1ndianl33t/Gf-Patterns ~/.gf
  ```
- **SecretFinder** — untuk pemindaian secret tambahan pada file JS:
  ```bash
  mkdir -p ~/tools && cd ~/tools
  git clone https://github.com/m4ll0k/SecretFinder.git
  pip install -r SecretFinder/requirements.txt
  ```
- **`ffuf`**, **`dalfox`**, **`sqlmap`** — dideteksi otomatis di `Config`, dapat ditambahkan untuk pengembangan fitur fuzzing/validasi lanjutan.

---

## 📦 Instalasi

```bash
# 1. Clone repository
git clone https://github.com/<username>/LostFuzzer.git
cd LostFuzzer

# 2. (Disarankan) buat virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install dependensi Python
pip install -r requirements.txt

# 4. Jalankan
python3 lostfuzzer.py
```

---

## ⚙️ Konfigurasi

Konfigurasi disimpan di `config.yaml` (dibuat otomatis di direktori kerja saat pertama kali dijalankan).

| Key | Deskripsi | Default |
|-----|-----------|---------|
| `threads` | Jumlah thread paralel | `50` |
| `timeout` | Timeout request (detik) | `30` |
| `rate_limit` | Batas request/detik (otomatis turun jika WAF terdeteksi) | `100` |
| `output_dir` | Direktori output hasil scan | `recon` |
| `chaos_api_key` | API key [Chaos DNS (ProjectDiscovery)](https://chaos.projectdiscovery.io/) | *(ditanyakan saat init jika kosong)* |
| `telegram_token` | Token Bot Telegram (opsional) | `""` |
| `telegram_chat_id` | Chat ID tujuan notifikasi (opsional) | `""` |

Variabel environment yang didukung:

```bash
export CHAOS_API_KEY="your-chaos-api-key"
```

---

## 🚀 Cara Penggunaan

### Mode interaktif (default)

```bash
python3 lostfuzzer.py
```

### Mode CLI langsung

```bash
# Scan satu domain, pipeline penuh (11 step)
python3 lostfuzzer.py -d example.com

# Scan banyak target dari file (satu domain per baris)
python3 lostfuzzer.py -f targets.txt

# Atur jumlah thread & direktori output
python3 lostfuzzer.py -d example.com -t 100 -o hasil_scan

# Jalankan tanpa banner ASCII
python3 lostfuzzer.py -d example.com --no-banner

# Paksa ke menu interaktif
python3 lostfuzzer.py --interactive

# Update semua tool ProjectDiscovery + template Nuclei
python3 lostfuzzer.py --update-tools

# Jalankan sebagai Telegram Bot
python3 lostfuzzer.py --bot --telegram-token "123456:ABC-DEF" --telegram-chat-id "987654321"
```

### Daftar argumen lengkap

| Argumen | Deskripsi |
|---------|-----------|
| `-d, --domain` | Target domain tunggal |
| `-f, --file` | File berisi daftar target (satu per baris) |
| `-o, --output` | Direktori output (default: `recon`) |
| `-t, --threads` | Jumlah thread (default: `50`) |
| `--fast` | Mode cepat, lewati historical URL dari `gau` |
| `--no-banner` | Lewati tampilan banner ASCII |
| `--interactive` | Paksa masuk ke menu interaktif |
| `--bot` | Jalankan dalam mode Telegram Bot |
| `--telegram-token` | Token Bot Telegram (wajib jika `--bot`) |
| `--telegram-chat-id` | Chat ID Telegram (wajib jika `--bot`) |
| `--update-tools` | Update seluruh tool ProjectDiscovery & template Nuclei, lalu keluar |

---

## 🖥️ Menu Interaktif

```
  [ 1] Full Auto Scan (11 steps)   Complete recon pipeline
  [ 2] Subdomain Enum              Chaos + subfinder + assetfinder
  [ 3] Live Host Detection         dnsx → httpx (status/title/tech)
  [ 4] URL Crawl                   katana + waybackurls + gau
  [ 5] URL Classification          gf patterns + regex + admin panels
  [ 6] JS File Discovery           Extract .js files from URLs
  [ 7] JS Secret Scan              regex + trufflehog + secretfinder
  [ 8] Nuclei Scans (4 types)      Full + CVE + Misconfig + Exposed
  [ 9] Subdomain Takeover          subzy check
  [10] Source Leak Checks          30-sec Critical wins
  [11] DNS/TLS Checks              SPF/DMARC/AXFR/HSTS
  [12] Generate Report             HTML report
  [13] Telegram Bot                Start Bot mode
  [14] Update Tools                Update ProjectDiscovery tools + templates
  [15] Exit                        Exit LostFuzzer
```

Menu `[2]`–`[12]` dapat dijalankan satu per satu secara manual (misalnya untuk mengulang satu step saja tanpa mengulang seluruh pipeline), selama file hasil step sebelumnya sudah tersedia di `recon/<domain>/`.

---

## 🤖 Mode Telegram Bot

Jalankan bot lalu kirim perintah berikut dari chat Telegram:

| Command | Fungsi |
|---------|--------|
| `/start` | Menampilkan bantuan & daftar command |
| `/scan <domain>` | Menjalankan full scan 11 step untuk domain tersebut, dengan notifikasi progres real-time |
| `/results <domain>` | Mengirim file laporan HTML hasil scan sebelumnya |

Semua `info_line`, `success_line`, `warn_line`, `error_line`, dan `step_header` di terminal juga otomatis diteruskan sebagai notifikasi Telegram saat bot aktif.

---

## 📁 Struktur Output

```
recon/
└── example.com/
    ├── subdomains.txt
    ├── live-hosts.txt
    ├── urls.txt
    ├── js_files.txt
    ├── xss-candidates.txt
    ├── ssrf-candidates.txt
    ├── idor-candidates.txt
    ├── sqli-candidates.txt
    ├── redirect-candidates.txt
    ├── lfi-candidates.txt
    ├── rce-candidates.txt
    ├── ssti-candidates.txt
    ├── interesting-candidates.txt
    ├── cors-jsonp-candidates.txt
    ├── host-header-candidates.txt
    ├── upload-candidates.txt
    ├── api-endpoints.txt
    ├── auth-endpoints.txt
    ├── admin-panels.txt
    ├── nuclei.txt
    ├── nuclei-cves.txt
    ├── nuclei-misconfig.txt
    ├── nuclei-exposed.txt
    ├── js-secrets.txt
    ├── trufflehog-js.txt
    ├── secretfinder.txt
    ├── subzy.txt
    ├── source-leaks.txt
    ├── spf.txt
    ├── dmarc.txt
    ├── axfr.txt
    ├── dns-issues.txt
    ├── cloud-buckets.txt
    └── reports/
        └── report_example.com.html
```

---

## 🩹 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Tool muncul `fallback mode` saat init | Pastikan tool sudah ter-*install* dan `$HOME/go/bin` ada di `$PATH` |
| `httpx`/`dnsx` tidak menghasilkan output | LostFuzzer otomatis mencoba 3 metode syntax berbeda; jika tetap gagal akan jatuh ke Python HTTP probe |
| `gf` tidak mengklasifikasikan apa pun | Pastikan pattern sudah di-clone ke `~/.gf` |
| Chaos API tidak mengembalikan subdomain | Periksa validitas `chaos_api_key` di `config.yaml` atau env `CHAOS_API_KEY` |
| Scan terasa lambat tiba-tiba | Kemungkinan WAF terdeteksi — LostFuzzer otomatis menurunkan thread & rate limit (lihat log `WAF detected`) |
| Bot Telegram tidak merespons | Pastikan token & chat ID benar, dan bot sudah di-`/start` terlebih dahulu di sisi Telegram |

---

## ⚖️ Disclaimer & Legal

LostFuzzer dibuat **khusus untuk tujuan edukasi dan pengujian keamanan yang sah (authorized security testing)**, seperti program *bug bounty*, *penetration testing* berkontrak, atau pengujian terhadap aset milik sendiri.

- Penulis **tidak bertanggung jawab** atas segala bentuk penyalahgunaan tool ini.
- **Dilarang** menggunakan tool ini terhadap sistem/domain yang **tidak Anda miliki izin resminya**.
- Selalu patuhi *scope* dan *rules of engagement* program bug bounty/pentest yang Anda ikuti.
- Gunakan dengan bijak dan bertanggung jawab.

---

## 📄 Lisensi

Didistribusikan di bawah **Lisensi MIT**. Lihat berkas `LICENSE` untuk detail lengkap.

---

<div align="center">

Dibuat oleh **KaisarYetiandi** — Security Researcher · Bug Hunter · Tool Dev

</div>
