# 04 — Görev Dağılımı: IS-202612051706 Ana ekran — Faz 1 (Altyapı)

Yazan: IT Direktörü · Dayanak: `01-analiz.md` (onaylı, 2026-12-05) · Sürüm: Fable incelemesi işlendi
(2026-12-05; bulgu listesi en altta)

Faz 1 kullanıcıya görünen yeni ana ekran üretmez. Çıktısı: TSRS'nin ayrı ürün/lisans olması, WATER ve TSRS
lisanslarının veritabanında ve admin panelinde var olması, pano tercihi + katalog + KPI uç noktaları ve
frontend'de bunları kullanacak servis, ürün kataloğu ve kontrollü ızgara kipi. Faz 2 ekranları bunların
üstüne kurar.

## Dal
Kullanıcı kararı: tüm fazlar **`feature/dashboard`** dalında (backend ve frontend'de mevcut). Admin panelinde
dal yok; aynı adla **yerel `main`**'den açılır.

| Depo | Worktree |
|---|---|
| sustable-backend | `.claude/worktrees/feature-dashboard` (mevcut) |
| sustable-frontend | `.claude/worktrees/feature-dashboard` (mevcut) |
| sustable-admin | `.claude/worktrees/feature-dashboard` (`-b feature/dashboard main`) |

## Veri değişikliği — `V75__ana_ekran_modul_ve_tercih.sql`
Numara: V55–V70 PCAF'a, V71–V74 TPAO'ya ayrılmış (tüm dallar tarandı); bu iş **V75–V79**'u kullanır.
`out-of-order` açık.

1. `lkp_module`'e `WATER` ve `TSRS` satırları, yoksa (`WHERE NOT EXISTS (… module = 'X')`), id sequence'ten.
   `localizations` biçimi mevcut satırlarla aynı.
2. `organization_module`: GRI lisansı olan ve TSRS'si olmayan her organizasyona TSRS eklenir (erişim kaybı yok).
3. `user_dashboard_preference` tablosu:

   | Kolon | Tür | Not |
   |---|---|---|
   | id | BIGSERIAL PK | `BaseEntity` IDENTITY |
   | create_date, create_user, modify_date, modify_user, is_deleted | audit | |
   | user_id | BIGINT NOT NULL FK `users` | |
   | organization_id | BIGINT NOT NULL | bağlamın organizasyonu |
   | company_id | BIGINT NULL | null = holding (organizasyon) görünümü |
   | scope | VARCHAR(40) NOT NULL | `HOME` (Faz 3/4 yeni değer ekleyebilir) |
   | content_version | INTEGER NOT NULL DEFAULT 1 | şema sürümü |
   | content | JSONB NOT NULL | `HomePreferenceDto` |

   Tekil index: `(user_id, organization_id, COALESCE(company_id, 0), scope) WHERE is_deleted = false`.
   Upsert eşzamanlı ilk kayıtta index ihlalini yakalayıp yeniden okuyarak günceller.
4. Dosyanın sonunda yorum olarak **geri alma SQL'i** (organization_module TSRS/WATER satırları, lkp_module
   satırları, tablo).

## Backend kodu
- `ModuleEnum.TSRS(6L, "TSRS", "TSRS", "esg")` — `ui` değeri URL öneki olarak kullanıldığından `esg`.
- Paket `home`: `controller/home/HomeController`, `service/home/*`, `dto/home/*`, `model/home/UserDashboardPreference`,
  `repository/home/UserDashboardPreferenceRepository`.
- **Bağlam çözümü** (`HomeContextResolver`): `companyId` verilirse `hasAccessCompany` (PreAuthorize) ve bağlam
  = o şirket. Verilmezse kullanıcı `ORGANIZATION` tipinde olmalı (`hasAccessCompany(null, true)` true döndüğü
  için bu kontrol zorunlu); bağlam = organizasyon, şirketler = principal'daki `companies`. Aksi halde
  `ACCESS_DENIED`. Lisans: bağlamın organizasyonunun `modules` kümesi.
- **Metrik sağlayıcıları:** `HomeMetricProvider` — `ModuleEnum module()`, `List<HomeMetricDefinition> definitions()`,
  `Map<String, HomeMetricRawValue> values(HomeMetricQuery)`. `HomeMetricQuery` = şirket id listesi + yıl +
  anahtarlar. Ham değer `{ numerator, denominator? }`: tutar metrikleri şirketler üzerinden toplanır, oran
  metrikleri Σpay/Σpayda ile yeniden hesaplanır (holding toplamı = şirket görünümlerinin toplamı).
- Karbon için ağır `getCompanyDashboard` değil, `DashboardEmissionService.getScopeTotalCalculatedEmissionStatisticsByCompany`
  (yalnız yıl + kapsam) kullanılır; şirket görünümüyle aynı raporlama sınırı uygulanır.
- Rol: tüm uçlar `READ_ROLES` (iki DATA_ENTRY rolü de dışarıda; IK-8).

## API sözleşmesi
Prefix `/api/v1/home`. Yanıtlar `RestResponse` (`body`).

### `GET /home/catalog?companyId=`
- **Yetki:** `READ_ROLES` and `hasAccessCompany(#companyId, true)` + bağlam kuralı.
- **Yanıt:** `HomeCatalogDto { kpis: HomeMetricDefinitionDto[], charts: HomeChartDefinitionDto[] }`
  - `HomeMetricDefinitionDto { key, module: ModuleEnum, title (kullanıcı dili), unit|null,
    valueType: "AMOUNT"|"PERCENT"|"COUNT", betterWhen: "UP"|"DOWN"|null, defaultOrder: int|null,
    granularities: ("MONTH"|"QUARTER"|"YEAR")[], icon }`
  - `HomeChartDefinitionDto { key, module, title, defaultW, defaultH, minW, minH, multiInstance: boolean }` —
    Faz 1'de boş liste; Faz 2 doldurur.
- Yalnız bağlamın lisanslı modüllerinin metrikleri döner. **KK:** KK-15, KK-31, KK-38.

### `GET /home/preference?companyId=`
- **Yetki:** catalog ile aynı.
- **Yanıt:** `HomePreferenceDto`; kayıt yoksa varsayılan, `persisted: false`.
  ```json
  {
    "persisted": true,
    "quickAccess": { "visible": true, "products": ["carbon-engine", "water-engine"] },
    "kpis":        { "visible": true, "keys": ["carbon.totalEmission"] },
    "charts":      { "visible": true,
                     "items": [ { "id": "c1", "key": "carbon.emissionPerformance",
                                  "x": 0, "y": 0, "w": 3, "h": 8, "config": {} } ] }
  }
  ```
- Varsayılan: `quickAccess.products = []` (frontend ilk 6 erişilebilir ürünü gösterir), `kpis.keys` =
  `defaultOrder`'ı dolu metriklerden ilk 4, `charts.items = []`, hepsi `visible: true`.
- Lisansı/kataloğu olmayan KPI ve grafik anahtarları **atılır** (IK-7); ürün anahtarları frontend süzer.
- **KK:** KK-13, KK-14, KK-25, KK-32.

### `PUT /home/preference?companyId=`
- **Yetki:** catalog ile aynı.
- **İstek:** `HomePreferenceDto` (`persisted` yok sayılır).
- **Doğrulama:** `quickAccess.products` ≤ 6, tekil, her biri `^[a-z0-9-]{1,40}$`; `kpis.keys` ≤ 4, tekil;
  `charts.items[].id` tekil (`^[A-Za-z0-9-]{1,40}$`), `key` katalogda, `multiInstance=false` olan anahtar bir kez;
  `x ≥ 0`, `y ≥ 0`, `1 ≤ w ≤ 6`, `x + w ≤ 6` (ızgara `cols=6`), `1 ≤ h ≤ 40`; `config` ≤ 4 KB. Grafik adedine
  sınır yok (KK-11). Katalogda olmayan KPI/grafik anahtarları hata vermeden **atılır** (GET ile aynı).
- **Yanıt:** kaydedilmiş `HomePreferenceDto` (upsert; kullanıcı + organizasyon + şirket + `HOME`).
- **Hata kodları (yeni):** `HOME_QUICK_ACCESS_LIMIT`, `HOME_KPI_LIMIT`, `HOME_INVALID_LAYOUT`. EN + TR (`\uXXXX`).
- **KK:** KK-5, KK-10, KK-11, KK-14, KK-20, KK-24, KK-28.

### `GET /home/kpis?companyId=&period=&keys=k1,k2`
- **Yetki:** catalog ile aynı. `keys` en fazla 4; katalogda olmayan anahtar sessizce atlanır.
- **Yanıt:** `HomeKpiValueDto[]`, istenen sırayla:
  `{ key, value: number|null, unit, previousValue: number|null, change: number|null,
     changeType: "PERCENT"|"POINT"|null, hasData: boolean }`
  - `previousValue` = `period - 1`. `AMOUNT`/`COUNT` için yüzde değişim, `PERCENT` için puan farkı;
    önceki değer 0 ya da yoksa `change = null`.
- **KK:** KK-7, KK-15.

### Faz 1 metrik seti (yalnız tanımı net olanlar)
| Anahtar | Modül | Tür | betterWhen | defaultOrder | Kaynak |
|---|---|---|---|---|---|
| `carbon.totalEmission` | CARBON | AMOUNT (tCO₂e) | DOWN | 1 | `getScopeTotalCalculatedEmissionStatisticsByCompany` |
| `carbon.scope1Emission` / `scope2` / `scope3` | CARBON | AMOUNT | DOWN | — | aynı |
| `water.consumption` | WATER | AMOUNT (m³) | DOWN | 3 | `WaterDashboardService` yıllık tüketim toplamı |
| `esg.reportingProgress` | GRI | PERCENT | UP | 2 | Σcevaplanan / Σtoplam soru (ESG cevap sayımları) |
| `tsrs.reportingProgress` | TSRS | PERCENT | UP | 4 | Σcevaplanan / Σtoplam soru (TSRS) |

Faz 2'ye ertelenen (tanım/kaynak İş Analisti ile kesinleşecek): `carbon.targetAchievement` (birden çok hedef,
null kapsamlar, yoğunluk hedefi), `water.footprint` (mavi + gri tanımı), `ems.wasteAmount` (birim dönüşümü
yok), enerji tüketimi, yenilenebilir oranı, kritik riskler, emisyon yoğunluğu. Uygulanabilir değilse
geliştirme raporunda açık nokta olarak yazılır.

## Frontend
- **TSRS ayrıştırması (esg uygulaması içinde):** TSRS route'ları kendi route grubu ve layout'uyla, kendi
  menüsüyle çalışır. `ModuleProvider.name` **`"esg"` kalır** (URL öneki ve `moduleName` çerezi anlamı;
  `use-custom-link.ts:31-43` `/${module}/com/...` üretir). Ürün ayrımı yeni alanlarla: `product: "tsrs"`,
  `accessModule: "TSRS"`, ana sayfa `/tsrs/home` (esg basePath altında). *(Uygulamada `product` değeri katalog
  anahtarı `"tsrs-navigator"` oldu — çerez, Hızlı Erişim tercihi ve katalog tek anahtar uzayı; kabul edildi.)* ESG (GRI) menüsünden TSRS öğeleri
  çıkar. TSRS lisansı yoksa TSRS route'ları, GRI lisansı yoksa ESG route'ları erişim engeli gösterir.
  TSRS ekranlarının breadcrumb kökü TSRS ana sayfası olur.
- **İniş yolu:** `foundation/[lang]/page.tsx:23-24` ve `company-dialog/index.tsx:76`'daki `modules[0].value`
  yerine `modules[0].key` → ürün kataloğu `href` ile çözülür (yalnız TSRS lisanslı organizasyon GRI panosuna
  düşmesin). `apps-popover`, `company-dialog`, `header` içindeki sabit `/home` yolları ürünün ana sayfasını
  kullanır.
- `IModule`'e `TSRS` (`core/types/auth.d.ts`), `modules.ts`'e TSRS girdisi (`module:"esg"`,
  `mainPageSlug:"/tsrs/home"`, `accessModule:"TSRS"`). `modules.ts`'in mevcut carbon/water/ems girdileri
  korunur (`data-entry-shortcuts.tsx:55` kullanıyor).
- **Ürün kataloğu:** `platform/core/src/config/product-catalog.ts` — `ProductItem { key, series: string, titleKey,
  descriptionKey, logo, href, module (URL öneki), accessModule, roles? }`; seriler ayrı config listesi
  (`{ key, titleKey, order }`), yeni seri yalnız listeye eklenerek desteklenir (KK-58). Logo `modules.ts`
  girdisinden türetilir. `useAccessibleProducts()` `me.modules` + rol + erişim seviyesiyle süzer;
  **Veri Girişçisi rolündeki kullanıcıda (şirket ya da organizasyon seviyesi fark etmeksizin) boş liste.**
  `useIsDataEntry`'nin anlamı değişmez; rol bazlı yeni kontrol `useHasDataEntryRole()`. Energy Manager
  `accessModule` olmadığından listelenmez. Liste öğesi anahtarı `key` (avatar değil).
- **Servisler** `platform/core/src/services/home/`: `useHomeCatalog`, `useHomePreference`, `useSaveHomePreference`,
  `useHomeKpis` — `companyIdMiddleware` **kullanılmaz** (organizasyon seviyesinde sorguyu kapatıyor); yeni
  `homeContextMiddleware`: erişim seviyesi COMPANY ise `companyId` ekler, ORGANIZATION ise eklemez ve sorgu
  açık kalır; queryKey'de bağlam bulunur.
