# 04 — Görev Dağılımı: IS-202612041225 aylik-yillik-sessiz-silme

Yazan: Proje Yöneticisi · Dayanak: `00-talep.md`, `01-analiz.md` (onaylı, IK-1..5, KK-1..9; KK-9 onay sonrası eklendi). Hızlı yol:
`02-is-birimi.md` ve `03-tasarim.md` yok. Kod okuması `develmaster` dallarından yapıldı.

## Dal
`feature/IS-202612041225-aylik-yillik-sessiz-silme` — her depoda yerel `develmaster`'dan.
Worktree: `sustable-backend/.claude/worktrees/is-202612041225`, `sustable-frontend/.claude/worktrees/is-202612041225`.

## Mevcut durum (sözleşmeyi belirleyen bulgular)
- Silme noktası: `EmissionCalculateOrchestrator.saveCorporateEmission` (`service/calculator/orchestrator/`), her ana
  kayıt için `CompanyEmissionRepository.listExistEmission(...)` → `deleteCorporateEmissionForReplace`. Dönüşü
  `List<CompanyEmission>` (kaydedilenler). Çağıranlar: `calculateAndSave`, `EmissionGhgSourceImportService.ghgSourceImportFile`
  (`void`), `PendingEmissionApprovalService.doApprove` (hem `approvePending` hem `bulkApprovePending` kullanır),
  `CompanyEmissionExcelOrchestrator` (`isSave=false`, silmez).
- `CompanyEmission.month` `String`'tir, dönem metninden (`"2025-03"` → `"03"`, `"2025"` → `"0"`) gelir; sıfır dolgusu
  isteğe göre değişebilir. Bu yüzden yanıtta ay **sayı** olarak verilir.
- `ghg-source/import` controller'ı bugün `BooleanDto` (`{"success": true}`) döner (servis `void`).
- `approve` `BooleanDto` döner. FE (`platform/carbon/src/services/pending-emission/mutation/approve.ts`)
  `response.body.content`'i döndürür ama hiçbir çağıran kullanmaz (`approve-emission-dialog.tsx` sonucu okumaz).
- `calculate/save` FE'de `useSaveCalculationMutation` (`services/inventory/mutation/forms/save.ts`) ile çağrılır; iki
  ekran bunu `CalculationResults` bileşeni üzerinden kullanır: ekrandan hesap diyaloğu
  (`views/calculate/create/calculate-dialog`) ve toplu Excel önizleme diyaloğu (`components/ghg-source/excel-calculate-dialog.tsx`).
  Dönen içerik bugün okunmuyor (`.then(disclosure.onClose)`).
- `ghg-source/import` FE'de `useUploadExcelMutation` (`services/inventory/mutation/ghg-source/upload-excel.ts`), ekran
  `components/ghg-source/upload-excel-dialog.tsx`; yanıt bugün atılıyor.
- `bulk-approve` `BulkOperationResultDto {successCount, failedCount, failedIds}` döner (DTO `bulk-reject` ile ortak).
  FE: `services/pending-emission/mutation/bulk-approve.ts` (`useBulkApprovePendingEmissionMutation`, tip
  `BulkOperationResponse`) → `bulk-approve-dialog.tsx` sonucu `onSuccess(result)` ile
  `pending-approvals-table.tsx`'teki `handleBulkApproveSuccess` → `showBulkResult`'a verir; orada başarı snackbar'ı
  `successCount` ile gösterilir. Bilinmeyen alan bu akışı bozmaz.
- Dört uç da yalnız `platform/carbon`'dan çağrılıyor; `sustable-admin` ve diğer platform uygulamalarında çağrı yok.
- Bildirim deseni: `@core/services/middlewares` `errorMutationMiddleware({successMessage,errorMessage})` →
  `notistack` `enqueueSnackbar(t(key), {variant})`. Mutation `onSuccess`'i hook kullanamaz; ek mesaj ekranda,
  `mutateAsync` sonucundan sonra `useSnackbar()` ile verilir.

## API sözleşmesi

### Ortak öğe: `ReplacedEmissionDto` (IK-2, IK-3)
Yeni DTO, `sustable-backend` `src/main/java/io/sustable/api/calculator/dto/ReplacedEmissionDto.java`.

