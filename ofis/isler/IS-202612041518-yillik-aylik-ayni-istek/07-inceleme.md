# 07 — Kod İncelemesi: IS-202612041518 yillik-aylik-ayni-istek

Yazan: Kod İnceleyici · İncelenen: `sustable-backend`, worktree `.claude/worktrees/is-202612041518`, dal
`feature/IS-202612041518-yillik-aylik-ayni-istek`, taban `15c10d3a` üzerine commit edilmemiş değişiklikler
(12 değişen + 2 yeni dosya). Yalnız okuma yapıldı; `mvn` koşulmadı (aynı worktree'de tam tur sürüyordu),
test sonuçları için `05-gelistirme-backend.md` beyanı esas alındı.

## Özet değerlendirme

- **G-1 çözümü doğru.** `validateRequestPeriods` (`EmissionCalculateOrchestrator.java:242`) kayıt döngüsünden,
  dolayısıyla her silmeden önce çalışıyor. Bütün hesaplayıcılar (`ICorporateEmissionCalculateService.calculation`,
  `FugitiveEmissionCalculateService`, `WasteWaterTreatmentEmissionCalculateService`; invest/biomass/TPAO varsayılan
  `calculation`'ı kullanır) tüketim başına **tam bir** ana detay ve en fazla bir WTT detayı üretiyor; WTT listesi
  doğrulamaya girmiyor. ERR142 yanlış pozitifi için bir yol bulamadım. Aynı dönemin iki kez gelmesi düzeltmeden
  önce de NPE veriyordu (`CompanyEmissionOrchestrator.java:397`), yani reddedilen meşru bir akış yok.
- Doğrulama hesaplamadan sonra çalıştığı için o noktada her dönem zaten `yyyy` ya da `yyyy-MM` biçimindedir
  (`EmissionStep4.getEmissionConstant` → `PeriodUtil.getLocalDateFromString` başka biçimi reddeder). `2024-00`,
  `2024-003`, boşluklu yıl gibi normalize edilmeyen değerler doğrulamayı atlatıp NPE'ye ulaşamaz.
- **Kayıt yolları:** `calculate/save` (çok yıllı istek dahil) geçer; onay ve toplu onay tek dönemlidir; Excel
  import'ta grup = tesis + yıl ve dönemler `groupingBy` ile tekildir (yalnız ERR580 oluşabilir);
  `CompanyEmissionExcelOrchestrator` `isSave=false` olduğu için doğrulamaya girmez. Kırılan yol yok.
- **G-4:** `listExistEmission` default metodu Spring Data'da sorunsuz (default metotlar desteklenir);
  `EmissionCalculateOrchestratorSaveTest`'teki Mockito stub'ı default metodu da yakalar. `in :months` HQL'i ve
  `-parameters` ile adlandırılmış parametre kullanımı mevcut sorgularla aynı desende. Normalizasyon idempotent;
  Excel'de açıklama anahtarı ile detay dönemi aynı fonksiyondan geçtiği için eşleşme korunuyor.
- ERR580 hiçbir yerel dalda yok; EN/TR dosyalarında tek satır. `exception_tr.properties` tamamen ASCII
  (`\uXXXX` kaçışlı), eklenen satırda ASCII dışı karakter yok.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | `service/calculator/orchestrator/EmissionCalculateOrchestrator.java:378`, `:452`, `:526`; `service/calculator/emission/PendingEmissionApprovalService.java:176` | Dönem `populateRequest`'te (526) normalize ediliyor ama kanıt dosyası kontrolü (378) ondan **önce** ham dönemle, dosya bağlama (452) ve `savePending` (176) ise **sonra** normalize dönemle çalışıyor. `2024-3` + `attachment.2024-3.0` isteğinde zorunlu kanıt kontrolü geçer, kayıt `03` ile yazılır, dosya anahtarı `attachment.2024-03` ile eşleşmediği için **sessizce atılır** (onay yolunda da belge haritası boş kalır). Düzeltmeden önce bu istek ERR000 ile reddediliyordu; şimdi 200 dönüp kanıtsız kayıt bırakıyor ("dönem başına kanıt dosyası" değişmezi delinir). Geliştirme raporunda açık nokta olarak yazılmış; FE ayı iki haneli gönderdiği için olasılık düşük, ancak KK-5 bu girdiyi bilinçli olarak geçerli kılıyor ve hata sessiz. | Normalizasyonu `calculateAndSave`'in başına (rol/dosya kontrollerinden önce) al ve dosya anahtarlarını da aynı biçime getir (ör. haritayı bir kez `attachment.<normalizePeriod(dönem)>.<kalan>` olarak yeniden anahtarla; `savePending`'e de bu harita gitsin). Test: `save("2024-3")` + `attachment.2024-3.0` → belge kayda bağlı. |
| B-2 | küçük | `EmissionCalculateOrchestrator.java:438` | Onay açık + `ROLE_DATA_ENTRY` iken aynı `calculate/save` isteği `savePending`'e sapıyor ve `validateRequestPeriods` hiç çalışmıyor: `2024` + `2024-03` (ya da aynı dönem iki kez) ERR580/ERR142 almaz; ikinci dönemin `findDuplicates`'i aynı istekte yazılan ilk bekleyen kaydı sessizce REJECTED yapar. Analiz bunu kapsam dışı sayıyor (G-3), ama IK-1 metni "calculate/save" diyor ve kullanıcı role göre farklı sonuç görüyor. | `savePending` dalından önce istek dönemleriyle aynı doğrulamayı çağır (saf fonksiyon, tek satır) ya da G-3 işine açıkça not düş. |
| B-3 | küçük | `service/calculator/EmissionGhgSourceImportService.java:244`, `:319` | Import'ta ERR580 grup döngüsünün içinde, o gruba gelindiğinde atılıyor; önceki gruplar hesaplanmış, yazılmış ve (20'lik partide) flush edilmiş oluyor. "Hiçbir kayıt yazılmadan" (IK-1) yalnız sınıf düzeyindeki `@Transactional` geri alımıyla sağlanıyor; grup sırası `HashMap`'ten geldiği için hangi hatanın önce döneceği de belirsiz. KK-2 testi tek gruplu; çok tesisli dosya sınanmıyor. | Döngüden önce bütün grupları `validateRequestPeriods` eşdeğeriyle doğrula (hesaplama yapılmadan, deterministik). En azından "geçerli tesis + karışık tesis" dosyası için bir test ekle. |
| B-4 | küçük | `util/PeriodUtil.java:54-58` | `monthVariants("00")` → `["00", "0"]` döner; Javadoc'taki "diğer değerler yalnız kendisi" sözüyle çelişir ve `00`'ı yıllıkla (`0`) eş tutar. Bugün `2024-00` hesaplamada düştüğü için ulaşılamaz, ama yardımcı `.claude/rules`'ta yeni sorgular için öneriliyor. | Koşulu "normalize değer 01–09 ise" yap (ör. `normalized.matches("0[1-9]")`); `PeriodUtilMonthTest`'e `00` ve `null` ekle. |
| B-5 | küçük | `EmissionCalculateOrchestrator.java:520-527` | `populateRequest` statik bir "istek kur" metodu; artık çağıranın `consumptionList` öğelerini yerinde değiştiriyor. Yan etki Javadoc'ta yazılı ve bugünkü çağıranlar için zararsız (`calculate` önizlemesi yanıtta `2024-03` döner; sapma hesabı ayı `parseInt` ile okur, sıralama iki haneli ayla düzelir; veri kilidi yılın ilk 4 karakterine bakar), ama B-1'deki sıra hatasının kaynağı bu gizli yan etki. | B-1 ile birlikte: normalizasyonu adı belli ayrı bir adıma (`normalizePeriods(request)`) çıkarıp giriş noktalarında açıkça çağır. |
| B-6 | küçük | `resources/messages/exception.properties:412`, `exception_tr.properties:410` | ERR580 mesajı yalnız yılı içeriyor. Çok tesisli Excel'de kullanıcı hangi tesisin satırlarının çakıştığını göremez; "Aynı kayıtta" ifadesi import için de belirsiz. ERR142'nin mevcut metni ("Bir dönem aynı anda birden fazla kayıt giremezsiniz" / EN "in a semester") anlaşılır ama bozuk; yeniden kullanım kabul edilebilir. | İsteğe bağlı: import'ta tesis adını ikinci parametre olarak ekle ya da metni "Aynı kayıt işleminde/dosyada" yap. |
| B-7 | küçük | `docs/EMISSION_REPLACED_RECORDS_API.md:23` | Üst bölümdeki "Yetki, istek gövdesi ve hata kodları değişmedi (yeni hata kodu yok)" cümlesi, aynı dosyaya eklenen ERR580/ERR142 bölümüyle çelişiyor. | Cümleyi "yeni hata kodları için aşağıdaki bölüme bakın" biçiminde güncelle. |
| B-8 | küçük | `src/test/.../AnnualMonthlySameRequestIntegrationTest.java`, `PeriodUtilMonthTest.java` | Testler KK-1…KK-6'yı gerçekten sınıyor: test transaction'ı ortak olduğu için `activeRowCount()==0` ve `isDeleted(annualId)==false` geri alıma değil, "hiç yazılmadı/silinmedi"ye bakıyor; kırmızı→yeşil anlamlı (NPE→ERR580, `DateTimeParseException`→başarı, eski `3` satırı→silindi). Eksikler: `validateRequestPeriods` için birim testi yok (çok yıllı istek `2023`+`2024-03` geçer, `null` dönem atlanır); ek dosyalı tek haneli ay (B-1), bekleyen kayıt yolu (B-2), çok gruplu import (B-3) senaryosu yok. | B-1 ve B-3 testleri düzeltmeyle birlikte; diğerleri isteğe bağlı. |
| B-9 | küçük (bilgi) | `service/calculator/orchestrator/ReplacedEmissionCollector.java`; `PendingEmissionApprovalService.java:549` | Görev notu 3: zincir (eski yıllık A → aynı istekte A' → aylık A'yı siler, A bildirimsiz) **tek `saveCorporateEmission` çağrısında artık oluşamaz** (KK-3 testi gösteriyor); import'ta da oluşamaz (aynı tesis + yıl tek gruptur). Toplayıcıyı paylaşan tek çok çağrılı yol toplu onaydır: aynı anahtar için yıllık ve aylık iki PENDING kayıt birlikte onaylanırsa zincir hâlâ kurulabilir ve A listelenmez. Normal akışta `findDuplicates` bu iki kaydın birlikte PENDING kalmasını engeller; durum yalnız veri anormalliği/eşzamanlı gönderimle ya da `ReplacedEmissionNoticeIntegrationTest.bulkApproveDoesNotListRecordCreatedInTheSameRequest`'teki gibi elle eklenen fikstürle oluşur. | Bu iş için engel değil. G-3 işinde ele alınabilir: toplayıcı, aynı istekte oluşturulup silinen kaydın yerine geçtiği aynı türdeki eski kaydı (A) farklı türle sonlanınca listeye alabilir. |
| B-10 | küçük (kapsam dışı gözlem) | `EmissionGhgSourceImportService.java:174`, `:451-458`; `repository/CompanyEmissionRepository.java:74-83` | (a) Dönem hücresi sayısal ise `getStringCellValue` `2024.0` üretir; Excel `2024-3`'ü tarihe çevirirse seri numarası gelir. İkisi de normalize edilmez ve hesaplamada ERR000 ile düşer (önceden de böyleydi). Baştaki/sondaki boşluk da kırpılmıyor. (b) `isExistEmission` (bekleyen kayıt yolu) eski tek haneli ayı eşlemez; analizde kapsam dışı. | Ayrı iş: dönem hücresi için kırpma + sayısal/tarih hücre desteği ve anlamlı hata kodu; `isExistEmission`'da `monthVariants`. |

## Yetki denetimi (backend)

Diff'te controller, `@PreAuthorize`, rol sabiti ya da yeni giriş noktası yok. `validateRequestPeriods` saf bir
doğrulamadır; `listExistEmission` eskisi gibi kaynak + tesis + step4 + dönemle sınırlıdır ve silme hâlâ
`findByCompanyIdAndEmissionId(companyId, id)` ile şirket kapsamında yapılır. ERR580 mesajı yalnız isteğin kendi
yılını yansıtır, başka şirket verisi sızdırmaz. Soft-delete davranışı ve veri kilidi çağrıları değişmedi.
`ghg-source/import` ve `calculate/save` yetkileri (`hasAccessCompany`, `hasAccessFacility`) aynen duruyor.
IDOR ya da yetki gerilemesi görmedim. Not: ofis kuralı gereği alt ajan başka alt ajan çağıramadığından
`yetki-denetcisi` ayrıca çalıştırılmadı; değişiklik yetki yüzeyine dokunmadığı için gerekli görmüyorum, Direktör
isterse çalıştırabilir.

## Sonuç
düzeltme gerekli — yalnız **B-1** (küçük kapsamlı: normalizasyonu dosya kontrolünden öne almak + dosya
anahtarını normalize etmek + bir test). B-2…B-10 engel değildir; B-2, B-3, B-4 ve B-7 aynı turda ucuzca
kapatılabilir. G-1/G-4 çözümünün kendisi (doğrulama yeri, sorgu, mapper, mesajlar, testler) onaylanabilir durumda.

## Düzeltme turu (Direktör, 2026-12-04)

| # | Durum | Ne yapıldı |
|---|---|---|
| B-1 | düzeltildi | Normalizasyon `populateRequest`'ten çıkarıldı; `calculateAndSave` başında `normalizePeriods` + `normalizeAttachmentKeys` (`attachment.<dönem>.<sıra>`), kanıt kontrolü/bağlama/`savePending` aynı dönemi görür. `calculate` önizlemesi de `normalizePeriods` çağırır. Test: `singleDigitMonthKeepsItsProofDocument` (ROLE_USER, `2024-3` + `attachment.2024-3.0` → belge kayda bağlı) ve `EmissionCalculateOrchestratorPeriodsTest#attachmentKeyPeriodIsNormalized`. Not: bu test düzeltmeden önce ayrıca kırmızı koşulmadı. |
| B-2 | düzeltildi | `validatePeriods` `calculateAndSave` başında, onay kuyruğuna sapmadan önce de çalışır (ERR580/ERR142). |
| B-3 | düzeltildi | Import tüm grupları döngüden önce doğrular (`distinct` dönemlerle; aynı dönem satırları toplandığı için ERR142 import'ta oluşmaz). |
| B-4 | düzeltildi | `monthVariants` yalnız `01`–`09` için tek haneli biçimi ekler; `00` → `["00"]` (birim testi). |
| B-5 | düzeltildi | B-1 ile birlikte: `populateRequest` artık isteği değiştirmiyor. |
| B-6 | açık (bilinçli) | Mesajda tesis adı yok; doğrulama tek ortak noktada tesis bilgisi olmadan çalışıyor. Ürün isterse ayrı iş. |
| B-7 | düzeltildi | Doküman cümlesi güncellendi. |
| B-8, B-9, B-10 | bilgi | Değişiklik yok; B-10 (sayısal/tarih hücre, boşluk) kapsam dışı. |

Doğrulama: hedefli 61 test geçti; tam tur sonucu `00-talep.md` akış tablosunda.
