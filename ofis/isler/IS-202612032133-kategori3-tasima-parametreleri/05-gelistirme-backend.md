# 05 — Geliştirme Raporu (backend): IS-202612032133 Kategori 3 taşıma parametreleri

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend` → `sustable-backend/.claude/worktrees/is-202612032133`
- **Dal:** `feature/IS-202612032133-kategori3-tasima-parametreleri` (yerel `develmaster`'dan; commit yok)
- **Görevler:** G-1, G-2, G-3, G-4, G-5

## Yapılanlar

Yollar `src/main/java/io/sustable/api/` altına göredir; testler `src/test/java/io/sustable/api/` altında.

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-2, KK-5, KK-37, KK-38 | 482 kopya step4 (3.1/3.2: 120 + 120 WTT; 3.3: 1 + 1 WTT, yeni step2/step3 "Otobüs (Servis)") CSV'den Java veri migration'ıyla yüklenir. Ağaç ön koşulu (step1 tam bir tane, step4 kodu henüz yok) ve kategori sayıları tutmazsa migration hata verir (R-1). WTT bağı yalnız yeni kopyalara kurulur; mevcut birimlerin WTT bağı değişmez. `data_init_history` ile bir kez çalışır. | `init/migration/migrations/carbon/transportation/_2025/Kategori3GirisKopyaMigration`, `init/TrailingArgumentDataInitializerService`, `init/util/EmissionInitializerUtil` (ARG_3 sütunları), CSV `resources/data/corporateEmissionData/indirectEmissions/transportationEmissions/inputCopies/defra_2025_kategori3_giris_kopyalari.csv`, `db/migration/common/V54_4__kategori3_giris_kopyalari.sql`; test `init/migration/Kategori3GirisKopya{Csv,MigrationIntegration}Test` |
| KK-3, KK-4, KK-9, KK-36 | Kopya faktörleri kaynak satırla aynı; hesap mevcut çarpım formülüyle yapılır (2025: 2,1987 / WTT 0,5204; servis 8,0396 / 2,0980). 2024 döneminde en geç başlayan sabit seçilir. | test `Kategori3GirisKopyaMigrationIntegrationTest` |
| KK-6, KK-35 | Mevcut tek alanlı birimler, "Otobüs (Genel)" ve "Özel > Servis" dokunulmadan kalır; doğrulama Excel'inde tek alanlı kayıt bugünkü birim/faaliyet/referansla yazılır. | test `Kategori3GirisExcelIntegrationTest.verificationExcel`, `copiesSitNextToExistingUnits` |
| KK-7, KK-8, KK-28, KK-29, KK-30 | `GET /emission/data/step4` yanıtına `identifier`, `inputKind`, `methodNote`, `arg0Help…arg3Help` eklendi (metinler 03-tasarim E-2'den, kullanıcı dilinde). | `service/calculator/input/EmissionInputGuide`, `calculator/dto/LocalizationUnitDto`; test `step4ResponseCarriesGuide`, `shuttleStep4Response` |
| KK-10, KK-11 | Şablon: Dönem'den sonra birimin her alanı (G…, genişlik 18) + "Açıklama" (genişlik 40); alan başlıklarına yardım, E'ye yöntem notu, Dönem ve Açıklama'ya ek yorum. Bütün birimler için geçerli (4 alanlı birimlerdeki "Açıklama" çakışması da düzeldi). | `service/ghgsource/EmissionGhgSourceService.emissionImportTemplate`; test `freightTemplateLayout`, `shuttleTemplateAndImport` |
| KK-12, KK-13, KK-25, KK-26, KK-27, KK-34 | İki okuma yolu tek sınıfı kullanır. Çarpım formüllü çok alanlı birimde aynı dönemdeki ≥ 2 satır `arg0 = Σ(satır çarpımı)`, diğer alanlar `1`, `rowCount = n` olarak saklanır; `STOK_`, kaçak gaz dolumu, atık su arıtma ve Tanap için alan alan toplama sürer. Açıklamalar tekrarsız, `", "` ile birleşir. | `service/calculator/input/{EmissionInputRules,EmissionExcelConsumptionRows}`, `service/calculator/{EmissionGhgSourceImportService,BulkEmissionCalculateService}`; test `EmissionExcelConsumptionRowsTest`, `freightImportSumsRowProducts`, `shuttleTemplateAndImport` (34.650) |
| KK-14 | Bulk önizleme `activityAmount = 2000`, `rowCount = 2`, açıklama tüm satırlardan; `calculate/save` aynı değeri yazar (`ConsumptionRequest.rowCount` eklendi). | `BulkEmissionCalculateService`, `calculator/dto/request/ConsumptionRequest`; test `bulkPreviewAndSave` |
| KK-15 | Ekran doğrulaması FE'de; backend `calculate/save` ve admin-update'te mevcut doğrulamayla kalır. | — |
| KK-16 | Negatif değer satır bazında, toplamadan önce `ERR064`; sıfır kabul. | `EmissionExcelConsumptionRows`; test `negativeValueRejected`, birim testi |
| KK-17 (S-PY-1) | Tüm alanlar ve açıklama boşsa satır hatasız atlanır; kısmen boş satır (yalnız açıklamalı satır dahil) dosyayı `ERR577` (satır no + alan adı) ile reddeder, hiçbir satır kaydedilmez. Bulk yolundaki "ARG_0 boşsa atla" kalktı. | `EmissionExcelConsumptionRows`, `ExceptionConstants`, `messages/exception{,_tr}.properties`; test `partialRowRejectsWholeFile`, `freightImportSumsRowProducts` (boş tesis satırı atlanır), birim testi |
| KK-18 | Kilitli yılda içe aktarma mevcut kilit hatasını verir, kayıt oluşmaz. | test `lockedYearRejected` |
| KK-19 | Bekleyen kayıt listesinde `arguments[].argument` (ARG_0…ARG_3 sırasıyla) ve `rowCount`; e-posta argümanları da aynı sırada. | `service/calculator/emission/PendingEmissionApprovalService`, `dto/emission/Pending{CompanyEmission,EmissionArgument}Dto`; test `pendingListCarriesArgumentCodesAndRowCount` |
| KK-20 | Kaynak ataması kontrolü kayıtta (`calculateAndSave`) ve H-1 düzeltmesiyle toplu Excel önizlemesinde aynı yardımcıdan çalışır. | `service/ghgsource/CompanyRoleGhgSourceService.validateDataEntryGhgSourceAccess`; test `bulkPreviewRejectsUnassignedSource`, `bulkPreviewAllowsAssignedSource` |
| KK-21 | Admin-update yolu değişmedi; kopya kaydı iki alanla yeniden hesaplanır. | test `adminRecalculationWithTwoArguments` |
| KK-22, KK-31 | Doğrulama Excel'inde birim, giriş türü olan birimde fiziksel birim (`ton x km`/`yolcu x km`, kullanıcı dili); faaliyet verisi alan çarpımı; servis referansı "Average local bus". | `util/Iso14064VerificationExcelUtils`; test `verificationExcel` |
| KK-23, KK-31 | ISO 14064-1 Word'de kod değişikliği yok; 3.1 (2,716) ve 3.3 (10,138) satır/toplamları ve faktör kaynak tablosunda "Average local bus (yolcu-km, İngiltere ortalama doluluğu)" doğrulandı. | test `iso14064Word` |
| KK-3, KK-32, KK-33 | Hesap yanıtında `activityAmount`, `activityUnit`, `rowCount`; çarpım formüllü çok alanlı birimde sapma faaliyet miktarı üzerinden (`activityAmountDeviation*`), aylık ↔ yıllık ×12/÷12 yalnız çarpıma; `argNDeviation*` null. | `service/calculator/orchestrator/EmissionCalculateOrchestrator`, `dto/emission/EmissionCalculateDetailDto`; test `calculateResponseHasActivityAmount`, `deviationUsesActivityAmount`, `deviationNormalizesAnnualToMonthlyOnProduct` |
| G-5 belgeler | Yeni `docs/EMISSION_INPUT_GUIDE_API.md`; `PENDING_EMISSION_APPROVAL_API.md`, `GHG_SOURCE_DEVIATION_THRESHOLD_API.md`, `docs/README.md` indeksi; `.claude/rules/emission-calculator.md` (Excel satır kuralı, sapma, kopya bakım kuralı); `AGENTS.md` emission satırı. | — |

## Doğrulama
- Derleme: `mvn -o -q clean compile -DskipTests` → hatasız. `mvn -o -q spotless:apply` uygulandı.
- Hedefli testler: `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*,EmissionGhgSourceImportServiceDescription*'`
  → 44 test (Csv 3, Migration IT 8, Excel IT 16, satır kuralları 13, açıklama 4), 0 hata.
