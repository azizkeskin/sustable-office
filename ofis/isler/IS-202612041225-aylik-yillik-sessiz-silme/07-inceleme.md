# 07 — Kod İncelemesi: IS-202612041225 aylik-yillik-sessiz-silme

Yazan: Kod İnceleyici · İncelenen: `sustable-backend` ve `sustable-frontend`, dal
`feature/IS-202612041225-aylik-yillik-sessiz-silme`, worktree `is-202612041225`. Commit yok; inceleme
`git diff develmaster` + izlenmeyen yeni dosyalar üzerinden yapıldı (iki depoda da dal ucu = yerel `develmaster`).

Yöntem: yalnız okuma. QA aynı worktree'leri kullandığı için `mvn` / `npm` koşulmadı; geliştirici raporlarındaki
test sonuçları yeniden üretilmedi, testlerin içeriği okunarak değerlendirildi.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | küçük | BE `service/calculator/orchestrator/EmissionCalculateOrchestrator.java:178-184` | Toplayıcıya kayıt, şirket kapsamlı silme korumasından (`deleteCorporateEmissionForReplace` → `findByCompanyIdAndEmissionId(entity.companyId, id)`) **önce** yazılıyor. Bugün güvenli: silme hata atarsa transaction tümüyle geri alınır, yanıt dönmez. Risk ileriye dönük: `bulkApprovePending` javadoc'u (`PendingEmissionApprovalService.java:541`) "her kayıt bağımsız işlenir" diyor; biri öğe bazlı try/catch eklerse geri alınan öğenin "silinen" kayıtları yanıta girer. | `recordIfDifferentType` çağrısını silme başarıyla döndükten sonraya al (entity hâlâ managed, kaydın kendi `emission` toplamı silmede değişmiyor) ya da toplayıcının "ya hep ya hiç transaction" varsayımını sınıf yorumuna yaz. İlgili: backend-developer |
| B-2 | küçük | BE `ReplacedEmissionCollector.java:108-128`; FE `platform/carbon/src/utils/replaced-emission.ts:46,70,93` | Yıl/ay ayrıştırılamazsa DTO'da `null` dönüyor (sözleşme: sayı). FE `month === 0` değilse aylık sayıp `facilityPerformance.months.null` anahtarını basar; `year` null ise metin "null yılına ait…" olur. Ayrıca `parseMonth(boş) → 0` (yıllık) iken `isDifferentType(boş, …)` boş ayı aylık sayıyor (kendi içinde tutarsız). Bugün erişilemez: mapper her kayda yıl ve sayısal ay yazar, `listExistEmission` ayı null olan satırı döndürmez. | Ayrıştırılamayan kaydı listeye alma (ya da logla); FE'de ay için `Number.isInteger` koruması. İlgili: backend-developer, frontend-developer |
| B-3 | küçük | FE `platform/carbon/types/replaced-emission.d.ts:10-11` | `facility` / `ghgSource` zorunlu ve `name: string` tiplenmiş; BE `facilityId` null ise `facility: null`, tesis soft-delete ise `name: null` dönebilir (`ReplacedEmissionCollector.java:71-77`). Kod `?.` ve `?? ""` ile korumalı, ama tip yanıltıcı; çok tesisli listede adı olmayan satır `": …"` önekiyle çıkar. | Tipleri `| null` yap; ad boşsa öneki atla. İlgili: frontend-developer |
| B-4 | küçük (olası) | FE `platform/carbon/src/hooks/use-replaced-emission-notice.ts:27-36` | Satır sayısı sınırsız. Çok tesisli Excel yüklemesinde (her tesisin yıllığı silinir) ya da kalabalık toplu onayda onlarca satırlık bilgi mesajı 10 sn içinde okunamaz. Doğrulama: 15+ tesisli yıllık kaydı olan kaynağa aylık Excel yükle. | İlk N satır + "ve X kayıt daha" özeti. Yeni metin/kural gerektirir → karar PY / İş Analisti. İlgili: frontend-developer |
| B-5 | küçük | BE `src/test/.../ReplacedEmissionNoticeIntegrationTest.java:206-220, 259-279` | (a) Import testi tek grup (3 aylık satır) ile koşuyor; `BATCH_SIZE = 20` üstü (`em.clear()` sonrası) ve çok tesisli yol entegrasyon testinde yok. Okuma ile güvenli bulundu (toplayıcı yalnız DTO ve `Map<Long,String>` tutuyor), ama kalıcı güvence yok. (b) `bulkApproveListsSharedReplacedAnnualOnce` tekilleştirmeyi sınamıyor: ikinci onay yıllığı zaten silinmiş bulduğu için liste doğal olarak tek öğe; id tekilleştirmesi yalnız birim testinde. | 21+ gruplu (ör. 21 tesis ya da yıl) bir import testi ekle; (b) için test adını/yorumunu düzelt. İlgili: backend-developer |
| B-6 | küçük | `ofis/isler/…/04-gorev-dagilimi.md` (FE bilgi mesajı tablosu) | Sözleşmede yer tutucular `{{year}}` / `{{months}}`; kodda `{year}` / `{months}` (`locales/{tr,en}/common/index.ts`). Kod doğru (depo `next-intl` ICU kullanıyor), sapma FE raporunda yazılı ama sözleşme güncellenmemiş. | Sözleşme tablosunu ICU biçimine çevir. İlgili: proje-yoneticisi |

