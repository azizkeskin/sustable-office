# 05 — Geliştirme Raporu (backend): IS-202612051706 Ana ekran — Faz 1 (Altyapı)

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend/.claude/worktrees/feature-dashboard`
- **Dal:** `feature/dashboard` (commit yok; değişiklikler çalışma ağacında)
- **Görevler:** G-1

## Yapılanlar

### Veri ve lisans
- `V75__ana_ekran_modul_ve_tercih.sql`: `lkp_module`'e `WATER` ve `TSRS` (yoksa; `localizations` V2 biçiminde,
  sequence önce mevcut en büyük id'ye hizalanır), GRI lisanslı ve TSRS'si olmayan organizasyonlara TSRS,
  `user_dashboard_preference` tablosu (sözleşmedeki kolonlar, `user_id` FK `users`) + tekil kısmi index
  `(user_id, organization_id, COALESCE(company_id,0), scope) WHERE is_deleted = false`, sonda yorum olarak geri
  alma SQL'i (WATER'ın V75 öncesinde var olabileceği ortamlar için uyarıyla). İdempotent (testte iki kez çalıştırıldı).
- `ModuleEnum.TSRS(6L, "TSRS", "TSRS", "esg")`.

### `home` paketi
- Entity `model/home/UserDashboardPreference` (`BaseEntity`, `@SQLRestriction("IS_DELETED = false")`, JSONB
  `content` = `HomePreferenceContent`), `repository/home/UserDashboardPreferenceRepository`.
- `service/home/HomeContextResolver`: `companyId` varsa şirkete erişim + şirketin organizasyonu; yoksa yalnız
  `UserType.ORGANIZATION`, şirketler principal `companies`; lisans = organizasyonun `modules` kümesi
  (`OrganizationRepository.findModulesById`, `CompanyRepository.findOrganizationIdById` eklendi).
- `HomeMetricProvider` arayüzü (`module()`, `definitions()`, `values(HomeMetricQuery)`; Faz 2 için varsayılan
  `chartDefinitions()`), `PerCompanyHomeMetricProvider` (holding: `HomeMetricRawValue.sum` ile Σpay/Σpayda).
- Sağlayıcılar `service/home/metric/`:
  - `CarbonHomeMetricProvider`: `carbon.totalEmission`, `scope1/2/3Emission` (tCO₂e — FE karbon panosu aynı alanı
    dönüşümsüz `tCO2e` gösteriyor, DTO yorumları da tCO2e). Kaynak `CompanyEmissionService.getSumTotalCalculatedEmissionByEmissionCategory`
    (= `getScopeTotalCalculatedEmissionStatisticsByCompany`'nin sarmaladığı sorgu), panoyla aynı raporlama sınırı
    (`ReportingBoundry` eşiği/varsayılan 25 + tesis listesi, yıllık girişler dahil). Toplam = Σkapsam.
  - `WaterHomeMetricProvider`: `water.consumption` (m³ — FE su panosu `m³` etiketli) = `WaterDashboardService.getMonthlyConsumption` toplamı.
  - `EsgHomeMetricProvider` / `TsrsHomeMetricProvider`: `esg|tsrs.reportingProgress` = Σcevaplanan / Σtoplam.
    Pay/payda için `EsgOrchestrator` ve `TsrsOrchestrator`'da `getCategoryCompletionPercentages` ikiye ayrıldı:
    yeni `countCategoryCompletion` (aynı küme/kurallar, `service/shared/CategoryCompletionCount`) + yüzde eşlemesi.
    `/category-completion` davranışı değişmedi (mevcut `*TamamlanmaSayaclari*` testleri tam turda geçti).
- `HomeCatalogService` (lisanslı göstergeler, `defaultOrder` sırası, varsayılan ilk 4), `HomePreferenceService`
  (doğrulama, lisanssız anahtar atma, `TransactionTemplate` ile upsert + tekil index ihlalinde yeniden okuyup güncelleme),
  `HomeKpiService` (yıl, önceki yıl, AMOUNT/COUNT yüzde, PERCENT puan; önceki 0/yoksa `change=null`),
  `HomeOrchestrator`, `controller/home/HomeController` (`/v1/home/catalog`, `GET/PUT /v1/home/preference`, `/v1/home/kpis`).
- Yetki: `@PreAuthorize(HOME_ACCESS)` = `hasAccessCompany(#companyId, true) && READ_ROLES && (#companyId != null || organizasyon rolü)`;
  resolver aynı kuralı servis katmanında tekrarlar (`AccessDeniedException` → 403 `ERR001`).
- Hata kodları (tüm yerel/uzak dallarda en yüksek ERR580 olduğu için): `HOME_QUICK_ACCESS_LIMIT=ERR581`,
  `HOME_KPI_LIMIT=ERR582`, `HOME_INVALID_LAYOUT=ERR583` — ExceptionConstants + EN + TR (`\uXXXX`).
- Belgeler: `docs/HOME_API.md` (yeni), `docs/README.md` indeksi, `AGENTS.md` domain haritasına `home` satırı,
  `docs/architecture/security.md`'ye holding kuralı notu.

### KK eşlemesi
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-5, KK-20 | PUT'ta en fazla 6 tekil ürün, anahtar deseni → `ERR581` | `HomePreferenceService` |
| KK-10, KK-28 | PUT'ta en fazla 4 tekil gösterge, `/kpis`'te en fazla 4 anahtar → `ERR582` | `HomePreferenceService`, `HomeKpiService` |
| KK-11 | Grafik adedine sınır yok; yerleşim (id, x/y/w/h, 6 sütun, h≤40, config≤4 KB) doğrulanır → `ERR583` | `HomePreferenceService` |
| KK-13 | Üç bölümde ayrı `visible` (eksikse `true`) | `HomePreferenceDto` |
| KK-14, KK-25, KK-32 | Kullanıcı + organizasyon + şirket/holding + `HOME` başına tek kayıt, upsert; izolasyon testli | `UserDashboardPreference`, V75, `HomePreferenceService` |
| KK-24 | Listelerin sırası olduğu gibi saklanır ve döner | `HomePreferenceService` |
| KK-7 | `/kpis?period=` seçili yıl + `period-1` + değişim | `HomeKpiService` |
| KK-15, KK-31, KK-38 | Katalog yalnız lisanslı modüller; lisanssız anahtar tercihte/KPI'da atılır; IDOR ve girişçi 403 | `HomeCatalogService`, `HomeContextResolver`, `HomeController` |

## Doğrulama
- `mvn -o -q clean compile -DskipTests` → çıkış 0, hata yok.
- `mvn -o -q spotless:apply` uygulandı; `hata_kodlari.py kontrol ERR581 ERR582 ERR583` → üçü `TAMAM`;
  `LC_ALL=C grep -n '[^ -~]' exception_tr.properties` → boş.
- `mvn -o test -Dtest='Home*'` → `Tests run: 24, Failures: 0, Errors: 0, Skipped: 0` (`HomeControllerIntegrationTest`:
  Tercih 11, Yetki 5, Katalog 2, Göstergeler 5, V75 migration 1). Kapsam: varsayılan tercih, upsert (tek satır),
  başka kullanıcının/holding tercihinin şirket görünümüne gelmemesi, başka şirket companyId'si 403 (4 uç),
  şirket kullanıcısının holding isteği 403, şirket ve organizasyon girişçisi 403, holding tercihi ayrı bağlam,
  7 ürün/5 gösterge/w=7/x+w>6/tekrarlı id/büyük config hataları, lisanssız anahtarın yazmada ve okumada atılması,
  karbon değer + önceki yıl + %25 değişim, holding toplamı, verisiz yıl, TSRS ilerlemesi = orchestrator sayımı,
  ESG analizi yoksa `hasData=false`, V75'in GRI'li organizasyona TSRS eklemesi ve idempotentliği.
- Tam tur (`rm -rf target/test-classes; mvn -o test`, 529 `Running` satırı): `Tests run: 2777, Failures: 0, Errors: 1` —
  tek hata `DataEntryDashboardServiceTest.pendingEntryWinsAndExceedsThreshold` (dalda önceden var olan Jackson 3 port
  eksiği, aşağıda). Düzeltildi; `mvn -o test -Dtest='DataEntryDashboard*'` → `Tests run: 15, Failures: 0, Errors: 0`,
  BUILD SUCCESS. Tam tur düzeltmeden sonra yeniden koşulmadı.

## Sözleşmeden sapma
Proje Yöneticisi onayına sunulur; hiçbiri API biçimini değiştirmez.
1. Karbon kaynağı: `getScopeTotalCalculatedEmissionStatisticsByCompany` yerine onun sarmaladığı aynı DAO sorgusu
   doğrudan çağrıldı (görevde izin verilen "aynı DAO'nun hafif kapsam toplamı"). Neden: sarmalayıcı veri yokken de
   üç kapsamı 0 döndürüyor; `hasData` ayrımı yapılamıyordu. Sınır ve kurallar aynı.
2. Holding reddi `ACCESS_DENIED` `BusinessException` (400) değil, `@PreAuthorize`/`AccessDeniedException` ile **403 `ERR001`**.
3. Sözleşmede kodu yazılmayan durumlar: tekrarlı/geçersiz ürün anahtarı → `ERR581`; PUT'ta tekrarlı gösterge → `ERR582`;
   `/kpis` 4'ten fazla anahtar → `ERR582` (tekrarlar önce birleştirilir); `period` 1900–2999 dışı → mevcut `ERR083`.
4. `HomeMetricProvider`'a Faz 2 için varsayılan `chartDefinitions()` metodu eklendi (Faz 1'de boş; tekil grafik
   kontrolü buna dayanır).
5. Fable bulgu #9 "50 grafik sınırı" sözleşme metniyle çelişiyor ("Grafik adedine sınır yok (KK-11)"); sözleşme
   metni izlendi, sınır **konmadı**. İstenirse tek satırlık değişiklik.

