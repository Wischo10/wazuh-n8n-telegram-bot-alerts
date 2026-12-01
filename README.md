# 🛡️ Wazuh × n8n × Telegram: SOC Alerting Toolkit

> Kumpulan **16 workflow n8n** siap pakai yang mengubah data **Wazuh** (Indexer & Manager API) menjadi notifikasi **Telegram** yang rapi, terprioritas, dan *actionable* — mencakup deteksi serangan real-time, MITRE ATT&CK, threat intelligence, vulnerability management, hingga monitoring konektivitas agent.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%2FXDR-005571)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Isi Repository

Repository ini berisi **16 workflow** yang dikelompokkan ke dalam **14 folder**:

### 1. Security Detection & Alerting (Polling)

| Workflow | File | Trigger | Fungsi |
| :--- | :--- | :--- | :--- |
| 🚨 **Real-Time Security Alert** | `real-time-security-alerts/real-time-security-alerts.json` | Poll + Error Trigger | Alert keamanan real-time dari Wazuh Indexer ke Telegram |
| 🔐 **Brute Force Detection** | `brute-force-detection/brute-force-detection.json` | Poll + Error Trigger | Deteksi percobaan brute force autentikasi |
| 🔑 **SSH Authentication Monitoring** | `ssh-authentication-monitoring/ssh-authentication-monitoring.json` | Poll + Error Trigger | Monitoring aktivitas login & kegagalan autentikasi SSH |
| 🌐 **Web Attack Detection** | `web-attack-detection/web-attack-detection.json` | Poll + Error Trigger | Deteksi serangan web (SQLi, XSS, path traversal, dll.) |
| 🦠 **Malware Detection** | `malware-detection/malware-detection.json` | Poll + Error Trigger | Alert deteksi malware / rootcheck dari Wazuh |
| 📁 **File Integrity Monitoring (FIM)** | `file-integrity-monitoring/file-integrity-monitoring.json` | Poll + Error Trigger | Monitoring perubahan file kritis sistem |
| ⬆️ **Privilege Escalation** | `privilege-escalation/privilege-escalation.json` | Poll + Error Trigger | Deteksi aktivitas eskalasi hak akses |
| ⚙️ **Suspicious Process Monitoring** | `suspicious-process-monitoring/suspicious-process-monitoring.json` | Poll + Error Trigger | Monitoring eksekusi proses mencurigakan |
| 🛡️ **Active Response Notification** | `active-response-notification/active-response-notification.json` | Poll + Error Trigger | Notifikasi saat Wazuh Active Response dieksekusi |

### 2. Threat Intelligence & MITRE ATT&CK

| Workflow | File | Trigger | Fungsi |
| :--- | :--- | :--- | :--- |
| 🎯 **IOC Matching** | `ioc-matching/ioc-matching.json` | Poll + Error Trigger | Alert pencocokan Indicator of Compromise (IOC) |
| 🌍 **IP Reputation Enrichment** | `ip-reputation-enrichment/ip-reputation-enrichment.json` | Poll + Error Trigger | Enrichment reputasi IP penyerang pada alert Wazuh |
| 🧭 **MITRE ATT&CK Realtime Alert** | `mitre att&ck-alert/wazuh-mitre-realtime-alert-workflow.json` | Schedule + Error Trigger | Alert real-time berdasarkan taktik & teknik MITRE ATT&CK |
| 📊 **MITRE ATT&CK Daily Report** | `mitre att&ck-alert/wazuh-mitre-report-topics-workflow.json` | Harian 08:00 WIB + Error Trigger | Ringkasan harian aktivitas MITRE ATT&CK per topik |

### 3. Vulnerability & Agent Monitoring

| Workflow | File | Trigger | Fungsi |
| :--- | :--- | :--- | :--- |
| 🚨 **Vulnerability Management (Near Real-time)** | `wazuh-vulnerability-management/wazuh_vuln_management_realtime.json` | Tiap 2 menit + Manual + Error Trigger | Alert kerentanan Critical/High baru dengan deduplikasi & enrichment **EPSS + CISA KEV** |
| 📊 **Vulnerability Daily Summary** | `wazuh-vulnerability-management/wazuh_vuln_daily_summary.json` | Harian + Manual + Error Trigger | Ringkasan Critical/High per host beserta CVE teratas (berdasarkan CVSS) |
| 📡 **Agent Connectivity Check** | `wazuh-agent-monitoring/wazuh-agent-connectivity-check.json` | Tiap 15 menit + Manual | Laporan agent *disconnected* lengkap dengan durasi terputus |

---

## 🔥 Fitur Utama

**Security & Threat Detection**
* Polling alert Wazuh Indexer untuk berbagai skenario SOC (Brute Force, SSH, Web Attack, Malware, FIM, Privilege Escalation, Suspicious Process, Active Response)
* Pemetaan taktik & teknik **MITRE ATT&CK** (real-time alert dan laporan harian)
* Pencocokan **IOC** dan enrichment **reputasi IP**

**Vulnerability Management (Real-time & Daily Summary)**
* Polling Wazuh Indexer (`wazuh-states-vulnerabilities-*`), filter Critical & High
* **Deduplikasi** berbasis fingerprint `agent | CVE | package | version`, sehingga satu temuan tidak dikirim berulang
* **Enrichment threat intel**: skor **EPSS** (FIRST.org) dan status **CISA KEV** (known exploited, termasuk batas remediasi)
* Klasifikasi otomatis jenis kerentanan (RCE, Privilege Escalation, DoS, SQLi, XSS, dll.)
* Info endpoint dilengkapi dari Wazuh Manager API (hostname, IP, OS, Agent ID)
* Agregasi per severity dan per agent langsung di query OpenSearch untuk ringkasan harian
* Pesan otomatis dipecah agar tidak melewati batas 4096 karakter Telegram