Kritik: 0 · Önemli: 0 · Küçük: 6

## İstenen noktaların değerlendirmesi

- **`ReplacedEmissionCollector` doğruluğu:** Yalnız farklı tür (`"0".equals(eski) != "0".equals(yeni)`) —
  `listExistEmission`'ın üç dalıyla (aynı ay / yıllık / yeni yıllıksa tüm aylıklar) birebir örtüşüyor. WTT ayrı
  öğe olmuyor: WTT satırı farklı `step4` (`getEmissionWttUnit`) ile kaydedildiği için sorguya girmiyor. Id
  tekilleştirme `LinkedHashMap` ile, aynı istekte oluşan kayıt `savedIds` ile `toList()`'te çıkarılıyor; sıra yıl,
  ay artan (kararlı sıralama). Asla `null` dönmüyor.
- **Import'ta `em.clear()`:** Silinen kayıt silme anında DTO'ya çevriliyor; entity tutulmuyor.
  `CompanyEmission.emission` ve `emissionGhgSource` `EAGER`, yani DTO kurulurken ek lazy yükleme yok. Tesis adı
  haritası DTO projeksiyon sorgusu (`getFacilityDtoListByCompanyId`). `LazyInitializationException` riski görülmedi.
- **Toplu onay:** Toplayıcı döngü dışında tek kez açılıyor ve her `doApprove`'a aynı örnek veriliyor.
  `bulkApprovePending` sınıf düzeyi `@Transactional` altında tek transaction; `doApprove` `private`, hata atarsa
  tüm istek geri alınır — toplayıcı içeriği ile kalıcı durum tutarlı. Transaction sınırı değişmemiş.
- **N+1:** Yeni döngü içi sorgu yok. Tesis adları şirket başına bir sorgu ve yalnız farklı türde silme varsa
  (`computeIfAbsent` tür kontrolünden sonra). Kaynak adı zaten yüklü entity'den okunuyor.
- **Geriye uyumluluk:** `EmissionSaveResultDto extends BooleanDto` → `success` korunuyor. `BulkOperationResultDto`
  ve `CompanyEmissionRespDto` yalnız alan ekliyor; ikisi de builder ya da tek parametreli kurucuyla üretiliyor
  (all-args kurucuyu çağıran yok). `@Builder.Default` + el yazımı kurucuda açık atama doğru. Eski imzalı
  `saveCorporateEmission(dto, isSave)` duruyor.