- Tam tur: `mvn -o test 2>&1 | grep -E "ERROR|FAIL|Tests run|BUILD"` → 2778 test, 0 başarısız, 0 hata, 0 atlanan; BUILD SUCCESS.

## Sözleşmeden sapma
- **Hata kodu `ERR577` (sözleşmede `ERR605`).** `hata-kodu-ekle` skill'ine göre 600 bloğu yalnız ortak istek hatalarına
  (`ERR600`–`ERR604`) ayrılmış; domain hatası oraya eklenmez. Sıradaki boş domain kodu `ERR577` alındı. Sabit adı ve
  tr/en mesajlar sözleşmedeki gibidir. Sözleşme bu durumu öngörmüştü ("dolu çıkarsa sıradaki boş kod alınır"); FE kodu
  numaraya bağlı değil. PY'nin sözleşme tablosunu güncellemesi önerilir.
- Diğer uygulama ayrıntıları (sözleşmeyi değiştirmez):
  - CSV'deki ARG_3 sütunları (30/31) mevcut ülke kodlu CSV'lerin 30/31 indeksiyle çakıştığı için ortak eşleyiciye
    eklenmedi; yalnız bu migration'ın kullandığı `TrailingArgumentDataInitializerService` okur
    (`EmissionArgument.APPENDED_ARGUMENT_3_*`).
  - `rowCount` yalnız çarpım formüllü çok alanlı birimde ≥ 2 satır birleştiğinde dolar; tek alanlı ve `STOK_`
    birimlerinde alan alan toplama sürdüğü için null kalır (sözleşme §3/§5 ile uyumlu).
  - Açıklama ayracı sözleşmedeki gibi `", "` (X-1'deki `"; "` önerisi uygulanmadı).
  - Excel şablonunda "Açıklama" başlığı bugünkü gibi sabit Türkçe; yorumu kullanıcı dilinde.

## IK-45 sürüm notu metni
> **Kategori 3 taşıma ve servis girişleri:** 3.1 ve 3.2 taşımalarında ton ve km artık ayrı girilebilir ("ton x km (ton
> ve km ayrı)"); 3.3'e "Otobüs (Servis) — yolcu-km" eklendi. Excel ile toplu yüklemede, birden çok alanı çarpılarak
> hesaplanan birimlerde (ör. ton × km, yolcu × km, adet × kg) aynı tesis ve dönemdeki satırlar artık her satırın
> çarpımı ayrı hesaplanıp toplanarak birleştirilir. Bu sürümden önce bu tür birimlere aynı dönem için birden çok
> satırla yüklenmiş kayıtlarda alanlar ayrı ayrı toplandığından faaliyet miktarı ve emisyon olması gerekenden yüksek
> hesaplanmış olabilir. Bu kayıtlar kendiliğinden değişmez; ilgili dönemleri Excel ile yeniden yüklemenizi öneririz.
> Excel'de bir satırın alanlarından biri boşsa dosya artık satır numarasıyla reddedilir; tamamen boş satırlar atlanır.

## R-1 deploy öncesi salt okunur kontrol
Hedef ortamda (salt okunur kullanıcıyla) çalıştırılır; migration'ın ön koşuludur.

```sql
-- 1) 3.1/3.2 DEFRA "ton x km" birimleri: DEFRA satırlarında 120'şer (WTT kategorilerinde de 120'şer) beklenir.
select s1.emission_category, d.identifier as database, count(*) as ton_x_km
from emission_step4 s4
join emission_step3 s3 on s3.id = s4.emission_step3_id
join emission_step2 s2 on s2.id = s3.emission_step2_id
join emission_step1 s1 on s1.id = s2.emission_step1_id
join emission_database d on d.id = s1.emission_db_id
where s4.identifier = 'TON_X_KM' and s4.is_deleted = false
  and s1.emission_category in ('UPSTREAM_TRANSPORTATION_EMISSION', 'WTT_UPSTREAM_TRANSPORTATION_EMISSION',
                               'DOWNSTREAM_TRANSPORTATION_EMISSION', 'WTT_DOWNSTREAM_TRANSPORTATION_EMISSION')
group by 1, 2 order by 1, 2;

-- 2) 3.3 otobüs step1'leri: EC_BUS ve WTT_EC_BUS birer satır beklenir.
select s1.emission_category, s1.identifier, d.identifier as database
from emission_step1 s1 join emission_database d on d.id = s1.emission_db_id
where s1.identifier in ('EC_BUS', 'WTT_EC_BUS') and s1.is_deleted = false;

-- 3) Kopyalar henüz yok (deploy öncesi 0), migration kaydı yok.
select s4.identifier, count(*) from emission_step4 s4
where s4.identifier in ('TON_X_KM_SPLIT', 'PASSENGER_X_KM_SHUTTLE') group by 1;
select * from data_init_history where migration_key = 'defra_2025_kategori3_giris_kopyalari';
```
Deploy sonrası 3. sorgu: `TON_X_KM_SPLIT` 480, `PASSENGER_X_KM_SHUTTLE` 2; `data_init_history.applied_at` dolu.

## Açık noktalar
- **R-2:** `V54_4` şu an boş; `test` ve `feature/pcaf-yeniden-yazim` dallarında `V55`–`V59` var. `out-of-order=true`
  olduğu için sıra dışı uygulama sorun değil; merge öncesi `surum.py` yeniden çalıştırılmalı.
- KK-15 (ekranda eksik alan uyarısı, boş gelen alanlar) FE kapsamında.
- Test bağlamının dili İngilizce olduğu için doğrulama Excel'i testinde birim `tonne x km`/`passenger x km` görüldü;
  Türkçe oturumda `ton x km`/`yolcu x km` yazılır (aynı `EmissionInputGuide` metni).
- `/ghg-source/import` yolu bugünkü gibi onay/sapma/kanıt kontrolü yapmadan kaydeder (kapsam dışı, kural dosyasında not var).

## H-1 düzeltmesi (QA 06-test-raporu, KK-20)
- **Bulgu:** `POST /emission-calculator/calculate/bulk-excel` (`BulkEmissionCalculateService.calculateFromExcel`)
  kaynak atamasını kontrol etmiyordu; veri girişçisi atanmamış kaynakta önizleme hesabı alabiliyordu.
- **Düzeltme:** Kayıttaki kontrol `CompanyRoleGhgSourceService.validateDataEntryGhgSourceAccess(companyId, ghgSourceId)`
  yardımcısına taşındı (oturumdaki kullanıcı `ROLE_DATA_ENTRY` ise atama zorunlu, değilse `AccessDeniedException`).
  `EmissionCalculateOrchestrator.calculateAndSave` ve `calculateFromExcel` (dosya okunmadan önce) bu yardımcıyı
  çağırır. Hata ve davranış kayıt adımıyla aynıdır (403); diğer roller etkilenmez. KK-20 değişmedi.
- **Dosyalar:** `service/ghgsource/CompanyRoleGhgSourceService`, `service/calculator/BulkEmissionCalculateService`,
  `service/calculator/orchestrator/EmissionCalculateOrchestrator`, `docs/EMISSION_INPUT_GUIDE_API.md` (yetki tablosu);
  test `service/calculator/input/Kategori3GirisExcelIntegrationTest` (`bulkPreviewRejectsUnassignedSource`,
  `bulkPreviewAllowsAssignedSource`).
- **Doğrulama:** `mvn -o -q clean compile -DskipTests` hatasız. Hedefli koşu
  `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*,EmissionGhgSourceImportServiceDescription*,EmissionCalculateOrchestratorSaveTest,SustableConstantsRoleIntegrationTest'`:
  56 test, 0 başarısız, 0 hata.

## İnceleme düzeltmeleri (07-inceleme B-1, B-3; B-10 birlikte)
- **B-1 — sayı olmayan hücre:** `EmissionExcelConsumptionRows` artık "boş" ile "sayı değil"i ayırıyor. Dolu ama sayıya
  çevrilemeyen alan hücresi (metin "1.250,5", "100 km", hatalı formül, mantıksal değer) satırı atlatmaz; dosya
  mevcut `ERR118` (`FACILITY_EXCEL_NOT_VALID`, "{0}. satırdaki {1} değeri hatalıdır…") ile satır no + alan adıyla
  reddedilir. Mesaj biçimi tam uyduğu için yeni kod açılmadı (`hata-kodu-ekle`: mevcut kod yeniden kullanıldı). Sayı
  biçimli metin ("1250.5") okunmaya devam eder. İki okuma yolu aynı sınıfı kullandığı için ikisi de düzeldi.
- **B-3 / B-10 — onay:** `PendingEmissionApprovalService.doApprove` içinde `rowCount ≥ 2` (Excel'de birleşmiş) kayıtta
  `arg0…arg3` override'ı yok sayılır, kayıt "Σ, 1" biçiminde kalır (dönem/açıklama değişikliği uygulanır). Diğer
  kayıtlarda FE'nin her onayda gönderdiği dört değer olduğu gibi uygulanır.
- **Dosyalar:** `service/calculator/input/EmissionExcelConsumptionRows`,
  `service/calculator/emission/PendingEmissionApprovalService`; `docs/EMISSION_INPUT_GUIDE_API.md` (§3 kural 5, §6,
  hata tablosu), `docs/PENDING_EMISSION_APPROVAL_API.md`, `.claude/rules/emission-calculator.md`.
- **Yeni testler:**
  - `EmissionExcelConsumptionRowsTest`: `nonNumericTextInSingleArgumentRowIsRejected` (tek alanlı, "1.250,5" →
    ERR118 "4", "m³"), `nonNumericTextInMultiArgumentRowIsRejected` ("100 km" → ERR118 "3", "km"),
    `booleanAndErrorFormulaCellsAreRejected`, `numericTextIsAccepted`.
  - `Kategori3GirisExcelIntegrationTest`: `importRejectsNonNumericCellInSingleArgumentSource` (`/ghg-source/import`,
    tek alanlı kaynak, geçerli Şubat + metin Mart → ERR118, hiç kayıt yok), `importRejectsNonNumericCellInCopy`,
    `bulkPreviewRejectsNonNumericCell` (`bulk-excel`); `approveShuttleWithAndWithoutOverride` (Servis: override'sız
    onay 3/40/30/22 → KK-9 8,0396; ARG_2 = 25 override'lı onay → alanlar 3/40/25/22, emisyon 66.000/79.200 oranında),
    `approveFreightCopyWithCorrectedDistance` (10 t × 300 km → 2,63844), `approveMergedExcelRecordKeepsArguments`
    (`rowCount = 2`, override 5/5 yok sayılır → 2000/1, 1,75896).
- **Doğrulama:** aşağıdaki "Kullanıcı kararlarıyla ek işler" bölümündeki koşuya dahildir.

## Kullanıcı kararlarıyla ek işler (2026-12-04)
- **Yetki — kaynağın şirket kapsamı (yetki-denetcisi bulgusu; bu daldan önce de vardı):**
  `EmissionCalculateOrchestrator.calculateAndSave` ve `calculate` GHG kaynağını artık
  `emissionGhgSourceService.findById(ghgSourceId, companyId)` ile yüklüyor. Başka şirketin kaynağı mevcut
  `ERR066` (`GHG_SOURCE_NOT_FOUND`) ile reddediliyor. `calculate`'e de `validateDataEntryGhgSourceAccess` eklendi
  (veri girişçisi yalnız atanmış kaynakta). `companyId`'nin kendisi zaten `hasAccessCompany` ile korunuyor (controller
  ve `calculateAndSave` üzerindeki `@PreAuthorize`). bulk-excel rol kısıtlamasına dokunulmadı.
- **B-2 — yıllık dönemde çoklu satır:** `BulkEmissionCalculateService.validateRows`'taki "yıllık dönemde en fazla 1
  satır" kuralı (`ERR259`) kaldırıldı. Yıllık satırlar aylıkla aynı şekilde birleşiyor (çarpım birimlerinde Σ satır
  çarpımı ve `rowCount`), yani `/ghg-source/import` ile aynı davranış. Tek yıl (`ERR257`) ve yıllık/aylık karışmama
  (`ERR258`) kuralları sürüyor. `BULK_CALC_ANNUAL_MULTIPLE_RECORDS` sabiti "kullanılmıyor" diye işaretlendi; numara
  yeniden verilmeyecek.
- **Dosyalar:** `service/calculator/orchestrator/EmissionCalculateOrchestrator`,
  `service/calculator/BulkEmissionCalculateService`, `core/exception/ExceptionConstants` (yorum);
  `docs/EMISSION_INPUT_GUIDE_API.md` (yetki tablosu, §3 kural 7).
- **Yeni testler (`Kategori3GirisExcelIntegrationTest`):**
  - `otherCompanySourceIsRejected`: A şirketi admini B şirketinin kaynağıyla `calculate` ve `calculateAndSave`
    çağırır, ikisi de `ERR066` alır ve kayıt oluşmaz; kendi kaynağıyla kayıt çalışır.
  - `bulkPreviewMergesAnnualRows`: yıllık "2025" için iki satır → 2.000 ton-km, `rowCount = 2`, birleşik açıklama.
- **Doğrulama (B-1, B-3/B-10 ve ek işler birlikte):**
  - `mvn -o -q spotless:apply`; `mvn -o -q clean compile -DskipTests` hatasız.
  - Hedefli koşu `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*,EmissionGhgSourceImportServiceDescription*,EmissionCalculateOrchestratorSaveTest,SustableConstantsRoleIntegrationTest'`:
    68 test, 0 başarısız, 0 hata. Dağılım: Excel IT 26, satır kuralları 17, migration IT 8, CSV 3, açıklama 4,
    kayıt 2, rol 8.
  - Tam tur (worktree, `mvn -o test 2>&1 | grep -E "ERROR|FAIL|Tests run:|BUILD" | tail -40`): 2792 test, 0 başarısız,
    0 hata, 0 atlanan; BUILD SUCCESS. QA'nın kopyadaki turunda görülen `SecureUtil` statik başlatıcı hataları (O-3)
    bu worktree'de tekrarlanmadı. Bu yüzden develmaster karşılaştırması gerekmedi; o hatalar bu dalla ilgili
    görünmüyor, kopya ortamının test sırasına ya da yapılandırmasına bağlı olabilir.
  - Backend süreci yeniden başlatılmadı.

## Tekrar kontrol bulguları (07-inceleme YB-2, YB-3)
- **YB-2 — eksik testler (`Kategori3GirisExcelIntegrationTest`):**
  - `shuttleAnnualRowsBulkAndImport` (KK-39): Servis'e 2025 yıllık iki vardiya satırı (1 × 40 × 30 × 250 ve
    1 × 25 × 15 × 250). Toplu önizleme 393.750 yolcu-km, `rowCount = 2` döner. Aynı dosya `/ghg-source/import` ile
    tek dönem satırı olarak kaydedilir (arg 393.750/1/1/1 + WTT).
  - `dataEntryCalculateRequiresAssignment` (KK-40): veri girişçisi atanmamış kaynakla `/calculate` çağırınca
    `AccessDeniedException` alır; atandıktan sonra hesap çalışır (26.400 yolcu-km).
