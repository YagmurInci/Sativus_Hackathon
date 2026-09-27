# 🐾 PetVerse — Yeni Nesil Bütünleşik Evcil Hayvan Ekosistemi & AI Sağlık Platformu

<div align="center">

![PetVerse Banner](https://images.unsplash.com/photo-1548767797-d8c844163c4c?auto=format&fit=crop&w=1200&q=80)

**"Gençlik Enerjisi Seninle, Sevgin Patilerle!"**  
*Sativus Hackathon 2026 için geliştirilmiş; yapay zekâ destekli ön teşhis, dijital sağlık karnesi, hekim e-reçete portalı, reçeteli ilaç korumalı e-ticaret ve interaktif şehir haritasını bir araya getiren kapsamlı pet platformu.*

<br/>

[![Next.js](https://img.shields.io/badge/Next.js-16.2.4-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.4-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-7.8.0-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/TailwindCSS-v4.0-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Style](https://img.shields.io/badge/Design-Neo--Brutalism-FEE75C?style=for-the-badge&logo=figma&logoColor=black)](#-tasar%C4%B1m-felsefesi-neo-brutalism)

</div>

---

## 📖 İçindekiler

- [🌟 Proje Vizyonu ve Çözülen Problem](#-proje-vizyonu-ve-%C3%A7%C3%B6z%C3%BClen-problem)
- [✨ Öne Çıkan Temel Modüller](#--ne-%C3%A7%C4%B1kan-temel-mod%C3%BCller)
  - [1. 🤖 VetAI — Akıllı Triyaj & AI Ön Teşhis Motoru](#1--vetai--ak%C4%B1ll%C4%B1-triyaj--ai-%C3%B6n-te%C5%9Fhis-motoru)
  - [2. 🩺 PetVerse Care & Hekim Kontrol Merkezi](#2--petverse-care--hekim-kontrol-merkezi)
  - [3. 📑 Dijital Pet-Karne (Sağlık Pasaportu)](#3--dijital-pet-karne-sa%C4%9Fl%C4%B1k-pasaportu)
  - [4. 🛍️ PetVerse Shop & E-Ticaret Ekosistemi](#4-%EF%B8%8F-petverse-shop--e-ticaret-ekosistemi)
  - [5. 🗺️ İnteraktif Canlı Şehir Haritası](#5-%EF%B8%8F-%C4%B0nteraktif-canl%C4%B1-%C5%9Fehir-haritas%C4%B1)
  - [6. 📰 PetVerse Blog & Bilgi Platformu](#6--petverse-blog--bilgi-platformu)
  - [7. ⚡ Yönetici (Admin) Kontrol Paneli](#7-%EF%B8%8F-y%C3%B6netici-admin-kontrol-paneli)
- [🎨 Tasarım Felsefesi: Neo-Brutalism](#-tasar%C4%B1m-felsefesi-neo-brutalism)
- [🏗️ Sistem Mimarisi & Veri Akışı](#%EF%B8%8F-sistem-mimarisi--veri-ak%C4%B1%C5%9F%C4%B1)
- [🗄️ Veritabanı Modelleri (Prisma Schema)](#%EF%B8%8F-veritaban%C4%B1-modelleri-prisma-schema)
- [🔐 Güvenlik, 2FA & Rol Yönetimi](#-g%C3%BCvenlik-2fa--rol-y%C3%B6netimi)
- [🚀 Kurulum ve Yerel Geliştirme](#-kurulum-ve-yerel-geli%C5%9Ftirme)
- [⚙️ Ortam Değişkenleri (.env)](#%EF%B8%8F-ortam-de%C4%9Fi%C5%9Fkenleri-env)
- [🧪 Demo & Test Kullanıcıları](#-demo--test-kullan%C4%B1c%C4%B1lar%C4%B1)
- [📂 Dizin Yapısı](#-dizin-yap%C4%B1s%C4%B1)
- [🤝 Katkıda Bulunma & Lisans](#-katk%C4%B1da-bulunma--lisans)

---

## 🌟 Proje Vizyonu ve Çözülen Problem

Evcil hayvan sahiplenmek büyük bir sorumluluktur; ancak günümüzdeki hizmetler parçalı ve kopuktur:
- Sağlık ve aşı takibi fiziksel defterlerde unutulmakta veya kaybolmaktadır.
- Semptom anında paniğe kapılan hayvan sahipleri internette yanlış bilgilere maruz kalmakta, acil klinik arayışında vakit kaybetmektedir.
- Veterinerler hastanın geçmişine, aşılarına ve geçmiş reçetelerine tek ekrandan hızla erişememektedir.
- Reçeteli özel ilaç ve takviyelerin temini zor olmakta, e-ticaret sitelerinde hekim kontrolü olmaksızın bilinçsiz ilaç satışı risk oluşturmaktadır.

**PetVerse**, tüm bu sorunları **tek bir çatı altında çözen bütünleşik bir ekosistem** sunar:
1. **AI Ön Teşhis**: Gemini 2.5 Flash destekli hekim benzeri ön triyaj ile aciliyet derecesini hesaplar.
2. **Kritik Durum Geolocation**: Yüksek aciliyet saptandığında kullanıcının GPS konumuna en yakın 7/24 nöbetçi kliniği anında bulur.
3. **Uçtan Uca Reçete & Mağaza Entegrasyonu**: Hekim sisteme e-reçete yazar; pet sahibi tek tıkla reçeteli ürününü PetVerse Shop'tan temin eder. Genel vitrinde reçeteli ilaçlar yetkisiz satışa kapalıdır.
4. **Çok Katmanlı Güvenlik**: Veteriner hekim girişleri TOTP tabanlı **İki Aşamalı Doğrulama (2FA - AAL2)** ile güvenceye alınmıştır.

---

## ✨ Öne Çıkan Temel Modüller

### 1. 🤖 VetAI — Akıllı Triyaj & AI Ön Teşhis Motoru
- **Google Gemini 2.5 Flash Entegrasyonu**: Sistem `src/app/api/ai-teshis` route'u üzerinden semptom analizi yapar.
- **Dinamik Soru-Cevap Döngüsü**: VetAI hemen varsayımda bulunmaz; hayvanın türü, yaşı, ateş durumu, semptom süresi ve iştah kaybı gibi kritik sorularla durumu netleştirir.
- **Yapılandırılmış JSON Çıktısı**: Nihai analizde aciliyet seviyesi (`Yüksek`, `Orta`, `Düşük`), önerilen birim (`Dahiliye`, `Cerrahi`, `Dermatoloji`, `Genel Muayene`, `Kuaför`) ve hekime iletilecek tıbbi klinik özeti üretir.
- **Konum Tabanlı Acil Triyaj (Haversine Formülü)**: Semptom "Yüksek Aciliyet" sınıfına girerse, tarayıcı GPS koordinatları kullanılarak en yakın acil poliklinik hesaplanır ve kullanıcı doğrudan yönlendirilir.
- **Global Rehber Asistan (`FloatingAIBot`)**: Sayfa genelinde yüzen bot; ziyaretçilerin genel pet bakımı ve platform rehberliği sorularını yanıtlar (`/api/ai-global`).

### 2. 🩺 PetVerse Care & Hekim Kontrol Merkezi
- **Hekim Paneli (`/hekim`)**: Gelen randevu taleplerini, VetAI ön teşhis özetini ve aciliyet derecelerini inceleme, onaylama veya reddetme.
- **E-Reçete Oluşturma (`/hekim/recete-yaz`)**: Muayene sonrası teşhis notu düşme, hasta seçme ve PetVerse veritabanındaki onaylı medikal ürünlerden dozaj belirterek doğrudan dijital reçete yazma.
- **Aşı Kaydı Girişi (`/hekim/asi-ekle`)**: Uygulanan aşıları, sonraki aşı tarihlerini ve veteriner hekim imzasını pet profiline işleme.
- **Randevu & Slot Yönetimi (`/hekim/ayarlar`)**: Hekimin çalışma günlerini, muayene saat aralıklarını ve randevu kapasitesini belirlemesi.

### 3. 📑 Dijital Pet-Karne (Sağlık Pasaportu)
- **Akıllı Sekmeler (`/pet-karne`)**:
  - 💉 **Aşı Takvimi**: Geçmiş aşılar, periyodik aşılar ve yaklaşan hatırlatıcılar.
  - 💊 **Reçeteler**: Hekimlerin yazdığı dozajlı reçeteler ve doğrudan sepete aktarma imkânı.
  - 🩻 **Röntgen & Tetkikler**: Dijital radyoloji görüntüleri ve hekim tetkik raporları.
  - 📅 **Randevular**: Geçmiş ve planlanan veteriner randevularının durum takibi.

### 4. 🛍️ PetVerse Shop & E-Ticaret Ekosistemi
- **Reçeteli İlaç Koruması**: Reçeteli ilaçlar vitrinde genel halka açık olarak satılmaz (`NOT: { category: 'Reçeteli İlaç' }`), yalnızca hekim reçetesiyle erişilebilir.
- **Zengin Kategori & Arama**: Kedi, Köpek, Kuş, Kemirgen, Balık, Mama, Aksesuar, Sağlık, Oyuncak kategorileri ve anlık harf tamamlama (`Smart Search Suggestions`).
- **Ürün İncelemeleri & Soru-Cevap**: Kullanıcıların ürün altına soru sorması, yönetici/hekim yanıtları ve yıldızlı puanlama sistemi.
- **Kupon & İndirim Motoru**: Yüzdelik indirim kuponları, tekil kullanım kısıtları (`UsedCoupon`), sepet tutarı validasyonu.
- **Sipariş & Adres Defteri**: Supabase kullanıcısına bağlı kayıtlı adresler, dinamik kargo maliyeti, sipariş takibi ve `Reorder` (tek tıkla yeniden sipariş).
- **Akıllı Donanım Quiz'i**: Hayvan sahibinin yaşam tarzına göre PetVerse GPS Tasma, Akıllı Çip veya Ev İçi İzleme Kamerası öneren test (`QuizSection`).

### 5. 🗺️ İnteraktif Canlı Şehir Haritası
- **Leaflet & OpenStreetMap**: Harita üzerinde veteriner klinikleri, pet shop'lar, pet otelleri, kuaförler ve hayvan barınakları.
- **Kategori Filtreleme**: Tek tıkla sadece 24 saat açık acil klinikleri veya kuaförleri filtreleme.
- **Mesafe ve Rota Bilgisi**: Seçilen noktanın telefon, adres, çalışma saatleri ve harita pin koordinatları.

### 6. 📰 PetVerse Blog & Bilgi Platformu
- Kategori bazlı (Sağlık, Beslenme, Eğitim, Teknoloji) zengin blog içerikleri.
- Okuma süresi göstergeleri, uzman yazar künyesi ve öne çıkan rehber makaleler.

### 7. ⚡ Yönetici (Admin) Kontrol Paneli
- **Ürün Yönetimi (`/admin`)**: Yeni ürün ekleme, fiyat/stok güncelleme, kategori yönetimi, görsel yükleme ve toplu ürün silme (bulk delete).
- **Müşteri Soruları Masası (`/admin/sorular`)**: Ürünler hakkında yöneltilen soruları yanıtlama, yayına alma veya arşivleme.
- **Rol Tabanlı Koruma**: Sadece `admin` rolüne sahip kullanıcılar oturum açabilir.

---

## 🎨 Tasarım Felsefesi: Neo-Brutalism

PetVerse, alışılagelmiş donuk ve birbirinin kopyası sağlık arayüzleri yerine **Neo-Brutalism** tasarım akımını benimsemiştir:
- **Kalın Siyah Konturlar (`brutal-border`)**: 2px ve 4px net siyah çerçeveler.
- **Sert ve Dinamik Gölgeler (`brutal-shadow`)**: 4px ila 12px aralığında, tıklama anında fiziksel hissiyat veren `translate(4px, 4px)` mikro etkileşimleri.
- **Canlı ve Kontrastlı Renk Paleti**:
  - 🟡 Pastel Sarı (`#fde047`) — Enerji & Mağaza
  - 🔵 Yumuşak Mavi (`#93c5fd`) — Güven & Hekim Hizmetleri
  - 🟢 Nane Yeşili (`#86efac`) — Sağlık & Doğallık
  - 🔴 Yumuşak Mercan (`#fca5a5`) — Acil Durum & Uyarılar
- **Framer Motion & Canvas Confetti**: Başarılı randevu ve siparişlerde kullanıcıyı ödüllendiren kutlama efektleri.

---

## 🏗️ Sistem Mimarisi & Veri Akışı

```mermaid
flowchart TD
    subgraph Kullanıcı_Arayüzü [Frontend - Next.js 16 App Router]
        Home["🏠 Tanıtım & Landing"]
        VetAI["🤖 VetAI Triyaj & Chat"]
        Karne["📑 Dijital Pet-Karne"]
        Shop["🛍️ PetVerse Mağaza"]
        Map["🗺️ İnteraktif Harita"]
        HekimDash["🩺 Hekim Portalı (2FA)"]
        AdminDash["⚡ Admin Paneli"]
    end

    subgraph API_ve_Server_Actions [Backend Logic]
        RouteAI["/api/ai-teshis & /api/ai-global"]
        ActionsAuth["app/actions/auth.ts"]
        ActionsStore["app/actions/store.ts"]
        ActionsHekim["(rezervasyon)/hekim/actions.ts"]
        ActionsAdmin["app/actions/admin.ts"]
    end

    subgraph Dış_Servisler [Dış Entegrasyonlar]
        Gemini["✨ Google Gemini 2.5 Flash"]
        SupaAuth["🔐 Supabase Auth & MFA (TOTP)"]
        LeafletOSM["🗺️ OpenStreetMap & Geolocation"]
    end

    subgraph Veri_Katmanı [Veritabanı]
        Prisma["⚡ Prisma ORM"]
        Postgres[("🐘 Supabase PostgreSQL")]
    end

    %% İlişkiler
    VetAI --> RouteAI --> Gemini
    VetAI -->|Yüksek Aciliyet| LeafletOSM
    HekimDash --> ActionsHekim
    HekimDash -.->|2FA Kontrolü| SupaAuth
    Shop --> ActionsStore
    AdminDash --> ActionsAdmin
    ActionsAuth --> SupaAuth

    ActionsStore --> Prisma
    ActionsHekim --> Prisma
    ActionsAdmin --> Prisma
    Prisma --> Postgres
```

---

## 🗄️ Veritabanı Modelleri (Prisma Schema)

| Model | Açıklama |
|---|---|
| `Provider` | Veteriner hekim veya klinik profili (puan, adres, uzmanlık). |
| `Slot` | Hekimlerin randevuya açık olduğu zaman dilimleri. |
| `Appointment` | Randevu kaydı, hasta bilgileri ve **VetAI ön teşhis sonuçları** (`aiDiagnosis`, `aiAciliyet`, `aiHizmet`, `aiOzeti`). |
| `Pet` | Kullanıcıya ait evcil hayvan kartı (tür, ırk, yaş, kilo, fotoğraf). |
| `Vaccination` | Aşı takvimi, yapılan ve sonraki periyodik aşı tarihleri. |
| `Prescription` | Hekimin yazdığı resmi e-reçete ve teşhis raporu. |
| `PrescriptionItem` | Reçetede yer alan ilaç/ürün, dozaj ve mağaza eşleşmesi. |
| `Product` | E-ticaret ürünleri, stok, kategori ve fiyat bilgileri. |
| `Review` | Doğrulanmış kullanıcıların ürün puanları ve yorumları. |
| `ProductQuestion` | Ürün detayında sorulan sorular ve verilen yanıtlar. |
| `Order` & `OrderItem` | Tamamlanan siparişler, kargo, vergi ve kalem dökümleri. |
| `Address` | Kullanıcı adres defteri (il, ilçe, açık adres). |
| `Coupon` & `UsedCoupon`| İndirim kuponları ve kullanıcı bazlı tekil kullanım takibi. |

---

## 🔐 Güvenlik, 2FA & Rol Yönetimi

PetVerse, hassas sağlık ve sipariş verilerini korumak için katı yetkilendirme standartları uygular:

1. **Supabase Auth & Session Middleware**: Oturum çerezleri `src/middleware.ts` üzerinden doğrulanır.
2. **Rol Tabanlı Erişim Kontrolü (RBAC)**:
   - `admin`: Sadece `/admin` sayfalarına erişebilir.
   - `vet`: Sadece hekim portalı (`/hekim`) ve reçete yazma işlemlerine yetkilidir.
   - `patient` / `store_customer`: Mağaza, karne ve randevu alma işlemlerine yetkilidir.
3. **Veteriner 2FA / MFA (AAL2 Seviyesi)**: Hekim hesapları, `Authenticator App (TOTP)` ile iki aşamalı doğrulamayı tamamlamadan hasta kayıtlarına ve reçete paneline erişemez.
4. **KVKK / Veri Gizliliği Uyumu (`deleteAccountAction`)**: Kullanıcı hesabını sildiğinde ilgili tüm evcil hayvan kayıtları, aşı geçmişi, kupon kullanımları ve sipariş ilişkileri güvenli bir şekilde cascade delete kuralıyla temizlenir.

---

## 🚀 Kurulum ve Yerel Geliştirme

### Gereksinimler
- **Node.js**: v20.x veya v22.x
- **Paket Yöneticisi**: `npm` veya `pnpm`
- **PostgreSQL / Supabase** hesabı
- **Google AI Studio** API anahtarı (Gemini için)

### Adım Adım Kurulum

1. **Depoyu Klonlayın**:
   ```bash
   git clone https://github.com/YagmurInci/Sativus_Hackathon.git
   cd Sativus_Hackathon
   ```

2. **Bağımlılıkları Yükleyin**:
   ```bash
   npm install
   ```

3. **Ortam Değişkenlerini Tanımlayın**:
   Kök dizinde bir `.env.local` dosyası oluşturun ve gerekli anahtarları girin (aşağıdaki şablona bakın).

4. **Veritabanı Şemasını Eşitleyin (Prisma)**:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Geliştirme Sunucusunu Başlatın**:
   ```bash
   npm run dev
   ```
   Uygulama varsayılan olarak [http://localhost:5678](http://localhost:5678) (veya `3000`) adresinde çalışacaktır.

---

## ⚙️ Ortam Değişkenleri (.env)

Projenin çalışması için `.env.local` dosyasında bulunması gereken değişkenler:

```env
# ─── Supabase Bağlantısı ──────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="your-anon-key"

# ─── Prisma & PostgreSQL ─────────────────────────────────
DATABASE_URL="postgresql://postgres:[PASSWORD]@[HOST]:5432/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres:[PASSWORD]@[HOST]:5432/postgres"

# ─── Google Gemini Yapay Zekâ API ────────────────────────
GEMINI_API_KEY="AIzaSy..."
```

---

## 🧪 Demo & Test Kullanıcıları

Hackathon jürisi ve geliştiricilerin test edebilmesi için tanımlanmış hazır test profilleri:

| Rol | E-Posta | Şifre | Erişim Alanı |
|---|---|---|---|
| **Yönetici (Admin)** | `admin@petverse.com` | `Sativus.12345_` | `/login` (Yönetici Sekmesi) → `/admin` |
| **Veteriner Hekim** | `zeynep@petverse.com` | `Sativus.12345_` | `/care-login` (Hekim Sekmesi + 2FA) → `/hekim` |
| **Hasta / Kullanıcı** | `yagmur@petverse.com` | `petverse` | `/login` veya `/care-login` → `/urunler`, `/pet-karne` |

*Not: Yeni admin veya kullanıcı tohumlamak için kök dizindeki `node seedUsers.js` veya `node register_admins.js` betiklerini çalıştırabilirsiniz.*

---

## 📂 Dizin Yapısı

```text
├── prisma/
│   └── schema.prisma            # PostgreSQL Prisma veri modelleri
├── public/                      # Statik medya ve ürün görselleri
├── src/
│   ├── app/
│   │   ├── (auth)/              # Giriş (Login) & Kayıt (Register) sayfaları
│   │   ├── (magaza)/            # E-Ticaret: Ürünler, Sepet, Ödeme, Profil
│   │   ├── (rezervasyon)/       # Care Portalı: Randevu, Hekim Masası, Pet-Karne
│   │   ├── (tanitim)/           # Landing page, Blog, Haritalar
│   │   ├── actions/             # Next.js Server Actions (store, auth, admin, pet)
│   │   ├── admin/               # Neo-brutalist Admin Yönetim Paneli & Sorular
│   │   ├── api/
│   │   │   ├── ai-global/       # Gezici AI rehber asistan route'u
│   │   │   └── ai-teshis/       # Çok turlu Gemini ön teşhis & triyaj route'u
│   │   ├── globals.css          # Tailwind v4 & Neo-Brutalism CSS kuralları
│   │   └── layout.tsx           # Kök uygulama şablonu
│   ├── components/              # Yeniden kullanılabilir UI ve bölüm bileşenleri
│   │   ├── hekim/               # Randevu onay/ret, reçete formları
│   │   ├── tanitim/             # Hero, Navbar, BlogCard, Leaflet Map bileşeni
│   │   └── ui/                  # Buton, Kart, Rozet, FloatingAIBot bileşenleri
│   ├── context/                 # CartContext, FavoritesContext, ToastContext
│   ├── data/                    # mapLocations.ts (Veteriner, barınak koordinatları)
│   ├── lib/                     # Prisma client singleton
│   ├── middleware.ts            # Supabase session kontrolü
│   └── utils/                   # Supabase client/server oluşturucuları
├── next.config.ts               # Next.js 16 konfigürasyonu
└── package.json                 # Bağımlılıklar ve npm scriptleri
```

---

## 🤝 Katkıda Bulunma & Lisans

Bu proje **Sativus Hackathon 2026** kapsamında geliştirilmiştir.

1. Depoyu Fork'layın (`Fork`)
2. Özellik dalı oluşturun (`git checkout -b feature/YeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: Yeni özellik eklendi'`)
4. Dalınıza push yapın (`git push origin feature/YeniOzellik`)
5. Bir **Pull Request (PR)** açın

Bu yazılım [MIT Lisansı](LICENSE) altında sunulmaktadır.

<div align="center">
  <b>🐾 PetVerse — Patili Dostlarımızın Sağlığı ve Mutluluğu İçin Sevgiyle Geliştirildi.</b>
</div>
