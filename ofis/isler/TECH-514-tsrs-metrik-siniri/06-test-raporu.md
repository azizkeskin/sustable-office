# 06 — Test Raporu: TECH-514 TSRS ölçüm metriği sınırı

Yazan: QA (Direktör, lokal e2e) · Tur: 1 · Tarih: 2026-11-30

## Ortam
- Backend: `sustable-backend/.claude/worktrees/tech-514` (`feature/TECH-514-tsrs-metrik-siniri`, commit edilmemiş), `dev` profili, yerel `sustable_prod` kopyası (Flyway 54.2)
- Frontend: `sustable-frontend/.claude/worktrees/tech-514`, foundation + esg (`config/local/run.sh esg`)
- Kullanıcı: kullanıcının kendi oturumu (yerleşik tarayıcı)
- Şirket / dönem: `/esg/com/146` (yerelde "Türkiye Sigorta Demo"), 2025, İklim Riski / Risk
- Test verisi (yerel DB): risk `IR-2025-001` "E2E TECH-514 metrik denemesi"; 2025 değer zinciri (Operations) ve vade tanımı (Kisa vade)

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | Yeni Risk Ekle → "Add Metric" ile 8 satır, adları doldur, kaydet | 5'ten fazla satır eklenebilir, sayaç, kayıt başarılı | "8 / 20 metrics", "Saved successfully" | geçti | sayaç metni, toast |
| KK-1 | Güncelle diyaloğunda "Add Metric"e art arda tıkla | 20'de durur, buton pasif | İlk denemede senkron JS tıklamasıyla 22 satır oluştu (H-1); düzeltmeden sonra 20 satır, buton `disabled` | geçti (düzeltme sonrası) | DOM sayımı |
| KK-2 | Kayıtlı riski Güncelle ile aç | 8 metrik girildiği sırayla, değerleriyle | Metrik 1..8 sırayla, Metrik 8 = 88 | geçti | form değerleri |
| KK-2 | Metrik 3'ü sil + boş satır ekle, değer zinciri/vade seç, kaydet, yeniden aç | Metrik 3 yok, boş satır kayda girmez, sıra korunur | Metrik 1,2,4,5,6,7,8; Metrik 8 = 88 | geçti | form değerleri |
| KK-3 | API: 20 / 21 metrik | 20 kabul, 21 ERR301 | `TsrsRiskAssessmentControllerTest` 26/26 | geçti | test çıktısı |
| KK-4 | AI değerlendirme diyaloğu | AI'dan gelen ≤20 metrik kesilmeden | Ekranda denenmedi (AI servisi uzak `ai.sustable.com`); kod: ortak liste + `convertMetrics` 20'de kırpar | denenmedi | — |
| KK-5 | Word raporunda tüm metrikler | Word döngüsü sınırsız | Ekranda denenmedi; Word kodu değişmedi | denenmedi | — |
| KK-6 | ≤5 metrikli eski kayıt | Değişmeden açılır | Yerelde eski kayıt yoktu; tek satırlı yeni form ve 8→7 düzenleme sorunsuz | kısmen | — |

## Hatalar
- **H-1 (düzeltildi):** "Add Metric" render beklenmeden art arda tetiklenince (`fields.length` eski) 20 sınırı aşılabiliyordu (22 satır). · KK-1 · frontend · Düzeltme: `assessment-form-fields.tsx` ekleme işleyicisi `getValues("metrics").length < METRIC_MAX` kontrolü yapıyor. Backend zaten 21+ için ERR301 döner. Yeniden denemede 20'de durdu; `tsc` temiz.

## Gözlem (bu işten bağımsız, develmaster'da da var)
- Risk değer zinciri seçilmeden **oluşturulabiliyor**, ama **güncellemede** değer zinciri zorunlu (`TsrsRiskAssessmentService` update akışı `resolveCompanyValueChain` → ERR313 "The selected value chain could not be found"). Değer zinciri olmadan oluşturulan risk, değer zinciri seçilmeden güncellenemiyor. Ayrı iş olarak değerlendirilmeli.

## Kapsam dışı kalanlar
- KK-4 (AI diyaloğu) ve KK-5 (Word indirme): uzak AI servisi çağrısı ve dosya indirme kullanıcı onayı gerektirir; denenmedi.