- **`TileLayoutProvider` kontrollü kip:** mevcut `storageKey` kipi aynen kalır; yeni isteğe bağlı
  `layouts` + `onLayoutsChange` kipinde `useLocalStorage` çağrılmaz. Ana ekran (Faz 2) react-query iyimser
  güncelleme + debounce ile kaydeder. Girişçi ve ürün panoları etkilenmez.
- `AGENTS.md:14` "water is not an app" ifadesi düzeltilir.

## Admin paneli (`sustable-admin`)
- `IModules` tipine ve organizasyon oluşturma/düzenleme dialoglarındaki modül listesine `WATER` ve `TSRS`.
  Admin güncellemesi organizasyon modüllerini DTO'dakilerle değiştirdiği için (`OrganizationSaveDtoMapperDecorator:83-92`)
  admin paneli V75 ile **aynı anda ya da önce** dağıtılmalı.

## Görevler
| # | Ajan | Depo | Görev | Bağımlılık | KK |
|---|---|---|---|---|---|
| G-1 | backend-developer | sustable-backend | V75 (+ geri alma yorumu), `ModuleEnum.TSRS`, tercih entity/servis/upsert, bağlam çözümü, sağlayıcı arayüzü + Faz 1 metrikleri, `HomeController`, hata kodları, entegrasyon testleri (yetki/IDOR, holding, girişçi 403, doğrulama), `docs/HOME_API.md`, AGENTS.md domain haritası | — | KK-5, 10, 11, 13–15, 20, 24, 25, 28, 31, 32 |
| G-2 | frontend-developer | sustable-frontend | TSRS ayrıştırması + iniş yolu, ürün kataloğu + `useAccessibleProducts` + `useHasDataEntryRole`, home servisleri + `homeContextMiddleware`, `TileLayoutProvider` kontrollü kip | sözleşme (bu dosya) | KK-15, 55, 58, 73 |
| G-3 | frontend-developer | sustable-admin | WATER + TSRS modül seçenekleri | — | — |

## Paralel çalışma
Sözleşme sabit; G-1 ve G-2 paralel. G-3 küçük, G-2 ile aynı ajana verilir. Doğrulama: backend derleme +
testler → frontend tip kontrolü → tarayıcıda TSRS, GRI, girişçi (şirket ve organizasyon) kontrolü.

## Riskler
- **Dağıtım/geri alma:** V75'ten sonra aynı veritabanına `TSRS`/`WATER` enum'u olmayan bir backend bağlanırsa
  (geri alma, `test` ortamında başka dal) `LkpModule.module` (`EnumType.STRING`) çözülemez; GRI'li
  organizasyonlarda `/auth/me` ve admin organizasyon kaydı (`findAll`) kırılır. Çözüm seçenekleri kullanıcıya
  sorulacak: (a) yalnız `ModuleEnum` sabitlerini önce develmaster'a almak, (b) V75'i yalnız bu dalın kendi
  ortamına uygulamak. Faz 1 dağıtımından önce karar gerekir; yerel geliştirmeyi etkilemez.
- TSRS ayrıştırması GRI lisanslı organizasyonlarda migration'sız dağıtılırsa TSRS menüsü kaybolur →
  backend migration'ı frontend'den önce ya da aynı anda.
- Backend'de modül bazlı `@PreAuthorize` yok; TSRS lisansı menü/route düzeyinde uygulanır (GRI ile aynı seviye).
- TSRS ekranlarının GRI verisine bağımlılığı (önceliklendirme analizi, ESG dönem uçları) yalnız TSRS lisanslı
  organizasyonda uçtan uca denenmeli.
- Holding KPI maliyeti şirket × metrik × 2 yıl; Faz 1'de ölçülür, gerekirse Faz 2'de önbellek/toplu sorgu.

## Fable plan incelemesi (2026-12-05) — karar özeti
| # | Bulgu | Karar |
|---|---|---|
| 1 | KRİTİK: `ModuleProvider name:"tsrs"` URL üretimini bozar | Kabul: `name:"esg"`, `product`/`accessModule` ayrı alan |
| 2 | Yalnız TSRS lisanslı organizasyon GRI panosuna iner | Kabul: iniş yolu katalog `href` ile |
| 3 | Dağıtım/geri alma riski, admin paneli modül silme | Kabul: geri alma SQL'i, admin aynı anda; enum ön-alma kararı kullanıcıya |
| 4 | `companyIdMiddleware` holding'de sorguyu kapatır | Kabul: `homeContextMiddleware` |
| 5 | Organizasyon seviyesindeki girişçi dışarıda kalmıyor | Kabul: rol bazlı `useHasDataEntryRole` |
| 6 | Metrikler mevcut servislerle tanımsız/ağır | Kabul: Faz 1 seti daraltıldı, hafif kapsam sorgusu, Σpay/Σpayda |
| 7 | Faz 2 girişçi kısıtları (yan menü, shortcuts) | Kabul: `01-analiz.md` Faz 2 notlarına işlendi |
| 8 | `betterWhen`, `defaultOrder`, `granularities`, çoklu grafik örneği | Kabul: sözleşmeye eklendi |
| 9 | `w ≤ 6`, 50 grafik sınırı, PUT atma, eşzamanlı upsert | Kabul |
| 10 | Adapter PUT fırtınası | Kabul: kontrollü kip + debounce |
| 11 | Seri union tipi, iki kaynak, liste anahtarı | Kabul |
| 12 | Belge tutarsızlıkları | Kabul: düzeltildi |
| 13 | Faz 4 video Range, 25 MB varsayımı, paylaşım rolü | Kabul: `01-analiz.md` Faz 4 notlarına işlendi |


---

# Faz 2 — Ana ekran (US-1…4, US-6)

Yazan: IT Direktörü · Tarih: 2026-12-05 · Sürüm: Fable incelemesi işlendi (bulgu tablosu en altta), **kullanıcı onaylı (2026-12-05)**

Kullanıcı kararları (2026-12-05): girişçi rolü olmayan ORGANIZATION kullanıcısı **her zaman holding ana ekranına
(`/home`)** iner; Faz 2 = 2a → gösterim → 2b; hedef gerçekleşme kuralları onaylı; kritik riskler, yenilenebilir
oranı, yoğunluk, EMS atık ertelendi, Hedefler grafiğinde yalnız emisyon hedefleri.
Dal: aynı `feature/dashboard` worktree'leri. Admin paneli değişmez. Migration yok.

Faz 2 iki adımdır (Fable #21):
- **2a (bu sözleşme):** üst bar + App Launcher, holding ↔ şirket geçişi, karşılama, Hızlı Erişim, KPI'lar,
  4 sunucu grafiği, grafik ızgarası ve kayıt mekaniği, Panoyu Düzenle Drawer'ı.
- **2b (2a gösterildikten sonra ayrı sözleşme):** mevcut ürün widget'larının (karbon, su, ESG, EMS, PCAF
  sekmeleri) grafik kataloğuna alınması — `TileCardContext`, EMS/PCAF veri sağlayıcıları, başlık kaynağı.
  Yazılı KK'ler bunu şart koşmuyor; 2a tek başına gösterilebilir.

## Kapsam (2a)
- KK-1…KK-8, KK-10…KK-38, KK-53…KK-58, KK-73. **KK-9 (Detaylı Analiz butonu) Faz 3'te**; 2a'da buton yok.
  `01-analiz.md` faz notları buna göre güncellenir.
- Hedef görünüm: `kaynak/image1.png`, `image2.png`, `image4.jpeg`, `image6.png` ("Tümünü Yönet" ve Energy
  Manager yok).

## Rol ve görünüm kararı (kırmızı çizgi)
`foundation/src/views/company/home/index.tsx` üç dala ayrılır:

| Koşul | Ana ekran | Yan menü | Header ürün değiştirici |
|---|---|---|---|
| `useIsDataEntry()` (şirket seviyesi girişçi) | bugünkü `GreetingBanner` + `DataEntryDashboard` + `DataEntryShortcuts` | bugünkü | bugünkü (yok) |
| `useHasDataEntryRole()` ama girişçi değil (organizasyon seviyesi / karma rol) | bugünkü `GreetingBanner` + `SustainabilityPerformance` (dosyaları kalır) | bugünkü | bugünkü `AppsPopover` |
| diğerleri | **yeni `HomeScreen`** | yok (`hideNav`) | yeni App Launcher |

- **Diff'i boş kalacak dosyalar:** `config/data-entry-navigation.tsx`, `auth/guard/data-entry-redirect.tsx`,
  `auth/authz/use-is-data-entry.ts`, `views/company/home/data-entry/**`, `components/data-entry-shortcuts.tsx`,
  `components/greeting-banner.tsx`, `components/sustainability-tabs.tsx`, `tabs/**`.
- `layouts/dashboard/layout.tsx`: yeni isteğe bağlı `hideNav` prop'u (nav genişliği 0; `NavVertical`/`NavMini`/
  `NavHorizontal` ve header'daki mobil menü düğmesi çizilmez; `main.tsx` boşlukları buna göre). **57-62.
  satırların (girişçi menü dallanması) davranışı değişmez**; `hideNav` yalnız `home-dashboard-layout.tsx`'ten,
  yalnız girişçi rolü olmayan kullanıcıda verilir.
- `/home/*` backend uçları girişçi rollerine 403 (Faz 1); yeni ekran bu rollerde render edilmez.

## Holding ↔ şirket geçişi (KK-3; Fable #1)
- Holding görünümü = organizasyon seviyesinde `/home`. Şirket görünümü = `/home/com/{id}/home`.
- `company-dialog/index.tsx` `getHrefOfCompany`'ye **ana ekran dalı**: mevcut modül ana ekransa
  (`name==="organization"` ve `basePath==="/home"`) id 0 → `/home`, şirket → `/home/com/{id}/home`. Ürün
  ekranlarındaki ve `/organization/**`'daki mevcut dallar değişmez. `use-custom-link`'in ana ekranda ürettiği
  `/home/home` yolu düzeltilir (ana ekran bağlantıları mutlak yol kullanır).
- **İniş yolu (kullanıcı kararı):** girişçi rolü olmayan ORGANIZATION kullanıcısı kökten (`[lang]/page.tsx`)
  **her zaman** holding ana ekranına `/home` iner (`moduleCompanyId` çerezi olsa da). Girişçi rolündeki
  kullanıcının iniş yolu (bugünkü dallar) değişmez. Rol bilgisi sunucu tarafında `session.user`'dan okunur;
  rol yoksa bugünkü davranış korunur.