- **YB-3:** `BulkEmissionCalculateService.validateRows` Javadoc'undan "yıllıkta 1 satır" maddesi çıkarıldı. Yerine
  "yıllık dönemde sınır yok, satırlar aylık kuralla birleşir (IK-50)" notu yazıldı.
- **Doğrulama:**
  - `mvn -o -q spotless:apply`; `mvn -o -q clean compile -DskipTests` hatasız.
  - `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*,EmissionGhgSourceImportServiceDescription*,EmissionCalculateOrchestratorSaveTest'`:
    62 test (Excel IT 28), 0 başarısız, 0 hata.
  - Yalnız test ve Javadoc değiştiği için tam tur koşulmadı. Backend başlatılmadı, commit yapılmadı.

## Onay kapısı 2 öncesi küçük bulgular (07-inceleme B-5…B-9, kullanıcı kararı 2026-12-04)
- **B-5 — veri satırı olmayan dosya:** Hiç dolu satır yoksa (ör. doldurulmamış şablon) iki yol da yeni `ERR578`
  (`EMISSION_EXCEL_NO_DATA`) ile reddeder. Önceden `/ghg-source/import` hatasız dönüyor, bulk `ERR001` veriyordu.
  Uygun mevcut kod yoktu; `hata-kodu-ekle` ile sıradaki kod alındı. Dosyalar: `EmissionGhgSourceImportService`,
  `BulkEmissionCalculateService`.
