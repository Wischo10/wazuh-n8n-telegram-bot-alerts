# 🛡️ Wazuh × n8n × Telegram: SOC Alerting Toolkit

> Tiga workflow **n8n** siap pakai yang mengubah data **Wazuh** (Indexer & Manager API) menjadi notifikasi **Telegram** yang rapi, terprioritas, dan *actionable*, mulai dari kerentanan Critical/High secara near real-time, ringkasan harian, sampai monitoring konektivitas agent.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%2FXDR-005571)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Isi Repository

| Workflow | File | Jadwal | Fungsi |
|---|---|---|---|
| 🚨 **Vulnerability Management (Near Real-time)** | `wazuh_vuln_management_realtime.json` | Tiap 2 menit | Alert kerentanan Critical/High baru, dengan deduplikasi dan enrichment **EPSS + CISA KEV** |
| 📊 **Vulnerability Daily Summary** | `wazuh_vuln_daily_summary.json` | Harian 08:00 WIB | Ringkasan Critical/High per host beserta CVE teratas (berdasarkan CVSS) |
| 📡 **Agent Connectivity Check** | `wazuh-agent-connectivity-check.json` | Tiap 15 menit | Laporan agent *disconnected* lengkap dengan durasi terputus |

---

## 🔥 Fitur Utama

**Vulnerability Management (Real-time)**
- Polling Wazuh Indexer (`wazuh-states-vulnerabilities-*`), filter Critical & High
- **Deduplikasi** berbasis fingerprint `agent | CVE | package | version`, jadi satu temuan tidak dikirim berulang
- **Enrichment threat intel**: skor **EPSS** (FIRST.org) dan status **CISA KEV** (known exploited, termasuk batas remediasi)
- Klasifikasi otomatis jenis kerentanan (RCE, Privilege Escalation, DoS, SQLi, XSS, dll.)
- Info endpoint dilengkapi dari Wazuh Manager API (hostname, IP, OS, Agent ID)
- Dukungan **Telegram Topic/Thread** (opsional)

**Daily Summary**
- Agregasi per severity dan per agent langsung di query OpenSearch
- Window waktu dapat diatur (`summary_window_hours`; `0` = semua yang masih terbuka)
- Pesan otomatis dipecah agar tidak melewati batas 4096 karakter Telegram

**Agent Connectivity Check**
- Ringkasan Active / Disconnected / Pending / Never connected + persentase konektivitas
- Daftar agent terputus: nama, ID, IP, *last seen* (WIB), dan durasi terputus
- Ambang notifikasi dapat diatur (`disconnectedThreshold`) dan opsi `sendAlways`

**Umum**
- Validasi konfigurasi di awal (gagal cepat jika `indexer_url`/`chat_id` kosong)
- Retry otomatis pada HTTP/Telegram node
- **Error Trigger**, jadi kegagalan workflow dikirim ke admin via Telegram
- Seluruh timestamp dalam **WIB (Asia/Jakarta)**

---

## 🧱 Arsitektur Singkat

```
Schedule/Manual ─► Config ─► Validate ─► Wazuh Indexer / Manager API
                                              │
                          Normalize ─► Deduplicate ─► Enrich (EPSS + KEV)
                                              │
                                   Build Message (HTML) ─► Telegram (Topic / Chat)
```

---

## ⚙️ Prasyarat

- **n8n** (self-hosted maupun cloud), disarankan v1.x ke atas
- **Wazuh** 4.8+ dengan modul *Vulnerability Detection* aktif (index `wazuh-states-vulnerabilities-*`)
- Akses ke **Wazuh Indexer** (port `9200`) dan **Wazuh Manager API** (port `55000`)
- **Telegram Bot** (dari [@BotFather](https://t.me/BotFather)) dan `chat_id` tujuan

---

## 🚀 Instalasi

1. **Import** file `.json` ke n8n: *Workflows → Import from File*.
2. **Buat credential** di n8n (jangan menaruh secret di dalam file workflow):
   | Credential | Tipe | Dipakai oleh |
   |---|---|---|
   | Wazuh Indexer | HTTP Basic Auth | Real-time, Daily Summary |
   | Wazuh API | HTTP Basic Auth | Real-time (opsional), Connectivity Check |
   | Telegram Bot | Telegram API | Semua workflow |
3. **Isi node `Config`** pada tiap workflow:

   | Workflow | Parameter |
   |---|---|
   | Real-time | `indexer_url`, `manager_url`, `chat_id`, `topic_id`, `lookback_minutes`, `max_critical_alerts`, `max_high_alerts` |
   | Daily Summary | `indexer_url`, `chat_id`, `topic_id`, `summary_window_hours`, `summary_max_hosts`, `summary_cves_per_host` |
   | Connectivity | `wazuhUrl`, `telegramChatId`, `telegramThreadId`, `disconnectedThreshold`, `sendAlways` |

   Contoh: `indexer_url` = `https://<IP-INDEXER>:9200`, `manager_url` = `https://<IP-MANAGER>:55000`
4. Isi **`chatId`** pada node `Notify Admin Error`, lalu set *Settings → Error Workflow* ke workflow itu sendiri.
5. Jalankan **Manual Test** terlebih dahulu, lalu **Activate** workflow.

> ⚠️ Workflow **Real-time harus dalam status Active** agar data deduplikasi (`staticData`) tersimpan. Disarankan juga *Save successful executions = Do not save* karena workflow berjalan tiap 2 menit.

---

## 🔐 Catatan Keamanan

- Repo ini **tidak berisi** API key, token, password, maupun chat ID. Semua nilai sensitif diisi lewat **n8n Credentials** dan node `Config`.
- Node HTTP memakai `allowUnauthorizedCerts: true` karena Wazuh umumnya memakai sertifikat *self-signed*. Untuk produksi, **ganti dengan sertifikat terpercaya** dan nonaktifkan opsi ini.
- Gunakan akun Wazuh dengan **hak akses read-only** untuk workflow ini (prinsip *least privilege*).
- Jangan commit export workflow yang sudah terisi URL internal, IP, atau credential ID milik Anda.

---

## 🗂️ Struktur Repository

```
.
├── wazuh_vuln_management_realtime.json
├── wazuh_vuln_daily_summary.json
├── wazuh-agent-connectivity-check.json
└── README.md
```

---

## 🧪 Troubleshooting

| Gejala | Kemungkinan penyebab |
|---|---|
| `Config belum diisi: ...` | `indexer_url` / `chat_id` masih kosong di node `Config` |
| `Respons Indexer tidak berisi aggregations` | Pola index salah atau Vulnerability Detection belum aktif |
| Pesan tidak masuk ke topic | `topic_id` salah atau bot belum menjadi anggota/admin grup |
| Alert terkirim berulang | Workflow belum *Active*, sehingga `staticData` tidak tersimpan |
| EPSS/KEV kosong | Akses internet dari server n8n ke `api.first.org` / `cisa.gov` terblokir |

---

## 🛣️ Roadmap

- [ ] Tombol inline Telegram (acknowledge / assign)
- [ ] Integrasi **MISP** untuk korelasi IOC
- [ ] Ekspor laporan mingguan (PDF)
- [ ] Dukungan Slack / Microsoft Teams

---

## 🤝 Kontribusi

Pull request dan issue sangat disambut. Silakan *fork* repo ini, buat branch fitur, lalu ajukan PR.

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE).

---

<sub>Dibuat untuk membantu tim SOC & IT Security mendapatkan visibilitas kerentanan lebih cepat, tanpa harus membuka dashboard setiap saat.</sub>