| Alan | Tür (Java → JSON) | Açıklama |
|---|---|---|
| `id` | `Long` → number | Silinen (soft-delete) `company_emission` ana kaydının id'si |
| `year` | `Integer` → number | Silinen kaydın yılı (`period`) |
| `month` | `Integer` → number | `0` = yıllık kayıt, `1..12` = ay (`Integer.valueOf(month)`; sıfır dolgusu atılır) |
| `facility` | `IdNameDto<Long,String>` → `{id, name}` | Silinen kaydın tesisi (`facilityId` + tesis adı) |
| `ghgSource` | `IdNameDto<Long,String>` → `{id, name}` | Silinen kaydın GHG kaynağı (`emissionGhgSource.id/name`) |
| `totalEmission` | `BigDecimal` → number | Silinen ana kaydın `emission.totalCalculatedEmission` değeri; WTT eklenmez |

Listeye alma kuralları (bağlayıcı):
1. Yalnız **farklı türde** silinenler: `"0".equals(eski.month) != "0".equals(yeni.month)` (IK-2). Aynı ayın ya da
   aynı yıllık kaydın yeniden girilmesi listelenmez (KK-3).
2. Yalnız ana kayıt; WTT kayıtları ayrı öğe olmaz (IK-3, KK-7). `listExistEmission` yalnız ana kayıt için
   çağrıldığı için doğal olarak sağlanır; WTT'nin silinmesi bugünkü gibi sürer.
3. Aynı istek/işlem içinde **yeni oluşturulup** sonra yine aynı istekte silinen kayıtlar listelenmez (ör. import'ta
   aynı yıl için hem yıllık hem aylık satır). Bunun için kaydedilen id'ler izlenir ve listeden çıkarılır.
4. Tekilleştirme `id` ile, ilk görülme sırası korunur (IK-4; import'ta tüm satırların, toplu onayda tüm onaylanan
   kayıtların listesi birleşir — KK-9). Kural 3 ve tekilleştirme **istek boyunca** uygulanır: toplu onayda bir
   kaydın onayıyla oluşan ana kayıt, aynı toplu istekteki başka bir onayla silinirse listelenmez.
5. Sıra: `year`, sonra `month` artan.
6. Alan adı tüm yanıtlarda **`replacedEmissions`**; tür `List<ReplacedEmissionDto>`; **hiçbir zaman `null` değil**,
   silinen yoksa `[]`.

### `POST /api/v1/emission-calculator/calculate/save` (değişiyor — alan ekleme)
- **Yetki:** değişmez.
- **İstek:** değişmez (multipart `param` + `attachment.*`).
- **Yanıt:** `CompanyEmissionRespDto` + yeni alan `replacedEmissions: ReplacedEmissionDto[]`.
  - Alan, sınıfta varsayılan `new ArrayList<>()` ile başlar (`@Builder.Default`); DTO'yu kullanan diğer uçlar
    (`/calculate`, `/calculate/bulk-excel`, `/calculate/avoided/save`) ve onay açık veri girişçisi yolu
    (`savePending`) `[]` döner.
  - Örnek: `{"emissionList":[...], ..., "replacedEmissions":[{"id":9812,"year":2025,"month":0,"facility":{"id":14,"name":"Gebze"},"ghgSource":{"id":330,"name":"Doğalgaz kazanı"},"totalEmission":152.4381}]}`
- **Hata kodları:** değişmez (yeni kod yok).
- **KK:** KK-1, KK-2, KK-3, KK-5, KK-7, KK-8.

### `POST /api/v1/emission-calculator/ghg-source/import` (değişiyor — yanıt gövdesi genişliyor)
- **Yetki:** değişmez (`hasAccessCompany(#companyId) && USER_ROLES`).
- **İstek:** değişmez (`file`, `companyId`, `ghgSourceId`).
- **Yanıt:** `BooleanDto` yerine yeni `EmissionSaveResultDto extends BooleanDto`
  (`src/main/java/io/sustable/api/calculator/dto/EmissionSaveResultDto.java`):
  `{"success": true, "replacedEmissions": [ ... ]}`. `success` alanı korunur → geriye uyumlu (KK-8).
  Servis `ghgSourceImportFile` dönüşü `void` → `List<ReplacedEmissionDto>` (ya da doğrudan `EmissionSaveResultDto`).
