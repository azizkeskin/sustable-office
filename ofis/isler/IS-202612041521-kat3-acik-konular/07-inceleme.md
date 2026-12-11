# 07 — Kod İncelemesi: IS-202612041521 kat3-acik-konular

Yazan: Kod İnceleyici · İncelenen:
- `sustable-backend` worktree `is-202612041521`, dal `feature/IS-202612041521-kat3-acik-konular`, taban `d5bdb837`
  (commit'lenmemiş: 7 değişen dosya + yeni `EmissionCalculateOrchestratorDeviationTest.java`)
- `sustable-frontend` worktree `is-202612041521`, aynı dal, taban `802966fdd` (commit'lenmemiş: 1 dosya)

Yöntem: yalnız okuma (diff + çağıran/çağrılan izleme). Testleri ben koşmadım (QA paralel çalışıyor; aynı worktree'de
ikinci bir `mvn` turu çakışırdı). Worktree içeriğinin teslim edilen yamayla birebir aynı olduğu doğrulandı
(`git apply --check -R 05-gelistirme-backend.patch` temiz); geliştiricinin scratch worktree'de aldığı test sonuçları
bu koda aittir. `05-gelistirme-backend.md`'deki "iş worktree'sine uygulanmadı" ifadesi artık geçersiz (Direktör uyguladı).

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | küçük | BE `docs/EMISSION_INPUT_GUIDE_API.md:160-171` | §4 örnek JSON'unda `arg0HasDeviation…arg3HasDeviation` yok; sözleşme "her zaman dolu" diyor. Altındaki paragraf (182-184) alanı anlatıyor, yalnız örnek eksik. Senaryo: örneği kopyalayan FE geliştiricisi alanın çarpım formüllü birimde hiç dönmediğini sanır. | Örneğe dört alanı `false` olarak ekle. İlgili: backend-developer. İsteğe bağlı. |
| B-2 | küçük | BE `Kategori3GirisExcelIntegrationTest.java:684-770` | KK-7 testleri dört 403 rolünü ve `DATA_ENTRY_COMPANY` 200'ünü kapsıyor; `ROLE_DATA_ENTRY_ORGANIZATION` için 200 testi yok (KK-7 "veri girişçisi rolleri izinli" der). Ayrıca yeni testlerde importlar yerine satır içi tam nitelikli adlar (`io.sustable.api.authentication.service.impl.UserDetailsImpl`, `SecurityMockMvcRequestPostProcessors` …) kullanılmış; okunabilirliği düşürüyor. | İsteğe bağlı: organizasyon veri girişçisi için bir 200 testi; tam nitelikli adları import'a çevir. İlgili: backend-developer. |
| B-3 | küçük | BE testler (genel) | Bayraklar `calculate` ve `bulk-excel` yolunda uçtan uca doğrulanıyor; `calculate/save` yanıtı (yönetici doğrudan kayıt ve veri girişçisi `savePending` dönüşü) için ayrı assert yok. Üç yol da aynı `enrichWithDeviations` çağrısından geçtiği için risk düşük. | İsteğe bağlı: mevcut `saveDirect` yardımcılı bir testte dönen DTO'da `isArg0HasDeviation` assert'i. |
| B-4 | küçük | FE `use-emission-table-data.tsx:14-25` | Hook için birim testi yok (rapor da belirtiyor); KK-1…KK-6'nın FE payı yalnız QA'nın elle doğrulamasına dayanıyor. Ayrıca yeni alanlar yalnız yerel `IEmissionListItem`'da; `argNDeviationPercent`/`hasDeviation`'ı zaten taşıyan global `IEmissionList` (`platform/carbon/types/calculation-form.d.ts:76-101`) güncellenmedi. Sözleşme yerel arayüzü söylediği için sapma değil. | İsteğe bağlı: alanları global tipe taşıyıp yereldeki tekrarları sil (ayrı temizlik işi olabilir). İlgili: frontend-developer. |
| B-5 | küçük | dağıtım sırası | FE, BE'den önce yayına çıkarsa `argNHasDeviation` gelmez → `?? false` ile hiçbir alan çipi `warning` olmaz (satır vurgusu ve tooltip çalışır). Hata vermez ama KK-2 geçici olarak sağlanmaz. | Merge/dağıtımda BE önce ya da birlikte. İlgili: Direktör. |
| B-6 | küçük (kapsam dışı, mevcut kod) | BE `EmissionCalculatorController.java:158-160` | `@PreAuthorize` içinde `hasAccessFacility(#companyId, #facilityId)` iki kez yazılı (bu diff'te değişmedi, `ea678db1`'den beri). Zararsız, yalnız tekrar. KK-7 "ifade değişmez" dediği için bu işte dokunulmaması doğru. | Ayrı küçük işte temizlenebilir. |

Kritik ve önemli bulgu yok.

## Özel olarak istenen kontroller

**(a) `hasDeviation` davranışı — birebir aynı.**
- Alan bazlı yol (`EmissionCalculateOrchestrator.java:670-695`): eski kod yerel `hasDeviation` değişkenini dört
  `dev != null && |dev| ≥ eşik` koşulunun OR'u olarak kuruyordu; yeni kod aynı koşulu `exceedsThreshold` ile dört
  bayrağa yazıp OR'luyor. `exceedsThreshold` (:770-772) eski ifadenin harfi harfine aynısı (null kontrolü, `abs`,
  `compareTo ≥ 0`).
- Çarpım formüllü yol (:764): `deviation != null && …` → `exceedsThreshold(deviation, eşik)`; aynı ifade. Alan
  bayraklarına dokunulmuyor (primitive varsayılanı `false`).
- Erken çıkışlar değişmedi: eşik null/≤0 (:597), boş liste (:601), `period == null` (:623), önceki kayıt yok (:641)
  — hepsinde hem satır bayrağı hem alan bayrakları varsayılan `false` kalır.
- Çağıranlar: `calculate` (:454), `calculateAndSave` (:378; `admin-update` ve `savePending` dönüşü de bu DTO'yu
  taşır), `bulk-excel` (`BulkEmissionCalculateService.calculateFromExcel` → `calculate`). Hepsi tek noktadan geçiyor.
- DTO her istekte yeniden üretildiği için bayrakların önceki bir turdan `true` kalma ihtimali yok.

**(b) `EmissionCalculateDetailDto`'nun diğer kullanımları — yanıltıcı `false` üretmiyor.**
- İstemciye yalnız `CompanyEmissionRespDto.emissionList` içinde dönüyor; bu DTO'yu dönen dört uç
  (`/calculate`, `/calculate/save`, `/calculate/bulk-excel`, `/calculate/admin-update`) `enrichWithDeviations`'tan geçer.
- İç kullanımlar (`EmissionRecalculator`, `RecalculatedEmission`, `CompanyUnitConversionService`,
  `EmissionComparatorCalculate2Orchestrator`, `EmissionGhgSourceImportService`, hesap servisleri) DTO'yu serileştirmez
  ve sapma alanlarını okumaz.
- Onay kuyruğu: `PendingEmissionApprovalService` isteği (`EmissionCalculate2Request`) JSON'a yazar, detay DTO'sunu
  değil; liste yanıtı `PendingCompanyEmissionDto` (sapma alanı yok). Saklanan JSON biçimi etkilenmez.
- MapStruct: `CompanyEmissionMapper.toCalculateDto` kaynaklarında (`EmissionCalculateRequest`, `ConsumptionRequest`)
  eş adlı alan yok → hedef eşlenmez, `false` kalır (mevcut `hasDeviation` ile aynı durum); `unmappedTargetPolicy`
  ERROR değil. `toEntity` yönünde `CompanyEmission`'da karşılığı yok.
- JSON adı: Lombok `isArg0HasDeviation()` → `arg0HasDeviation`; sınıfta/DTO'da `NON_DEFAULT` içerme kuralı yok,
  `false` de yazılır (MockMvc testi `isBoolean` ile doğruluyor).

**(c) `enrichWithDeviations` paket görünürlüğü — kabul edilebilir.** Aynı sınıfta `enrichActivityAmounts` zaten
paket görünürlüğünde ve testten çağrılıyor; Javadoc gerekçeyi yazıyor. Sınıf metot güvenliği nedeniyle proxy'li
olsa da çağrılar sınıf içi (`this`) olduğundan davranış değişmez; metotta yetki/transaction anotasyonu yok.

**(d) FE çip rengi — doğru.** `getArgs` her alana `argNHasDeviation ?? false` taşıyor (:47/54/61/68); renk
`!hasActivityAmount && arg.hasDeviation` (:208). Miktar çipi (B-4) `amountHasDeviation && item.hasDeviation`
(:230) değişmedi. Tooltip/uyarı listesi (`deviations`, :238-270) ve satır vurgusu (`result-table-row.tsx`)
dokunulmadı. `rowCount ≥ 2` dalı (yalnız çarpım formüllü birimde dolar — `EmissionExcelConsumptionRows:117`) alan
çiplerini zaten "n satır" çipiyle değiştiriyor; alan bayrağı kuralıyla çakışmıyor. Sapma alanlarını okuyan başka FE
dosyası yok (`index.tsx`, `result-table-row.tsx` yalnız satır `hasDeviation`'ı kullanır); iki diyalog aynı
`CalculationResults` bileşenini paylaşır (KK-6).

**(e) Test ve doküman.**
- Birim testi (10 test) KK-1, KK-2, sınır (%20 → true, %19,99 → false, −%30 → true), KK-3 (iki senaryo), KK-4
  (null ve 0, DB çağrısı yok), önceki kayıt yok, KK-5, çok dönemli istek ve JSON adlarını gerçek assert'lerle
  doğruluyor. Entegrasyon testleri gerçek kaynak + MockMvc ile KK-1/2/4/5/6/8 ve KK-7 rollerini kapsıyor.
  Eksikler küçük (B-2, B-3).
- `docs/GHG_SOURCE_DEVIATION_THRESHOLD_API.md` §4 örnekleri, §5 tablosu, çarpım formülü notu, UI önerisi ve akış
  sözleşmeyle uyumlu; `docs/README.md` indeks satırı güncel. Tek eksik B-1.
- Controller Javadoc'undaki "yıllık veri tek kayıt" maddesinin düzeltilmesi KK kapsamında değil ama doğru:
  `BulkEmissionCalculateService.validateRows` (:245-268) bu kuralı artık uygulamıyor.

## KK karşılığı
| KK | Durum | Not |
|---|---|---|
| KK-1, KK-2 | karşılandı | BE bayrak + FE renk; birim + entegrasyon testi |
| KK-3 | karşılandı | Birim testi (`STOK_` birimi); gerçek birimle entegrasyon testi yok, mantık aynı |
| KK-4 | karşılandı | Erken dönüş; FE `?? false` |
| KK-5 | karşılandı | Çarpım yolunda alan bayraklarına yazılmıyor; FE `!hasActivityAmount` koruması duruyor |
| KK-6 | karşılandı | Tek hook, iki diyalog; BE `bulkPreviewCarriesFieldFlag` |
| KK-7 | karşılandı | `@PreAuthorize` ifadesi diff'te yok; Javadoc gerekçesi eklendi; 5 rol testi |
| KK-8 | karşılandı | Dört `boolean` alan, varsayılan `false`; satır `hasDeviation` = OR |

## Yetki denetimi (backend)
`yetki-denetcisi` kontrol listesi kısa uygulandı; bulgu yok.
1. `@PreAuthorize`: hiçbir ifade değişmedi (controller diff'i yalnız Javadoc); yeni uç yok.
2. Kullanıcı id'leri: yeni id girdisi ya da yeni entity yüklemesi yok. Mevcut kapsam yerinde: kaynak
   `findById(ghgSourceId, companyId)` ile şirket kapsamlı, `validateDataEntryGhgSourceAccess` üç yolda da çağrılıyor,
   `findPreviousEmissionArguments` şirket + tesis + kaynak ile sorgulanıyor.
3. Overload / 4. rol sabiti: değişiklik yok. bulk-excel'deki elle yazılmış rol ifadesi kullanıcı kararıyla (S-2)
   korunuyor ve artık belgeli; testler dört rol için 403'ü sabitliyor.
5. Veri kilidi: yeni yazma ucu yok; `calculateAndSave`'deki `validateNotLocked` dokunulmadı.
6. Soft-delete: yeni entity ya da migration yok. 7. Public uç: yok.
Yeni alanlar yalnız boolean eşik kararıdır; zaten dönen `argNDeviationPercent`'ten türetilir, ek veri sızdırmaz.

## Sonuç
onaylandı — kritik 0, önemli 0, küçük 6 (hepsi isteğe bağlı; B-5 dağıtım sırası notu, B-6 kapsam dışı mevcut kod).
QA raporu (`06-test-raporu.md`) henüz yok; onay, QA'nın testleri iş worktree'sinde yeşil görmesi koşuluna bağlıdır.
