# 07 — Kod İncelemesi: IS-202612032133 kategori3-tasima-parametreleri

Yazan: Kod İnceleyici · Tarih: 2026-12-04
İncelenen: `sustable-backend` ve `sustable-frontend`, dal `feature/IS-202612032133-kategori3-tasima-parametreleri`,
worktree `is-202612032133`. Commit yok; çalışma ağacı yerel `develmaster` ile karşılaştırıldı (backend 22 değişen +
11 yeni dosya, frontend 15 değişen dosya).

Yöntem: yalnız kod okundu; `mvn` koşulmadı (worktree'de uygulama çalışıyor). Kopya CSV'si (482 satır) kaynak CSV'lerle
betikle karşılaştırıldı. Referans veri soruları yerel `sustable_test` veritabanında salt okunur sorguyla doğrulandı
(`sustable_prod` sorgulanmadı).

## Bulgular

Özet: kritik 0 · önemli 4 · küçük 7.

| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | BE `service/calculator/input/EmissionExcelConsumptionRows.java:160-171` (`numericValue`), `:67` | **Sayıya çevrilemeyen hücre "boş" sayılıyor; satır sessizce atlanabiliyor.** Metin hücresi (`"12,5"`, `"1,250.5"`, `"100 km"`), hata veren formül ya da boolean `null` döner. Tek alanlı birimde (mevcut kaynakların çoğu) açıklama da boşsa `:67` koşulu satırı "veri yok" sayar ve atlar. Senaryo: kullanıcı `/ghg-source/import`'a 12 aylık dosya yükler, Mart hücresi metin biçimli `"1.250,5"`; içe aktarma başarılı döner, Mart kaydı oluşmaz, yıl toplamı eksik kalır. `develmaster`'da aynı dosya bu yolda `BigDecimal.add(null)` ile hata verip hiçbir satırı kaydetmiyordu; yani sessiz kayıp bu dalla geldi (bulk yolunda eskiden de vardı). IK-22 "satır sessizce katılmaz" kuralına aykırı. Çok alanlı birimde kısmen çevrilemeyen satır `ERR572` "boş olamaz" verir (reddediyor, mesaj yanıltıcı). Birim testinde metin hücresi senaryosu yok. | "Boş" ile "sayı değil"i ayır: hücre boş değil ama sayıya çevrilemiyorsa satırı atlamadan dosyayı reddet (satır no + alan adıyla; mevcut `ERR118` biçimi ya da `ERR572` benzeri yeni mesaj — kod seçimi `hata-kodu-ekle` ile). `EmissionExcelConsumptionRowsTest`'e metin hücresi testi ekle (tek alanlı ve çok alanlı). İlgili: **backend-developer** |
| B-2 | önemli (karar gerekli) | BE `service/calculator/BulkEmissionCalculateService.java:256-259` (Kural 3, `ERR259`) | **Veri girişçisi yıllık dönem için birden çok satır yükleyemiyor.** `validateRows` yıllık dönemde 1'den fazla satırı `BULK_CALC_ANNUAL_MULTIPLE_RECORDS` ile reddediyor (mevcut kural, bu dalda değişmedi). Oysa IK-18/IK-33, şablonun "Dönem" notu ("Aynı tesis ve dönem için birden çok satır girebilirsiniz", tüm birimlerde) ve Servis yardım metni ("yıllık dönemde yılın gün sayısı girilir", "her vardiyayı ayrı satırda girin") yıllık dönemde de çok satır vaat ediyor. Senaryo: veri girişçisi "Otobüs (Servis)" kaynağına 2025 yıllık dönem için iki vardiya satırı yükler → `ERR259`. `/ghg-source/import` yolunda aynı dosya kabul ediliyor; iki yol "aynı satır kuralları" (sözleşme §3) demesine rağmen ayrışıyor. KK-14 yalnız aylık senaryoyu kapsadığı için testte görünmedi. | Karar: (a) çarpım formüllü çok alanlı birimde Kural 3 kaldırılır (yıllık dönemde de Σ satır çarpımı), ya da (b) kural kalır; şablon notu ve yardım metni "yıllık dönemde tek satır" diye düzeltilir ve analiz bunu yazar. KK/IK değişikliği **İş Analisti**, sözleşme **Proje Yöneticisi**, uygulama **backend-developer** |
| B-3 | önemli | BE test `Kategori3GirisExcelIntegrationTest.java:457-480`; FE `views/admin/pending-approvals/components/approve-emission-dialog.tsx` | **KK-19'un "onaylayan düzeltir, onay sonrası emisyon hesaplanır" kısmı hiç çalıştırılmadı.** `pendingListCarriesArgumentCodesAndRowCount` yalnız listeyi doğruluyor; `approve` çağıran test yok. QA KK-19'u canlı deneyemedi (veri girişçisi hesabı yok). Aynı işte FE onay diyaloğu köklü değişti: alanlar artık mevcut değerle dolu açılıyor ve **her onayda** `arg0…arg3` geri gönderiliyor (eskiden null = dokunma), eşleme `argument` koduna geçti, `rowCount ≥ 2`'de null gönderiliyor. Bu yol ne testle ne tarayıcıda görüldü; R-3 (HashSet sırası) düzeltmesinin doğrulaması da buna bağlı. | (1) IT: 4 alanlı Servis kaydı `savePending` → `approve` (bir alan override'lı ve override'sız) → `company_emission.arg0…arg3` ve emisyon (KK-9 değeri); `rowCount = 2` kaydında alanlar değişmeden onay. (2) QA: veri girişçisi test hesabıyla E-4 diyaloğu canlı (2 alanlı kopya + 4 alanlı Servis + birleşmiş Excel kaydı). İlgili: **backend-developer**, **qa-developer** |
| B-4 | önemli | FE `views/calculate/create/calculate-dialog/calculation-results/use-emission-table-data.tsx:177-179, 217-219` | **Faaliyet miktarı çipi, eşik aşılmasa da uyarı renginde.** `amountHasDeviation = activityAmountDeviationPercent != null`. Backend bu alanı eşikten bağımsız, önceki kayıt varsa her zaman dolduruyor (`EmissionCalculateOrchestrator.enrichWithActivityAmountDeviations`); eşik kararı `hasDeviation`'da. Senaryo (KK-32): eşik %20, önceki ay 10 t × 100 km, bu ay 20 t × 50 km → sapma %0, `hasDeviation=false`; satır vurgusu ve tooltip çıkmıyor ama miktar çipi turuncu (`warning`). Eşiği tanımlı kaynakta ilk kayıttan sonra çip hiç `primary` olmaz (tasarım E-3: varsayılan `primary`). QA KK-32/33'ü yalnız API'den doğruladı, çip rengine bakılmadı. Not: mevcut alan çiplerindeki aynı mantıktan (`argNDeviationPercent != null`) kopyalanmış; orada da aynı kusur var. | `color` için `item.hasDeviation` kullan (`amountHasDeviation && item.hasDeviation`). Alan çiplerindeki eski koşul ayrı küçük iş olabilir. QA çip rengini ekranda doğrulasın. İlgili: **frontend-developer** |
| B-5 | küçük | BE `service/calculator/EmissionGhgSourceImportService.java:137-178` | Dosyada hiç veri satırı yoksa (ör. doldurulmamış şablon; artık tüm satırlar "tam boş" diye atlanıyor) içe aktarma hiçbir şey kaydetmeden başarılı dönüyor. Bulk yolu aynı durumda hata veriyor (`parsedRows.isEmpty()`, `:129`). | `consumptions` boşsa açık hata dön. İlgili: backend-developer |
| B-6 | küçük | BE `EmissionExcelConsumptionRows.java:78-81`; `messages/exception*.properties` `ERR064` | Excel'de negatif değer hatası satır numarası ve alan adı içermiyor (`ERR064` parametresiz; gönderilen alan adı mesajda kullanılmıyor). Çok satırlı dosyada kullanıcı hatalı satırı bulamaz. Tasarım X-1 satır numarası öneriyordu; sözleşme mevcut mesajı seçti, KK-16 karşılanıyor. | İsteğe bağlı: Excel yolu için satır numaralı mesaj. İlgili: backend-developer |
| B-7 | küçük | BE `service/ghgsource/EmissionGhgSourceService.java:120-122, 622-632` | "Dönem" başlık notu her dilde Türkçe (tasarım X-1: "yorum dili kullanıcı dili"; "Açıklama" notu iki dilli yazılmış, bu not değil). Ayrıca "her satırın çarpımı ayrı hesaplanıp toplanır" cümlesi tek alanlı ve `STOK_` birimlerinde de yazılıyor; `STOK_`'ta alan alan toplanıp formül uygulandığı için cümle yanlış. | Notu kullanıcı diline çevir; çarpım cümlesini yalnız `isProductFormulaMultiArg` birimlerinde ekle. İlgili: backend-developer |
| B-8 | küçük | BE test `Kategori3GirisExcelIntegrationTest.java:483-494` | `adminRecalculationWithTwoArguments` ("KK-21: admin güncellemesi") `admin-update` ucunu çağırmıyor; aynı döneme iki kez `saveDirect` yapıp üzerine yazmayı doğruluyor. KK-21 canlı testte önizlemeyle görüldü ama test adı yanıltıcı, admin-update yolu testsiz. | Testi `adminUpdateAndSave` üzerinden kur ya da adını/DisplayName'ini düzelt. İlgili: backend-developer |
| B-9 | küçük | BE `service/calculator/input/EmissionInputRules.java:22-46` | `isProductFormulaMultiArg` kaçak gaz kategorisini yalnız `DOLUM_YAPILMIS_GAZLAR`, `STOK_` ve atık su adıyla dışlıyor. `FugitiveEmissionCalculateService.calculateEmission` genel dalı çarpım değil (`arg0 × kaçak oranı`, ARG_1 kullanılmaz). Bugünkü referans veride kaçak gazda başka çok alanlı birim yok (`sustable_test`'te doğrulandı: yalnız DOLUM 252, `STOK_` 252, atık su 1), yani bugün etkisi yok; ileride eklenecek çok alanlı kaçak gaz birimi sessizce "çarpım" sayılır ve Excel'de yanlış normalize edilir. | `FUGITIVE_EMISSION` (TPAO_ hariç) kategorisini toptan dışla ya da kurala yorum + koruyucu test ekle. İlgili: backend-developer |
| B-10 | küçük | BE `service/calculator/emission/PendingEmissionApprovalService.java:469-472` | "Birleşmiş Excel kaydında (`rowCount ≥ 2`) alanlar salt okunur" kuralı (K-3, E-4) yalnız FE'de. API'den `arg0…arg3` gönderilirse backend uygular; `rowCount` kayıtta kalır ve değerler "Σ, 1" biçiminden çıkar. Yetki açığı değil (onaylayan zaten yetkili), tutarlılık konusu. | `doApprove`'da `rowCount ≥ 2` iken alan override'ını yok say ya da override gelirse `rowCount`'u temizle. İlgili: backend-developer |
| B-11 | küçük | FE `calculate-form/index.tsx:243-248`, `consumption-data/index.tsx:235` | `argHelps` her render'da yeni nesne olarak geçiyor ve `columns` `useMemo` bağımlılığında; sütun tanımları her render'da yeniden kuruluyor (DataGrid'e gereksiz iş). | `argHelps`'i `useMemo` ile sabitle ya da bağımlılığa dört metni ayrı ayrı koy. İlgili: frontend-developer |

### Kontrol listesi sonuçları (bulgu çıkmayanlar)
- **KK karşılığı:** KK-1…KK-38 (KK-24 hariç) için kod mevcut. KK-19 ve KK-32/33'ün ekran kısmı B-3 ve B-4'e bağlı.
  KK dışı eklenen davranış: H-1 düzeltmesi (bulk önizlemede kaynak ataması) — QA bulgusundan, uygun.
- **Sözleşme:** uç yolları ve yetki ifadeleri değişmedi. DTO alanları (`identifier`, `inputKind`, `methodNote`,
  `argNHelp`, `activityAmount`, `activityUnit`, `rowCount`, `activityAmountDeviation*`, `arguments[].argument`) BE ve FE'de
  aynı ad ve türde. `ERR572` sözleşme değişiklik kaydıyla uyumlu; tr mesajı `\uXXXX` kaçışlı. `rowCount` yanıt
  DTO'suna MapStruct örtük eşlemesiyle geçiyor (`CompanyEmissionMapper.toCalculateDto`); çalışıyor, açık `@Mapping` yok.
- **Kopya verisi:** CSV 482 satır × 32 sütun; kategori dağılımı 120/120/120/120/1/1. 480 taşıma satırının
  step1/2/3 kodları, adları, gaz değerleri, dönemi, birimi ve referans metni kaynak `TON_X_KM` satırlarıyla birebir
  (fark 0, mükerrer anahtar 0). 3.3 satırları kaynak "Otobüs (Genel)" değerlerini taşıyor (0,10151 · 2025–2030; WTT
  0,02649 · 2024–2030), ad/alan/referans sözleşme K-1 ile aynı.
- **Migration:** yeni `V54_4` dosyası yalnız `data_init_history` kaydı ekliyor; mevcut migration düzenlenmedi.
  `Kategori3GirisKopyaMigration` tek transaction'da (`DataMigrationRunner.run`), ön koşul ve sayım tutmazsa hata
  veriyor, WTT bağı yalnız yeni step4'lere yazılıyor, mevcut sabit ve bağlara dokunmuyor. Şema değişikliği ve yeni
  entity yok. R-1 ön koşul sayımı yerel kopyalarda tutuyor (`sustable_test`, `ziraat*`, `tanap*`, `vakifbank`, `tvf`,
  `turk_altin`, `zk_yeni`, `sustable_production_platform`: 120/120/120/120 + `EC_BUS` 1/1); gerçek ortamlarda
  backend raporundaki sorgu yine çalıştırılmalı. R-2: merge öncesi `surum.py` yeniden koşulmalı (`test` ve PCAF
  dallarında `V55`–`V59` var).
- **Doğruluk:** `isProductFormulaMultiArg` bugünkü referans verideki tüm çok alanlı birimlerle tutarlı (çarpım:
  kiralama/ürün "Adet × …", yatırım, `PASSENGER_KM`, yeni kopyalar; hariç: `STOK_`, DOLUM, atık su, Tanap). Normalize
  saklamada çarpım korunuyor; `company_emission.arg0…arg3` sınırsız `numeric`, yuvarlama kaybı yok. Sapma: referans
  tek önceki kayıttan (ortalama değil), ×12/÷12 yalnız çarpıma uygulanıyor.
- **Performans:** yeni N+1 yok; hesapta dönem başına ek sorgu yok (step4 bir kez okunuyor). Migration açılışta bir kez.
- **Frontend kuralları:** tr/en anahtarları eksiksiz; barrel'a ekleme yok; `libs/` değişmedi; yeni bileşen yerine
  mevcut `Alert`/`Chip`/`Tooltip` kullanılmış. `ConsumptionData`'nın su ayak izi kullanımları varsayılan davranışta.
- **Testler:** 44 yeni/uyarlanmış backend testi gerçek değerleri doğruluyor (boş assert yok). Eksikler B-1, B-3, B-8.
  FE'de bu ekranlar için birim testi altyapısı yok (mevcut durum).
- **Kapsam dışı değişiklik:** yok.

## QA gözlemleri

### O-1 — Aylık Excel yüklenince aynı tesis/yılın yıllık kaydı kayboluyor
**Sonuç: bu daldan kaynaklanmıyor; `develmaster`'da da var, bilinçli mevcut kural.**
- Kaynak: `repository/CompanyEmissionRepository.java:83-95` `listExistEmission` — aynı kaynak + tesis + step4 + yıl için
  `e.month = :month or e.month = '0'` (aylık kaydederken yıllık kayıt da "mevcut" sayılır) ve tersine
  `:month = '0' and e.month <> '0'` (yıllık kaydederken tüm aylık kayıtlar). `EmissionCalculateOrchestrator.saveCorporateEmission`
  (`:150-209`) bulunan kayıtları `deleteCorporateEmissionForReplace` ile soft-delete edip yenisini yazar.
- Bu sorgu ve `saveCorporateEmission` dalda **değişmedi** (diff'te yok; sorgu koşulu 2025-01 tarihli). Ekrandan kayıt
  (`calculate/save`) ve onay da aynı metottan geçer; Excel'e özgü değil. Dalın Excel değişikliği yalnız aynı dönemin
  satırlarının birleştirilmesini etkiliyor, silme kararını değil.
- Anlamı: bir kaynak + tesis + yıl için ya tek yıllık kayıt ya aylık kayıtlar tutulur (çift sayımı önler). Sorun
  silmenin sessiz olması. Bu işte ekrandaki yardım metinleri kullanıcıyı "çok sevkiyat için Excel"e yönlendirdiği için
  yıllık kaydı olan kullanıcı aylık Excel yükleyince yıllık verisini fark etmeden kaybedebilir.
- Öneri (bu işin kapsamı dışında, ayrı iş): üzerine yazmadan önce uyarı/onay ya da içe aktarma sonucunda "N yıllık
  kayıt aylık kayıtlarla değiştirildi" bilgisi. İlgili not: `/ghg-source/import` aynı dosyada aynı tesis/yıl için
  hem yıllık hem aylık satırı kabul ediyor (bulk yolundaki `BULK_CALC_MIXED_PERIOD_TYPE` kontrolü burada yok); aynı
  kural nedeniyle biri diğerini siler ve hangisinin kalacağı gruplama sırasına bağlıdır (mevcut davranış).

### O-2 — Tesis seçilmeden GHG kaynağı kaydında "You are not authorised…" mesajı
**Sonuç: bu dalla ilgisi yok; mevcut davranış.** Mesaj FE'den değil backend'den geliyor (`ERR001`):
`AuthenticationMethodService.hasAccessFacility` (`:116-131`) tesis `null`/boş listeyken `ACCESS_DENIED` fırlatıyor.
FE GHG kaynağı formunda tesis zorunluluğu doğrulaması olmadığı için istek gidiyor. Ayrı küçük iş: FE'de tesis
zorunlu doğrulaması (frontend-developer).

## Yetki denetimi (backend)
Derin IDOR taraması Direktör'ün ayrıca çalıştırdığı `yetki-denetcisi`'nde; burada kontrol listesi diff üzerinde
uygulandı, **bulgu yok**:
- Controller değişikliği ve yeni uç yok; `@PreAuthorize` ifadeleri aynı.
- H-1 düzeltmesi doğru yerde: `BulkEmissionCalculateService.calculateFromExcel` dosyayı okumadan önce
  `validateDataEntryGhgSourceAccess(companyId, ghgSourceId)` çağırıyor; kayıt adımı aynı yardımcıyı kullanıyor
  (davranış değişmedi). Kaynak iki Excel yolunda da şirket kapsamıyla yükleniyor (`findById(ghgSourceId, companyId)`).
- İçe aktarmada tesis kontrolü (kaynağın tesisleri + kullanıcının tesisleri) ve dönem kilidi (`validateNotLocked`)
  yerinde; satır okuma kuralları bunlardan önce çalışıyor ama veri yazmıyor.
- Yeni yanıt alanları (`methodNote`, `argNHelp`, `activityAmount`, `rowCount`, `argument`) referans metin ya da
  kullanıcının kendi kaydından türetiliyor; başka şirket verisi taşımıyor. `rowCount` istemciden geliyor, yalnız
  gösterim amaçlı (B-10).
- Yeni entity yok; kopyalar `persist` ile ekleniyor, silme yok.
- Kapsam dışı mevcut durum (bilgi): `/ghg-source/import` onay/sapma/kanıt kontrolü yapmıyor (analizde kayıtlı).

## Sonuç (ilk tur)
**düzeltme gerekli** — kritik bulgu yok; B-1, B-3, B-4 birleştirmeden önce düzeltilmeli, B-2 için İş Analisti/PY kararı
gerekli. Küçük bulgular (B-5…B-11) isteğe bağlı.

## Tekrar kontrol (2026-12-04)

Kapsam: yalnız düzeltilen bulgular ve kullanıcı kararıyla eklenen iki iş (B-2, IDOR). Tüm diff baştan incelenmedi.
Yöntem: kod okuma; `mvn` koşulmadı (worktree'de QA backend'i çalışıyor). Test sonucu geliştirici raporundan alındı
(tam tur 2792 test, 0 hata); bu turda bağımsız olarak doğrulanmadı.

| Bulgu | Durum | Kanıt |
|---|---|---|
| B-1 (önemli, BE) | **kapandı** | `EmissionExcelConsumptionRows.java:166-180` `argumentValue`: boş hücre `null`, dolu ama sayıya çevrilemeyen hücre (metin, mantıksal, hata hücresi) `ERR118` + satır no + alan adı. `read` (:59-85) artık tek alanlı birimde de satırı atlamıyor; tamamen boş satır atlama davranışı korunmuş. İki Excel yolu aynı okuyucuyu kullanıyor, araya hata yutan `catch` girmiyor. Birim testleri 4 adet, IT 3 adet (`importRejectsNonNumericCellInSingleArgumentSource`, `importRejectsNonNumericCellInCopy`, `bulkPreviewRejectsNonNumericCell`); kayıt oluşmadığı da doğrulanıyor. `ERR118` tr/en metni iki parametreyle uyumlu. |
| B-2 (önemli, karar) | **kapandı** | `BulkEmissionCalculateService.validateRows` (:243-266): `ERR259` kuralı kaldırıldı, `ERR257`/`ERR258`/`ERR260` duruyor. Yıllık satırlar `EmissionExcelConsumptionRows.aggregate` ile aylıkla aynı yoldan birleşiyor. IT `bulkPreviewMergesAnnualRows` (2.000 ton-km, `rowCount = 2`, açıklamalar birleşik). Doküman güncel (`docs/EMISSION_INPUT_GUIDE_API.md` §3.7). Bkz. YB-1, YB-2, YB-3. |
| B-3 (önemli) | **kapandı** (backend) | Onay yolu artık test ediliyor: `approveShuttleWithAndWithoutOverride` (override'sız 8,0396 t; ARG_2 düzeltmesiyle oranlı sonuç, alanlar argument koduna göre), `approveFreightCopyWithCorrectedDistance` (10 t × 300 km → 2,63844), `approveMergedExcelRecordKeepsArguments`. Testler `approvePending` servis çağrısıyla kaydın `company_emission`'a düştüğünü ve bekleyen kaydın `APPROVED` olduğunu doğruluyor. FE diyaloğunun (`approve-emission-dialog.tsx`) otomatik testi yok; ekran doğrulaması QA'nın KK-19 turunda kalıyor. |
| B-10 (küçük) | **kapandı** | `PendingEmissionApprovalService.doApprove` (:466-487): `rowCount ≥ 2` kayıtta `arg0…arg3` override'ı uygulanmıyor (log ile), dönem ve açıklama uygulanıyor. Test: override 5/5 → kayıt 2000/1, 1,75896. Doküman: `docs/PENDING_EMISSION_APPROVAL_API.md` başlık notu. |
| B-4 (önemli, FE) | **kapandı** | `use-emission-table-data.tsx:217-222`: faaliyet miktarı çipi yalnız `amountHasDeviation && item.hasDeviation` iken `warning`. Sapma satırı listesi değişmedi. |
| B-11 (küçük, FE) | **kapandı** | `calculate-form/index.tsx:94-102`: `argHelps` `useMemo([unit])`; `unit` de `useMemo`'lu, `consumption-data` `columns` bağımlılığı artık sabit. |
| IDOR (önceden var olan; KK-40) | **kapandı** | `EmissionCalculateOrchestrator.calculateAndSave` (:368-369) ve `calculate` (:444-447) kaynağı `findById(ghgSourceId, companyId)` ile yüklüyor; başka şirketin kaynağı `ERR066`. `calculate` başında `validateDataEntryGhgSourceAccess` var. IT `otherCompanySourceIsRejected` iki ucu ve "kayıt oluşmadı"yı doğruluyor, kendi kaynağıyla kayıt çalışıyor. Bkz. YB-2. |
| B-5, B-6, B-7, B-8, B-9 (küçük) | **açık** | Bu turda ele alınmadı (isteğe bağlıydı); geliştirme raporlarında karşılığı yok. Birleştirmeyi engellemez. |

### Düzeltmelerin yan etkisi

- **IDOR düzeltmesi mevcut akışı kırmıyor.** `calculate`/`calculateAndSave`'i çağıran dört yer var: controller'ın iki
  ucu, `BulkEmissionCalculateService` (aynı `companyId`) ve `EmissionUpdateOrchestrator.updateAndSave` (istekteki
  `companyId`). Onay (`doApprove`), `/ghg-source/import` ve yeniden hesaplama işi bu iki metottan geçmiyor. Yerel
  kopyalarda (`sustable_production_platform` 6001, `tanap` 2475 aktif kayıt) kaynağı başka şirkete ait emisyon kaydı
  ve şirketsiz kaynak sayısı 0; yani şirketler arası meşru kullanım yok.
- `doApprove` kaynağı hâlâ şirket kapsamsız `findById` ile yüklüyor; kaynak kimliği kullanıcıdan değil, şirketi
  doğrulanmış bekleyen kaydın saklı isteğinden geldiği için açık değil.
- `bulk-excel`'de veri girişçisi kontrolü iki kez çalışıyor (servis + `calculate`); tek `exists` sorgusu, etkisi yok.

### Yeni bulgular

| # | Önem | Depo | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|---|
| YB-1 | küçük (olası) | backend | `BulkEmissionCalculateService.java:243-266` | IK-50 sınırın "çarpım formüllü çok alanlı birimlerde" kalktığını söylüyor; kod `ERR259`'u tüm birimlerde kaldırdı. Tek alanlı birimde toplam doğru. Çarpım dışı çok alanlı birimlerde (`STOK_`, kaçak gaz dolumu, atık su arıtma, Tanap) yıllık çok satır artık alan alan toplanıyor; bu, aylık dönemde ve `/ghg-source/import`'ta zaten olan davranış, `bulk-excel` yıllıkta yeni. | İş Analisti IK-50'yi netleştirsin: "tüm birimler" ise metin düzeltilsin; değilse çarpım dışı çok alanlı birimlerde yıllık tek satır kuralı korunsun. |
| YB-2 | küçük | backend | `Kategori3GirisExcelIntegrationTest.java:676-742` | KK-39 ve KK-40'ın bir kısmı doğrudan test edilmiyor: (a) Servis kaynağında yıllık iki vardiya (393.750 yolcu-km) ve aynı dosyanın `/ghg-source/import` ile aynı sonucu vermesi; (b) veri girişçisinin atanmamış kaynakla `/calculate` çağrısının reddi (toplu Excel testi servis kendi kontrolünde düştüğü için bu satıra ulaşmıyor). Kod yolları ortak olduğundan risk düşük. | İki kısa test eklenmeli ya da QA KK-39/KK-40'ı bu senaryolarla koşmalı. |
| YB-3 | küçük | backend | `BulkEmissionCalculateService.java:239` | `validateRows` Javadoc'unda "Yıllık veri ise yalnızca 1 satır olabilir" maddesi kaldı; `parseSheet` Javadoc'u `ERR118`'i anmıyor. | Javadoc güncellenmeli. |

### Sonuç (tekrar kontrol)
**onaylandı** — kritik ve önemli bulgu kalmadı. B-1, B-2, B-3, B-4, B-10, B-11 ve IDOR kapandı. Açık kalanlar küçük:
B-5…B-9 ile YB-1…YB-3; YB-1 için İş Analisti'nin IK-50 netleştirmesi, KK-19 ekran adımı ile KK-39/KK-40 için QA turu
önerilir.

## Son kontrol (2026-12-04, commit öncesi)

Kapsam: yalnız B-5…B-9 düzeltmeleri. Yöntem: kod okuma ve yerel veritabanı kopyalarında referans veri sorgusu;
`mvn` koşulmadı. Test sonucu geliştirici raporundan (tam tur 2799 test, 0 hata); bağımsız doğrulanmadı.

**Hata kodu numaraları değişti:** inceleme sırasında (12:13) kodlar yeniden numaralandı; `ERR572`–`ERR576` `test` ve
`feature/pcaf-yeniden-yazim` dallarında başka mesajlarla dolu olduğu için boş alan `ERR572` → `ERR577`, veri satırı yok
`ERR573` → `ERR578`, Excel'de negatif `ERR574` → `ERR579`. Aşağıdaki kontrol yeni numaralarla yapıldı. Bu dosyanın
önceki bölümlerinde ve `06-test-raporu.md`'de geçen `ERR572` artık `ERR577`'dir.

| Bulgu | Durum | Kanıt |
|---|---|---|
| B-5 (küçük) | **kapandı** | Hiç veri satırı yoksa iki yol da `ERR578` (`EMISSION_EXCEL_NO_DATA`) veriyor: `EmissionGhgSourceImportService.java:180-183`, `BulkEmissionCalculateService.java:131-133` (önceden `UNEXPECTED`). IT `emptyTemplateIsRejected` doldurulmamış şablonu iki yolda da deniyor. |
| B-6 (küçük) | **kapandı** | `EmissionExcelConsumptionRows.java:80-85`: negatif alan `ERR579` + satır no + alan adı. Ekran yolu `ERR064` aynı (`ICorporateEmissionCalculateService.java:641`). Testler parametreleri de doğruluyor (`"2", "km"`). `01-analiz.md` KK-16 İş Analisti tarafından güncellenmiş. |
| Hata kodları | **uygun** | `ExceptionConstants.java:124-130`; `exception.properties:412-414`, `exception_tr.properties:410-412`. TR dosyasında ASCII dışı karakter yok (`\uXXXX` kaçışlı; çözülmüş metinler doğru), yinelenen kod yok, `{0}`/`{1}` sırası iki dilde tutarlı, tek tırnak yok. Worktree'de `ERR572`–`ERR576` kalıntısı yok; yerel `develmaster` `ERR571`'de bitiyor. |
| B-7 (küçük) | **kapandı** | `EmissionGhgSourceService.periodNote` (:717-734): biçim cümlesi ve çok satır cümlesi TR/EN; çarpım formüllü birimde "her satırın çarpımı", diğerlerinde "alan alan toplanır". Dil seçimi "Açıklama" notuyla aynı (`SystemLanguage.getUserLoginLanguage()`). IT `periodNoteFollowsLanguageAndUnit`. Bkz. SK-2. |
| B-8 (küçük) | **kapandı** | `adminUpdateRecalculatesCopyAndShuttle` gerçek `POST /v1/emission-calculator/calculate/admin-update` ucunu MockMvc ile çağırıyor; kopyada 5 × 100 → 0,43974, Servis'te 2/40/30/22 → ≈ 5,3597; alan eşlemesi `assertArgs` ile doğrulanıyor. |
| B-9 (küçük) | **kapandı** | `EmissionInputRules.isProductFormulaMultiArg` (:38-61): `FUGITIVE_EMISSION` kategorisinde `TPAO_` ile başlamayan step1'ler çarpım dışı. Bu, `FugitiveEmissionCalculateService.calculate` (:53-63) ile aynı ayrım: `TPAO_` standart çarpıma, diğerleri yalnız `ARG_0` × kaçak oranı kullanan genel dala gidiyor. `step1 == null` davranışı korunmuş. Birim testleri iki yönü de kapsıyor. |

### "Hiçbir mevcut birimin sonucu değişmiyor" iddiası

- **Referans veride doğru.** `sustable_test` (Flyway + referans veri): çok alanlı kaçak gaz birimi 505; tamamı zaten
  ad kuralıyla dışlanmış (`STOK_KG`, `DEVICE_GAS_CAPACITY_AMOUNT_OF_GAS_FILLED`, `FE_WASTE_WATER_TREATMENT`). Yeni
  kuraldan etkilenen birim 0. Koruyucu test `fugitiveRuleChangesNoExistingUnit` aynı sorguyu koşuyor.
- **`TPAO_` birimleri çarpım kalıyor.** Yerel kopyalarda (`vakifbank`, `ziraat`) kaçak gaz kategorisinde çok alanlı
  1 `TPAO_` birimi var; kural onu eskisi gibi çarpım sayıyor.
- **Müşteri verisinde 2 birim etkileniyor, doğru yönde (iddia referans veriyle sınırlı).** `tanap` kopyalarında
  `FE_CUSTOM_PIPELINE_DEFAULT` (3 alan, 1 aktif kaynak) ve `FE_CUSTOM_IR` (3 alan) ad kuralına takılmıyor. Düzeltmeden
  önce bu dal onları çarpım sayacaktı; şimdi `develmaster`'daki gibi davranıyorlar (faaliyet miktarı yok, alan bazlı
  sapma, Excel'de alan alan toplam). Yani `develmaster`'a göre davranış değişmiyor; B-9 dalın etki alanını daraltıyor.
- Kural emisyon hesabının kendisine girmiyor; yalnız faaliyet miktarı, sapma tabanı, Excel satır birleştirme ve Dönem
  notu cümlesini belirliyor (`EmissionCalculateOrchestrator.java:609, 707`, `EmissionExcelConsumptionRows.java:102`,
  `EmissionGhgSourceService.java:719`).

### Yeni bulgular

| # | Önem | Depo | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|---|
| SK-1 | küçük | backend | `05-gelistirme-backend.md` "Hata kodu numaralarının kaydırılması" | Yeniden numaralamadan sonra derleme/test koşusu raporda yok; 2799/0 tam turu önceki numaralarla alınmış görünüyor. Değişiklik sabit değeri ve metin düzeyinde, testler sabit adıyla doğruluyor; risk düşük. | Commit öncesi `mvn -o -q -DskipTests compile` ve hedefli koşu (`Kategori3Giris*`, `EmissionExcelConsumptionRows*`) bir kez tekrarlanmalı. |
| SK-2 | küçük | backend | `Kategori3GirisExcelIntegrationTest.java` (`freightTemplateLayout`, `periodNoteFollowsLanguageAndUnit` son blok) | İngilizce not doğrulaması ortam diline dayanıyor ("Test bağlamı İngilizce"); test İngilizceyi açıkça ayarlamıyor. JVM varsayılan dili Türkçe olan bir makinede/CI'da iki test kırılır. | İngilizce bloğu da `LocaleContextHolder.setLocale(ENGLISH)` ile sabitlenmeli. |
| SK-3 | küçük | backend | `EmissionGhgSourceService.java:711-716` | `addHeaderComment`'in Javadoc'u `periodNote`'un üstünde kaldı; art arda iki Javadoc bloğu var. | Yorum `addHeaderComment`'in üstüne taşınmalı. |

### Sonuç (son kontrol)
**onaylandı** — B-5…B-9 kapandı; kritik ve önemli bulgu yok. Açık kalanlar küçük: YB-1…YB-3 (önceki tur) ve
SK-1…SK-3. Commit öncesi yalnız SK-1 (yeniden numaralama sonrası derleme + hedefli test) önerilir.
