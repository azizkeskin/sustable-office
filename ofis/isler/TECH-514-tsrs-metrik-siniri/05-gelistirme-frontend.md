# 05 — Geliştirme Raporu (frontend): TECH-514 TSRS ölçüm metriği sınırı

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend` · `.claude/worktrees/tech-514`
- **Dal:** `feature/TECH-514-tsrs-metrik-siniri` (develmaster'dan; commit yok)
- **Görevler:** İş planı 5, 6, 7 (hızlı yol)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1 | `MetricListSection` artık `useFieldArray({ name: "metrics" })` ile dinamik liste: satır sonunda sil ikonu (`solar:trash-bin-trash-bold`, tek satır kalınca pasif), altta "Metrik Ekle" butonu (`METRIC_MAX = 20` satırda pasif) ve `n / 20 metrik` sayacı. Tek ortak sabit `METRIC_MAX = 20`; eski `METRIC_ROW_COUNT` iki dosyadan da kalktı. Oluştur diyaloğu tek boş satırla açılır. | `components/assessment-form-fields.tsx`, `components/create-risk-dialog.tsx` |
| KK-2 | Yeni `buildMetricFormRows(entries)`: kayıtlı metriklerin tamamını `entryOrder` sırasıyla forma koyar (kesme yok), kayıt yoksa 1 boş satır. Kayıtta `buildAssessmentMetricEntries` boş satırları ayıklar, sırayı korur, `.slice` kaldırıldı. | `components/assessment-form-fields.tsx`, `components/update-risk-assessment-dialog.tsx` |
| KK-3 | FE 20'den fazla satır üretmez (buton pasif); sınırın asıl denetimi backend'de (ERR301). | — |
| KK-4 | AI güncelleme diyaloğu kendi `METRIC_ROW_COUNT`/`MetricListSection`/`DynamicField` kopyası ve `.slice(0, 5)` yerine ortak `MetricListSection`, `DynamicField`, `METRIC_CODES`, `buildMetricFormRows`, `buildAssessmentMetricEntries`'i kullanır; AI'ın döndürdüğü metrikler kesilmez. `ai/assessment-ai-dialog.tsx:77` zaten kesmiyor (yalnız boş adları süzüyor), değişmedi. | `ai/components/update-assessment-ai-dialog.tsx` |
| KK-5 | FE etkisi yok (Word backend'de). | — |
| KK-6 | ≤5 metrikli kayıtlar aynı sayıda satırla açılır, değerler aynı biçimde (`String`) forma, aynı biçimde (`Number`/`null`) kayda gider. Metrik adı kırpılmadan gönderilir; yalnız boşluktan oluşan ad boş satır sayılır. | `components/assessment-form-fields.tsx` |

Diğer: `services/tsrs/types/tsrs-form-config.ts` yorumu "Maksimum 20 adet (METRIC_MAX)"; i18n anahtarları
`tsrs.risk.assessment.{addMetric,removeMetric,metricCount}` tr/en (`app/locales/{tr,en}/esg/tsrs/index.ts`).
Değişen dosyalar `platform/esg/src/views/tsrs/risk-and-opportunity/` altında (tip ve çeviri dosyaları hariç);
toplam 7 dosya, +147/−222.

## Doğrulama
- Tip: `npx tsc --noEmit -p platform/esg/tsconfig.json` → tek hata `platform/esg/specs/index.spec.tsx` (`../src/app/page` bulunamıyor;
  değişmeyen dosya, önceden var). Değişen dosyalarda tip hatası yok.
- Lint: `npx eslint <değişen dosyalar>` → 0 hata; 14 uyarı (`no-explicit-any`, `exhaustive-deps`) dokunulmayan satırlarda, önceden var.
  Prettier değişen dosyalara uygulandı.
- Testler: bu ekran için birim test yok; tarayıcıda e2e yapılmadı (QA'ya).

## Sözleşmeden sapma
Yok. API sözleşmesi aynı (`metricEntries` dizisi).

## Açık noktalar
- Worktree'de `node_modules` → `../../../node_modules` symlink'i oluşturuldu (`.gitignore:9` ile yok sayılıyor, commit'e girmez).
- QA: 20 metrikle oluştur → yeniden aç → ortadan satır sil → kaydet (sıra), 21. satır butonunun pasifliği, AI diyaloğunda >5 metrik.
  Backend sınırı 20'ye çıkmadan 6+ metrikli kayıt ERR301 alır.
- Backend `TsrsRiskAssessment.metricEntries`'te `@OrderBy` yok; FE `entryOrder`'a göre sıralıyor, backend yanıt sırasına güvenmiyor.

## E2E sonrası düzeltme (Direktör, 2026-11-30)
- `assessment-form-fields.tsx`: "Add Metric" işleyicisi artık `getValues("metrics").length < METRIC_MAX` kontrol ediyor; render beklenmeden art arda tetiklemede 20 sınırı aşılmıyor (06-test-raporu H-1). `tsc`: yalnız önceden var olan `specs/index.spec.tsx` hatası.
