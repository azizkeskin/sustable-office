# 07 — Kod İncelemesi: IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: Kod İnceleyici · Tarih: 2026-11-23 · İncelenen:
- `sustable-backend` worktree `.claude/worktrees/is-202611231305`, dal `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme`,
  taban `develmaster` (`0eeebf7a`, birleşme tabanıyla aynı). Commit yok; çalışma ağacı diff'i (44 değişen + 18 yeni dosya).
- `sustable-frontend` worktree `.claude/worktrees/is-202611231305`, aynı dal, taban `develmaster`. Commit yok; 25 değişen + 5 yeni dosya.
- Kapsam dışı (Direktör): `tpao` dalı, G-8, G-14. Admin/AI/medya deposunda değişiklik yok.

## Özet
Sözleşme (S-1…S-8, V-1…V-7) büyük ölçüde birebir uygulanmış. G-6 yetkisi doğru. `SKIPPED_LOCKED`, enum'u kullanan
tüm backend yollarında (oluşturma, başlangıç, uygulamaya geçiş, bitiş, bildirim, DTO bayrakları) ve ön yüzde (renk,
etiket, detay) ele alınmış. Faktörler yerinde UPDATE edilmiyor. Birleştirmeyi engelleyen kod hatası bulmadım. Birleştirmeden
önce kapanması gereken dört önemli konu var: G-1 karar kapısı, KK-51'in kg yolu, KK-117 için Excel dosyası testi ve
KK-118 toplam kapsamının teyidi.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | `V57__tpao_dalga0_faktor_verisi.sql:15`, `init/migration/migrations/carbon/dalga0/FlareNaturalGasValueMigration.java` | **KK-149 karar kapısı açık.** D-1 değer düzeltmesi (yeni faktör satırı + eski satırın `superseded_by_id` ile işaretlenmesi) dalda ve açılışta otomatik çalışıyor. G-1 betiği hiçbir ortamda çalıştırılmadı (05-backend tablosu "bekliyor"). Senaryo: TPAO'da doğal gaz flare kaydı varsa, birleştirmeden sonra o şirketin yaptığı her yeniden hesaplama (GWP_UPDATE/OTHER dahil) `EmissionStep4.getEmissionConstant` üzerinden yeni faktörü seçer ve kaydı sessizce değiştirir. Bu da KK-149'un "düzeltme durur, kullanıcıya gidilir" kuralını çiğner. | Onay kapısı 2'den önce G-1 sonuçları (TPAO + ana canlı) 05-backend'e işlenmeli. Bölüm 1 > 0 ise sınıf ve V57'deki satır kaldırılmalı. Bu ayrıştırma hazır, yalnız uygulanması gerekiyor. İlgili: Direktör / backend-developer. |
| B-2 | önemli | `init/indirect/UseOfProductEmissionFuelDataInitializer.java` (`initCrudeOilBbl`), veri `ipcc_2006_ham_petrol_bbl.csv` | **KK-51 kısmen karşılanmıyor.** "5.1 ham petrol kaydında 'Adet' alanı istenmez" kuralı yalnız yeni bbl biriminde sağlanıyor. Mevcut kg birimleri ("Adet × kg", iki argüman) yeni tanımda seçilebilir durumda. Senaryo: kullanıcı 5.1 › Ham Petrol › kg seçer → G-12 zorunluluğu nedeniyle "Adet" boş bırakılamaz, KK-51 bu yolda başarısız olur. Geliştirici bunu açık nokta 2'de bildirdi; karar alınmadı. | Var olan mekanizmayla, eski kayıtları değiştirmeden çözülebilir: tek argümanlı kg birimi eklenir, iki argümanlı kg birimleri `new_source_selectable=false` ile kapatılır (S-45 korunur). Karar İA/PM'de. Alternatif: KK-51 İA tarafından "bbl yolu" ile sınırlandırılır. İlgili: İş Analisti / Proje Yöneticisi → backend-developer. |
| B-3 | önemli | `util/Iso14064VerificationExcelUtils.java:146, 546, 563`; `service/calculator/recalculation/EmissionRecalculationTrail.java:44` | **KK-117 / KK-150 dosya düzeyinde test edilmedi.** Y–AD sütunları (formüller, renk biçimlendirmesi, sütun sırası 22–27) ne otomatik testte ne de QA'da doğrulandı. Ayrıca `previousTotal` hesabı için bir **olası** sapma var: değişmemiş satırların bugünkü değerini kullanıyor. Senaryo: yeniden hesaplamadan sonra gruba yeni bir satır eklenirse ya da bir satır elle düzeltilirse Y "hemen önceki değer" olmaktan çıkar, AA farkı yeniden hesaplamaya ait olmayan değişikliği de içerir. | Excel'i üretip hücreleri (Y, Z `=X`, AA, AB, AC, AD) Apache POI ile okuyan bir entegrasyon testi yazılmalı: KK-150 senaryosu 100→120→110 ve kilitli/izsiz grup. Y için "talepte yazılan satırların eski değerlerinin toplamı + talepte yazılmayan satırların o anki değeri" yerine talep anındaki grup toplamı anlık görüntüsü saklanabilir. Kabul edilen bir yaklaşımsa 05-backend'e not olarak yazılmalı. İlgili: backend-developer, qa-developer. |
| B-4 | önemli (olası) | `repository/CompanyEmissionGroupRepository.java:43` (`sumTotalByCompanyAndPeriod`) | **KK-118 toplam kapsamı teyit edilmedi.** Sözleşme toplamı "envanter ekranı ve doğrulama Excel'inin kullandığı tanım" olarak bağlıyor. Sorgu WTT gruplarını dahil ediyor, onay bekleyen kayıtları hariç tutuyor; kategori ya da kapsam filtresi yok. Envanter ekranı WTT'yi ayrı gösteriyor ya da hariç tutuyorsa, ekrandaki "önceki/yeni toplam" envanter toplamıyla tutmaz. Doğrulama: aynı şirket-yıl için `/emission/inventory` toplamı ile bu sorgunun sonucunu karşılaştır (WTT kaydı olan bir şirkette). | Envanter toplamını üreten mevcut DAO/servis metodu yeniden kullanılmalı ya da fark testle sabitlenmeli. İlgili: backend-developer. |
| B-5 | küçük | `service/calculator/recalculation/EmissionRecalculationStepService.java:281` | `SKIPPED_LOCKED`'da kalemlere sabit Türkçe uyarı yazılıyor ("Yıl CARBON kilitli; satır yazılmadı"). Senaryo: en arayüzde satır tablosu bu uyarıyı gösteriyorsa metin Türkçe kalır. | Mesajı `text-message{,_tr}` anahtarıyla üretmek ya da uyarıyı boş bırakmak (durum zaten `SKIPPED`). |
| B-6 | küçük | FE `services/emission-recalculation/types/index.ts:10, 14` | "GEÇİCİ … henüz sabit değil" ve "sözleşme onayı bekliyor" yorumları kalmış. Sözleşme değişiklik kaydı #2 bu notun kaldırılmasını istiyor. | Yorumlar sadeleştirilmeli. İlgili: frontend-developer. |
| B-7 | küçük | `dalga0/EmissionFactorDataPatch.java:149–158` | `describeFactor` yorumu "geçerli (yerine geçilmemiş) faktörler" diyor, ama SQL `superseded_by_id is null` koşulunu içermiyor; eski satırların da birim/referans metni değişiyor. Bugünkü sırada (metin → D-1) zararsız, çünkü yalnız metin. | Ya yorum düzeltilmeli ya da koşul eklenmeli. Sonraki migration'larda yanlış varsayımı önler. |
| B-8 | küçük (olası) | `repository/admin/EmissionFactorAdminRepository.java:45` (`findVersionRows`) | Admin faktör ekranı `superseded` satırı ayrı bir sürüm olarak, aynı dönemle listeleyebilir. Senaryo: admin eski (yerine geçilmiş) satırı düzenler, hesap bu satırı seçmediği için değişiklik etkisiz kalır. Doğrulama: admin panelinde doğal gaz flare faktörünü açıp sürüm listesine bakmak. | Sürüm sorgusuna `c.supersededById is null` koşulu eklenebilir ya da satır "yerine geçildi" diye işaretlenebilir. Ayrı iş de olabilir. |
| B-9 | küçük | `repository/EmissionStep{1..4}Repository` filtreleri | Kapatma yalnız listelemede uygulanıyor. Kapalı bir step4 kimliği API'ye doğrudan gönderilirse yeni kaynak tanımlanabilir. Sözleşme bunu istemiyor; yalnız bilgi. | Gerekirse kaynak oluşturmada sunucu tarafı kontrol ayrı bir işte eklenir. |
| B-10 | küçük | FE `views/calculate/create/calculate-dialog/calculate-form/index.tsx:139` | `if (!unit) return;` sessizce dönüyor. Birim listesi yüklenmeden "Hesapla"ya basılırsa kullanıcı geri bildirim almaz. | Snackbar ya da düğmeyi devre dışı bırakmak. |
| B-11 | küçük (mevcut, kapsam dışı) | `controller/history/EmissionHistoryController.java:33` | `/emission/history/save` yazma ucunda `@CheckDataLock` yok; DTO `period` taşıyor. Kilitli yıl için geçmiş emisyon yazılabilir. Bu iş istemedi, sözleşme yalnız şirket erişimini kapsıyor. | Ayrı iş olarak Direktör'e bildirim. |