- **B-6 — satır/alan bilgili negatif hatası:** Excel yolunda negatif değer yeni `ERR579`
  (`EMISSION_EXCEL_ARGUMENT_NEGATIVE`, `{0}` satır no, `{1}` alan adı; `ERR577` ile aynı desen) verir. Ekrandaki
  hesap/kayıt yolunun `ERR064` davranışı değişmedi.
  **KK-16 metni** ("Bu ekranda ve Excel'de aynıdır", `ERR064`) İş Analisti tarafından Excel için `ERR579` diye
  güncellenmeli.
- **B-7 — Dönem notu dili:** Dönem başlık notu (biçim cümlesi dahil) kullanıcı dilinde (TR/EN) yazılıyor,
  "Açıklama" notuyla aynı desen. Çok satır cümlesi birime göre seçiliyor: çarpım formüllü çok alanlı birimde
  "her satırın çarpımı ayrı hesaplanıp toplanır", diğerlerinde "değerler alan alan toplanır". Dosya:
  `EmissionGhgSourceService` (`periodNote`).
- **B-8 — admin-update testi:** `adminRecalculationWithTwoArguments` kaldırıldı. Yerine
  `adminUpdateRecalculatesCopyAndShuttle` geldi: gerçek `POST /emission-calculator/calculate/admin-update` ucu
  (multipart `param`). Kopyada 10 × 250 → 5 × 100 (0,43974); Servis'te 3/40/30/22 → 2/40/30/22 (≈ 5,3597).
  Alanlar doğru eşlenip yeniden hesaplanıyor.
