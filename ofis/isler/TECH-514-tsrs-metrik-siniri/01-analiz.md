# 01 — Analiz: TECH-514 TSRS ölçüm metriği sınırı

Yazan: IT Direktörü (hızlı yol) · Sürüm: onaylı

## Amaç
TSRS Risk ve Fırsatlar değerlendirmesinde 5'ten fazla ölçüm metriği girilebilmesini sağlamak.

## Mevcut durum (koddan doğrulandı)
- **Veri modeli sınırsız:** `tsrs_risk_assessment_metric_entry` (assessment_id, metric_name, metric_value,
  previous_metric_value, entry_order), entity `TsrsRiskAssessmentMetricEntry`, `TsrsRiskAssessment.metricEntries`.
  DB kısıtı yok → **migration gerekmez**.
- **Backend sınırı:** `service/tsrs/TsrsRiskAssessmentService.java:70` `METRIC_ENTRY_MAX = 5`;
  `validateMetricLimit` (164-169) create (100) ve update (545) akışında; aşımda ERR301
  `TSRS_ASSESSMENT_METRIC_LIMIT_EXCEEDED`.
- **AI istemi:** `service/tsrs/ai/TsrsRiskAiOrchestrator.java:500` ve `:581` "en fazla 5 tane olmalıdır".
- **Frontend sınırı** (`platform/esg/src/views/tsrs/risk-and-opportunity/`):
  - `components/assessment-form-fields.tsx`: `METRIC_ROW_COUNT = 5` (31), sabit 5 satır (188),
    `buildAssessmentMetricEntries` içinde `.slice(0, 5)` (475).
  - `components/update-risk-assessment-dialog.tsx:104-112`: form 5 elemanlı dolduruluyor; 6.+ kayıt düşer.
  - `ai/components/update-assessment-ai-dialog.tsx`: ayrı `METRIC_ROW_COUNT = 5` (48), 91, 279, 460.
  - `services/tsrs/types/tsrs-form-config.ts:198` yorum.
- **Word:** `TsrsAiWordUtil` (362-383) ve `TsrsAiReportWordUtil.enrichMetricTable` sınırsız döngü; değişmez.
- Javadoc/yorumlarda "1-5": `TsrsRiskAssessmentMetricEntry`, `TsrsAssessmentSaveDto`,
  `TsrsAssessmentMetricSaveDto`, `TsrsRiskAssessmentController`, `TsrsAssessmentAiResultDto`.

## İş kuralları
- **IK-1:** Bir risk/fırsat değerlendirmesine en fazla **20** (N = 20) ölçüm metriği girilebilir.
- **IK-2:** Metrik satırları kullanıcı tarafından eklenip silinebilir; boş satır kaydedilmez; sıra (`entry_order`) korunur.
- **IK-3:** AI ile üretilen değerlendirme N'e kadar metrik önerebilir.

## Kabul kriterleri
- **KK-1:** "Yeni Risk Ekle" ve "Riski Güncelle" diyaloglarında "Metrik ekle" ile satır eklenir, satır silinebilir;
  N satıra ulaşınca ekleme kapanır. (IK-1, IK-2)
- **KK-2:** 5'ten fazla (N'e kadar) metrikle kaydedilen değerlendirme yeniden açıldığında tüm metrikler,
  girildiği sırayla görünür. (IK-2)
- **KK-3:** API'ye N'den fazla metrik gönderilirse ERR301 döner; N veya daha azı kaydedilir. (IK-1)
- **KK-4:** AI değerlendirme diyaloğunda (oluştur/güncelle) AI'ın döndürdüğü N'e kadar metrik kesilmeden gösterilir ve kaydedilir. (IK-3)
- **KK-5:** Word raporunda tüm metrikler basılır. (IK-1)
- **KK-6:** Mevcut ≤5 metrikli kayıtlar değişmeden açılır ve kaydedilir (geriye uyum). (IK-2)

## Veri etkisi
- Yeni / değişen tablo ve alanlar: yok. Migration: gerekmez. Hesaplama etkisi: yok.

## Uç durumlar ve hatalar
- Tamamen boş metrik satırları kayıttan önce ayıklanır.
- ERR301 mesajı N'i dinamik basıyor; mesaj dosyası değişmeyebilir (kontrol edilecek).

## İş planı
**Backend** (worktree `.claude/worktrees/tech-514`)
1. `TsrsRiskAssessmentService.METRIC_ENTRY_MAX` → N (sabit ya da `sustable.tsrs.metric-entry-max` özelliği).
2. `TsrsRiskAiOrchestrator` 500/581 istem metni → "en fazla N".
3. Javadoc/yorumlardaki "1-5" güncellenir; ERR301 mesajı kontrol edilir (`hata-kodu-ekle` skill'i).
4. Test: N metrikli create/update başarılı, N+1 → ERR301.

**Frontend** (worktree `.claude/worktrees/tech-514`)
5. `assessment-form-fields.tsx`: sabit 5 satır yerine `useFieldArray` ile ekle/sil dinamik liste; `.slice` kaldırılır,
   ortak `METRIC_MAX = N` sabiti tek yerden.
6. `update-risk-assessment-dialog.tsx`: form `metricEntries.length` kadar (en az 1 boş satır) doldurulur.
7. `update-assessment-ai-dialog.tsx`: kendi sabiti kaldırılır, aynı dinamik liste kullanılır.

**Doğrulama:** lokal e2e ile 8 metrikli risk oluştur → güncelle → Word indir.

## Açık sorular
- [x] Yeni üst sınır: N = 20 (kullanıcı kararı, 2026-11-30)