## Kontrol listesi sonuçları
1. **KK karşılığı:** KK-26/27/28/31/50/52/58/65/66/67/68/71/72/75/76/79/116/118/119/144/145/150 için kod var. KK-51 kısmen (B-2).
   KK-77 yalnız mekanizma (taşıma elle, G-1'e bağlı). KK-117 test edilmedi (B-3). KK-30/73/74 S-30'a bağlı, bilinçli olarak kısmi.
   KK dışı davranış eklenmemiş.
2. **Sözleşme:** S-1/S-2 `{id, name, kind}`, `includeId` step1…4, S-4 `newSourceClosed`, S-5 SpEL, S-6 `reasonType`/
   `reasonDescription` (kırpılmış 5–500, `ERR545`/`ERR546`; sözleşmedeki "ERR525" notu develmaster'da son kod ERR544 olduğu
   için doğru güncellenmiş), S-7 dört toplam alanı yalnız `COMPLETED*` iken dolu, `SKIPPED_LOCKED` S-6/S-7 davranışı, S-8 faktör
   adları: hepsi birebir. FE tipleri aynı alan adlarını ve türleri kullanıyor (`LOCKED_SKIPPED_STATUS = "SKIPPED_LOCKED"`).
3. **Yetki:** aşağıda.
4. **Veri:**
   - V55–V57 yeni dosyalar, numaralar develmaster'daki son V54'ün devamı. `ADD COLUMN IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS`
     ile idempotent. Geri alınamaz işlem yok; yeni kolonlar null ya da varsayılan `true`, mevcut veriye etkisi yok.
   - Uygulanmış CSV'ler (`sabit_yanma_tpao`, `sizinti_tpao_2`, `purchase_goods_tpao`) değiştirilmemiş, checksum taşıması
     gerekmiyor. Yeni CSV anahtarları (`sabit_yanma_flare_hacim`, `uop_ipcc_2006_ham_petrol_bbl`) `CsvBackedDataMigration` ile
     sha256 checksum alıyor. Java migration'ları sabit `"v1"` döndürüyor; kod değişirse checksum hatası vermez (bilinçli tercih).
   - Idempotentlik: `DataMigrationRunner` her anahtarı yalnız `applied_at is null` iken ve tek transaction içinde çalıştırıyor.
     Ayrıca `supersede` aynı değerlerde ve yalnız `superseded_by_id is null` satırlarda çalışıyor, `closeForNewSources`
     `and new_source_selectable` koşuluyla sınırlı, metin güncellemeleri yerinde. İkinci çalıştırma yan etki üretmez.
     Bulunamayan kimlik atlanıyor, yani (b) yolu (CSV'yi hiç yüklememiş ortam) sorunsuz.
   - Faktör düzeltme kuralı: değer yalnız `supersede` ile yeni satır olarak ekleniyor (referans, hesap sabitleri ve gaz
     satırları kopyalanıyor); eski satır silinmiyor. Kimlikler (`identifier`) değişmiyor. Faktör seçimi tek noktada
     (`EmissionStep4.getEmissionConstant`) yerine geçilmiş satırı dışlıyor, yeniden hesaplama da bu yolu kullanıyor.
     Yerinde UPDATE yalnız metin, birim etiketi ve bayrak kolonlarında yapılıyor.
   - Entity'ler: yeni entity yok; değişen entity'lere yalnız kolon eklendi.
5. **Doğruluk:** `differencePercent` `BigDecimal`, HALF_UP ve 2 ondalıkla hesaplanıyor; `oldTotal = 0` olduğunda null.
   Toplamlar `NUMERIC`. Gaz değeri `DECIMAL128` ile hesaplanıyor. B-3 ve B-4 olası sapmalar.
6. **Performans:** S-8 faktör adları sayfa başına tek toplu sorguyla, Excel izi grup kimlikleri için tek sorguyla alınıyor.
   `/database` ucuna veritabanı başına iki `exists` sorgusu eklendi (liste küçük, kabul edilebilir). Döngüde repository
   çağrısı ya da N+1 görmedim. FE'de `useDatabaseNewSourceClosed`, `DatabaseInput` ile aynı sorgu anahtarını kullandığı için
   ek istek yok; bağlam değeri `useMemo` ile sarılmış.
7. **Frontend kuralları:** barrel'a ağır bağımlılık eklenmemiş (`utils/index.ts`'e yalnız `labels`). tr/en anahtar kümeleri
   `emission-recalculation.ts` ve `common/emission-form.ts` için birebir aynı. Alias ve import sırası uygun. Katalog bileşenleri
   (`RHFSelect`, `RHFMultilineTextField`, MUI `Alert`) kullanılmış.
8. **AI:** kapsam dışı (değişiklik yok).
9. **Testler:** KK-58 için 4 yetki testi var (erişimsiz şirket, karışık liste, boş liste → 403; kendi şirketi → 200). Veri
   KK'leri için 12 test somut sayısal değer doğruluyor. `SKIPPED_LOCKED` ve neden doğrulaması için 19 test var. FE
   `validate.spec.ts` 5 test içeriyor. Boş assert görmedim. Eksikler: KK-117 dosya testi (B-3) ve migration'ların ikinci
   çalıştırmasını sınayan açık bir idempotentlik testi (tasarım gereği güvenli, ama test yok).
10. **Kapsam dışı değişiklik:** yok. `.claude/rules/emission-calculator.md` ve `docs/*` güncellemeleri işle ilgili.

## Yetki denetimi (backend)
`yetki-denetcisi` kontrol listesi bu incelemede uygulandı. Alt ajan ayrıca çağrılmadı (alt ajan başka alt ajan çağıramıyor).
- **G-6 `POST /emission/history/save`:** `USER_ROLES && hasAccessCompany(#items.![companyId])`. SpEL projeksiyonu bir `List`
  ürettiği için `hasAccessCompany(List<Long>)` overload'u seçiliyor. Bu overload "hepsi" kuralıyla çalışıyor; boş liste ve
  null eleman `false` dönüyor. DTO'da şirket dışında kullanıcıdan gelen başka bir kimlik yok (kategori, dönem, açıklama,
  değer). Servis kaydı `companyId + kategori + dönem` ile bulup güncelliyor, yani başka şirketin kaydına erişim yolu yok.
  `USER_ROLES` denetçi rolünü içermiyor. **IDOR kapandı; bulgu yok.** `@CheckDataLock` eksikliği mevcut bir durum (B-11).