**Agent Connectivity Check**
* Ringkasan Active / Disconnected / Pending / Never connected + persentase konektivitas
* Daftar agent terputus: nama, ID, IP, *last seen* (WIB), dan durasi terputus
* Ambang notifikasi dapat diatur (`disconnectedThreshold`) dan opsi `sendAlways`

**Umum**
* Dukungan **Telegram Topic/Thread** (opsional)
* Validasi konfigurasi di awal (gagal cepat jika `indexer_url`/`chat_id` kosong)
* Retry otomatis pada HTTP/Telegram node
* **Error Trigger**, sehingga kegagalan workflow dikirim ke admin via Telegram
* Seluruh timestamp dalam **WIB (Asia/Jakarta)**

---

## 🧱 Arsitektur Singkat

```text
Schedule/Poll/Manual ─► Config ─► Validate ─► Wazuh Indexer / Manager API
                                                    │
                                Normalize ─► Deduplicate ─► Enrich (EPSS / KEV / IP)
                                                    │
                                         Build Message (HTML) ─► Telegram (Topic / Chat)
```

---

## ⚙️ Prasyarat

* **n8n** (self-hosted maupun cloud), disarankan v1.x ke atas
* **Wazuh** 4.8+ (dengan modul *Vulnerability Detection* aktif untuk workflow vulnerability: index `wazuh-states-vulnerabilities-*`)
* Akses ke **Wazuh Indexer** (port `9200`) dan **Wazuh Manager API** (port `55000`)
* **Telegram Bot** (dari [@BotFather](https://t.me/BotFather)) dan `chat_id` tujuan

---

## 🚀 Instalasi

1. **Import** file `.json` yang dibutuhkan ke n8n: *Workflows → Import from File*.
2. **Buat credential** di n8n (jangan menaruh secret di dalam file workflow):

| Credential | Tipe | Dipakai oleh |
| :--- | :--- | :--- |
| Wazuh Indexer | HTTP Basic Auth | Security Alerts, MITRE, Vulnerability |
| Wazuh API | HTTP Basic Auth | Vulnerability Real-time (opsional), Connectivity Check |
| Telegram Bot | Telegram API | Semua workflow |

3. **Isi node `Config`** pada tiap workflow sesuai parameter masing-masing:

| Workflow | Parameter Utama |
| :--- | :--- |
| Vulnerability Real-time | `indexer_url`, `manager_url`, `chat_id`, `topic_id`, `lookback_minutes`, `max_critical_alerts`, `max_high_alerts` |
| Vulnerability Daily Summary | `indexer_url`, `chat_id`, `topic_id`, `summary_window_hours`, `summary_max_hosts`, `summary_cves_per_host` |
| Agent Connectivity | `wazuhUrl`, `telegramChatId`, `telegramThreadId`, `disconnectedThreshold`, `sendAlways` |
| Security Alerts / MITRE / Threat Intel | `indexer_url`, `chat_id`, `topic_id` (dan parameter spesifik per workflow di node `Config`) |

   Contoh: `indexer_url` = `https://<IP-INDEXER>:9200`, `manager_url` = `https://<IP-MANAGER>:55000`

4. Isi **`chatId`** pada node `Notify Admin Error`, lalu set *Settings → Error Workflow* ke workflow itu sendiri.
5. Jalankan **Manual Test** terlebih dahulu, lalu **Activate** workflow.

> ⚠️ Workflow **Vulnerability Real-time harus dalam status Active** agar data deduplikasi (`staticData`) tersimpan. Disarankan juga mengatur *Save successful executions = Do not save* untuk workflow yang berjalan dengan interval pendek.

---

## 🔐 Catatan Keamanan

* Repo ini **tidak berisi** API key, token, password, maupun chat ID. Semua nilai sensitif diisi lewat **n8n Credentials** dan node `Config`.
* Node HTTP memakai `allowUnauthorizedCerts: true` karena Wazuh umumnya memakai sertifikat *self-signed*. Untuk produksi, **ganti dengan sertifikat terpercaya** dan nonaktifkan opsi ini.
* Gunakan akun Wazuh dengan **hak akses read-only** untuk workflow ini (prinsip *least privilege*).
* Jangan commit export workflow yang sudah terisi URL internal, IP, atau credential ID milik Anda.

---

## 🧪 Troubleshooting

| Gejala | Kemungkinan Penyebab |
| :--- | :--- |
| `Config belum diisi: ...` | `indexer_url` / `chat_id` masih kosong di node `Config` |
| `Respons Indexer tidak berisi aggregations` | Pola index salah atau Vulnerability Detection belum aktif |
| Pesan tidak masuk ke topic | `topic_id` salah atau bot belum menjadi anggota/admin grup |
| Alert terkirim berulang | Workflow belum *Active*, sehingga `staticData` tidak tersimpan |
| EPSS/KEV kosong | Akses internet dari server n8n ke `api.first.org` / `cisa.gov` terblokir |

---

## 🤝 Kontribusi

Pull request dan issue sangat disambut. Silakan *fork* repo ini, buat branch fitur, lalu ajukan PR.

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE).

---

<sub>Dibuat untuk membantu tim SOC & IT Security mendapatkan visibilitas insiden dan kerentanan lebih cepat, tanpa harus membuka dashboard setiap saat.</sub>