## Açık noktalar
- **Dalda önceden bozuk olan kod düzeltildi (iş kapsamı dışı, onay gerekir):** `feature/dashboard`'daki `259c4734
  veri girişcisi dashboard` commit'i Boot 4'e taşınmamış: `DataEntryDashboardService` `com.fasterxml` `ObjectMapper`
  istiyordu → **uygulama context'i hiç açılmıyordu** (tüm entegrasyon testleri ve backend açılışı düşüyordu);
  `DataEntryDashboardDaoTest` `javax.persistence` import'u test derlemesini kırıyordu; `DataEntryDashboardServiceTest`
  eski `ObjectMapper` ile mock'luyordu. Üçüne `test` dalındaki birebir aynı düzeltme uygulandı (`git diff HEAD test`
  ile aynı fark; merge'de çakışma beklenmez). Ayrı commit olarak alınması önerilir.
- Bilinçli sonuçlar: TSRS ayarı olmayan şirkette varsayılan TSRS_2 standardı kullanıldığı için toplam > 0 olur,
  hiç cevap yoksa `tsrs.reportingProgress` = %0 ve `hasData: true` döner. Karbon toplamı 0 ama kayıt varsa `hasData: true`.
  ESG'de yılın önceliklendirme analizi yoksa `hasData: false`.
- Holding şirket listesi principal'daki `companies`'ten gelir; organizasyona aitliği ayrıca doğrulanmaz (mevcut
  `hasAccessCompany` ile aynı güven modeli).
- Holding KPI maliyeti: şirket × metrik × 2 yıl; ESG/TSRS sayımı şirket başına birkaç sorgu. Ölçüm yapılmadı (Faz 2 riski).
- Dağıtım riski (04'teki enum/geri alma kararı) değişmedi; V75 rollback SQL'i dosya sonunda.
- `yetki-denetcisi` ve Fable incelemesi çalıştırılmadı (Kod İnceleyici adımı).
- Eşzamanlı ilk kayıt yeniden deneme yolu testte tetiklenmedi (gerçek eşzamanlılık gerektirir).

---

# Faz 2a

Yazan: backend-developer · Görev: G-4 · Sözleşme: `04-gorev-dagilimi.md` "# Faz 2 — Ana ekran" (Backend,
Testler, Fable karar tablosu) · Worktree `sustable-backend/.claude/worktrees/feature-dashboard`, dal
`feature/dashboard` (commit yok; değişiklikler çalışma ağacında, Faz 1 commit'i `88caac2c` üzerinde).

## Yapılanlar

### Grafik kataloğu ve toplu uç (Fable #7, #11, #16)
- `HomeChartCatalog` (Spring bean): `HomeChartDefinition(key, Set<ModuleEnum> modules, titleTr, titleEn,
  defaultW, defaultH, minW, minH, multiInstance, holdingSupported, serverData)`; görünürlük
  `modules ∩ context.modules ≠ ∅` ve holding'de `holdingSupported`. Sıra: emissionPerformance,
  sustainabilityTargets, energyWaterPerformance, emissionDistribution (hepsi 3×9, min 2×6, tekil, holding
  destekli, sunucu verili). Faz 1'deki `HomeMetricProvider.chartDefinitions()` kaldırıldı; katalog servisi
  ve tercih süzmesi artık bu bean'i kullanır.
- `HomeChartDefinitionDto`'ya `modules: ModuleEnum[]`; `module` = bağlamdaki ilk lisanslı modül
  (`ModuleEnum` sırasıyla; yalnız WATER lisanslı bağlamda `home.energyWaterPerformance` için `WATER`).
- `GET /v1/home/charts?companyId=&period=&keys=` (`HOME_ACCESS` + `HomeContextResolver`): `period` KPI ile
  aynı doğrulama (ortak `HomePeriod`, `ERR083`), anahtarlar tekilleşir, >20 → `ERR583`, bağlamda görünmeyen /
  `serverData=false` / bilinmeyen anahtar sessizce atlanır, yanıt istenen sırayla. `HomeChartService` +
  grafik başına `HomeChartDataSource` (`service/home/chart/*Chart`).
- `HomeChartDataDto(key, kind, hasData, categories, series[], items[], total, notes[])`, `HomeChartKind`
  (`SERIES`/`DISTRIBUTION`/`PROGRESS`). Kategoriler ISO; başlıklar kullanıcı dilinde; tutar 4, yüzde 2 hane.

### Sunucu grafikleri
- `carbon.emissionPerformance`: `period-4…period` toplam emisyon; kaydı olmayan yıl `null`; holding yıl başına Σ.
- `carbon.emissionDistribution`: kapsam 1/2/3 (sabit sıra) tutar + yüzde + `total`; holding Σ, yüzde toplamdan
  yeniden; toplam 0 ise yüzde `null`; kayıt yoksa `hasData=false`.
- `carbon.sustainabilityTargets`: tüm geçerli hedefler, hedef yılı yakın önce (eşitlikte en son oluşturulan),
  en fazla 10 satır; `key = t-{id}`, `value = percent` = gerçekleşme %, `detail` "baz → hedef", holding'de
  "· şirket adı" (principal'daki şirket adı). Karbon kaydı olmayan yılda satır `value/percent = null`.
- `home.energyWaterPerformance`: 12 ay; `energy` (MWh) yalnız CARBON, `water` (m³) yalnız WATER lisansıyla;
  holding ay başına Σ; yıllık enerji girişi varsa `notes = [ENERGY_MONTHLY_ONLY]`.

### Veri katmanı (`service/home/data/`) ve istek içi bellek
- `HomeRequestMemo`: her `/kpis` ve `/charts` çağrısında bir örnek; `HomeMetricQuery` ve `HomeChartQuery` ile
  taşınır. Bellekte: (şirket, yıl) karbon kapsam toplamları, şirketin raporlama sınırı, (şirket, yıl) su
  aylıkları, (şirketler, yıl) enerji, şirketlerin hedef listesi. KPI isteğinde seçili ve önceki yıl, grafik
  isteğinde dört grafik aynı belleği paylaşır (ör. emisyon serisinin seçili yılı dağılım ve hedeflere tekrar
  sorgu açmaz).
- `CarbonScopeTotals` (Faz 1 karbon sağlayıcısındaki sorgu ve sınır aynen taşındı) + `ScopeTotals`.
- `EnergyConsumption` + `EnergyCdpEmissionRepository.sumEnergyMwhByPeriod(companyIds, periods, months,
  inHouse)`: mevcut formül, `companyId IN`, `period IN`, `month IN ("0","01".."12")`, `GROUP BY period, month`
  — tüm şirketler tek sorgu. KPI = yıllık girişler + 12 ay; seri = aylar. Satır yoksa boş (`hasData=false`).
- `EmissionTargets`: hedef kuralları 1–6 (aşağıda); `DecarbonizationRepository.findByCompanyIdIn` (sayfasız,
  `@SQLRestriction` ile silinmemiş).
- `WaterMonthly`: `WaterDashboardService.getMonthlyConsumption` (şirket, yıl) belleği.

### Hedef gerçekleşme kuralları (kullanıcı onaylı 1–6)
1. `ABSOLUTE_TARGET`, `targetEmission` dolu, `getTotalEmission() > targetEmission`, `basePeriod ≤ yıl ≤
   targetPeriod` (dönem metninin ilk 4 hanesi yıl; çözülemeyen hedef atlanır). Yoğunluk hedefleri atlanır.
2. Gerçekleşen = seçili yılda hedefte bazı > 0 olan kapsamların toplamı (`CarbonScopeTotals`); kayıt yoksa `null`.
3. % = (baz − gerçekleşen) / (baz − hedef) × 100, BigDecimal, kırpılmaz.
4. KPI `carbon.targetAchievement`: şirket başına hedef yılı en yakın (eşitlikte en son oluşturulan, sonra büyük
   id) hedef; holding Σ(baz − gerçekleşen) / Σ(baz − hedef) (verisi olan şirketler). `HomeMetricRawValue.ratio(BigDecimal,
   BigDecimal)` eklendi. Önceki yıl aynı kuralla.
5. Grafik: tüm geçerli hedefler. 6. Sayfasız `findByCompanyIdIn`.

### KPI'lar ve tercih
- `carbon.targetAchievement` (PERCENT, UP, 2), `carbon.energyConsumption` (AMOUNT MWh, DOWN, 6),
  `water.footprint` (AMOUNT m³, DOWN, 7; "Su Ayak İzi (mavi + gri)" = Σ(blueWaterAmount + totalGrayWater));
  sıra: totalEmission 1, targetAchievement 2, esg 3, water.consumption 4, tsrs 5, energy 6, footprint 7.
  `CarbonHomeMetricProvider` artık `HomeMetricProvider`'ı doğrudan uygular (kapsam/hedef şirket şirket bellekten,
  enerji tek sorgu).
- `quickAccess.products`: GET varsayılanı `null`; PUT'ta `null`/alan yok → `null` saklanır, `[]` → `[]`.
- `charts.items` varsayılanı: bağlamda görünen sunucu grafikleri katalog sırasıyla, `id = default-{n}`,
  `x = (i%2)×3`, `y = (i/2)×9`, `w=3`, `h=9`. Kayıtlı tercihe dokunulmaz.

### Belgeler
- `docs/HOME_API.md`: gösterge seti/sırası, grafik kataloğu, `/charts` ucu (örnek, alanlar, grafik
  ayrıntıları), `null` ürün, varsayılan yerleşim, hata kodları, iş kuralları 7–10, UI notları.
- `docs/README.md` indeks satırı; `AGENTS.md` domain haritası `home` satırı.

## Değişen dosyalar
Yollar `src/main/java/io/sustable/api/` altına göre.
- Yeni: `service/home/{HomeChartCatalog,HomeChartService,HomeChartDataSource,HomeChartQuery,HomeRequestMemo,HomePeriod}.java`,
  `service/home/chart/{ChartText,EmissionPerformanceChart,EmissionDistributionChart,SustainabilityTargetsChart,EnergyWaterPerformanceChart}.java`,
  `service/home/data/{CarbonScopeTotals,ScopeTotals,EnergyConsumption,EmissionTargets,WaterMonthly}.java`,
  `dto/home/{HomeChartDataDto,HomeChartKind}.java`.
- Değişen: `controller/home/HomeController.java`, `dto/home/{HomeChartDefinitionDto,HomePreferenceDto}.java`,
  `service/home/{HomeCatalogService,HomeChartDefinition,HomeContext,HomeContextResolver,HomeKpiService,HomeMetricProvider,HomeMetricQuery,HomeMetricRawValue,HomeOrchestrator,HomePreferenceService}.java`,
  `service/home/metric/{Carbon,Water,Esg,Tsrs}HomeMetricProvider.java`,
  `repository/cdp/EnergyCdpEmissionRepository.java`, `repository/decarbonization/DecarbonizationRepository.java`.
- Test: `src/test/java/io/sustable/api/controller/home/HomeControllerIntegrationTest.java`.
- Belge: `docs/HOME_API.md`, `docs/README.md`, `AGENTS.md`.
- Migration ve hata kodu eklenmedi.

## Doğrulama
- `mvn -o -q spotless:apply` + `mvn -o -q -DskipTests compile` / `test-compile` → çıkış 0, çıktı yok.
- `mvn -o test -Dtest='Home*'` → `Tests run: 40, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS
  (Tercih 14, Yetki 7, Katalog 2, Göstergeler 5, Grafikler: emisyon 4, enerji ve su 3, Hedef gerçekleşmesi 4,
  V75 1). İlk koşuda tek hata testin kendi beklentisindeydi (holding 2025 toplamı 25 olmalıydı, 20 yazılmıştı);
  düzeltildi.
- Tam tur `mvn -o test` (532 test sınıfı) → `Tests run: 2793, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS.
- Kapsanan test maddeleri (sözleşme listesi): `/charts` IDOR (başka şirket 403, şirket kullanıcısının holding
  isteği 403), şirket ve organizasyon girişçisi 403, `ESG_COMPANY`/`TSRS_COMPANY` paydaş tipleri için beş uçta
  403, bilinmeyen/lisanssız anahtar atlanır ve sıra korunur, yalnız WATER organizasyonunda katalogda tek grafik
  (`module=WATER`, `modules=[CARBON,WATER]`) + yalnız `water` serisi + varsayılan yerleşim (0,0,3,9), holding
  emisyon serisi / dağılım yüzdesi / enerji ayı = şirket toplamları, hedef kuralları (mutlak, yoğunluk atlanır,
  baz yılı sonrası atlanır, baz ≤ hedef atlanır, verisiz yıl KPI `hasData=false` ve satır `null`, çok hedefte
  en yakın + en yeni seçimi, %250 kırpılmaz, holding oranı 10/15 = %66,67), PROGRESS 10 satır, `water.footprint`,
  enerji KPI'sı (yıllık giriş dahil 180) + verisiz yıl, iki CDP türüne eşli kalemin bir kez sayılması,
  `ENERGY_MONTHLY_ONLY` notu, varsayılan KPI sırası (iki organizasyon), varsayılan grafik yerleşimi,
  `quickAccess.products` `null`/`[]` ayrımı, tekil grafiğin ikinci örneği `ERR583`, `/charts` 21 anahtar `ERR583`
  ve geçersiz yıl `ERR083`. Faz 1 testleri yeni sıra/varsayılanlara göre güncellendi.
- Holding performansı ölçülmedi (sözleşme gereği entegrasyon testinde değil). Sorgu sayısı: `/charts` holding'de
  N şirket için karbon N × 5 yıl + N raporlama sınırı (dağılım ve hedefler bellekten), hedefler 1, enerji 1,
  su N; `/kpis` dört varsayılan göstergede karbon N × 2 yıl (toplam ve hedef paylaşır), hedef 1, ESG N × 2 × birkaç.

## Sözleşmeden sapma / yorum (ön yüz için önemli olanlar işaretli)
1. **[ön yüz] `/charts` > 20 anahtar → `ERR583` (`HOME_INVALID_LAYOUT`).** Sözleşme sınırı koyuyor ama kodunu
   belirtmiyor, yeni hata kodu da istemiyor; en yakın mevcut kod seçildi (mesajı yerleşimden söz ediyor).
2. **[ön yüz] Hedef grafiği `hasData`:** geçerli hedef varsa `true`; satırlardan bazıları (ya da hepsi) karbon
   kaydı olmadığı için `value = percent = null` dönebilir → satırda "Veri yok". Geçerli hedef yoksa `false`.
   Şirket görünümünde `detail` yalnız "baz → hedef"; şirket adı yalnız holding'de eklenir. Hedef adı boşsa
   başlık "Hedef {yıl}" / "Target {yıl}".
3. **[ön yüz] `ENERGY_MONTHLY_ONLY` her zaman değil, yalnız o yıl yıllık enerji girişi varsa** (yani aylık seride
   gerçekten görünmeyen veri varsa) döner. Enerji serisi yoksa (CARBON lisanssız) not da yok.
4. **[ön yüz] Varsayılan grafik `id`'leri `default-1…default-4`.** Ön yüz yeni örnek eklerken bu kimliklerle
   çakışmayan id üretmeli (desen `^[A-Za-z0-9-]{1,40}$`).
5. **[ön yüz] PUT'ta `quickAccess` bölümü ya da `products` alanı gönderilmezse `null` (varsayılan) saklanır**
   (Faz 1'de `[]` idi). Kullanıcı tüm ürünleri kaldırdıysa `[]` gönderilmeli.
6. Enerji "kurum içi ve dışı" birlikte toplanır (sözleşme "(in-house ve outside)"). Yerel referans veride 8 sabit
   yakma step4'ü her iki türe de aynı birimle eşli; toplamada bunlar iki kez sayılmasın diye kayıt kurum içi
   eşlemesiyle bir kez sayılır. Sorgu, mevcut CDP sorgusu gibi raporlama sınırı/tesis süzmesi uygulamaz.
7. `HomeContext`'e `companyNames` (principal'dan) eklendi — yalnız hedef satırı açıklaması için.
8. Faz 1'de eklenen `HomeMetricProvider.chartDefinitions()` kaldırıldı (katalog ayrı bean); `HomeMetricQuery`'ye
   `memo` alanı eklendi. API biçimi değişmedi.
9. Grafik DTO'suna `holdingSupported`/`serverData` alanları **eklenmedi** (sözleşme yalnız `modules` istiyor;
   2a'daki dört grafiğin hepsi sunucu verili ve holding destekli). 2b'de istemci grafikleri gelince gerekecek.

## Açık noktalar
- **Enerji kapsamı İş Birimi'ne sorulmalı:** "Enerji Tüketimi" göstergesi kurum içi + kurum dışı toplam mı,
  yoksa yalnız kurum içi (GRI 302-1) mi olmalı? Kurum dışı türde iş seyahati, çalışan ulaşımı, kiralanan
  varlıklar, buhar/ısı gibi kalemler var. Yalnız kurum içi istenirse sorgu koşulunda tek satırlık değişiklik.
- `water.footprint` tanımı (mavi + gri) İş Birimi doğrulaması bekliyor (sözleşmedeki risk; başlıkta tanım yazılı).
- Yoğunluk hedefleri, kritik riskler, yenilenebilir oranı, emisyon yoğunluğu, EMS atık sözleşme gereği ertelendi.
- Holding toplam yükleme süresi tarayıcıda ölçülmeli (bütçe 3 sn); en pahalı kısım N × 5 karbon sorgusu.
- `yetki-denetcisi` ve Fable kod incelemesi çalıştırılmadı (Kod İnceleyici adımı). Yeni uç Faz 1 ile aynı
  `HOME_ACCESS` + `HomeContextResolver` desenini kullanır; veri kaynakları yalnız bağlamın şirket listesini okur.
- Faz 1 raporundaki "tam tur düzeltmeden sonra yeniden koşulmadı" notu bu turla kapandı (2793 test, 0 hata).

## Düzeltme turu 1 (Fable incelemesi + yetki denetimi)
1. **`ENERGY_MONTHLY_ONLY` yalnız yıllık girişte:** kod zaten notu `hasData`'dan bağımsız, o yıl yıllık (`month = "0"`)
   enerji kaydı varsa ekliyordu; Javadoc ve `docs/HOME_API.md` açıkça yazıldı. Yeni test `yearlyOnlyEnergy`: yalnız
   yıllık girişi (40 MWh) olan şirkette grafik `hasData=false`, ay değerleri `null`, `notes=[ENERGY_MONTHLY_ONLY]`;
   KPI 40.
2. **Gruplu CDP sorgusu ile mevcut servisin tutarlılığı:** yeni test `consistentWithCdpService` aynı fikstürde
   `EnergyCdpEmissionService.calculateEnergyEmissionCdp` ile kurum içi (191 = çift eşli 180 + yalnız kurum içi 11) ve
   kurum dışı (187 = çift eşli 180 + yalnız kurum dışı 7) toplamlarını alır; KPI = 191 + 187 − 180 = 198 ve aylık
   seride yalnız kurum dışına (Mart 7) ve yalnız kurum içine (Nisan 11) eşli kalemler görünür. Tekilleştirme bozulsa
   378, yalnız kurum içi sayılsa 191 çıkar; test ikisini de yakalar. Test yardımcıları `freeStep4`, `cdpUnit`,
   `cdpMapping` olarak ayrıldı.
3. **`/home/charts` 20 anahtar sınırı:** `ERR583` (yerleşim mesajı) kaldırıldı. `/kpis` sınır aşımını sessizce
   kırpmıyor, hata veriyor; tutarlılık için yine hata, ama grafiğe özel kod olmadığından genel
   `REQUEST_PARAMETER_INVALID` (`ERR601`, "keys parametresinin değeri geçersiz: 21 > 20"). Tekrarlar önce birleşir
   (20 farklı + tekrar geçer; testli). Yeni hata kodu yok. `docs/HOME_API.md` parametre ve hata tablosu güncellendi.
4. **Enerji tanımı değişmedi (kurum içi + dışı).** Sorguya `ce.cdpType in :cdpTypes` koşulu eklendi; sayılan türler
   tek yerde: `src/main/java/io/sustable/api/service/home/data/EnergyConsumption.java` →
   `CDP_TYPES = EnumSet.of(EnergyCdpType.IN_HOUSE, EnergyCdpType.OUTSIDE)`. Yalnız kurum içi için bu satır
   `EnumSet.of(EnergyCdpType.IN_HOUSE)` olur (çift eşleme koşulu o durumda etkisizdir). Değişince
   `consistentWithCdpService` ve enerji test beklentileri güncellenmeli.

Değişen dosyalar: `repository/cdp/EnergyCdpEmissionRepository.java`, `service/home/data/EnergyConsumption.java`,
`service/home/HomeChartService.java`, `service/home/chart/EnergyWaterPerformanceChart.java` (Javadoc),
`HomeControllerIntegrationTest.java`, `docs/HOME_API.md`.

Doğrulama: `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests test-compile` → temiz; `mvn -o test -Dtest='Home*'` →
`Tests run: 42, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS. Tam tur bu turda yeniden koşulmadı (değişiklik
`home` paketi ve CDP repository'sindeki yeni metotla sınırlı; mevcut `calculateEnergyEmissionCdp` değişmedi).
Backend `spring-boot:run` süreci durdurulmadı; değişikliklerin görünmesi için yeniden başlatılmalı.

---

# Faz 2b

Yazan: Backend Developer · Tarih: 2026-12-05 · Worktree: `sustable-backend/.claude/worktrees/feature-dashboard`
(dal `feature/dashboard`, taban `5936b40b`; commit yok). Sözleşme: `04-gorev-dagilimi.md` "Faz 2b — Backend".

## Yapılanlar

- **Rol kısıtı (`requiredRoles`):** `HomeChartDefinition`'a `Set<String> requiredRoles` eklendi (boş = `HOME_ACCESS`
  rollerinin tümü). `visibleIn` mevcut kurala (lisanslı modül, holding'de `holdingSupported`) ek olarak kısıt
  doluysa principal rolleriyle kesişim ister.
- **Bağlam rolleri:** `HomeContext`'e `Set<String> roles` (son bileşen). `HomeContextResolver`
  `SecurityContextHolder`'daki `Authentication.getAuthorities()`'ten doldurur; istek parametresi kullanılmaz.
  Biçim koddan doğrulandı: `UserDetailsImpl.build()` yetkiyi `RoleType.name() + "_" + UserType.name()` olarak
  üretiyor (ör. `ROLE_ADMIN` + `COMPANY` → `ROLE_ADMIN_COMPANY`); `hasAnyRole(...)` aynı değerlere bakıyor. Test
  fabrikası (`SustableUserSecurityContextFactory`) aynı birleştirmeyi yapıyor.
- **DTO:** `HomeChartDefinitionDto`'ya `serverData: boolean` (son alan).
- **Katalog:** `HomeChartCatalog`'a 35 `client(key, module, titleTr, titleEn, w, h, roles)` tanımı;
  `serverData=false`, `holdingSupported=false`, `multiInstance=false`, `minW=2`, `minH=6` (`min(MIN, w/h)`).
  Sıra: 4 sunucu grafiği → carbon (3) → water (7) → GRI (8) → EMS (7) → PCAF (10). Modüller `ModuleEnum`
  adlarıyla doğrulandı (`CARBON`, `WATER`, `GRI`, `EMS`, `PCAF`).
  - GRI rolleri `GRI_ROLES = {ROLE_ADMIN_ORGANIZATION, ROLE_ADMIN_COMPANY, ROLE_USER_COMPANY}`; yanında
    `SustableConstants.USER_ROLES` ile aynı küme olduğunu ve `/dashboard/report`, `/esg/prioritization-analysis/chart`
    uçlarının bunu istediğini söyleyen yorum var (iki uçtaki `@PreAuthorize` koddan doğrulandı).
  - **Başlıklar:** carbon/water widget **kartında görünen** başlık (core widget'ın `TileCard title` anahtarı →
    `foundation/src/app/locales/{tr,en}/dashboard.ts` üst düzey anahtarlar); EMS/PCAF `ems.dashboard.widgets.*`,
    `pcaf.dashboard.widgets.*`; GRI `/dashboard/report` rapor tanımlarının başlığı (`V2__reference_data.sql`
    `dashboard_report` satırları, identifier eşlemesi widget dosyalarından), öncelik matrisi
    `gri.esgPriorityChartHeader` ("Önceliklendirme Matrisi" / "Prioritization Matrix").
  - **Boyutlar:** sekmelerin `defaultLayout` değerleri; `esg.griPrioritization` 6×12 (sözleşme).
- **Davranış (kod değişmeden doğrulandı ve testlendi):** `GET /home/charts` `serverData=false` anahtarı atlıyor
  (`HomeChartService`); `PUT /home/preference` bağlam kataloğunda olmayan anahtarı düşürüyor (`dropUnlicensed`) →
  holding'de ürün grafiği ve yetkisiz rolde GRI grafiği kaydedilmiyor; varsayılan yerleşim yalnız `serverData`
  grafiklerinden (`HomePreferenceService.defaultCharts`).
- **Belgeler:** `docs/HOME_API.md` (Faz 2b girişi, `serverData` alanı ve örnek, görünürlük kuralları — holding'de
  yok, GRI rol kısıtı —, 35 ürün grafiği tablosu boyutlarıyla, varsayılan yerleşim notu, `PUT` anahtar kuralı,
  `/home/charts` ürün anahtarını atlar); `AGENTS.md` domain haritası `home` satırı; `docs/README.md` indeks satırı.

## Değişen dosyalar

`src/main/java/io/sustable/api/`:
- `service/home/HomeChartDefinition.java` — `requiredRoles`, `visibleIn`, `toDto` (`serverData`)
- `service/home/HomeContext.java` — `roles`
- `service/home/HomeContextResolver.java` — principal yetkilerinden `roles()`
- `service/home/HomeChartCatalog.java` — `GRI_ROLES`, `ALL_ROLES`, 35 ürün grafiği, `client(...)`
- `dto/home/HomeChartDefinitionDto.java` — `serverData`

Test: `src/test/java/io/sustable/api/controller/home/HomeControllerIntegrationTest.java`
- Fikstür: Organizasyon E (EMS + PCAF) + Şirket E.
- Güncellenen: `Katalog.licensedOnly` (denetçi, ORG_1: 4 sunucu + 3 karbon ürün grafiği, GRI yok; `serverData`,
  ürün grafiği başlık/boyut/min), `EnergyAndWater.waterOnly` (sunucu grafiği süzgeçli tam eşleşme + 8 grafik),
  `Tercih.defaultPreference` (yalnız açıklama: ürün grafikleri varsayılanda yok — beklenti zaten 4 sunucu grafiği).
- Yeni `@Nested Ürün grafikleri` (7 test): şirket yöneticisi tam sıra (sunucu + carbon + water + GRI) ve
  `serverData=true` süzgeci, GRI matrisi 6×12, mavi su 6; EMS+PCAF lisansı (yalnız 17 ürün grafiği, varsayılan
  `charts.items` boş, ısı haritası h=14); holding (yalnız 4 sunucu grafiği, `PUT` ürün anahtarlarını düşürür, aynı
  kullanıcı şirket görünümünde görür); şirket yöneticisi `PUT` GRI dahil ürün anahtarlarını kabul eder;
  `ROLE_USER_ORGANIZATION` ve `ROLE_AUDITOR_COMPANY` (şirket C) katalogda GRI yok + `PUT`'ta GRI düşer;
  `/home/charts` ürün anahtarlarını atlar.

Belgeler: `docs/HOME_API.md`, `docs/README.md`, `AGENTS.md`.

## Doğrulama

- `mvn -o -q spotless:apply -DspotlessFiles=…` (değişen 6 Java dosyası) → temiz.
- `mvn -o -q -DskipTests compile` → temiz (çıktı yok).
- `mvn -o test -Dtest='Home*'` →
  `Ürün grafikleri: Tests run: 7, Failures: 0` … `Tests run: 51, Failures: 0, Errors: 0, Skipped: 0`, **BUILD SUCCESS**
  (önceki 42 + 7 yeni + `HomeKpiServiceTest` 2). İlk koşuda `waterOnly` eski tam eşleşme nedeniyle düştü; beklenti
  güncellendi.
- Tam test turu koşulmadı (Direktör'de). `spring-boot:run` sürecine dokunulmadı; yeni katalog için yeniden
  başlatılması gerekir.

## Sözleşmeden sapma / yorum

- Sapma yok. Yorum gerektirenler:
  - **Carbon başlıkları kart başlığından:** sekmenin widget kütüphanesi adı ("Aylık Emisyonlar", "Tesis Ağacı")
    yerine kartta görünen başlık alındı ("Aylık Emisyon Değerleri", "Tesis Bazlı Emisyon Değerleri"). Water'da da
    kart başlıkları ("Yıllık **Toplam** Kirletici Yük", "Yıllık **Toplam** Gri Su Ayak İzi"). İstenirse tek satırda
    değişir.
  - **`water.monthlyBlueWater` 6×10:** sekmenin `defaultLayout`'u 6, widget kütüphanesi tanımı 3 diyor;
    sözleşmeye göre `defaultLayout` alındı.
  - **GRI başlıkları:** `esg.totalEmployedCount` (identifier `TOTAL_EMPLOYED_COUNT_3`) için
    `DashboardReportInitializer` iki dilde de yanlışlıkla "Çalışan Yaş Dağılımları" yazıyor; DB referans verisi
    (`V2`) "Çalışan Ortalama Eğitim ve Performans" / "Average Employee Education and Performance". Katalogda DB
    başlığı kullanıldı (widget'ın bugün gösterdiği; initializer'ın `@EventListener`'ı yorumda, çalışmıyor).
    Initializer'daki ölü metin bu işin kapsamı dışında bırakıldı.

## Açık noktalar

1. `GRI_ROLES` `SustableConstants.USER_ROLES` ifadesinden türetilmiyor (sözleşme kararı); `USER_ROLES` değişirse
   katalogdaki küme elle güncellenmeli (yorumda yazılı).
2. Tesis kısıtlı kullanıcı ürün grafiklerinde şirket genelini görür (sözleşmedeki açık nokta; değişmedi).
3. Holding toplamı için organizasyon uçları ayrı iş (sözleşmedeki açık nokta).

## Faz 2b — Direktör ekleri (inceleme sonrası)
- Fable 2b #3 / yetki denetimi önerisi: `HomeChartCatalogTest` — `GRI_ROLES`, `SustableConstants.USER_ROLES`
  ifadesindeki rollerle aynı küme.
- Fable 2b #4: `ROLE_AUDITOR_ORGANIZATION` (şirket görünümü, GRI yok) ve `ROLE_USER_COMPANY` (GRI var) testleri.
- `Home*` 54/54. Tam tur (düzeltmelerden önce): 2804 test, 0 hata.

---

# Faz 3 — Detaylı Analiz (backend)

Yazan: Backend Developer · Tarih: 2026-12-05 · Worktree `sustable-backend/.claude/worktrees/feature-dashboard`
(dal `feature/dashboard`, taban `98fb175f`; commit yok). Sözleşme: `04-gorev-dagilimi.md` "Faz 3 — Backend" (sürüm 2).

## Yapılanlar

### Veri katmanı (F#1, F#2, F#4; KK-47)
- **Karbon:** `CompanyEmissionDao.getSumTotalCalculatedEmissionByEmissionCategory`'nin gövdesi özel
  `sumCalculatedEmissionByCategory(..., groups)` kurucusuna taşındı (biyokütle kuralı, `month in ("0","01".."12")`,
  `emissionImportant` eşiği, sınır tesisleri, girişçi süzmesi aynen). KPI yolu `groups = []` ile aynı HQL'i üretir;
  yeni `getSumTotalCalculatedEmissionByCategoryGrouped(..., List<CategorySumGroup>)` yalnız `group by` dönem/ay(/tesis)
  ekler (`CompanyEmissionService` geçişi). Analizde şirket başına bir sorgu; sınır `CarbonScopeTotals.boundary(memo, şirket)`
  (yeni public `Boundary` kaydı + `includes(tesis)`).
- **Enerji:** `EnergyCdpEmissionRepository.sumEnergyMwhByCompanyFacilityPeriod` — mevcut sorgunun ikizi, aynı
  formül/tekilleştirme, `group by companyId, facilityId, period, month`; tüm şirketler tek sorgu, şirket serisi Java'da.
  `EnergyConsumption.CDP_TYPES` public yapıldı (tek tanım).
- **Su:** `WaterFootprintEmissionRepository.sumByCompanyFacilityPeriodMonth` (şirket × tesis × yıl × ay; tüketim, gri,
  mavi). Ayı boş/0/1–12 dışı kayıt `yyyy-A` kovasına (F#14).
- **GRI/TSRS:** `countCategoryCompletion` şirket × yıl, istek belleğinde tekil; çağrı sayısı doğrulamada ≤ 40 (F#21).

### Analiz paketi `service/home/analysis/` (KK-40…KK-48)
- `AnalysisMetricSource` + kaynaklar `CarbonAnalysisSource` (toplam, kapsam 1/2/3), `EnergyAnalysisSource`,
  `WaterAnalysisSource`, `ReportingProgressAnalysisSource`; ham sonuç `AnalysisSourceData` (seri → kova → ham değer,
  sınır dışı seriler).
- `AnalysisBuckets` (temel kovalar `yyyy-MM` / `yyyy-A` / `yyyy`; ay → çeyrek → yıl), `AnalysisAggregator`: yoğun
  kategoriler, `yyyy-A` yalnız veri varsa son sütun + `ANNUAL_ENTRIES_SEPARATE`, toplamlar ham değerden ve en sonda
  yuvarlama (tutar 4, yüzde/pay 2), pay = satır/genel × 100, genel 0/null iken pay null, verisiz seride total null,
  yüzde metrikte hücre/toplam Σpay/Σpayda ve total/share null (F#11, F#15).
- `AnalysisCatalog` (sabit sıra, lisans süzmesi), `AnalysisMetricDefinition` (`chartTypes`, `showRowTotal`, istek dili
  `SystemLanguage.getUserLoginLanguage()`), `AnalysisArea` (CARBON, WATER, GRI, TSRS).
- `AnalysisAccess` (KK-52, F#7–F#9): girişçi rolü olan (karma dahil) → 403; seçilebilir şirketler = principal şirketlerinden
  bağlam organizasyonundakiler (DB, `CompanyRepository.findAnalysisCompanies`); tesisin şirketi DB'den
  (`FacilityRepository.findAnalysisFacilitiesBy{CompanyIds,Ids}`), şirket seçilebilir + `getUserFacilities(şirket)`
  üyeliği (şirket başına bir kez, memo).
- `AnalysisRequestValidator`: ERR584 (metrik/kırılım/tesis desteği, eksik alan), ERR585 (2000…bu yıl+1, tek yıl, ≤ 5 yıl,
  from ≤ to), ERR586 (seri 1…20, yüzdede şirket × yıl ≤ 40), 403 (şirket/tesis).
- `HomeAnalysisService`: katalog (`facilityComparisonAvailable` = yetkili tesis var mı), tesisler, sorgu, export.
  `AnalysisExcelWriter` (KK-51): POI, sayısal hücreler, başlık + seri + toplam satırı, Toplam/Pay % (yüzdede yok), özet
  sayfası (metrik, birim, alan, karşılaştırma, dönem, kırılım, seçim, genel toplam, notlar + sınır dışı tesisler, tarih),
  istek dili; dosya `detayli-analiz-<metrik>-<yıl>.xlsx`.
- Tesis karşılaştırması: seri adı `"Şirket / Tesis"`, `companyName` ayrı; her zaman `FACILITY_SELECTION_TOTAL`;
  karbonda sınır listesi dışındaki tesis `outOfBoundary: true` (F#3).

### Kayıtlı filtreler (KK-49, KK-50, IK-4; F#6, F#10, F#17)
- Migration `V75_1__ana_ekran_analiz_filtresi.sql`: `home_analysis_filter` (`is_deleted`/`is_default` NOT NULL DEFAULT
  FALSE, `content` JSONB, `content_version`), tekil kısmi index'ler `(user_id, organization_id, lower(name)) WHERE
  is_deleted = FALSE` ve `(user_id, organization_id) WHERE is_default AND is_deleted = FALSE`; geri alma SQL'i yorumda.
- Entity `model/home/HomeAnalysisFilter` (`@SQLRestriction`, `BaseEntity`), `repository/home/HomeAnalysisFilterRepository`
  (toplu `clearDefault`).
- `HomeAnalysisFilterService`: liste (ada göre; her filtre ayıklanır: erişimi kalmayan şirket/tesis düşer → `adjusted`,
  kurallar geçmezse → `invalid`), oluştur (ad 1–100 kırpılmış, ≤ 50 → ERR588, ad tekrarı `Locale.ROOT` → ERR587,
  içerik ≤ 16 KB + analiz kuralları + alan uyumu), güncelle (ad ve/veya içerik), soft-delete (varsayılanlık kapanır),
  varsayılan yap (toplu kaldır + hedef, `DataIntegrityViolationException`'da bir kez yeniden dene), varsayılanı kaldır.
  Tekil index ihlali → ERR587.

### Controller ve hata kodları
- `HomeAnalysisController` `/v1/home/analysis`: `GET catalog`, `GET facilities`, `POST query`, `POST export`,
  `GET/POST filters`, `PUT/DELETE filters/{id}`, `PUT/DELETE filters/{id}/default`; hepsi `?companyId=` +
  `HomeController.HOME_ACCESS`. Başkasının filtresi controller içi `@ExceptionHandler` ile 404.
- ERR584–ERR589 (`ExceptionConstants` + EN + TR `\uXXXX`; `hata_kodlari.py kontrol` → altısı TAMAM, TR dosyasında ASCII
  dışı satır yok).

### Testler
- `controller/home/HomeAnalysisControllerIntegrationTest` (24): Karbon 6 (şirket × ay + yıllık sütun + pay; YEAR =
  MONTH satırı = `/home/kpis` şirket ve holding; çeyrek + kapsam 2; tesis × ay, boş tesisli kayıt hariç, sınır dışı tesis,
  şirkete göre farklı eşik (%25 / %5); verisiz yıl; Excel hücreleri = query sonucu + özet + dosya adı), Enerji ve su 2
  (enerji şirket/tesis + KPI eşitliği; su tüketim/ayak izi/ayı boş kayıt/tesis), Yüzde 2 (TSRS Σpay/Σpayda, total/share
  null; 9 şirket × 5 yıl ERR586; aylık ve tesis ERR584), Katalog ve doğrulama 2 (lisanslı alan/metrik sırası, tesis listesi;
  lisanssız/bilinmeyen metrik, dönem ve seri sınırları), Yetki 5 (IDOR: başka şirket, başka şirketin tesisi + kendi
  companyId, olmayan tesis, bağlam şirketi, holding isteği, facilities/filters; tesis kısıtlı denetçi; ORGANIZATION
  AUDITOR tesis karşılaştırması kapalı; girişçi ve karma rollü girişçi tüm uçlarda 403), Kayıtlı filtreler 7 (CRUD + silinen
  adın yeniden kullanımı, tek varsayılan/değiştirme/kaldırma/silinen varsayılan, ad tekrarı büyük/küçük harf + PUT,
  51. filtre ERR588, geçersiz ad, içerik kuralları/alan/16 KB/yetkisiz şirket 403, başkasının filtresi 404 ×4,
  `adjusted`/`invalid`, holding ve şirket görünümünde aynı liste).
- `service/home/analysis/HomeAnalysisAggregatorTest` (5 birim): kovalar, yuvarlama/pay/yıllık sütun, genel toplam 0,
  yüzde toplamları, Excel kategori başlıkları.
- Test desteği: `WithSustableUser`'a `extraRoles` (karma rol) ve `facilityIds` (principal tesisleri) eklendi; varsayılanlar
  eski davranışı korur.

### Doküman
`docs/HOME_ANALYSIS_API.md` (uçlar, istek/yanıt örnekleri, metrik tablosu, hata kodları, iş kuralları, UI notları),
`docs/README.md` indeks satırı, `AGENTS.md` `home` satırı, `docs/architecture/security.md` tesis yetkisi notu.

## Değişen / eklenen dosyalar
Yollar `src/main/java/io/sustable/api/` altına göre.
- Yeni: `controller/home/HomeAnalysisController.java`; `dto/home/analysis/{AnalysisAreaDto,AnalysisCatalogDto,
  AnalysisChartType,AnalysisCompanyDto,AnalysisCompareBy,AnalysisFacilityDto,AnalysisFilterContent,AnalysisFilterDto,
  AnalysisFilterRequest,AnalysisMetricDto,AnalysisRequest,AnalysisResultDto,AnalysisSeriesDto}.java`;
  `model/home/HomeAnalysisFilter.java`; `repository/home/HomeAnalysisFilterRepository.java`;
  `service/home/analysis/{AnalysisAccess,AnalysisAggregator,AnalysisArea,AnalysisBuckets,AnalysisCatalog,AnalysisContext,
  AnalysisExcelWriter,AnalysisFilterNotFoundException,AnalysisMetricDefinition,AnalysisMetricSource,AnalysisRequestValidator,
  AnalysisSourceData,AnalysisSourceQuery,CarbonAnalysisSource,EnergyAnalysisSource,HomeAnalysisFilterService,
  HomeAnalysisService,ReportingProgressAnalysisSource,WaterAnalysisSource}.java`;
  `src/main/resources/db/migration/common/V75_1__ana_ekran_analiz_filtresi.sql`.
- Değişen: `dao/CompanyEmissionDao.java`, `service/calculator/CompanyEmissionService.java`,
  `service/home/data/{CarbonScopeTotals,EnergyConsumption}.java`, `repository/cdp/EnergyCdpEmissionRepository.java`,
  `repository/water/WaterFootprintEmissionRepository.java`, `repository/organization/{CompanyRepository,FacilityRepository}.java`,
  `core/exception/ExceptionConstants.java`, `messages/exception{,_tr}.properties`.
- Test: `controller/home/HomeAnalysisControllerIntegrationTest.java` (yeni), `service/home/analysis/HomeAnalysisAggregatorTest.java`
  (yeni), `support/{WithSustableUser,SustableUserSecurityContextFactory}.java`.
- Belge: `docs/HOME_ANALYSIS_API.md` (yeni), `docs/README.md`, `AGENTS.md`, `docs/architecture/security.md`.

## Doğrulama
- `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests compile` → temiz (çıktı yok).
- `mvn -o test -Dtest='Home*'` → `Tests run: 83, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS (Faz 2/2b'nin 54
  testi değişmeden geçti + 24 entegrasyon + 5 birim).
- Tam tur `mvn -o test` → `Tests run: 2836, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS
  (`scratchpad/be_full_faz3.log`). İlk tam tur, koşu sırasında `target/classes` dışarıdan (IDE/çalışan süreç) yeniden
  derlendiği için `PostgresFunctionContributor not found` ile context açılışında düştü (1253 hata, kodla ilgisiz); hiçbir
  dosyaya dokunmadan yeniden koşulan tur temiz.
- İlk Faz 3 koşusundaki iki hata düzeltildi: `AnalysisFilterContent` JSONB için `Serializable` olmalı (hypersistence);
  su sorgusunda `fk()` seçimi Hibernate 7'de `ClassCastException` veriyordu → `e.company.id` / `e.facility.id`.

## Sözleşmeden sapma / yorum
1. **ERR589 eklendi (404):** sözleşme başkasının filtresi için 404 istiyor ama kod vermiyor; proje genel işleyicisi
   `BusinessException`'ı 400'e çevirdiğinden `AnalysisFilterNotFoundException` + controller içi `@ExceptionHandler`
   → 404 `ERR589` "Kayıtlı filtre bulunamadı."
2. **Boş seri:** COMPANY'de boş `companyIds`, FACILITY'de boş `facilityIds` → ERR586 (seri sınırı 1…20 ile aynı kod).
3. **Filtre adı geçersiz** (boş / > 100) ve **içerik > 16 KB** → ERR584 (ayrı kod yok). `PUT` gövdesinde ad ve içerik
   ikisi de yoksa ERR584. Filtre içeriğinde yetkisiz şirket/tesis 403.
4. Filtre `area`: `null`/`"ALL"` ya da metriğin alanı olmalı; farklı alan ERR584.
5. `invalid` filtrede `isDefault` saklandığı gibi döner; sunucu varsayılanı kaldırmaz, FE uygulamaz (dokümanda yazılı).
6. Enerji ve suda `outOfBoundary` hep `false` (KPI'larında raporlama sınırı yok); yalnız karbon emisyon metrikleri.
7. Excel toplam satırında Pay % hücresi boş; yüzde metriğin genel toplamı yalnız özet sayfasında.
8. Seçilebilir şirketler ada göre (TR collator) sıralı; tesisler şirket adı + tesis adı.
9. Delete yanıtı `body: null`; varsayılan uçları güncel filtreyi döner (sözleşme yanıt biçimi vermiyordu).

## Açık noktalar
- Holding performansı ölçülmedi: N şirket için karbon N sorgu (+ N sınır okuması), enerji ve su tek sorgu, tesis yetkisi
  şirket başına bir `getUserFacilities`, GRI/TSRS şirket × yıl sayımı (≤ 40). Bütçe (3 sn) tarayıcıda ölçülmeli.
- Varsayılan değişiminde ve ad tekrarında eşzamanlılık yeniden deneme yolu testte tetiklenmedi (gerçek eşzamanlılık ister).
- Mevcut (dokunulmamış) risk: `WaterDashboardService.getMonthlyConsumption` `periodMonth` boş satırda sıralamada NPE
  verebilir; analiz bu satırları `yyyy-A`'ya koyar, ana ekran su KPI'sı ise düşebilir. Üretimde böyle satır olup
  olmadığı doğrulanmadı.
- `yetki-denetcisi` ve Fable kod incelemesi çalıştırılmadı (Kod İnceleyici adımı).
- `spring-boot:run` sürecine dokunulmadı; yeni uçlar ve `V75_1` için yeniden başlatılmalı.

## İnceleme düzeltmeleri

Fable kod incelemesi (#6–#10) ve yetki denetimi (#1–#4) bulguları. Dosyalar `service/home/analysis/` altında.

| Bulgu | Yapılan | Test |
|---|---|---|
| Fable #6 — süpervizörde şirket başına `getUserFacilities`; katalogda 1+N sorgu; `/facilities` tekrarı | `AnalysisAccess` artık `getUserFacilities` çağırmıyor; aynı kural istek belleğinde bir `FacilityScope` ile uygulanıyor: `ROLE_ADMIN`/`ROLE_USER` → şirketin tüm tesisleri (satır zaten şirketiyle birlikte DB'den gelir), diğer roller → principal tesisleri (bellekte). Katalog `facilityComparisonAvailable` yeni `hasAnyFacility` ile en fazla bir `exists` sorgusu (`FacilityRepository.existsByCompany_IdIn` / `existsByIdInAndCompany_IdIn`; tesissiz kısıtlı kullanıcıda sorgusuz). `/facilities` tek `findAnalysisFacilitiesByCompanyIds` sorgusu + bellekte süzme. | `HomeAnalysisAccessTest`: süpervizör/kısıtlı/tesissiz kullanıcıda sorgu sayıları, `getUserFacilities` hiç çağrılmıyor; mevcut katalog, `facilityRestricted`, `organizationAuditor` entegrasyon testleri değişmeden geçti |
| Fable #7 + yetki #4 — `list`'te aynı filtre için `findAnalysisFacilitiesByIds` iki kez | Tesis satırları istek belleğinde (`FacilityRowsKey`; DB'de olmayan id de "yok" olarak saklanır). `list` bütün FACILITY filtrelerinin tesislerini `preloadFacilities` ile tek sorguda yükler; ayıklama ve doğrulama (`requireFacilities`) bellekten okur. Yeni id gelirse yalnız eksikler sorgulanır. | `HomeAnalysisAccessTest.facilityRowsLoadedOnce`, `onlyMissingRowsQueried`; `HomeAnalysisFilterServiceTest.listPreloadsFacilitiesOnce` (tek önyükleme, sonra ayıklama); entegrasyon `normalizedSeries` (iki tesis filtresi, biri erişilemeyen tesisli) |
| Fable #8 — `carbon.totalEmission` toplamı KPI kapsamından ayrışabilir | `CarbonAnalysisSource.CATEGORIES`: toplam = kapsam 1/2/3 kategori kümelerinin birleşimi (KPI `ScopeTotals.total()` ile aynı), kapsam metrikleri kendi kümesi; satırlar her metrikte bu kümeyle süzülüyor. | `HomeAnalysisCarbonCategoriesTest`: toplam = birleşim, kapsam kümeleri, anahtarlar tanımlarla aynı; `EmissionCategory`'deki her değerin bir kapsamda olduğu (bugün 48/48) |
| Fable #9 — varsayılan atamada ikinci tekil index ihlali 500 | İkinci `DataIntegrityViolationException` → `BusinessException(ERR584)` (yeni kod eklenmedi; log `warn`). | `HomeAnalysisFilterServiceTest.setDefaultTwiceConflicting` (ERR584, iki deneme), `setDefaultRetriesOnce` (ilk ihlalden sonra başarı) |
| Fable #10 — yüzde metrikte Excel özetinde çok yıllı "Genel toplam" | Özet sayfasında yüzde metrik + `yearFrom != yearTo` ise "Genel toplam" satırı yazılmıyor; tek yılda ve tutar metriklerinde aynen. `query` yanıtı değişmedi. | `HomeAnalysisExcelWriterTest.percentGrandTotal` |
| Yetki #2 — filtre kaydında kullanılmayan seri listesi | `HomeAnalysisFilterService.normalized`: FACILITY'de `companyIds=[]`, COMPANY'de `facilityIds=[]`; kayıtta (`content`) ve okumada (`toDto`) aynı. | `HomeAnalysisFilterServiceTest.normalized`, `listPreloadsFacilitiesOnce`; entegrasyon `normalizedSeries` (DB'de `companyIds` = `[]`, eski kayıttaki tesis listesi okumada boş, `adjusted` etkilenmiyor), `sanitize` güncellendi |
| Yetki #3 — Excel'de formül enjeksiyonu | Doğrulandı: POI `setCellValue(String)` metin hücresi (`t="s"`) yazar, Excel açarken formül olarak yorumlamaz; ancak kullanıcı hücreyi düzenleyip onaylarsa ya da CSV'ye aktarırsa yorumlanabilir. Bu yüzden `=`, `+`, `-`, `@`, sekme, satır başıyla başlayan metin değerlerine Excel'in `'` öneki stili (`quotePrefix`) veriliyor; görünen değer değişmiyor. Sabit etiketler ayrı `label` yardımcısıyla yazılıyor. | `HomeAnalysisExcelWriterTest.formulaLikeText`: hücre tipi STRING, değer aynen, riskli adda `quotePrefixed`, düz adda değil; özet "Seçim" satırı da korunuyor |
| Yetki #1 (kabul) — doküman | `docs/HOME_ANALYSIS_API.md`: Yetkiler bölümüne "Bilinçli kabuller" (tesis kısıtlı kullanıcı şirket karşılaştırmasında şirket geneli toplamı görür — Faz 2a Y3; filtre sahipliği 404 `ERR589`, 403 değil); hata tablosunda ERR589 ve ERR584 açıklaması; normalleşme, varsayılan çakışması, Excel genel toplam ve `quotePrefix` notları; toplam emisyonun kapsam birleşimi. | — |

Doğrulama:
- `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests compile` → temiz.
- `mvn -o test -Dtest='Home*'` → `Tests run: 97, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS (önceki 83 + 13 yeni
  birim + 1 yeni entegrasyon).
- Tam tur bu turda koşulmadı. `spring-boot:run` sürecine dokunulmadı.

Not: Açık noktalar'daki "tesis yetkisi şirket başına bir `getUserFacilities`" maddesi bu turla kapandı.

---

# Faz 4 — Lokasyon Görünümü (backend)

Worktree `sustable-backend/.claude/worktrees/feature-dashboard` (dal `feature/dashboard`); commit/push yok,
`spring-boot:run` sürecine dokunulmadı. Kapsam: `04-gorev-dagilimi.md` sürüm 2 Faz 4 backend (US-7 KK-60…KK-72,
IK-5, IK-6, IK-7, KK-73). API: `docs/HOME_LOCATION_VIEW_API.md`.

## Yapılanlar

| Konu | Yapılan | KK |
|---|---|---|
| Şema | `V75_2__ana_ekran_lokasyon_gorunumu.sql`: `home_location_media` (org, tesis, yükleyen, `company_document` FK, tür, içerik türü, boyut, gösterim adı) ve `home_location_view` (org, tesis, sahip, `shared`, medya FK, `content` JSONB, `content_version`). Tekil kısmi index'ler: sahip+org+tesis (silinmemiş), org+tesis (`shared` ve silinmemiş); medya index'i. Geri alma yorumu var. Entity'ler `@SQLRestriction("IS_DELETED = false")`. | KK-72, KK-71 |
| Katalog | `HomeChartCatalog.LOCATION_VIEW = "home.locationView"` (CARBON + WATER, holding'de de var, `serverData=false` (veriyi ön yüz `/home/location-view` uçlarından çeker), varsayılan 6×10, en az 4×8, tüm okuma rolleri). Faz 1/2 katalog testleri güncellendi. Birden çok örnek `config.facilityId` ile tercihte saklanıyor (testli). | KK-60 |
| Erişim | `LocationAccess`: Faz 3 `AnalysisAccess` bağlamı (girişçi 403, şirket/holding bağlamı), tesis `requireFacilities` ile (şirketi DB'den; süpervizör tüm tesisler, diğerleri principal tesisleri); şirket bağlamında tesis o şirkete ait olmalı; `facilityId` zorunlu (eksikse 400 ERR602). `canShare` = `ROLE_ADMIN_ORGANIZATION` ya da `ROLE_ADMIN_COMPANY`. | KK-61, KK-73, KK-71 |
| Görünüm | `GET/PUT/DELETE /home/location-view`, `DELETE /shared`. Öncelik OWN > SHARED > DEFAULT; paylaşılanı izleyen kaydedince kendi kopyası; paylaşırken eski kurum görünümü kapatılıp flush edilir, tekil index ihlali ERR593; `ownerName` JPQL ile (silinmiş kullanıcıda `null`). Yanıtta `sharedAvailable`, `canEdit`, `canShare`. | KK-69, KK-71, KK-72, IK-5 |
| Yerleşim | `LocationLayout`: S 0.22×0.16, M 0.28×0.20, L 0.36×0.26 (`LocationCardSize`, dokümanda tablo); [0,1] sınırı, görünür kart çakışması (0.001 tolerans), tekrar/bilinmeyen anahtar ERR591; lisanssız anahtar atlanır; varsayılan kartlar toplam emisyon (0.02,0.02), enerji (0.02,0.78), su tüketimi (0.70,0.02), hepsi M. | KK-64, KK-65, KK-67, KK-68, IK-6, IK-7 |
| Medya | `POST /media`: Tika içerik algılama + `ftyp` ana marka kuralı (`isom/iso2/iso5/iso6/mp41/mp42/avc1/dash/M4V `; MOV `qt  `, SVG, HTML, GIF red), boş/25 MB üstü ERR590; `MaxUploadSizeExceededException` yalnız medya ucunda ERR590 (`RestExceptionHandler`); depolama adı UUID, gösterim adı kırpılır (≤120); `DocumentType.LOCATION_MEDIA`, `IFileStoreUtil` mp4 içerik türü. `GET /media/{id}`: ETag + `If-None-Match` → 304 (içerik okunmadan), `X-Content-Type-Options: nosniff`, `Cache-Control: no-cache, private`. Temizlik: başvurulmayan medya + doküman soft-delete, dosya depodan silinir. | KK-62 |
| Kartlar | `GET /cards?facilityId&year`: lisanslı 7 metrik (toplam, kapsam 1/2/3, enerji, su tüketimi, su ayak izi), seçili + önceki yıl, değişim `HomeKpiService.compare` ile; Faz 3 kaynakları `AnalysisSourceQuery.facility(...)` ile tesis filtreli (karbon: sınır ∩ seçili tesis; enerji/su yeni `...ForFacilities` sorguları). Sınır dışı tesiste emisyon metriklerinde `OUT_OF_BOUNDARY`. Analiz sonuçları değişmedi (Faz 3 testleri aynen geçti). | KK-64, KK-70 |
| Hata kodları | ERR590 (medya), ERR591 (yerleşim), ERR593 (eşzamanlı yazım), ERR594 (404); EN + TR (`\uXXXX`), `hata_kodlari.py kontrol` TAMAM. ERR592 kullanılmadı. | — |
| P6Spy | `spy.properties`: `excludebinary=true`. Değerlendirme: `FileStore` IDENTITY kimlikli olduğundan batch yok, `filter` kapalı olduğundan `exclude` etkisiz, select'lerde ikili parametre yok; bytea büyük olasılıkla loglanmıyordu, ancak P6Spy ikili parametreyi hex yazdığı için koruma olarak eklendi. | — |
| Doküman | Yeni `docs/HOME_LOCATION_VIEW_API.md` (7 uç, örnekler, boyut/metrik/varsayılan kart tabloları, hata kodları, UI notları); `docs/HOME_API.md` katalog sırası + Lokasyon bölümü; `docs/README.md` indeks satırı; `AGENTS.md` home satırı. | — |

## Değişen / eklenen dosyalar

Yollar `src/main/java/io/sustable/api/` altına göredir (aksi belirtilmedikçe).

- Yeni: `controller/home/HomeLocationViewController`; `service/home/location/{LocationAccess, HomeLocationViewService,
  HomeLocationMediaService, HomeLocationCardService, LocationLayout, LocationMetricCatalog, LocationMediaDetector,
  LocationNotFoundException}`; `model/home/{HomeLocationView, HomeLocationMedia, HomeLocationViewContent}`;
  `repository/home/{HomeLocationViewRepository, HomeLocationMediaRepository}`; `dto/home/location/*` (10 sınıf);
  `src/main/resources/db/migration/common/V75_2__ana_ekran_lokasyon_gorunumu.sql`; `docs/HOME_LOCATION_VIEW_API.md`.
- Değişen: `core/exception/{ExceptionConstants, RestExceptionHandler}`, `messages/exception{,_tr}.properties`,
  `dto/enums/DocumentType`, `util/IFileStoreUtil`, `service/home/{HomeChartCatalog, HomeKpiService, HomePeriod}`,
  `service/home/analysis/{AnalysisSourceQuery, CarbonAnalysisSource, EnergyAnalysisSource, WaterAnalysisSource}`,
  `repository/cdp/EnergyCdpEmissionRepository`, `repository/water/WaterFootprintEmissionRepository`,
  `src/main/resources/spy.properties`, `docs/{HOME_API.md, README.md}`, `AGENTS.md`.
- Testler: yeni `controller/home/HomeLocationViewControllerIntegrationTest` (18), `service/home/location/
  {HomeLocationMediaDetectorTest (14), HomeLocationLayoutTest (6), HomeLocationViewServiceTest (2), LocationMediaSamples}`;
  güncellenen `HomeControllerIntegrationTest` (katalog sırası/sayısı).

## Doğrulama

- `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests compile` → temiz.
- `mvn -o test -Dtest='Home*'` → `Tests run: 137, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS (Faz 3 sonu 97 + 40 yeni).
- Tam tur (`/tmp/claude-1000/s/079381758538/scratchpad/be_full_faz4.log`) → `Tests run: 2890, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS.
- Entegrasyon testi kapsamı: girişçi/karma rol 403 (KK-73), IDOR (başka organizasyonun tesisi/medyası), tesis kısıtlı
  denetçi; DEFAULT kartları, öncelik ve kopya, paylaşım yaşam döngüsü (değiştirme, kaldırma, sahibi silinen kullanıcı),
  ERR591 doğrulamaları, lisanssız anahtar atlama, tercihte çoklu örnek; yükleme + sunum + ETag/304 + başlıklar, tür ve
  boyut reddi, çok parçalı sınır eşlemesi, medya görünürlüğü, temizlik; kart değerleri, `/home/analysis/query`
  (FACILITY + YEAR) ile birebir eşitlik, sınır dışı tesis, lisans ve yıl doğrulaması.

## Sözleşmeden sapma / yorum

1. **Medya görünürlüğü:** sözleşme kendi/paylaşılan görünümü sayar; yükleyen kendi yüklediği (henüz görünüme
   bağlanmamış) medyayı da görür — Drawer önizlemesi için gerekli. Aynı kural `PUT`'taki `mediaId` için de geçerli.
2. **Medya hata kodları:** geçersiz/görülemeyen `mediaId` ve başka organizasyonun medyası 404 ERR594; medyanın
   tesisine yetki yoksa 403. Medya ucu `facilityId` almaz (tesis medyadan çözülür).
3. **`canEdit`** her zaman `true` (denetçi dahil herkes kişisel görünümünü kaydedebilir); **`sharedAvailable`** =
   kullanıcının kendisininki dışında kurum görünümü var mı (`SHARED`'da hep `true`).
4. **Sahibin kendi paylaştığı görünümü silmesi** paylaşımı da kaldırır; `PUT`'ta `shared: null` = `false`.
5. **Lisans:** lisanssız anahtar `PUT`'ta sessizce atlanır, `GET`'te süzülür; katalogda olmayan anahtar ERR591.
6. **Video:** izinli markada `video/x-m4v` algılansa da kabul; bütün videolar `video/mp4` olarak saklanır/sunulur.
7. **Temizlik:** görünüm kaydı/silinmesinde bırakılan medya ve kullanıcının o tesisteki başvurulmayan yüklemeleri
   silinir. Dosya silme commit sonrasına ertelenmedi (Database deposunda işlemle birlikte geri alınır; S3/Local'de
   işlem geri dönerse dosya kaybolabilir — kayıt yine de silinmiş olacağından pratik etkisi yok denecek kadar az).
8. **`/cards`** bütün lisanslı metriklerin değerini döner (yalnız görünümdeki kartlar değil).
9. **ERR590 eşlemesi** (`MaxUploadSizeExceededException`) yalnız medya URI'sinde; diğer uçlarda eski davranış.
   `RestExceptionHandler` (core) `HomeLocationViewController` sabitine başvuruyor (katman notu).

## Açık noktalar

- `yetki-denetcisi` ve Fable incelemesi bu turda çalıştırılmadı (Direktör çağırır).
- Dağıtım: proxy/ingress gövde sınırı ≥ 30 MB olmalı; `application-local.yml` çok parçalı sınırı 5 MB (yerelde video
  yüklemesi ERR590 ile döner), dev/default 100 MB.
- Medya indirmede tamamı belleğe alınıyor, Range desteği yok (25 MB sınırıyla kabul edildi).
- Sürüm kilidi yok; son yazan kazanır (sözleşmeyle uyumlu).

## Faz 4 — İnceleme düzeltmeleri

Kod incelemesi, `yetki-denetcisi` ve tarayıcı testi bulguları. Worktree aynı, commit yok, çalışan sunucuya
dokunulmadı. Yollar `src/main/java/io/sustable/api/` altına göredir. Bu bölüm yukarıdaki "Sözleşmeden sapma"
maddeleri 2, 5 ve 7'nin yerini alır.

| # | Bulgu | Yapılan | Dosyalar |
|---|---|---|---|
| 1 | Kendi (paylaşılmamış) görünümü olan yetkili, başkasının kurum görünümü varken `shared=true` kaydedince ERR593 | Önce kırmızı entegrasyon testi yazıldı (ERR593 ile düştü). Kök neden: `own` önce `shared=true` yapılıyor, ardından `findShared` JPQL'inin otomatik flush'ı eski paylaşım kapanmadan UPDATE'i yazıp `ux_home_location_view_shared` index'ini ihlal ediyordu. `save` artık bütün okumaları (kendi, kurum görünümü) varlıkları değiştirmeden önce yapıyor; eski kurum görünümü kapatılıp flush ediliyor, `own` ondan sonra değiştirilip yazılıyor. Gerçek eşzamanlı yazımda ERR593 sürüyor. | `service/home/location/HomeLocationViewService` |
| 2 | Medya GET'te tesis yetkisi yoksa 403, medya yoksa 404 → id varlığı sızıyor | `authorize`'da tesis kapsamının `AccessDeniedException`'ı 404 `ERR594`'e çevrildi (şirket görünümünde başka şirketin tesisi dahil). Bağlam ve veri girişçisi hâlâ 403. | `HomeLocationMediaService` |
| 3 | Dosya silme işlem içinde | Kayıtlar işlem içinde soft-delete; dosya `TransactionSynchronization.afterCommit`'te siliniyor (işlem yoksa hemen). `afterCommit`'te biten işleme katılmamak için silme `REQUIRES_NEW` `TransactionTemplate` ile yapılıyor (Database deposunda `@Modifying` silme ayrıca commit edilmeli). Bilinen sınır (dokümanda): yüklemede dosya depoya kayıtlardan önce yazılır; yükleme işlemi geri dönerse S3/yerel depoda sahipsiz nesne kalabilir. | `HomeLocationMediaService` |
| 4 | PUT'ta lisanssız kartlar siliniyordu | `LocationLayout.keepUnlicensed`: düzenlenen görünümde (kendi, yoksa kurum görünümü — kopya oluşurken de) bulunan ve kullanıcının şu an lisansı olmayan kartlar kayıtta önceki halleriyle korunur (gövdede gelmese de; çakışma denetimine katılmaz); yanıtta yine süzülür. Gövdedeki lisanssız kart eskisi gibi yok sayılır. | `LocationLayout`, `HomeLocationViewService` |
| 5 | `clearContentByPathAndFileName` yorumu "NULL'a çeker" diyordu | Yorum gerçeğe uyduruldu (satırı kalıcı siler); aynı yanlış ifade `DatabaseFileStoreUtil` javadoc'u ve log mesajında da düzeltildi. | `repository/FileStoreRepository`, `util/DatabaseFileStoreUtil` |
| 6 | Paylaşma hakkını kaybeden sahip | Doğrulandı, kod değişmedi: `shared=false` için `canShare` aranmıyor; sahibin kendi kurum görünümü paylaşımdan çıkıyor (200), `shared=true` 403. Entegrasyon testi eklendi, dokümana satır yazıldı. | test, doküman |

Testler:
- `HomeLocationViewControllerIntegrationTest`: yeni `shareTakeoverWithExistingOwnView` (madde 1; düzeltmeden
  önce 400 ERR593 ile kırmızı, sonra yeşil; DB'de tesis için tek kurum görünümü B'ninki, A'nınki `shared=false`),
  yeni `ownerWithoutSharePermission` (madde 6); `visibility` güncellendi (denetçinin yetkisiz tesis medyası ve
  olmayan medya ikisi de 404 ERR594, şirket görünümünde başka şirketin medyası 404); `unlicensedKeysSkipped`
  genişletildi (kayıttaki lisanssız kart PUT sonrası önceki konum/boyutuyla DB'de, yanıtta yok).
- Yeni `service/home/location/HomeLocationMediaServiceTest` (3): commit'ten önce silinmez / `afterCommit`'te
  silinir, geri dönüşte silinmez, işlem yoksa hemen silinir.
- `HomeLocationLayoutTest`: yeni `keepUnlicensed`.
- Doküman: `docs/HOME_LOCATION_VIEW_API.md` (yetki notu, `shared=false` satırı, lisanssız kart koruma, paylaşım
  devralma, medya görme kuralı 404, hata tablosu, temizlik ve bilinen sınır).
- Rapor düzeltmesi: Faz 4 katalog satırındaki `serverData=true` → `serverData=false` (kod ve `docs/HOME_API.md`
  ile uyumlu).

Doğrulama:
- `mvn -o -q -DskipTests compile` → temiz.
- `mvn -o test -Dtest='Home*'` → `Tests run: 143, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS (137 + 6 yeni).
- Tam tur (`/tmp/claude-1000/s/079381758538/scratchpad/full.log`) → `Tests run: 2896, Failures: 0, Errors: 0, Skipped: 0`, BUILD SUCCESS.

Açık nokta: yükleme geri dönüşünde sahipsiz nesne (madde 3, bilinen sınır). `yetki-denetcisi` bu turdan sonra
yeniden çalıştırılmadı (Direktör çağırır).