- **`includeId` (S-1…S-3):** yalnız ortak faktör adım verisini (`id`, `name`, `kind`) yeniden listeliyor, şirket verisi
  döndürmüyor. Başka şirketin kaynağına ait bir kimlik verilse bile yalnız herkese açık faktör adı görünür. **Risk yok.**
- **S-6/S-7/S-8 yeniden hesaplama uçları:** yetki ifadeleri değişmedi (`ADMIN_ROLES && hasAccessCompany(#request.companyId)`,
  `{id}` için şirket eşleşmesi `ERR441`). Yeni alanlar kimlik taşımıyor.
- **Soft-delete:** yeni sorgular (`existsConstant`, `findAppliedTrailByGroupIds`, `sumTotalByCompanyAndPeriod`, patch
  JDBC sorguları) `is_deleted` koşulunu açıkça içeriyor.

## `SKIPPED_LOCKED` kapsama
- Backend: `EmissionRecalculationRequestService.create` (kilitli + `FACTOR_CORRECTION` → 201, iş planlanmıyor),
  `StepService.start` (`StartKind.SKIPPED_LOCKED`, kurtarma yolu dahil), `enterApplyPhase` (`ApplyGate.SKIPPED_LOCKED`),
  `finish` (`CALCULATED` → `SKIPPED`, `changedCount = 0`, `errorMessage = null`), `Executor` (bildirim çağrısı yok; uygulamaya
  geçiş yolunda `notifyResult` çağrılıyor ama `Notifier` başta erken dönüyor), `toDto` (toplamlar null, `deletable`/`cancellable`
  false), `isActive()` false, `ux_emission_recalc_active` bu durumu kapsamıyor. `title(status)` switch'i `default` dalına
  düşüyor, ama bildirim gönderilmediği için erişilmiyor. `GWP_UPDATE`/`OTHER`/`null` için `ERR254`/`FAILED` korunuyor.