- **FE mesaj biçimi ve i18n:** Gruplama (tesis, kaynak, yıl, tür) ve önek kuralı sözleşmedeki dört durumu
  karşılıyor; `replacedEmission.{annual,monthly,reason}` tr ve en'de var, ay adları mevcut
  `facilityPerformance.months.{1..12}` (iki dilde de tanımlı). Liste boş/`null`/`undefined` ise sessiz.
  `useSaveCalculationMutation`'ın tek çağıranı `CalculationResults`; toplu Excel önizleme diyaloğu `onSave`
  override'ı vermediği için KK-5 aynı yoldan karşılanıyor. Barrel'a bağımlılık eklenmemiş.

## KK karşılığı
| KK | Kod | Test | Not |
|---|---|---|---|
| KK-1 | var | BE entegrasyon + FE birim | |
| KK-2 | var | BE entegrasyon + FE birim | |
| KK-3 | var | BE entegrasyon + FE birim | |
| KK-4 | var | BE entegrasyon | FE bağlantısı yalnız QA ile |
| KK-5 | var (KK-1 ile aynı uç ve bileşen) | — | QA ile |
| KK-6 | var | BE entegrasyon | FE bağlantısı yalnız QA ile |
| KK-7 | var | BE entegrasyon (KK-1 testinde WTT kontrolü) | |
| KK-8 | var | BE entegrasyon (`success`, `successCount`, `bulk-reject` `[]`) + FE birim (eksik alan) | |
| KK-9 | var | BE entegrasyon | Bkz. B-5 (b) |

KK dışında davranış eklenmemiş; kapsam dışı biçim/yeniden düzenleme diff'te yok.

## Yetki denetimi (backend)
`yetki-denetcisi` kontrol listesi elle uygulandı (alt ajan başka ajan çağıramıyor). **Bulgu yok.**

- `@PreAuthorize`: değişen iki controller ucunda (`ghg-source/import`, `/{id}/approve`) aynen duruyor
  (`hasAccessCompany(#companyId)` + `USER_ROLES`); `calculate/save` controller'da `DATA_ENTRY_ROLES` + serviste
  `hasAccessCompany` ve `hasAccessFacility`; `bulk-approve` değişmedi. Yeni giriş parametresi yok.
- Başka şirketin kaydı listelenebilir mi: Hayır. Listeye giren her kayıt aynı çağrıda
  `findByCompanyIdAndEmissionId(entity.companyId, id)` ile siliniyor; şirket uyuşmazsa `EMISSION_NOT_FOUND` atılır
  ve yanıt dönmez. Import'ta kaynak `findById(ghgSourceId, companyId)`, tesisler
  `getFacilityListByCompanyIdAndUsername` ile kullanıcıya göre sınırlı; onayda bekleyen kayıt
  `findByIdAndCompanyId` ile yükleniyor. Tesis adı haritası silinen kaydın şirketinden çözülüyor.
- Veri kilidi: üç yolda da programatik `validateNotLocked` yerinde, değişmedi. Yeni entity yok; `listExistEmission`
  `isDeleted = false` filtreli.
- Bilgi (önceden var, bu iş getirmedi): `calculateAndSave` (`EmissionCalculateOrchestrator.java:385`) ve `doApprove`
  (`PendingEmissionApprovalService.java:495`) kaynağı şirket kapsamı olmadan `findById(ghgSourceId)` ile yüklüyor.
  Bu işte sızıntı yaratmıyor (sorgu tesisle sınırlı, silme şirket kapsamlı). `calculateAndSave` tarafını
  IS-202612032133 dalı düzeltiyor.
- Bilgi: Onay uçlarında tesis bazlı kısıt hiç yok (önceden de öyle); onaylayan, şirket içinde atanmadığı bir tesisin
  silinen kaydının toplamını yanıtta görebilir. Analizdeki "şirket kapsamı aynı" kabulüyle uyumlu.

## Merge çakışması — `feature/IS-202612032133-kategori3-tasima-parametreleri`
Bu dalda commit olmadığı için `git merge-tree` yerine ortak dosyalarda `git merge-file -p` ile üç yönlü deneme
yapıldı (çalışma dosyası × `develmaster` × diğer dalın ucu); çıktı geçici dizine yazıldı, worktree'lere dokunulmadı.

