<div align="center">

# Zephyr

**Belediyeler için yapay zekâ destekli kentsel temizlik ve saha karar destek platformu.**

<p>
  <img src="https://img.shields.io/badge/Go-Backend-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Next.js-TypeScript-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/AI-Qwen3--VL%20%2B%20Gemini-2563eb?style=flat-square" alt="AI" />
  <img src="https://img.shields.io/badge/KVKK-Uyumlu-16a34a?style=flat-square" alt="KVKK" />
</p>

<p>
  <a href="#genel-bakış">Genel Bakış</a> ·
  <a href="#teknoloji-yığını">Teknoloji</a> ·
  <a href="#depo-yapısı">Depo Yapısı</a> ·
  <a href="#kurulum">Kurulum</a> ·
  <a href="#belgeler">Belgeler</a> ·
  <a href="#ekip">Ekip</a>
</p>

</div>

---

## Genel Bakış

Belediye temizlik ekipleri çoğu zaman kirliliğin gerçekte nerede biriktiğine dair anlık veri olmadan sabit güzergâhlarda çalışır. **Zephyr**, kamusal sokak görüntülerini analiz ederek uygulanabilir temizlik önceliklerine dönüştürür *(Cursor Hackathon 2026: AI-Driven Kentsel Çözümler)*.

| Aşama | Açıklama |
| :--- | :--- |
| **1. Topla** | Google Street View API üzerinden sokağın 4 yönü (ön, arka, sağ, sol) alınır; yüzler ve plakalar kaynağında bulanıklaştırılır. |
| **2. Tespit Et** | Çok-kipli görsel-dil modeli (`Qwen/Qwen3-VL-8B-Instruct`) çöp, dolu kutu, yol hasarı, moloz ve grafitiyi önem/güven skoruyla tespit eder. |
| **3. Raporla** | **Gemini** (yedek: Hugging Face / yerel özet) ile saha raporu üretilir ve sorumlu belediye ekibi önerilir. |
| **4. Önceliklendir** | Go backend ve Next.js paneli üzerinden 360° Street View, kayıt geçmişi ve öncelik panosu sunulur. |

---

## Teknoloji Yığını

| Katman | Teknoloji |
| :--- | :--- |
| **Web Paneli** | Next.js + TypeScript (`web/`) — Analiz, Kayıtlar, Öncelik Panosu ve 360° Street View |
| **Backend & Kimlik** | Go (`masterfabric-go` mimarisi) — JWT + RBAC + PostgreSQL (`backend/`) |
| **Görsel Tespit (AI)** | Hugging Face `Qwen/Qwen3-VL-8B-Instruct` *(yedek: Google Cloud Vision → `facebook/detr-resnet-50`)* |
| **Saha Raporu (AI)** | Google Gemini *(yedek: Hugging Face metin → yerel özet)* |
| **Harita & Veri** | Google Street View Static API, Geocoding API, Maps Embed API |
| **Yayın (Deploy)** | Vercel (`web`) · Render.com (`backend` + PostgreSQL) |

---

## Depo Yapısı

```text
zephyr-ai-urban-solutions/
├── web/          # Next.js web paneli ve AI inference API route'ları
├── backend/      # Go backend (masterfabric-go + Zephyr kayıt API'si)
├── docs/         # Proje, mimari, hackathon ve KVKK belgeleri
├── .cursor/      # Cursor kuralları (rules) ve geliştirme standartları
└── render.yaml   # Render.com backend + PostgreSQL blueprint tanımı
```

---

## Kurulum

### 1. Web Paneli (`web/`)

```bash
cd web
npm install
cp .env.example .env.local   # API anahtarlarını doldurun
npm run dev                  # http://localhost:3000
```

> API anahtarları girilmeden de panel örnek (mock) verilerle çalışır. Gerçek analiz için `GOOGLE_STREET_VIEW_API_KEY` ve `HUGGINGFACE_API_TOKEN` gereklidir.

### 2. Backend (`backend/`)

Yalnızca Zephyr kayıt API'sini bellek-içi depoyla (PostgreSQL olmadan) hızlıca başlatmak için:

```bash
cd backend
go run ./cmd/zephyr          # http://localhost:8080
```

Tam platformu (PostgreSQL / Redis / Kafka ile) çalıştırmak için:

```bash
cd backend
make run                     # Docker gerektirir
```

<details>
<summary><strong>Ortam Değişkenleri, API Uçları ve Deploy Detayları</strong></summary>

#### Web Ortam Değişkenleri (`web/.env.local`)

| Değişken | Açıklama |
| :--- | :--- |
| `GOOGLE_STREET_VIEW_API_KEY` | Google Street View & Geocoding API anahtarı (sunucu tarafı) |
| `HUGGINGFACE_API_TOKEN` | Hugging Face Inference API token'ı |
| `HF_VISION_MODEL` | Görsel tespit modeli (varsayılan: `Qwen/Qwen3-VL-8B-Instruct`) |
| `GEMINI_API_KEY` | Kapsamlı saha raporu üretimi için Gemini API anahtarı |
| `NEXT_PUBLIC_MAPS_EMBED_KEY` | İnteraktif 360° Street View için Maps Embed anahtarı |
| `NEXT_PUBLIC_BACKEND_URL` | Go backend adresi (boş bırakılırsa `localStorage` demo modu çalışır) |

#### Temel Kayıt API Uçları (`{ success, data }` REST zarfı)

- `POST /api/v1/records` — Yeni analiz kaydı ekle
- `GET /api/v1/records` — Kayıtları listele
- `GET /api/v1/records/stats` — Toplu istatistikler
- `GET /health/live` — Canlılık kontrolü

#### Deploy (Render + Vercel)

- **Backend (Render.com):** Kökteki `render.yaml` Blueprint olarak bağlandığında PostgreSQL + `zephyr-backend` otomatik kurulur.
- **Web (Vercel):** `Root Directory` olarak `web` seçilip yukarıdaki ortam değişkenleri tanımlanır.

</details>

---

## KVKK ve Veri Güvenliği

- **Yalnızca cansız kent objeleri:** Sistem enum ile yalnızca çöp, dolu kutu, yol hasarı, moloz ve grafitiyi hedefler; insan veya araçlar kirlilik skoruna katılmaz.
- **Kişisel veri işlenmez:** Yüz tanıma, plaka okuma veya kişi takibi yapılmaz; Street View görüntüleri kaynağında Google tarafından anonimleştirilir.
- **Veri minimizasyonu:** Ham görüntüler kalıcı olarak saklanmaz, yalnızca analiz skorları tutulur.

---

## Belgeler

| Belge | Bağlantı |
| :--- | :--- |
| Proje Raporu | [`docs/PROJE_RAPORU.md`](docs/PROJE_RAPORU.md) |
| Mimari & Klasör Yapısı | [`docs/MIMARI.md`](docs/MIMARI.md) |
| Hackathon Raporu | [`docs/HACKATHON_RAPORU.md`](docs/HACKATHON_RAPORU.md) |
| KVKK Veri İmha Belgesi | [`docs/KVKK_VERI_IMHA_BELGESI.md`](docs/KVKK_VERI_IMHA_BELGESI.md) |
| Sunum | [`docs/Zephyr.ppsx`](docs/Zephyr.ppsx) |

## Ekip

| Rol | Üyeler |
| :--- | :--- |
| **Backend / AI & Web** | Mert Ali Işık, Yunus Emre Günaydın |
| **Mobil Geliştirici** | Asaf Güner |
| **Dokümantasyon** | Ege Dündar |

---

<sub>Cursor Hackathon 2026 için geliştirilmiştir.</sub>