- Frontend: tip birliği, `statusColorMap`, `status.SKIPPED_LOCKED` (tr/en), detayda toplamlar yerine `info` Alert. Durum filtresi
  yalnız kalem düzeyinde var (talep durumu için filtre yok), yani eksik yer yok. Admin uygulaması bu uçları çağırmıyor.

## Sonuç
**düzeltme gerekli.** Kritik bulgu yok. B-1…B-4 birleştirmeden önce kapanmalı: B-1 ve B-2 karar gerektiriyor, B-3 ve B-4
test ya da teyit gerektiriyor. Küçük bulgular isteğe bağlı.

---

## Tur 2 (2026-11-23)

Kapsam: B-2, B-3, B-4 ve B-7 düzeltmeleri (`05-gelistirme-backend.md` "İnceleme turu 1"). İncelenen: backend worktree
`.claude/worktrees/is-202611231305`, çalışma ağacı diff'i (commit yok, taban `develmaster` `0eeebf7a`). B-5 ve B-8'in açık
bırakılma gerekçesi kabul edildi (ikisi de küçük, ayrı iş önerisi yerinde). B-1 kullanıcıda. FE değişmedi; B-6 ve B-10 açık (küçük).

### Kapanan bulgular
| # | Durum | Kanıt |
|---|---|---|
| B-2 | **kapandı** | `ipcc_2006_ham_petrol_kg.csv`: 4 satır. Eski `ipcc_2006.csv`'deki 4 ham petrol `KG` satırıyla birim/argüman sütunları dışında birebir aynı (diff ile doğrulandı; sektöre göre değişen CH₄ 3/10 değerleri dahil). `KG_AMOUNT` tek argümanlı (ARG_0 tr/en), çarpan 0,001 eski yol ile aynı (`initCrudeOilUnit`). `CrudeOilFactorClosureMigration` yalnız `USE_OF_PRODUCT_EMISSION_FUEL` + `IPCC_2006` + step2 `%_CRUDE_OIL` + step4 `KG` faktörlerini `new_source_selectable = false` yapıyor; satır silinmiyor, değer UPDATE yok. V57'de kg anahtarı kapatma anahtarından önce (id sırası). Uygulanmış CSV'ye dokunulmamış. Çözüm `01-analiz.md` satır 46–52'deki İA kararıyla (S-40/S-45, IK-154) uyumlu. |
| B-3 | **kapandı** | `EmissionRecalculationApplier`: grup toplamı döngüde, satır yazılmadan önce bellekteki grup toplamından alınıyor (`computeIfAbsent`). Grup toplamları yalnız döngüden sonra (`rebuildGroupTotal`) değiştiği için aynı gruptaki ikinci kalem de yazılmadan önceki değeri görüyor. `applyWtt` grup toplamına dokunmuyor. `EmissionRecalculationTrail.previousTotal` anlık görüntü varsa onu, yoksa (V56 öncesi kalem yok, V56 hiçbir ortama gitmedi) yaklaşık hesabı kullanıyor. Test `verificationExcelShowsTrailCells` gerçek Excel'i POI ile açıyor; Y = talep anındaki toplam (sonradan 7 yapılan satır Y'yi değiştirmiyor), Z `=X{n}`, AA `=Z{n}-Y{n}`, AB/AC/AD içerik ve biçimi, birleşik başlık, 6 alt başlık, izsiz (WTT) satırlarda Y–AD boş ve koşullu biçim kapsamı denetleniyor. Boş assert yok. |
| B-4 | **kapandı** | `CompanyEmissionRepository.sumInventoryTotal`, `CompanyEmissionDao.sumTotalEmissionStatisticDtoByCategory` (ekran) ile aynı koşulları uyguluyor: biyokütlede yalnız pozitif satır, `emissionImportant is null or >= eşik/100` (aynı `divide(100, 2, HALF_UP)`), tesis listesi varsa `facilityId in`, `@SQLRestriction` ile silinmemiş satır, `emissionGhgSource` örtük join her iki sorguda aynı. Eşik çözümü `CompanyService.getTreshold` ile eşdeğer (sınır yok → 25, sınır var/eşik null → 25). Veri giriş kullanıcısı filtresinin olmaması Quartz bağlamında doğru. Ölçüm uygulamayla aynı `REQUIRES_NEW` transaction'da, önce ve sonra (JPQL otomatik flush yapar; ayrıca açık `flush` var). Eski `sumTotalByCompanyAndPeriod` kaldırılmış, başka kullanım yok. Test `companyYearTotalsMatchInventoryScreen` önemsiz kaynaklı şirkette `oldTotal`/`newTotal`'ı doğrudan `DashboardEmissionService` sonucuyla karşılaştırıyor. |
| B-7 | **kapandı** | `EmissionFactorDataPatch.java:148–152` yorumu davranışla uyumlu ("yerine geçilmiş satırlar dahil, yalnız metin"). |