- **Hata kodları:** değişmez.
- **KK:** KK-4, KK-8.

### `POST /api/v1/pending-emission/{id}/approve` (değişiyor — yanıt gövdesi genişliyor)
- **Yetki:** değişmez.
- **İstek:** değişmez (`ApprovePendingEmissionRequest`, isteğe bağlı).
- **Yanıt:** `BooleanDto` yerine `EmissionSaveResultDto`: `{"success": true, "replacedEmissions": [ ... ]}`.
  FE bugün yanıtı okumadığı için ve `success` alanı korunduğu için geriye uyumlu (KK-8).
- **Hata kodları:** değişmez.
- **KK:** KK-6, KK-8.

### `POST /api/v1/pending-emission/bulk-approve` (değişiyor — alan ekleme)
- **Yetki:** değişmez.
- **İstek:** değişmez (`BulkApprovePendingEmissionRequest {ids, approvalReason}`).
- **Yanıt:** `BulkOperationResultDto` + yeni alan `replacedEmissions: ReplacedEmissionDto[]` (`@Builder.Default`
  `new ArrayList<>()`). Örnek: `{"successCount":2,"failedCount":0,"failedIds":[],"replacedEmissions":[...]}`.
  Mevcut alanlar aynı kalır → geriye uyumlu (KK-8). DTO `bulk-reject` ile ortak olduğundan `bulk-reject` yanıtında
  alan her zaman `[]` döner (davranış değişmez).
- **Hata kodları:** değişmez.
- **KK:** KK-9, KK-8.

### Değişmeyen uçlar (bilgi)
- `POST /pending-emission/{id}/reject` → `BooleanDto` değişmez; `POST /pending-emission/bulk-reject` yalnız
  ortak DTO'daki boş `replacedEmissions` alanını taşır.

### FE bilgi mesajı (IK-5)
- Gösterim: başarı snackbar'ından sonra, `replacedEmissions.length > 0` ise ayrı bir
  `enqueueSnackbar(mesaj, { variant: "info", autoHideDuration: 10000 })`. Liste boşsa hiçbir şey gösterilmez (KK-3).
- Toplu onayda mesaj, `showBulkResult`'ın başarı snackbar'ından sonra aynı yardımcıyla gösterilir.
- Mesaj, öğeler (`facility.id`, `ghgSource.id`, `year`, tür yıllık/aylık) bazında gruplanarak satır satır kurulur.
  Satır öneki listedeki farklı tesis ve kaynak sayısına göre belirlenir:
  - tek tesis ve tek kaynak → önek yok (bugünkü kısa metin);
  - birden çok tesis, tek kaynak → `"{facility}: "`;
  - tek tesis, birden çok kaynak → `"{ghgSource}: "`;
  - birden çok tesis ve birden çok kaynak → `"{facility} – {ghgSource}: "`.
  Adlar yanıttaki `facility.name` ve `ghgSource.name` alanlarından gelir; yeni locale anahtarı gerekmez. Ay adları mevcut `facilityPerformance.months.{1..12}` anahtarlarıyla
  yerelleştirilir, `", "` ile birleştirilir.
- Yeni locale anahtarları (`platform/carbon/src/app/locales/{tr,en}/common/index.ts`, kök seviyede
  `replacedEmission` nesnesi):