- Holding bağlamında ürüne tıklama (launcher, Hızlı Erişim): bugünkü `AppsPopover` ile aynı — organizasyon
  seviyesi ürün ekranı (`/{module}{href}`). *(İnceleme F4 sonrası değişti: ürün layout'ları organizasyon seviyesini
  destekliyor; şirket seçim dialog'u kaldırıldı.)*

## Backend

### Grafik kataloğu ve ucu (Fable #7, #11, #16)
- Grafik tanımları sağlayıcılardan ayrılır: `HomeChartCatalog` (Spring bean) — `HomeChartDefinition(key,
  Set<ModuleEnum> modules, titleTr, titleEn, defaultW, defaultH, minW, minH, multiInstance, holdingSupported,
  serverData)`. Bağlamda görünürlük: `modules ∩ context.modules ≠ ∅` ve holding'de `holdingSupported`.
  Veri: grafik başına `HomeChartDataSource` bileşeni.
- `HomeChartDefinitionDto`'ya `modules: ModuleEnum[]`; mevcut `module` alanı = bağlamdaki **ilk lisanslı** modül.
- **Uç** `GET /home/charts?companyId=&period=&keys=k1,k2` (KPI ucunun deseni, toplu). Yetki catalog ile aynı
  (`HOME_ACCESS` + bağlam). `keys` en fazla 20; bağlam kataloğunda olmayan ya da `serverData=false` anahtar
  sessizce atlanır (KPI ile aynı; ayrı hata kodu yok). `period` KPI ucuyla aynı doğrulama.
- Yanıt `HomeChartDataDto[]` istenen sırayla:
  ```json
  [ { "key": "carbon.emissionPerformance", "kind": "SERIES", "hasData": true,
      "categories": ["2021","2022","2023","2024","2025"],
      "series": [ { "key": "total", "title": "Toplam emisyon", "unit": "tCO₂e", "values": [1.5, 2, null, 4, 5] } ],
      "items": [], "total": null, "notes": [] },
    { "key": "carbon.emissionDistribution", "kind": "DISTRIBUTION", "hasData": true, "categories": [], "series": [],
      "items": [ { "key": "scope1", "title": "Kapsam 1", "value": 1820.4, "unit": "tCO₂e", "percent": 14.4, "detail": null } ],
      "total": 12640.0, "notes": [] },
    { "key": "carbon.sustainabilityTargets", "kind": "PROGRESS", "hasData": true, "categories": [], "series": [],
      "items": [ { "key": "t-12", "title": "2030 Net Sıfır Yolu", "value": 76.2, "unit": "%", "percent": 76.2,
                   "detail": "2019 → 2030 · Şirket A" } ],
      "total": null, "notes": [] } ]
  ```
  - Kategoriler ISO (`yyyy`, `yyyy-MM`); ön yüz yerelleştirir. Lisanssız modülün serisi **dönmez**.
    `hasData=false` → ön yüz boş durum. `notes`: kullanıcıya gösterilecek kısa uyarı anahtarları
    (ör. `ENERGY_MONTHLY_ONLY`).
- **İstek-içi bellek:** aynı istekte (şirket, yıl) karbon kapsam toplamları bir kez hesaplanır (request-scoped
  memo), KPI ve grafik sağlayıcıları paylaşır.

### Sunucu grafikleri (holding destekli)
| Anahtar | Modüller | Tür | Kaynak | Holding |
|---|---|---|---|---|
| `carbon.emissionPerformance` | CARBON | SERIES, `period-4…period` toplam | Carbon sağlayıcının kapsam toplamı (memo) | yıl başına Σ |
| `carbon.emissionDistribution` | CARBON | DISTRIBUTION kapsam 1/2/3 + `total` | aynı | Σ tutar, yüzde yeniden |
| `carbon.sustainabilityTargets` | CARBON | PROGRESS | `Decarbonization` (kurallar aşağıda) | tüm şirketlerin geçerli hedefleri, en fazla 10 satır (hedef yılı yakın olan önce), `detail`'de şirket adı |
| `home.energyWaterPerformance` | CARBON, WATER | SERIES, 12 ay: `energy` (MWh, CARBON lisansıyla), `water` (m³, WATER lisansıyla) | enerji: **yeni gruplu CDP sorgusu**; su: `WaterDashboardService.getMonthlyConsumption` | ay başına Σ |

- **Enerji (Fable #8):** `EnergyCdpEmissionRepository`'ye mevcut formülle `companyId IN :ids AND period IN
  :periods ... GROUP BY period` sorgusu (in-house ve outside). Aylık seri = `yyyy-MM` dönemleri; KPI = `yyyy` +
  12 ay. Satır yoksa `hasData=false` (0 ile karıştırılmaz). Not `ENERGY_MONTHLY_ONLY`: yıllık enerji girişleri
  aylık seride görünmez; su yıllık girişleri 12 aya bölünür (mevcut su servisi davranışı).
  Kapsam kararı (kullanıcı, 2026-12-05): enerji = **kurum içi + kurum dışı** (CDP ekranındaki yalnız kurum içi
  MWh'tan bilinçli olarak farklı).
- **Mockup'tan sapma:** "Yenilenebilir enerji hedefi" ve "Su tüketimi hedefi" için sistemde sayısal hedef yok →
  satır gösterilmez.

### Hedef gerçekleşme kuralları (Fable #9; kullanıcı onaylı)
1. Geçerli hedef: `method = ABSOLUTE_TARGET`, `targetEmission` dolu, `baz = getTotalEmission() > targetEmission`,
   `basePeriod ≤ seçili yıl ≤ targetPeriod`. Yoğunluk hedefleri kapsam dışı (mevcut hesap tutarsız; açık nokta).
2. Gerçekleşen = seçili yılda, bazı > 0 olan kapsamların toplam emisyonu (Carbon sağlayıcının raporlama sınırı).
   Seçili yılda karbon verisi yoksa satır/KPI `hasData=false` ("Veri yok"); 0 sayılmaz.
3. Gerçekleşme % = (baz − gerçekleşen) / (baz − hedef) × 100, BigDecimal, kırpılmaz (aşım ve geri gidiş görünür).
4. **KPI `carbon.targetAchievement`:** şirket başına tek hedef — hedef yılı seçili yıla en yakın olan (eşitlikte
   en son oluşturulan). Holding: seçilen hedeflerin Σ(baz − gerçekleşen) / Σ(baz − hedef).
   `HomeMetricRawValue`'ya BigDecimal oran desteği. Önceki yıl değeri aynı kuralla hesaplanır.
5. Grafik: tüm geçerli hedefler satır satır.
6. Repository'ye sayfasız `findByCompanyIdIn` (silinmemiş).

### KPI'lar
| Anahtar | Modül | Tür | betterWhen | defaultOrder | Tanım |
|---|---|---|---|---|---|
| `carbon.totalEmission` | CARBON | AMOUNT | DOWN | 1 | (Faz 1) |
| `carbon.targetAchievement` | CARBON | PERCENT | UP | 2 | yukarıdaki kurallar |
| `esg.reportingProgress` | GRI | PERCENT | UP | 3 | (Faz 1) |
| `water.consumption` | WATER | AMOUNT | DOWN | 4 | (Faz 1) |
| `tsrs.reportingProgress` | TSRS | PERCENT | UP | 5 | (Faz 1) |
| `carbon.energyConsumption` | CARBON | AMOUNT (MWh) | DOWN | 6 | gruplu CDP sorgusu, yıllık |
| `water.footprint` | WATER | AMOUNT (m³) | DOWN | 7 | Σ(blueWaterAmount + totalGrayWater); başlık "Su Ayak İzi (mavi + gri)" |
| `carbon.scope1/2/3Emission` | CARBON | AMOUNT | DOWN | — | (Faz 1) |

- Varsayılan KPI'lar = lisanslı olanlardan `defaultOrder`'a göre ilk 4. Faz 1 testleri ve `docs/HOME_API.md`
  yeni sıraya göre güncellenir.
- **Ertelenen (açık nokta):** kritik riskler (TSRS seviye çözümünde belge/kod çelişkisi, `resolveImportanceLevel`
  hiçbir eşik tutmazsa en yüksek seviyeyi veriyor — önce o netleşmeli; Fable #10), yenilenebilir enerji oranı (CDP
  oran alanı hep 0 — ayrı hata), emisyon yoğunluğu (bir yılda birden çok payda), EMS atık miktarı (birim karışık).
  Mockup'taki "Kritik Riskler" kartı 2a'da yok.

### Tercih değişiklikleri (Fable #2, #13)
- `quickAccess.products`: **`null` = varsayılan** (ön yüz ilk 6 erişilebilir ürünü gösterir), `[]` = kullanıcı
  hiçbirini seçmedi. GET varsayılanı `null`; PUT `null`'u korur. (Faz 1'de varsayılan `[]` idi; kayıtlı `[]`
  satırı yerelde yok.)
- `charts.items` varsayılanı: bağlamda görünen sunucu grafikleri **lisans süzmesinden sonra** sırayla, 2 sütun
  (`w=3`, `h=9`) yerleştirilir (sıra: emissionPerformance, sustainabilityTargets, energyWaterPerformance,
  emissionDistribution). Kayıtlı tercih varsa dokunulmaz.

### Testler
`HomeControllerIntegrationTest` genişler: charts ucu yetki/IDOR (başka şirket, girişçi 403, lisanssız anahtar
atlanır), yalnız WATER lisanslı organizasyonda `home.energyWaterPerformance` görünür ve yalnız `water` serisi
döner, holding toplamı = şirket toplamları (emisyon serisi, dağılım yüzdesi, enerji ayı), hedef kuralları
(ABSOLUTE, yoğunluk atlanır, aralık dışı atlanır, verisiz yıl `hasData=false`, çok hedefte KPI seçimi, holding
oranı), PROGRESS 10 satır sınırı, `water.footprint`, enerji KPI'sı ve verisiz durum, varsayılan KPI sırası,
varsayılan grafik yerleşimi (yalnız WATER → tek grafik (0,0)), `quickAccess.products` null/[] ayrımı. Paydaş
kullanıcı tipleri (`ESG_COMPANY`/`TSRS_COMPANY`) için `/home/*` 403 testi. `docs/HOME_API.md` güncellenir.

## Frontend

### Tercih düzenleyici (Fable #3)
`platform/core/src/services/home/use-home-preference-editor.ts` — ana ekranın tercihe tek erişim noktası:
- Sunucu verisi + yerel **çalışma kopyası**; ızgara kirliyken kaynak çalışma kopyasıdır (dönen GET onu ezmez).
- Izgara değişikliği: çalışma kopyası güncellenir, 800 ms debounce; ateşlerken **en güncel** kopyayı PUT eder.
- Mutasyonlar sıralı (bir PUT bitmeden ikincisi başlamaz; bekleyen en son kopya tek PUT olur). Başarıda
  `invalidate` yerine yanıtla `setQueryData` (Faz 1 `onSuccess` buna göre değişir; başka tüketici yok).
- Drawer açılırken bekleyen kayıt `flush` edilir; Drawer Kaydet'te bekleyen debounce iptal + tek PUT; `pagehide`
  ve unmount'ta `flush`.
- Hata: snackbar, çalışma kopyası korunur, sonraki değişiklikte yeniden denenir.

### Izgara (Fable #2)
- md ve üstü: `TileLayoutProvider` kontrollü kip. **Kayıt yalnız kullanıcı eylemiyle:** `onDragStop`,
  `onResizeStop` ve kaldırma; RGL'nin ilk yerleştirmede/sıkıştırmada çağırdığı `onLayoutChange` kayıt tetiklemez
  (gerekirse mindash `TileLayout`'a isteğe bağlı `onUserLayoutChange` prop'u; varsayılan davranış aynı).
- md altı (<900 px): `TileLayout` yerine düz `Stack`; grafikler `y,x` sırasıyla tam genişlik, yükseklik
  `h × 30 px + boşluk`; sürükle/boyutlandır ve kayıt yok. Mobilde açmak masaüstü yerleşimini değiştirmez.
- Ana ekran kartları (KK-16): sunucu grafiklerini ana ekran kendi `HomeChartCard`'ıyla çizer (gölgesiz, 1 px
  `divider` çerçeve, `borderRadius: 2`, sürükleme tutamağı, ⋮ menüde "Kaldır"; `tileId` = tercih öğesi `id`).
  Mindash `TileCard` değişmez.

### Ekran bileşenleri (`foundation/src/views/company/home/home-screen/`)
- `home-screen.tsx` — üst satır: tarih, "Merhaba, {ad}", alt başlık; sağda düzenle ikonu + yıl seçici
  (`usePeriodStore`). Sonra Hızlı Erişim, KPI satırı, grafik ızgarası (görünürlük bayraklarına göre).
- `quick-access.tsx` — seçili ürün çipleri (logo + ad) + "Tüm Ürünler" (launcher'ı açar).
  `products=null` → `useAccessibleProducts()`'tan ilk 6; erişilemeyen ürün atlanır.
- `kpi-card.tsx` — ikon, başlık, değer + birim, değişim çipi (PERCENT → "%x", POINT → "x puan", ok yönü;
  renk `betterWhen`'e göre yeşil/kırmızı), "{yıl-1}'e göre", `hasData=false` → "Veri yok". xs 1, sm 2, md+ 4 sütun.
- `charts/` — `emission-performance` (bar, seçili yıl koyu), `emission-distribution` (donut, ortada toplam),
  `sustainability-targets` (ilerleme çubukları, `detail` alt satır), `energy-water-performance` (çift eksen bar,
  tooltip ay + iki değer, `notes` alt satır). recharts + mindash `recharts` yardımcıları. Veri tek
  `useHomeCharts(period, keys)` sorgusundan (ızgaradaki sunucu grafiklerinin anahtarları).
- Durumlar: her bölümde yükleniyor (skeleton) / boş / hata (yeniden dene). Katalog ya da tercih yüklenemezse
  sayfa düzeyi hata kartı. Holding'de `me.companies` boşsa bilgi mesajı (şirket bulunamadı). Lisanslı KPI yoksa
  KPI bölümü "gösterilecek gösterge yok"; erişilebilir ürün yoksa Hızlı Erişim ve launcher ikonu gizli.

### Panoyu Düzenle Drawer'ı (`edit-board-drawer/`)
- Sağdan MUI `Drawer`; sekmeler Hızlı Erişim / Göstergeler / Grafikler; altta İptal / Kaydet.
- Açılışta düzenleyiciden **etkin** tercihle taslak (ürünler `null` ise etkin ilk 6 somutlaşır). Kaydet tek PUT;
  İptal ve X taslağı atar (KK-24).
- Her sekme: görünürlük anahtarı (KK-23/30/36), arama, "Seçili …" (sayaç) ve "Diğer …"; seçili listede `@dnd-kit`
  sortable. Sınırlar: ürün 6, gösterge 4 (sınırda seçilmemişler pasif). Grafik sınırsız.
- Gösterge/grafik satırındaki ürün etiketi: `module` → `findLandingProduct(module)` katalog adı (Fable #20c).
- Grafik sırası Drawer'da değiştiyse yerleşim seçili sıraya göre yeniden dizilir (w/h korunur, 6 sütuna soldan
  sağa); değişmediyse x/y korunur. Yeni grafik `defaultW/H` ile en alta.

### Üst bar ve App Launcher (Fable #6, #17, #20)
- Yeni `core/src/layouts/_common/app-launcher/`: 9 nokta ikonu, Popover (dışarı tıklayınca kapanır), "Ürünler" +
  "{N} Ürün" çipi, `groupProductsBySeries(useAccessibleProducts())` seri başlıkları, 2 sütun ürün (logo, ad, kısa
  açıklama), etkin ürün vurgusu (AppsPopover'daki gibi), `companyId===29` gizleme kuralı. Açık/kapalı durumu küçük
  bir zustand store'da (Hızlı Erişim "Tüm Ürünler" aynı paneli açar).
- `header.tsx`: launcher logonun solunda; koşul **`!hasDataEntryRole`**. `hasDataEntryRole && !isDataEntry` →
  bugünkü `AppsPopover` aynen; `isDataEntry` → bugünkü gibi hiçbiri. Ana ekranda başlık "Sustable Sustable" yerine
  logo + "Sustable". `/organization/**` başlığı ("Parent Company") değişmez, launcher orada da görünür.
  `layouts/main/header.tsx` (resources) kapsam dışı; `apps-popover/` silinmez. Sağ taraf değişmez.

### i18n
`foundation/src/app/locales/{tr,en}/dashboard.ts` → `home.*`; launcher metinleri
`core/src/locales/{tr,en}/product-catalog.ts`. KPI/grafik başlıkları backend'den.

## Görevler
| # | Ajan | Depo | Görev | Bağımlılık | KK |
|---|---|---|---|---|---|
| G-4 | backend-developer | sustable-backend | grafik kataloğu + `/home/charts`, 4 sunucu grafiği, gruplu CDP sorgusu, hedef kuralları, 2 yeni KPI + sıra, istek-içi memo, tercih varsayılanları (`null` ürün, grafik yerleşimi), testler, `docs/HOME_API.md` | — | KK-7, 11, 14, 15, 31, 34, 38 |
| G-5 | frontend-developer | sustable-frontend | rol dallanması + `hideNav`, CompanyDialog ana ekran dalı, tercih düzenleyici, ana ekran + KPI + Hızlı Erişim, ızgara (masaüstü/mobil), 4 grafik, Drawer, App Launcher + header | sözleşme (bu bölüm) | KK-1…8, 10…38, 53…58, 73 |

Sözleşme sabit; G-4 ve G-5 paralel.

## Doğrulama
- Backend: derleme, `Home*` testleri, tam tur.
- Frontend: `tsc` + lint; korunan dosyaların diff'i boş (`git diff develmaster... -- <liste>`).
- Tarayıcı (yerel `sustable_dashboard`): şirket kullanıcısı; holding görünümü ve holding ↔ şirket geçişi (KK-3);
  yalnız TSRS / yalnız GRI organizasyonu; Veri Girişçisi şirket seviyesi, organizasyon seviyesi ve karma rol (ana
  ekran, menü, header bugünküyle aynı); mobil genişlikte açıp masaüstü yerleşiminin değişmediği; hızlı ardışık
  sürükleme + Drawer Kaydet (yerleşim kaybı yok); holding ana ekranın toplam yüklenme süresi (bütçe 3 sn).
- Fable kod incelemesi + `yetki-denetcisi`.

## Riskler
- Holding toplam yükleme süresi (memo + gruplu CDP sorgusu ile karşılanması bekleniyor; ölçülecek).
- Enerji aylık serisi yıllık CDP girişlerini içermez (not gösterilir).
- `water.footprint` tanımı (mavi + gri) İş Birimi doğrulaması bekliyor; başlıkta tanım açık yazılır.
- Eski sekme yerleşimleri (`company-*-tab-layout` localStorage) yalnız legacy dalda kullanılır; taşınmaz.

## Fable Faz 2 plan incelemesi (2026-12-05) — karar özeti
| # | Önem | Bulgu | Karar |
|---|---|---|---|
| 1 | KRİTİK | Holding ↔ şirket geçişi ana ekrana dönmüyor, `/home/home` | Kabul: CompanyDialog ana ekran dalı; iniş yolu kullanıcıya |
| 2 | ÖNEMLİ | Mobil/ilk yerleşim kullanıcı eylemi olmadan PUT | Kabul: kayıt yalnız drag/resize/kaldır; mobilde Stack; varsayılan lisans sonrası |
| 3 | ÖNEMLİ | İyimser + debounce + invalidate yarışı, Drawer çakışması | Kabul: tercih düzenleyici |
| 4 | ÖNEMLİ | Mevcut widget'lar sarmalanamaz (sabit `tileId`) | Kabul: 2b'ye; 2a'da ana ekran kendi kartı |
| 5 | ÖNEMLİ | Boş `navConfig` nav'sız layout vermez | Kabul: `hideNav` prop'u, 57-62 davranışı korunur |
| 6 | ÖNEMLİ | Org/karma girişçi AppsPopover'ı kaybeder | Kabul: launcher yalnız `!hasDataEntryRole` |
| 7 | ÖNEMLİ | Çok modüllü grafik sağlayıcı yapısına oturmuyor | Kabul: `HomeChartCatalog`, `modules` kesişimi |
| 8 | ÖNEMLİ | CDP `yyyy-MM` ile çağrılamaz, 24 sorgu | Kabul: gruplu tek sorgu, `hasData` |
| 9 | ÖNEMLİ | Hedef tanımında sahte başarı, aralık, çok hedef | Kabul: 6 kural; kullanıcı onayına |
| 10 | ÖNEMLİ | Kritik risk tanımı güvenilmez | Kabul: ertelendi |
| 11 | ÖNEMLİ | Sayfa toplamı ölçülmüyor, tekrar hesap | Kabul: toplu uç + memo + sayfa bütçesi |
| 12 | KÜÇÜK | `defaultOrder` çelişkisi | Kabul: tekil sıra |
| 13 | KÜÇÜK | Ürün listesi `[]` iki anlamlı | Kabul: `null` = varsayılan |
| 14 | KÜÇÜK | `scope-pie-chart` düşmüş, başlık kaynağı | 2b'ye (yerini `emissionDistribution` alır) |
| 15 | KÜÇÜK | EMS sağlayıcısı pahalı | 2b'ye |
| 16 | KÜÇÜK | DTO boşlukları | Kabul: `hasData`, `total`, ISO, `notes`, hata kodu yok |
| 17 | KÜÇÜK | Boş/hata durumları, holding ürün tıklaması | Kabul: durumlar; ürün tıklaması sonradan F4 ile `AppsPopover` davranışına çevrildi (dialog yok) |
| 18 | KÜÇÜK | Test boşlukları | Kabul: listeler genişletildi |
| 19 | KÜÇÜK | Belge tutarsızlıkları | Kabul: korunan liste, KK-9, `01` notları |
| 20 | KÜÇÜK | Launcher store, vurgu, etiket, su ayak izi | Kabul (su ayak izi riskte) |
| 21 | KÜÇÜK | Faz 2'yi böl | Kabul: 2a / 2b (kullanıcıya bildirilir) |

---

# Faz 2b — Ürün grafiklerinin kataloğa alınması

Yazan: IT Direktörü (Proje Yöneticisi rolüyle) · Tarih: 2026-12-05 · Sürüm: Fable incelemesi işlendi (karar tablosu en altta), **kullanıcı onaylı (2026-12-05): ürün grafikleri yalnız şirket görünümünde**

Dal: aynı `feature/dashboard` worktree'leri (BE `5936b40b`, FE `b3b2a71c8` üstüne). Migration yok, admin değişmez.
Kaynak: `01-analiz.md` teknik plan 2. madde ("mevcut ürün widget'ları grafik kataloğuna eklenir"), KK-33, KK-34,
KK-38; Faz 2 Fable #4, #14, #15.

## Envanter özeti (2026-12-05 keşfi)
- Bugünkü sekmeli `SustainabilityPerformance` (carbon/water/esg/pcaf/ems) `platform/core/src/components/dashboard/**`
  widget'larını kullanıyor. Ürün uygulamaları (carbon, water, ems, bank) **kendi kopyalarını** kullanıyor; core
  widget'ları ayrıca ESG GRI ürün panosu (`platform/esg/src/views/gri/dashboard/dashboard-layout.tsx`) ve girişçi
  panosu (`foundation/.../home/data-entry/index.tsx`: carbon aylık emisyon, su aylık tüketim) kullanıyor.
- **Hiçbir widget holding seviyesinde çalışmıyor:** uçlar şirket bazlı (`hasAccessCompany`), `useCompanyId()`
  organizasyon seviyesinde 0, sorgu middleware'de kapanıyor.
- Yıl: çoğu widget `usePeriodStore`'dan okuyor — ana ekranın yıl seçicisiyle aynı store. EMS/PCAF yılı sekmeden
  prop alıyor; PCAF'ın 3 trend ucu yılı yok sayıyor (çok yıllık seri).
- `TileCard` (`libs/mindash/.../tile-layout/tile-card.tsx`) kendi `Card`'ını, başlığını, `.drag-handle`'ını ve
  "Kaldır" menüsünü çiziyor; `useTileLayout()` provider dışında hata fırlatıyor. Carbon/water/esg widget'larında
  `tileId` sabit. Ana ekran kartına (`HomeChartCard`) olduğu gibi konursa çift çerçeve, çift tutamak, çalışmayan
  Kaldır; mobil yığında (provider dışı) çöker.
- EMS/PCAF: veri sekmede 8/10 paralel `useMutation` ile çekilip saf grafik bileşenlerine prop veriliyor (önbellek yok).
  Backend'de uç başına tek toplama sorgusu, şirket döngüsü yok.
- Yetki: `/dashboard/report` ve `/esg/prioritization-analysis/chart` `USER_ROLES` ister (organizasyon kullanıcısı
  `ROLE_USER_ORGANIZATION` ve denetçiler 403). Diğerleri yalnız `hasAccessCompany`. Hiçbirinde lisans kontrolü yok.

## Kapsam kararı
**Alınacak 35 grafik** (hepsi `serverData=false`, `holdingSupported=false`, `multiInstance=false`):

| Ürün (modül) | Anahtarlar | Kaynak bileşen |
|---|---|---|
| Carbon (CARBON) — 3 | `carbon.monthlyEmission`, `carbon.facilityGroupEmission`, `carbon.facilityTreemap` | `dashboard/carbon/{monthly-emission-statistics,facility-group-emission,facility-treemap}` |
| Su (WATER) — 7 | `water.monthlyConsumption`, `water.monthlyGrayWater`, `water.monthlyBlueWater`, `water.top10Facilities`, `water.intensityTrends`, `water.pollutantLoad`, `water.grayWaterByParameter` | `dashboard/water/*` |
| GRI (GRI) — 8 | `esg.totalEmployees`, `esg.nonRenewableEnergy`, `esg.renewableEnergy`, `esg.employeeAgeDistribution`, `esg.totalEmployedCount`, `esg.economic201`, `esg.economic204`, `esg.griPrioritization` | `dashboard/*` ESG widget'ları |
| EMS (EMS) — 7 | `ems.wasteDistribution`, `ems.targetStatus`, `ems.riskOpportunity`, `ems.riskActionStatus`, `ems.topCriticalRisks`, `ems.topCriticalDimensions`, `ems.impactComparison` | `dashboard/ems/{ems-donut-chart,ems-bar-chart}` + yeni veri sarmalayıcısı |
| PCAF (PCAF) — 10 | `pcaf.emissionTrend`, `pcaf.emissionIntensityTrend`, `pcaf.scoreTrend`, `pcaf.portfolioCoverage`, `pcaf.emissionByAssetClass`, `pcaf.assetClassIntensity`, `pcaf.sectoralEmissionIntensity`, `pcaf.top10CarbonIntenseCustomers`, `pcaf.dataQualityDistribution`, `pcaf.scoreSectorHeatmap` | `dashboard/pcaf/*` + yeni veri sarmalayıcısı |

**Alınmayanlar (gerekçeli):** `carbon.scopeDonut` (yerini sunucu grafiği `carbon.emissionDistribution` aldı, Fable
#14); `home-featured` (başlıksız KPI kutuları, WATER/PCAF uçlarına da gidiyor — KPI satırıyla örtüşür);
`pending-approvals-performance-chart` (`TileCard` değil, yalnız `ROLE_USER`, operasyonel ekran); EMS `risk-heatmap`
(bugünkü sekmede de gösterilmiyor).

**Holding:** bu 35 grafik holding'de listelenmez (`holdingSupported=false`); holding görünümünde yalnız 4 sunucu
grafiği kalır. Holding toplamı için organizasyon uçları ayrı iş (kullanıcıya sorulacak açık nokta).

## Backend
- `HomeChartDefinition`'a `Set<String> requiredRoles` (boş = `HOME_ACCESS`'in tüm rolleri). Görünürlük:
  mevcut kurala ek olarak principal'ın rolleri `requiredRoles` ile kesişmeli. `HomeContext` principal rollerini
  taşır (`HomeContextResolver` doldurur; SecurityContext'ten, istek parametresinden değil).
- GRI grafikleri `requiredRoles = {ROLE_ADMIN_ORGANIZATION, ROLE_ADMIN_COMPANY, ROLE_USER_COMPANY}` (`USER_ROLES`
  ile aynı küme; sabit tek yerde, `SustableConstants` ifadesinden türetilmez, yanına yorumla bağlanır).
- `HomeChartDefinitionDto`'ya **`serverData: boolean`** (FE tipi, `HOME_API.md`, test; Fable #1).
- `HomeChartCatalog`'a 35 `client(key, modules, titleTr, titleEn, defaultW, defaultH, requiredRoles)` tanımı: başlık
  TR/EN mevcut i18n metinlerinden (ESG'de backend rapor başlığıyla aynı anlam); **varsayılan boyut bugünkü sekme
  yerleşimlerinden** (`tabs/*-tab.tsx` `defaultLayout`; ör. treemap 6×10, tesis grubu 4×10, su kirletici 6×10, PCAF ısı
  haritası 6×14, EMS etki karşılaştırma 6×12, EMS halkalar 2×9; `esg.griPrioritization` 6×12; Fable #4, #6),
  `minW/minH` mevcut. Katalog sırası: 4 sunucu grafiği, sonra ürün
  grupları (carbon, water, GRI, EMS, PCAF).
- Davranış değişmeyenler: `GET /home/charts` `serverData=false` anahtarları zaten atlıyor; `PUT /home/preference`
  bağlam kataloğu dışındaki anahtarı düşürüyor (holding'de ürün grafiği kaydedilemez); varsayılan yerleşim yalnız
  4 sunucu grafiği.
- `docs/HOME_API.md`: katalog alanları ve ürün grafiklerinin şirket uçlarından beslendiği notu.

## Frontend
- **mindash `TileCard` çıplak kip (sabit `tileId` sorununun çözümü, Fable #4):** yeni `TileCardBareContext`
  (varsayılan `false`) + `TileCardBareProvider`. Bağlam `true` iken `TileCard` yalnız gövdeyi çizer (Card, başlık,
  tutamak, ⋮ menü yok) ve `useTileLayout()` çağırmaz (provider gerekmez). Hook sırası iki kipte aynı kalır
  (`useContext(TileLayoutContext)` ile; çıplak değilken provider yoksa bugünkü hata aynen fırlatılır). Bağlam
  yoksa davranış **birebir bugünkü** → ESG GRI panosu, girişçi panosu ve foundation sekmeleri değişmez.
  Widget dosyalarına dokunulmaz.
- **Ürün grafiği kayıt defteri** `home-screen/charts/product/registry.tsx`: düz statik `Record<anahtar, bileşen>`
  (widget'lar aynı route'ta zaten pakette; ApexCharts zaten tembel yükleniyor — Fable #7). Kayıtta olmayan anahtar
  boş durum + konsol uyarısı (sessiz çökme yok).
- **EMS/PCAF veri sarmalayıcıları** `home-screen/charts/product/{ems,pcaf}-charts.tsx`: her anahtar yalnız kendi
  ucunu çağırır; core'a su desenindeki gibi `createQuery` + `companyIdMiddleware` ile yeni sorgu hook'ları (`services/ems`,
  `services/pcaf`; şirket 0 iken kapalı; PCAF'ın 3 trend ucunda anahtarda `period` yok — Fable #8). Sekmelerin
  mutasyon hook'ları (`hooks/{ems,pcaf}/use-*-dashboard.ts`) aynen kalır. Başlık/dönüşüm eşlemesi bugünkü `ems-tab.tsx`/`pcaf-tab.tsx`'ten
  kopyalanır (sekme dosyaları korunan listede, değişmez); yıl ana ekranın `period`'u.
- **`ChartGrid` sunucu sorgusu (Fable #2):** `/home/charts` `keys`'i yalnız `serverData=true` anahtarlardan kurulur
  (en fazla 20 sunucu grafiği zaten 4 tanımla sınırlı); boşsa sorgu atılmaz. Ürün grafiğine sunucu sorgusunun
  `isLoading/isError/isFetching` durumu verilmez.
- **`HomeChart`:** `definition.serverData === false` → `HomeChartCard` içinde `TileCardBareProvider` + kayıt bileşeni.
  Başlık katalogdan (G-1 çift çeviri çıplak kipte oluşmaz), ikon modüle göre.
- **Çıplak kip yüksekliği (Fable #3):** çıplak kök açıkça `height:100%; position:relative; overflow:auto`; ürün
  grafiğinde `HomeChartCard` içerik dolgusu sıfır (widget kendi dolgusunu getiriyor), içerik kutusu flex kapsayıcı.
- **ESG iç kartı (Fable #4, karar):** 6 ESG widget'ı `TileCard` içinde ayrıca kendi `Card` + boş `CardHeader`'ını çiziyor.
  Ürün grafiği kapsayıcısında kapsamlı `sx`: iç `.MuiCard-root` gölgesiz/çerçevesiz/şeffaf, boş `.MuiCardHeader-root`
  gizli. Widget dosyası değişmez; kalan küçük görsel farklar tarayıcıda kontrol edilir ve kabul edilen sapma olarak
  yazılır. `esg.griPrioritization` kendi indirme düğmesi ve beyaz zeminiyle gelir (kabul).
- **Yükleniyor/hata durumları (Fable #5, karar):** EMS/PCAF sarmalayıcıları kendi sorgularının `isLoading` → iskelet,
  `isError` → "Grafik yüklenemedi" + yeniden dene çizer. Carbon/su/ESG için sarmalayıcı aynı sorgu hook'unu (aynı
  anahtar, react-query tekilleştirir, ek istek yok) çağırıp durumu okur: yüklenirken iskelet, hatada hata + yeniden
  dene; veri gelince widget. Render hataları için yerel sınıf hata sınırı (paket eklenmez; örnek
  `foundation/src/views/organization/analytics/index.tsx`).
- Drawer Grafikler sekmesi: değişmez (ürün etiketi ve arama mevcut). Mobil yığın: çıplak kip provider istemediği
  için çalışır.

## Korunan dosyalar (diff boş)
Faz 2 listesi aynen + `views/company/home/tabs/**` (zaten listede), `components/dashboard/**` widget dosyaları,
`platform/esg/src/views/gri/dashboard/**`.

## Testler
- Backend (`HomeControllerIntegrationTest`): ürün grafikleri yalnız şirket bağlamında ve lisanslı modülde
  listelenir; holding'de yok; GRI grafikleri `ROLE_USER_ORGANIZATION`/denetçide yok, `ROLE_ADMIN_COMPANY`'de var;
  `PUT` şirkette ürün anahtarını kabul eder, holding'de düşürür; `/home/charts` ürün anahtarını atlar.
- Backend ek (Fable #9): `ROLE_AUDITOR_COMPANY` ve `ROLE_USER_ORGANIZATION` ile PUT'ta GRI anahtarı düşer; katalog
  DTO'sunda `serverData`; tam eşleşmeli mevcut katalog testleri (`HomeControllerIntegrationTest` ~860-869) güncellenir.
- Frontend jest (`platform/foundation/specs/`; mindash'te jest yok — Fable #10): `TileCard` çıplak kipte provider
  olmadan render olur, başlık/menü yok; bağlamsız davranış eskisi gibi (provider yoksa hata). Kayıt defterindeki her
  anahtarın bileşeni var. `ChartGrid` sunucu `keys`'i yalnız sunucu grafiklerinden.
- Tarayıcı (`sustable_dashboard`): şirket 1'de her üründen bir grafik ekle → veri/boş durum, sürükle, yenile;
  holding'de ürün grafiği listelenmiyor; mobil yığın; ESG GRI ürün panosu ve girişçi panosu değişmedi; ağda
  EMS/PCAF için yalnız eklenen grafiğin ucu çağrılıyor; 20'den çok grafikte sunucu grafikleri dolu; yıl değişiminde
  ürün grafiği yenileniyor; ESG widget görünümü; ağ hatasında ürün grafiği hata durumu; karma rollü girişçinin eski
  sekmesinde "Kaldır" hâlâ çalışıyor (TileCard regresyonu).

## Görevler ve sıra
1. Backend (`backend-developer`): `requiredRoles`, bağlam rolleri, 35 tanım, testler, doküman.
2. Frontend (`frontend-developer`): mindash çıplak kip, kayıt defteri, EMS/PCAF hook ve sarmalayıcılar,
   `HomeChart` dalı, jest. Anahtar listesi bu sözleşmeden; backend'i beklemeden paralel.
3. İnceleme: Fable 5.2 high + `yetki-denetcisi`; tarayıcı denemesi Direktör.

## Riskler
- Ürün başına ayrı istek: ekranda çok sayıda ürün grafiği olursa istek sayısı artar (su grafikleri ortak uçları
  react-query ile paylaşır). Sayfa bütçesi (3 sn) şirket görünümünde ölçülür.
- Kopyalanan EMS/PCAF eşlemesi sekmedekinden zamanla ayrışabilir (sekme kaldırıldığında tek kaynağa iner).
- PCAF trend grafikleri seçili yıldan bağımsız çok yıllık seri gösterir (bugünkü davranış); grafik altında not.
- ESG widget başlıkları backend'den geliyor; ana ekranda katalog başlığı kullanılır, anlam aynı tutulur.
- Tesis kısıtlı kullanıcı ürün grafiklerinde bugünkü sekmelerdeki gibi şirket genelini görür (uçların servis katmanı
  tesis süzmesi bu işte değişmez; açık nokta).

## Fable Faz 2b plan incelemesi (2026-12-05) — karar özeti
| # | Önem | Bulgu | Karar |
|---|---|---|---|
| 1 | ÖNEMLİ | `serverData` katalog DTO'sunda yok | Kabul: DTO + FE tipi + doküman + test |
| 2 | ÖNEMLİ | Sunucu `keys`'ine ürün anahtarları giriyor; 20 sınırı sunucu grafiğini kesebilir | Kabul: yalnız sunucu anahtarları, boşsa sorgu yok |
| 3 | ÖNEMLİ | Çıplak kipte gövde 0 px | Kabul: açık yükseklik, kart dolgusu sıfır |
| 4 | ÖNEMLİ | ESG iç `Card`/boş başlık, öncelik matrisi boyutu | Kabul: kapsamlı `sx`, matris 6×12; kalan fark kabul edilen sapma |
| 5 | ÖNEMLİ | Hata sınırı sorgu hatasını yakalamaz; yükleniyor durumu yok | Kabul: sarmalayıcılar sorgu durumunu okur; yerel hata sınırı |
| 6 | KÜÇÜK | Tek tip 3×9 | Kabul: sekme yerleşim boyutları |
| 7 | KÜÇÜK | `next/dynamic` kazanç yok | Kabul: statik kayıt |
| 8 | KÜÇÜK | Elle sorgu anahtarı, PCAF trend yılı | Kabul: `createQuery` + middleware, trendde `period` yok |
| 9 | KÜÇÜK | Rol testleri, tesis kısıtı | Kabul: testler; tesis kısıtı açık nokta |
| 10 | KÜÇÜK | mindash'te jest yok; tarayıcı listesi | Kabul: foundation specs, liste genişletildi |

---

# Faz 3 — Detaylı Analiz (US-5, KK-9, KK-39…KK-52)

Yazan: IT Direktörü (Proje Yöneticisi rolüyle) · Tarih: 2026-12-05 · Sürüm: 2 (Fable 5.2 high incelemesi işlendi;
kullanıcı onayı 2026-12-05: "Onayla, başla")

Dal: aynı `feature/dashboard` worktree'leri (BE `98fb175f`, FE `b402354d4` üstüne). Hedef görünüm `kaynak/image5.png`.
Admin değişmez. Migration: `V75_1__ana_ekran_analiz_filtresi.sql`.

## Keşif özeti (2026-12-05)
- Karbon (`CompanyEmission`: `companyId`, `facilityId` (boş olabilir), `period`, `month` "01".."12", yıllık giriş "0"),
  enerji (`EnergyCdpEmission`, `sumEnergyMwhByPeriod` yalnız `period, month` gruplu) ve su (`WaterFootprintEmission`:
  yıllık girişler 12 aya açılmış) şirket × ay toplanabiliyor; **tesis × ay sorgusu yok**. Karbonda raporlama sınırı
  (`CarbonScopeTotals`: `ReportingBoundry` eşiği + sınır tesis listesi) **şirket başına** uygulanıyor.
- GRI/TSRS ilerlemesi yalnız şirket × yıl (`countCategoryCompletion`; her çağrı analiz ağacını yükler). EMS atık birimi
  karışık; PCAF yıllık, tesissiz.
- Tesis yetkisi: `AuthenticationMethodService.hasAccessFacility`/`getUserFacilities` (süpervizör rolleri tüm tesisler;
  diğerleri principal tesisleri, şirket eşlemesi yapmadan). Principal tesis listesi yalnız şirket tipindeki kullanıcıda
  dolar; ORGANIZATION AUDITOR'da boştur. `checkCompanyAndFacility` kullanıcı kısıtı uygulamaz → analizde kullanılmaz.
- Excel deseni backend Apache POI + FE `downloadBlobObject`; PNG deseni paketsiz SVG→canvas
  (`esg-chart-prioritization-chart.tsx`; lejant HTML olduğundan elle çiziliyor). Grafikler recharts; `useChartColors`
  8 renk. Kayıtlı tercih tablosu `user_dashboard_preference` bağlam başına tek kayıt; adlandırılmış filtre için yeni tablo.

## Kapsam ve kararlar
**İlk sürüm metrikleri (kullanıcı onayına):**

| Analiz alanı (modül) | Metrik anahtarı | Birim | Şirket | Tesis | Ay/Çeyrek | Not |
|---|---|---|---|---|---|---|
| Karbon Ayak İzi (CARBON) | `carbon.totalEmission`, `carbon.scope1Emission`, `carbon.scope2Emission`, `carbon.scope3Emission` | tCO₂e | ✓ | ✓ | ✓ | ana ekran KPI'sıyla aynı kural (biyokütle, raporlama sınırı) |
| Karbon Ayak İzi (CARBON) | `carbon.energyConsumption` | MWh | ✓ | ✓ | ✓ | kurum içi + dışı (onaylı tanım) |
| Su Ayak İzi (WATER) | `water.consumption`, `water.footprint` | m³ | ✓ | ✓ | ✓ | ayak izi = mavi + gri (KPI ile aynı) |
| GRI (GRI) | `esg.reportingProgress` | % | ✓ | — | — | yalnız yıllık (KK-42 lokasyonsuz, KK-43 yalnız YEAR) |
| TSRS (TSRS) | `tsrs.reportingProgress` | % | ✓ | — | — | yalnız yıllık (aynı sınır) |

Ertelenen: EMS atık (birim karışık), PCAF (banka ürünü, ayrı analiz ekranı var), kritik risk/yoğunluk (Faz 2 kararı).
"Analiz Alanı: Tümü" seçeneği tüm yetkili metrikleri listeler. Analiz kırılımları `HomeMetricDefinition`'dan ayrı
tanımlanır (ana ekranda `water.footprint` yalnız YEAR; analizde ay/çeyrek de var).

**Dönem ve kırılım (F#12, mockup "Dönem: 2025"):**
- MONTH (`yyyy-MM`) ve QUARTER (`yyyy-Qn`) **tek yıl**; YEAR (`yyyy`) için yıl aralığı en fazla 5. Varsayılan: ana
  ekranın yılı, MONTH (metrik desteklemiyorsa YEAR). Yıl sınırı 2000…(bu yıl + 1). Metrik kırılımı desteklemiyorsa
  seçenek pasif.
- **Yıllık girişler (karbon, enerji):** aylara dağıtılmaz. MONTH/QUARTER'da yalnız o yıl yıllık girişi varsa son sütun
  olarak `yyyy-A` ("{yıl} yıllık giriş") eklenir; not `ANNUAL_ENTRIES_SEPARATE`. Kategori sırası sunucuda sabittir, FE
  sıralamaz. Çizgi ve toplam çizgisinde `-A` noktası aylara bağlanmaz. Böylece satır toplamı YEAR görünümüyle ve ana
  ekran KPI'sıyla birebir aynıdır (KK-47). Su: yıllık girişler zaten 12 aya açık; `periodMonth` null/0 olan eski satır
  `-A` kovasına gider (düşmez).

**Karşılaştırma ve seçim:**
- `COMPANY` (seri = şirket) ya da `FACILITY` (seri = tesis; adı "Şirket / Tesis"). En fazla 20 seri. "Tümünü seç"
  ilk 20'yi seçer ve uyarı gösterir.
- Seçilebilir şirketler: holding'de principal'ın organizasyondaki şirketleri; şirket görünümünde aynı liste (o şirket
  ön seçili). Analiz sayfasında üst bardan şirket değiştirmek ana ekrana götürür (mevcut `getHrefOfCompany`; kabul).
- Tesisler (F#7, F#9): seçili şirketlerin tesisleri arasından `hasAccessFacility` geçenler; **tesisin şirketi DB'den
  çözülür ve principal şirketlerinde olmalıdır**. FACILITY modunda istekteki `companyIds` yok sayılır. Yetkili tesis
  listesi boşsa (ör. ORGANIZATION AUDITOR) "Lokasyon Bazlı" pasif ve açıklamalıdır.
- Karbonda raporlama sınırı dışındaki tesis değer üretmez; seri `outOfBoundary: true` ile işaretlenir ve FE açıklar
  (F#3). Tesis karşılaştırmasında toplam "seçili tesisler"dir; `facility_id` boş satırlar şirket toplamında vardır, tesis
  serilerinde yoktur → not `FACILITY_SELECTION_TOTAL` (F#3).
- **Yüzde metrikleri (F#11):** seri değeri şirketin oranı; toplam satırı/çizgisi Σpay/Σpayda; seri `total` ve `share`
  null; Pay % sütunu ve satır Toplam sütunu gizli; yığılı tür pasif. Katalogda metrik başına `chartTypes[]` ve
  `showRowTotal`.
- **Tutarlılık (KK-47):** grafik ve tablo tek `query` yanıtından; Excel aynı servis sonucundan üretilir.
- **Kayıtlı filtreler (KK-49, KK-50, IK-4):** kullanıcı + organizasyon bazında; ad organizasyonda kullanıcı için tekil
  (büyük/küçük harf duyarsız); en fazla 50; en fazla bir varsayılan; varsayılan sayfa açılışında uygulanır (holding ve
  şirket görünümünde aynı; şirket görünümünde varsayılan filtre yoksa o şirket ön seçili). Holding/şirket ayrımı yok.
  Uygulanabilirlik sunucuda çözülür (F#6, aşağıda).
- **Veri Girişçisi (F#8):** uçlar `HOME_ACCESS`; ayrıca servis `UserContext.isDataEntryUser()` ise 403 (karma rollü
  kullanıcı dahil). FE route'u girişçide `/home`'a döner; `me` gelmeden yükleniyor gösterir. Korunan dosyalar değişmez.

## Backend
Paket `service/home/analysis/`, controller `controller/home/HomeAnalysisController` (`/v1/home/analysis`), DTO
`dto/home/analysis/`. Yetki: **bütün uçlarda** `HOME_ACCESS` deseni (`?companyId=` bağlam parametresi; holding'de null;
organizasyon `HomeContext.organizationId`'den) + servis içinde girişçi reddi, her `companyId` için `hasAccessCompany`,
her `facilityId` için şirket çözümü + principal şirketi + `hasAccessFacility`. `getUserFacilities` şirket başına bir kez.

**Uçlar**
- `GET /home/analysis/catalog?companyId=` → `{ areas: [{key, module, title}], metrics: [{key, area, title, unit,
  valueType, supportsFacility, granularities[], chartTypes[], showRowTotal}], companies: [{id, name}],
  facilityComparisonAvailable }` (lisans + rol bağlamdan; başlıklar istek dilinden, `SystemLanguage`).
- `GET /home/analysis/facilities?companyId=&companyIds=1,2` → `[{id, name, companyId, companyName}]` (yetkili tesisler).
- `POST /home/analysis/query?companyId=` gövde `AnalysisRequest {metric, compareBy: COMPANY|FACILITY, companyIds[],
  facilityIds[], yearFrom, yearTo, granularity: MONTH|QUARTER|YEAR}` → `AnalysisResultDto {metric(tanım),
  categories[] (sunucu sırası: ISO + son sütun "yyyy-A"), series: [{id, name, companyName?, values[] (null = veri yok),
  total, share, outOfBoundary}], totals[] (kategori başına), grandTotal, hasData, notes[]}`.
  - Kurallar (F#15): seri sırası istek sırası; kategori listesi yoğun (verisiz ay da var, değer null); toplamlar ham
    değerden hesaplanıp birim ölçeğinde yuvarlanır; hepsi null seride `total` null; `grandTotal` 0/null iken `share` null.
  - Doğrulama: metrik bağlam kataloğunda; kırılım/tesis desteği; MONTH/QUARTER'da `yearFrom = yearTo`, YEAR'da aralık ≤ 5
    ve `yearFrom ≤ yearTo`; seri sayısı 1…20; FACILITY'de `facilityIds` boş değil; yüzde metriklerde şirket × yıl ≤ 40
    (F#21).
- `POST /home/analysis/export?companyId=` aynı gövde → `.xlsx` (POI; sayısal hücreler; başlık satırı, kategori
  sütunları, Toplam, Pay %, toplam satırı, metrik/birim/filtre/not özeti sayfası; dil istek dilinden). Tablo araması
  export'u etkilemez. Dosya adı `detayli-analiz-<metrik>-<yıl>.xlsx`.
- Kayıtlı filtre (hepsi `?companyId=`): `GET /filters`, `POST` (ad + içerik), `PUT /{id}` (ad/içerik), `DELETE /{id}`
  (soft-delete, varsayılanlığı da kapatır), `PUT /{id}/default`, `DELETE /{id}/default`. Yalnız principal'ın kendi
  kayıtları (başkasının id'si 404 — IDOR testi).
  - `GET /filters` her filtreyi kataloğa ve yetkiye göre ayıklayıp döner (F#6): erişimi kalmayan şirket/tesis düşer →
    `adjusted: true`; metrik lisanssızsa ya da seri kalmadıysa `invalid: true` ve varsayılan olarak uygulanmaz.
  - Kayıtta içerik `AnalysisRequest` olarak doğrulanır; içerik ≤ 16 KB.
  - Varsayılan atomikliği (F#10): önce toplu `UPDATE … SET is_default = false`, sonra hedef satır;
    `DataIntegrityViolationException` yakalanır, bir kez yeniden denenir. Ad tekrarı da tekil index ihlalinden ERR587'ye
    çevrilir (Java tarafı ön kontrol `Locale.ROOT`).

**Veri katmanı** — arayüz `AnalysisMetricSource` (metrik anahtarı → `Map<seriesId, Map<bucket, raw>>`):
- Karbon (F#1, F#2): yeni bağımsız sorgu yazılmaz; `CompanyEmissionDao`'daki KPI sorgusunun `where` kurucusu
  (biyokütle, `month in ("0","01".."12")`, `emissionImportant` birleştirmesi, sınır eşiği/tesis listesi, silinmiş kayıt,
  girişçi süzmesi) ortaklaştırılır ve yalnız `group by` (dönem, ay, tesis) parametrelenir. **Şirket başına bir sorgu**
  (en çok 20); sınır `HomeRequestMemo`'dan. Eşitlik testi: analiz YEAR toplamı = ana ekran KPI'sı.
- Enerji (F#4): tek ikiz sorgu `group by companyId, facilityId, period, month` (tekilleştirme `where` içinde, değişmez);
  şirket serisi Java'da toplanır.
- Su: `WaterFootprintEmissionRepository`'ye `company/facility × period × periodMonth` toplamı (tüketim, mavi, gri).
- GRI/TSRS: mevcut `countCategoryCompletion` şirket × yıl (≤ 40 çağrı; memo).
- Kova birleştirme (ay → çeyrek → yıl), `-A` kovası, toplam/pay hesabı tek sınıfta (`AnalysisAggregator`); yüzde
  metriklerde Σpay/Σpayda.

**Kayıtlı filtre tablosu** `home_analysis_filter` (F#17): `id`, `user_id`, `organization_id`, `name VARCHAR(100) NOT
NULL`, `content JSONB NOT NULL` (AnalysisRequest + seçili alan), `content_version INT NOT NULL`, `is_default BOOLEAN NOT
NULL DEFAULT FALSE`, audit + `is_deleted BOOLEAN NOT NULL DEFAULT FALSE`. Index: tekil `(user_id, organization_id,
lower(name)) WHERE is_deleted = FALSE`; tekil `(user_id, organization_id) WHERE is_default AND is_deleted = FALSE`.
Silinen filtrenin adı yeniden kullanılabilir. Entity `@SQLRestriction("IS_DELETED = false")` (ya da proje deseni
`@Where`); test profili `ddl-auto=validate` ile uyumlu.

**Hata kodları (yeni, `hata-kodu-ekle` skill'i, TR `\uXXXX`):** ERR584 analiz isteği geçersiz (metrik/kırılım/tesis
desteği), ERR585 dönem (yıl aralığı / tek yıl kuralı), ERR586 seri sınırı (20 seri; yüzde metrikte şirket × yıl 40),
ERR587 filtre adı tekrarı, ERR588 filtre sınırı (50), ERR589 filtre bulunamadı (404; başkasının id'si dahil — geliştirmede eklendi, Proje Yöneticisi onaylı).

**Testler (`HomeAnalysisControllerIntegrationTest` + birim):** şirket/tesis × ay/çeyrek/yıl toplamları; yıllık giriş
`-A` kategorisi (yalnız veri varsa, son sütun) ve YEAR toplamı = MONTH satır toplamı = ana ekran KPI'sı; raporlama sınırı
(şirket başına farklı eşik, sınır dışı tesis bayrağı); boş `facility_id` notu; enerji şirket/tesis; su null ay; yüzde
metrik toplamı ve null `total/share`; lisanssız metrik reddi; başka şirketin/tesisin id'si (IDOR) 403; başka şirketin
tesisi + kendi şirket id'si 403; tesis kısıtlı kullanıcı; ORGANIZATION AUDITOR (tesis karşılaştırması kapalı); şirket
kullanıcısı filtre uçları; girişçi ve karma rollü girişçi 403; filtre CRUD, tek varsayılan, silinen varsayılan,
başkasının filtresi 404, ad tekrarı (büyük/küçük harf), `adjusted/invalid`; Excel içeriği (POI ile okunup hücreler =
query sonucu). `docs/HOME_ANALYSIS_API.md` + `docs/README.md` + `AGENTS.md` satırı.

## Frontend
- **Route:** `app/[lang]/home/analysis/page.tsx` ve `app/[lang]/home/com/[companyId]/analysis/page.tsx` → yeni
  `views/company/home/analysis/` (`home/layout.tsx` altında `hideNav` kendiliğinden gelir). `config/paths` `analysis`.
  Girişçi rolünde (`useHasDataEntryRole`) `/home`'a yönlendir; `me` gelmeden yükleniyor.
- **KK-9 / KK-39:** ana ekrana yıl seçicinin yanına "Detaylı Analiz" düğmesi (`home-screen.tsx`); analiz sayfasında
  "Genel Bakışa Dön" (bağlama göre `/home` ya da `/home/com/{id}/home`).
- **Filtre çubuğu:** Kayıtlı Filtreler menüsü (uygula, yeniden adlandır, sil, varsayılan yıldızı; `adjusted` uyarısı,
  `invalid` pasif), etkin filtre çipi ("değişti" durumu), "Varsayılan Yap", "Filtreleri Sıfırla" (hedef: varsayılan
  filtre, yoksa sayfa varsayılanı); Analiz Alanı (Tümü + alanlar), Metrik (alana göre), Karşılaştırma (tesis
  karşılaştırması kapalıysa pasif + açıklama), Şirket / Lokasyon (çoklu, tümünü seç = ilk 20 + uyarı), Dönem (MONTH /
  QUARTER'da tek yıl, YEAR'da yıl aralığı), Zaman Kırılımı (desteklenmeyen pasif). Filtre durumu tek reducer; değişiklik
  300 ms sonra sorgu (KK-44). "Filtreyi Kaydet" diyaloğu (ad).
- **Sorgu (F#18):** `query` `createQuery` ile (gövde queryKey'de, önceki veri korunur; eski yanıt yenisini ezmez); ilk
  sorgu filtre listesi geldikten ve varsayılan uygulandıktan sonra atılır.
- **Grafik (KK-45, KK-46):** recharts; tür değiştirici sütun (gruplu) / çizgi / yığılı (katalog `chartTypes`); Toplam
  çizgisi (yüzde metrikte Σpay/Σpayda); `-A` noktası çizgiye bağlanmaz; tooltip dönem başlığı + her seri + toplam;
  kategori etiketleri yerelleştirilmiş (Oca, Q1, "2025 yıllık"). 20 renklik palet (`useChartColors` 8 rengi + tema
  tonlarıyla genişletilir, sabit sıra). Sınır dışı tesis serisi açıklamalı.
- **Tablo (KK-47, KK-48):** satır = seri, sütun = kategoriler + Toplam (+ Pay %; yüzde metrikte ikisi de yok); toplam
  satırı sabit (tüm seçim); arama yalnız satırları süzer, toplam satırı değişmez (altında "toplam tüm seçimi gösterir"
  notu). Boş hücre "—". Notlar (`ANNUAL_ENTRIES_SEPARATE`, `FACILITY_SELECTION_TOTAL`) tablonun altında.
- **Dışa aktarma (KK-51):** "Dışa Aktar" menüsü: Excel (backend ucu, `downloadBlobObject`), PNG (ortak `exportChartPng`
  yardımcısı: SVG klonuna font yazılır; başlık, birim ve çok satırlı lejant canvas'a çizilir; paket eklenmez).
- **Mobil (F#22):** filtreler Drawer'da; tablo yatay kaydırma + sabit ilk sütun; grafik tam genişlik.
- **Durumlar:** yükleniyor iskeleti, hata + yeniden dene, boş durum (`hasData` false), not gösterimi.
- Servisler `core/src/services/home/analysis/` (`homeContextMiddleware`). i18n `homeScreen.analysis.*` TR + EN.

## Korunan dosyalar
Faz 2 + 2b listesi aynen.

## Görevler ve sıra
1. Backend (`backend-developer`): migration + entity, `where` kurucusu ortaklaştırma + veri kaynakları,
   query/export/filtre uçları, hata kodları, testler, doküman.
2. Frontend (`frontend-developer`): sözleşme sabit olduğundan paralel; route, filtre çubuğu, grafik, tablo, dışa
   aktarma, kayıtlı filtreler, mobil, jest (reducer, kova etiketleri, tablo arama/toplam, palet).
3. İnceleme: Fable 5.2 high + `yetki-denetcisi`; tam test turu; tarayıcı denemesi (holding + şirket, karbon aylık
   şirket/tesis, su, GRI yıllık, kayıtlı filtre, Excel/PNG, mobil, girişçi).

## Riskler
- Karbon `where` kurucusunu ortaklaştırmak KPI yoluna dokunur → Faz 2 testleri + eşitlik testi değişmeden geçmeli.
- Holding'de 20 şirket = 20 karbon sorgusu; bütçe 3 sn, holding'de ölçülür.
- Veride `facility_id` boş satır ve standart dışı `month`/`periodMonth` olup olmadığı doğrulanmadı (üretim kopyası
  sorgulanmaz); kurallar ikisini de karşılayacak biçimde yazıldı.
- Tesis kısıtlı kullanıcı şirket karşılaştırmasında şirket toplamını görür (Faz 2a Y3 ile aynı kabul); tesis
  karşılaştırmasında yalnız yetkili tesisler.

## Fable 5.2 high plan incelemesi (2026-12-05)
Hüküm: koşullu onay, KRİTİK yok. #1–#13 plana işlendi; #14–#22 de plana yazıldı (geliştirmede kapatılır).

| # | Önem | Bulgu | Plandaki karşılığı |
|---|---|---|---|
| 1 | ÖNEMLİ | Karbon sınırı şirket başına; tek `IN` sorgusu KPI'dan sapar | Şirket başına sorgu, sınır memo'dan |
| 2 | ÖNEMLİ | KPI `where` kuralları elle kopyalanırsa sapar | `where` kurucusu ortaklaştırılır, eşitlik testi |
| 3 | ÖNEMLİ | Boş `facility_id`, sınır dışı tesis açıklamasız | `FACILITY_SELECTION_TOTAL`, `outOfBoundary` |
| 4 | ÖNEMLİ | Enerji sorgusunda şirket kırılımı yok | Tek ikiz `companyId, facilityId, period, month` |
| 5 | ÖNEMLİ | Filtre uçlarında `companyId` yok (şirket kullanıcısı 403) | Bütün uçlarda `?companyId=`, org bağlamdan |
| 6 | ÖNEMLİ | Eskimiş varsayılan filtre her açılışta 403 | Sunucu ayıklar: `adjusted` / `invalid` |
| 7 | ÖNEMLİ | ORGANIZATION AUDITOR'da tesis listesi boş | Tesis karşılaştırması pasif + açıklama, test |
| 8 | ÖNEMLİ | Karma rollü girişçi `READ_ROLES`'u geçer | Servis `isDataEntryUser()` → 403, test |
| 9 | ÖNEMLİ | `hasAccessFacility` şirket eşlemesi yapmaz | Tesis şirketi DB'den, principal şirketi şartı |
| 10 | ÖNEMLİ | Varsayılan atomikliği, ad tekrarı yarışı | Toplu UPDATE + yeniden deneme, istisna → ERR587 |
| 11 | ÖNEMLİ | Yüzde metrikte Toplam/yığılı anlamsız | `chartTypes`, `showRowTotal`, null `total/share` |
| 12 | ÖNEMLİ | 20 seri × 60 ay okunmaz; 8 renk | MONTH/QUARTER tek yıl; 20 renk; tümünü seç = 20 |
| 13 | ÖNEMLİ | `yyyy-A` sırası/koşulu belirsiz | Sunucu sırası, yalnız veri varsa, çizgiye bağlanmaz |
| 14–22 | KÜÇÜK | Su null ay, null/yuvarlama, dil, migration NOT NULL, `createQuery`, route/`me`, PNG lejant, GRI çağrı sınırı, mobil | İlgili bölümlere işlendi |

---

# Faz 4 — Lokasyon Görünümü (US-7, KK-60…KK-72, IK-5, IK-6)

Yazan: IT Direktörü (Proje Yöneticisi rolüyle) · Tarih: 2026-12-06 · Sürüm: 2 (Fable 5.2 high incelemesi işlendi;
kullanıcı kararları ve onayı 2026-12-06: "Onayla, başla")

Dal: aynı `feature/dashboard` worktree'leri (BE `03b47bb6`, FE `d447ac1af` üstüne). Hedef görünüm `kaynak/image7.png`
(ayarlar Drawer'ı), `kaynak/image8.png` (konumlandırma modu). Admin değişmez. Migration: `V75_2__ana_ekran_lokasyon_gorunumu.sql`.

## Keşif özeti (2026-12-06)
- Dosya deposu: `company_document` (`model/document/Document`: yalnız kullanıcı, tür, yol, ad, uzantı; tesis/organizasyon/
  boyut yok) + `IFileStoreUtil` (Database varsayılan / Local / Amazon); indirme her zaman `byte[]`; HTTP Range, stream ve S3
  imzalı URL yok. `DocumentService.saveDocument` depolama adını kullanıcının dosya adından, içerik türünü uzantıdan üretir
  (yeni uçta kullanılmaz).
- `@FileTypeRestriction` (tika-core) MP4'te yalnız `mp41/mp42` markasını `video/mp4` sayar; `isom`/`iso5`/`avc1` markalı
  yaygın MP4'ler `video/quicktime` döner; ihlal ERR600 üretir, boş dosyayı geçirir → kullanılmaz.
- Multipart eşiği 100 MB (dosya bellekte); `application-local.yml` 5 MB. API tarayıcıdan doğrudan backend'e gider; FE
  nginx gövde sınırı API'yi etkilemez; backend ingress gövde sınırı depoda tanımlı değil.
- `<video src>` token'lı uçla çalışmaz (yalnız bearer başlığı) → blob gerekir. Mevcut `protected-file` objectURL'i hiç
  revoke etmiyor.
- Ana ekran tercihi `ChartItem {id, key, x, y, w, h, config}`; registry bileşenleri yalnız `{period}` alıyor; mobil
  yığında kart menüsü yok. `HomeChartCatalog.client(...)` tekil, holding dışı, tek modüllü.
- Faz 3 kaynakları tesis süzgeci olmadan şirketin tüm tesislerini okur; su kaynağı memo kullanmıyor.
- `@dnd-kit/core` var, `@dnd-kit/modifiers` yok; boyutlandırma dnd-kit'te hazır değil.

## Kapsam ve kararlar
**Yazılı KK esas (mockup farkları):** kart sayısı metrik sayısıyla sınırlı (her metrik en çok bir kart; "adet sınırı yok"
= kullanıcıya ayrıca sınır konmaz), serbest konum (mockup'taki sabit Sol Üst/Sol Alt… yuvaları yok); "Özel Metrik /
Manuel" yok (IK-6). Kapsam dışı: karttan binaya bağlantı çizgileri, "Lokasyon Durumu" rozeti, kart başına özel "Etiket
Adı" (başlık metrik adıdır). Paylaşım anahtarının açıklaması: "Herkes bu görseli ve yerleşimi görür; veriler her
kullanıcının kendi yetkisiyle gösterilir." (IK-5).

**Widget (KK-60):** katalogda `home.locationView`; yeni katalog fabrikası (`location(...)`): CARBON ya da WATER lisansı
yeterli, `serverData=false`, `multiInstance=true`, `holdingSupported=true`, varsayılan 6×10, en küçük 4×8, okuma rolleri.
Seçili tesis tercihte `config.facilityId` (tercih kaydında doğrulanmaz; görünümde çözülür). Başlıkta tesis seçici
(KK-61); ⋮ menüsünde "Lokasyon Görünümü Ayarları" (KK-63), "Konumlandır", "Kaldır". Tesis seçici listesi: holding'de
yetkili tüm şirketlerin tesisleri, **şirket görünümünde yalnız o şirketin tesisleri** (IK-1). Tesis seçilmemişse ya da
erişim yoksa "Tesis seçin" boş durumu. Mobil yığında yalnız görüntüleme (ayarlar/konumlandırma kapalı).

**Kart metrikleri (KK-64, IK-6; tesis × yıl, ürün verisinden):**

| Anahtar | Başlık | Birim | Modül | Not |
|---|---|---|---|---|
| `carbon.totalEmission` | Toplam Emisyon | tCO₂e | CARBON | sınır dışı notu |
| `carbon.scope1Emission` / `scope2Emission` / `scope3Emission` | Kapsam 1 / 2 / 3 | tCO₂e | CARBON | sınır dışı notu |
| `carbon.energyConsumption` | Enerji Tüketimi | MWh | CARBON | — |
| `water.consumption` | Su Tüketimi | m³ | WATER | — |
| `water.footprint` | Su Ayak İzi | m³ | WATER | — |

Alt satır: önceki yıla göre değişim, `HomeKpiService.toDto` kuralıyla (önceki 0/null → `change = null`). Değerler Faz 3
analiz kaynaklarıyla aynı kural (yıllık girişler dahil). `note` kod: `OUT_OF_BOUNDARY` (yalnız 4 emisyon metriği).
Yenilenebilir oranı Faz 2 kararıyla ertelendi. Lisanssız anahtar kayıtta kalsa da sessizce atlanır (IK-7).

**Görünüm modeli (IK-5, KK-71, KK-72):**
- `home_location_view`: (sahip, organizasyon, tesis) başına bir **kişisel** görünüm; organizasyonda tesis başına en fazla
  bir **paylaşılan** görünüm.
- **Öncelik (karar 1):** kendi > paylaşılan > varsayılan. Paylaşılanı izleyen "Düzenle"ye basınca kendi kopyası
  oluşur (medya aynı, kartlar kopya). Kopyası olan ve paylaşılan görünüm de bulunan kullanıcıya "Kurum görünümüne dön"
  (kendi görünümünü siler); yanıtta `sharedAvailable`.
- **Paylaşma (karar 2):** `canShare` = `ROLE_ADMIN_ORGANIZATION` ya da tesisin şirketinde `ROLE_ADMIN`. `canShare`
  olan herkes paylaşılanı kaldırabilir ya da kendi görünümüyle değiştirebilir (değiştirirken uyarı: "mevcut kurum
  görünümünün yerini alır"). Paylaşılan görünüm sahibin sonraki durumundan bağımsız sunulur (sahip pasifleşse de
  kalır; `owner_user_id` düz kolon, ad null-güvenli).
- İzleyici tesise erişemiyorsa görünüm gösterilmez; kart değerleri izleyicinin yetkisiyle hesaplanır.
- Son yazan kazanır (Faz 1 tercihi gibi; sürüm kilidi yok).

**Medya (KK-62):**
- Kabul: JPG, PNG, MP4; en fazla **25 MB (karar 4)**; boş dosya reddedilir. Tür serviste içerikten algılanır: `image/jpeg`,
  `image/png`, `video/mp4`, ya da `video/quicktime` ve ftyp markası izinli MP4 markalarından (`isom`, `iso2`, `iso5`,
  `iso6`, `mp41`, `mp42`, `avc1`, `dash`, `M4V `) — `qt  ` (MOV) reddedilir. SVG/HTML vb. reddedilir. İhlal ERR590;
  `MaxUploadSizeExceededException` da ERR590'a eşlenir.
- Kayıt: ayrı tablo `home_location_media` (organizasyon, tesis, yükleyen, `document_id`, tür IMAGE/VIDEO, `content_type`,
  boyut, gösterim adı ≤ 120 karakter). Depolama adı sunucuda üretilir (UUID), özgün ad yalnız gösterim için kırpılır;
  `company_document` + `IFileStoreUtil` üzerinden saklanır (`DocumentType.LOCATION_MEDIA`).
- Temizlik: yeni yüklemede aynı kullanıcı + tesisin hiçbir görünümün başvurmadığı eski medyası silinir; görünüm
  kaydı/silinmesinde artık başvurulmayan medya silinir (kopya görünümler başvuru sayımına dahil).
- Sunum: `GET …/media/{id}` → `byte[]`, `Content-Type` algılanan tür, `X-Content-Type-Options: nosniff`,
  `ETag` (medya id) + `Cache-Control: private, no-cache` (her kullanımda yetki denetlenir, değişmemişse 304). Erişim: medya,
  izleyicinin görebildiği bir görünümde (kendi ya da paylaşılan) ve tesise erişimi var.
- FE: medya `Blob` olarak react-query önbelleğinde (anahtar medya id); objectURL bileşenin effect'inde üretilir ve temizlenir;
  blob türü tam `video/mp4`; `<video muted loop autoplay playsInline>`, `onError` ve otomatik oynatma engelinde yedek durum,
  `prefers-reduced-motion`'da durdurulmuş başlar, duraklat düğmesi. Range kurulmaz.

**Sahne ve konumlandırma (KK-65…KK-69):**
- **Sabit oranlı sahne:** medyanın doğal en-boy oranı (medya yoksa 16:9) widget gövdesinde ortalanır (kenar boşluklu,
  `contain`); kartlar sahneye göre 0–1 normalize (KK-68) — sahne her çözünürlükte aynı oranda olduğundan kartlar görsele
  göre kaymaz. Kart yazısı sahne genişliğiyle ölçeklenir.
- Kart = `{key, visible, x, y, size}`; **boyut (karar 3):** Drawer'da S/M/L ön ayarı (sahne oranına göre sabit
  normalize w/h; mockup'ta boyut tutamacı yok). Konumlandırma modunda sürükle (`@dnd-kit/core` + özel sınır/yapışma
  modifier'ı); bırakınca sahneye kırpılır, çakışırsa son geçerli konuma döner (KK-67); diğer kartların kenar/orta hizasına
  6 px içinde yapışma ve hizalama çizgileri yalnız bu modda (KK-66); klavye: ok tuşları %1 taşır. "Konumu Kaydet" / "İptal"
  (KK-69).
- Görünür yapılan ya da eklenen kart ilk boş yere (`firstFreeSlot`) yerleşir; yer yoksa kaydedilemez ve uyarı verir.
  Varsayılan kartlar (lisansa göre Toplam Emisyon, Enerji Tüketimi, Su Tüketimi) sabit koordinatlarla (sol üst, sol alt,
  sağ üst; M boyut).

**Veri Girişçisi (KK-73):** uçlar `HOME_ACCESS` + `AnalysisAccess.resolve` girişçi reddi; widget girişçide yok.

## Backend
Paket `service/home/location/`, controller `controller/home/HomeLocationViewController` (`/v1/home/location-view`), DTO
`dto/home/location/`. Yetki: tüm uçlarda `HOME_ACCESS` + `?companyId=`; servis içinde `AnalysisAccess` (girişçi reddi,
tesisin şirketi DB'den + principal şirketi + tesis kapsamı); şirket bağlamında tesis o şirkete ait olmalı.

**Uçlar** (tesis listesi için mevcut `GET /home/analysis/facilities` kullanılır)
- `GET /home/location-view?companyId=&facilityId=` → `{id|null, facilityId, source: OWN|SHARED|DEFAULT, ownerName|null,
  shared, sharedAvailable, canEdit, canShare, media: {id, type: IMAGE|VIDEO, contentType, fileName, size}|null,
  cards: [{key, visible, x, y, size: S|M|L}]}`.
- `PUT /home/location-view?companyId=&facilityId=` gövde `{mediaId|null, cards[], shared}` → kendi görünümünü yazar (yoksa
  oluşturur). Doğrulama: anahtarlar katalogda ve tekil; 0 ≤ x,y; x+w ≤ 1; y+h ≤ 1 (boyut tablosundan); görünür kartlar
  çakışmaz (tolerans 0,001); `shared=true` yalnız `canShare` (değilse 403); `mediaId` aynı organizasyon + tesisin medyası;
  paylaşım değişiminde eski paylaşım önce kapatılıp flush edilir, tekil ihlal ERR593'e çevrilir.
- `DELETE /home/location-view?companyId=&facilityId=` → kendi görünümünü siler (soft-delete; medya temizliği).
- `DELETE /home/location-view/shared?companyId=&facilityId=` → paylaşımı kaldırır (`canShare`).
- `POST /home/location-view/media?companyId=&facilityId=` multipart `file` → `{id, type, contentType, fileName, size}`.
- `GET /home/location-view/media/{mediaId}?companyId=` → içerik (ETag/304, nosniff).
- `GET /home/location-view/cards?companyId=&facilityId=&year=` → `{metrics: [{key, title, unit, module}], values: [{key,
  value, previousValue, change, changeType, note}]}`.

**Veri:** kart değerleri Faz 3 `AnalysisMetricSource`'larından FACILITY + YEAR (yıl ve önceki yıl); kaynaklara isteğe
bağlı **tesis süzgeci** eklenir (karbonda sınır ∩ seçili tesis; enerji ve suda `facilityId IN`), su satırları memo'ya
alınır. Analiz sonuçları değişmez (süzgeç yalnız lokasyon çağrısında).

**Tablolar (`V75_2`):**
- `home_location_media`: `id`, `organization_id NOT NULL`, `facility_id NOT NULL`, `uploaded_by NOT NULL`, `document_id NOT
  NULL`, `media_type`, `content_type`, `size_bytes`, `file_name`, audit + `is_deleted BOOLEAN NOT NULL DEFAULT FALSE`.
- `home_location_view`: `id`, `organization_id NOT NULL`, `facility_id NOT NULL`, `owner_user_id NOT NULL`, `shared BOOLEAN
  NOT NULL DEFAULT FALSE`, `media_id` (FK `home_location_media`, null), `content JSONB NOT NULL`, `content_version INT NOT
  NULL`, audit + `is_deleted BOOLEAN NOT NULL DEFAULT FALSE`. Index: tekil `(owner_user_id, organization_id, facility_id)
  WHERE is_deleted = FALSE`; tekil `(organization_id, facility_id) WHERE shared AND is_deleted = FALSE`; `(media_id)`.
  Entity'lerde `@SQLRestriction`.

**Hata kodları (yeni):** ERR590 medya türü/boyutu/boş, ERR591 görünüm doğrulaması (kart/konum/çakışma/yer yok), ERR593
paylaşım çakışması, ERR594 medya ya da görünüm bulunamadı (404; controller içi handler, Faz 3 deseni). Paylaşma yetkisi
yok → 403 `ACCESS_DENIED`. (ERR592 kullanılmaz.)

**Testler (`HomeLocationViewControllerIntegrationTest` + birim):** yetkili/yetkisiz tesis (IDOR, başka organizasyon,
şirket bağlamında başka şirketin tesisi, tesis kısıtlı kullanıcı, denetçi), girişçi 403; OWN > SHARED > DEFAULT;
paylaşılanı düzenleyince kopya; "kurum görünümüne dön"; tek paylaşılan ve değiştirme; paylaşma yetkisi; paylaşımı
kaldırma; kart doğrulaması (sınır, çakışma, tekil/bilinmeyen anahtar, lisanssız anahtar atlanır); medya: `isom` markalı
MP4 kabul, `.mp4` adlı MOV ve SVG/HTML reddi, boş dosya, 25 MB üstü, depolama adı sunucuda, nosniff, ETag/304, başka
tesisin/organizasyonun medyası, paylaşılan görünüm medyasının izleyiciye verilmesi, başvurulmayan medya temizliği;
kart değerleri = analiz YEAR değerleri, değişim kuralı. `docs/HOME_LOCATION_VIEW_API.md` + `docs/README.md` + `AGENTS.md`.

## Frontend
- **Grafik kartı sözleşmesi:** `charts/index.tsx` + `home-chart-card.tsx`'e başlık yuvası (tesis seçici), ek menü öğeleri ve
  `config` yazımı (tercih düzenleyici üzerinden); registry bileşenine `item` ve `onConfigChange` geçer. Diğer grafikler
  etkilenmez.
- **Widget:** `home-screen/charts/location-view/`: sahne (sabit oran, `contain`), medya (Blob önbelleği, effect'te objectURL
  + revoke, video yedek durumları), kartlar (değer, birim, değişim, sınır dışı notu; yıl `usePeriodStore`, KK-70),
  boş durumlar ("Tesis seçin", "Görsel ekle"), paylaşılan etiketi ("X tarafından paylaşıldı"), "Kurum görünümüne dön".
- **Ayarlar Drawer'ı (image7):** tesis, medya yükleme (react-dropzone `accept` jpg/png/mp4, `maxSize` 25 MB, ilerleme, ERR590
  mesajı), paylaşım anahtarı (yalnız `canShare`; değiştirme uyarısı), veri kartları listesi (görünürlük, ekle/çıkar, boyut
  S/M/L), İptal / Kaydet.
- **Konumlandırma modu (image8):** başlıkta İptal / Konumu Kaydet, ipucu şeridi, kart tutamaçları, hizalama çizgileri; saf
  geometri (`clampRect`, `overlaps`, `snap`, `firstFreeSlot`, boyut tablosu) jest ile.
- Servisler `core/src/services/home/location-view/`; i18n `homeScreen.locationView.*` TR + EN.

## Korunan dosyalar
Faz 2 + 2b listesi aynen.

## Görevler ve sıra
1. Backend: migration + entity'ler, medya algılama/saklama/sunum, görünüm/paylaşım/kart uçları, kaynaklara tesis süzgeci,
   hata kodları, testler, doküman.
2. Frontend: grafik kartı sözleşmesi, widget, medya, kartlar, Drawer, konumlandırma, jest. Sözleşme sabit; paralel.
3. İnceleme: Fable 5.2 high + `yetki-denetcisi`; tam test turu; tarayıcı (görsel + video yükleme, kart konumlandırma,
   paylaşım iki kullanıcıyla, farklı widget boyutu, mobil, holding, şirket görünümü).

## Dağıtım kontrolü
- Backend önündeki proxy/ingress gövde sınırı (on-prem dahil) ≥ 30 MB olmalı; depoda tanımlı değil, ortam bazında
  doğrulanır. `application-local.yml` 5 MB'tır (yerel `local` profilde video yüklemesi düşer; dev profili 100 MB).
- P6Spy `result` kategorisi açık: geliştirmede 25 MB `bytea`'nın günlüğe yazılıp yazılmadığı denetlenir; yazıyorsa
  `excludebinary=true`.

## Riskler
- 25 MB medyanın Database deposunda `bytea` olarak tutulması ve indirmede belleğe alınması; ETag/304 ve FE Blob önbelleği
  tekrar indirmeyi azaltır, ilk yüklemeler eşzamanlı olursa heap baskısı.
- Kaynaklara tesis süzgeci eklemek Faz 3 analiz yoluna dokunur → analiz testleri değişmeden geçmeli.

## Kullanıcı kararları (2026-12-06; dördünde de öneri seçildi)
1. Görünüm önceliği: kendi > paylaşılan (+ "Kurum görünümüne dön") — seçildi.
2. Paylaşma yetkisi: organizasyon yöneticisi + tesisin şirketinin yöneticisi; bu kişiler paylaşılanı kaldırabilir ya da
   değiştirebilir — seçildi.
3. Kart boyutu: S/M/L ön ayarı — seçildi.
4. Medya: 25 MB'a kadar görsel ve video veritabanı deposunda — seçildi.

## Fable 5.2 high plan incelemesi (2026-12-06)
Hüküm: taslak geliştirmeye verilmemeli; #1, #2 çözülüp #3–#11 işlendikten ve kararlar alındıktan sonra onaylanabilir.
Hepsi sürüm 2'ye işlendi.

| # | Önem | Bulgu | Plandaki karşılığı |
|---|---|---|---|
| 1 | KRİTİK | Tika yaygın MP4'leri `video/quicktime` sayar; anotasyon ERR600, boş dosyayı geçirir | Serviste algılama + ftyp marka listesi, boş/25 MB → ERR590 |
| 2 | KRİTİK | `company_document`'ta tesis/organizasyon/boyut yok; sahipsiz yüklemeler | `home_location_media` tablosu + temizlik kuralları |
| 3 | ÖNEMLİ | `saveDocument` kullanıcı dosya adıyla depolama, uzantıdan içerik türü | Sunucu UUID adı, algılanan tür, nosniff |
| 4 | ÖNEMLİ | Bellek ve `max-age` yetki iptalinden sonra önbellek | ETag + `private, no-cache`, MaxUploadSize → ERR590 |
| 5 | ÖNEMLİ | Önbellekteki objectURL'i revoke çelişkisi | Blob önbellekte, objectURL effect'te; video yedekleri |
| 6 | ÖNEMLİ | FE nginx değişikliği etkisiz | Çıkarıldı; backend proxy gövde sınırı dağıtım kontrolü |
| 7 | ÖNEMLİ | `cover` + kapsayıcıya göre normalize kartları kaydırır | Sabit oranlı sahne (`contain`) |
| 8 | ÖNEMLİ | Paylaşım yaşam döngüsü eksik | Kaldırma/değiştirme, sahipten bağımsız, "Kurum görünümüne dön", flush + ERR593 |
| 9 | ÖNEMLİ | Kaynaklar tesis süzgeçsiz şirket geneli okur | İsteğe bağlı tesis süzgeci + su memo |
| 10 | ÖNEMLİ | Registry/kart sözleşmesi config ve menü desteklemiyor | Grafik kartı sözleşmesi + yeni katalog fabrikası; mobilde salt görüntüleme |
| 11 | ÖNEMLİ | 404/409 handler; `@Version` yok | Sürüm kilidi kaldırıldı; 404 handler; paylaşma yetkisi 403 |
| 12–18 | KÜÇÜK | Tesis ucu tekrarı, `config.facilityId` boş durumu, kart sınırları, migration NOT NULL, dnd-kit boyutlandırma, P6Spy binary, mockup farkları | İlgili bölümlere işlendi |
