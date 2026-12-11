# 06 — Test Raporu: IS-202612041225 aylik-yillik-sessiz-silme

Yazan: QA Developer · Tarih: 2026-12-04 · Dal: `feature/IS-202612041225-aylik-yillik-sessiz-silme`
Ortam: backend (worktree `is-202612041225`, dev profil, yerel DB) 8080; carbon 4201 / foundation 4204; tarayıcı `my.sustable.com`, şirket 138 (Sustable Şirketi), oturum kullanıcı tarafından açıldı.
Not: Yerel DB'de başka işin migration'ı (54.4) uygulanmış; backend `--spring.flyway.ignore-migration-patterns=*:missing,*:future` argümanıyla başlatıldı (dosya değişikliği yok).

## Sonuç özeti
| KK | Sonuç | Kanıt |
|---|---|---|
| KK-1 | GEÇTİ (canlı API + ekran) | 2024 yıllık varken 2024-03 (API) ve 2024-06 (ekran) aylık kayıt: yanıtta silinen yıllık `{id:28537, year:2024, month:0, totalEmission:0.24268}`; ekran: "The annual record for 2024 was deleted because a monthly record was entered. A year cannot have both annual and monthly records." (`qa/KK-1-ekran-bilgi-mesaji.png`) |
| KK-2 | GEÇTİ (canlı API + ekran) | API: 2024-03 ve 2024-04 aylık varken yıllık kayıt: yanıtta iki ay (month 3 ve 4, toplamlarıyla). Ekran: "The monthly records for 2024 (June) were deleted because an annual record was entered." (`qa/KK-2-ekran-bilgi-mesaji.png`) |
| KK-3 | GEÇTİ (canlı API + ekran) | 2024-03 yeniden kaydı (12x100): `replacedEmissions: []`; ekranda yıllık yeniden giriş yalnız "Activity data saved successfully" gösterdi, bilgi mesajı yok (`qa/KK-3-ekran-mesaj-yok.png`) |
| KK-4 | GEÇTİ (canlı, ekran) | `/ghg-source/import` ile "Upload Template": Bursa 2024-09 ve 2024-10 (iki satır) + İstanbul 2024-07; her iki tesisin yıllık kaydı bir kez listelendi. Ekran: "İstanbul Şube: ... Bursa Şube: ... A year cannot ..." (iki tesisli, tek kaynaklı `{{facility}}: ` önekli biçim); `qa/KK-4-import-bilgi-mesaji.png` |
| KK-5 | GEÇTİ (kod/aynı uç + FE birim) | Toplu Excel önizleme diyaloğu `CalculationResults.save()` üzerinden aynı `calculate/save` ucunu ve aynı bildirim yardımcısını kullanıyor (KK-1 canlı kanıtı geçerli); önizleme diyaloğunun kendisi ekranda ayrıca denenmedi |
| KK-6 | GEÇTİ (entegrasyon testi) | `approveListsReplacedAnnualAndKeepsSuccess`; veri girişçisi hesabı yok, canlı denenmedi |
| KK-7 | GEÇTİ (canlı API + SQL) | WTT'li kaynakta (step4 9314, WTT 9506) yanıtta yalnız ana kayıt 28537; SQL: WTT kaydı 28538 da silindi ama listelenmedi |
| KK-8 | GEÇTİ | `/calculate` (kayıtsız) yanıtı `replacedEmissions: []`; `calculate/save`, import ve onay yanıtlarında alan her zaman var, `success`/`successCount` korunuyor (IT: `…KeepsSuccess`, `bulkRejectReturnsEmptyReplacedList`) |
| KK-9 | GEÇTİ (entegrasyon testi) | `bulkApproveListsSharedReplacedAnnualOnce` ve `bulkApproveDoesNotListRecordCreatedInTheSameRequest`; canlı denenmedi |

Çoklu kaynak/tesis mesaj biçimi: FE birim testi 6/6 geçti (`platform/carbon/src/utils/replaced-emission.spec.ts`); ekranda çoklu tesis biçimi KK-4'te görüldü, çoklu kaynak yalnız birim testinde.

## Test koşuları
- Backend (worktree'nin kopyasında, `/tmp/claude-1000/s/111223023371/scratchpad/testcopy2`): `ReplacedEmissionNoticeIntegrationTest` (10), `ReplacedEmissionCollectorTest` (6), `EmissionGhgSourceImportServiceDescriptionTest` (4): 20/20 geçti, BUILD SUCCESS.
- Frontend: jest `replaced-emission.spec.ts` 6/6 geçti.

## Hatalar (H-n)
Yok.

## Gözlemler
- G-1: Ekran mesajı tarayıcı diline göre EN çıktı (tr dosyası ayrıca denenmedi; anahtarlar sözleşmede var).
- G-2: Aynı yıl aynı kaynak/tesis için art arda girişte silinen kayıtların toplam emisyonu, silinen kaydın kendi değeri (ör. 0.291216 = 12x100); sözleşmeyle uyumlu.

## Oluşturulan test verisi (şirket 138; yalnız bunlarla çalışıldı)
- GHG kaynak grubu 1425 "QA-SS-Grup" (3.1 kategori) ve kaynak 2997 "QA-SS-1 Kaynak" (tesisler 2218 Bursa, 2230 İstanbul; step4 9314).
- Bu kaynağa ait `company_emission` kayıtları (WTT eşleriyle, çoğu soft-delete): sonda canlı olanlar İstanbul 2024-07 (28555) ve Bursa 2024-09 (28559), 2024-10 (28557). Mevcut müşteri kayıtlarına dokunulmadı.
- Excel: `/tmp/claude-1000/s/111223023371/scratchpad/xl/ss_k4.xlsx`.

## Çalışan süreçler (kapatılmadı)
Backend 8080, carbon 4201, foundation 4204, static 3000; test kopyası `.../scratchpad/testcopy2`.
