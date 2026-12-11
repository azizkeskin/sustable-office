# 01 — Analiz ve teknik plan: IS-202612051706 Ana ekran (Dashboard)

Yazan: IT Direktörü (kod analizi + plan) · Sürüm: kullanıcı kararları işlendi (2026-12-05), Onay 1 bekliyor
Kaynak: `kaynak/Açılış Sayfası.docx` (7 User Story). KK metinleri dokümandan alınmıştır; görsel ile yazılı KK
çeliştiğinde yazılı KK esastır (bkz. `00-talep.md`).

## Amaç
Login sonrası açılan genel ana ekranı, kullanıcının yetkili olduğu ürünlere hızlı erişim veren, seçtiği KPI ve
grafiklerle kişiselleştirilebilen, detaylı analiz ve lokasyon görünümü sunan tek bir "Sustable Ana Ekran"a
dönüştürmek. Veri Girişçisi deneyimi değişmez.

## Mevcut durum (`feature/dashboard`, koddan doğrulandı)

### Frontend (`sustable-frontend`)
- Login sonrası `COMPANY` → foundation `/home`; `ORGANIZATION` → `/organization/home` (şirket seçici) →
  `/home/com/{id}/home` (`platform/foundation/src/app/[lang]/page.tsx:27-43`).
- Ana ekran `platform/foundation/src/views/company/home/index.tsx`: `GreetingBanner` + rol girişçi değilse
  `SustainabilityPerformance` (CARBON/WATER/GRI/PCAF/EMS sekmeleri, her biri `react-grid-layout` tabanlı
  `TileLayoutProvider` + `@core/components/dashboard/{carbon,water,ems,pcaf}/*` widget'ları); girişçiyse
  `DataEntryDashboard` + `DataEntryShortcuts`.
- Sol menü `home-dashboard-layout.tsx`: `me.modules`'tan ürün listesi.
- Header `platform/core/src/layouts/dashboard/header.tsx`: `AppsPopover` yalnız ürün ekranlarında
  (`type==="product"`) ve girişçi değilse; ana ekranda (`name==="organization"`) logo + `CompanyDialog`.
  Ürün listesi statik `core/src/assets/data/modules.ts` + `me.modules` + rol.
- **Veri Girişçisi:** `useIsDataEntry()` (`core/src/auth/authz/use-is-data-entry.ts`), birleşik menü
  `core/src/config/data-entry-navigation.tsx` (Karbon / Su / EMS grupları + "Ana Sayfa"), layout
  `core/src/layouts/dashboard/layout.tsx:56-62`, guard `core/src/auth/guard/data-entry-redirect.tsx`.
- Seçili şirket URL'den (`/com/<id>/`) ve `moduleCompanyId` çerezinden; holding→şirket geçişi `CompanyDialog`.
- Yıl: zustand `usePeriodStore` (localStorage `user-report-period`). Pano yerleşimleri localStorage.
- Altyapı: `@dnd-kit/*`, `react-grid-layout` (mindash `tile-layout`), recharts + apexcharts, mindash `Upload`,
  Excel indirme backend blob ile (`libs/utilities/download-blob-object*`).
- Water: tam uygulama `platform/water` (basePath `/water`), dashboard servisi
  `core/src/services/dashboard/water/query/index.ts` → `/water-dashboard/{companyId}/*`.

### Backend (`sustable-backend`)
- Modül lisansı organizasyon bazlı: `ModuleEnum` = CARBON, PCAF, GRI, EMS, WATER; `/auth/me` → `modules`.
  TSRS, CDP, IR, Energy için ayrı modül yok.
- KPI/grafik kaynakları: `POST /dashboard/company` (toplam emisyon, kapsam dağılımı, aylık seri),
  `/water-dashboard/*` (aylık su, top10 tesis), `/cdp/in-house|outside` (yıllık enerji, yenilenebilir oranı),
  `/decarbonization/list` (hedef; gerçekleşme yüzdesi alanı yok), `/esg|tsrs/category-completion`
  (raporlama ilerlemesi), `/tsrs/assessments/company/{id}` ve `/ems/dashboard/top-critical-risks` (riskler;
  sayaç yok), `/ems/dashboard/waste-distribution` (atık, yıllık), `/emission/inventory/statistic`
  (tesis kırılımı).
- **Yok:** kullanıcı tercihi tablosu/uç noktası, yıl karşılaştırma uç noktası, hedef gerçekleşme yüzdesi,
  kritik risk sayacı, aylık enerji, tesis görseli/medya tipi, video streaming (dosya deposu `byte[]` döner).
- Holding ilişkisi yok; ORGANIZATION + ROLE_ADMIN organizasyonun tüm şirketlerini, diğer organizasyon
  kullanıcıları tek şirket görür.
- Son Flyway sürümü `V54_3`; V55–V74 başka dallara ayrılmış. Bu iş **V75–V79**'u kullanır.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| Şirket kullanıcısı (ADMIN/USER/AUDITOR) | Yeni ana ekran, Panoyu Düzenle, Detaylı Analiz, App Launcher, Lokasyon Görünümü | Yalnız şirketin lisanslı modülleri ve kendi verisi |
| Organizasyon (holding) kullanıcısı | Holding görünümü ile yetkili şirketler arasında geçiş; aynı ekranlar | Holding görünümünde yalnız erişebildiği şirketlerin toplamı |
| **Veri Girişçisi** (`ROLE_DATA_ENTRY`) | **Değişiklik yok:** mevcut `DataEntryDashboard` + birleşik menü | App Launcher, Hızlı Erişim, Detaylı Analiz, Lokasyon Görünümü gösterilmez; ilgili route'lar `/home`'a yönlenir |
| ESG_COMPANY / TSRS_COMPANY (paydaş) | Kapsam dışı; mevcut yönlendirme korunur | |

## İş kuralları
- **IK-1:** Ana ekrandaki her içerik (ürün, gösterge, grafik, şirket, lokasyon) kullanıcının seçili
  organizasyon/şirketteki yetkisiyle süzülür; süzme backend'de yapılır, frontend yalnız gizler.
- **IK-2:** Ürün kataloğu tek kaynaktan gelir: her ürünün serisi (Engine/Navigator/Manager/Radar), logosu, adı,
  kısa açıklaması, hedef route'u ve gerektirdiği lisans modülü vardır. Lisansı olmayan ürün hiçbir yerde
  listelenmez. Yeni ürün/seri yalnız katalogya eklenerek desteklenir.
- **IK-3:** Pano tercihleri (Hızlı Erişim, Göstergeler, Grafikler, görünürlük, sıra, grafik boyut/konumu)
  **kullanıcı + organizasyon bağlamı** anahtarıyla saklanır. Bağlam: şirket görünümünde `companyId`, holding
  görünümünde `organizationId` (+ `companyId = null`).
- **IK-4:** Kayıtlı analiz filtreleri kullanıcı + organizasyon bağlamı bazındadır; bağlam başına en fazla bir
  varsayılan filtre olur.
- **IK-5:** Lokasyon Görünümü yapılandırması kullanıcı + organizasyon bağlamı + lokasyon (tesis) bazındadır.
  Paylaşılan görünümü kurumdaki diğer kullanıcılar görür ama kart verileri her kullanıcının kendi yetkisiyle
  hesaplanır; yetkisi olmayan kart gizlenir.
- **IK-6:** Lokasyon veri kartları yalnız önceden tanımlı metriklerden seçilir ve ürün verisinden otomatik
  beslenir; manuel değer girişi yoktur.
- **IK-7:** Ürünü olmayan ya da yetkisi bulunmayan bir gösterge/grafik tercihlerde kayıtlı kalsa bile ekranda
  gösterilmez (sessizce atlanır).
- **IK-8:** Veri Girişçisi rolünde ana ekran, menü ve yönlendirme bugünkü gibi kalır.

## Kabul kriterleri

### US-1 Sustable Ana Ekran
- **KK-1:** Sol üstte App Launcher ikonu ve Sustable logosu bulunur; App Launcher ürünleri serilerine göre gruplar.
- **KK-2:** Sağ üstte organizasyon seçimi, dil seçimi, bildirimler, ayarlar ve kullanıcı profili bulunur.
- **KK-3:** Holding kullanıcısı holding hesabı ile yetkili olduğu bağlı şirketler arasında geçiş yapabilir.
- **KK-4:** Kullanıcının adı "Merhaba, [Ad]" biçiminde gösterilir.
- **KK-5:** Hızlı Erişim alanında kullanıcının seçtiği en fazla 6 ürün bulunur.
- **KK-6:** "Tüm Ürünler" butonuna tıklanınca ürün seçim paneli (App Launcher paneli) açılır.
- **KK-7:** Yıl değişince göstergeler ve grafikler otomatik güncellenir.
- **KK-8:** Yıl seçiminin solundaki düzenleme ikonu Panoyu Düzenle Drawer'ını açar.
- **KK-9:** "Detaylı Analiz" butonu Detaylı Analiz ekranına geçirir.
- **KK-10:** En fazla 4 temel gösterge seçilebilir.
- **KK-11:** Grafik seçiminde adet sınırı yoktur.
- **KK-12:** Grafikler ana ekranda sürükle-bırak ile sıralanır ve boyutlandırılır.
- **KK-13:** Hızlı Erişim, Göstergeler ve Grafikler alanlarının görünürlüğü ayrı ayrı açılıp kapatılabilir.
- **KK-14:** Pano tercihleri kullanıcı + organizasyon bazında saklanır (başka cihazdan girişte de aynı gelir).
- **KK-15:** Tüm içerik mevcut kullanıcı yetkileri kapsamında gösterilir.
- **KK-16:** Kartlar gölgesiz, ince çerçeveli, yuvarlatılmış köşelidir; mevcut ürün logoları kullanılır; ekran
  mobil, tablet ve masaüstünde düzgün yerleşir.

### US-2 Panoyu Düzenle / Hızlı Erişim
- **KK-17:** Düzenleme ikonu sağdan Drawer açar; Drawer'da Hızlı Erişim, Göstergeler, Grafikler sekmeleri vardır.
- **KK-18:** Yetkili ürünler "Seçili Ürünler" ve "Diğer Ürünler" başlıkları altında listelenir.
- **KK-19:** Ürünler arasında arama yapılabilir.
- **KK-20:** En fazla 6 ürün seçilebilir; 6 seçiliyken diğer seçimler pasifleşir.
- **KK-21:** Seçili ürün sayısı dinamik gösterilir ("N ürün seçildi").
- **KK-22:** Seçili ürünlerin sırası sürükle-bırak ile değiştirilebilir.
- **KK-23:** Hızlı Erişim alanı bir anahtarla tamamen gizlenebilir.
- **KK-24:** Kaydet seçimleri ve sırayı ana ekrana uygular; İptal hiçbir değişikliği uygulamaz.
- **KK-25:** Düzenlemeler kullanıcı + organizasyon bazında saklanır.

### US-3 Panoyu Düzenle / Göstergeler
- **KK-26:** Göstergeler "Seçili Göstergeler" ve "Diğer Göstergeler" altında, altında ilgili ürün etiketiyle listelenir.
- **KK-27:** Göstergeler arasında arama yapılabilir.
- **KK-28:** En fazla 4 gösterge seçilebilir; seçili sayı dinamik gösterilir.
- **KK-29:** Göstergelerin sırası sürükle-bırak ile değiştirilebilir.
- **KK-30:** "Temel Göstergeleri Göster" anahtarı gösterge alanını tamamen gizler.
- **KK-31:** Yalnız yetkili göstergeler listelenir.
- **KK-32:** Kaydet ana ekrana uygular, İptal uygulamaz; tercih kullanıcı + organizasyon bazında saklanır.

### US-4 Panoyu Düzenle / Grafikler
- **KK-33:** Grafikler "Seçili Grafikler" ve "Diğer Grafikler" altında listelenir; arama yapılabilir.
- **KK-34:** Grafik sayısı sınırsızdır; seçili sayı dinamik gösterilir.
- **KK-35:** Grafiklerin sırası sürükle-bırak ile değiştirilebilir.
- **KK-36:** Grafik alanı görünürlüğü bu sekmedeki anahtarla açılıp kapatılır.
- **KK-37:** Grafik boyutları ana ekran üzerinden değiştirilebilir.
- **KK-38:** Yalnız yetkili grafikler listelenir; Kaydet/İptal ve saklama KK-32 ile aynı.

### US-5 Detaylı Analiz
- **KK-39:** Ana ekrandaki "Detaylı Analiz" butonuyla açılır; "Genel Bakışa Dön" ile ana ekrana dönülür.
- **KK-40:** Analiz Alanı filtresinde Karbon Ayak İzi, Su Ayak İzi, TSRS, GRI vb. (yetkili olanlar) bulunur.
- **KK-41:** Metrikler seçilen analiz alanına göre dinamik listelenir.
- **KK-42:** Şirket ve lokasyon bazında çoklu seçimle karşılaştırma yapılabilir.
- **KK-43:** Dönem seçimi ve aylık / çeyreklik / yıllık zaman kırılımı vardır.
- **KK-44:** Filtre değişince grafik ve detaylı veri tablosu otomatik güncellenir.
- **KK-45:** Seçilen metrik tek grafik alanında gösterilir; metriğe uygun grafik türleri (sütun, çizgi, yığılı) arasında geçilir.
- **KK-46:** Grafik tooltip'i dönem bazında her seri ve toplam değerini gösterir.
- **KK-47:** Grafik ve tablo aynı veri kaynağından beslenir, değerleri birebir tutarlıdır (toplam ve pay % dahil).
- **KK-48:** Detaylı veri tablosunda arama yapılabilir.
- **KK-49:** Filtreler isim verilerek kaydedilir, tekrar uygulanır; biri varsayılan yapılabilir; "Filtreleri Sıfırla" seçimleri temizler.
- **KK-50:** Kayıtlı filtreler kullanıcı + organizasyon bazında saklanır.
- **KK-51:** Analiz sonuçları (tablo) Excel olarak, grafik görsel (PNG) olarak dışa aktarılır.
- **KK-52:** Tüm veriler kullanıcı yetkisi kapsamındadır.

### US-6 App Launcher / Ürün Seçimi
- **KK-53:** Sol üstteki App Launcher ikonu ürün seçim panelini açar; panel dışına tıklanınca kapanır.
- **KK-54:** Ürünler Engine, Navigator, Manager, Radar serilerine göre gruplanır; her ürün logo, ad ve kısa açıklamayla gösterilir.
- **KK-55:** Yalnız seçili organizasyonda yetkili ürünler listelenir; toplam erişilebilir ürün sayısı panelin üstünde gösterilir.
- **KK-56:** Ürüne tıklanınca ürün ekranına doğrudan geçilir.
- **KK-57:** App Launcher ana ekran dahil tüm ürün ekranlarında erişilebilirdir (Veri Girişçisi hariç, IK-8).
- **KK-58:** Yeni ürün ve seriler katalog verisiyle dinamik desteklenir.
- **KK-59:** *(kaldırıldı — kullanıcı kararı 2026-12-05: "Tümünü Yönet" bağlantısı olmayacak.)*

### US-7 Lokasyon Görünümü ve Kart Konumlandırma
- **KK-60:** Lokasyon Görünümü, Grafikler katalogundan ana ekrana eklenebilen ve boyutlandırılabilen bir pano bileşenidir.
- **KK-61:** Kullanıcı yalnız yetkili lokasyonlar (tesisler) arasından seçim yapar.
- **KK-62:** JPG, PNG ve MP4 (en fazla 25 MB) yüklenebilir; diğer türler reddedilir.
- **KK-63:** Üç nokta menüsünden "Lokasyon Görünümü Ayarları" Drawer'ı açılır.
- **KK-64:** Önceden tanımlı metriklerden adet sınırı olmadan veri kartı seçilir; kartlar ürün verisinden otomatik beslenir, manuel giriş yoktur.
- **KK-65:** Kartların görünürlüğü ve boyutu düzenlenebilir.
- **KK-66:** Konumlandırma modunda kartlar görsel üzerinde sürükle-bırak ile taşınır; tutamaçlar ve hizalama çizgileri yalnız bu modda görünür.
- **KK-67:** Kartlar üst üste binemez ve görsel alanının dışına taşamaz.
- **KK-68:** Konum ve boyutlar normalize (0–1) koordinatla saklanır; farklı çözünürlüklerde aynı göreli yerleşim korunur.
- **KK-69:** "Konumu Kaydet" yeni yerleşimi kaydeder, "İptal" mevcut yerleşimi korur.
- **KK-70:** Yıl ve lokasyon değişince kart verileri otomatik güncellenir.
- **KK-71:** Yetkili kullanıcı görünümü kurum genelinde paylaşabilir; paylaşımda her izleyicinin kendi veri yetkisi korunur (IK-5).
- **KK-72:** Düzenlemeler kullanıcı + organizasyon + lokasyon bazında saklanır.

### Koruma
- **KK-73:** Veri Girişçisi ile giriş yapıldığında ana ekran, birleşik menü ve tüm yönlendirmeler değişiklikten
  önceki gibidir; `/home/analysis` gibi yeni route'lara doğrudan gidilirse `/home`'a yönlenir.

## Veri etkisi
- Yeni tablolar (Flyway `V75` Faz 1, `V76+` Faz 3/4; ayrıntı `04-gorev-dagilimi.md`):
  - `USER_DASHBOARD_PREFERENCE` — `user_id`, `organization_id`, `company_id` (null = holding), `scope`
    (`HOME`), `content` JSONB, audit + soft-delete. Tekil: (user, organization, company, scope).
  - `USER_ANALYSIS_FILTER` — `user_id`, `organization_id`, `company_id`, `name`, `is_default`, `content` JSONB.
  - `LOCATION_VIEW` — `organization_id`, `company_id`, `facility_id`, `owner_user_id`, `shared`,
    `media_document_id`, `media_type`, `content` JSONB (kartlar: metrik anahtarı, görünürlük, normalize x/y/w/h).
- `DocumentType`'a `LOCATION_MEDIA` eklenir (mevcut `company_document` + dosya deposu).
- Hesaplama etkisi yok; yalnız okuma/toplama.

## Teknik plan

### Mimari kararlar
1. **Ürün kataloğu** (frontend, `platform/core/src/config/product-catalog.ts`): mevcut `modules.ts` yerine
   seriye göre gruplanan tek katalog. Önerilen eşleme (lisans modülü → ürün):

   | Ürün | Seri | Lisans | Hedef |
   |---|---|---|---|
   | Carbon Engine | Engine | CARBON | `/carbon/home` |
   | Water Engine | Engine | WATER | `/water/home` |
   | PCAF Engine | Engine | PCAF | `/bank/home` |
   | GRI Navigator | Navigator | GRI | `/esg/…` (GRI) |
   | TSRS Navigator | Navigator | **TSRS (yeni)** | `/esg/tsrs/…` |
   | IR Navigator | Navigator | GRI | `/esg/…` (EFR) |
   | Environmental Manager | Manager | EMS | `/ems/home` |
   | Energy Manager | Manager | (yok) | gizli — lisans modülü yok |
   | CDP Radar | Radar | CARBON | `/carbon/cdp-report` |

   **TSRS ayrıştırması (kullanıcı kararı):** TSRS ayrı bir lisans modülü olur ama water gibi ayrı Next.js
   uygulamasına taşınmaz; `platform/esg` içinde kendi route grubu, `ModuleProvider` bağlamı (`name:"tsrs"`),
   menüsü ve ürün girişiyle "ayrı bir uygulamaymış gibi" çalışır. Backend: `ModuleEnum.TSRS`, `LkpModule`
   kaydı ve bugün GRI lisansı olan organizasyonlara TSRS'nin de atanması (erişim kaybı olmasın) migration'la
   yapılır. ESG (GRI) menüsünden TSRS öğeleri çıkar; GRI lisansı TSRS ekranlarını artık açmaz.
   "Tümünü Yönet" bağlantısı yoktur.

   Katalog statik ama "yetkili ürünler" süzmesi `me.modules` + rol ile yapılır; App Launcher, Hızlı Erişim ve
   Panoyu Düzenle aynı `useAccessibleProducts()` hook'unu kullanır.
2. **Gösterge ve grafik kataloğu backend'de** (`service/home/`): `HomeMetricProvider` arayüzü, her ürün için
   bir uygulama (Carbon, Water, EMS, ESG/TSRS, PCAF). Sağlayıcı mevcut servisleri çağırır, yeni hesap yazmaz.
   Katalog uç noktası yalnız kullanıcının lisansı ve rolüyle erişebildiği metrikleri döner (IK-1).
3. **Holding görünümü:** `companyId` boş istekte backend, kullanıcının erişebildiği şirket listesini
   (`UserContext` şirketleri) dolaşıp sağlayıcı sonuçlarını toplar; oran metrikleri Σpay/Σpayda ile yeniden
   hesaplanır. Veri Girişçisi rolleri uçlara hiç erişemez (`READ_ROLES`).
4. **Tercih saklama backend'de**, localStorage yalnız ilk yükleme önbelleği. Mevcut `TileLayoutProvider`
   `storageKey` yerine `persist` adapter'ı alacak şekilde genişletilir (geri uyumlu; girişçi dashboard'u
   localStorage'da kalır).
5. **Grafik ızgarası:** mevcut `react-grid-layout` (mindash `tile-layout`) — sürükle-bırak + boyutlandırma
   hazır. Mevcut ürün widget'ları (`@core/components/dashboard/*`) grafik kataloğuna olduğu gibi eklenir;
   dokümandaki 4 yeni grafik (Emisyon Performansı, Sürdürülebilirlik Hedefleri, Enerji ve Su Performansı,
   Emisyon Dağılımı) ve Lokasyon Görünümü yeni widget olarak yazılır.
6. **Veri Girişçisi koruması** (rol bazlı; şirket ve organizasyon seviyesindeki girişçi aynı kural): `CompanyHome`'daki `isDataEntry` dalı aynen kalır; yeni bileşenler yalnız
   girişçi olmayan dalda render edilir. Header'da App Launcher `!isDataEntry` koşuluyla; yeni
   `/home/analysis` route'u `DataEntryRedirect` ile sarılır. `data-entry-navigation.tsx` ve
   `layout.tsx:56-62`'ye dokunulmaz.

### Backend API sözleşmesi (taslak; kesinleşmesi `04-gorev-dagilimi.md`'de)
Prefix `/v1/home`. Yetki: `hasAccessCompany(#companyId)` (companyId verilirse) / `hasAccessOrganization`
(holding); rol `COMPANY_ROLES` + `ORGANIZATION_ROLES` (DATA_ENTRY hariç).

| Uç | Amaç |
|---|---|
| `GET /home/catalog?companyId` | Yetkili göstergeler ve grafikler: `key`, `module`, `title`, `unit`, `chartTypes` |
| `GET /home/preference?companyId` · `PUT` | Pano tercihi JSON (quickAccess, kpis, charts, layout, visibility) |
| `GET /home/kpis?companyId&period&keys=` | Değer + önceki yıl değeri + değişim (yüzde/puan) |
| `GET /home/charts/{key}?companyId&period` | Grafik verisi (seri listesi) |
| `GET /home/analysis/metrics?area` | Analiz alanına göre metrikler |
| `POST /home/analysis/query` | `{area, metric, companyIds, facilityIds, period, granularity}` → seriler + tablo satırları (tek kaynak, KK-47) |
| `POST /home/analysis/export` | Aynı istekle Excel |
| `GET/POST/PUT/DELETE /home/analysis/filters` · `PUT …/{id}/default` | Kayıtlı filtreler |
| `GET /home/locations?companyId` | Yetkili tesisler |
| `GET/PUT /home/location-view?companyId&facilityId` | Görünüm yapılandırması + paylaşım |
| `POST /home/location-view/{id}/media` · `GET …/media` | JPG/PNG/MP4 ≤25 MB, `@FileTypeRestriction` |
| `GET /home/location-view/{id}/cards?period` | Kart değerleri (izleyicinin yetkisiyle) |

İlk sürümdeki göstergeler (kaynak servis):
Toplam Emisyon, Kapsam 1/2/3 (`DashboardEmissionService`) · Su Tüketimi, Su Ayak İzi (`WaterDashboardService`) ·
Enerji Tüketimi, Yenilenebilir Enerji Oranı (`EnergyCdpEmissionService`, yıllık) · Hedef Gerçekleşmesi
(`Decarbonization`: (baz − gerçekleşen)/(baz − hedef), yeni hesap) · Raporlama İlerlemesi (ESG/TSRS
category-completion ortalaması) · Kritik Riskler (TSRS yüksek önem + EMS kritik risk sayısı, yeni sayaç) ·
Atık Miktarı (EMS) · Emisyon Yoğunluğu (`EmissionDensity`).

### Fazlar
1. **Faz 1 — Altyapı:** TSRS modül ayrıştırması (backend `ModuleEnum`/`LkpModule` + lisans aktarım
   migration'ı, frontend esg içinde TSRS route grubu/menü/`IModule`), V55 tabloları, tercih + katalog + KPI uçları, ürün kataloğu ve
   `useAccessibleProducts`, `TileLayoutProvider` persist adapter'ı.
2. **Faz 2 — Ana ekran (US-1…4, US-6):** yeni header (App Launcher + logo + holding seçici), karşılama,
   Hızlı Erişim, KPI kartları, grafik ızgarası, Panoyu Düzenle Drawer'ı (3 sekme). Mevcut sekmeli
   `SustainabilityPerformance` kaldırılır; widget'ları grafik kataloğuna taşınır. Ertelenen metrikler
   (hedef gerçekleşmesi, su ayak izi, atık, enerji, yenilenebilir oranı, kritik riskler, yoğunluk) tanımları
   kesinleştirilerek eklenir. Girişçi kısıtları: `home-dashboard-layout.tsx` yan menüsü girişçide aynen kalır
   (layout `isDataEntry` ile dallanır); `data-entry-shortcuts.tsx` `modules.ts`'ten okumaya devam eder,
   `useAccessibleProducts`'a bağlanmaz. "Sürdürülebilirlik Hedefleri" grafiğinin yenilenebilir enerji ve su
   hedefi için veri kaynağı yok (yalnız `Decarbonization`) → Faz 2 başında karar.
   **Faz 2 kararı (04, Fable incelemesi sonrası):** Faz 2 = 2a (ana ekran, launcher, KPI, 4 sunucu grafiği,
   Drawer) + 2b (mevcut widget'ların kataloğa alınması). KK-9 butonu Faz 3'e kaydı. Ertelenen metrikler: kritik
   riskler, yenilenebilir oranı, yoğunluk, EMS atık (gerekçeler `04`). Hedefler grafiğinde yalnız emisyon hedefleri.
3. **Faz 3 — Detaylı Analiz (US-5):** `/home/analysis` route'u, filtre çubuğu, grafik + tablo, kayıtlı
   filtreler, Excel/PNG dışa aktarma.
4. **Faz 4 — Lokasyon Görünümü (US-7):** medya yükleme, ayarlar Drawer'ı, kart konumlandırma editörü
   (normalize koordinat, çakışma ve sınır kontrolü, hizalama çizgileri), paylaşım. Notlar: dosya deposu
   `byte[]` döndüğünden MP4 için HTTP Range desteği (ya da S3 imzalı URL / `media-sustable`) gerekir; 25 MB
   sınırı dokümanda yok, mockup'tan alınmış varsayımdır; paylaşma yetkisi (hangi rol) ve paylaşılan/kişisel
   yerleşim önceliği Faz 4 başında kesinleşir.
5. Her faz sonunda: backend `mvn compile` + entegrasyon testi, frontend tip kontrolü, tarayıcıda uçtan uca
   kontrol (Veri Girişçisi ve holding kullanıcısı dahil), kod incelemesi + `yetki-denetcisi`.

## Uç durumlar ve hatalar
- Lisansı olmayan ürün/göstergenin tercihlerde kalması → sessizce atlanır (IK-7).
- Seçili yılda veri yok → kart "Veri yok", grafik boş durum.
- Holding görünümünde şirket listesi boş → bilgilendirme ve şirket seçim çağrısı.
- 6/4 sınırı aşılmaya çalışılırsa onay kutuları pasif; backend de sınırı doğrular.
- Medya > 25 MB veya tür dışı → hata mesajı (yeni hata kodları).
- Paylaşılan görünümde izleyicinin yetkisi olmayan kart → gizlenir.
- Silinmiş tesisin görünümü → listelenmez.

## Açık sorular
- [x] Ürün eşlemesi — TSRS ayrı modül (esg uygulaması içinde); diğerleri mevcut modüllere; Energy Manager gizli.
- [x] Holding görünümü — yetkili şirketlerin toplamı.
- [x] "Tümünü Yönet" — olmayacak (KK-59 kaldırıldı).
- [x] Geliştirme — faz faz; her faz sonunda test edilip kullanıcıya gösterilir.
- [ ] TSRS/GRI analiz alanında hangi metrikler (ilk sürüm: kategori tamamlanma; sayısal ESG göstergeleri sonra) — kullanıcı