| Depo | Ortak dosya | Sonuç |
|---|---|---|
| backend | `EmissionCalculateOrchestrator.java`, `PendingEmissionApprovalService.java`, `EmissionGhgSourceImportService.java`, `EmissionGhgSourceImportServiceDescriptionTest.java`, `docs/PENDING_EMISSION_APPROVAL_API.md` | temiz |
| backend | `docs/README.md` | **1 çakışma** (önemsiz): iki dal da aynı satırın önüne birer indeks satırı ekliyor; ikisi de tutulur |
| frontend | `approve-emission-dialog.tsx`, `pending-emission/types/index.ts`, `types/calculation-form.d.ts` | temiz |

`CompanyEmissionRespDto.java` ve FE `calculation-results/index.tsx` dosyalarına diğer dal dokunmuyor (o dal
`result-table-row.tsx` ve `use-emission-table-data.tsx`'i değiştiriyor).

Anlamsal kontrol (birleşmiş çıktı okunarak): çağrılar tutarlı (üç parametreli `saveCorporateEmission`, beş
parametreli `doApprove`, testte `any()` import'u mevcut). Diğer dalın testleri `ghgSourceImportFile` ve
`approvePending` dönüş değerini kullanmıyor, iki parametreli `saveCorporateEmission` aşırı yüklemesi korunuyor;
imza değişiklikleri o dalı kırmaz. Birleşik hâl derlenip test edilmedi: ikinci birleşen dalda tam test turu koşulmalı.

## Kapsam dışı gözlemler (ayrı iş önerisi; bu işi durdurmaz)
- **G-1 (önceden var):** Aynı istekte aynı tesis + yıl için hem yıllık hem aylık dönem gelirse (Excel import ya da
  çok dönemli `calculate/save`) ikinci kayıt, grubu henüz atanmamış ilk kaydı bulur ve
  `CompanyEmissionOrchestrator.deleteCorporateEmissionForReplace` `emissionGroup` null olduğu için NPE → 500 verir.
  Kod okunarak doğrulandı; bu yüzden sözleşme kural 3'ün import senaryosu uçtan uca çalıştırılamıyor.
- **G-2 (önceden var):** `POST /pending-emission/{id}/approve` gövdesiz çağrılırsa
  `PendingEmissionApprovalService.java:443` `approveRequest.getApprovalReason()` NPE verir (controller
  `@RequestBody(required = false)`).
- **G-3 (olası ürün boşluğu):** `savePending` → `pendingRepo.findDuplicates` farklı türdeki bekleyen kaydı (aylık ↔
  yıllık) bildirimsiz `REJECTED` + soft-delete yapıyor (`PendingEmissionApprovalService.java:156-170`). Bu işin
  konusu olan sessiz silmenin bekleyen kayıt tarafındaki eşi; analizde kapsam dışı. Aynı mekanizma, toplu onayda
  aynı anahtar için yıllık + aylık bekleyen kaydın birlikte bulunmasını da engellediğinden kural 3'ün toplu onaydaki
  kör noktası (aynı istekte oluşan yıllığın sonraki onayla silinip listelenmemesi) normal akışta oluşmuyor.
- **G-4 (olası, önceden var):** Ay metni ekrandan `"03"`, Excel'den `"3"` biçiminde gelebiliyor; `listExistEmission`
  `e.month = :month` ile metin karşılaştırdığı için aynı ayın iki biçimi birbirini değiştirmeyebilir (çift kayıt).
  Doğrulama: ekrandan 2024-03 kaydet, sonra Excel'de `2024-3` satırı yükle, listeyi kontrol et.

## Sonuç
**onaylandı** — kritik ya da önemli bulgu yok; küçük bulgular isteğe bağlı. Commit öncesi yapılacak tek zorunlu iş,
ikinci birleşen dalda `docs/README.md` çakışmasını çözmek ve birleşik hâlde tam test turunu koşmak.