### Performans
`sumInventoryTotal` talep başına iki kez çalışan tek bir toplama sorgusu. Ekran sorgusuyla aynı plan ailesi
(`company_emission_company_id` indeksi + `emission_ghg_source` join). Döngü içinde sorgu yok. Grup anlık görüntüsü
ek sorgu üretmiyor (bellekteki grup nesnesi). `ReportingBoundry.facilityList` tembel yükleme transaction içinde. Sorun görmedim.

### Yeni bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-12 | küçük | `repository/CompanyEmissionRepository.java:446–454` | Ekran sorgusu ek olarak `e.month in ('01'…'12','0')` filtresi uyguluyor, yeni sorgu uygulamıyor. `CompanyEmissionMapperDecorator:156–158` ayı her zaman `"0"` ya da `"MM"` olarak yazdığı için tam yıl için sonuç aynı. Ay alanı null ya da farklı biçimde olan eski bir satır varsa iki toplam ayrışır (**olası**, veri kaynaklı). Doğrulama: `select count(*) from company_emission where is_deleted = false and (month is null or month !~ '^(0\|0[1-9]\|1[0-2])$')`. | Javadoc'a bu varsayım eklenebilir. Kod değişikliği gerekmez. |
| B-13 | küçük | `EmissionRecalculationIntegrationTest.java:477` | KK-118 testi sınır kaydı olmadan çalışıyor (varsayılan %25, tüm tesisler). `EmissionInventoryTotal` içindeki sınır eşiği ve tesis listesi dalı (`allFacilities = false`, `List.of(-1L)` yer tutucusu) sınanmıyor. | Sınırda tek tesisin seçili olduğu ve ikinci tesiste satır bulunan bir varyant eklenebilir. Birleştirmeyi engellemez. |
| B-14 | küçük | `TpaoDalga0FactorDataIntegrationTest.java` (`useOfProductCrudeOilKgHasSingleArgument`) | Test yalnız Enerji sektörünü sınıyor. Diğer üç sektörün eşdeğerliği bu turda CSV diff'iyle doğrulandı. | İsteğe bağlı: dört sektörü parametreli test. |