| Anahtar | tr | en |
|---|---|---|
| `replacedEmission.annual` | `{year} yılına ait yıllık kayıt, aylık kayıt girildiği için silindi.` | `The annual record for {year} was deleted because a monthly record was entered.` |
| `replacedEmission.monthly` | `{year} yılına ait aylık kayıtlar ({months}) yıllık kayıt girildiği için silindi.` | `The monthly records for {year} ({months}) were deleted because an annual record was entered.` |
| `replacedEmission.reason` | `Aynı yıl için hem yıllık hem aylık kayıt tutulamaz.` | `A year cannot have both annual and monthly records.` |
| `replacedEmission.more` | `… ve {count} satır daha.` | `… and {count} more.` |

  Mesaj = gruplanmış satırlar + son satırda `replacedEmission.reason`. Gruplanmış satır sayısı 5'i aşarsa ilk 5 satır
  gösterilir, ardından `replacedEmission.more` (`count` = kalan satır sayısı) gelir (inceleme B-4).
  Ad (`facility.name` / `ghgSource.name`) boş ya da `null` ise o satırda önek atlanır (inceleme B-3).
  Yer tutucular depo alışkanlığı gereği ICU (`next-intl`) biçimindedir: `{year}`, `{months}`, `{count}`.

  _Direktör düzeltmesi (2026-12-04, Onay 2'de kullanıcı "Hepsini düzelt"): B-6 yer tutucu biçimi, B-4 satır sınırı,
  B-3 boş ad kuralı eklendi._

## Görevler
| # | Ajan | Depo | Görev | Bağımlılık | KK |
|---|---|---|---|---|---|
| G-1 | backend-developer | sustable-backend | `ReplacedEmissionDto`, `EmissionSaveResultDto` ekle; `saveCorporateEmission` silinenleri sözleşmedeki kurallarla toplasın (mevcut imzayı kullanan `CompanyEmissionExcelOrchestrator` ve testler kırılmasın; ör. toplayıcı parametreli aşırı yükleme ya da sonuç nesnesi). Üç yol yanıta koysun: `calculateAndSave` → `CompanyEmissionRespDto.replacedEmissions`; `ghgSourceImportFile` tüm gruplar boyunca birleştirsin (batch `em.clear()` nedeniyle silinen bilgisi **silme anında DTO'ya** çevrilsin, entity tutulmasın; tesis adı tesis id'si başına bir kez çözülsün) ve controller `EmissionSaveResultDto` dönsün; `approvePending` `EmissionSaveResultDto` dönsün; `bulkApprovePending` `BulkOperationResultDto.replacedEmissions`'ı doldursun. **`doApprove` notu:** `doApprove` tekli (`approvePending`) ve toplu (`bulkApprovePending`) onayın ortak çekirdeği; dönüşü (`PendingCompanyEmission`) toplu onaydaki kullanıcı bazlı e-posta gruplaması için gerekli, bu yüzden dönüş tipi değişmesin. Silinenler, çağıranın verdiği toplayıcıya (ör. ek parametre) yazılsın: tekli onay kendi toplayıcısını açar; toplu onay **döngü dışında tek toplayıcı** açıp her `doApprove`'a aynısını verir (istek boyu tekilleştirme ve kural 3). `notifyApproval`, veri kilidi kontrolü ve onay sırası değişmez. Entegrasyon testleri: KK-1, 2, 3, 4, 6, 7, 9 (KK-9'da iki bekleyen kaydın aynı yıllık kaydı silmesi → tek öğe; + KK-8 için `success`/`successCount` alanlarının yanıtta kaldığı). `docs/PENDING_EMISSION_APPROVAL_API.md` approve yanıtını ve ilgili emisyon hesaplama dokümanını (varsa, yoksa `api-dokumani` skill'iyle kısa not) güncelle. | — | KK-1, KK-2, KK-3, KK-4, KK-5, KK-6, KK-7, KK-8, KK-9 |
| G-2 | frontend-developer | sustable-frontend (`platform/carbon`) | Tip: `IReplacedEmission` ve `replacedEmissions?: IReplacedEmission[]` (`ICoorparateEmissionDto`'ya; import/approve için `{ success: boolean; replacedEmissions?: IReplacedEmission[] }`; `BulkOperationResponse`'a `replacedEmissions?: IReplacedEmission[]`). `upload-excel.ts` ve `approve.ts` `response.body.content`'i döndürsün. Ortak yardımcı (ör. `src/hooks/use-replaced-emission-notice.ts`) mesajı kursun ve info snackbar'ı göstersin; çağrı yerleri: `calculation-results/index.tsx` `save()` (KK-1, KK-5 iki diyalogu da kapsar), `upload-excel-dialog.tsx` (KK-4), `approve-emission-dialog.tsx` (KK-6), toplu onay ekranı `pending-approvals-table.tsx` `handleBulkApproveSuccess` (KK-9; `bulk-approve-dialog.tsx` sonucu zaten iletiyor). tr/en locale anahtarları yukarıdaki gibi. Alan yoksa (`undefined`) sessiz kalsın. | G-1 sözleşmesi (kod değil) | KK-1, KK-2, KK-3, KK-4, KK-5, KK-6, KK-8, KK-9 |

## Paralel çalışma
Sözleşme sabit; G-1 ve G-2 aynı anda başlar. FE, BE hazır olana kadar tipleri sözleşmeye göre yazar; uçtan uca
doğrulama (QA) ikisi bitince yapılır. Migration yok, veri düzeltmesi yok.

## KK → görev kontrolü
| KK | Görev |
|---|---|
| KK-1 | G-1, G-2 |
| KK-2 | G-1, G-2 |
| KK-3 | G-1 (boş liste), G-2 (mesaj yok) |
| KK-4 | G-1, G-2 |
| KK-5 | G-1 (aynı uç), G-2 (Excel önizleme diyaloğu `CalculationResults` üzerinden) |
| KK-6 | G-1, G-2 |
| KK-7 | G-1 |
| KK-9 | G-1, G-2 |
| KK-8 | G-1 (`success` korunur, alan hep var), G-2 (alan yoksa sessiz) |

Sahipsiz KK yok.

## Riskler
- **Aynı istek içinde kendi kaydını silme:** import ya da çok dönemli kayıtta aynı yıl için hem yıllık hem aylık
  satır varsa sonraki satır öncekini siler; bu id listeden çıkarılmazsa kullanıcıya yeni girdiği kayıt "silindi"
  gibi görünür (kural 3).
- **Import'ta `em.clear()`:** her `BATCH_SIZE` grupta persistence context temizleniyor; silinen entity'ler
  biriktirilirse lazy alan (`emissionGhgSource`, tutar) erişiminde `LazyInitializationException`. DTO'ya silme
  anında çevrilmeli.
- **Performans:** tesis adı için kayıt başına sorgu atılmamalı (import binlerce satır olabilir); id başına önbellek.
- **Ay biçimi:** `month` `"03"` ya da `"3"` olabilir; yanıt `Integer`. Tür karşılaştırması yalnız `"0"` eşitliğiyle
  (bugünkü sorguyla aynı mantık).
- **Tekli/toplu onay:** `doApprove` ikisinin ortak çekirdeği; toplayıcı parametresi iki çağıranda da verilmeli.
  Toplu onayda toplayıcı her öğede yeniden açılırsa tekilleştirme ve kural 3 bozulur (aynı yıllık kayıt iki kez
  listelenir ya da aynı istekte onaylanan kayıt "silindi" görünür).
- **Ortak DTO:** `BulkOperationResultDto`'ya eklenen alan `bulk-reject` yanıtında da görünür (`[]`).
- **Yetki/IDOR:** yeni giriş parametresi yok; silinen kayıtlar zaten aynı şirket kapsamındaki sorgudan gelir.
  Kod İnceleyici `yetki-denetcisi`'ni yine çalıştırır (yanıt tipi değişen iki controller ucu).

## Açık sorular
- yok.

## Kapanan sorular
- **S-1 (kapandı, 2026-12-04):** Toplu onay (`/pending-emission/bulk-approve`) da aynı sessiz silmeyi yapıyordu.
  Karar: kapsama alındı; `01-analiz.md`'ye KK-9 eklendi. Sözleşme `BulkOperationResultDto.replacedEmissions`.

## Değişiklik kaydı
- **2026-12-04:** S-1 kararı ve KK-9 nedeniyle `bulk-approve` yanıtına `replacedEmissions` eklendi; istek boyu
  tekilleştirme kuralı netleşti; `doApprove` toplayıcı notu yazıldı. Etkilenen görevler: G-1, G-2.
- **2026-12-04:** FE açık noktası (`05-gelistirme-frontend.md`): toplu onayda aynı tesis ve yılda farklı kaynakların
  kayıtları ayırt edilemiyordu. FE mesaj kuralında gruplama kaynağı da içerir; birden çok kaynak varsa satır başına
  kaynak adı yazılır, tek kaynakta kısa metin kalır. Yanıt alanları değişmedi. Etkilenen görev: G-2.
