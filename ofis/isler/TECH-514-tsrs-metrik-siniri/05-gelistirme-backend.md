# 05 — Geliştirme Raporu (backend): TECH-514 TSRS ölçüm metriği sınırı

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend/.claude/worktrees/tech-514`
- **Dal:** `feature/TECH-514-tsrs-metrik-siniri` (commit yok)
- **Görevler:** iş planı 1–4 (backend)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-3 | `METRIC_ENTRY_MAX` 5 → 20 ve `public` yapıldı (tek kaynak). `validateMetricLimit` create/update'te aynen çalışır; 21+ → ERR301. ERR301 mesajları (EN/TR) sayı içermiyor, değişmedi. | `service/tsrs/TsrsRiskAssessmentService.java` |
| KK-2, KK-5 | `TsrsRiskAssessment.metricEntries` ilişkisine `@OrderBy("entryOrder ASC")` eklendi; API yanıtı ve Word (DTO üzerinden) metrikleri giriş sırasıyla alır. Migration yok. | `model/tsrs/TsrsRiskAssessment.java` |
| KK-4 | AI istemlerindeki "en fazla 5 tane" → `%d` + `.formatted(METRIC_ENTRY_MAX)` (risk ve fırsat istemi). `convertMetrics` AI çıktısını 20'de kırpar (taslak olduğu gibi kaydedilince ERR301 alınmasın diye); `entryOrder` atlanan boş adlardan sonra da ardışık. | `service/tsrs/ai/TsrsRiskAiOrchestrator.java`, `service/tsrs/ai/TsrsAssessmentAiOrchestrator.java` |
| KK-6 | Geriye uyum: veri modeli ve kayıt akışı aynı; ≤5'lik mevcut testler geçiyor. | — |
| — | Javadoc/yorumlarda 5 → 20; API dokümanında sınır ve hata örneği 20'ye güncellendi. | `TsrsAssessmentSaveDto`, `TsrsAssessmentMetricSaveDto`, `TsrsAssessmentAiResultDto`, `TsrsRiskAssessmentMetricEntry`, `TsrsRiskAssessmentController`, `docs/TSRS_RISK_ASSESSMENT_API.md` |

## Doğrulama
- Derleme: `mvn -o -q -DskipTests compile` temiz; `mvn -o -q spotless:check` temiz.
- Testler: `mvn -o test -Dtest='TsrsRiskAssessmentControllerTest,TsrsControllerTest'` → 44 test, 0 hata.
  - Yeni/güncellenen: `metrik_siniri_asilamaz` (21 → ERR301), `yirmi_metrik_kabul_edilir` (20 kayıt, 20. satır
    `entryOrder = 20`), `guncellemede_metrik_siniri_yirmi` (PUT 20 → 200, 21 → ERR301).

## Sözleşmeden sapma
Yok. API şekli değişmedi; yalnız sınır 20.

## Açık noktalar
- Boş metrik satırı: `TsrsAssessmentMetricSaveDto.metricName` `@NotBlank` ve `@Valid` ile doğrulanıyor; adı boş satır
  sayıma girmez, istek doğrulama hatasıyla reddedilir. Boş satırları ayıklamak FE'nin işi (`buildAssessmentMetricEntries`);
  BE'de sessiz ayıklama eklenmedi.
- `TsrsRiskAiOrchestrator` risk/fırsat üretimi eski `TsrsRisk` akışına (`TsrsRiskOrchestrator`) gider; orada metrik sınırı
  yok, AI dönüşü kırpılmadı. Yalnız istem metni 20'ye çekildi.
- QA: 8+ metrikle oluştur → yeniden aç → Word; sıranın korunduğunu kontrol edin.
