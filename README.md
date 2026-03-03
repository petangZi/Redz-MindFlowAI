<div align="center">

<img src="https://image2url.com/r2/default/images/1771828294955-7f48f134-bdf1-4baf-8658-7623993495f7.jpg" width="80" alt="FlowMind Logo" />

# FlowMind

**AI wrapper terdepan dari Indonesia, dibangun di atas multi-provider smart routing.**

[![Netlify](https://img.shields.io/badge/hosted-Netlify-00C7B7?style=flat-square)](https://flowmind.netlify.app)
![Version](https://img.shields.io/badge/version-3.1-red?style=flat-square)
![Framework](https://img.shields.io/badge/CFT-2026-black?style=flat-square)
![Made in Indonesia](https://img.shields.io/badge/made%20in-Indonesia%20🇮🇩-red?style=flat-square)

[🚀 Demo Live](https://flowmind.netlify.app) · [🔑 Developer Portal](https://flowmind.netlify.app/dev.html) · [💎 Lihat Paket](https://flowmind.netlify.app/paket.html)

</div>

---

## Apa itu FlowMind?

FlowMind adalah AI assistant berbasis web yang dibangun di atas teknologi **multi-provider smart routing** — bukan sekadar wrapper biasa. Setiap request dianalisis otomatis, lalu dirouting ke AI model yang paling tepat dari pool provider (Groq, Gemini, OpenRouter).

Dibangun dari nol oleh **AzuyaRedz / RedzFlow** dengan satu filosofi:

> *"Ilmu mahal tapi gak harus bayar mahal buat belajar."*

---

## ✨ Fitur Utama

### 🤖 Multi-Model AI
Tiga model dengan kepribadian dan kapabilitas berbeda:

| Model | Engine | Tier | Keunggulan |
|-------|--------|------|-----------|
| **FLOWMIND-300B** | Gemini 2.5 Flash Lite | Semua | Ringan, cepat, efisien untuk Q&A harian |
| **FLOWMIND-590B** | Gemini 2.5 Flash | Semua | Flagship — versatile, support file & deep thinking |
| **FLOWMIND-PRO** | Gemini 2.5 Pro | Viscount+ | Top-tier reasoning, analisis mendalam, expert coding |

---

### ⚡ Advanced Smart Router

Sistem routing cerdas yang berjalan di backend (Netlify Functions). Request dianalisis lalu diarahkan ke provider terbaik secara otomatis:

```
Request masuk
     ↓
detectRequestType() — baca konten request terakhir
     ↓
Klasifikasi: vision / document / coding / reasoning / general
     ↓
Sort provider pool berdasarkan type compatibility
     ↓
Groq → Gemini → OpenRouter/free
     ↓
Circuit breaker: kalau provider 429/503 → cooldown 5 menit, skip ke next
```

**Provider pool:**

| Provider | Model | Keunggulan |
|----------|-------|-----------|
| **Groq** | Kimi K2, Qwen3-32B | Respons paling cepat |
| **Gemini** | Flash, Flash Lite, Pro | Vision, long context, deep thinking |
| **OpenRouter** | openrouter/auto | Auto-select model gratis terbaik yang tersedia |

---

### 📁 File & Image Upload
- Upload gambar (JPG, PNG, WebP, dll) — dianalisis langsung oleh AI
- Upload PDF — key points di-extract otomatis
- Upload kode (JS, Python, HTML, CSS, JSON, dll) — code review langsung
- Multiple file sekaligus, max 20MB per file
- Preview chip sebelum dikirim, bisa dihapus satu per satu

---

### 🧠 Deep Thinking Mode
Aktif otomatis untuk request kompleks:
- Trigger: teks > 500 karakter, keyword analisis/rancang/implement, atau ada file
- Animated thinking steps card dengan progress visual
- Collapse/expand untuk lihat proses berpikir AI
- Spinner indicator selama proses, checkmark saat selesai

---

### 💬 Streaming Typewriter Effect
Jawaban AI muncul karakter per karakter — persis kayak ChatGPT:
- Adaptive speed: 18–30ms untuk teks biasa, instan untuk code blocks
- Cursor berkedip `▋` selama streaming berlangsung
- Smooth auto-scroll — gak loncat tiba-tiba ke bawah

---

### 📝 Markdown Rendering Lengkap
- ` ``` ` Code blocks dengan tombol copy dan label bahasa
- Tabel markdown → HTML table yang clean
- Ordered & unordered lists
- Blockquote dengan styling khusus
- Horizontal rule, bold, italic, heading H1–H3
- Inline code

---

### 🔐 Authentication & Session
- Register / login via email + password (Supabase Auth)
- Email verification flow
- Session persisten — refresh browser gak logout
- Realtime profile sync via Supabase Realtime channel

---

### 📊 Tier System

| Tier | Chat/hari | Model Access | Harga |
|------|-----------|--------------|-------|
| **FREE** | 15 | 300B, 590B | Gratis |
| **★ SAINT** | 100 | 300B, 590B | Rp 5.000/bln |
| **◆ VISCOUNT** | 500 | 300B, 590B, PRO | Rp 10.000/bln |
| **⚡ ADMIN** | Unlimited | Semua | Internal |

Daily counter reset otomatis tiap tengah malam via Supabase RPC `reset_daily_if_needed`.

---

### 💾 Chat History
- Semua percakapan tersimpan di Supabase per user
- Sidebar riwayat chat dengan title auto-generated dari pesan pertama
- Load session lama — context terjaga penuh
- Delete session individual
- Timestamp update otomatis tiap ada pesan baru

---

### 👤 Profile & Customization
- Ubah username kapan saja
- Set nama panggilan — AI akan selalu memanggil dengan nama itu
- Custom instructions — inject instruksi personal ke setiap percakapan
- Statistik: total chat, tier aktif, tanggal bergabung

---

### 🔑 Public API

FlowMind tersedia sebagai API untuk developer eksternal — format OpenAI-compatible.

**Quick start:**

```bash
curl -X POST https://flowmind.netlify.app/api/v1/chat \
  -H "Authorization: Bearer rzfm-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Halo FlowMind!"}]}'
```

**Tier API:**

| Tier | Limit | Model |
|------|-------|-------|
| `public_free` | 50 req/hari | Qwen3-32B |
| `community` | Unlimited | Kimi K2 |
| `public_paid` | Unlimited | Gemini Flash *(coming soon)* |

Daftar dan kelola API key di [Developer Portal →](https://flowmind.netlify.app/dev.html)

---

### ⚙️ Admin Panel
Dashboard khusus admin:
- Lihat semua user + tier masing-masing
- Upgrade / downgrade tier manual
- Statistik global: total user, total chat hari ini
- Generate API key komunitas
- Monitoring penggunaan

---

## 🛠️ Tech Stack

```
Frontend     HTML5, CSS3, Vanilla JavaScript
Backend      Netlify Functions (Node.js serverless)
Database     Supabase (PostgreSQL + Realtime + Auth)
AI Layer     Groq API · Google Gemini API · OpenRouter API
Hosting      Netlify (CDN global, auto-deploy dari GitHub)
Fonts        Syne · DM Sans · DM Mono
```

---

## 📁 Struktur Project

```
flowmind/
├── index.html                  # Landing page + login/register
├── chat.html                   # Main chat interface
├── profile.html                # User profile & settings
├── admin.html                  # Admin dashboard
├── dev.html                    # Developer portal (API keys)
├── paket.html                  # Pricing page
├── verify.html                 # Email verification handler
├── voice.html                  # Voice mode (WIP)
│
├── persona.js                  # Definisi karakter tiap model AI
├── netlify.toml                # Config Netlify + redirects
├── package.json
│
├── netlify/
│   └── functions/
│       ├── chat.js             # Main AI endpoint — smart router
│       ├── v1-chat.js          # Public API endpoint
│       └── v1-keys.js          # API key CRUD
│
├── dataset/
│   ├── models.js               # Model registry & metadata
│   └── updates.js              # Changelog
│
└── schema.sql                  # Supabase database schema
```

---

## 🗄️ Database Schema

```sql
-- Profil user dengan tier system
user_profiles (id, username, tier, chat_count_today, total_chats, last_reset_date)

-- Sesi percakapan
chat_sessions (id, user_id, title, updated_at)

-- Pesan per sesi
messages (id, session_id, user_id, role, content, created_at)

-- API keys untuk public API
api_keys (id, user_id, key, name, tier, is_active, requests_today, total_requests)

-- Usage log untuk analytics admin
api_usage_log (id, api_key_id, model_used, tier_used, status, created_at)
```

---

## 🔧 Environment Variables

Set di Netlify Dashboard → Site Settings → Environment Variables:

```env
# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=eyJ...        # Service role key — jangan di-commit!

# AI Providers
GEMINI_API_KEY=AIza...
GROQ_API_KEY=gsk_...
OPENROUTER_API_KEY=sk-or-...

# Admin
ADMIN_SECRET=random-secret-string
```

> ⚠️ `SUPABASE_URL` + anon key aman di frontend (by design Supabase, security lewat RLS).
> Yang harus dijaga: `SUPABASE_SERVICE_KEY`, semua API keys, `ADMIN_SECRET`.

---

## 🚀 Deploy

```bash
# 1. Fork / clone repo ini
git clone https://github.com/redzflow/flowmind.git

# 2. Push ke GitHub

# 3. Connect di Netlify → New Site → Import from GitHub

# 4. Set semua environment variables

# 5. Jalankan schema.sql di Supabase SQL Editor

# 6. Done — auto-deploy setiap push ke main
```

---

## 🗺️ Roadmap

### ✅ v3.1 — Selesai
- [x] Multi-model AI (300B / 590B / PRO)
- [x] Smart routing + circuit breaker
- [x] Multi-provider: Groq + Gemini + OpenRouter
- [x] File & image upload
- [x] Deep thinking mode
- [x] Streaming typewriter effect
- [x] Markdown rendering lengkap (table, list, blockquote, code)
- [x] Tier system (Free, Saint, Viscount, Admin)
- [x] Chat history dengan session management
- [x] Profile + custom instructions
- [x] Public API (OpenAI-compatible)
- [x] Developer portal + API key management
- [x] Admin panel

### 🔜 Coming Soon
- [ ] Voice mode — STT + TTS full conversation
- [ ] Public paid API tier
- [ ] RAG — upload dokumen jadi knowledge base personal
- [ ] Plugin system — extend dengan tools eksternal
- [ ] Workspace / Team — multi-member satu akun
- [ ] Analytics dashboard per user
- [ ] FlowMind Mobile App

---

## 🤝 Kontribusi

Semua bentuk kontribusi diterima — bug report, feature request, pull request, atau sekadar bintang di repo ini ⭐

```bash
git checkout -b feat/nama-fitur
git commit -m "feat: deskripsi singkat"
git push origin feat/nama-fitur
# → buat Pull Request
```

---

## 📄 Lisensi

MIT — bebas digunakan dan dimodifikasi dengan tetap mencantumkan credit.

---

<div align="center">

Dibuat dengan ☕ oleh **[AzuyaRedz](https://github.com/azuyaredz)** · **[RedzFlow](https://github.com/redzflow)**

*From Indonesia, for everyone.*

</div>