- **B-9 — kaçak gaz kategorisi:** `EmissionInputRules.isProductFormulaMultiArg`, `FUGITIVE_EMISSION` kategorisindeki
  `TPAO_` dışı tüm step1'leri çarpım kuralı dışında tutuyor. `TPAO_` step1'leri koddaki gibi
  (`FugitiveEmissionCalculateService.calculate` → `CorporateEmissionCalculateService`, standart çarpım) çarpım
  sayılmaya devam ediyor. Ad bazlı dışlamalar (`STOK_`, dolum, atık su, Tanap) korundu.
  **Mevcut birimlerde sonuç değişmiyor:** koruyucu test `fugitiveRuleChangesNoExistingUnit` referans veride yeni
  kuraldan etkilenecek birimi arıyor (TPAO_ dışı, ad kuralıyla dışlanmamış, ≥ 2 alanlı kaçak gaz birimi) ve boş
  liste doğruluyor.
- **Testler:**
  - `EmissionExcelConsumptionRowsTest`: `negativeRejectedZeroAccepted` ERR579 olarak güncellendi;
    `fugitiveMultiArgumentUnitIsNotProduct` ve `fugitiveTpaoMultiArgumentUnitStaysProduct` eklendi.
  - `Kategori3GirisExcelIntegrationTest`: `emptyTemplateIsRejected` (iki yol) ve `periodNoteFollowsLanguageAndUnit`
    (TR/EN, çarpım ve toplam cümlesi) eklendi; `negativeValueRejected` ERR579 + parametrelerle,
    `freightTemplateLayout` İngilizce notla güncellendi; `adminUpdateRecalculatesCopyAndShuttle` eklendi;
    `fugitiveRuleChangesNoExistingUnit` eklendi.
