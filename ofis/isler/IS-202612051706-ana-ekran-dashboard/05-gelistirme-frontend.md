# 05 — Geliştirme Raporu (frontend + admin): IS-202612051706 Ana ekran — Faz 1

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend/.claude/worktrees/feature-dashboard`, `sustable-admin/.claude/worktrees/feature-dashboard`
- **Dal:** `feature/dashboard` (iki depoda da). Commit yok, değişiklikler çalışma ağacında.
- **Görevler:** G-2 (frontend), G-3 (admin)

## Yapılanlar (frontend, G-2)

### 1. TSRS ayrıştırması (`platform/esg` içinde)
- Yeni route grubu `src/app/[lang]/(tsrs)/` + kendi `layout.tsx` ve `loading.tsx`. `(dashboard)/tsrs/**` ve
  `(dashboard)/ai/tsrs/**` sayfaları içerikleri değişmeden buraya taşındı. **URL'ler aynı** (route grubu URL'e girmez):
  `/esg/[com/{id}/]tsrs/...`, `/esg/[com/{id}/]ai/tsrs/...`.
- TSRS layout: `ModuleProvider { name: "esg", product: "tsrs-navigator", accessModule: "TSRS", title: "TSRS" }`,
  `DashboardLayout navConfig={tsrsNavConfig} module="TSRS"` (lisans yoksa `Unauthorized`), `AccessLevelRoles ROLE_AUDITOR`,
  `ReadableThemeProvider` (ESG ile aynı).
- ESG layout (`(dashboard)/layout.tsx`): `product: "gri-navigator"`, `accessModule: "GRI"` eklendi; `module="GRI"` korundu.
  Artık TSRS route'larını kapsamadığı için GRI lisansı TSRS ekranlarını açmaz.
- Menü: TSRS grubu `src/config/navigation.tsx`'ten çıkarıldı, `src/config/tsrs-navigation.tsx` (`tsrsNavConfig`) oldu.
  ESG menüsünde TSRS öğesi kalmadı.
- **TSRS ana sayfası:** ayrı bir ana sayfa yok; mevcut giriş ekranı `/tsrs/home` (TSRS soruları) ana sayfa kabul edildi
  (sözleşmedeki `mainPageSlug:"/tsrs/home"` ile aynı). TSRS menüsünün ilk öğesi bu sayfa; ayrı "Genel > Ana Sayfa"
  grubu konmadı (aynı yola iki öğe olurdu).
- Breadcrumb kökü TSRS ekranlarında `esgPaths.tsrs.root`: `views/tsrs/{target,settings,risk-and-opportunity/{index,scenario},tanimlamalar/definition-list-page}`,
  `views/tsrs-{custom-question-category,table/home,chart/home,template,share-holder}/config.ts`. Ortak tablo kabuğu
  `components/table-designer/table-page-shell.tsx` kökü artık `config.homePath`'ten okur (`TableDesignerConfig.homePath`;
  ESG `/home`, TSRS `/tsrs/home`).

### 2. Modül tipleri
- `platform/core/types/auth.d.ts`: `IModule`'e `"TSRS"`.
- `platform/core/src/assets/data/modules.ts`: TSRS girdisi (`module:"esg"`, `mainPageSlug:"/tsrs/home"`, `accessModule:"TSRS"`,
  ESG logosu, roller ESG ile aynı). Mevcut girdiler aynen.
- `ModuleProvider`/`ModuleContext`: isteğe bağlı `product` ve `accessModule`. `persist` iken `product` varsa `moduleProduct`
  çerezine yazılır, yoksa çerez silinir.

### 3. İniş yolu ve sabit `/home` yolları
- `platform/foundation/src/app/[lang]/page.tsx`: `modules[0].value` yerine `findLandingProduct(modules[0].key)` →
  `/${product.module}/com/${companyId}${product.href}` (TSRS → `/esg/com/{id}/tsrs/home`). Modül listesi boşsa eskiden
  çöküyordu, artık `carbon` `/home`'a düşer.
- `company-dialog/index.tsx`: şirket değişince aynı ürünün ana sayfası (`productHomePath(currentModule.name, currentModule.product)`);
  `account` dalında `moduleProduct` çerezi; `organization` dalında `findLandingProduct(me.modules[0].key)`.
- `header.tsx`: hesap/ayarlar "geri" bağlantısı `productHomePath(moduleName, moduleProduct)`.
- `apps-popover`: `href` = girdinin `mainPageSlug`'ı, liste anahtarı `module:mainPageSlug` (ESG ve TSRS aynı logoyu
  paylaştığından avatar anahtarı çakışırdı), aktif öğe `accessModule` ile.

### 4. Ürün kataloğu
- `platform/core/src/config/product-catalog.ts`: `ProductItem { key, series, titleKey, descriptionKey, logo, href, module,
  accessModule, roles? }`, seri listesi `PRODUCT_SERIES` (`{ key, titleKey, order }`, `series: string`; yeni seri yalnız
  listeye eklenir), `PRODUCTS`, `findProduct`, `findLandingProduct`, `productHomePath`, `groupProductsBySeries`. Logo
  `modules.ts`'teki aynı lisanslı ürün girdisinden. Hook ve `"use client"` yok (sunucu bileşeni de okuyor).
- Eşleme (`01-analiz.md` tablosu): carbon-engine (CARBON, `/carbon/home`), water-engine (WATER), pcaf-engine (PCAF, `bank`),
  gri-navigator (GRI, `/esg/home`), tsrs-navigator (TSRS, `/esg/tsrs/home`), ir-navigator (GRI, `/esg/ai/efr`),
  environmental-manager (EMS), cdp-radar (CARBON, `/carbon/cdp-report`). Energy Manager katalogda yok (lisans modülü yok).
  Katalog sırası önemli: lisansın ilk ürünü iniş ürünüdür (CARBON → carbon-engine, GRI → gri-navigator).
- i18n: `platform/core/src/locales/{tr,en}/product-catalog.ts` → `productCatalog.series.*`, `productCatalog.products.<ad>.{title,description}`.
- `platform/core/src/hooks/use-accessible-products.ts` (`useAccessibleProducts`): lisans (`me.modules` → CASL `module`) +
  ürün rolleri + erişim seviyesi (COMPANY/ORGANIZATION); `ROLE_DATA_ENTRY` rolünde her seviyede boş liste. `@core/hooks`
  barrel'ına bilerek eklenmedi (hooks → auth → access-level-provider → hooks döngüsü); yoluyla import edilir.
- `platform/core/src/auth/authz/use-has-data-entry-role.ts` (`useHasDataEntryRole`, `@core/auth`'tan da açık): `me.roleTypes`
  içinde `ROLE_DATA_ENTRY` varsa true. `useIsDataEntry` değişmedi.

### 5. Home servisleri (`platform/core/src/services/home/`)
- `types/index.ts`: `HomeCatalogDto`, `HomeMetricDefinitionDto`, `HomeChartDefinitionDto`, `HomePreferenceDto`,
  `HomeChartItemDto`, `HomeKpiValueDto` + istek tipleri (sözleşmeyle birebir).
- `query/index.ts`: `useHomeCatalog`, `useHomePreference`, `useHomeKpis` (`keys` virgülle birleşir; boşsa istek atılmaz).
- `mutation/index.ts`: `useSaveHomePreference` (`PUT /home/preference`, `persisted` gönderilmez, yanıt aynı bağlamın
  tercih önbelleğine `setQueryData` ile yazılır).
- `services/middlewares/home-context.ts`: `homeContextMiddleware` — seviye COMPANY → `companyId` eklenir (yoksa sorgu kapalı);
  ORGANIZATION → `companyId` yok, sorgu açık; seviye bilinmiyorsa kapalı. `organizationId` yalnız queryKey bağlamı için
  değişkenlere girer, isteğe gitmez. `homeContextMutationMiddleware` aynı kuralı PUT'a uygular, bağlam çözülmemişse
  isteği reddeder (yanlış bağlama yazmamak için).

### 6. `TileLayoutProvider` kontrollü kip (`libs/mindash/src/components/tile-layout/context/tile-layout-provider.tsx`)
- Props artık birleşim tipi: `storageKey` (+ `migrations`) **ya da** `layouts` + `onLayoutsChange`. Sağlayıcı iki iç
  bileşene ayrıldı; kontrollü kipte `useLocalStorage` hiç çağrılmaz. Storage kipinin mantığı satır satır aynı.
- Kontrollü kipte `onLayoutsChange` yalnız öğe kümesi ya da `x/y/w/h` gerçekten değişince çağrılır (RGL'nin ilk yüklemede
  aynı yerleşimi bildirmesi yutulur; PUT fırtınası önlemi). `migrations` bu kipte yok (sürüm çağıranın işi).
- `withTileLayoutProvider` iki kipi de kabul eder (dağıtıcı `Omit`). 25 mevcut kullanım değişmedi.

### 7. Belgeler
- `AGENTS.md:14`: water bir uygulama (basePath `/water`, port 4208) olarak düzeltildi.
- `platform/esg/CLAUDE.md` (iki route grubu, `tsrs-navigation.tsx`) ve `platform/core/CLAUDE.md` (katalog, hook'lar,
  home servisleri) güncellendi.

## Yapılanlar (admin, G-3)
- `src/services/organization/mutation/general/create-organization.ts`: `IModules` += `"WATER" | "TSRS"`.
- `src/views/home/create-organization-dialog.tsx` ve `src/views/organization/edit-dialog/index.tsx`: modül seçeneklerine
  "Water" (`WATER`) ve "TSRS" (`TSRS`).

## KK eşlemesi
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-15 | TSRS route'ları TSRS, ESG route'ları GRI lisansı ister (`DashboardLayout module=`); ürün listesi lisans + rolle süzülür; home sorguları kullanıcının bağlamıyla | `esg/src/app/[lang]/(tsrs)/layout.tsx`, `(dashboard)/layout.tsx`, `core/src/hooks/use-accessible-products.ts`, `core/src/services/home/*` |
| KK-55 | `useAccessibleProducts()` yalnız seçili bağlamda yetkili ürünleri döner (sayı = dizi uzunluğu) | `core/src/hooks/use-accessible-products.ts`, `core/src/config/product-catalog.ts` |
| KK-58 | Seriler ayrı config listesi (`series: string`); yeni ürün/seri yalnız katalog ve liste girdisiyle | `core/src/config/product-catalog.ts` |
| KK-73 | Girişçi menüsü, layout dalı, redirect guard ve foundation girişçi dalı değişmedi; ürün listesi girişçiye boş | aşağıdaki "Veri Girişçisi etkisi" |

## Doğrulama
- Taban (değişiklikten önce) ve sonra: `npx tsc --noEmit -p platform/{core,esg,foundation,carbon,water,ems,bank}/tsconfig.json`
  → **core 0, water 0; esg/foundation/carbon/ems/bank 1'er hata**; hepsi önceden var olan `specs/index.spec.tsx`
  "Cannot find module '../src/app/page'" hatası. Yeni hata yok.
- `npx prettier --check` (61 değişen/yeni .ts/.tsx) → "All matched files use Prettier code style!" (yeni locale dosyaları,
  mutation ve `definition-list-page.tsx` `--write` ile düzeltildikten sonra).
- `npx eslint --quiet` (aynı dosyalar) → çıkış 0, hata yok.
- `npx jest -c platform/esg/jest.config.ts specs/table-grid-entry-page.spec.tsx specs/table-grid-designer-page.spec.tsx`
  → 2 suite, 35 test geçti (`TableDesignerConfig.homePath` değişikliği).
- Geçici doğrulama testi (çalıştırılıp silindi): katalog iniş/`productHomePath`/logo/seri gruplama/anahtar deseni; kontrollü
  kipte aynı yerleşimde `onLayoutsChange` çağrılmıyor, değişimde ve silmede çağrılıyor, `localStorage.setItem` hiç
  çağrılmıyor; storage kipi hâlâ yazıyor → 3/3 geçti.
- Admin: `npx tsc --noEmit -p tsconfig.json` → 1 hata, önceden var olan `src/app/[lang]/layout.tsx(39,64) Cannot find name
  'LayoutProps'` (Next 16'nın üretilen tipi; `.next` yok). Değişen dosyalarda hata yok. **Lint çalıştırılamadı:**
  `package.json` `lint` = `next lint` (Next 16'da yok); `npx eslint` `.eslintrc.js`'in `require("../../.eslintrc")` satırında
  düşüyor (ana çalışma kopyasında da aynı, depo dışına bağlı yapılandırma).
- Tarayıcıda deneme yapılmadı (backend uçları paralel yazılıyor); QA turunda TSRS-only, GRI-only, girişçi (şirket ve
  organizasyon) kontrolü gerekli.
- Geçici `node_modules` symlink'leri ve tsc'nin ürettiği `tsconfig.tsbuildinfo` dosyaları iki worktree'den de silindi.

## Veri Girişçisi etkisi
- `core/src/config/data-entry-navigation.tsx`, `core/src/layouts/dashboard/layout.tsx`, `core/src/auth/guard/data-entry-redirect.tsx`,
  `foundation/src/views/company/home/*` (girişçi dalı) ve `useIsDataEntry` **dokunulmadı**.
- `modules.ts`'e eklenen TSRS girdisi: `data-entry-shortcuts.tsx` `modules.find(m => m.module === group.module)` ile
  carbon/water/ems arar; TSRS girdisi `esg` modülünde ve ESG girdisinden sonra → etkisiz. Rolleri ADMIN/AUDITOR/USER olduğu
  için girişçinin ana ekran yan menüsünde (`home-dashboard-layout`) ve AppsPopover'da görünmez (AppsPopover girişçiye zaten
  gösterilmiyor; koşul değişmedi).
- `header.tsx` yalnız "geri" bağlantısının `href`'i değişti; `!isDataEntry` koşulu aynı.
- Foundation iniş yolu: COMPANY kullanıcısı yine `/home`'a gider; ORGANIZATION kullanıcısı için CARBON/GRI/PCAF/EMS/WATER
  lisanslarında hedef öncekiyle aynı (`modules[0].value` ile katalog `module`'ü eşit), yalnız ilk lisans TSRS ise
  `/tsrs/home`. Girişçi sonrasında yine aynı layout dalına düşer.
- `useAccessibleProducts` girişçiye (her seviyede) boş liste döner; Faz 1'de bu hook'u kullanan ekran yok.

## Sözleşmeden sapma
1. **`ModuleProvider.product` değeri:** sözleşmede `product: "tsrs"`; katalog anahtarı (`"tsrs-navigator"`, `"gri-navigator"`)
   kullanıldı. Gerekçe: tek anahtar uzayı — `findProduct(product)` doğrudan çalışır, `moduleProduct` çerezi ve Hızlı Erişim
   tercihindeki anahtarlarla aynı. Proje Yöneticisi onayı gerekir.
2. **Energy Manager** katalog dizisinde yok (hedef route'u yok); "listelenmez" davranışı aynı. Lisans modülü gelince katalog
   girdisi + çeviri eklenir.
3. Sözleşmede olmayan ekler: `ModuleProvider.accessModule`, `moduleProduct` çerezi, `TableDesignerConfig.homePath`,
   `homeContextMutationMiddleware`, `findLandingProduct`/`productHomePath`/`groupProductsBySeries` yardımcıları.

## Açık noktalar
- **GRI ↔ TSRS geçişi tam sayfa yüklemesi:** iki route grubunun layout'u da `<html>` üreten kök layout (mevcut
  `sholder` deseni gibi). İşlev bozulmaz, yalnız geçiş yumuşak değil.
- **İniş ürünü `me.modules` sırasına bağlı** (sözleşme gereği `modules[0].key`). V75 sonrası GRI+TSRS'li bir organizasyonda
  backend TSRS'yi önce döndürürse holding→şirket girişi `/tsrs/home`'a iner; backend sırası (id) GRI'yi önce veriyorsa
  davranış eskisiyle aynı. Backend'in sırayı sabitlemesi önerilir.
- `ai/tsrs` (AI TSRS raporu) TSRS grubuna alındı; `esg-prioritization-analysis` gibi GRI ekranlarına TSRS'den bağlantı
  olursa yalnız TSRS lisanslı organizasyonda `Unauthorized` görülür (koddan TSRS → GRI bağlantısı bulunmadı).
- AppsPopover Faz 1'de hâlâ `modules.ts`'ten besleniyor (TSRS girdisi eklendi); katalog/seri görünümüne geçiş Faz 2
  App Launcher işidir.
- Kontrollü kipte RGL ilk yerleşimi sıkıştırırsa (kayıtlı `y` değerleri boşluklu) bir kez `onLayoutsChange` gelir; Faz 2'deki
  debounce bunu karşılar.
- Dağıtım sırası (sözleşme riskleriyle aynı): admin paneli V75 ile aynı anda ya da önce; frontend backend migration'ından
  önce dağıtılırsa GRI'li organizasyonlar TSRS'yi menüde göremez (`TSRS` lisansı henüz yok).

---

# Faz 2a — Ana ekran (G-5)

Yazan: frontend-developer · Worktree: `sustable-frontend/.claude/worktrees/feature-dashboard` (dal `feature/dashboard`).
Commit yok; değişiklikler çalışma ağacında (Faz 1 commit'i `1662b1de9` üstünde). Admin paneline dokunulmadı.

## Yapılanlar (KK bazında)

### Rol dallanması ve girişçi koruması (KK-73, IK-8)
- `foundation/.../views/company/home/index.tsx` üç dal: `useIsDataEntry()` → bugünkü `GreetingBanner` + `DataEntryDashboard` +
  `DataEntryShortcuts`; `useHasDataEntryRole()` (girişçi değil) → bugünkü `GreetingBanner` + `SustainabilityPerformance`; diğerleri →
  yeni `HomeScreen`. `me` gelmeden yeni ekran açılmaz (yükleniyor), böylece girişçiye `/home/*` isteği gitmez.
- `core/layouts/dashboard/layout.tsx`: isteğe bağlı `hideNav` (nav genişliği 0; `NavVertical/NavMini/NavHorizontal` çizilmez,
  `Header hideNav` mobil menü düğmesini çizmez, `Main hideNav` yatay temada da dikey boşlukları kullanır). 56-62. satırlar (girişçi menü
  dallanması) metin olarak aynı. `hideNav` yalnız `home-dashboard-layout.tsx`'ten, `me` yüklü ve girişçi rolü yokken verilir.
- İniş yolu `foundation/src/app/[lang]/page.tsx`: ORGANIZATION + `roleTypes` dolu ve `ROLE_DATA_ENTRY` yok → her zaman `/home`
  (çerez yok sayılır). Girişçi rolünde ya da `roleTypes` yoksa bugünkü dallar.

### Holding ↔ şirket geçişi (KK-3)
- `company-dialog/index.tsx` ana ekran dalı (`name==="organization"` ve `basePath==="/home"`): id 0 → `${origin}/home` (eski `/home/home`
  hatası giderildi), şirket → `${origin}/home/com/{id}/home` (mutlak yol). Girişçi rolündeki kullanıcının şirket seçimi ana ekranda da
  bugünkü gibi iniş ürününe gider. Ürün ekranları ve `/organization/**` dalları değişmedi.
- Holding bağlamında ürün tıklaması (launcher ve Hızlı Erişim): `core/.../app-launcher/product-link.tsx` (`ProductLink`, `useOpenProduct`)
  şirket seçim dialog'unu (`product-company-dialog.tsx`, `me.companies`, arama) açar, seçilen şirketin `/{module}/com/{id}{href}`'ine
  gider; tek şirkette doğrudan gider. Şirket bağlamında `CustomLink` ile doğrudan bağlantı.

### Tercih düzenleyici (KK-12, 14, 24, 25, 32, 37)
- `core/src/services/home/use-home-preference-editor.ts` (`useHomePreferenceEditor`): sunucu verisi + çalışma kopyası (kirliyken kaynak),
  `schedule` (800 ms debounce, ateşlerken en güncel kopya), `saveNow` (bekleyen debounce iptal + tek PUT), `flush` (Drawer açılışı,
  `pagehide`, unmount), `cancel`; PUT'lar sıralı (yoldayken gelenlerden yalnız sonuncusu gider); başarıda `setQueryData` (bağlam anahtarı
  yeni `useHomeContext()` ile, `useHomePreference.getKey(variables)`), hata → `onSaveError` (ana ekran snackbar'ı), çalışma kopyası korunur.
- Faz 1 `useSaveHomePreference`'ın `invalidate` eden `onSuccess`'i kaldırıldı (tek tüketici düzenleyici).
- `home-context.ts`: `useHomeContext()` eklendi; iki middleware bunu kullanır (davranış aynı).

### Servis ve tipler
- `types`: `HomeChartDefinitionDto.modules`, `HomeChartKind`, `HomeChartSeriesDto`, `HomeChartDataItemDto`, `HomeChartDataDto`,
  `HomeChartsRequest`; `quickAccess.products: string[] | null`. `query`: `useHomeCharts` (`GET /home/charts`, `keys` virgüllü, boşsa istek yok).

### Ana ekran (`foundation/.../views/company/home/home-screen/`) (KK-4…8, 10, 13, 15, 16)
- `home-screen.tsx`: tarih (Intl, kullanıcı dili), "Merhaba, {ad}", alt başlık; sağda Panoyu Düzenle ikonu + `YearInput`
  (`usePeriodStore`); holding'de `me.companies` boşsa bilgi mesajı; katalog/tercih hatasında sayfa hata kartı (Tekrar dene); iskelet yükleme.
- `use-home-board.ts`: katalog + düzenleyici + `useAccessibleProducts`'tan etkin görünüm; `products=null` → ilk 6 erişilebilir ürün,
  erişilemeyen ürün ve katalogda olmayan KPI/grafik atlanır (IK-7).
- `quick-access.tsx`: logo + ad çipleri, "Tüm Ürünler" launcher store'unu açar; erişilebilir ürün yoksa bölüm gizli.
- `kpi-section.tsx` + `kpi-card.tsx`: xs 1 / sm 2 / md+ 4 sütun; değer + birim, değişim çipi (PERCENT "%x", POINT "x puan", ok yönü
  işarete, renk `betterWhen`'e göre), "{yıl-1} yılına göre", `hasData=false` → "Veri yok"; lisanslı KPI yoksa / seçili yoksa mesaj; hata →
  yeniden dene. Backend'in ikon anahtarları (`carbon-total`, `esg-progress` …) Iconify'a eşlenir, bilinmeyen anahtar içeriğine/modüle göre.
- `chart-grid.tsx`: md+ `TileLayoutProvider` kontrollü kip + `TileLayout`; kayıt yalnız `onDragStop`/`onResizeStop` (RGL'nin son yerleşimi)
  ve kaldırmada; `onLayoutsChange` bilerek boş (ilk yerleşim/sıkıştırma kayıt tetiklemez). md altı `Stack`: `y,x` sırası, tam genişlik,
  yükseklik `h×30 + (h−1)×16`; sürükleme, kaldırma ve kayıt yok. Boş ızgarada "Grafik ekle" (Drawer'ı Grafikler sekmesinde açar).
- `home-chart-card.tsx`: gölgesiz, 1 px `divider`, `borderRadius: 2`, ikon + başlık alanı sürükleme tutamağı, ⋮ "Kaldır", arka planda
  yenilemede ince ilerleme çubuğu. Mindash `TileCard` değişmedi.
- `charts/`: `series-bar-chart` (Emisyon Performansı: seçili yıl koyu; Enerji ve Su: birimler farklıysa çift eksen, tek seri kalırsa tek
  eksen, tooltip "Haziran 2025" + iki değer), `distribution-donut-chart` (ortada toplam + birim, sağda pay listesi), `progress-list-chart`
  (çubuk 0–100, yüzde kırpılmadan; negatif kırmızı; `detail` alt satır). Seçim anahtara, bilinmeyen anahtar `kind`'e göre. Kategoriler ISO →
  yerel ay adı. `notes` (`ENERGY_MONTHLY_ONLY`) kart altında. Veri tek `useHomeCharts` sorgusundan (anahtarlar tekil + sıralı, ≤20,
  `keepPreviousData`); her kartta yükleniyor / hata (yeniden dene) / "Seçili yıl için veri yok".

### Panoyu Düzenle Drawer'ı (`edit-board-drawer/`) (KK-17…38)
- Sağdan Drawer (sm+ 440 px, xs tam genişlik), sekmeler Hızlı Erişim / Göstergeler / Grafikler, altta İptal / Kaydet; X ve İptal taslağı
  atar. Her açılışta yeniden kurulur (`key`), taslak etkin tercihten (ürünler `null` ise ilk 6 somutlaşır), açılışta `editor.flush()`.
- `selection-tab.tsx`: görünürlük anahtarı, arama (`matchesSearchText`), "Seçili …" + sayaç ("N ürün seçildi"), `@dnd-kit` sıralama (arama
  varken kapalı), "Diğer …"; ürün 6 / gösterge 4 sınırında seçilmemişler pasif + uyarı; grafik sınırsız (`multiInstance` grafik hep eklenebilir).
- Gösterge/grafik satırı ürün etiketi `findLandingProduct(module)` katalog adı.
- Kaydet → tek `saveNow`. Grafik sırası değiştiyse seçili sırayla 6 sütuna yeniden dizilir (w/h korunur), değişmediyse x/y korunur; yeni
  grafik `defaultW/H` ile en alta. Ürünlere dokunulmadıysa ve tercih `null` idiyse `null` korunur.

### App Launcher ve header (KK-1, 2, 53…58)
- `core/src/layouts/_common/app-launcher/`: 9 nokta ikonu, Popover (dışarı tıklayınca kapanır), "Ürünler" + "{N} Ürün", seri başlıkları
  (`groupProductsBySeries(useAccessibleProducts())`, etkin serinin yanında nokta), seriler 2 sütun, ürün satırı logo + ad + kısa açıklama,
  etkin ürün vurgusu (uygulamanın ürünleri içinde yolu `href` ile başlayan, yoksa ilki; ESG'de `accessModule`), `companyId===29` gizleme;
  açık/kapalı + bekleyen ürün zustand store'da (`use-app-launcher-store.ts`).
- `header.tsx`: `me` yüklü ve girişçi rolü yok → launcher (ürün ekranlarında avatarın, `organization` modülünde logonun solunda; `/home` ve
  `/organization/**`). Girişçi rolü + şirket seviyesi değil → bugünkü `AppsPopover` aynen; `isDataEntry` → hiçbiri; `me` gelene kadar bugünkü
  koşul. Ana ekranda başlık yalnız "Sustable"; `/organization/**` başlığı aynı. Sağ taraf değişmedi.

### i18n
- `foundation/src/app/locales/{tr,en}/dashboard.ts` → `homeScreen.*`; `core/src/locales/{tr,en}/product-catalog.ts` → `productCatalog.launcher.*`.
- Belgeler: `platform/core/CLAUDE.md`, `platform/foundation/CLAUDE.md` (iniş yolu, üç dal, launcher, `hideNav`, düzenleyici).

## Değişen dosyalar
- core (değişen): `layouts/dashboard/{header,layout,main}.tsx`, `layouts/dashboard/company-dialog/index.tsx`,
  `services/home/{index.ts,types/index.ts,query/index.ts,mutation/index.ts}`, `services/middlewares/home-context.ts`,
  `locales/{tr,en}/product-catalog.ts`, `CLAUDE.md`.
- core (yeni): `layouts/_common/app-launcher/{app-launcher.tsx,index.ts,product-company-dialog.tsx,product-link.tsx,use-app-launcher-store.ts}`,
  `services/home/use-home-preference-editor.ts`.
- foundation (değişen): `app/[lang]/page.tsx`, `app/locales/{tr,en}/dashboard.ts`, `views/company/home/index.tsx`,
  `views/company/home/components/home-dashboard-layout.tsx` (prettier tüm dosyayı biçimledi), `CLAUDE.md`.
- foundation (yeni): `views/company/home/home-screen/{index.ts,home-screen.tsx,use-home-board.ts,utils.ts,quick-access.tsx,kpi-section.tsx,
  kpi-card.tsx,chart-grid.tsx,home-chart-card.tsx}`, `charts/{index.tsx,series-bar-chart.tsx,distribution-donut-chart.tsx,progress-list-chart.tsx,utils.ts}`,
  `edit-board-drawer/{index.tsx,selection-tab.tsx}`.
- `libs/mindash` değişmedi (gerek kalmadı, bkz. sapmalar).

## Doğrulama
- `PATH=$PWD/node_modules/.bin:$PATH tsc --noEmit -p platform/core/tsconfig.json` → **0 hata**.
- `tsc --noEmit -p platform/{foundation,esg,carbon,ems,bank}/tsconfig.json` → her birinde yalnız önceden var olan
  `specs/index.spec.tsx` "Cannot find module '../src/app/page'" hatası; `water` → 0. Yeni hata yok (Faz 1 tabanıyla aynı).
- `prettier --check` (değişen/yeni 38 .ts/.tsx) → "All matched files use Prettier code style!"; iki CLAUDE.md de biçimli.
- `eslint` (aynı dosyalar) → 0 hata, 4 uyarı; hepsi önceden var olan satırlarda (`header.tsx` 63-67 `useMemo` bağımlılığı, mutation `persisted`).
- Geçici jest testi (`platform/foundation/specs/tmp-home-editor.spec.tsx`, çalıştırılıp silindi) → **6/6 geçti**: 3 ardışık değişiklik →
  800 ms sonra tek PUT ve en güncel kopya + `setQueryData`; yolda PUT varken gelen 2 kopyadan yalnız sonuncusu ikinci PUT olur ve ilk yanıt
  çalışma kopyasını ezmez; `saveNow` debounce'u iptal eder; `flush` ve unmount bekleyeni gönderir; hata → `onSaveError`, kopya korunur;
  `packInOrder` / `gridItemHeight`.
- Korunan dosyalar (sözleşme listesi):
  - `git diff --stat HEAD -- <liste>` → **boş** (bu iş hiçbirine dokunmadı); `git diff --stat 1662b1de9~1 -- <liste>` → **boş** (Faz 1 + 2a).
  - `git diff --stat develmaster... -- <liste>` → boş **değil**: 19 dosya, hepsi `+` (dosyaların kendisi `feature/dashboard`'a bu işten önceki
    commit'lerle eklenmiş — "veri girişcisi dashboard", "dashboard eklendi" vb.; develmaster'da yoklar). Bu iş kaynaklı değil.
  - `layout.tsx`: `git diff -U0 HEAD` hunk'ları yalnız 41 (prop tipi), 44 (fonksiyon imzası), 117 (`hideNav` dalı); 56-62 aynı.
- Tarayıcıda deneme yapılmadı (talimat gereği; backend `/home/charts` paralel yazılıyor). tsbuildinfo dosyaları silindi.

## Sözleşmeden sapmalar
1. **i18n anahtarı `homeScreen.*`** (sözleşmede `home.*`): foundation `dashboard` ad alanı core mesajlarıyla sığ birleşiyor ve core'da üst
   düzey `home` (`settingsUpdateSuccess` …) var; `home` kullanılsaydı onu ezerdi.
2. **Mindash'e prop eklenmedi:** `TileLayout` `...rest`'i RGL'ye geçirdiği için `onDragStop`/`onResizeStop` doğrudan verildi; kontrollü
   sağlayıcının `onLayoutsChange`'i boş fonksiyon. Varsayılan davranış ve 25 mevcut kullanım aynı.
3. **KPI karşılaştırma metni "{yıl} yılına göre"** ("2024'e göre" yerine): Türkçe ek yıl rakamına göre değiştiği için doğru ek garanti edilemez.
4. **Mobilde ⋮ "Kaldır" yok:** "md altı kayıt yok" kuralı gereği mobil yığın yerleşimi değiştirmez; kaldırma Drawer'dan yapılır.
5. **Ürün listesi `null` korunur:** Drawer'da ürünlere dokunulmadıysa `null` (varsayılan) kaydedilir; yeni lisanslı ürünler kendiliğinden gelir.
6. **Ana ekran başlığı ("Sustable")** girişçi rolündekiler dahil tüm kullanıcılarda düzeltildi (yalnız başlık metni; switcher kuralları sözleşmedeki gibi).
7. **Girişçi rolünde CompanyDialog şirket seçimi** ana ekranda da bugünkü iniş ürününe gider (yalnız id 0 → `/home` düzeltmesi herkese).

## Açık noktalar
- **`pagehide` kaydı en iyi çaba:** tam sayfa geçişinde (CompanyDialog, launcher bağlantıları) axios PUT'u tarayıcı iptal edebilir; risk
  yalnız son 800 ms içindeki sürükleme. Gerekirse `fetch keepalive` ile ayrı bir yol eklenebilir.
- **Bağlam değişimi:** düzenleyici bağlamı render anındaki değişkenlerden alır; ana ekran geçişleri tam sayfa yüklemesi olduğu için sorun yok,
  istemci içi geçiş eklenirse düzenleyici bağlam anahtarıyla yeniden kurulmalı.
- **Backend sözleşme varsayımları:** `GET /home/charts` yanıtı ve `HomeChartDefinitionDto.modules` sözleşmedeki biçimle yazıldı; yeni KPI'ların
  (`carbon.targetAchievement`, `carbon.energyConsumption`, `water.footprint`) ikon anahtarları bilinmiyor → içerikten tahmin (target/energy/
  footprint) ya da modül ikonu. Backend farklı anahtar verirse `kpi-card.tsx` `ICONS` tablosuna eklenmeli.
- Grafik alt başlıkları ön yüz çevirisidir (backend yalnız başlık veriyor); 2b grafikleri için `CHART_META`'ya giriş eklenmeli.
- Header'da `me` gelene kadar bugünkü `AppsPopover` koşulu çalışır; girişçi rolü olmayan kullanıcıda ürün ekranlarında ilk yüklemede ikon
  kısa süre AppsPopover'dan launcher'a döner (girişçi davranışını birebir korumak için bilinçli).
- `me.name` tam ad olabilir ("Merhaba, Ad Soyad"); `GreetingBanner` ile aynı alan.
- Tarayıcı kontrol listesi (Direktör): holding `/home` iniş, holding ↔ şirket geçişi, holding'de ürün tıklaması (dialog / tek şirket), yalnız
  TSRS / yalnız GRI organizasyonu, girişçi (şirket, organizasyon, karma rol) ana ekran + menü + header, mobil genişlikte açıp masaüstü
  yerleşiminin değişmediği, hızlı ardışık sürükleme + Drawer Kaydet, yıl değişimi, holding toplam yüklenme süresi.

## Düzeltme turu 1 (Fable kod incelemesi + tarayıcı denemesi)

Aynı worktree, commit yok, dev sunucusuna dokunulmadı. Madde numaraları Direktör'ün düzeltme listesine göredir.

1. `core/layouts/dashboard/header.tsx`: mobil menü düğmesi `!lgUp && !hideNav` (yan menüsüz ekranda ölü düğme yok).
2. Ayarlar/Hesap "geri": `ModuleProvider` (`core/module/module-provider.tsx`) `persist`'te artık `moduleBasePath` çerezini de yazıyor
   (`/home` ile `/organization` aynı `moduleName`'i paylaştığı için). Önceki sayfa ana ekransa (`organization` + `/home`) ve kullanıcı
   girişçi rolünde değilse holding'de `/home`, şirkette `/home/com/{id}/home`. Diğer dallar (`CustomLink` + `productHomePath`) aynı.
   Eski çerezli oturumda (`moduleBasePath` yok) bugünkü davranış.
3. Kırmızı çizgi: başlıktaki "Sustable" sadeleştirmesi, CompanyDialog'un ana ekran dalı ve 2. madde yalnız `me` yüklü ve
   `!hasDataEntryRole` iken. Girişçi rolünde `/home`'da başlık, şirket seçimi ve geri bağlantısı bugünkü kodla aynı yoldan çalışır.
4. Organizasyon seviyesinde ürün tıklaması: şirket seçim dialog'u kaldırıldı. `ProductLink` artık `AppsPopover` ile aynı `CustomLink`
   (`module` + ürün `href`) → holding'de `/{module}{href}`, şirkette `/{module}/com/{id}{href}`. Hem ana ekranda hem ürün ekranlarında.
   Silinen: `product-company-dialog.tsx`, `useOpenProduct`, `productCompanyHref`, store'daki `pendingProduct`, core
   `productCatalog.launcher.{selectCompanyTitle,selectCompanyDescription,searchCompany,noCompany}` (TR/EN).
   **Sözleşme notu:** `04-gorev-dagilimi.md` "Holding bağlamında ürüne tıklama … şirket seçim dialog'u" maddesi bu kararla geçersiz;
   PM'in güncellemesi gerekir.
5. `charts/index.tsx`: `ENERGY_MONTHLY_ONLY` notu `hasData=false` iken de boş durumun altında (footer) gösteriliyor.
6. `chart-grid.tsx`: yerleşime `maxH: GRID_MAX_H` (40, `utils.ts`).
7. Kayıt hatası: snackbar "Pano tercihleriniz kaydedilemedi." + "Yeniden dene" ve kapat eylemleri (10 sn). Yeniden dene
   `editor.retry()` → en güncel çalışma kopyası `saveNow` ile gider (bekleyen debounce da kapsanır). `isSaving` silindi.
   `homeScreen.retry` metni "Yeniden dene" / "Retry" oldu (sayfa ve grafik hatası düğmeleri de aynı metni kullanır).
   `use-home-board.ts` → `use-home-board.tsx` (eylem bileşeni).
8. Düzenleyici: PUT başarısında `await queryClient.cancelQueries({ queryKey })`, sonra `setQueryData`. `await` şart: iptal edilen
   GET sorgu durumunu eski haline döndürür; beklemeden yazılırsa geri alınır (testte doğrulandı).
9. Şirket 29 kuralı tek yerde: `app-launcher/use-product-switch-hidden.ts` (`useProductSwitchHidden`). Launcher ve ana ekranın Hızlı
   Erişim bölümü bu bağlamda hiç çizilmez ("Tüm Ürünler" açılmayan paneli göstermez).
10. `progress-list-chart.tsx`: verisiz hedef satırı "-" yerine `homeScreen.kpis.noData` ("Veri yok", soluk renk).
11. Erişilebilirlik: Drawer Checkbox'larına `inputProps aria-label` (öğe adı); görünürlük Switch'i `FormControlLabel` sarmalayıcısı
    olmadan, `inputProps aria-label`; ⋮ düğmesi `homeScreen.charts.options` ("Grafik seçenekleri"); hedef ilerleme çubukları satır
    başlığıyla, kartın yenileme çubuğu `homeScreen.charts.updating` ile adlandırıldı.
12. `products` karşılaştırmaları `== null` (`use-home-board.tsx`, Drawer Kaydet).
13. Ölü kod: düzenleyicinin `cancel`'ı, `useOpenProduct` dışa aktarımı, `homeScreen.charts.total` (TR/EN) silindi.
14. Kalıcı test: `platform/foundation/specs/home-preference-editor.spec.tsx` (core'da jest yapılandırması yok; foundation'ınkiyle
    çalışır). 7 test: debounce, sıralı PUT, saveNow debounce iptali, flush/unmount, hata + retry, süren GET'in kaydı ezmemesi, ızgara
    yardımcıları. Komut (worktree kökünden):
    `npx jest -c platform/foundation/jest.config.ts specs/home-preference-editor.spec.tsx` → 7/7 geçti. `cancelQueries` satırı
    çıkarılınca "süren GET" testinin düştüğü ayrıca doğrulandı.
15. Tarayıcı bulguları:
    - (a) Launcher genişliği `sm` ve üstünde 600 px (`maxWidth: calc(100vw - 32px)`). Sütunlar `repeat(2, minmax(0, 1fr))`: yatay
      kaydırmanın nedeni `noWrap` metinlerin `1fr` sütunu genişletmesiydi. `sm` altında tek sütun, `overflowX: hidden`.
    - (b) Launcher kâğıdı düz `background.paper`; `backgroundImage: none` ile 404 veren blur görselleri istenmiyor, `backdropFilter: none`.
    - (c) `layout.tsx` `hideNav` dalında içerik kutusu `calc(100vw - …)` yerine `flexGrow: 1; minWidth: 0` (dikey kaydırma çubuğu
      payı yüzünden çıkan yatay taşma gitti). Diğer dallar değişmedi.
    - (d) `hideNav` kipinde xs'te "Sustable" yazısı gizli (logo kalır); `CompanyDialog compact` xs'te yalnız ikon, sm+ adı en fazla
      220 px ve üç noktayla, ikon kipinde `aria-label` şirket adı. Ürün ekranları ve girişçi header'ı aynı (prop yalnız `hideNav`'da).
    - (e) `ProductItem`'a `color` (`modules.ts`'ten) eklendi; yeni `ProductAvatar` header'daki ürün Avatar'ı gibi modül renkli zemin
      çizer. Launcher, Hızlı Erişim ve Drawer ürün listesi bunu kullanıyor (EMS ve Water'ın beyaz SVG logoları artık görünüyor).

### Değişen / eklenen / silinen dosyalar (bu tur)
- core: `layouts/dashboard/{header,layout}.tsx`, `layouts/dashboard/company-dialog/index.tsx`, `module/module-provider.tsx`,
  `config/product-catalog.ts`, `locales/{tr,en}/product-catalog.ts`, `services/home/use-home-preference-editor.ts`,
  `layouts/_common/app-launcher/{app-launcher.tsx,product-link.tsx,use-app-launcher-store.ts,index.ts}`, yeni
  `use-product-switch-hidden.ts`, silinen `product-company-dialog.tsx`, `CLAUDE.md`.
- foundation: `views/company/home/home-screen/{home-screen,quick-access,chart-grid,home-chart-card}.tsx`, `utils.ts`,
  `use-home-board.tsx` (eski `.ts`), `charts/{index,progress-list-chart}.tsx`, `edit-board-drawer/{index,selection-tab}.tsx`,
  `app/locales/{tr,en}/dashboard.ts`, yeni `specs/home-preference-editor.spec.tsx`.

### Doğrulama (bu tur)
- `tsc --noEmit` core: 0 hata. foundation: yalnız önceden var olan `specs/index.spec.tsx` (`../src/app/page`) hatası.
- prettier: değişen 41 dosya temiz. eslint: 0 hata. 5 uyarının hepsi önceden var olan satırlarda: header'daki üç çerez `useMemo`'su,
  `module-provider` `useEffect` bağımlılıkları, mutasyondaki `persisted`. Yeni `moduleBasePath` `useMemo`'su gerekçeli
  `eslint-disable-next-line` ile.
- Korunan liste (`data-entry-navigation.tsx`, `data-entry-redirect.tsx`, `use-is-data-entry.ts`, `views/company/home/data-entry/**`,
  `data-entry-shortcuts.tsx`, `greeting-banner.tsx`, `sustainability-tabs.tsx`, `tabs/**`): `git diff HEAD` 0 satır.
  `layout.tsx` girişçi menü dallanması (56-62) metin olarak aynı.

### Açık noktalar (bu tur)
- 4. madde sözleşmeyi değiştiriyor; `04-gorev-dagilimi.md` PM tarafından güncellenmeli.
- Organizasyon seviyesi ürün ekranının (`/{module}{href}`) her ürün için doğru açıldığı tarayıcıda doğrulanmalı (`AppsPopover`'ın
  bugünkü davranışı). Özellikle `ems` ve `/cdp-report`, `/ai/efr` gibi alt yollu ürünler.
- Tarayıcıda tekrar bakılacaklar: launcher genişliği, düz zemin, yatay taşma, 375 px üst bar, EMS/Water logoları, kayıt hatası
  snackbar'ı (ağ kesilerek), Ayarlar → geri (holding ve şirket ana ekranından).

# Faz 2b — Ürün grafiklerinin kataloğa alınması (frontend)

Yazan: Frontend Developer · Tarih: 2026-12-05 · Worktree: `sustable-frontend/.claude/worktrees/feature-dashboard`
(dal `feature/dashboard`, taban `b3b2a71c8`; commit yok). Sözleşme: `04-gorev-dagilimi.md` "Faz 2b", Fable #1–#10.

### Yapılanlar
1. **mindash `TileCard` çıplak kip:** `TileCardBareContext` (varsayılan `false`) + `TileCardBareProvider` (`bare` prop'u,
   varsayılan `true`), `tile-layout/context` üzerinden mindash barrel'ına açık. `TileCard` iki kipte de aynı hook'ları aynı
   sırayla çağırır (`useLocales`, `usePopover`, `useTheme`, `useContext(TileCardBareContext)`, `useContext(TileLayoutContext)`);
   `useTileLayout()` artık çağrılmıyor. Çıplakken kök `height:100%; position:relative; overflow:auto`, içte bugünkü mutlak kutu
   (widget'ın `p`/`sx` prop'ları ona gider); kart, başlık, `.drag-handle`, ⋮ menü yok. Çıplak değilken provider yoksa
   `requireTileLayout` bugünkü mesajla ("useTileLayout must be used within a TileLayoutProvider") fırlatır; `useTileLayout`
   da aynı yardımcıyı kullanır (mesaj tek yerde). Bağlam yokken çizim birebir bugünkü.
2. **Tip:** `HomeChartDefinitionDto.serverData: boolean` (Fable #1).
3. **`ChartGrid`:** `/home/charts` `keys`'i yalnız tanımı olan ve ürün grafiği olmayan anahtarlardan; boşsa `enabled:false`.
   Ürün grafiğine `data/isLoading/isError/isFetching/onRetry` verilmez. `settledPeriod` kuralı aynen.
4. **Kayıt defteri** `home-screen/charts/product/registry.tsx`: düz statik `Record<anahtar, bileşen>`, 35 anahtar; eşleşme
   `tabs/*-tab.tsx`'ten doğrulandı (ESG: `total-number-of-empleyees` → `esg.totalEmployees`, `gri-prioritiztion-chart` →
   `esg.griPrioritization` vb.). `findProductChart` prototip anahtarlarını (`toString`) eşlemez. Kayıtta olmayan anahtar →
   "Bu grafik ana ekranda gösterilemiyor." + `console.warn("[home] Ürün grafiği kayıt defterinde yok: <key>")`.
5. **Sarmalayıcılar** (`charts/product/`):
   - `chart-states.tsx`: `ProductQueryGate` (hiç veri gelmemiş sorgu hatası → "Grafik verisi yüklenemedi." + Yeniden dene
     (yalnız hatalı sorgular `refetch`); ilk yükleme ya da yeniden deneme → iskelet; aksi halde widget), `withQueryGate`
     fabrikası ve yerel sınıf hata sınırı `ProductChartErrorBoundary` (render hatası → "Grafik gösterilemedi." + Yeniden dene;
     grafik/yıl değişince sıfırlanır; `console.error` iz bırakır). Paket eklenmedi.
   - `carbon-charts.tsx`, `water-charts.tsx`, `esg-charts.tsx`: widget'ın kullandığı hook'lar aynı parametrelerle çağrılır
     (aylık emisyon `useCarbonDashboardQuery`; tesis grubu `useGetFacilityGroupEmissionByScope({periodStart,periodEnd})`;
     treemap tesis listesi + `useGetInventoryStatisticQuery` aynı payload ve `enabled: !!facilities`; su
     `use-water-dashboard-queries`; ESG `useGetReportItemQuery`/`useGetReportTotalItemQuery` aynı `identifier`/`period`/`enabled`,
     öncelik matrisi `useGetEsgPriorityAnalysisChartQuery({period})`) → aynı sorgu anahtarı, ek istek yok.
   - core `services/ems/query/index.ts` (7 uç) ve `services/pcaf/query/index.ts` (10 uç): `createQuery` + `companyIdMiddleware`,
     POST, `period` string; PCAF'ın 3 trend ucunda değişken ve anahtarda `period` yok (backend zaten yok sayıyor, Fable #8).
     Sekmelerin mutasyonları (`services/{ems,pcaf}/index.ts`, `hooks/{ems,pcaf}/use-*-dashboard.ts`) değişmedi.
   - `ems-charts.tsx` / `pcaf-charts.tsx`: her anahtar yalnız kendi ucunu çağırır; `tileId`, başlık anahtarı ve
     `stacked`/`layout`/veri alanı eşlemesi `ems-tab.tsx`/`pcaf-tab.tsx`'ten kopyalandı. Yıl ana ekranın `period`'u.
   - `product/index.tsx` (`ProductChart`): `TileCardBareProvider` + hata sınırı + kayıt bileşeni; kapsayıcı `flex-grow:1`, içte
     `position:absolute; inset:0` (yükseklik kesin dolar). Kapsamlı `sx`: iç `.MuiCard-root` gölgesiz/çerçevesiz/şeffaf, başlık ya
     da alt başlık içermeyen `.MuiCardHeader-root` gizli (ESG widget'larının boş başlığı).
6. **`HomeChart`** artık dağıtıcı: `isProductChart(definition)` (`serverData === false`) → `ProductHomeChart` (`HomeChartCard`,
   başlık katalogdan, ikon modüle göre `MODULE_ICONS`, `disableContentPadding`), diğerleri bugünkü `ServerHomeChart`. PCAF
   trend grafiklerinde kart altında not: "Seçili yıldan bağımsız olarak tüm yıllar gösterilir." `HomeChartCard`'a
   `disableContentPadding` (dolgusuz, flex sütun içerik kutusu). `chartIcon(key, definition?)`: Drawer'daki ürün grafikleri de
   modül ikonunu gösterir (`edit-board-drawer/index.tsx` 2 satır). Mobil yığında provider olmadan çalışır.
7. **i18n (TR+EN)** `dashboard.homeScreen.charts`: `renderError`, `unsupported`, `notes.ALL_YEARS` eklendi; yükleme hatası için
   mevcut `charts.error`, düğme için mevcut `homeScreen.retry` kullanıldı.
8. **Haritalar:** `libs/CLAUDE.md` (çıplak kip notu), `platform/foundation/CLAUDE.md` (ürün grafikleri kayıt defteri).

### Değişen / eklenen dosyalar
- mindash: `libs/mindash/src/components/tile-layout/tile-card.tsx`, `context/{index.ts,tile-layout-context.ts}`, yeni
  `context/tile-card-bare-context.tsx`; `libs/CLAUDE.md`.
- core: `services/home/types/index.ts`, yeni `services/ems/query/index.ts`, `services/pcaf/query/index.ts`.
- foundation: `views/company/home/home-screen/{chart-grid,home-chart-card}.tsx`, `charts/index.tsx`,
  `edit-board-drawer/index.tsx`, yeni `charts/product/{index,registry,chart-states,carbon-charts,water-charts,esg-charts,ems-charts,pcaf-charts}.tsx`,
  `app/locales/{tr,en}/dashboard.ts`, yeni `specs/home-product-charts.spec.tsx`, `CLAUDE.md`.

### Doğrulama
- `npx tsc --noEmit -p platform/core`: 0 hata. `-p platform/foundation`: yalnız önceden var olan
  `specs/index.spec.tsx(4,18) Cannot find module '../src/app/page'`.
- `npx prettier --check` (değişen/eklenen tüm dosyalar + iki CLAUDE.md): temiz.
- `npx eslint` (değişen dizinler): 0 hata. Uyarılar önceden var olan satırlarda (`tile-layout-provider` bağımlılıkları,
  `tile-layout.tsx` `any`, `tile-card.tsx` kullanılmayan `hasContent`). İki bilinçli konsol çağrısı (`console.warn`/`console.error`)
  gerekçeli `eslint-disable-next-line no-console` ile.
- jest `npx jest -c platform/foundation/jest.config.ts platform/foundation/specs/`: `home-product-charts.spec.tsx` 41/41,
  `home-preference-editor.spec.tsx` geçti (toplam 48/48); `index.spec.tsx` önceden var olan `../src/app/page` hatasıyla
  yüklenemiyor. Yeni testler: çıplak kipte provider olmadan gövde çizilir, başlık/alt başlık/`.drag-handle`/`.MuiCard-root`/düğme
  yok; bağlamsız ve `bare={false}` iken provider yoksa aynı mesajla hata; bağlamsız + provider ile kart, başlık ve ⋮ düğmesi
  çizilir; kayıt defterinde sözleşmedeki 35 anahtar (fazlası/eksiği yok) ve her biri beklenen sarmalayıcıya bağlı; kayıtsız ve
  `toString` anahtarında bileşen yok. (Sarmalayıcı modülleri testte saplanır; widget'ların gerçek render'ı tarayıcıda.)
- Korunan liste `git diff HEAD`: 0 satır (`core/src/config/data-entry-navigation.tsx`, `data-entry-redirect.tsx`,
  `use-is-data-entry.ts`, `views/company/home/data-entry/**`, `components/{data-entry-shortcuts,greeting-banner,sustainability-tabs}.tsx`,
  `views/company/home/tabs/**`, `core/src/components/dashboard/**`, `esg/src/views/gri/dashboard/**`).
- Tarayıcı denemesi yapılmadı (Direktör'de; backend `serverData` alanı gelmeden ürün grafikleri görünmez).

### Açık noktalar
- **`serverData` alanı yoksa:** `isProductChart` yalnız `serverData === false` için doğru; alan gelmezse (eski backend) tanım
  sunucu grafiği sayılır ve `keys`'e girer — bugünkü davranış korunur. Sözleşmedeki "keys yalnız `serverData=true`" ile aynı
  sonucu verir, yalnız eksik alanda geriye uyumludur.
- **Kabul edilecek görsel sapmalar (tarayıcıda bakılmalı):** widget'ların kendi alt başlıkları (`subheader`) çıplak kipte
  görünmez (başlık katalogdan; alt başlık yalnız sunucu grafiklerinde); `type="chart"` widget'larındaki başlık altı ayırıcı yok;
  ESG iç kartında boş başlık `:has()` ile gizlenir (`:has` desteklemeyen eski tarayıcıda ~24 px boşluk kalır); öncelik matrisi
  kendi indirme düğmesi ve beyaz zeminiyle gelir, kart yüksekliğinden uzunsa kaydırılır; EMS/PCAF grafiklerinin içteki
  `pl/pr/py` dolguları widget'tan gelir.
- Yıl değişiminde carbon/su/ESG ürün grafikleri yeni yılın verisi gelene kadar iskelet gösterir (yer tutucu veri yok; sunucu
  grafiklerinin "eski yıl etiketsiz gösterilmez" kuralıyla tutarlı).
- EMS/PCAF eşlemesi sekmeden kopya (risk 2); sekme kaldırıldığında tek kaynağa inmeli.
- `ProductQueryGate` bir sorgu zaten veri almışsa sonraki yenileme hatasında widget'ı eski veriyle göstermeye devam eder
  (sunucu grafikleriyle aynı kural).

## Faz 2b — Direktör ekleri (tarayıcı denemesi ve inceleme sonrası)
- `platform/foundation/src/app/locales/{tr,en}/dashboard.ts`: `gri.importanceStakeHolder`, `gri.importanceCompany` ve
  kök `noDataDisplay` eklendi. EMS/PCAF boş durumu ekranda ham `noDataDisplay` gösteriyordu (eski foundation
  sekmelerinde de aynı eksik vardı; bu ekleme onları da düzeltir). Tarayıcıda doğrulandı.
- Fable 2b #1: sunucu `keys` hesabı `home-screen/utils.ts` `serverChartKeys` saf fonksiyonuna çıkarıldı
  (`isProductChart` de utils'e taşındı, `charts/index.tsx` yeniden dışa aktarıyor); `home-product-charts.spec.tsx`'e
  3 test. Jest 51/51.
- Fable 2b #5, #6: `withQueryGate` yorumuna `staleTime` bağımlılığı, iç kart sıfırlamasına "yalnız ESG" notu.

# Faz 3 — Detaylı Analiz (frontend)

Yazan: Frontend Developer · Tarih: 2026-12-05 · Worktree: `sustable-frontend/.claude/worktrees/feature-dashboard`
(dal `feature/dashboard`, taban `b402354d4`; commit yok). Sözleşme: `04-gorev-dagilimi.md` "Faz 3" sürüm 2 (Frontend +
Backend → Uçlar). Backend uçları henüz yok (yerelde 404); tipler sözleşmeden yazıldı.

## Yapılanlar (KK bazında)
- **Route ve giriş (KK-39, F#8):** `app/[lang]/home/analysis/page.tsx`, `app/[lang]/home/com/[companyId]/analysis/page.tsx` →
  `views/company/home/analysis/index.tsx`. `home/layout.tsx` altında olduğu için `hideNav` aynen gelir. `me` gelmeden
  yükleniyor; girişçi rolünde (`useHasDataEntryRole`, karma rol dahil) `router.replace` ile ana ekrana (`/home` ya da
  `/home/com/{id}/home`), analiz uçlarına istek gitmez. Yollar `config/paths/home.ts` (`overview(companyId?)`,
  `analysis(companyId?)`; şirket bağlamı URL'deki `/com/{id}/`'den).
- **KK-9 / KK-39:** ana ekranda Panoyu Düzenle ile yıl seçicinin arasında "Detaylı Analiz" düğmesi (`home-screen.tsx`,
  NextLink; satır dar ekranda sarılır). Analiz sayfasında "← Genel Bakışa Dön" (bağlama göre `/home` ya da
  `/home/com/{id}/home`). Tarayıcıda: `/home` → düğme → `/home/analysis`, geri bağlantısı `/home`.
- **Servisler (`core/src/services/home/analysis/`, `@core/services/home/analysis`):** `useHomeAnalysisCatalog`,
  `useHomeAnalysisFacilities` (`companyIds` virgüllü, boşsa istek yok), `useHomeAnalysisQuery` (`createQuery`, gövde
  `request` queryKey'de), `useHomeAnalysisFilters`; mutasyonlar `useExportHomeAnalysis` (POST, `responseType: blob`,
  `downloadBlobObjectFileName` → Content-Disposition yoksa `detayli-analiz-<metrik>-<yıl>.xlsx`), filtre
  `create/update/delete`, `setDefault/clearDefault` (başarıda filtre listesi yenilenir; hata snackbar'ı
  `errorMutationMiddleware`, sunucu mesajı varsa o). Hepsi `homeContextMiddleware` / `homeContextMutationMiddleware`.
- **Filtre durumu (KK-41, 43, 44):** `filter-state.ts` saf, tek reducer (`reduceAnalysisFilter`: alan, metrik,
  karşılaştırma, şirket, tesis, yıl, yıl aralığı, kırılım, `replace`) + `normalizeFilter` (alan/metrik uyumu; kırılım
  desteklenmiyorsa MONTH → YEAR → ilk; tesis karşılaştırması yalnız `facilityComparisonAvailable && supportsFacility`;
  katalogda olmayan/tekrar eden şirket düşer, en fazla 20; yıl 2000…bu yıl+1; MONTH/QUARTER tek yıl, YEAR aralığı ≤ 5).
  `use-analysis.ts`: ilk durum katalog ve filtre listesi yerleşince kurulur (geçerli varsayılan filtre → onun içeriği +
  etkin filtre; yoksa sayfa varsayılanı: Tümü, ilk metrik, şirket bazlı, ana ekranın yılı, MONTH; şirket görünümünde o
  şirket, holding'de ilk 20 şirket). İstek `useDebounce(300)` sonrası; `placeholderData: keepPreviousData` (önceki sonuç
  yeni yanıta kadar, ince ilerleme çubuğuyla). Sorgu öncesi sorunlar (`noCompany`, `noFacility`, `noMetric`, yüzde
  metrikte şirket × yıl > 40) istek atmadan mesajla gösterilir.
- **Filtre çubuğu (KK-40…44, 49):** Kayıtlı Filtreler, etkin filtre çipi (varsayılansa yıldız, farklıysa "· değişti" +
  açıklama, X ile filtreden ayırma), Varsayılan Yap / Varsayılanı Kaldır (etkin filtre yoksa pasif + açıklama), Filtreleri
  Sıfırla (hedef: geçerli varsayılan filtre, yoksa sayfa varsayılanı; ipucu hangisi olduğunu söyler). Alanlar: Analiz Alanı
  ("Tümü (N alan)" + alanlar), Metrik (Tümü'de alan başlıklarıyla gruplu), Karşılaştırma (Lokasyon Bazlı pasif +
  gerekçe: yetkili lokasyon yok / metrik desteklemiyor), Şirket / Lokasyon (arama, çoklu seçim, seçim sırası = seri
  sırası, "Tümünü seç" = görünen ilk 20 + uyarı, 20'de diğerleri pasif; tesisler şirket adıyla gruplu), Dönem (MONTH/
  QUARTER tek yıl; YEAR başlangıç/bitiş, ≤ 5 kuralı seçimde uygulanır), Zaman Kırılımı (desteklenmeyen pasif + gerekçe).
- **Kayıtlı filtreler (KK-49, 50, IK-4):** menüde uygula, yıldızla varsayılan yap/kaldır, yeniden adlandır, sil
  (onay diyaloğu); `adjusted` → uyarı simgesi + açıklama, `invalid` → uygulanamaz (pasif + açıklama). "Filtreyi Kaydet"
  diyaloğu: etkin filtre varsa "güncelle / yeni filtre olarak kaydet", ad (zorunlu, ≤ 100, ad tekrarı büyük/küçük harf
  duyarsız — backend gibi `Locale.ROOT`), "varsayılan" işareti; 50 filtrede yeni kayıt kapalı + uyarı. Kaydedilen filtre
  etkin filtre olur.
- **Grafik (KK-45, 46, 47):** recharts `ComposedChart`; tür değiştirici sütun / çizgi / yığılı (katalog `chartTypes`,
  `normalizeChartType` ile; yüzde metrikte yığılı yok). Toplam çizgisi sütun ve çizgi türünde (yığılıda sütun yüksekliği
  zaten toplam). `yyyy-A` noktası çizgiye bağlanmaz (`__line` anahtarı o kategoride null, ayrı `__annual` noktası); sütun
  değeri kalır. Tooltip: uzun dönem başlığı ("June 2025" / "Haziran 2025", "2025 Q2", "2025 yıllık giriş") + her seri +
  Toplam, birimli. Kategori etiketleri: ay `Intl`, çeyrek "Q1", yıllık giriş "2025 yıllık" (yıl çeviriye metin olarak
  verilir, next-intl "2.025" yazmasın). 20 renklik sabit palet (`useChartColors` 8 + 14 tema tonu, tekrarsız; eksikse sabit
  renkler). Sınır dışı seri soluk + lejantta uyarı simgesi + grafiğin altında "Raporlama sınırı dışındaki lokasyonlar
  değer üretmez: …". Başlık/birim sonucun kendi metrik tanımından (önceki sonuç gösterilirken tutarlı).
- **Tablo (KK-47, 48):** satır = seri (renk noktası), sütun = kategoriler + Toplam (birimli) + Pay (%) (yüzde metrikte
  ikisi de yok); toplam satırı sunucunun `totals`/`grandTotal`'ı, payı %100; arama yalnız satırları süzer (seri adı ve
  şirket adı, Türkçe duyarlı), arama varken "toplam satırı aramadan bağımsız" notu, eşleşme yoksa satır mesajı. Boş hücre
  "—". Notlar (`ANNUAL_ENTRIES_SEPARATE`, `FACILITY_SELECTION_TOTAL`) tablonun altında.
- **Dışa aktarma (KK-51):** "Dışa Aktar" menüsü — Tablo (Excel) backend ucu (o anki istek; güncelleme sürerken pasif),
  Grafik (PNG) yeni ortak `@sustable/utilities` `exportChartPng`: SVG klonuna ad alanı, boyut, zemin ve font ailesi
  yazılır; başlık (metrik), alt başlık (birim · dönem · kırılım), çok satırlı lejant (seriler + Toplam çizgisi, sınır dışı
  işaretli) ve notlar canvas'a çizilir; paket yok. Tarayıcıda PNG içeriği (başlık, lejant, grafik, not) görüldü.
- **Mobil (F#22):** md altında filtreler sağdan Drawer'da (düz zemin; temanın bulanık kâğıdı `sx` ile ezildi), özet
  satırında "Filtreler" (değişiklik noktası) + etkin filtre çipi; grafik tam genişlik (xs 280 px); tablo yatay kaydırma +
  sabit ilk sütun. 375 px'te denendi.
- **Durumlar:** sayfa iskeleti, katalog hatası (yeniden dene: katalog + hatalıysa filtre listesi), metrik yoksa bilgi,
  sorgu hatası + yeniden dene, `hasData=false` boş durum (tablo gizli), sorgu sorunu mesajı, kayıtlı filtre listesi hatası
  (menüde yeniden dene), lokasyon listesi yükleniyor/hata/boş.
- **i18n:** `foundation/src/app/locales/{tr,en}/home-analysis.ts` → `dashboard.homeScreen.analysis.*` (TR + EN).
- **Haritalar:** `platform/foundation/CLAUDE.md`, `platform/core/CLAUDE.md`, `libs/CLAUDE.md` (utilities "Grafik" satırı;
  prettier tabloyu yeniden hizaladı).

## Değişen / eklenen dosyalar
- core (yeni): `src/services/home/analysis/{index,types,query,mutation}.ts`; `CLAUDE.md`.
- libs (yeni/değişen): `libs/utilities/src/lib/export-chart-png.ts`, `lib/index.ts` (dışa aktarım); `libs/CLAUDE.md`.
- foundation (yeni): `app/[lang]/home/analysis/page.tsx`, `app/[lang]/home/com/[companyId]/analysis/page.tsx`,
  `config/paths/home.ts`, `app/locales/{tr,en}/home-analysis.ts`, `views/company/home/analysis/{index,analysis-screen,
  analysis-chart,analysis-table,filter-bar,filter-fields,filter-menu-button,select-menu,series-select,period-select,
  saved-filters-menu,save-filter-dialog,export-menu}.tsx`, `{filter-state,analysis-utils,use-analysis,use-analysis-format}.ts`,
  `specs/home-analysis.spec.tsx`.
- foundation (değişen): `views/company/home/home-screen/home-screen.tsx` (düğme + sarma), `app/locales/{tr,en}/dashboard.ts`
  (`homeScreen.analysis` bağlandı), `CLAUDE.md`.

## Doğrulama
- `tsc --noEmit -p platform/core/tsconfig.json` → 0 hata. `-p platform/foundation/tsconfig.json` → yalnız önceden var olan
  `specs/index.spec.tsx(4,18) Cannot find module '../src/app/page'`.
- `prettier --check` (32 değişen/yeni .ts/.tsx + 3 CLAUDE.md) → temiz. `eslint` (aynı 32 dosya) → 0 hata, 0 uyarı.
- `jest -c platform/foundation/jest.config.ts platform/foundation/specs/` → `home-analysis` (31 test), `home-product-charts`,
  `home-preference-editor` geçti, **76/76**; `index.spec.tsx` önceden var olan `../src/app/page` hatasıyla yüklenemiyor.
  Yeni testler: reducer (alan/metrik, kırılım düşüşü, tesis karşılaştırması kapısı, tek yıl, ≤ 5 yıl/ters aralık/sınırlar,
  20 seri + bilinmeyen/tekrar, `replace`, sayfa varsayılanı şirket/holding, istek sorunları, istek gövdesi, `isSameFilter`,
  tümünü seç, ad tekrarı, idempotentlik), kategori ayrıştırma ve etiketleri, `-A` çizgi/nokta anahtarları, grafik türü
  eşleme, palet, tablo arama/toplam/yüzde sütunları, PNG lejant sarma/not sarma/yerleşim/SVG klonu.
- Korunan dosyalar `git diff --stat HEAD` → boş (`data-entry-navigation.tsx`, `layouts/dashboard/layout.tsx`,
  `data-entry-redirect.tsx`, `use-is-data-entry.ts`, `views/company/home/{data-entry,components,tabs}/**`,
  `views/company/home/index.tsx`, `core/src/components/dashboard/**`, `esg/src/views/gri/dashboard/**`).
- Tarayıcı (yerel 4204, holding, uçlar sayfa içi XHR taklidiyle — backend yok): ana ekran düğmesi ve gezinme, filtre
  çubuğu, kayıtlı filtre menüsü (varsayılan/adjusted/invalid), filtre uygulama + "değişti", çeyrek/aylık/yıllık, çizgi
  türü + `-A` noktası, tooltip, yüzde metrik (Toplam/Pay yok, yığılı yok), sınır dışı seri, PNG (indirme yakalanarak),
  375 px Drawer + tesis seçimi + tablo kaydırma. Konsolda React uyarısı yok. Excel indirme denenmedi (uç yok).

## Sözleşmeden sapma / yorum (Proje Yöneticisi ve backend'in teyidi gerekir)
1. **`share` ölçeği:** 0–100 yüzde sayısı varsayıldı (ana ekran KPI `change` ile aynı). Backend 0–1 verirse tabloda %0,4
   görünür.
2. **`chartTypes` değerleri:** sözleşmede yazım yok; ön yüz `BAR | LINE | STACKED` bekler, `STACKED_BAR`, `COLUMN` gibi
   yazımları da eşler (`normalizeChartType`). Tanınmayan liste → sütun + çizgi.
3. **Kayıtlı filtre gövdeleri:** POST `{name, content}`, PUT `{name?, content?}`; `content` = istek + `area` (`null` = Tümü);
   `contentVersion` ön yüzden gönderilmez (backend yazar). POST/PUT yanıtının `HomeAnalysisFilterDto` döndüğü varsayıldı
   (dönmezse kaydedilen filtre etkin filtre olarak işaretlenmez, başka etkisi yok). DTO alanları `id, name, content,
   isDefault, adjusted, invalid`.
4. **Tesis listesi isteği:** `companyIds` = katalogdaki tüm şirketler (lokasyon karşılaştırmasında şirket seçimi ayrı
   tutulmuyor; liste şirket adına göre gruplu). Çok şirketli holding'de URL uzar; gerekirse backend `companyIds` boşken
   "bağlamdaki tümü" kabul edebilir.
5. **İstek gövdesinde kullanılmayan liste boş gider** (FACILITY'de `companyIds: []`, COMPANY'de `facilityIds: []`);
   sözleşme "FACILITY modunda companyIds yok sayılır" ile uyumlu, queryKey'i sadeleştirir.
6. **Holding sayfa varsayılanı:** ilk 20 şirket seçili (sözleşme yalnız şirket görünümünü tanımlıyor).

## Açık noktalar
- Backend uçları gelince gerçek veriyle tarayıcı turu: holding + şirket görünümü, karbon aylık şirket/tesis, su, GRI
  yıllık, kayıtlı filtre CRUD (ad tekrarı ERR587, 50 sınırı ERR588), Excel, girişçi yönlendirmesi, ORGANIZATION AUDITOR
  (Lokasyon Bazlı pasif).
- **Excel hata mesajı:** `responseType: blob` olduğundan sunucunun hata gövdesi okunmuyor; genel "Excel dosyası
  oluşturulamadı." gösterilir.
- **PNG fontu:** SVG görseli sayfanın web fontunu yükleyemez; eksen yazıları sistem fontuna düşer (başlık/lejant/notlar
  canvas'ta sayfa fontuyla). Paket eklemeden kabul edildi.
- Varsayılan filtre yalnız sayfa açılışında uygulanır; oturum sırasında başka bir filtre varsayılan yapılırsa ekran
  değişmez (Sıfırla yeni varsayılana döner).
- Analiz sayfasında üst bardan şirket değiştirmek ana ekrana götürür (sözleşmede kabul).
- `useCompanyId` holding'de 0 döndüğünden sayfa varsayılanı holding/şirket ayrımını buradan yapar; COMPANY kullanıcısında
  URL'de `/com/` olmadan da kendi şirketi ön seçili.

## İnceleme düzeltmeleri
`07-inceleme.md` Faz 3 bulguları F1–F5 ve Y2 (FE tarafı). Kod `platform/foundation/src/views/company/home/analysis/**`
ve `platform/core/src/services/home/analysis/**`; yeni/değişen saf fonksiyonların jest testleri
`platform/foundation/specs/home-analysis.spec.tsx`'te.

| # | Bulgu | Düzeltme | Test |
|---|---|---|---|
| F1 | Tüm seçili tesisler sınır dışıyken boş durumda açıklama yok | `analysis-utils.outOfBoundaryNames(result)`; boş durum (`hasData=false`) "veri yok" ipucunun altında sınır dışı notunu da gösterir (`StateMessage` `note`). Grafikli durumdaki not aynı yardımcıdan gelir | "raporlama sınırı" |
| F2 | Doğrulama sorunu varken "Filtreyi Kaydet" açık | `filter-state.canSaveFilter(state, catalog)` = durum var + metrik kataloğu dolu + `requestIssue` yok; buton `analysis.canSave` ile pasif | "doğrulama sorunu varken filtre kaydedilemez" |
| F3 | Holding açılışında 20'ye kırpma uyarısız | `pageDefaultCompanies(catalog, companyId)` (şirket görünümünde o şirket, holding'de `selectAllIds` ile ilk 20 + `truncated`), `isTruncatedPageDefault(state, context)`; `useAnalysis().companiesTruncated` → `SeriesSelect` `limited` prop'u "Tümünü seç"teki "ilk 20" uyarısını (`fields.selectAllLimited`) gösterir. Seçim değişince uyarı kalkar; yeni metin yok | "sayfa varsayılanı 20'ye kırpıldıysa uyarı…" |
| F4 | FACILITY filtresinden Şirket Bazlı'ya / yüzde metriğe geçişte seçim boş | `normalizeFilter`: girdi FACILITY ve (süzülmüş) şirket listesi boşsa sayfa varsayılanı şirketleri seçilir. Bunun için `AnalysisFilterContext`'e `companyId?` eklendi (şirket görünümü); `createDefaultFilter(context, { year })` şirketi bağlamdan alır. Şirket karşılaştırmasında kullanıcının temizlediği seçim boş kalır (`noCompany`) | "FACILITY içeriği boş şirket listesiyle gelirse…" |
| F5 | `/facilities`'e tüm şirket id'leri gidiyor | `useAnalysis` `companyIds` göndermiyor (`variables: {}`); `HomeAnalysisFacilitiesRequest.companyIds` isteğe bağlı, fetcher boş listede kısa devre yapmaz, parametreyi yalnız dolu listede yollar | "tesis listesi isteği" (`agent` mock'lu fetcher) |
| Y2 | Filtre kaydında kullanılmayan seri listesi | Zaten `toFilterContent` → `toAnalysisRequest` ile boş gidiyordu (FACILITY'de `companyIds=[]`, COMPANY'de `facilityIds=[]`); F4 ile FACILITY durumunda şirket listesi dolduğu için davranış testle sabitlendi, JSDoc'a yazıldı. `isSameFilter` aynı içerikle karşılaştırdığından etkin filtre "değişti" görünmez | "kayıt içeriği kullanılmayan seri listesini boş gönderir" |

**Değişen dosyalar:** `analysis/filter-state.ts`, `analysis/use-analysis.ts`, `analysis/analysis-screen.tsx`,
`analysis/analysis-utils.ts`, `analysis/series-select.tsx`, `analysis/filter-fields.tsx`,
`core/.../home/analysis/query.ts`, `core/.../home/analysis/types.ts`, `specs/home-analysis.spec.tsx`. i18n değişmedi.

**Doğrulama:** `tsc --noEmit -p platform/core` temiz; `-p platform/foundation` yalnız önceden var olan
`specs/index.spec.tsx` hatası. Değişen dosyalarda prettier temiz, eslint 0 hata/0 uyarı. Jest: `home-analysis` 31/31
(6 yeni test), `home-analysis` + `home-product-charts` + `home-preference-editor` 82/82. Korunan dosyaların diff'i boş.
Tarayıcı turu yapılmadı (yalnız birim testleri).

## Direktör eki (Faz 3 tarayıcı turu)
- `analysis-screen.tsx`: doğrulama sorunu (`issue`) varken grafik başlığı önceki sonucun değil seçili metriğin adını
  gösterir (`selectedMetric`). prettier/eslint/`tsc` temiz; jest 82/82.

# Faz 4 — Lokasyon Görünümü (frontend)

Yazan: Frontend Developer · Tarih: 2026-12-06 · Worktree: `sustable-frontend/.claude/worktrees/feature-dashboard`
(dal `feature/dashboard`, taban `d447ac1af`; commit yok). Sözleşme: `04-gorev-dagilimi.md` "Faz 4" sürüm 2 (Frontend,
Kapsam ve kararlar, Backend → Uçlar). Backend uçları henüz yok; tipler sözleşmeden yazıldı.

## Yapılanlar (KK bazında)
- **Grafik kartı sözleşmesi (KK-60, Fable #10):** `HomeChartCard`'a `headerAction` (başlık yuvası, ⋮'den önce) ve
  `menuItems` (⋮'de "Kaldır"dan önce; `disabled` destekli) eklendi; ⋮ düğmesi `onRemove` ya da ek öğe varsa çizilir.
  Yuvalar `HomeChartCardSlots` tipinde. `charts/card-charts.tsx`: kartını kendisi dolduran grafik kaydı
  (`home.locationView` → `LocationViewChart`); dağıtıcı (`charts/index.tsx` `ProductHomeChart`) bu grafiğe `item`,
  `definition`, `period`, `interactive`, `onConfigChange` ve `renderCard(slots)` verir (başlık, ikon, tutamak, Kaldır
  dağıtıcıdan). Kayıt defterindeki bileşen sözleşmesi `ProductChartProps`'a isteğe bağlı `item` ve `onConfigChange`
  eklendi, `ProductChart` iletir; bugünkü 35 widget kullanmaz, davranışları değişmedi. `chart-grid.tsx`: `onConfigChange`
  yalnız masaüstü ızgarasında, `withItemConfig` (utils, saf) ile tercih düzenleyicinin debounce'lu kaydından geçer; config
  aynıysa kayıt yok. İkon `solar:buildings-2-bold-duotone` (Panoyu Düzenle listesinde de).
- **Tesis seçimi (KK-61, IK-1):** başlıkta aranabilir `FacilitySelect` (birden çok şirket varsa şirket adına göre gruplu);
  liste `GET /home/analysis/facilities` (`companyIds`'siz), şirket görünümünde ön yüzde de o şirkete süzülür. Seçim
  `config.facilityId`'ye yazılır; listede olmayan/erişilemeyen tesis seçilmemiş sayılır → "Tesis seçin" boş durumu
  (tesis yoksa "Yetkili olduğunuz tesis bulunamadı"). Alt başlık tesis adı (holding'de "Şirket / Tesis").
- **Menü (KK-63):** ⋮ → "Lokasyon Görünümü Ayarları" (görünüm yoksa ya da `canEdit`), "Konumlandır" (`canEdit` ve görünür
  kart varsa), "Kurum görünümüne dön" (kendi paylaşılmamış kopyası + `sharedAvailable`; onay diyaloğu → `DELETE`),
  "Kaldır". Konumlandırma sırasında ek öğeler pasif.
- **Sahne ve medya (KK-62, KK-68):** sabit oranlı sahne (`location-stage.tsx`): medyanın doğal oranı (yoksa 16:9),
  gövdeye `contain` ile sığar ve ortalanır (ResizeObserver). Medya `useHomeLocationMedia` ile `Blob` olarak react-query
  önbelleğinde (anahtar `["home","location-view","media",id]`, `staleTime: Infinity`, video blob türü tam `video/mp4`);
  objectURL `useObjectUrl` effect'inde üretilir ve revoke edilir. `<img>` ya da `<video muted loop autoPlay playsInline>`;
  `onError` → "Video oynatılamıyor / Görsel gösterilemedi", indirme hatası → yeniden dene; `prefers-reduced-motion`'da
  durdurulmuş başlar, otomatik oynatma engellenirse durdurulmuş kalır; sağ altta oynat/duraklat düğmesi. Medya yoksa
  "Görsel ekle" boş durumu (yetkiliyse Drawer'ı açan düğme). Yüklenen dosya önbelleğe yazılır (yeniden indirilmez).
- **Kartlar (KK-64, KK-70, IK-6, IK-7):** `GET /home/location-view/cards?facilityId&year` (yıl `usePeriodStore`'dan gelen
  `period`; yıl/tesis değişince yeniden sorgulanır, yer tutucu veride değerler iskelet). Kart: metrik ikonu + adı, değer
  (`formatAmount`) + birim, önceki yıla göre değişim (düşüş yeşil; yüzde/puan), `OUT_OF_BOUNDARY` → "Sınır dışı" + açıklama;
  değer yok → "Veri yok". Yazı sahne genişliğiyle ölçeklenir (sahne `font-size = genişlik/48`, 7–18 px; kart `em`, boyuta
  göre çarpan). Metrik listesinde olmayan (lisanssız) anahtar çizilmez. Kart verisi hatası sahnede "Yeniden dene" çipi.
- **Paylaşım etiketi (KK-71):** `SHARED` → "{ad} tarafından paylaşıldı" (ad yoksa "Kurum görünümü"); kendi paylaşılmış
  görünümünde "Kurum genelinde paylaşılıyor".
- **Ayarlar Drawer'ı (KK-62…65, KK-71; image7):** tesis seçici; yükleme alanı (react-dropzone `accept` JPG/PNG/MP4,
  `maxSize` 25 MB, `minSize` 1, tek dosya; ilerleme çubuğu + yüzde; ön yüz reddi türe göre mesaj; sunucu ERR590 →
  sunucu mesajı satır içinde, snackbar yok); seçili medya satırı (görselde küçük önizleme, videoda ikon, ad, boyut,
  kaldır). "Tüm kurum kullanıcılarıyla paylaş" yalnız `canShare`: açıklama IK-5 metni; başka bir kurum görünümü varken
  açılınca "mevcut kurum görünümünün yerini alır" uyarısı; başkasının paylaşımı varsa "Kurum genelindeki paylaşımı kaldır"
  (onay → `DELETE …/shared`). Paylaşılanı düzenleyene "kendi kopyanız oluşur" notu, `canEdit=false`'ta salt okunur.
  Veri kartları: lisanslı her metrik bir satır; eklenmemişse "Ekle", eklenmişse S/M/L, görünürlük anahtarı, çıkar.
  Yer yoksa / çakışma varsa satır kırmızı + "Sahnede yeterli boş yer yok" ve Kaydet pasif. İptal taslağı atar; Kaydet
  tek `PUT` (`{mediaId, cards, shared}`), yanıt görünüm önbelleğine yazılır.
- **Konumlandırma modu (KK-66, 67, 69; image8):** başlıkta İptal / Konumu Kaydet (değişiklik yoksa pasif), sahne üstünde
  "Kartları sürükleyip bırakarak konumlandırın" şeridi, kartlarda kesikli olmayan vurgulu çerçeve + tutamak ikonu.
  `@dnd-kit/core` `PointerSensor` + özel değiştirici: aday sahneye kırpılır, diğer kartların kenar/orta hizasına 6 px
  içinde yapışır, hizalama çizgileri yalnız sürüklerken; çakışırken kart kırmızı, bırakınca son çakışmasız konuma döner.
  Ok tuşları %1 taşır (sınırda kırpılır, çakışmada yerinde kalır). Kaydet `PUT` (medya ve paylaşım korunur; paylaşılan/
  varsayılan görünümde kendi kopyası). Tesis değişince ya da mobilde mod kapanır.
- **Saf mantık (jest):** `geometry.ts` (`CARD_SIZES`, `clampRect`, `overlaps` (tolerans 0,001), `snap`, `dragRect`,
  `resolveDrop`, `nudge`, `firstFreeSlot` (satır satır %1 adım, satır sonu `1−w` dahil), `layoutIssues`, `containSize`),
  `layout-state.ts` (Drawer reducer'ı `reduceLocationDraft`, `initialDraft`, `toSaveBody`, paylaşım kuralları,
  `reducePositioning`, `positionsChanged`), `config.ts`, `media-rules.ts`.
- **Mobil:** yığında `interactive=false` → seçici, ⋮ menüsü, Drawer, konumlandırma ve `config` yazımı yok; görünüm ve
  kartlar okunur.
- **KK-73:** korunan dosyalar değişmedi; widget katalogdan gelir (girişçiye backend sunmaz), girişçi ana ekranı ayrı dal.
- **Servisler:** `core/src/services/home/location-view/` (`types`, `query` (`useHomeLocationView`, `useHomeLocationCards`,
  `useHomeLocationMedia`, `homeLocationMediaKey`, `toMediaBlob`), `mutation` (`useSaveHomeLocationView`,
  `useDeleteHomeLocationView`, `useDeleteHomeLocationShare`, `useUploadHomeLocationMedia` (multipart `file`, ilerleme)),
  hepsi `homeContextMiddleware`/`homeContextMutationMiddleware`; mutasyonlar görünüm önbelleğini yeniler.
- **i18n:** `foundation/src/app/locales/{tr,en}/home-location-view.ts` → `dashboard.homeScreen.locationView.*`.
- **Haritalar:** `platform/foundation/CLAUDE.md`, `platform/core/CLAUDE.md`.

## Değişen / eklenen dosyalar
- core (yeni): `src/services/home/location-view/{index,types,query,mutation}.ts`; `CLAUDE.md`.
- foundation (yeni): `views/company/home/home-screen/charts/card-charts.tsx`, `charts/location-view/{index,
  settings-drawer,positioning-layer,location-stage,location-card,stage-media,facility-select}.tsx`,
  `charts/location-view/{geometry,layout-state,config,media-rules,hooks}.ts`, `app/locales/{tr,en}/home-location-view.ts`,
  `specs/home-location-view.spec.tsx`.
- foundation (değişen): `home-screen/{home-chart-card,chart-grid}.tsx`, `home-screen/utils.ts` (`withItemConfig`),
  `charts/index.tsx`, `charts/product/{index,chart-states}.tsx`, `app/locales/{tr,en}/dashboard.ts`, `CLAUDE.md`.

## Sözleşmeden sapma / yorum (teyit gerekir)
1. **Kart boyutu tablosu geçici:** `geometry.ts` `CARD_SIZES` = S 0,22×0,16, M 0,28×0,20, L 0,36×0,26 (tek sabit).
   Backend tablosu farklıysa Direktör eşitler; jest testi değerleri sabitler (birlikte güncellenmeli).
2. **`PUT` yanıtı:** `HomeLocationViewDto` döndüğü varsayıldı (önbelleğe yazılır); dönmezse yalnız invalidate ile yenilenir.
3. **Lisanssız kart:** Drawer ve konumlandırma taslağında `visible=false` yapılır ve kayıtta öyle gider (silinmez, çakışma
   hesabına girmez). Lisans geri gelince kullanıcı yeniden açar.
4. **Varsayılan kartlar:** `DEFAULT` görünümünün kartlarını backend döndürür (ön yüzde ayrı varsayılan yerleşim yok).
5. **`id` tipleri** (`mediaId`, görünüm `id`) sayı varsayıldı.
6. **Paylaşım anahtarının ilk değeri** yalnız kendi paylaşılmış görünümünde açık; paylaşılanı/varsayılanı düzenleyen
   kendi kopyasını `shared=false` ile yazar (isterse açar → uyarılı değiştirme).
7. "Kurum görünümüne dön" yalnız ⋮ menüsünde (onaylı); Drawer'da ayrı düğme yok.

## Doğrulama
- `tsc --noEmit -p platform/core/tsconfig.json` → 0 hata; `-p platform/foundation/tsconfig.json` → yalnız önceden var olan
  `specs/index.spec.tsx(4,18) Cannot find module '../src/app/page'`.
- Değişen/yeni tüm `.ts/.tsx` + iki CLAUDE.md: `prettier --check` temiz; `eslint` 0 hata, 0 uyarı.
- Jest: `home-location-view` 31/31 (geometri 12, Drawer reducer'ı 7, konumlandırma 2, config 4, medya 3, kayıt 1, kart
  yuvaları render 2); `home-location-view` + `home-analysis` + `home-product-charts` + `home-preference-editor` **113/113**.
- Korunan dosyalar `git diff --stat HEAD` → boş (`data-entry-navigation.tsx`, `layouts/dashboard/layout.tsx`,
  `data-entry-redirect.tsx`, `use-is-data-entry.ts`, `views/company/home/{data-entry,components,tabs}/**`,
  `views/company/home/index.tsx`, `core/src/components/dashboard/**`, `esg/src/views/gri/dashboard/**`).
- Tarayıcı denemesi yapılmadı: katalogda `home.locationView` ve uçlar backend gelmeden yok.

## Açık noktalar
- Backend gelince tarayıcı turu: görsel + video (isom MP4) yükleme, ilerleme, ERR590 mesajı, 25 MB üstü; S/M/L ve yer yok
  uyarısı; konumlandırma (yapışma, çakışmada geri dönüş, ok tuşları), farklı widget boyutunda kartların görsele göre
  kaymaması; paylaşım iki kullanıcıyla (uyarı, kaldırma, kurum görünümüne dön); holding + şirket görünümü; mobil 375 px;
  video otomatik oynatma/hareket azaltma.
- Kart yazı ölçeği (`genişlik/48`, 7–18 px) küçük S kartlarda dar kalabilir; gerçek veriyle bakılmalı.
- Medya oranı ilk yüklemede 16:9'dan gerçek orana geçer (oran oturum içinde medya kimliğine göre tutulur).
- dnd-kit'in sürükleme öznitelikleri klavye sensörü varmış gibi `aria-describedby` talimatı ekler; klavye taşıma kendi
  `onKeyDown`'ımızla (%1) yapılır.
- Ön yüz medya önbelleği oturum boyunca tutulur (`staleTime: Infinity`, 10 dk gc); yetki iptali sonraki sayfa
  yüklemesinde etkili olur (backend her istekte denetler).

## Faz 4 — İnceleme düzeltmeleri

Kod incelemesi ve tarayıcı testi bulguları (commit yok; `feature/dashboard` worktree'si).

| # | Madde | Yapılan | Dosyalar |
|---|---|---|---|
| 1 | Gizli kartın boyutu sahne dışına taşıyordu (ERR591; ör. su kartı 0,70 M → gizle → L) | `setSize` artık gizli kartı da `clampRect` ile sahneye kırpar (yer/çakışma aramaz; görünür kart eskisi gibi `placeCard`). Örnek: 0,70 → 0,64 | `layout-state.ts` |
| 2 | Paylaşma hakkını kaybeden sahip gizli anahtarla `shared=true` gönderiyordu (403) | Yeni `draftShared(view)` = `canShare && source==="OWN" && shared`; Drawer taslağı (`initialDraft`) ve Konumu Kaydet (`index.tsx`) aynı kuralı kullanır → hakkı yoksa `shared=false` gider (BE paylaşımı kapatır) | `layout-state.ts`, `index.tsx` |
| 3 | Sahne üstü katmanlar kartları örtüyordu | Konumlandırma ipucu, paylaşım/kart hatası çipleri ve video oynat/duraklat düğmesi sahnenin **dışına**, hemen altındaki ince satıra (`StageFooter`) taşındı: solda paylaşım + kart hatası, sağda ipucu (yalnız konumlandırmada) ve video düğmesi. Satır sahne genişliğinde ve sahneye yapışık; yüksekliği (30 px + 6 px) sahne boyutu hesaplanmadan önce ayrılır, satır yalnız içerik varken (paylaşım, hata, konumlandırma ya da video) çizilir. Video düğmesi `StageVideo`'nun durumunu korumak için portal ile satırdaki yuvaya çizilir. Dar ekranda çipler `…` ile kısalır. Sahnede yalnız medya ve kartlar kaldı | `location-stage.tsx` (`footer` prop'u), `index.tsx` (`StageFooter`, `sharedLabelOf`; `StageBadges` kaldırıldı), `positioning-layer.tsx` (ipucu çipi kaldırıldı), `stage-media.tsx` |
| 4 | Sahne oranı 16:9'dan gerçek orana sıçrıyordu | Ölçülen oran modül düzeyindeki `Map`'te medya kimliğine göre tutulur (`knownAspect`); aynı medya yeniden açılınca (bileşen yeniden bağlansa da) doğru oranla başlar. İlk ölçüm hâlâ bir kez geçiş yapar | `stage-media.tsx`, `index.tsx` |
| 5 | Ölü kod / yorumlar | `CARD_SIZES` yorumu "BE `LocationCardSize` ile aynı" oldu. Lisanssız kartı "gizli olarak koru" yolu kaldırıldı: `initialDraft(view)` artık yalnız GET'teki (lisanslı) kartları olduğu gibi alır (lisans parametresi yok); lisanssız kayıtlı kartları BE `PUT`'ta korur. `!editable` dalına dokunulmadı (zararsız, BE'de `canEdit` hep true) | `geometry.ts`, `layout-state.ts`, `index.tsx`, `settings-drawer.tsx`, `platform/foundation/CLAUDE.md` |

Yeni metin eklenmedi (ipucu mevcut `positioning.hint` anahtarını kullanır); TR/EN `home-location-view.ts` 79/79 anahtar.

### Doğrulama
- `npx tsc --noEmit -p platform/foundation/tsconfig.json` → yalnız önceden var olan `specs/index.spec.tsx(4,18)` hatası.
- `eslint` (location-view klasörü + spec) → 0 hata, 0 uyarı; `prettier --check` (değişen dosyalar + CLAUDE.md) temiz.
- Jest `home-location-view` **34/34** (yeni: hakkını kaybeden sahip `shared=false`; gizli kart L'de kırpılır (0,9 → 0,64/0,74);
  varsayılan su kartı senaryosu (0,70 M → gizle → L → 0,64, `draftIssues` boş); gizli kartta çakışma aranmaz; `initialDraft`
  testi yeni imzaya göre). `home-*` dört dosya **116/116**.
- Korunan dosyalar `git diff --stat HEAD` → 0 satır (`core/src/config/data-entry-navigation.tsx`, `core/src/layouts/dashboard/layout.tsx`,
  `core/src/auth/guard/data-entry-redirect.tsx`, `core/src/auth/authz/use-is-data-entry.ts`, `views/company/home/{data-entry,components,tabs}/**`,
  `views/company/home/index.tsx`, `core/src/components/dashboard/**`, `esg/src/views/gri/dashboard/**`).
- Tarayıcıda yeniden bakılmadı (süren teste karışmamak için): sahne altı satırı (masaüstü + 375 px), video düğmesi, ipucu ve
  aynı medyayı yeniden açınca oranın sıçramaması Direktör'ün tarayıcı turunda teyit edilmeli.

### Açık noktalar
- Oran önbelleği sayfa ömrü boyunca bellektedir; sayfa yenilenince ilk ölçümde bir kez 16:9'dan geçiş olur.
- Video oynatılamazsa (`onError`) satırdaki video yuvası boş kalır (satır yine çizilir; sahne boyutu değişmesin diye).
