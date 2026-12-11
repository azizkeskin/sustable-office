# 05 — Geliştirme Raporu (backend): IS-202612041518 yillik-aylik-ayni-istek

Yazan: backend-developer (hızlı yolda Direktör oturumu) · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend/.claude/worktrees/is-202612041518`
- **Dal:** `feature/IS-202612041518-yillik-aylik-ayni-istek` (taban: `feature/IS-202612041225-aylik-yillik-sessiz-silme`, 15c10d3a)
- **Görevler:** hızlı yol — `01-analiz.md`'deki tüm KK'ler

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-2, KK-4 | `validatePeriods` üç noktada çalışır — `calculateAndSave` girişi (onay kuyruğundan önce), import'ta tüm gruplar döngüden önce, `saveCorporateEmission` kayıt modunda döngüden önce (onay yolu dahil): aynı yıl için yıllık + aylık → `ERR580` (yıl parametreli, yeni); aynı dönem iki kez → `ERR142` (`DUPLICATE_PERIOD`, su ayak izinde aynı anlamda kullanılıyor). | `EmissionCalculateOrchestrator`, `ExceptionConstants`, `exception{,_tr}.properties` |
| KK-3 | Doğrulama silmeden önce çalıştığı için mevcut yıllık A'ya dokunulmaz; "A → A' → aylık A'yı siler" zinciri oluşamaz (görev notu 3). | aynı |
| KK-5 | Dönem ve `attachment.<dönem>.<sıra>` anahtarı `calculateAndSave` başında (`normalizePeriods`, `normalizeAttachmentKeys`; `calculate` önizlemesi de) normalize edilir (`2024-3` → `2024-03`; bugün faktör seçiminde `DateTimeParseException` → `ERR000` veriyordu). Excel okumada dönem hücresi normalize edilir (aynı dönem satırları toplanır). Mapper kayıt ayını iki haneli yazar. | `EmissionCalculateOrchestrator`, `EmissionGhgSourceImportService`, `CompanyEmissionMapperDecorator`, `PeriodUtil` |
| KK-6 | `listExistEmission` artık default metot; `listExistEmissionByMonths` HQL'i `e.month in :months` ile iki haneli ve tek haneli biçimi birlikte eşler. Veri değiştirilmez. | `CompanyEmissionRepository`, `PeriodUtil.monthVariants` |

Ek: ERR580 ve ERR142 `docs/EMISSION_REPLACED_RECORDS_API.md`'ye, kural `docs/architecture/calculation.md` ve
`.claude/rules/emission-calculator.md`'ye yazıldı.

ERR580 seçimi: tüm yerel ve uzak dallarda 500 bloğu `ERR579`'a kadar dolu (`ERR553` boşluğu bırakıldı); `ERR580`
hiçbir dalda yok.

## Doğrulama
- Derleme: `mvn -o -q -DskipTests compile` temiz.
- Kırmızı tur (düzeltmeden önce, yalnız yeni test sınıfı): 8 testten 7'si düştü — 5'i
  `emissionGroup is null` NPE → `ERR000`, 2'si `2024-3` için `DateTimeParseException` → `ERR000`.
  (`saveWithOnlyMonthlyPeriodsStillWorks` mevcut davranış koruması olduğu için yeşildi.)
- Yeşil tur: `AnnualMonthlySameRequestIntegrationTest` 9/9, `PeriodUtilMonthTest` 17/17,
  `ReplacedEmissionNoticeIntegrationTest` 11/11 geçti.
- `EmissionGhgSourceImportServiceDescriptionTest` girdisi Excel'den `2025-1` veriyordu; beklenen dönem anahtarları
  normalize biçime (`2025-01`) çevrildi. `EmissionCalculateOrchestratorSaveTest` dönemsiz detay kullandığı için
  doğrulama boş dönemi atlar (gerçek akışta mapper boş dönemde zaten hata verir).
- Tam tur: `mvn -o test` → Tests run: 2783, Failures: 0, Errors: 0, Skipped: 0; BUILD SUCCESS.

- İnceleme düzeltme turu (B-1…B-5, B-7; bkz. `07-inceleme.md`): hedefli 61 test geçti
  (`EmissionCalculateOrchestratorPeriodsTest` 16, `AnnualMonthlySameRequestIntegrationTest` 10 — ek dosya testi
  dahil). Ek dosya testi düzeltmeden önce ayrıca kırmızı koşulmadı. Tam tur: 2801/0, BUILD SUCCESS.

## Sözleşmeden sapma
Yok (API sözleşmesi yok; yanıt biçimi değişmedi, yalnız iki yeni 400 durumu).

## Açık noktalar
- ERR580 mesajı tesisi belirtmiyor (inceleme B-6); ürün isterse ayrı iş.
- Bekleyen kayıt tarafı (`findDuplicates`, `isExistEmission`) ay metnini olduğu gibi karşılaştırır; dönem artık
  `populateRequest`'te normalize edildiği için yeni bekleyen kayıtlar iki haneli olur. Eski veri için kapsam dışı.
