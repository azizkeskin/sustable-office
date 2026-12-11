# 07 — Kod İncelemesi: TECH-510 TSRS Hatalar-1

Yazan: Kod İnceleyici · İncelenen: `sustable-backend` ve `sustable-frontend`, dal `feature/TECH-510-tsrs-hatalar-1`,
worktree `.claude/worktrees/tech-510`, `develmaster`'a (886ae668) göre commit edilmemiş değişiklikler

Yol kısaltmaları: `BE/` = `sustable-backend/.claude/worktrees/tech-510/src/main/java/io/sustable/api/`,
`FE/` = `sustable-frontend/.claude/worktrees/tech-510/platform/esg/src/`.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | `BE/service/tsrs/report/TsrsReportService.java:772-779` (ilgili: `buildUserInstruction` 810-841; `V9__Tsrs_Ai_Report_Language.sql`; test `TsrsRaporIstemTest.java:184-198`) | Talimat seviyesi (HIGH/MEDIUM/LOW) seçimi ilk kez canlıya giriyor, ama TSRS verisi ESG ile aynı durumda değil. ESG'de `V21_51` seviye sütunlarını NULL'ladı ve örnek metin kullanıcı mesajında `<ornek_metin>` olarak gidiyor. TSRS'de `V9` ile yazılan `instruction_high/medium/low` hâlâ dolu ve tamamı "Örnek Metin"e dayanıyor ("Örnek Metin'in biçimsel yapısıyla tam uyumlu olmalı", "Örnek metinde başlık yoksa yeni metinde de başlık eklenmemelidir"). TSRS kullanıcı mesajı ise örnek metni (`subject.getInstruction()`) hiç göndermiyor. **Senaryo:** TSRS bölümünde "Örnek metin + seviye" kaydedilmiş (FE `ai-instruction-dialog` TSRS'de açık). Değişiklikten önce taban istem gidiyordu; şimdi taban istem tamamen seviye metniyle değişiyor: model olmayan bir örnek metne uymaya yönlendiriliyor, taban istemin kuralları (TSRS numarası yasağı vb.) düşüyor, başlıklandırma açıksa seviye metni TITLE_PROMPT ile çelişiyor (KK-1 bu bölümlerde tutmayabilir). Yeni test bu davranışı sabitliyor. | Karar gerekli (İş Analisti/Direktör). Seçenek A (ESG eşleniği): `V54_3` içinde TSRS `ESG_EFR_PROMPT` satırının `instruction_high/medium/low` sütunlarını NULL'la ve örnek metni kullanıcı mesajına `<ornek_metin>` bloğu olarak ekle (kuyruk bu etiketi zaten veri sayıyor). Seçenek B (en dar): bu işte seviye seçimini açma (772-779 kaldırılır, taban istem kalır; KK-1..3 seviye seçimini gerektirmiyor), testi buna göre düzelt. |
| B-2 | küçük | `BE/service/tsrs/report/TsrsReportService.java:647-649`; `BE/service/esg/ai/prompt/AiOutputCleaner.java:28-35` | `AiOutputCleaner` artık TSRS kaydında da çalışıyor. Mevcut kayıtlı içerik kendiliğinden değişmez (toplu güncelleme yok); bölüm yeniden kaydedildiğinde etkilenir. Başlıklandırma kapalı bölümde: (a) editördeki tabloda tek metni "Sonuç/Giriş/Gelişme/Conclusion…" olan hücre boşalır (denendi: `<th><p>Sonuç</p></th>` → `<th></th>`); (b) kullanıcının elle yazdığı tek satırlık "Sonuç" paragrafı/başlığı silinir; her iki durumda `**` metnin her yerinden silinir (`a**b` → `ab`). ESG'de aynı davranış var; TSRS için yeni. Sessiz içerik kaybı, dar bir durumda. | Ortak sınıfta `SECTION_HEADING` eşleşmesini tablo hücresi (`<td>/<th>`) içinde yapma; ya da ESG eşleniği olarak kabul edip teste ve rapora not düş. TSRS `saveGriContent` için başlık açık/kapalı birim testi ekle. |
| B-3 | küçük | `BE/../test/.../TsrsRaporIstemTest.java`, `TsrsSabitTabloRenderControllerTest.java` | Testler geçiyor (yeniden çalıştırıldı: 5/5 ve 3/3) ve KK-2, KK-4/5/6 yapısını gerçekten sınıyor. Eksikler: (a) `saveGriContent` temizliği (KK-1'in "markdown işareti yok" kısmı) test edilmiyor; (b) `ESG_EFR_PROMPT` yok/boş → `AI_PROMPT_NOT_FOUND` TSRS için test edilmiyor (kod doğru, 769-771 ve 727-729); (c) KK-4/5 sütun adları (`headerRows[0][*].label`, `rowHeaderLabel`) doğrulanmıyor; (d) `period` verilmeyince TSRS ayarındaki döneme düşme test edilmiyor; (e) `V54_3` sonrası TITLE_PROMPT metninde "kalın" kalmadığı doğrulanmıyor; (f) KK-3'te kelime aralığının kullanıcı mesajına girdiği (yalnız meta) doğrulanmıyor. | (a), (b), (c) eklenmeli; diğerleri isteğe bağlı. |
| B-4 | küçük | `sustable-backend/AGENTS.md` (tsrs satırı), `docs/ESG_TABLE_API.md` §9.1; `ofis/.../05-gelistirme-frontend.md` | Depo kuralı (AGENTS "Project-Specific Coding Habits" son madde): yeni sınıf `TsrsFixedTableGridBuilder` domain haritasına, sabit tabloların render sözleşmesi (`periods=[]`, `periodCount=0`, `STATIC` `col1..`, `rowHeaderLabel` = ilk sütun) API dokümanına yazılmamış. Ayrıca FE raporu `table-preview-dialog.tsx` değişikliğini (KK-6 boş durum) listelemiyor; diff'te var. | Aynı değişiklikte güncellenmeli. |
| B-5 | öneri | `BE/service/tsrs/ai/TsrsFixedTableGridBuilder.java:114-116` | Boş alan `display=""` dönüyor; standart ızgara boş hücrede `"-"` basar (`TableGridRenderer.EMPTY_DISPLAY`), FE yalnız `null`'da `-` yazar. Önizlemede boş hücre diğer tablolardan farklı görünür. | Boş değerde `display` için `"-"` (ya da null) kullan. |
| B-6 | öneri | `BE/service/tsrs/ai/TsrsTableGridRenderService.java:196-199` | Dal ortak `render`'da olduğu için `renderForShareHolder` de kapsanıyor. Bugün erişilemez: paydaş şablonu/seçimi `findCompanyTablesWithGroup` ile yalnız şirket tablolarını sunar, sistem tabloları gelmez (geliştirici notu doğrulandı). Erişilebilir hâle gelirse paydaşa, paydaş değerleri yerine şirketin kendi değer zinciri/vade kayıtları dönerdi. | Yorum satırına bu varsayımı yaz ya da dalı `companyData` koşuluna bağla. |
| B-7 | öneri | `BE/../resources/db/migration/common/V54_3__tsrs_title_prompt_v2.sql` | Tablo/kolon adları doğru (`tsrs_ai_report_language`: `instruction`, `language_type`, `modify_date`, `modify_user`; dil kolonu yok, tek `TITLE_PROMPT` satırı — V1/V2/V9 ile karşılaştırıldı). Metin ESG `V21_51` TR metniyle aynı. `V54_3` hiçbir dalda ve worktree'de yok; çakışma yok. Notlar: güncelleme koşulsuz (admin panelinden düzenlenmiş metnin üzerine yazar, ESG ile aynı); İngilizce kullanıcıda başlık talimatı Türkçe kalır (önceden de öyle); aynı satırı `TsrsAiOrchestrator` da okur, o akış da "kalın yaz"dan kurtulur (olumlu yan etki). | TECH-514 migration eklerse `V54_3`'ü kullanmamalı (geliştirici de not etmiş). |
| B-8 | öneri | `FE/components/table-designer/table-preview-dialog.tsx:83-84`; `FE/views/ai/shared/use-ai-tabs.tsx:38` | Boş durum mesajı başlık satırı çizilmiş tablonun altında ve ESG önizlemelerinde de (satırsız tablo) görünür; `EmptyContent filled` diyalogda yüksek durabilir. `flexShrink: 0` doğru yerde (ikon `Tab`'ın flex çocuğu, `Iconify` `sx`'i yayıyor). | İkisi de ekranda görsel doğrulama bekliyor (QA, KK-6 ve KK-8). |

### Doğrulanan noktalar (bulgu değil)
- **İstem kurulumu:** Başlık kapalı ve üslup yokken sistem mesajı öncekiyle birebir aynı (`TABAN\n\n` + düz kuyruk).
  Başlık açıkken TITLE_PROMPT eklenir ve kuyruk `tail(lang, true)` olur; TITLE_PROMPT satırı yoksa düz kuyruğa
  düşer (ESG ile aynı). `instructionType`/`contentSize` null güvenli. `ESG_EFR_PROMPT` yok ya da boşsa
  `AI_PROMPT_NOT_FOUND` korunuyor (ESG'den daha sağlam: boş metinde ESG `IllegalArgumentException` verir).
  Şirket TSRS ayarındaki üslup artık isteme giriyor (ESG eşleniği, bilinçli davranış değişikliği).
- **KK-3:** `ReportAiContentSizeType.TSRS` doğru; FE TSRS ayar ekranı boyutları `TSRS` türüyle kaydediyor.
- **Sabit tablo:** Dönem Word ile aynı (istek dönemi; FE rapor dönemini iletiyor). Veri kaynağı, sütun başlıkları
  ve satır sırası Word ile aynı. DTO FE `GridTable` ile uyumlu (köşe hücresi + `STATIC` sütunlar, ofset 1,
  `periodCount=0` FE'de zaten desteklenen durum); `hideEmptyPeriods` ile çakışma yok. Şirket tablolarının kimliği
  üretildiği için (`COMPANY_<id>_…`) kod adı çakışması olamaz. Word yolu değişmedi (KK-7).
- Derleme temiz (`mvn -o -q -DskipTests compile`).

## Yetki denetimi (backend)
`yetki-denetcisi` çağrılmadı (alt ajan başka alt ajan çağıramaz); elle bakıldı, Direktör isterse ayrıca çalıştırabilir.
Yeni uç yok. `GET /tsrs/table/{tableId}/render` `hasAccessCompany(#companyId)` + `READ_ROLES`; tablo
`findTableReadable` ile (başka şirketin tablosu reddedilir, sistem tablosu okunur). Sabit tablo verisi yalnız
yetkisi denetlenmiş `companyId` ve dönemle okunuyor; test Şirket B ve başka dönem kaydının gelmediğini doğruluyor.
`saveGriContent` bölümü `findByCompanyIdAndId` ile şirket kapsamında yüklüyor. IDOR bulgusu yok.

## Sonuç
düzeltme gerekli — B-1 için karar ve düzeltme; B-2, B-3, B-4 küçük düzeltmeler.

## Direktör kararları ve yapılan düzeltmeler (2026-11-30)
- **B-1 → Seçenek B:** Talimat seviyesi (HIGH/MEDIUM/LOW) seçimi bu işte açılmadı; taban istem `instruction` olarak kaldı (eski canlı davranış). `TsrsReportService.buildSystemInstruction` içinde gerekçe yorumu var; `TsrsRaporIstemTest.talimatSeviyesiYokSayilirUslupIstemeGirer` bunu sınıyor. Seviye + örnek metin desteği ayrı iş.
- **Yetki denetimi (orta):** Paydaş yolunda değer zinciri / vade tanımı tablosu şirket kaydı okumadan yalnız başlıkla döner (`TsrsFixedTableGridBuilder.build(..., withRecords)`); "paydaş yolunda şirket verisi okunmaz" ilkesi korunur.
- **B-2:** ESG ile tutarlılık için `AiOutputCleaner` korunur; bilinen davranış olarak kayda geçti.
- **B-3:** Ek testler (temizleyici, `AI_PROMPT_NOT_FOUND`, sütun adları) yazılmadı; açık not.
- **B-4:** `AGENTS.md` domain haritası güncellendi; FE raporuna KK-6 değişikliği eklendi.
- Doğrulama: `mvn -o -q -DskipTests compile` temiz; `TsrsRaporIstemTest` 5/5, `TsrsSabitTabloRenderControllerTest` 3/3.