### Tur 2 sonucu
**Kod tarafı onaylandı.** B-2, B-3, B-4 ve B-7 kapandı. Kritik ya da önemli kod bulgusu kalmadı. Yeni bulgular (B-12…B-14) küçük.
Birleştirme yalnız **B-1** (KK-149 karar kapısı: G-1 teyit sonucu ve gerekirse `FlareNaturalGasValueMigration` ile V57'deki
`is202611231305_flare_d1_dogal_gaz` satırının kaldırılması) kararına bağlı. Bu karar kullanıcıda.
Yetki: bu turda yeni uç ya da yetki ifadesi yok. Yeni sorgular yalnız `request.companyId` ile çalışıyor; kullanıcıdan id gelmiyor.

---

## Tur 3 (2026-11-23)

Kapsam: Tur 2'den sonraki değişiklikler. (1) Migration'ların V71–V73'e yeniden numaralandırılması (`05-gelistirme-backend.md`
"Migration yeniden numaralandırma"). (2) QA turu 1 düzeltmeleri: backend `V74__tpao_dalga0_faktor_etiket.sql`,
`dalga0/FactorLabelMigration.java`, `EmissionFactorDataPatch.renameFactorsFromSteps`/`factorName`; frontend
`use-emission-table-data.tsx` (+ yeni `.spec.ts`) ve `create-recalculation-dialog.tsx`. İncelenen worktree'ler
`sustable-backend` ve `sustable-frontend` altındaki `.claude/worktrees/is-202611231305` (commit yok, taban `develmaster`).

### Migration numaraları ve sıra dışı uygulama
- **Çakışma yok.** Bütün yerel ve `origin/*` dalları `git ls-tree` ile tarandı. En yüksek sürüm `test`, `origin/test` ve
  `feature/pcaf-yeniden-yazim` dallarında V70 (PCAF V55–V70). `develmaster`, `prod` ve `vakifbank` dallarında V54, `tpao` dalında V21_x.
  Worktree'de `V71`–`V74` var, eski `V55`–`V57` adları kalmamış. `tvf/` klasöründe çakışan sürüm yok.
- **Sıra dışı uygulama:** `develmaster`, `test` ve `prod` dallarında `application-default.properties` ve `-dev` dosyaları
  `out-of-order=true` ve `ignore-migration-patterns=*:missing` içeriyor. Ana canlı `k8s/deployment-prod.yaml` `default` profiliyle çalışıyor.
  Dal PCAF'tan önce canlıya çıkarsa V55–V70 sonradan sıra dışı uygulanır. Bu migration'lar PCAF tablolarına yazıyor;
  `emission_constant` ya da yeniden hesaplama tablolarına dokunmuyor, bu yüzden bağımlılık yok.
  `data_init_history` sırası da bozulmuyor: PCAF veri migration'ları sonra kaydedilirse sonra çalışır, ortak anahtar yok.
