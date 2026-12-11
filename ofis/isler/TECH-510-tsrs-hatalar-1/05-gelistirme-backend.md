# 05 — Geliştirme Raporu (backend): TECH-510 TSRS Hatalar-1

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend` / `.claude/worktrees/tech-510`
- **Dal:** `feature/TECH-510-tsrs-hatalar-1` (commit yok)
- **Görevler:** İş planı Backend 1–6 (7: yetki denetimi elle yapıldı, fable review Direktörde)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-2 | `TsrsReportService.buildSystemInstruction` ESG kalıbına hizalandı: erken `return` kalktı; sistem mesajı `EsgEfrPromptBuilder.system(EsgEfrPromptContext)` ile kuruluyor → taban ESG_EFR_PROMPT + (varsa) üslup + `isTitle` açıksa TITLE_PROMPT + kuyruk. Kuyruk artık sabit `tail(lang, false)` değil; başlık talimatı varsa `tail(lang, true)` (başlığa izinli). Kapalıyken çıktı birebir eskisi gibi (`TABAN\n\n` + düz kuyruk). | `service/tsrs/report/TsrsReportService.java` |
| KK-1 | Yeni migration TSRS TITLE_PROMPT'u V21_51'deki işaretsiz başlık metnine günceller ("kalın yaz" kalktı). `tsrs_ai_report_language`'da dil kolonu yok, tek (TR) kayıt güncellenir. | `db/migration/common/V54_3__tsrs_title_prompt_v2.sql` |
| KK-1 | `saveGriContent` içeriği ESG'deki gibi `AiOutputCleaner.clean(content, isTitle)` ile kaydediyor (kalan `**`/`#` silinir; başlıklı bölümde Giriş/Sonuç satırları korunur). | `TsrsReportService.java` |
| KK-3 | `wordRange` (canlı yol) ve ölü `generateCompanyInstruction` içinde `ReportAiContentSizeType.EFR` → `TSRS`. HIGH/MEDIUM/LOW talimat seviyesi `firstNonBlank` ile seçiliyor. | `TsrsReportService.java` |
| KK-4, KK-5, KK-6 | Yeni `TsrsFixedTableGridBuilder`: kod adı `COMPANY_VALUE_CHAIN` / `MATURITY_DEFINITION` olan tabloda ızgara yerine sabit sütunlu `TableGridDto` (yıl yok: `periods=[]`, `periodCount=0`, tek başlık satırı). Veri Word ile aynı (`listByCompanyAndPeriod(companyId, rapor yılı)`), başlıklar `tsrs.valueChain.col0..3` / `tsrs.maturityDefinition.col0..2`. Word'ün ilk sütunu satır etiketi + köşe başlığı (`rowHeaderLabel`), kalanlar `STATIC`/`TEXT` sütunlar (`col1..`), hücre `display`=`text`, `editable=false`. Kayıt yoksa satırsız DTO, hata yok. `TsrsTableGridRenderService`'in ortak `render`'ında `basePeriod` hesaplandıktan hemen sonra dallanır → hem `render` hem `renderForShareHolder` kapsanır; dönem Word ile aynı kural (istek dönemi, yoksa TSRS ayarı). | `service/tsrs/ai/TsrsFixedTableGridBuilder.java` (yeni), `service/tsrs/ai/TsrsTableGridRenderService.java` |
| KK-7 | Word yolu değişmedi (`TsrsAiReportWordUtil.generateTsrsTable` bu iki tabloda render'a gelmeden kendi yazıcısına dönüyor). | — |

## Doğrulama
- Derleme: `mvn -o -q -DskipTests compile` → temiz.
- `mvn -o test -Dtest='TsrsRaporIstemTest*'` → 5/5 (yeni 4: başlık açık → TITLE_PROMPT + başlıklı kuyruk; kapalı → düz kuyruk, TITLE_PROMPT yok; HIGH seviye + ACADEMIC üslup; içerik boyutu `TSRS` tipiyle aranıyor ve min/max istem metasına gidiyor).
- `mvn -o test -Dtest='TsrsSabitTabloRenderControllerTest*'` → 3/3 (değer zinciri 4 sütun, dönem ve şirket süzgeci — başka dönem ve Şirket B kaydı gelmiyor; vade tanımı 3 sütun; kayıtsız dönemde iki tablo da 200 + boş `rows`).
- `mvn -o test -Dtest='Tsrs*'` → 830 test, 0 hata (V54_3 Testcontainers'ta uygulandı).
- Yetki: yeni uç yok. `/tsrs/table/{id}/render` `hasAccessCompany(#companyId)` + `READ_ROLES`; tablo `findTableReadable` ile (sistem tablosu herkese açık, şirket tablosu yalnız sahibine). Sabit tablo verisi yalnız yetkisi denetlenmiş `companyId` ile okunuyor (test Şirket B kaydının gelmediğini doğruluyor). Paydaş yolunda `companyId` = paydaş raporunun şirketi; ayrıca sistem tabloları paydaş şablonuna/seçimine giremiyor.

## Sözleşmeden sapma
Yok (`TableGridDto` şekli aynı; yeni alan yok).

## Açık noktalar
- **FE gözlemi (madde 2):** `GridTable` bu DTO'yu çizebilir: köşe hücresi (`columnKey=null`) + 3/2 `STATIC` sütun, `previewHeaderRows` ofseti 1 doğru çıkar, `visibleLeafKeys` STATIC'i gizlemez, satır etiketi ilk sütunda (`th`), hücre `display`. Ancak **KK-6 "boş durum mesajı"** için FE'de satırsız tabloda yalnız başlık çiziliyor; mesaj yok → `table-preview-dialog.tsx`'e `data.rows.length === 0` durumunda `EmptyContent` eklenmeli (Frontend).
- Satır sırası Word ile aynı (repository sırası, `order by` yok); iki yol aynı kalsın diye sıralama eklenmedi.
- Davranış farkı: şirketin TSRS ayarında üslup (`languageType`) seçiliyse artık ESG'deki gibi isteme ekleniyor (eskiden ölü koddaydı). TSRS'ye özgü "TSRS raporlama uzmanısın" girişi eklenmedi: canlı yolda hiç gitmiyordu, DB istemi (ESG_EFR_PROMPT, TSRS tablosu) tek kaynak kaldı.
- `TsrsReportService.generateCompanyInstruction` hiçbir yerden çağrılmıyor (ölü kod); yalnız KK-3 gereği tip düzeltildi, silinmedi.
- Migration sürümü `V54_3`: develmaster/vakifbank en yüksek `V54_2`; `test`/pcaf dalları `V55–V70_12`, tpao dalı `V71–V74` (out-of-order açık, çakışma yok). TECH-514 (aynı tabandan) migration eklerse `V54_3`'ü kullanmamalı.
- Migration TITLE_PROMPT'u koşulsuz günceller (ESG V21_51 ile aynı); admin panelinden düzenlenmiş özel metin varsa üzerine yazılır.
