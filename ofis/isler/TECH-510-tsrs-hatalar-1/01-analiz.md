# 01 — Analiz: TECH-510 TSRS Hatalar-1

Yazan: IT Direktörü (hızlı yol) · Sürüm: onaylı

## Amaç
TSRS AI raporunda üç hatayı gidermek: başlık ayarının metin üretimine yansımaması, değer zinciri/vade
tablolarının önizlemede boş görünmesi ve sekme numarasının uzun bölüm adında küçülmesi.

## Mevcut durum (koddan doğrulandı)

### Madde 1 — Başlıklandırma ayarı yok sayılıyor (backend)
- FE ayarı doğru kaydediyor: `ai-card-block.tsx` → `POST /tsrs/report/company/title/save`
  → `TsrsReportService.saveCompanyTitleSetting` → `TsrsReport.isTitle`, `contentSize`.
- Üretimde ayar kullanılmıyor, `service/tsrs/report/TsrsReportService.java`:
  - `buildSystemInstruction` (~761-768): `ESG_EFR_PROMPT` doluysa hemen `return prompt.getInstruction()`;
    altındaki HIGH/MEDIUM/LOW seçimi ve `isTitle` → `TITLE_PROMPT` bloğu ölü kod.
  - 726-729: kuyruk sabit `EsgEfrPromptBuilder.tail(language, false)` → "başlık yoktur" kuyruğu; model başlığı
    açıkça yasaklanmış oluyor.
  - Yan hata: 753 ve 1117'de `ReportAiContentSizeType.EFR` kullanılıyor; TSRS için `TSRS` olmalı
    (enum'da var; şirket bazlı TSRS içerik boyutu tanımı bugün okunmuyor).
- ESG/EFR doğru çalışıyor: `EsgEfrPromptInputs` (27-34), `EsgEfrPromptBuilder` (80-84, `tail(lang, true)`),
  `AiOutputCleaner.clean(..., isTitle)`.
- `tsrs_ai_report_language.TITLE_PROMPT` metni eski ("her başlığı kalın yaz"); ESG'de `V21_51` ile işaretsiz
  başlık metnine güncellenmişti, TSRS'de güncellenmedi → markdown yasağıyla çelişir.

### Madde 2 — Değer Zinciri / Vade Tanımı önizlemesi boş (backend)
- İki tablo `V16__tsrs_table_value_chain_maturity_definition.sql` ile `tsrs_table`'a `company_id=null`,
  kod adı `COMPANY_VALUE_CHAIN` / `MATURITY_DEFINITION` olarak eklenmiş "kabuk" kayıtlar; ızgara sütunu,
  satırı, hücre tanımı yok.
- Önizleme `GET /tsrs/table/{tableId}/render` → `TsrsTableGridRenderService.render` kod adına bakmadan
  ızgara akışını çalıştırıyor: varsayılan yıl penceresi 2023/2024/2025 sütunlarını üretiyor, satır yok.
- Word doğru basıyor: `TsrsAiReportWordUtil.generateTsrsTable` (661-676) kod adına göre
  `createTableCompanyValueChain` (veri `companyValueChainService.listByCompanyAndPeriod`, 4 sütun
  `tsrs.valueChain.col0..3`) ve `createTableMaturityDefinition` (3 sütun: süre aralığı, yıl, açıklama).
- FE önizleme (`ai-linked-items-dialog.tsx` → `table-preview-dialog.tsx`, `GridTable`) değişmeden
  çalışmalı; backend aynı `TableGridDto` şeklinde dönerse yeterli.

### Madde 3 — Sekme numarası küçülüyor (frontend)
- `platform/esg/src/views/ai/shared/use-ai-tabs.tsx:32-38`: numara `Iconify mdi:number-N-box` ikonu,
  `flexShrink` yok; MUI `Tab` flex düzeninde uzun etiket ikonu sıkıştırıyor. EFR ve TSRS aynı hook'u kullanıyor.

## Kullanıcılar ve roller
Değişiklik yok; mevcut TSRS rapor yetkileri geçerli.

## İş kuralları
- **IK-1:** Bölümde "Metin içerisinde başlıklandırma kullanımı" açıksa üretilen metin bölüm içi alt
  başlıklar içerir; kapalıysa başlık içermez. İçerik boyutu (Kısa/Orta/Uzun) ve şirkete özel TSRS kelime
  aralığı uygulanır.
- **IK-2:** Değer Zinciri ve Vade Tanımı tablolarının önizlemesi, Word raporundaki aynı sütun ve verileri
  rapor dönemine göre gösterir; yıl sütunu yoktur.
- **IK-3:** Sekme numarası bölüm adının uzunluğundan bağımsız sabit boyuttadır.

## Kabul kriterleri
- **KK-1:** TSRS bölümünde başlıklandırma açıkken AI ile üretilen metinde en az bir alt başlık bulunur;
  başlıklar markdown işareti (`**`, `#`) içermez. (IK-1)
- **KK-2:** Başlıklandırma kapalıyken üretilen metinde başlık bulunmaz (mevcut davranış korunur). (IK-1)
- **KK-3:** İçerik boyutu Kısa/Orta/Uzun seçimi ve şirket için tanımlı TSRS kelime aralığı istemde kullanılır
  (EFR tanımı değil). (IK-1)
- **KK-4:** Değer Zinciri tablosu bölüme bağlıyken önizleme 4 sütunlu (Değer Zinciri Hattı, Kapsam ve Faaliyet
  Odakları, Açıklama ve Tanım, Coğrafi Konum) tabloyu ve rapor dönemindeki tüm kayıtları gösterir. (IK-2)
- **KK-5:** Vade Tanımı tablosu bölüme bağlıyken önizleme Word'deki 3 sütunu ve dönem kayıtlarını gösterir. (IK-2)
- **KK-6:** Dönemde kayıt yoksa önizleme boş durum mesajı gösterir, hata vermez. (IK-2)
- **KK-7:** Word raporundaki değer zinciri/vade tabloları değişmeden basılır. (IK-2)
- **KK-8:** TSRS ve ESG EFR raporunda uzun bölüm adlı sekmede numara ikonu diğer sekmelerle aynı boyuttadır. (IK-3)

## Veri etkisi
- Yeni / değişen tablo ve alanlar: yok.
- Migration: evet, yeni Flyway `V<n>__tsrs_title_prompt_v2.sql` — `tsrs_ai_report_language` TITLE_PROMPT
  (tr/en) metnini `V21_51`'deki işaretsiz başlık metnine günceller.
- Hesaplama etkisi: yok.

## Uç durumlar ve hatalar
- `ESG_EFR_PROMPT` kaydı yoksa mevcut `AI_PROMPT_NOT_FOUND` davranışı korunur.
- Paydaş render yolu (`renderForShareHolder`) bu iki tabloyu da boş görür; aynı düzeltme oraya uygulanır.
- Tablo tasarımcısında bu iki kabuk tablo açılırsa boş görünür (kapsam dışı; not düşüldü).

## İş planı
**Backend** (`sustable-backend`, worktree `.claude/worktrees/tech-510`)
1. `TsrsReportService.buildSystemInstruction`: erken `return`'ü kaldır; ESG'deki gibi
   HIGH/MEDIUM/LOW → `firstNonBlank`, `isTitle` açıksa TITLE_PROMPT ekle. Tercihen ESG ile aynı
   `EsgEfrPromptBuilder`/`EsgEfrPromptInputs` kalıbına hizala.
2. 726-729: `tail(language, Boolean.TRUE.equals(subject.getIsTitle()))`; çıktıya
   `AiOutputCleaner.clean(content, isTitle)` uygulanıyorsa TSRS'de de uygula.
3. 753 ve 1117: `ReportAiContentSizeType.TSRS`.
4. Flyway migration: TSRS TITLE_PROMPT metni (KK-1).
5. `TsrsTableGridRenderService.render` ve `renderForShareHolder`: kod adı `COMPANY_VALUE_CHAIN` /
   `MATURITY_DEFINITION` ise ızgara yerine sabit sütunlu `TableGridDto` kuran yeni yardımcı
   (ör. `service/tsrs/ai/TsrsFixedTableGridBuilder`); veri ve başlık mesajları Word ile aynı kaynaktan.
6. Testler: istem kurulumu birim testi (isTitle açık/kapalı → kuyruk ve TITLE_PROMPT), render entegrasyon
   testi (iki tablo, kayıtlı/kayıtsız dönem).
7. `yetki-denetcisi` + fable review.

**Frontend** (`sustable-frontend`, worktree `.claude/worktrees/tech-510`)
8. `use-ai-tabs.tsx`: `<Iconify sx={{ flexShrink: 0 }} …/>` (KK-8). FE önizleme bileşeninin sabit sütunlu
   (yıl sütunsuz) `TableGridDto`'yu doğru çizdiği BE çıktısıyla kontrol edilir; gerekirse `GridTable` düzeltmesi.

**Doğrulama:** lokal e2e (`lokal-e2e` skill'i) ile TSRS raporunda üç madde ekranda denenir.

## Açık sorular
- [ ] Madde 2 için sabit sütunlu DTO'yu FE `GridTable` + `hideEmptyPeriods` yıl sütunu olmadan çiziyor mu? — Frontend (geliştirmede doğrulanacak)