- **V73'teki "(V55)" yorumu:** Bırakma kararını doğru buluyorum. Flyway checksum'u yorum satırlarını da kapsar. V73 yerel
  `sustable_prod`'a uygulandı. Yorumu düzeltmek o veritabanında `flyway repair` gerektirir, kazancı ise yalnız yorumun
  doğru olmasıdır. Doğru atıf V74'ün başında duruyor. Dosya henüz paylaşılan bir ortama gitmediği için kullanıcı isterse
  birleştirmeden önce yorum düzeltilip yerelde bir kez `repair` yapılabilir. İki yol da kabul edilebilir, engel değil.

### QA turu 1 düzeltmeleri — backend
- **Faktör değeri değişmiyor.** `FactorLabelMigration` ile `EmissionFactorDataPatch.describeFactor(unit=null)` ve
  `renameFactorsFromSteps` yalnız iki şey güncelliyor: `emission_constant.localizations` ve
  `emission_constant_reference.localizations` (ayrıca `modify_date`/`modify_user`). `emission_gas_constant`, `unit`,
  `superseded_by_id` ve kimlikler değişmiyor. Yerinde UPDATE kuralı yalnız faktör **değerini** kapsıyor; bu düzeltme o kuralla uyumlu.
  `FlareTextMigration` aynı yolu daha önce izlemişti ve Tur 1'de kabul edildi.
- **Eski değerin izi:** Değişen yalnız hatalı metin. Eski ad, CSV sütun kaymasından kalan "Energy Industries - bbl" idi.
  Yeniden hesaplama izi (`old/new_factor_summary`) uygulama anında metin olarak saklanıyor, sonradan değişmiyor.
  `emission_constant` üzerinde audit tablosu yok. `modify_user = is-202611231305` yeterli iz. Ayrıca iz gerekmiyor.
- **Ad kuralı yükleyiciyle aynı:** `factorName` ve `meaningful`, `DataInitializerService.getEmissionConstantReferenceContentDescription`
  ve `isNotNullAndNotEmptyAndNotDefault` ile aynı sonucu veriyor: adım 1 yoksa ad boş; boş, "null", "Default" ve "Varsayılan" değerleri atlanıyor.
- **Kapsam:** İki flare tanımlayıcısı yalnız `sabit_yanma_tpao.csv` içinde geçiyor, `TPAO_FE_` tanımlayıcısı yalnız `sizinti_tpao_2.csv` içinde.
  Başka müşterinin faktörüne dokunulmuyor. Referans `@OneToOne` ve yükleyici her faktör için ayrı satır kuruyor; D-1 satırı da
  referansı kopyalıyor. Bu yüzden referans güncellemesi başka bir faktöre sızmıyor.
- **Sıra ve tekrar çalışma:** V74 satırı V73'ün satırlarından sonra kaydedildiği için `FlareTextMigration`, D-1 ve
  `OilGasFugitiveTextMigration`'dan sonra çalışıyor. D-1'in kopyaladığı bayat ad da düzeltiliyor. Tüm işlemler mutlak
  değer yazıyor, ikinci çalıştırmada aynı sonuç çıkıyor. Veri yoksa (`step4Ids` boş) hiçbir şey yapmıyor. `DataMigrationRunner.run` `@Transactional`.
- **Testler:** `factorNamesFollowStepNames` ve `referencesHaveNoInternalNotes` gerçek DB satırlarını okuyor. İkincisinde
  `isNotEmpty` ve iç not kalıbı denetimi var. Değerin değişmediğini mevcut hesap testleri dolaylı olarak doğruluyor
  (`crudeOilProductionFlare` 9,103 ve `naturalGasProductionFlareUsesCorrectedFactor` 1,638). Boş assert yok.
- **Kapsam genişlemesi (kaçak adları):** Bildirilmiş. Yalnız metin değişiyor ve 0-h faktörleriyle sınırlı. KK-72/KK-117
  çıktısının tutarlılığı için yerinde buluyorum.

