# 06 — Test Raporu: IS-202611231305 tpao-dalga0-faktor-duzeltme

## Tur 1 — canlı uçtan uca test (Playwright, 2026-11-23) — SONUÇ: 22 geçti · 2 kısmen · 1 test edilemedi · 0 kaldı (kontrol listesi 25 madde)

Yazan: qa-developer · Ortam: backend worktree `is-202611231305` (8080, dev profili, `sustable_prod`), carbon 4201, foundation 4204 (süreçlere dokunulmadı).
Giriş: kullanıcının sohbette verdiği yerel admin hesabı, yalnız `http://localhost:4204/auth/login` üzerinden; form isteği aynı host (`POST localhost:4204/auth/login` → 200, sonra `GET localhost:8080/api/v1/auth/me` → 200); başka bir hosta gidiş olmadı. Hesap kurumsal (ROLE_ADMIN, şirket seçimi gerekli); test şirketi "Sustable Şirketi" (id 138, Bursa Şube, yıl 2025). Dil varsayılanı en; tr ekranı bayrak menüsünden seçildi (URL'de `/tr/` yok sayılıyor).
Kanıtlar: `qa/*.png`, `qa/KK-18-sablon-flare-hacim.xlsx`, `qa/KK-23-24-dogrulama-excel.xlsx`; madde madde sonuç `qa/kontrol-listesi.md` sonuç sütununda.

### Backend testleri (QA kendi koştu, backend worktree)
`mvn -o test -Dtest='EmissionHistorySaveAccessIntegrationTest,EmissionRecalculationControllerTest,EmissionStepKindTest,EmissionStep4SupersededConstantTest'` → **Tests run: 18, Failures: 0, Errors: 0 — BUILD SUCCESS** (HistorySaveAccess 4/4, RecalculationController 9/9; kalan sınıflar Kind/Superseded). Önceki turdaki 42 testlik tam koşu sonucu geçerli.

### KK sonuçları (canlı)
| KK | Kontrol listesi | Sonuç | Kanıt özeti |
|---|---|---|---|
| KK-31 | 2, 3, 4 | Geçti | Etiketler tr ve en doğru; soğutucu hâli eski etiketlerle |
| KK-26, 28, 68, 71 | 5, 6, 7 | Geçti | Flare 3 seçenek; warning+info sırası ve boşluk; hacimde yalnız warning |
| KK-27 | 8 | Geçti | bbl / m³ |
| KK-50, 52, 79 | 9 | Geçti (notlu) | Ham Petrol bbl; E-3 info kutusu `5.1 İşleme › Yakıt` için çıkıyor (kontrol listesi metni yanlış) |
| KK-52, 144 | 10 | Test edilemedi | Eski tanımlı kaynak yok |
| KK-51 | 11–14 | Geçti (13, 14 notlu) | Tek sütun; boş hücre kırmızı + tooltip + istek gitmedi; 0 kabul; eksi işareti girilemiyor |
| KK-76, 50 | 15 | Geçti | 419,01125426 t CO2 |
| KK-65, 66, 28 | 16 | Geçti | 8,903 / 9,103; D-1 doğal gaz üretimi 1,638 |
| KK-67, 72, 75 | 17, 18 | Geçti | 2.363,879; GWP 29,8; Excel G1 "Yakılan gaz hacmi (m³)" |
| KK-116 | 19, 20 | Geçti | Neden + Açıklama zorunlu; 5/500 sınırı |
| KK-116, 118 | 21 | Geçti (notlu) | Neden sütunu/tooltip; toplamlar 3 ondalık; değişen satır yok |
| KK-119, 145 | 22 | Geçti | `SKIPPED_LOCKED`; GWP_UPDATE'te ERR254 |
| KK-117, 150 | 23 | Kısmen | Y–AD yapısı ve boş hücreler ✓; dolu iz ve KK-150 denenmedi |
| KK-75, 117 | 24 | Kısmen | S = 29,8 flare satırlarında; kaçak satırı/iz yok |
| tr/en | 25 | Geçti (notlu) | en ekranlarında anahtar sızıntısı yok |
| KK-58 | — | Birim testiyle (canlı hesap yok) | `EmissionHistorySaveAccessIntegrationTest` 4/4 (bu turda yeniden koşuldu) |

### Olumsuz senaryolar
- Boş hücre ve alan zorunlulukları, 3 karakter açıklama, 500+ karakter, eksi değer: yukarıda.
- Kilitli yıl: Faktör düzeltmesi → `SKIPPED_LOCKED`; GWP güncellemesi → 400 `ERR254` ("The selected period (2025) is locked…"), ekran `KK-22-kilitli-yil-gwp-reddi-en.png`.
- Veri hazırlığı sırasında şirket seçmeden kaynak oluşturma: `POST /emission-ghg-source/create-group` → 403 (kurumsal hesapta şirket seçili değildi) ve arayüz bunu `MISSING_MESSAGE: Bu işlemi yapmaya yetkiniz bulunmamaktadır.` konsol hatasıyla gösterdi (çeviri anahtarı olarak Türkçe cümle kullanılmış; bu dal dışı).
- Eşzamanlı talep: bekleyen/zamanlanmış talep varken "Yeni Talep" düğmesi pasif (tasarım gereği olduğu varsayıldı).
- IDOR / yetkisiz rol: ikinci şirket ve AUDITOR hesabı olmadığı için canlı denenemedi; birim testleri geçiyor.

### Hatalar
| # | KK | İlgili | Önem | Açıklama |
|---|---|---|---|---|
| H-1 | KK-72, KK-117 (Excel) | backend | Orta | ISO 14064 doğrulama Excel'inde ham petrol üretimi bazlı flare satırının (Emissions Calculations, satır 12, sütun F) etiketi **"Energy Industries - bbl"**: aktivite adı ("Flare — Ham petrol üretimi bazlı") yerine birim görünüyor. Hacim bazlı flare satırı (13) tam ad gösteriyor. Yeniden üretme: 2025 Bursa Şube için "Flare — Crude oil production basis" 1.000 bbl kaydet → ISO raporu › Download › Verification Excel. Beklenen: "Energy Industries - Flare — … (Tier 1)". Kanıt: `qa/KK-23-24-dogrulama-excel.xlsx` F12. Sayısal değerler doğru (S12 29,8; formül 8,903). |
| H-2 | KK-30 çevresi (S-22) | backend | Düşük | Aynı satırın Q (Referans) hücresinde dahili not var: "…choice of Table 4.2.4/4.2.5 and rationale pending TPAO confirmation (S-22)". Müşteriye giden Excel'de dahili iş notu görünmemeli. |
| H-3 | KK-51 | frontend | Düşük | Hesap sonuç ekranında faaliyet verisi 0 iken "Faaliyet Verisi" sütunu/çipi boş (başlıkta sütun yok, değerler 0,00). Hata değil, tutarsız gösterim. `qa/KK-13-sifir-kabul.png` |
| H-4 | KK-116 | frontend | Düşük | Talep diyaloğunda seçili neden "Faktör Düzeltmesi", açılır listede ve tabloda "Faktör düzeltmesi" (büyük/küçük harf). `qa/KK-20-aciklama-3-karakter.png` |

Gözlemler (KK dışı / dal dışı olabilir, ana dalda doğrulanmadı): (a) Hesaplama sayfasında Kapsam 3 + "Ürün Kullanım Aşaması" kategori filtresi `POST /company-emission/ghg-source/group/filter` → 400 `ERR068` ("99 id'ye … EmissionCategory … bulunamadı"; filtre `categoryIdList:[99]`, enum id 39). Bu dalın dosyalarını etkilemiyor ama 5.1 kategori filtresi kullanılamıyor. (b) Konsolda dal dışı MISSING_MESSAGE ve asset 404 gürültüsü. (c) Kontrol listesi düzeltmeleri: adres `/ghg-source/create/[id]`; "Excel indir" arayüzde "Şablon İndir"; doğrulama Excel'i `iso-14064_verification-excel.xlsx`, sayfa adları en'de İngilizce; madde 9 E-3 kutusu; madde 16 D-1 değeri başka kaynak.

### Test verisi (QA-IS-202611231305 önekli, şirket 138 "Sustable Şirketi")
Kaynak grupları 1417 (kaçak), 1418 (flare), 1419 (ham petrol), 1420 (işleme yakıt); akışlar: flare üretim, flare hacim, flare doğal gaz üretimi (hesap kaydedilmedi), ham petrol bbl, boş kaçak tanımı yok. Kaydedilmiş 2025 / Bursa Şube hesapları: flare üretim 1.000 bbl, flare hacim 1.000.000 m³, ham petrol 1.000 bbl (şirket-yıl toplamını ~2.800 tCO₂e artırır). Yeniden hesaplama talepleri #1 (Completed, 0/1 satır değişti) ve #2 (Locked — skipped). 2024 ve 2025 CARBON kilitleri geçici kullanıldı ve açıldı. Temizlik (silme) yapılmadı; kullanıcı kararına bırakıldı.

### Test edilemeyenler ve gerekçe
- Dolu "Yeniden Hesaplama İzi" ve KK-150: değişen satır gerekir; mevcut 1.1 Sabit Yanma demo kayıtlarını yeniden hesaplamak başka kayıtları kalıcı değiştirir, Direktör onayı gerekir (alternatif: yalıtılmış şirket verisi).
- Madde 10 (kapatılmış tanım): uygun kaynak yok.
- KK-58 canlı 403, AUDITOR ekranları: hesap yok.

---

## Tur 1 — öncesi notlar (silinmedi)
## Tur 1 — Ortam hazır (2026-11-23, V71–V73 sonrası)

Önceki "ortam engeli" giderildi: migration'lar V71–V73'e taşındı. Backend worktree'de `mvn -o -q clean` sonrası `dev`
profiliyle, komut satırı parametresi `--spring.flyway.ignore-migration-patterns=*:missing` ile açıldı (DB'deki
`test` dalı V55–V70 kayıtları bu dalda yok; geçmiş tablosu değiştirilmedi, `repair` yapılmadı).
- Flyway: "Successfully applied 3 migrations to schema public, now at version v73" (V71, V72, V73).
- Veri migration'ları çalıştı: sabit_yanma_flare_hacim, is202611231305_flare_metin, _flare_d1_dogal_gaz, _kacak_metin,
  uop_ipcc_2006_ham_petrol_bbl, uop_ipcc_2006_ham_petrol_kg, is202611231305_ham_petrol_kapatma (CrudeOilFactorClosureMigration tamamlandı).
- Backend 20,7 sn'de açıldı; `GET /api/actuator/health` -> 200 `{"status":"UP"}`; logda ERROR yok.
- Frontend: foundation 4204 (`/auth/login` 200) ve carbon 4201 (`/carbon/home` 307 -> giriş; oturumsuz beklenen) çalışıyor.
  Not: worktree'de gitignore'daki `platform/*/.env` dosyaları yoktu; ana kopyadan aynen kopyalandı (ürün kodu değişmedi).
- Giriş yapılmadı; ekran testleri `qa/kontrol-listesi.md` ile kullanıcıda. KK sonuçları için Tur 1 hâlâ açık.

## Tur 1 — yöntem B: kullanıcı testi bekleniyor (güncelleme 2026-11-23)

Kullanıcı kararı ("B ile devam edelim"; "Qa olarak sustable_prod üzerinde yap."): ekran testlerini kullanıcı
`qa/kontrol-listesi.md` ile yapacak. **Ortam engeli:** backend (worktree `is-202611231305`, `dev` profili, yerel
`sustable_prod`) açılışta **Flyway doğrulamasında düştü**; migration uygulanmadı, uygulama ayakta değil.
- V55, V56, V57 bu DB'de **farklı sağlama toplamıyla zaten uygulanmış** (uygulanan / bu daldaki): V55 1167939108 / 1717135477;
  V56 -760863330 / 1314930007; V57 -996482941 / 516984308 (önceki taslak sürüm uygulanmış görünüyor).
- V58–V70 DB'de uygulanmış ama bu dalda yok ("applied migration not resolved locally").
- Çözüm `flyway repair` / yok sayma / temiz kopya DB / DB'yi dal durumuna getirme gerektirir; geçmiş tablosunu değiştirdiği
  için QA yapmadı, Direktör/kullanıcı kararı bekleniyor.
- Frontend (carbon) başlatılabildi (Ready) ama backend'siz kullanışsız; durduruldu. Şu an QA'nın çalışan süreci yok.
- Kontrol listesi hazır: `qa/kontrol-listesi.md` (25 madde; KK-58 canlı 403 ve AUDITOR "hesap yok — birim testleriyle doğrulandı").

---

## Tur 1 — önceki bölüm (otomatik testler; silinmedi)

Yazan: qa-developer · Tarih: 2026-11-23 · Tur 1 · Sonuç: **KISMİ — canlı uçtan uca test yapılamadı (ortam engeli)**

## Ortam engeli
- Port 8080 ve 4201/4204 boş; kind cluster yok. Engel port değil.
- Uygulama `dev` profiliyle yalnız `sustable_prod` (üretim kopyası) veritabanına bağlanıyor. Bu DB'ye doğrudan sorgu
  (`docker exec sustable psql`) yetki denetimince reddedildi. Backend'i bu DB'ye karşı başlatmak V55–V57 ve 6 veri
  migration'ını paylaşılan DB'ye uygular; kullanıcı onayı olmadan yapılmadı. Yalıtılmış kopya DB oluşturmak da DB erişimi gerektirdiğinden yapılamadı.
- Giriş için test kimliği verilmedi (lokal-e2e: parolayı QA yazmaz).
- Hiçbir süreç başlatılmadı/durdurulmadı; ortamda kalıntı yok. `qa/` altında ekran görüntüsü yok.

## Backend testleri (worktree `sustable-backend/.claude/worktrees/is-202611231305`, QA kendi koştu)
`mvn -o test -Dtest='EmissionHistorySaveAccessIntegrationTest,TpaoDalga0FactorDataIntegrationTest,EmissionRecalculation*Test*,EmissionStepKindTest,EmissionStep4SupersededConstantTest,KullanimTeyidiScriptIntegrationTest'`
→ **42 test, 0 hata, 0 başarısız, BUILD SUCCESS**
(TpaoDalga0FactorData 12, KullanimTeyidiScript 2, EmissionStepKind 2, EmissionStep4SupersededConstant 3, RecalculationController 9, HistorySaveAccess 4, RecalculationIntegration 10). Geliştirici raporuyla aynı.

## KK sonuçları
Durum: "Test (otomatik)" = yalnız Testcontainers/birim testiyle doğrulandı, canlı ekran/API kanıtı yok. "Test edilemedi" = canlı ortam gerekir.

| KK | Sonuç | Kanıt / not |
|---|---|---|
| KK-58 | Test (otomatik) | `EmissionHistorySaveAccessIntegrationTest` 4/4: erişimsiz şirket, karışık liste, boş liste 403; kendi şirketi 200. Canlı IDOR çağrısı yapılamadı |
| KK-26/27/28/65/67/72/75 | Test (otomatik) | `TpaoDalga0FactorDataIntegrationTest` (flare 1.000 bbl → CO2 8,903 t / 9,103 tCO2e; D-1 → 1,638; hacim 2.363,879 tCO2e; GWP 29,8). Excel G/H (KK-72) dosyada doğrulanamadı |
| KK-68/71 | Test (otomatik) kısmı | `kind` değerleri backend'de; ekran uyarıları (Alert sırası/boşluk) canlı doğrulanamadı |
| KK-50/52/76/79/144 | Test (otomatik) | 5.1 bbl 1.000 bbl → CO2 419,01 t; 470 kapatma; `newSourceClosed`; `includeId`. Ekranda "ham petrol listede yok / E-3 info" doğrulanamadı |
| KK-51 | Kısmi (otomatik) | Frontend `validate.spec.ts` rapor edildi (5/5; QA koşmadı). 0 geçerli, boş hücre işareti canlı denenemedi. Backend 5.1 kg birimi "Adet" açık nokta (geliştirici raporu #2) hâlâ açık |
| KK-31 | Test edilemedi (canlı) | Etiket değişimi yalnız ekranda görülür; backend `OIL_GAS_FUGITIVE` kind testli |
| KK-116/118/119/145/150 | Test (otomatik) | `EmissionRecalculationIntegrationTest` 10/10 + controller 9/9: neden alanları (ERR545/546), toplamlar, `SKIPPED_LOCKED`, GWP_UPDATE/OTHER'da `ERR254`/`FAILED` korunur, en son iz. Canlı ekran denenmedi |
| KK-117 | **Test edilemedi** | Doğrulama Excel'inin (Y–AD) dosyayı açarak kontrolü yapılamadı; geliştirici de dosya düzeyinde test yazmadı (açık nokta 4) |
| KK-29/147 | Kapsam dışı (kullanıcı/Direktör) | |
| KK-30/73/74 | Kısmi (S-30) | kapsam dışı |
| KK-120/148/149 | Kapsam dışı | G-1 tablosu hâlâ "bekliyor" |

Sayım (bu kapsamdaki KK'ler): canlı doğrulanan 0; otomatik testle desteklenen 20 (KK-26,27,28,50,52,58,65,67,68*,71*,72*,75,76,79,116,118,119,144,145,150); test edilemedi: KK-31, KK-51 (ekran), KK-117, ekran bölümleri (*).

## Hatalar
Test edilebilen kısımda hata bulunmadı (H listesi boş). Bilgi: geliştiricinin raporladığı açık noktalar (5.1 kg "Adet", 4.1→5.1 taşıma, Excel dosya testi yok) ürün kararı bekliyor.

## Devam için gerekenler (Tur 1 tamamlanmadı)
1. Kullanıcı onayı: backend'i worktree'den `dev` profiliyle `sustable_prod` üzerinde başlatmak (V55–V57 + dalga0 veri migration'ları uygulanır) ya da yalıtılmış kopya DB (ör. `sustable_scratch`) verilmesi.
2. Giriş için ROLE_ADMIN ve şirket kullanıcısı test kimlikleri (ayrıca ikinci şirket için IDOR) ve AUDITOR hesabı.
3. Bunlarla: KK-58 canlı 403, KK-117 Excel Y–AD, ekran KK'leri tr+en, `qa/` görüntüleri.

---

## Tur 2 (2026-11-23; H-1…H-4 yeniden test)

Ortam: Tur 1'deki backend durduruldu, aynı yöntemle yeniden başlatıldı (worktree `is-202611231305`, `dev` profili, yerel `sustable_prod`,
`--spring.flyway.ignore-migration-patterns=*:missing`, `SUSTABLE_ALLOWED_ORIGINS` ile CORS). Logda "Successfully applied 1 migration ...
now at version v74" ve "Applying data migration: is202611231305_faktor_etiket" görüldü; açılış ERROR'suz, `/api/actuator/health` 200.
Giriş yalnız `localhost:4204/auth/login` (oturum açık geldi); şirket "Sustable Şirketi" (138), Bursa Şube, 2025. Kaçak ve doğal gaz flare
satırlarını üretmek için arayüzden iki kayıt eklendi: "QA-IS-202611231305 flare dogalgaz uretim" 2025 değeri 0 (kaydedildi) ve
"QA-IS-202611231305 kacak ham petrol T2" kaynak akışı (Karada Üretim Faaliyetleri / Üretilen Ürün / Ham Petrol, bbl; hesap 0 ile kaydedildi).

| H | KK | Sonuç | Kanıt |
|---|---|---|---|
| H-1 | KK-72, KK-117 | **Geçti** | İndirilen Excel (tr ve en), "Emissions Calculations" F sütunu: ham petrol flare satırı (12) en "Energy Industries - Flare — Crude oil production basis (Tier 1)" / tr "Enerji Sektörü - Flare — Ham petrol üretimi bazlı (Tier 1)"; doğal gaz flare satırı (14) en "… Natural gas production basis (Tier 1)" / tr "… Doğal gaz üretimi bazlı (Tier 1)"; hacim flare (13) değişmedi. Petrol sektörü kaçak satırı (19): en "Onshore Production Activities - Produced Product - Crude Oil", tr "Karada Üretim Faaliyetleri - Üretilen Ürün - Ham Petrol". Artık "Energy Industries - bbl" yok. `qa/Tur2-H1-H2-dogrulama-excel.xlsx` (en), `Tur2-H1-H2-dogrulama-excel-tr.xlsx`, `Tur2-H1-kacak-dogrulama-excel-tr.xlsx`, `Tur2-H1-kacak-dogrulama-excel-en.xlsx` |
| H-2 | KK-72, KK-117 | **Geçti** | Q sütunu: ham petrol flare (Q12) "IPCC 2006, Vol. 2, Ch. 4, Table 4.2.5 ... Selected value: upper bound of the range." (tr karşılığı aynı yapıda); doğal gaz flare (Q14) "Gas production – flaring ..." ; iç not "TPAO teyidine bağlıdır (S-22)" / "pending TPAO confirmation (S-22)" iki dilde de yok. Kaçak referansı (Q19) "Referans bekleniyor — faktör kaynağı TPAO tarafından iletilecek." / "Reference pending — factor source to be provided by TPAO." ("(S-30)" kodu yok). Aynı dosyalar |
| H-3 | KK-51 | **Geçti** | tr, `/carbon/com/138/calculate/source/1419`, 2025, 0 bbl, Hesapla: "Faaliyet Verisi" sütunu var, satırda "Ham petrol miktarı (bbl): 0,00", Toplam satırı CO2/CH4/N2O/Toplam hepsi "0,00" (sütun kayması yok). Doğal gaz flare akışında 0 ile de aynı görünüm ("Doğal gaz üretim miktarı (m³): 0,00", Toplam dolu). `qa/Tur2-H3-sifir-sonuc-tr.png`. Bu kayıt Kaydet'e basılmadı (ham petrol hesabı dokunulmadı) |
| H-4 | KK-116 | **Geçti** | tr, `/carbon/com/138/admin/emission-recalculation` > Yeni Talep: Neden seçimi sonrası kutuda "Faktör düzeltmesi" (yalnız ilk harf büyük; "Faktör Düzeltmesi" değil); listedeki Neden sütunu da "Faktör düzeltmesi". `qa/Tur2-H4-neden-secimi-tr.png` |

Notlar:
- Konsolda önceki turdaki dal dışı MISSING_MESSAGE / asset 404 gürültüsü sürüyor; H-1…H-4 ile ilgili yeni hata yok.
- Ham petrol 5.1 satırı (Q56) "IPCC (2006), Vol 2., Chapter 2, Table 2.2." referansı: bu H'lerin kapsamı dışında, değişmedi.
- H-4 en dilinde yeniden denenmedi (Tur 1'de KK-25 ile en doğrulanmıştı; ek değişiklik yalnız `textTransform`).

**Tur 2 sonucu:** H-1, H-2, H-3, H-4 kapandı; açık H kalmadı. Test verisi (QA önekli kayıtlar) silinmedi.
