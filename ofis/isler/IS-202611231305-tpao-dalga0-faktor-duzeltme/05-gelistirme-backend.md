# 05 — Geliştirme Raporu (backend): IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md` · Tarih: 2026-11-23 (1. tur)

- **Depo / worktree:** `sustable-backend/.claude/worktrees/is-202611231305`
- **Dal:** `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme` (yerel `develmaster`'dan; commit yok)
- **Görevler:** G-1, G-2, G-3, G-4, G-5, G-6, G-7 (G-8 bu turda yok — kullanıcı kararı bekleniyor)
- **Sözleşme sürümü:** `04-gorev-dagilimi.md` + değişiklik kaydı "2026-11-23 #2" (`SKIPPED_LOCKED`, KK-150)

## Yapılanlar

### G-1 Kullanım teyidi (KK-120, KK-148, KK-149)
- Betik: `docs/sql/is-202611231305-kullanim-teyidi.sql` — `BEGIN TRANSACTION READ ONLY; … ROLLBACK;`, yalnız kümelenmiş
  `SELECT` (şirket × yıl, CARBON kilidi sütunu). Bölümler: 1a/1b/1c flare (`company_emission`, PENDING
  `pending_company_emission`, `emission_ghg_source`), 2a/2b 4.1 ham petrol 470, 3a/3b `TPAO_FE_*`, 4 (bilgi)
  5.1 işleme › IPCC 2006 kaynakları.
- **Yalnız yerelde doğrulandı:** `KullanimTeyidiScriptIntegrationTest` betiği Testcontainers şemasında çalıştırır (8 sorgu
  hatasız; yazma ifadesi yok). TPAO, ana canlı ya da test ortamına bağlanılmadı.
- **Direktör/kullanıcı adımı:** betik salt okunur kullanıcıyla TPAO ve ana canlıda çalıştırılmalı:
  `psql "<bağlantı>" -v ON_ERROR_STOP=1 -f docs/sql/is-202611231305-kullanim-teyidi.sql`. Sonuçlar bu dosyaya işlenecek.
- **Karar kapısı (KK-149):** D-1 değer düzeltmesi ayrı anahtardadır (`is202611231305_flare_d1_dogal_gaz`). Bölüm 1 herhangi
  bir ortamda > 0 çıkarsa `FlareNaturalGasValueMigration` sınıfı ve `V73`'teki o satır birleştirmeden önce kaldırılır; diğer
  her şey bağımsızdır. Bölüm 1 = 0 ise flare için yeniden hesaplama talebi açılmaz, bildirim yok (KK-148; kod tarafı iş açmaz).

| Ortam | Bölüm 1 (flare) | Bölüm 2 (470) | Bölüm 3 (TPAO_FE) | Bölüm 4 | Çalıştıran / tarih |
|---|---|---|---|---|---|
| TPAO | bekliyor | bekliyor | bekliyor | bekliyor | |
| Ana canlı | bekliyor | bekliyor | bekliyor | bekliyor | |

### KK tablosu

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-58 | `@PreAuthorize(USER_ROLES && hasAccessCompany(#items.![companyId]))`; erişimsiz şirket, karışık liste, boş liste → 403; kendi şirketi → 200 | `controller/history/EmissionHistoryController`, test `EmissionHistorySaveAccessIntegrationTest` |
| KK-26 | Flare adları tr/en "Flare — …" ile başlar, yöntem adda; hacim bazlı yeni seçenek; `kind` FLARE_PRODUCTION/FLARE_VOLUME; en arayüzde "Default" adı kalmadı | `FlareTextMigration`, `FlareVolumeMigration` + `sabit_yanma_flare_hacim.csv`, `EmissionStepKind` |
| KK-27 | Argüman "Ham petrol üretim miktarı (bbl)"; Adım 3 "Varsayılan/Default"; Adım 4 "bbl"; faktör birimi "kg/Tj" değil | `FlareTextMigration` |
| KK-28 | Mevcut ham petrol flare verisi doğru hesaplıyor (çarpan 1, 0,158987 dönüşüm; değerler t/m³): 1.000 bbl → CO₂ 8,903 t, toplam 9,103 tCO₂e. **Değer değişikliği gerekmedi** (D-2 yalnız metin) | test `crudeOilProductionFlare` |
| KK-65 | D-1: düzeltilmiş değerler (CO₂ 0,0016; CH₄ 0,000001; N₂O 0,000000029 kg/m³) **yeni faktör satırı**; eski satır silinmedi, `superseded_by_id` ile işaretli ve seçilmiyor → 1,638 tCO₂e | `FlareNaturalGasValueMigration`, `EmissionFactorDataPatch.supersede`, `EmissionStep4.getEmissionConstant` |
| KK-66 | Referans metni kalıbı (IPCC 2006 Cilt 2 Bölüm 4 Tablo 4.2.5, "Oil/Gas production – flaring", seçilen değer + "S-22 teyidine bağlı") | `FlareTextMigration` — tablo no S-22'ye bağlı |
| KK-67 | Hacim bazlı satır 2,0 / 0,012 / 0,000023 kg/m³, birim kimliğinde `_GWP_2980_` → 2.363,879 tCO₂e | `sabit_yanma_flare_hacim.csv` |
| KK-68, KK-71 | Ön yüz için `kind` (S-2) | `EmissionStepKind`, `EmissionStep2Service` |
| KK-72 | Hacim bazlı satırda faaliyet verisi = arg0 (m³), birim "m³"; Excel G/H mevcut mantıkla dolar | veri; Excel'de ayrı kod gerekmedi |
| KK-75 | Flare (üç seçenek) ve `TPAO_FE_*` hesaplarında CH₄ GWP 29,8 (mevcut `_GWP_2980_` yolu) | testler `flaredVolume`, `oilGasFugitiveUsesFossilMethaneGwp` |
| KK-31 (veri), KK-147 | `TPAO_FE_*` en adları (E-1 tablosu), `kind = OIL_GAS_FUGITIVE`; ortak veri olduğu için tüm müşterilerde aynı adlar | `OilGasFugitiveTextMigration` |
| KK-73 (kısmi) | "ref1" → "Referans bekleniyor — faktör kaynağı TPAO tarafından iletilecek (S-30)" / en | aynı |
| KK-74 (kısmi), KK-30 (kısmi) | Birim etiketi "m3" → "m³", argüman adlarında birim parantezi. **Değerler, dönüşüm (0,45; 0,0129), faktör birimi ve iletim hattı yapısı değişmedi** (S-30) | aynı; test `oilGasFugitiveTextsOnly` |
| KK-50 | 5.1 Ürün Kullanım Aşaması › Ham Petrol › **bbl** birimi (4 sektör): NKD 42,3 TJ/Gg, yoğunluk 0,85 kg/L, 1 bbl = 158,987 L → 1.000 bbl = CO₂ 419,01 t | `ipcc_2006_ham_petrol_bbl.csv`, `UseOfProductCrudeOilBblMigration`, `UseOfProductEmissionFuelDataInitializer.initCrudeOilBbl` |
| KK-51 (backend) | bbl biriminde tek argüman (ARG_0 "Ham petrol miktarı (bbl)"); "Adet" yok. kg birimi için bkz. Açık noktalar | aynı |
| KK-52, KK-76 | 4.1 "Ham Petrol (bbl)" (470) yeni tanımda kapatıldı (`new_source_selectable=false`), listelenmez; `includeId` ile mevcut seçim döner; "bll" → "bbl" | `CrudeOilFactorClosureMigration` |
| KK-79, KK-144 | 5.1 Satılan Ürünlerin İşlenmesi › IPCC 2006 yanma faktörleri yeni tanımda kapalı; `/database` → `newSourceClosed=true`; `/step1` boş; `includeId` ile mevcut seçim döner; mevcut kaynağa 2026 verisi hesaplanır | aynı + `EmissionStep1Repository.existsConstant`, `EmissionDatabaseService` |
| KK-77 | Mekanizma: taşınan kayıt yeniden hesaplandığında önceki faktör (470) izde görünür (S-8 adları, X-1 AB). Otomatik taşıma yok — bkz. Açık noktalar | `EmissionFactorNames`, `EmissionRecalculationTrail` |
| KK-116 | `reasonType` (zorunlu, `ERR545`), `reasonDescription` (trim sonrası 5–500, `ERR546`); kalemde önceki/yeni faktör id + özet; S-8 `oldEmissionConstantName/newEmissionConstantName` | `EmissionRecalculationRequestService`, `EmissionRecalculationItems`, `EmissionFactorNames`, `V56` |
| KK-117, KK-150 | Doğrulama Excel'i Y–AD: grubun **en son** uygulanmış talebi; Y = o talepten hemen önceki grup toplamı, Z `=X`, AA `=Z-Y` (artış kırmızı / azalma yeşil), AB "faktör adı: değerler birim", AC `dd.MM.yyyy HH:mm`, AD "tür — açıklama"; değişmemiş grupta boş. Önceki izler S-8 detayında | `Iso14064VerificationExcelUtils`, `CompanyEmissionExcelDto`, `EmissionRecalculationTrail`, `text-message{,_tr}.properties` |
| KK-118 | `oldTotal/newTotal` uygulama transaction'ında ölçülür (şirket-yıl, silinmemiş tüm gruplar, WTT dahil); DTO `difference`, `differencePercent` (2 ondalık, `oldTotal=0` → null); yalnız `COMPLETED*` iken dolu | `EmissionRecalculationApplier`, `CompanyEmissionGroupRepository.sumTotalByCompanyAndPeriod` |
| KK-119, KK-145 | `SKIPPED_LOCKED`: yalnız `FACTOR_CORRECTION` — açılışta kilitli → 201 + kayıt, iş planlanmaz; iş başında ya da uygulamaya geçerken kilitli → aynı durum, `CALCULATED` kalemler `SKIPPED`, `changedCount=0`, `errorMessage=null`, toplamlar null, `deletable/cancellable=false`, bildirim/e-posta yok. Diğer nedenlerde `ERR254`/`FAILED` değişmedi | `EmissionRecalculationRequestService`, `EmissionRecalculationStepService` (`StartKind.SKIPPED_LOCKED`, `ApplyGate`), `EmissionRecalculationExecutor`, `EmissionRecalculationNotifier` |
| KK-148 | Kod flare için iş açmaz; karar G-1 sonucuna bağlı | — |

### G-2 Adım API'si (S-1…S-4)
- `kind` (`dto/emission/step/EmissionStepKind`, kimlikten tek yerde), yanıt öğesi `EmissionStepItemDto {id, name, kind}` (step1, step2).
- `includeId` step1…4; filtre: altında yeni tanımda seçilebilir (ve dönemde geçerli) faktör olmayan öğe listelenmez
  (`… and (c.newSourceSelectable = true or sX.id = :includeId)`).
- `newSourceClosed`: kategori × veritabanında faktör var ama hiçbiri seçilebilir değil.
- Doküman: `docs/EMISSION_DATA_STEPS_API.md` (yeni), `docs/README.md` indeks.

### Şema (Flyway)
- `V71__emisyon_faktor_yeni_tanim_bayragi.sql` (eski V55) — `emission_constant.new_source_selectable boolean not null default true`,
  `superseded_by_id bigint` (FK).
- `V72__yeniden_hesaplama_neden_ve_toplam.sql` (eski V56) — talep `reason_type`, `reason_description varchar(500)`, `old_total`, `new_total`;
  kalem `old_factor_summary`, `new_factor_summary`; index.
- `V73__tpao_dalga0_faktor_verisi.sql` (eski V57) — 6 veri migration anahtarı (`data_init_history`).
- Numara kontrolü: bkz. "Migration yeniden numaralandırma" (en yüksek `test`'te `V70`); birleştirmeden önce tüm dallarda yeniden kontrol (ve `tpao`'da en yüksek
  `V21_54`, gelenler büyük — G-8'de).

### Veri migration'ları (`init/migration/migrations/carbon/dalga0/`)
Sıra (`data_init_history` id): `sabit_yanma_flare_hacim` (CSV) → `is202611231305_flare_metin` → `is202611231305_flare_d1_dogal_gaz`
→ `is202611231305_kacak_metin` → `uop_ipcc_2006_ham_petrol_bbl` (CSV) → `is202611231305_ham_petrol_kapatma`.
Yardımcı `EmissionFactorDataPatch` (JDBC): metin yerinde; değer yalnız `supersede` ile (yeni satır + eski işaret);
kapatma `new_source_selectable=false`; kimlikler değişmez; bulunamayan kimlik atlanır, tekrar çalıştırılabilir.

## Doğrulama
- Derleme: `mvn -o -q spotless:apply`, `mvn -o -q clean compile -DskipTests` → hatasız.
- Hedefli testler (hepsi geçti):
  - `mvn -o test -Dtest='EmissionHistorySaveAccessIntegrationTest'` → 4/4
  - `mvn -o test -Dtest='KullanimTeyidiScriptIntegrationTest'` → 2/2
  - `mvn -o test -Dtest='EmissionRecalculation*Test*'` → 19/19 (controller 9, entegrasyon 10; yeni: neden doğrulaması,
    `SKIPPED_LOCKED` açılış/başlangıç/uygulama öncesi, olağan talepte `FAILED` korunur, KK-118 toplamları, faktör adları/özetleri,
    KK-150 en son iz)
  - `mvn -o test -Dtest='TpaoDalga0FactorDataIntegrationTest'` → 12/12 (KK-26…KK-28, KK-50…KK-52, KK-65…KK-67, KK-73…KK-76,
    KK-79, KK-144, `newSourceClosed`)
  - `mvn -o test -Dtest='EmissionStepKindTest,EmissionStep4SupersededConstantTest'` → 5/5
- Tam tur: `rm -rf target/test-classes && mvn -o test` → **2658 test, 0 hata, 0 başarısız**, 509 sınıf, BUILD SUCCESS.

## Sözleşmeden sapma
Yok (API alanları, yollar, yetki ve hata anlamları sözleşmedeki gibi). Bilgi notları:
- Hata kodları `ERR545`, `ERR546` (sözleşme "son kod ERR525" diyordu; develmaster'da son kod `ERR544`). Ön yüz kodu sabit
  değerle eşliyorsa bu numaraları kullanmalı.
- V-2…V-6 uygulama biçimi: uygulanmış CSV'ler (`sabit_yanma_tpao`, `sizinti_tpao_2`, `purchase_goods_tpao`) **değiştirilmedi**,
  checksum taşıması gerekmedi. Düzeltmeler CSV yüklemesinden sonra çalışan Java veri migration'larıyla yapılır; böylece (a) CSV'yi
  yüklemiş ve (b) yüklememiş (tpao) ortam aynı sonuca varır. Yeni veri (hacim bazlı flare, 5.1 bbl) yeni CSV anahtarlarıyla.
- Ham petrol flare faktör birimi "t/m³" yazıldı (tasarım "kg/m³" öneriyordu): saklanan değer 0,056 Gg/10³ m³ = t/m³ ve
  çarpan 1; "kg/m³" yazmak değeri yanlış gösterirdi. Değeri kg'a çevirmek değer değişikliği olurdu (kural gereği yeni satır);
  sonuç aynı olduğundan yapılmadı.

## Açık noktalar
1. **G-1 sonuçları** (TPAO + ana canlı) onay kapısı 2'den önce zorunlu; KK-149 kapısı için yukarıdaki tablo doldurulmalı.
2. **5.1 kg birimli ham petrol "Adet"i (KK-51 kısmi):** mevcut `KG` birimleri "Adet × kg" iki argümanlı; parametreyi kaldırmak
   eski kayıtların yeniden hesaplamasını değiştirir (S-45). Seçenek: kg için tek argümanlı yeni birim eklenip eskisi yeni tanımda
   kapatılır. Karar İA/PM'de; bbl birimi tek argümanla hazır.
3. **4.1 → 5.1 taşıma (V-5, KK-77):** otomatik taşıma yazılmadı. IK-76 taşımayı "kullanıcıyla birlikte" tanımlıyor ve hedef
   alt kategori/sektör kullanıcı seçimi; migration sahip şirketleri log'a yazar, G-1 Bölüm 2 sayıları verir. Kullanım çıkarsa
   kaynak elle 5.1 bbl zincirine taşınır ve `FACTOR_CORRECTION` talebi açılır; iz mekanizması (önceki faktör adı/özeti) hazır.
4. **Excel izi grup düzeyinde:** doğrulama Excel'i satırı emisyon grubudur (yıllık); iz, grubun satırlarına uygulanmış en son
   talepten kurulur. WTT grupları için iz gösterilmez. Excel dosyası uçtan uca otomatik testle doğrulanmadı (iz servisi ve
   KK-150 entegrasyon testinde); QA'nın test ortamında örnek kayıtla (KK-116) dosyayı açıp Y–AD'yi kontrol etmesi gerekir.
5. KK-66 tablo numarası/gerekçe S-22'ye, KK-28 beklenen değer S-22'ye, KK-50 NKD S-26'ya, KK-30/KK-73/KK-74 S-30'a bağlı (metinler
   "teyide bağlı" notuyla). İletim hattı argümanı "Ham Petrol Botu Hattı…" yazımı ("Boru"?) S-30 ile birlikte netleşmeli.
6. KK-74: `TPAO_FE_BY_LAND_PM_NG` faktör birimi "kg/bbl" ve iletim hattı "tCO2e/MWh" değiştirilmedi (birim anlamı S-30).
7. `yetki-denetcisi` incelemesi: G-6 (`/emission/history/save`) ve `includeId` (ortak faktör verisi; şirket verisi döndürmez).
8. G-8 (tpao provası) yapılmadı.

## İnceleme turu 1 (07-inceleme; B-2, B-3, B-4, B-7)

Tarih: 2026-11-23 · Worktree ve dal aynı; commit yok.

### B-3 — KK-117 / KK-150 doğrulama Excel'i (gerçek hata, düzeltildi)
- **Doğrulama:** `GroupTrail.previousTotal` talepte yazılmayan satırlar için *bugünkü* değeri kullanıyordu. Yeniden
  hesaplamadan sonra gruptaki başka bir satır düzeltilir ya da eklenirse Y "hemen önceki değer" olmaktan çıkıyordu
  (testteki senaryoda doğru Y = 5 + N iken eski kod 5 + 7 = 12 verirdi).
- **Düzeltme:** Uygulama transaction'ında, satır yazılmadan önce grubun toplamı ölçülüp her `APPLIED` kaleme yazılır
  (`emission_recalculation_item.old_group_total`, V56'ya eklendi; V56 hiçbir ortama gitmedi, hook izin verdi). İz bu
  anlık görüntüyü kullanır. Bu alandan önceki eski talepler için önceki yaklaşık hesap yedek olarak kalır.
- **Dosya düzeyinde test:** `EmissionRecalculationIntegrationTest.verificationExcelShowsTrailCells`: tek grupta iki satır,
  1. talep (FACTOR_CORRECTION) → 2. talep (GWP_UPDATE) → sonra yazılmayan satır elle 7 yapılır. Excel
  `Iso14064VerificationExcelUtils.createExcel()` ile üretilir, bayta yazılır, POI ile yeniden açılır ve hücreler denetlenir:
  0. satırda Y–AD birleşik "Yeniden Hesaplama İzi", 1. satırda 6 alt başlık; izli satırda Y = son talep anındaki grup toplamı
  (KK-150), Z formülü `X{n}`, AA `Z{n}-Y{n}`, AB "ad: özet", AC `dd.MM.yyyy HH:mm`, AD = GWP_UPDATE metni + " — açıklama"
  (son talep; ilk talebin nedeni görünmez); WTT grup satırlarında Y–AD boş; AA için iki kurallı koşullu biçim veri satırlarını
  kapsar. Kilitli (`SKIPPED_LOCKED`) talepte kalem `APPLIED` olmadığı için iz oluşmaz (izsiz grup = boş hücre, aynı test yolu).
- Mevcut `trailShowsOnlyTheLatestRecalculation` testi satır ve grup toplamını tutarlı kuracak şekilde güncellendi.

### B-4 — KK-118 toplam kapsamı (gerçek sapma, düzeltildi)
- **Doğrulama:** Envanter ekranı ISO 14064 "Toplam emisyon sonuçları" (`/iso-14064-1/report/inventory/total-emission` →
  `DashboardEmissionService.getCorporateEmissionInventoryStatistic`). Bu toplam: satır bazlı, **önemlilik eşiği** uygulanmış
  (`emissionImportant` null ya da ≥ eşik/100; eşik sınırdan, yoksa 25), sınırda tesis listesi varsa yalnız o tesisler,
  biyokütlede yalnız pozitif satırlar (negatifler ayrı). Eski sorgu (`sumTotalByCompanyAndPeriod`) tüm grupları topluyor,
  eşik ve tesis filtresi uygulamıyordu → önemsiz kaynağı olan şirkette ekran toplamıyla tutmuyordu. WTT her iki tanımda dahil.
- **Düzeltme:** `EmissionInventoryTotal.of(companyId, period)` + `CompanyEmissionRepository.sumInventoryTotal` (ekranla aynı
  koşullar; Quartz iş parçacığında kullanıcı olmadığı için veri giriş kullanıcısı filtresi yok). `EmissionRecalculationApplier`
  öncesi/sonrası bununla ölçer; eski grup sorgusu kaldırıldı.
- **Test:** `companyYearTotalsMatchInventoryScreen`: önemli kaynak + `emission_important = 0.10` önemsiz kaynak; `oldTotal`
  ve `newTotal` ekranın kullandığı `DashboardEmissionService.getCategoryTypeTotalEmissionsStatisticDtoList` toplamına eşit,
  şirketin tüm satır toplamından küçük. `snapshotsCompanyYearTotalsAndFactorTrail` satır tanımına göre güncellendi.
- **Bilgi (mevcut, bu işin dışında):** Doğrulama Excel'inin "Emisyon Sonuçları" sayfası önemlilik eşiğini
  `emissionImportant()` (×100) ile `treshold()` (/100) karşılaştırıyor; pratikte eşik uygulanmıyor ve ekranla tutmuyor
  (`CompanyEmissionExcelOrchestrator.getEmissionResultExcelDtos`). Sözleşmedeki "envanter ekranı ve doğrulama Excel'i"
  iki ayrı tanım veriyor; ekran tanımı esas alındı. Excel'deki eşik hatası ayrı iş olarak önerilir.

### B-2 — KK-51 kg yolu (İA netleştirmesi a/b/c)
- 5.1 Ürün Kullanım Aşaması › IPCC 2006 › 4 sektör › Ham Petrol › Varsayılan altına tek argümanlı yeni birim
  `KG_AMOUNT` ("kg"; ARG_0 "Ham petrol miktarı (kg)" / "Crude oil quantity (kg)"). Yeni CSV
  `ipcc_2006_ham_petrol_kg.csv` (eski `ipcc_2006.csv` kg satırlarının kopyası; yalnız birim kimliği ve argümanlar farklı,
  faktör/NKD/dönüşüm aynı), yeni anahtar `uop_ipcc_2006_ham_petrol_kg` (`UseOfProductCrudeOilKgMigration`,
  `UseOfProductEmissionFuelDataInitializer.initCrudeOilKg`). Uygulanmış CSV'ye dokunulmadı; faktör UPDATE yok.
- Eski "Adet × kg" (`KG`) birimi `CrudeOilFactorClosureMigration` içinde `new_source_selectable = false` ile yeni tanımda
  kapatılır (4.1/470 ile aynı bayrak). Kayıtlar, Adet/kg değerleri değişmez (b); `includeId` ile eski birim döner, argümanları
  ARG_0/ARG_1 olarak kalır, yeni dönem verisi Adet × kg ile girilir (c). V57'ye anahtar kapatmadan önce eklendi (V57 de
  hiçbir ortama gitmedi).
- **Test:** `TpaoDalga0FactorDataIntegrationTest.useOfProductCrudeOilKgHasSingleArgument`: yeni birim tek ARG_0, tr/en adları;
  eski birim ARG_0+ARG_1; 1.000 kg (yeni) toplam ve CO₂ = Adet 1 × 1.000 kg (eski); eski faktörler kapalı, yenisi açık;
  `/emission/data/step4` eskiyi listelemez, yeniyi listeler, `includeId` ile eskiyi döner.
- Ön yüz etkisi yok (birim listesi API'den gelir; `newSourceClosed` değişmez çünkü kategoride açık faktör var).

### Küçük bulgular
- **B-7 düzeltildi:** `EmissionFactorDataPatch.describeFactor` yorumu davranışa uyduruldu (yerine geçilmiş satırlar dahil,
  yalnız metin).
- **B-5 bırakıldı:** kalem uyarıları bu modülde hep sabit Türkçe (`"Satır hesaptan sonra değişti ya da silindi"` mevcut);
  yalnız bir tanesini yerelleştirmek tutarsızlık doğurur. Ayrı iş: kalem uyarılarının tümünü mesaj anahtarına taşımak.
- **B-8 bırakıldı:** admin faktör sürüm listesi admin ekranının davranışını değiştirir (sürüm geçmişini gizler); karar
  gerektirir, ayrı iş önerisi.
- B-9 bilgi, B-11 kapsam dışı (dokunulmadı); B-1, B-6, B-10 bende değil.

### Değişen / yeni dosyalar (bu tur)
- `service/calculator/recalculation/EmissionInventoryTotal.java` (yeni), `EmissionRecalculationApplier.java`,
  `EmissionRecalculationTrail.java`; `repository/CompanyEmissionRepository.java` (`sumInventoryTotal`),
  `repository/CompanyEmissionGroupRepository.java` (eski sorgu kaldırıldı); `model/emission/EmissionRecalculationItem.java`
  (`oldGroupTotal`); `db/migration/common/V56__…sql` (`old_group_total`), `V57__…sql` (kg anahtarı).
- `init/indirect/UseOfProductEmissionFuelDataInitializer.java`, `dalga0/UseOfProductCrudeOilKgMigration.java` (yeni),
  `dalga0/CrudeOilFactorClosureMigration.java`, `dalga0/EmissionFactorDataPatch.java` (yorum),
  `data/…/useOfProductEmission/ipcc_2006_ham_petrol_kg.csv` (yeni).
- Testler: `EmissionRecalculationIntegrationTest` (+2 test, 2 güncelleme), `TpaoDalga0FactorDataIntegrationTest` (+1 test).
- Doküman: `docs/EMISSION_RECALCULATION_API.md` (toplam tanımı, Y), `docs/EMISSION_DATA_STEPS_API.md` (kapatılan kg birimi).

### Doğrulama (bu tur)
- `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests compile` / `test-compile` → hatasız.
- `mvn -o test -Dtest='TpaoDalga0FactorDataIntegrationTest,EmissionRecalculationIntegrationTest'` → 13/13 ve 12/12.
- Tam tur: `rm -rf target/test-classes && mvn -o test` → **2661 test, 0 hata, 0 başarısız**, BUILD SUCCESS (önceki 2658 + 3 yeni).

### Sözleşmeden sapma
Yok. API alanları değişmedi; `oldTotal/newTotal` artık sözleşmedeki "envanter ekranı tanımı"na birebir uyuyor (değerler
önemsiz kaynağı ya da sınır dışı tesisi olan şirketlerde öncekinden küçük çıkar). Yeni kolon (`old_group_total`) iç alan,
DTO'da yok.

## Migration yeniden numaralandırma (2026-11-23, Flyway sürüm çakışması)

**Sorun:** Bu dalın `V55`, `V56`, `V57` dosyaları `test` dalındaki PCAF migration'larıyla (`V55__pcaf_nace_finansal_rasyo` …
`V70__pcaf_eski_veri_gecisi`, develmaster'da henüz yok) aynı sürümü kullanıyordu. Yerel `sustable_prod`'a V55–V70 `test`'ten
uygulandığı için uygulama açılışta checksum hatasıyla düşüyordu (06-test-raporu'ndaki "farklı sağlama toplamı" bulgusunun
kaynağı budur; bizim taslak sürümümüz değil, PCAF dosyaları uygulanmış).

**Numara taraması** (`git ls-tree -r --name-only <dal>`, `db/migration/**/V<n>__`; tüm yerel ve `origin/*` dallar + açık worktree'ler):
| Dal | En yüksek |
|---|---|
| `test`, `origin/test`, `feature/pcaf-yeniden-yazim` | **V70** |
| `develmaster`, `origin/develmaster`, `prod`, `vakifbank`, diğer iş dalları/worktree'ler | V54 |
| `origin/vakifbank` | V53 |
| `tpao`, `main` ve diğer müşteri dalları | `V21_x` düzeni (≤ V54) |

**Yapılan:** Dosyalar yalnız yeniden adlandırıldı; içerikler bayt bayt aynı (md5 önce/sonra eşit).
- `V55__emisyon_faktor_yeni_tanim_bayragi.sql` → `V71__emisyon_faktor_yeni_tanim_bayragi.sql`
- `V56__yeniden_hesaplama_neden_ve_toplam.sql` → `V72__yeniden_hesaplama_neden_ve_toplam.sql`
- `V57__tpao_dalga0_faktor_verisi.sql` → `V73__tpao_dalga0_faktor_verisi.sql`

Referans güncellemeleri:
- `dalga0/FlareNaturalGasValueMigration.java` Javadoc: "V57'deki satırı" → "V73'teki satırı" (yalnız yorum).
- `docs/EMISSION_DATA_STEPS_API.md` §veri migration'ları: `V73__tpao_dalga0_faktor_verisi.sql`.
- Bu rapordaki "Şema (Flyway)" ve KK-149 karar kapısı satırları yeni adlara çekildi; önceki tur notlarındaki V56/V57
  atıfları tarihçe olarak bırakıldı (V56 = şimdi V72, V57 = şimdi V73).
- Testlerde sürüm numarasına atıf yok (testler migration anahtarlarıyla çalışıyor); değişiklik gerekmedi.

**Java veri migration'larının sırası:** Bağlantı sürüm numarasıyla değil `data_init_history` kayıt id sırasıyla kurulur.
V73 hâlâ flare/kaçak CSV kayıtlarından (`V21_54`, `V21_55`) ve PCAF'ın `V55`/`V61`/`V70` kayıtlarından sonra çalışır;
PCAF anahtarlarıyla ortak anahtar yok, PCAF migration'ları `emission_constant`/yeniden hesaplama tablolarına dokunmuyor
(çakışma yok). Bilinen küçük not: `V73` dosyasının 7. satırındaki yorum hâlâ "(V55)" diyor (bayrak artık `V71`'de);
"içerik değişmesin" talimatı gereği dokunulmadı — birleştirmeden önce düzeltilebilir (dosya henüz hiçbir ortama gitmedi).

**Sıra dışı uygulama:** `spring.flyway.out-of-order=true` (default/dev/test). Dal develmaster'a PCAF'tan önce girerse
V71–V73 uygulanmış bir veritabanına sonradan gelen V55–V70 sıra dışı olarak uygulanır; tersi durumda zaten sıralıdır.

**Doğrulama:**
- `mvn -o -q -DskipTests compile` → hatasız.
- İlk tam tur **geçersiz**: `target/classes` altında eski `V55–V57` kopyaları kaldığı için aynı içerik iki kez uygulandı
  (2638 test, 1773 hata). `mvn -o -q clean test-compile` sonrası `target/classes`'ta yalnız `V71–V73` kaldığı doğrulandı.
- Tam tur: `mvn -o test` → **2661 test, 0 başarısız, 0 hata**, BUILD SUCCESS; 509 test sınıfı çalıştı (beklenen ~499+).
- Yerel `sustable_prod` üzerinde açılış denenmedi (DB'ye erişim yetkim yok); QA/Direktör açılışı tekrar denemeli.

**`tasks/lessons.md` için ders önerisi** (dosya değiştirilmedi):
> Yeni Flyway sürüm numarası yalnız `develmaster`'a bakılarak değil, tüm canlı dallara (`test` dahil; develmaster'a henüz
> girmemiş geliştirmeler orada) ve `origin/*` dallarına bakılarak seçilir:
> `for b in $(git for-each-ref --format='%(refname:short)' refs/heads refs/remotes); do git ls-tree -r --name-only $b | grep -oE 'db/migration/.*/V[0-9]+__' | grep -oE '[0-9]+__' | tr -d _ | sort -n | tail -1; done | sort -n | tail -1`.
> Yeniden adlandırmadan sonra `target/classes`'ta eski kopya kalır; tam turdan önce `mvn -o -q clean test-compile`.

## QA turu 1 (2026-11-23; 06-test-raporu H-1, H-2, gözlem (a), V73 yorumu)

### H-1 — Doğrulama Excel'i F sütununda "Energy Industries - bbl" (KK-72, KK-117)
**Kök neden (veri):** F sütunu (`Iso14064VerificationExcelUtils`, `dto.setCategoryName`) faktörün (`emission_constant`)
adını yazar. Yükleyici bu adı CSV'nin Adım 1–3 adlarından kurar (`DataInitializerService.getEmissionConstantReferenceContentDescription`:
"Adım 1 - Adım 2 - Adım 3", "Default"/"Varsayılan" atlanır). `sabit_yanma_tpao.csv`'de sütunlar kaydığı için üretim bazlı
flare adları "Energy Industries - bbl" / "… - m3" yüklenmiş; `FlareTextMigration` adım adlarını düzeltmiş, faktör adını
düzeltmemişti. Hacim bazlı flare yeni CSV'den yüklendiği için doğru görünüyordu. Kod değil veri sorunu; Excel kodu değişmedi.

**Düzeltme:** Yeni veri migration'ı `dalga0/FactorLabelMigration` (anahtar `is202611231305_faktor_etiket`, kayıt
`V74__tpao_dalga0_faktor_etiket.sql`). Faktör adını güncel adım adlarından yükleyicinin kuralıyla yeniden kurar
(`EmissionFactorDataPatch.renameFactorsFromSteps`, yerine geçilmiş satırlar dahil). Sonuç:
"Enerji Sektörü - Flare — Ham petrol üretimi bazlı (Tier 1)" / "Energy Industries - Flare — Crude oil production basis (Tier 1)";
doğal gaz üretimi için de aynısı. Uygulanmış CSV'lere ve uygulanmış `FlareTextMigration`'a (checksum `v1`) dokunulmadı;
`DataMigrationRunner` checksum farkında açılışı durdurduğu için mevcut sınıfı değiştirmek yerine yeni anahtar açıldı.
**Kapsam genişlemesi (bildiriyorum):** Petrol sektörü kaçak (`TPAO_FE_*`) faktörleri de aynı durumdaydı (`OilGasFugitiveTextMigration`
yalnız adımları çevirdi; en Excel'de F sütunu Türkçe kalıyordu). Aynı migration bunları da adım adlarından kurar
(ör. "Onshore Production Activities - Produced Product - Crude Oil"). Yalnız metin; değer, birim, kimlik değişmez.

### H-2 — Referans hücresinde iç not (S-22)
Aynı migration üretim bazlı flare (ham petrol, doğal gaz) referanslarını nötr metne çevirir: kaynak (IPCC 2006, Cilt 2,
Bölüm 4, Tablo 4.2.5, satır adı), birim, bbl dönüşümü ve "Seçilen değer: tablo aralığının üst sınırı." İç not
("TPAO teyidine bağlıdır (S-22)" / "pending TPAO confirmation (S-22)") kaldırıldı; gerekçe uydurulmadı (S-22 açık; yanıt
gelince referans yeni bir metin migration'ıyla güncellenir). Kaçak referansındaki iç soru kodu da kaldırıldı:
"Referans bekleniyor — faktör kaynağı TPAO tarafından iletilecek." (S-42 kararıyla müşteriye görünen not korunur, yalnız "(S-30)" gitti).

### Gözlem (a) — 5.1 "Ürün Kullanım Aşaması" filtresi 400 ERR068: **bu daldan değil, develmaster'da da var**
- Frontend `platform/carbon/src/components/category/_categories.ts` 5.1 üst kategorisini `id: 99` ile gönderiyor
  (alt öğeler `parentId: 99`); backend `EmissionCategory.USE_OF_PRODUCT_EMISSION` kimliği **39**. 99 hiçbir enum değerinde yok.
- `POST /company-emission/ghg-source/group/filter` → `CompanyEmissionGroupDao` kategori id'lerini
  `EnumLookupUtils.getEnumById(EmissionCategory.class, id)` ile çözer → `ENUM_CONSTANT_NOT_FOUND` (ERR068).
- Dal farkı: `EmissionCategory.java`, `CompanyEmissionGroupDao.java`, `GetFilteredCorporateEmissionRequest.java`,
  `CompanyEmissionController.java` develmaster ile bayt bayt aynı (`git diff --quiet develmaster`); frontend dosyası hem ana
  kopyada hem bu işin FE worktree'sinde develmaster ile aynı; `id: 99` satırı 2024-05-17 (`78624031e`) tarihli.
  Bu dalın `kind`/kapatma bayrağı/step uçları bu akışa girmiyor.
- Test: geçici birim testiyle `getEnumById(EmissionCategory.class, 39)` → `USE_OF_PRODUCT_EMISSION`, `99` → istisna
  doğrulandı (geçici test silindi, depoda kalmadı).
- **Düzeltilmedi** (dal dışı). Öneri: ayrı hızlı iş — frontend `_categories.ts`'de 99 → 39 (ya da backend'de 99'u 39'a eşleyen
  geriye uyumlu çözüm); hangi tarafın düzelteceği PY kararı.

### V73 7. satır "(V55)" yorumu — **değiştirilmedi** (karar ve gerekçe)
- Flyway checksum'u yorum satırları dahil tüm dosyadan hesaplanır. V73 yerel `sustable_prod`'a uygulanmış; yorumu
  değiştirmek açılışta `validate` checksum hatası verir ve düzeltmek için o DB'de `flyway repair` (ya da
  `flyway_schema_history` güncellemesi) gerekir — bu bir DB yazımıdır, yetkim dışında ve QA ortamını kırar.
- Kazanç yalnız bir yorumun doğruluğu; risk QA ortamının açılmaması. Bu nedenle V73'e dokunulmadı; doğru atıf yeni
  `V74` dosyasının başına yazıldı ("V73'teki '(V55)' atfı V71'i kasteder"). Böylece depo içinde bilgi doğru, hiçbir
  ortamın checksum'u değişmez. (Birleştirmeden önce temiz bir tercih istenirse: yorum düzeltilir + yerelde bir kez
  `flyway repair`; kullanıcı kararı.)

### Değişen / eklenen dosyalar (bu tur)
- `src/main/java/io/sustable/api/init/migration/migrations/carbon/dalga0/FactorLabelMigration.java` (yeni)
- `src/main/java/io/sustable/api/init/migration/migrations/carbon/dalga0/EmissionFactorDataPatch.java` (`renameFactorsFromSteps`, `factorName`)
- `src/main/resources/db/migration/common/V74__tpao_dalga0_faktor_etiket.sql` (yeni; tüm dallarda en yüksek sürüm V70/V73 tarandı, V74 boş)
- `src/test/java/io/sustable/api/init/migration/TpaoDalga0FactorDataIntegrationTest.java` (2 yeni test: `factorNamesFollowStepNames` H-1, `referencesHaveNoInternalNotes` H-2)
- `docs/EMISSION_DATA_STEPS_API.md` (veri migration'ları satırına V74)

### Çalışan backend ve yeniden başlatma
Çalışan süreç (PID 265872) bu worktree'nin `target/classes`'ından çalışıyor; durdurulmadı. `mvn -o -q -DskipTests compile`
yeni sınıfları `target/classes`'a yazdı ama V74 ve `FactorLabelMigration` **yalnız yeniden başlatmada** uygulanır.
QA'nın H-1/H-2'yi yerel DB'de görmesi için backend yeniden başlatılmalı (açılışta Flyway V74'ü, ardından
`DataMigrationRunner` `is202611231305_faktor_etiket`'i uygular). Çalışan süreci bozmamak için `clean` tam tur, worktree'nin
`target`'ı silinmesin diye kaynak kopyası üzerinde koşuldu (aşağıda).

### Doğrulama
- `mvn -o -q -DskipTests compile` (worktree) → hatasız.
- `mvn -o test -Dtest=TpaoDalga0FactorDataIntegrationTest` → 15/15 geçti (önceki 13 + 2 yeni).
- **Tam tur, `clean` ile (kaynak kopyası):** Çalışan backend worktree'nin `target/classes`'ını kullandığı için `clean`
  worktree'de koşulmadı; kaynak `rsync` ile scratch dizinine kopyalanıp `mvn -o clean test` koşuldu → 2649 test,
  90 başarısız / 244 hata. Hepsi kimlik/JWT/paydaş-token testleri; kök neden `SecureUtil` statik başlatıcısının
  `WebSecurityConfiguration.secretKey` statik alanına (bir Spring bağlamının daha önce doldurmasına) bağımlı olması:
  surefire dosya sistemi sırası farklı dizinde değişince `JwtUtilsTest` bağlamsız önce koşuyor, `SecureUtil` sınıfı
  bir kez bozuluyor (`NoClassDefFoundError`) ve aynı JVM'deki sonraki token testleri düşüyor. `JwtUtilsTest` kopyada tek başına
  da düşüyor (4 test, 2 hata). Bu dosyalar develmaster ile aynı (`git diff --quiet develmaster -- …authentication …SecureUtil.java`);
  dalla ilgisiz, sıraya bağlı, önceden var olan bir test kırılganlığı. Ders önerisi (lessons.md değiştirilmedi):
  "`JwtUtilsTest` bağlamsız koşunca `SecureUtil` başlatılamıyor; tam tur başka dizinde/sırada koşulursa ~330 sahte hata görülür."
- **Tam tur, worktree'de:** `target/classes/db/migration` ile `src/main/resources/db/migration` dosya listesi eşit (eski
  V55–V57 kopyası yok) doğrulandıktan sonra `rm -rf target/test-classes target/surefire-reports && mvn -o test` →
  **2663 test, 0 başarısız, 0 hata, BUILD SUCCESS** (önceki 2661 + 2 yeni).

### Sözleşmeden sapma
Yok. API, DTO ve hata kodu değişmedi; yalnız veri metni ve bir yeni veri migration kaydı.