### QA turu 1 düzeltmeleri — frontend
- `use-emission-table-data.tsx`: Argümanın varlığı artık `value != null && dto?.text` ile ölçülüyor. `hasArgs1` ve `hasArgs2`
  doğru `argNDto`'ya bağlandı (önce `arg0Dto`'ya bakıyorlardı). 0 değeri çipte görünüyor. Satır hücreleri ve Toplam satırı
  başlıktaki `hasCo2/hasCh4/hasN2o/hasWtt` bayraklarıyla kuruluyor. 0 toplamı artık düşmüyor, sütun kayması kapandı.
  Kaçınılan emisyon toplamında `&&` yerine `!= null` var, bu yüzden 0 artık "0" metni olarak düşmüyor.
  `fNumberFormat(0)` → "0,00". Spec 3 test içeriyor; Toplam uzunluğu testi eski `.filter(Boolean)` hatasını gerçekten yakalıyor.
  Gaz sütunlarının ilk satıra göre görünmesi ve `arg3`'ün çipte gösterilmemesi önceden de böyleydi, değiştirilmedi.
- `create-recalculation-dialog.tsx`: `TextField` kökündeki `& .MuiSelect-select { textTransform: none }`, `RHFSelect`'in
  `SelectProps.sx` ile kalıtılan `capitalize` değerini doğrudan öğe kuralıyla eziyor. Ortak bileşen değişmedi.
  QA Tur 2'de tr arayüzde doğrulandı. Yeni i18n anahtarı yok.

### Yeni bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-15 | küçük (olası; dağıtım notu, bu dalda kod değişikliği gerekmez) | `tpao` dalı `src/main/resources/application-prod.properties:68–71` | `tpao` profili `spring.flyway.out-of-order` ayarını açmıyor ve `ignore-migration-patterns=*:missing` tanımlı, yani `*:ignored` kabul edilmiyor. Senaryo: Dal (V71–V74) TPAO'ya PCAF'tan (V55–V70) önce giderse, ileride V55–V70 geldiğinde bunlar "ignored" durumunda kalır ve `validate` açılışı durdurur. 0-a ve G-14 bu işin kapsamı dışında. Doğrulama: TPAO dağıtımının etkin Flyway ayarlarına (ortam değişkenleri dahil) bakmak. | TPAO dağıtımı (0-a/G-14) öncesi `out-of-order=true` eklenmeli ya da PCAF önce gönderilmeli. Direktör / backend-developer. |
| B-16 | küçük | `dalga0/FactorLabelMigration.java:78–79` + `EmissionFactorDataPatch.describeFactor` | Referans metni D-1'de yerine geçilmiş eski doğal gaz satırına da yazılıyor ("Seçilen değer: tablo aralığının üst sınırı"). Oysa o satırda CO₂ ile CH₄ yer değiştirmiş durumda. Senaryo: eski satırla hesaplanmış bir kayıt varsa doğrulama Excel'inde Q sütunu değerle çelişir. Bugün etkisi yok: KK-149 kapısı gereği böyle bir kayıt çıkarsa D-1 zaten kaldırılacak. | Gerekmez. İstenirse `describeFactor` çağrısı `superseded_by_id is null` satırlarıyla sınırlanabilir. |
| B-17 | küçük | `EmissionFactorDataPatch.java:185–226` | Bir dilin adım metni eksikse `factorName` boş dize üretir ve mevcut ad boş adla ezilir; koruma yok. Ayrıca `describeFactor` referansın `description` alanına metnin kendisini yazıyor, yükleyici ise oraya faktör adını yazıyordu. Bu iş için hedef veride tr ve en adım metinleri var (QA Tur 2 Excel'i iki dilde dolu), bu yüzden bugün etkisi yok. | Boş ad üretilirse o dilin güncellemesi atlanabilir. Sonraki metin migration'ları için not. |

Not (bulgu değil): H-2 metni Tablo 4.2.5 seçimini kesin dille yazıyor, S-22 ise hâlâ açık. 05-backend bunu açık nokta olarak
yazmış (yanıt gelince yeni metin migration'ı yazılacak). Kapanışta S-22'nin açık sorularda kaldığı teyit edilmeli.

### Tur 3 sonucu
**Kod tarafı onaylandı.** Yeniden numaralandırma çakışmasız, out-of-order ayarı ana canlı ve test için yeterli.
V74/`FactorLabelMigration` yalnız metin değiştiriyor, faktör değerini değiştirmiyor, idempotent ve sıralaması doğru.
FE düzeltmeleri doğru ve testli. Kritik ya da önemli bulgu yok, yeni bulgular (B-15…B-17) küçük. B-15 TPAO dağıtımı
için not olarak Direktör'e. Birleştirme hâlâ yalnız **B-1** (KK-149 / G-1 teyidi) kararına bağlı, bu karar kullanıcıda.
Yetki: Bu turda yeni uç, yetki ifadesi ya da kullanıcıdan gelen id yok.
