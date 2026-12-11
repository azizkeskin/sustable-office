# 06 — Test Raporu: TECH-510 TSRS Hatalar-1

Yazan: QA (Direktör, lokal e2e) · Tur: 1 · Tarih: 2026-11-30

## Ortam
- Backend: `sustable-backend/.claude/worktrees/tech-510` (`feature/TECH-510-tsrs-hatalar-1`, commit edilmemiş), `dev` profili, yerel `sustable_prod` kopyası. Açılışta `V54_3__tsrs_title_prompt_v2` uygulandı (Flyway 54.3).
- Frontend: `sustable-frontend/.claude/worktrees/tech-510`, foundation + esg
- Kullanıcı: kullanıcının kendi oturumu (yerleşik tarayıcı)
- Şirket / dönem: `/esg/com/146` (render isteğinde `companyId=1`), TSRS rapor dönemi 2025
- Test verisi (yerel DB): 2025 değer zinciri (Operations) ve vade tanımı (Kisa vade); "Performans ve Ücretlendirme Sistemi" bölümüne Value Chain + Maturity Definition tabloları bağlandı

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | "Performans ve Ücretlendirme Sistemi": Header Features → başlık açık + Long, kaydet; Sustable AI ile üret | Alt başlıklı, işaretsiz metin | 383 kelime, 7 paragraf; 2 başlık satırı ("Sürdürülebilirlik Odaklı Yönetim ve Ücretlendirme", "Yönetici Ücretlendirmesinde İklim Hususları"); `**`/`#` yok | geçti | `POST /tsrs/report/company/title/save` 200; log `AI istem gönderildi … sysChars=6908` |
| KK-2 | Aynı bölümde başlık kapalı + Long, yeniden üret | Başlıksız | 388 kelime, 5 paragraf, başlık satırı yok | geçti | log `sysChars=6371` (TITLE_PROMPT yok) |
| KK-3 | İçerik boyutu TSRS tanımıyla | `ReportAiContentSizeType.TSRS` | Birim test | test ile | `TsrsRaporIstemTest` |
| KK-4 | Bölümde "Linked tables: Value Chain" → önizleme | 4 sütun + kayıt, yıl sütunu yok | "Değer Zinciri Hattı / Kapsam ve Faaliyet Odakları / Açıklama ve Tanım / Coğrafi Konum" + Operations satırı | geçti | `GET /tsrs/table/18/render?period=2025` 200, diyalog metni |
| KK-5 | "Maturity Definition" → önizleme | 3 sütun + kayıt | "Zaman Aralığı / Yıl / Açıklama" + "Kisa vade, 1, …" | geçti | `GET /tsrs/table/19/render?period=2025` 200 |
| KK-6 | Dönemde kayıt yok | Boş durum, hata yok | Ekranda üretilemedi (dönem TSRS ayarından geliyor); backend testi kayıtsız dönemde satırsız DTO, FE `rows.length === 0` → `EmptyContent` | test ile | `TsrsSabitTabloRenderControllerTest` |
| KK-7 | Word'de tablolar | Değişmeden | Word kodu değişmedi; indirme denenmedi | denenmedi | — |
| KK-8 | Sekme etiketi DOM'da çok uzun metinle değiştirildi (kalıcı değil) | Numara ikonu sabit | Etiket 3 satıra kaydı, ikon 20x20, `flex-shrink: 0`, "2/3/4" ikonları aynı boy | geçti | ölçüm + yakın çekim |

## Hatalar
- Yok.

## Gözlem (bu işin kapsamı dışında)
- İçerik boyutu "Long" (1000–4000 kelime) seçiliyken iki üretim de ~385 kelime döndü; `AiOutputValidator` `TOO_SHORT` logladı. Kelime aralığı isteme gidiyor (KK-3 testi); bölümün kaynak verisi az olduğunda model kısa yazıyor. ESG/EFR'de de aynı doğrulayıcı ve istem kalıbı var; ayrı değerlendirilmeli.

## Kapsam dışı kalanlar
- KK-7: Word indirme kullanıcı onayı gerektirir; denenmedi.
- Paydaş yolunda sabit tablonun boş döndüğü ekranda denenmedi (kod + yetki denetimi).