- **Belgeler:** `docs/EMISSION_INPUT_GUIDE_API.md` (§2 Dönem notu, §3 kural 6/7/9, hata tablosu),
  `docs/GHG_SOURCE_DEVIATION_THRESHOLD_API.md`, `.claude/rules/emission-calculator.md`. `ERR578`/`ERR579`:
  `hata_kodlari.py kontrol` TAMAM, tr mesajları `\uXXXX` kaçışlı.
- **Doğrulama:**
  - `mvn -o -q spotless:apply`; `mvn -o -q clean compile -DskipTests` hatasız.
  - Hedefli koşu (`Kategori3Giris*`, `EmissionExcelConsumptionRows*`, `EmissionGhgSourceImportServiceDescription*`,
    `EmissionCalculateOrchestratorSaveTest`): 67 test, 0 başarısız, 0 hata.
  - Tam tur (worktree, backend kapalı, `mvn -o test 2>&1 | grep -E "ERROR|FAIL|Tests run:|BUILD" | tail -40`):
    2799 test, 0 başarısız, 0 hata, 0 atlanan; BUILD SUCCESS.
  - Backend başlatılmadı, commit yapılmadı.

## Hata kodu numaralarının kaydırılması (2026-12-04)
- `ERR572`–`ERR576` `test` (origin dahil) ve `feature/pcaf-yeniden-yazim` dallarında başka mesajlarla tanımlı
  olduğundan bu dalın kodları hiçbir dalda kullanılmayan numaralara taşındı. Taşınan kodlar: boş Excel alanı
  `ERR572` → `ERR577`, veri satırı yok `ERR573` → `ERR578`, Excel'de negatif değer `ERR574` → `ERR579`. Sabit adları
  aynı. Bu rapordaki önceki atıflar da yeni numaralarla güncellendi.
