# ⚡ ElectromTech StockFlow — Kurumsal Stok & Proje Yönetim Sistemi

<div align="center">

  ![ElectromTech StockFlow Logo](./ikon_StokFlow.png)

  ### **ElektromTech Elektronik İçin Geliştirilmiş Tam Yığın (Full-Stack) PWA Stok & Proje Takip Platformu**

  [![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![Express.js](https://img.shields.io/badge/Express-4.19-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15.0-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
  [![Prisma ORM](https://img.shields.io/badge/Prisma-6.0-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
  [![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
  [![PWA Ready](https://img.shields.io/badge/PWA-Offline--First-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)

</div>

---

## 📖 Proje Hakkında

**ElectromTech StockFlow**, elektronik bileşenler (SMD/THT dirençler, kondansatörler, entegreler, yarı iletkenler vb.) ve üretim projeleri yönetimi için özel olarak tasarlanmış, **Progressive Web App (PWA)** standartlarında geliştirilmiş kurumsal bir stok takip ve proje atama sistemidir.

Depo ve saha çalışanlarının zayıf veya kesintili internet bağlantılarında bile **çevrimdışı (offline-first)** stok sayımı yapabilmesini, internet geldiğinde otomatik senkronizasyon sağlayan mimarisi ile kesintisiz bir iş akışı sunar.

---

## ✨ Öne Çıkan Özellikler

### 📊 1. Canlı & İnteraktif Dashboard (Analytics)
- **Stok Özeti Kartları:** Toplam Ürün Sayısı, Toplam Stok Miktarı, Kritik Stok Uyarısı, Günlük Stok Giriş/Çıkış Hareketleri ve En Çok Kullanılan Malzeme analizi.
- **Dinamik Grafikler:** Recharts destekli Kategori Dağılım Donut Chart ve Kritik Stok Seviyeleri (Progress Bar).
- **Hızlı Erişim Grid'i:** Kategori bazlı stok miktarlarına doğrudan erişim paneli.

### 📋 2. Proje Yönetimi ve Çift Yönlü Malzeme Ataması
- **Proje CRUD & Takibi:** Proje oluşturma, düzenleme, silme ve durum yönetimi (*Planlama, Aktif, Tamamlandı, İptal*).
- **Esnek Ürün Bağlama:**
  1. Proje oluşturma modalında sistemdeki malzemelerden stok miktarı ve not belirterek ürün ekleme.
  2. Ürün Detay Sayfası (`ProductDetailPage`) üzerinden malzemeleri projelere bağlama veya çıkarma.

### 🌳 3. Çok Katmanlı Özyinelemeli Kategori Mimarisi
- Sınırsız derinlikte alt kategori desteği (ör: *Pasif Elemanlar ➔ Direnç ➔ SMD Direnç ➔ 0805 Kılıf*).
- PostgreSQL **Recursive CTE** (Common Table Expression) optimizasyonu sayesinde 85ms altı milisaniyelik hiyerarşik sorgu yanıtları.
- Kategoriye özel dinamik form parametreleri (Direnç için *Tolerans/Watt*, Kondansatör için *Kapasite/Voltaj*).

### ⚡ 4. Çevrimdışı (Offline-First) ve PWA Mimarisi
- `Dexie.js` (IndexedDB) yerel tarayıcı veritabanı entegrasyonu.
- İnternet kesildiğinde yapılan tüm stok hareketlerinin `syncQueue` yapısında saklanması ve bağlantı döndüğünde otomatik sunucu senkronizasyonu.
- Mobil cihazlarda yerel uygulama hissi veren **5 sekmeli responsive Bottom Navigation** ve yükleme istemi.

### 🔒 5. Güvenlik ve Denetim Kayıtları (Audit Logs)
- **JWT Yetkilendirme:** 15 dakikalık Access Token ve HTTP-Only Cookie bazlı Refresh Token rotasyonu.
- **Optimistic Locking:** Eşzamanlı stok güncellemelerinde çakışmayı önleyen `version` alanlı veri bütünlüğü kontrolü.
- **Audit Logs:** Sistemdeki her ürün ekleme, stok düşme veya güncelleme eyleminin öncesi/sonrası JSON snapshot kaydedimi.
- **Web Push Bildirimleri:** Kritik stok sınırının altına düşen ürünlerde anlık tarayıcı/mobil bildirimi.

---

## 🛠️ Teknoloji Yığını (Tech Stack)

### **Frontend**
- **Core:** React 18, TypeScript, Vite
- **Styling:** Tailwind CSS, Shadcn UI, Lucide Icons, Glassmorphism UI
- **State & Data:** TanStack Query (React Query v5), Context API
- **Charts:** Recharts
- **Offline DB:** Dexie.js (IndexedDB)
- **PWA:** Vite PWA Plugin, Workbox Service Worker

### **Backend**
- **Runtime:** Node.js (v20 LTS), Express.js (TypeScript)
- **ORM:** Prisma ORM v6
- **Database:** PostgreSQL 15 (Docker & Supabase Cloud uyumlu)
- **Security:** Bcrypt.js, JSON Web Tokens (JWT), Express Rate Limit, Helmet, CSRF Protection
- **Push:** Web-Push VAPID Protocol

### **DevOps & Altyapı**
- **Containerization:** Docker & Docker Compose (Multi-stage Nginx + Node.js build)
- **Web Server:** Nginx Stable Alpine

---

## 📂 Proje Dizin Yapısı

```text
ElektromTech_Stok/
├── backend/                  # Express.js RESTful API & Prisma ORM
│   ├── prisma/
│   │   ├── schema.prisma     # Veritabanı Modelleri (Product, Category, Project, User...)
│   │   └── migrations/       # Veritabanı Migrasyon Kayıtları
│   ├── src/
│   │   ├── controllers/      # API Mantık İletimi (products, projects, dashboard...)
│   │   ├── routes/           # Endpoint Tanımları
│   │   ├── middlewares/      # Auth, Rate Limit, Audit Log Middleware'leri
│   │   └── sync-data.ts      # Canlı/Lokal Veri Aktarım Scripti
│   └── Dockerfile
├── docs/                     # Görsel ve Ekran Görüntüsü Varlıkları
│   └── screenshots/          # README Ekran Görüntüleri
├── frontend/                 # React + TypeScript Vite PWA
│   ├── src/
│   │   ├── api/              # Axios Client & Offline Fallback Fonksiyonları
│   │   ├── components/       # UI & Layout Bileşenleri
│   │   ├── pages/            # Ekranlar (Dashboard, Projects, Search, Settings...)
│   │   ├── lib/              # Dexie.js Önbellek Mimarisi
│   │   └── types/            # TypeScript Interface & Enum Tanımları
│   └── Dockerfile
├── docker-compose.yml        # Yerel geliştirme / test konteynerleri
├── docker-compose.prod.yml   # Sunucu (production) konteynerleri
├── docs/production-runbook.md # Kurulum, migration ve yedekleme adımları
└── README.md
```

---

## 🚀 Hızlı Kurulum ve Çalıştırma

### 🐳 Yöntem A: Docker Compose İle (Önerilen)

Yerel test için `docker-compose.yml`, sunucu için `docker-compose.prod.yml` kullanılır.

```bash
# 1. Depoyu klonlayın
git clone https://github.com/harunislam01/StokFlow.git
cd StokFlow

# 2. Yerel yığını başlatın (demo hesaplar açık)
docker compose up -d --build
```

Uygulama yayında:
- 🌐 **Frontend:** [http://localhost](http://localhost) (Port 80)
- 🔌 **Backend API:** [http://localhost:5000](http://localhost:5000)

> Yerel yığında `admin` / `admin123` hazır gelir. Bu hesap production dosyasında oluşmaz (bkz. aşağıdaki bölüm).

---

### 💻 Yöntem B: Lokal Geliştirme (Development)

#### 1. Backend Kurulumu
```bash
cd backend
npm install
npx prisma db push
npx prisma db seed
npm run dev
```

#### 2. Frontend Kurulumu
```bash
cd frontend
npm install
npm run dev
```

Erişim: `http://localhost:5173`

#### 3. Demo Verisi (sunum / test için)
```bash
cd backend
npm run seed   # idempotent: tekrar çalıştırmak veriyi bozmaz
```

Seed; kategori ağacını, 5 tedarikçiyi, 50+ gerçekçi elektronik bileşeni, geçmiş stok hareketlerini, kritik stok bildirimlerini ve 3 örnek projeyi ekler.

| Kullanıcı | Şifre | Rol |
| --- | --- | --- |
| `admin` | `admin123` | Yönetici |
| `user` | `user123` | Kullanıcı |
| `depo` | `depo123` | Kullanıcı (depo) |

> ⚠️ Bu demo hesaplar yalnızca yerel yığın içindir. `docker-compose.prod.yml` içinde demo hesaplar varsayılan olarak kapalıdır ve `admin` yalnızca `SEED_ADMIN_PASSWORD` verilirse oluşur.

---

## 🚢 Production'a Dağıtım

Ayrıntılı adımlar (migration, yedekleme, geri yükleme) için `docs/production-runbook.md` dosyasına bakın.

```bash
cp .env.example .env                 # değerleri doldurun (aşağıdaki tablo)
docker compose -f docker-compose.prod.yml build
docker compose -f docker-compose.prod.yml up -d db
# Mevcut (db push ile kurulmuş) bir veritabanı varsa: runbook bölüm 2
docker compose -f docker-compose.prod.yml up -d
```

Kök `.env` içinde bulunması gerekenler:

| Değişken | Açıklama |
| --- | --- |
| `POSTGRES_PASSWORD` | Zorunlu. Yalnızca harf, rakam, `-`, `_` kullanın. |
| `JWT_SECRET` / `JWT_REFRESH_SECRET` | Zorunlu, en az 32 karakter ve birbirinden farklı. Eksikse backend başlamaz. |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` | Web push bildirimleri için (`npx web-push generate-vapid-keys`). |
| `CORS_ORIGIN` | Aynı origin (nginx `/api` proxy) için boş bırakın; farklı domain varsa tam URL yazın. |
| `APP_PORT` | Varsayılan `80`. Host nginx `nginx.prod.conf` bu porta proxy yapar. |
| `SEED_ON_START` | Varsayılan `false`. Sadece ilk açılışta `true` yapın. |
| `SEED_ADMIN_PASSWORD` | İlk admin şifresi. Boşsa ve admin yoksa admin oluşturulmaz. |
| `SEED_DEMO_USERS` | Varsayılan `false`. Production'da demo hesap açılmaz. |

Notlar:
- Backend açılışta `prisma migrate deploy` çalıştırır, ardından `SEED_ON_START=true` ise seed, sonra `node dist/index.js` başlar. `migrate reset` kullanılmaz.
- Seed var olan kayıtları ezmez: kullanıcı şifresi, ürün stoğu ve kategori/tedarikçi kayıtları korunur.
- `GET /health` endpoint'i backend healthcheck'i olarak kullanılır; frontend backend sağlıklı olmadan başlamaz.
- Production'da çerezler `secure` işaretlenir; bu yüzden HTTPS zorunludur (`nginx.prod.conf` + Let's Encrypt).
- Frontend production build'i `/api` same-origin yolunu kullanır; API başka domaindeyse `npm run build` öncesi `VITE_API_URL` verin.

---

## 🌐 API Uç Noktaları (Endpoints Summary)

### **Auth & Kullanıcılar**
- `POST /api/login` — Kullanıcı girişi & Refresh Cookie üretimi
- `POST /api/refresh-token` — Access Token yenileme
- `GET /api/users` — Kullanıcı listesi *(Admin)*

### **Ürünler & Stok**
- `GET /api/products` — Filtrelenebilir ürün listesi
- `POST /api/products` — Yeni ürün oluşturma *(Admin)*
- `PUT /api/products/:id` — Ürün güncelleme (Optimistic Locking)
- `POST /api/products/import` — Toplu Excel/JSON ürün aktarımı
- `DELETE /api/products/clear-samples` — Örnek test verilerini sıfırlama

### **Projeler (Projects)**
- `GET /api/projects` — Tüm projeleri ve malzeme sayılarını listeleme
- `POST /api/projects` — Yeni proje oluşturma ve malzeme ekleme
- `POST /api/projects/:id/products` — Projeye ürün atama / çıkarma

---

## 👤 Geliştirici & İletişim

- **Geliştirici:** Mehmet Demir
- **Website & Blog:** [mehmetdemir.blog](https://mehmetdemir.blog/)
- **LinkedIn:** [Mehmet Demir](https://www.linkedin.com/in/mehmet-demir-35b720207)
- **GitHub:** [@mhmtdmr155](https://github.com/mhmtdmr155)
- **Firma / Müşteri:** ATN Yazılım — ElektromTech Elektronik
- **Lisans:** [MIT License](LICENSE)
