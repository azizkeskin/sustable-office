# 05 — Geliştirme Raporu (backend): IS-202612041225 aylik-yillik-sessiz-silme

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend/.claude/worktrees/is-202612041225`
- **Dal:** `feature/IS-202612041225-aylik-yillik-sessiz-silme` (yerel `develmaster`'dan; commit yok)
- **Görevler:** G-1

## Tasarım özeti
- Yeni `service/calculator/orchestrator/ReplacedEmissionCollector` (bean değil, istek başına bir örnek):
  silme anında `ReplacedEmissionDto`'ya çevirir (entity tutmaz → import'taki `em.clear()` etkilemez), yalnız
  farklı türü (`"0".equals(eski.month) != "0".equals(yeni.month)`) alır, kaydedilen ana kayıt id'lerini izleyip
  sonuçtan çıkarır (kural 3), id ile tekilleştirir (kural 4), `year`/`month` artan sıralar (kural 5), asla `null`
  dönmez (kural 6). Tesis adları şirket başına bir kez `FacilityService.getFacilityIdNameMap` ile çözülür.
- `EmissionCalculateOrchestrator.saveCorporateEmission(dto, isSave, collector)` aşırı yüklemesi eklendi; eski
  iki parametreli imza `null` toplayıcıyla ona devreder (`CompanyEmissionExcelOrchestrator` ve mevcut testler
  değişmedi). Silme döngüsüne ve `save` sonrasına birer `if (collector != null)` satırı eklendi; değiştirme kuralı,
  flush sırası ve compare güncellemesi aynı.
- `PendingEmissionApprovalService.doApprove`'a toplayıcı parametresi eklendi; dönüş tipi (`PendingCompanyEmission`)
  aynı. Tekli onay kendi toplayıcısını açar; toplu onay döngü dışında tek toplayıcı açar. `notifyApproval`, veri
  kilidi ve onay sırası değişmedi.
- Diğer dalla (IS-202612032133) çakışmayı küçük tutmak için değişiklikler ilgili satırlara sınırlı; yeniden
  düzenleme/biçim değişikliği yok.

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1 | `calculateAndSave` toplayıcı açar, `CompanyEmissionRespDto.replacedEmissions`'a yazar. Test: yıllık 2024 varken 2024-03 kaydı → tek öğe (id, yıl, ay 0, tesis, kaynak, toplam = silinen ana kaydın `total_calculated_emission`'ı) | `EmissionCalculateOrchestrator`, `CompanyEmissionRespDto`, `ReplacedEmissionDto`, `ReplacedEmissionCollector` |
| KK-2 | Yıllık kayıt aylıkları silince her biri listelenir, ay sırasıyla. Test: 2024-01, 2024-02 → 2024 kaydı → 2 öğe (ay 1, 2) | aynı |
| KK-3 | Aynı tür değiştirme listelenmez; alan `[]` döner. Test: 2024-03 iki kez | `ReplacedEmissionCollector` |
| KK-4 | `ghgSourceImportFile` tüm gruplar boyunca tek toplayıcı kullanır, `List<ReplacedEmissionDto>` döner; controller `EmissionSaveResultDto` döner. Test: yıllık varken üç aylık satırlı Excel → yıllık bir kez | `EmissionGhgSourceImportService`, `EmissionCalculatorController`, `EmissionSaveResultDto` |
| KK-5 | Toplu Excel önizlemesinden kayıt da `calculate/save` ucunu kullanır; KK-1 ile aynı kod yolu | — |
| KK-6 | `approvePending` `EmissionSaveResultDto` döner. Test: yıllık varken 2024-03 bekleyen kaydın onayı → yıllık listelenir | `PendingEmissionApprovalService`, `PendingEmissionController` |
| KK-7 | Toplayıcı yalnız `listExistEmission`'ın döndüğü ana kayıtları görür. Test (KK-1 testinde): WTT'li kaynakta tek öğe, id ana kaydın; yıllık ve WTT'si yine silinmiş | — |
| KK-8 | `success` (`EmissionSaveResultDto extends BooleanDto`), `successCount/failedCount/failedIds` korunur; alan hep var, boşsa `[]` (`@Builder.Default` + `CompanyEmissionRespDto` el yazımı kurucusunda açık atama). Testler: import/approve `success=true`, bulk-approve mevcut alanlar, bulk-reject `[]` | `BulkOperationResultDto`, `CompanyEmissionRespDto`, `EmissionSaveResultDto` |
| KK-9 | `bulkApprovePending` tek toplayıcıyı her `doApprove`'a verir; `BulkOperationResultDto.replacedEmissions` dolar. Testler: iki aylık onay aynı yıllığı siler → tek öğe; aynı toplu istekte biri yıllık biri aylık → yeni oluşan yıllık listelenmez (kural 3) | `PendingEmissionApprovalService`, `BulkOperationResultDto` |

Yetki testleri: başka şirket (`9_000_002`) için `ghg-source/import` ve `/{id}/approve` → 403.

Dokümanlar: yeni `docs/EMISSION_REPLACED_RECORDS_API.md` (dört ucun alanı, DTO, kurallar, örnek, UI notu) +
`docs/README.md` indeks satırı; `docs/PENDING_EMISSION_APPROVAL_API.md` approve yanıtı (eski örnekteki yanlış
`value` alanı `success` olarak düzeltildi) ve değişiklik notu; `docs/architecture/calculation.md` bir paragraf.

## Değişen dosyalar
- Yeni: `src/main/java/io/sustable/api/calculator/dto/ReplacedEmissionDto.java`,
  `src/main/java/io/sustable/api/calculator/dto/EmissionSaveResultDto.java`,
  `src/main/java/io/sustable/api/service/calculator/orchestrator/ReplacedEmissionCollector.java`,
  `src/test/java/io/sustable/api/controller/emission/ReplacedEmissionNoticeIntegrationTest.java` (10 test),
  `src/test/java/io/sustable/api/service/calculator/orchestrator/ReplacedEmissionCollectorTest.java` (6 test),
  `docs/EMISSION_REPLACED_RECORDS_API.md`
- Değişen: `CompanyEmissionRespDto`, `BulkOperationResultDto`, `EmissionCalculateOrchestrator`,
  `EmissionGhgSourceImportService`, `PendingEmissionApprovalService`, `EmissionCalculatorController`,
  `PendingEmissionController`, `EmissionGhgSourceImportServiceDescriptionTest` (verify yeni 3 parametreli imzaya),
  `docs/PENDING_EMISSION_APPROVAL_API.md`, `docs/README.md`, `docs/architecture/calculation.md`
- Migration, yeni hata kodu, properties değişikliği yok.

## Doğrulama
- Derleme: `mvn -o -q -DskipTests compile` → hatasız; `mvn -o -q spotless:apply` uygulandı.
- Hedef testler: `mvn -o test -Dtest='ReplacedEmissionCollectorTest*,EmissionGhgSourceImportServiceDescriptionTest*,EmissionCalculateOrchestratorSaveTest*,ReplacedEmissionNoticeIntegrationTest*'`
  → 22/22 geçti (entegrasyon 10, toplayıcı 6, import açıklama 4, kayıt flush 2).
- Tam tur: `rm -rf target/test-classes; mvn -o test` → **2754 test, 0 hata, 0 başarısız, BUILD SUCCESS** (519 sınıf koştu).

## Sözleşmeden sapma
Yok.

## Açık noktalar
- **Önceden var olan hata (kapsam dışı, develmaster'da da aynı kod):** Aynı Excel'de aynı tesis ve yıl için hem
  yıllık (`2024`) hem aylık (`2024-01`) satır varsa import `ERR000` (500) ile düşer. Import grupları
  `facilityId_yıl` anahtarıyla kurulduğu için iki satır aynı `saveCorporateEmission` çağrısına düşer; ikinci
  satır, grubu henüz atanmamış ilk kaydı bulup `CompanyEmissionOrchestrator.deleteCorporateEmissionForReplace`
  içinde `emissionGroup` null olduğu için NPE alır. Bu yüzden sözleşme kural 3'ün import senaryosu çalıştırılamıyor;
  kural 3 toplu onay entegrasyon testi ve toplayıcı birim testiyle doğrulandı. Ayrı iş önerilir.
- **Önceden var olan hata (kapsam dışı):** `POST /pending-emission/{id}/approve` gövdesiz çağrılırsa
  `approvePending` `approveRequest.getApprovalReason()`'da NPE alır (controller `@RequestBody(required = false)`,
  doküman "body göndermemek eşdeğerdir" diyor). FE bugün `{}` gönderiyorsa sorun görünmez; testler `{}` ile koşar.
- QA için: senaryolar 2024 yılıyla kuruldu; test zinciri (IPCC 2006 sabit yanma step 1) WTT sabitini yalnız 2024
  için içeriyor. Lokal QA'da gerçek kaynakla 2025 kullanılabilir.
- `month` değeri ekrandan `"03"`, Excel'den `"1"` biçiminde gelebiliyor; yanıt `Integer` olduğundan FE'ye etkisi yok.

## İnceleme düzeltmeleri (Onay 2)

Kaynak: `07-inceleme.md` küçük bulguları B-1, B-2 (backend kısmı), B-5. Kullanıcı Onay 2'de "Hepsini düzelt" dedi.
Sözleşmeden sapma yok; yanıt alanları ve tipleri değişmedi.

- **B-1** — `src/main/java/io/sustable/api/service/calculator/orchestrator/EmissionCalculateOrchestrator.java`:
  `replacedCollector.recordIfDifferentType(...)` çağrısı, şirket kapsamlı
  `companyEmissionOrchestrator.deleteCorporateEmissionForReplace(...)` başarıyla döndükten **sonraya** alındı.
  Silme, kaydın kendi alanlarını (dönem, ay, tesis, kaynak, `emission` toplamı) değiştirmiyor
  (`Emission.removeEmission` yalnız grubun toplamından düşer), bu yüzden yerel kopyaya gerek kalmadı. Silme hata
  atarsa artık toplayıcıya hiçbir şey yazılmaz.
- **B-2** — `src/main/java/io/sustable/api/service/calculator/orchestrator/ReplacedEmissionCollector.java`:
  - Yıllık tanımı tek yerde: boş/`null` ay ya da sayısal `0` = yıllık (`isAnnual` → `parseMonth`).
    `isDifferentType` ile DTO'ya yazılan ay artık tutarlı (önceden boş ay türde aylık, DTO'da `0` sayılıyordu).
  - Yılı ya da ayı sayıya çevrilemeyen kayıt listeye **alınmaz**; `log.warn` ile `id`, `period`, `month` loglanır.
    DTO'da `year`/`month` artık hiç `null` olmaz. Tesis adı yükleyicisi bu durumda çağrılmaz.
  - `docs/EMISSION_REPLACED_RECORDS_API.md` listeye alma kurallarına madde 7 eklendi.
  - Testler (`ReplacedEmissionCollectorTest`, 6 → 8): `blankOrNullMonthIsAnnual` (tür kontrolü + DTO ayı `0`),
    `recordWithUnparseableYearOrMonthIsSkipped` (bozuk yıl/ay atlanır, geçerli kayıt kalır).
- **B-5** — `src/test/java/io/sustable/api/controller/emission/ReplacedEmissionNoticeIntegrationTest.java` (10 → 11):
  - (a) `importAcrossMoreThanOneBatchListsEveryReplacedAnnualOnce`: 21 ek tesis (21 import grubu, `BATCH_SIZE` 20
    aşılır; logda `Import batch: 20/21 … persistence context temizlendi` görüldü), her birinde 2024 yıllığı; tek
    Excel ile 2024-01 yüklenir. Yanıtta 21 öğe, id'ler tekrarsız ve silinen yıllıkların tamamı, tesis id'leri
    eşleşiyor, ay `0`; yıllıkların hepsi soft-delete.
  - (b) `bulkApproveListsSharedReplacedAnnualOnce` → `bulkApproveListsAnnualDeletedByFirstApprovalOnly`; yorum
    düzeltildi (ikinci onay yıllığı zaten silinmiş bulur; id tekilleştirmesi birim testinde sınanır).
  - Yardımcılar tesis parametreli hâle getirildi (`save`, `request`, `mainRow`, `importExcel`, `excelFile`) +
    `facility(...)` fikstürü.

Doğrulama:
- `mvn -o -q -DskipTests compile` → hatasız; değişen dosyalara `spotless:apply` uygulandı.
- `mvn -o test -Dtest='ReplacedEmission*'` → **19/19 geçti** (entegrasyon 11, toplayıcı 8), BUILD SUCCESS.
- Tam tur: `mvn -o test` → **2757 test, 0 başarısız, 0 hata, BUILD SUCCESS** (önceki 2754 + 3 yeni test).