- Değişen yerler: `ExceptionConstants`, `exception.properties`, `exception_tr.properties` (`\uXXXX` kaçışlı),
  `EmissionExcelConsumptionRows`, `EmissionGhgSourceImportService`, `BulkEmissionCalculateService` (yorumlar),
  testler, `docs/EMISSION_INPUT_GUIDE_API.md`, `docs/README.md`, `.claude/rules/emission-calculator.md`.
- Kontrol: tüm yerel ve uzak dallarda `ERR577`–`ERR579` boş. `hata_kodlari.py kontrol ERR577 ERR578 ERR579`: TAMAM.
  `grep -rn "ERR57[234]" src docs` sonuç vermiyor.

## Son kontrol düzeltmeleri (07-inceleme SK-2, SK-3)
- **SK-2:** `Kategori3GirisExcelIntegrationTest` kullanıcı dilini her testte açıkça İngilizceye sabitliyor
  (`@BeforeEach fixLanguage` ile `LocaleContextHolder`) ve test sonunda önceki `LocaleContext`'i geri yüklüyor
  (`@AfterEach restoreLanguage`). Türkçe senaryo (`periodNoteFollowsLanguageAndUnit`) dili kendi içinde
  değiştirip geri alıyor. Testler artık JVM ortam diline bağlı değil.
- **SK-3:** `EmissionGhgSourceService`'teki "Başlık hücresine 4 sütun × 6 satırlık yorum kutusu ekler" Javadoc'u
  `addHeaderComment`'in üstüne taşındı.
- **Doğrulama:** spotless; `mvn -o -q clean compile -DskipTests` hatasız. Hedefli koşu (`Kategori3Giris*`,
  `EmissionExcelConsumptionRows*`, `EmissionGhgSourceImportServiceDescription*`,
  `EmissionCalculateOrchestratorSaveTest`): 67 test, 0 başarısız, 0 hata. Ayrıca Türkçe JVM diliyle
  (`-DargLine="-Duser.language=tr -Duser.country=TR"`) `Kategori3GirisExcel*`: 31 test, 0 başarısız.
  Commit yapılmadı.
