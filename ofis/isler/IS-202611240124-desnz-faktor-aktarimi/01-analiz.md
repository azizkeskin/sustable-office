# 01 — Analiz: IS-202611240124 desnz-faktor-aktarimi

Yazan: İş Analisti · Sürüm: İş Birimi sonrası

## Onay kapısı 1 — kullanıcının karar vermesi gereken sorular
Her sorunun önerilen seçeneği **kalın** yazıldı. Ayrıntılar ve İş Birimi görüşü "Açık sorular" bölümünde.

1. **S-11 (yeni) — Gaz kırılımı kayıtta kalsın mı?** D-3 gereği her DESNZ sabiti CO2e toplamını taşıyacak. Ancak
   bugünkü hesap yolunda sabitte CO2e varsa kayda yalnız toplam yazılıyor; CO2, CH4 ve N2O kırılımı yazılmıyor.
   - a) **Gaz kırılımı kayıtta korunur: toplam CO2e'den, kırılım DESNZ gaz değerlerinden gelir, GWP uygulanmaz.
     Hesap yolunda değişiklik gerekir.**
   - b) Yalnız toplam kalır. Bugün CO2e taşımayan, yalnız gaz ayrımlı 2.057 sabitin step4'lerinde 2026'dan
     itibaren raporların gaz sütunları boş kalır.
   - c) `DEFRA` veritabanında gaz ayrımlı sabit bugünkü gibi CO2e'siz yazılır, diğer veritabanlarında CO2e ile
     yazılır. D-3'teki "toplam her zaman CO2e'den" kuralı yalnız sonuç olarak sağlanır.
2. **S-5 — Şirketlere bildirim:** a) **Bildirim ve "eski faktörle hesaplanmış kayıt" sayısı eklenir (D-8); ROOT'un
   toplu yeniden hesaplaması bu işte olmaz** · b) yalnız bildirim · c) ikisi de olmaz (D-8 reddedilir).
3. **S-8 — Mevcut veri hataları:** a) **×1000 / ÷1000 katı 6 sabit bu işte çözülür (D-2). Isı-buhar 2025, DESNZ
   2025'ten sapan 20 sabit ve UK elektriğinin 2025 boşluğu ayrı, yüksek öncelikli bir hata işinde düzeltilir. Geri
   kalanlar düşük öncelikli ayrı iştir** · b) hepsi bu işte · c) hepsi ayrı işte.
4. **S-6 — Çok ortamlı kurulum:** a) **Onaylı eşleme ürünle dağıtılır; parti ve onay her ortamda yerel kalır** ·
   b) her ortam kendi eşlemesini kurar.
5. **S-1 — Kontrol sıklığı:** a) **Yıl boyu haftalık, Haziran–Ağustos arası günlük** · b) yalnız elle kontrol.
6. **S-7 — Bekleyen partiye yeni sürüm gelirse:** a) **Eski parti "yerine yenisi geldi" olur ve onaylanamaz** ·
   b) ikisi de onaylanabilir kalır.
7. **İş Birimi görüşüyle netleşen sorular (toplu onay):** S-2 (Y seti Y-01-01'den geçerli), S-3 (DESNZ CO2e
   aynen kullanılır, AR6 ile yeniden toplama yapılmaz), S-4 (kategori → `Level 1` tablosu ROOT ayarı olur), S-9
   (birim katsayısı tanımlanır, eşleme reddedilmez), S-10 (tek ve global %20 eşik, toplu teyit).
   a) **İş Birimi görüşleri olduğu gibi kabul edilir** · b) tek tek ele alınır.

## Amaç
Sistemdeki DEFRA / WTT-DEFRA emisyon faktörleri bugün her yıl elle hazırlanan CSV'ler ve migration'larla
güncelleniyor. Bu yavaş ve hataya açık bir yöntem: 2026 seti 11.06.2026'da yayınlandı ama sistemde hâlâ yok,
2025 dönemindeki kayıtların atıf metinlerinde 2023 yazıyor ve WTT setlerinin bir kısmı 2024'te kalmış. Bu işle
DESNZ'nin (eski DEFRA/BEIS) yıllık yayınladığı "flat file" sistem tarafından bulunacak, indirilecek ve
mevcut faktörlerle karşılaştırılacak. ROOT yönetici farkı önizleyip onayladığında set yeni bir faktör dönemi
olarak yazılacak; denetim izi ve atıf da standart olacak. Kayıtlı emisyonlar kendiliğinden değişmeyecek; şirketler
isterse mevcut yeniden hesaplama akışını kullanacak. Tasarım ileride ikinci bir kaynağın (ETKB, EPA vb.)
eklenmesini engellememeli.

## Mevcut durum
Kod `sustable-backend` worktree'sinden (`is-202611240124`, yerel `develmaster` `0eeebf7a`) okundu. Sayılar
`V2__reference_data.sql` dökümünden çıkarıldı (canlı veritabanı V2 sonrası migration'larla bir miktar farklı
olabilir). Yollar `src/main/java/io/sustable/api/` altına göredir.

### Faktör hiyerarşisi ve DEFRA CSV'sinin karşılığı
- Zincir: `emission_database` → `emission_step1..4` → `emission_constant` (`start_period`, `end_period`,
  `country`, `is_equivalent`, `unit`) → `emission_gas_constant` (gaz başına `default_` ve `raw_default_emission_coefficient`)
  ve `emission_constant_reference` (atıf metni, TR/EN `localizations`).
- DEFRA CSV sütunları (ör. `businessTravel/defra_2025.csv`): `EMISSION_CATEGORY_IDENTIFIER; EMISSION_FACTOR_DATABASE_IDENTIFIER;
  SOURCE_*` (step1) `; ACTIVITY_*` (step2) `; ACTIVITY_TYPE_*` (step3) `; ACTIVITY_UNIT_*` (step4) `; ARG_0..2_*;
  IS_EQUIVALENT; CO2E; CO2; CH4; N2O; START_PERIOD; END_PERIOD; EMISSION_FACTOR_UNIT; EMISSION_CONSTANT_REFERENCE_TR/EN`
  (bazılarında `COUNTRY`, `CONVERSION_CONSTANT`).
- DESNZ seviyeleriyle bire bir karşılık **yok**. Gözlenen yaklaşık eşleşme: sistem kategorisi (GHG Protokolü
  kategorisi) ≈ DESNZ `Level 1` (ama çoka çok: DESNZ "Business travel- land" satırları sistemde iş seyahati,
  çalışan ulaşımı ve ziyaretçi kategorilerinin üçünde birden kullanılıyor), step1 ≈ `Level 2`, step2 ≈ `Level 3`,
  step3 ≈ `Column Text` (yakıt tipi, "Default" vb.), step4 ≈ `UOM`. DESNZ `ID` alanı sistemde hiçbir yerde
  saklanmıyor.
- Hiyerarşi şirkete özel değil, global. `emission_step1` kategori + identifier ile tekil; veritabanı
  (DEFRA/WTT_DEFRA) step1 düzeyinde bağlanıyor.

### Yıllık set bugün nasıl giriyor
- Eski yol: `init/**Initializer` sınıfları (`BusinessTravelInitializer.init2025()` vb.) →
  `init/EmissionAddService.addEmissionByYear(csv, DEFRA, kategori, "2025")` →
  `service/real/EmissionStep1Service.saveEmissionExist(..., endPeriod)`. Bu çağrılar artık hiçbir yerden
  tetiklenmiyor (`InitService.applicationStart()` çağrılmıyor, `init2025()` yorum satırında); 2025 verisi bir
  kez elle çalıştırılmış ve `V2__reference_data.sql` dökümüne girmiş.
- Güncel yol (`docs/architecture/migrations.md`): CSV + `CsvBackedDataMigration` + `data_init_history`
  kaydı ekleyen Flyway V-script'i (ör. `teias_dagitim_iletim_2025`, `wtt_defra_init2025_dagitim_iletim`,
  V21_2), ya da atıf/değer düzelten doğrudan SQL (V21_15, V40). Her yeni yıl bir geliştirici işi ve sürüm
  gerektiriyor.
- `saveEmissionExist` mantığı: step1..4 identifier'larını kategori içinde eşliyor. Eşleşmeyen düğümü yeni
  yaratıyor. Eşleşen step4'te Y-01-01'i kapsayan ülkesiz (ülke modunda aynı ülkeli) sabitlerin `end_period`
  alanını Y-01-01 yapıyor ve yeni sabiti ekliyor. Aynı yıl ikinci kez yüklenince (`*_yeni.csv`) eski sabit
  sıfır uzunluklu kalıyor (start = end); V2'de 333 adet DEFRA 2025–2025 ve 274 adet 2024–2024 sabiti bu
  durumda.

### Faktör seçimi ve hesaplama (`model/emission/EmissionStep4.getEmissionConstant`)
- Dönem kontrolü `start ≤ dönem < end` (bitiş hariç). Kontrol `PeriodUtil.isBetween` ile yapılıyor ve
  `end_period` boş olamıyor, boşsa hata veriyor. Bu yüzden "açık uçlu" sabitler uzak bir tarih taşıyor; V2'de
  bu tarih tutarsız: 2030, 2050 ya da 2100.
- Döneme uyan birden çok ülkesiz sabit varsa ilk bulunan kullanılıyor (sıra tanımsız), yani dönemler
  çakışmamalı. Hiç uyan yoksa en geç `start_period`'lu sabite düşülüyor ve bu geri dönüş ülkeyi yok sayıyor.
- Tesisin ülkesine uyan ve döneme düşen ülkeli sabit yoksa ülkesiz sabit (ya da yukarıdaki geri dönüş) kullanılıyor.
- `ICorporateEmissionCalculateService`: argümanlar arasında `CO2E` varsa toplam doğrudan CO2e faktöründen
  geliyor, gazlar yok sayılıyor. `CO2E` yoksa gazlar toplanıyor. Step1 veritabanı `DEFRA` ise GWP
  uygulanmıyor (DESNZ gaz değerleri zaten "kg CO2e of CH4/N2O"). `WTT_DEFRA` için bu istisna yok, ama WTT
  sabitlerinin %99'u yalnız CO2E taşıdığından etkisi yok. Ayrıntılı doğrulama aşağıda ("Kod tarafı doğrulamaları").
- GWP: sistem tek global AR6 seti kullanıyor (CH4 27,0; N2O 273). DESNZ ise çoğu kalemde **AR5** kullanıyor:
  2026 flat file'da Methane 28, Nitrous oxide 265, HFC-134a 1300. Material use, Bioenergy ve WTT- bioenergy
  AR4, Hotel stay karışık (İş Birimi, DESNZ Metodoloji Tablo 1). `emission.gwp_ch4/gwp_n2o` snapshot'ı yalnız gaz
  yolunda yazılıyor (`calculateTotalEmission` → `snapshotGwp`). Sabitte CO2E varsa snapshot boş kalıyor ve
  doğrulama Excel'i bu satırlarda o anki AR6 değerini gösteriyor. DEFRA gaz ayrımlı satırların snapshot'ında 27/273
  görünüyor, ama faktörün içindeki GWP AR5 ya da AR4.

### V2 dökümündeki DEFRA verisi (silinmemiş kayıtlar)
- DEFRA + WTT_DEFRA'da toplam 10.451 `emission_constant` ve 2.680 step4 var (talepteki "≈4000" yalnız bir yılın
  ya da bir veritabanının sayısı olmalı).
- Dönem dağılımı (başlangıç–bitiş yılı, adet). DEFRA: 2021–22 1138, 2022–23 1092, 2023–24 1092,
  2024–25 1161, **2025–2030 1281**, 2025–2025 333 (sıfır uzunluklu). WTT_DEFRA: **2024–2030 884**,
  2025–2100 192, 2023–2100 126, 2006–2023 306 ve diğerleri. 2025'te geçerli, sıfır uzunlukta olmayan
  DEFRA/WTT sabiti 1.478 adet (1.471 step4). WTT kategorilerinin çoğunda 2025 seti yüklenmemiş; 2025 için 2024
  WTT değerleri kullanılıyor. İstisnalar: WTT elektrik / iletim-dağıtım (`wtt_defra_2025.csv`,
  `wtt_defra_dagitim_iletim_2025.csv`, `wtt_tl_defra_2025.csv`) ve WTT biyokütle (`wtt_biokutle_2025.csv`) 2025
  setleri var.
- Biçim: 6.314 sabit yalnız CO2E; 2.068 sabit CO2+CH4+N2O+CO2E; 2.057 sabit yalnız CO2+CH4+N2O.
  Ülke kolonu DEFRA'da hiç kullanılmıyor; WTT_DEFRA'da 12 sabitte (WTT elektrik, ülke bazlı) var.
- Kategoriler: DOWNSTREAM/UPSTREAM taşımacılık, iş seyahati, çalışan ulaşımı, ziyaretçi, atık bertarafı
  (+taşıma), ürün ömrü sonu, satın alınan mal/sermaye malı, ısı-buhar ve bunların WTT karşılıkları. İletim ve
  dağıtım kaybı (T&D) sabitleri sistemde `WTT_ELECTRICITY_EMISSION` kategorisinde (`WTT_DEFRA`) duruyor.
- Atıf metni tutarsız: 2025 döneminde 74 sabitte "…2023, Hotel Stay", 160 sabitte "Defra 2023, WTT-fuels"
  yazıyor. UK elektriği `ETKB_2021` veritabanı altında `country=235` ile "Defra 2024, UK electricity"
  atfıyla duruyor; yani DESNZ kaynaklı sabitler DEFRA veritabanının dışında da var.
- **UK elektriği 2025 boşluğu (yeni bulgu):** Bu sabitin (V2 id 15353, step4 645, yalnız CO2E) dönemi
  2006-01-01 – 2025-01-01. Aynı step4'teki diğer ülke sabitlerinin çoğu da 2025-01-01'de bitiyor. Ülkesiz sabit ise
  2025-01-01 – 2100-01-01. Bu yüzden 2025 ve sonrası dönemlerde UK tesisinin elektriği ülkeli sabit bulamıyor ve
  ülkesiz sabitle hesaplanıyor (ülkesiz sabitin değeri bu analizde incelenmedi). 2026 partisi UK için yalnız
  2026-01-01'den itibaren sabit açar; 2025 boşluğu kalır (S-8).
- Veri kalitesi bulguları (bu işin kapsamı dışında, bilgi için):
  - Isı-buhar 2025 sabitinde CO2 alanına CO2e toplamı (0,17529) yazılmış; CH4 ve N2O da eklendiği için
    toplam ≈%1 fazla çıkıyor.
  - 6 WTT sabitinde dört gazın da değeri aynı.
  - 6 sabit DESNZ değerinin ×1000 / ÷1000 katı (bu iş içinde D-2 ile çözülür).

### Yönetim paneli ve yeniden hesaplama
- `controller/admin/EmissionFactorAdminController` (`/admin/emission-factor`, `ROLE_ADMIN_ROOT`) yalnız okuma
  yapıyor: `categories`, `databases`, `list`, `{id}`, `export-groups`, `export` (Excel). `sustable-admin`
  (main) `dashboard/emission-factors` ekranı liste, detay ve Excel indirme sunuyor; yazma yok.
- Faktör değişince otomatik yeniden hesaplama yok. `/emission-recalculation` (`docs/EMISSION_RECALCULATION_API.md`)
  **şirket yöneticisi** (`ADMIN_ROLES` + `hasAccessCompany`) tarafından şirket-yıl-kategori bazında,
  ileri bir saate planlanan Quartz işi. Satırları güncel faktör ve GWP ile yerinde güncelliyor; RUNNING iken o
  şirket-yıla karbon yazımını `ERR446` ile engelliyor. ROOT'un tüm şirketler için tetikleyebileceği bir yol
  yok.
- Belirsizlik varsayılanları kategori düzeyinde (`EmissionUncertaintyDefault`) tutuluyor, sabite bağlı değil. Yeni
  sabit eklenmesi belirsizlik değerini etkilemez.

### DESNZ flat file (indirilip incelendi: 2024 v1.1, 2025 v1, 2026 v1.2)
- Bulma: `https://www.gov.uk/api/content/government/publications/greenhouse-gas-reporting-conversion-factors-<yıl>`
  → `details.attachments[]`. Başlığı "flat file (for automatic processing only)" olan `.xlsx` (≈500 KB).
  2026 ekinin başlığı "…- updated July 2026" ve dosya adı `…-flat-format-revised.xlsx`. 2024'ün dosyası `v1_1`,
  2023'ünkü "updated 28 June 2023". **Yıl içi düzeltilmiş sürüm olağan bir durum.** Düzeltmede ek dosyanın
  URL'si değişiyor, yayın sayfası aynı kalıyor (`public_updated_at` güncelleniyor).
- Biçim: iki sayfa. "Front page" sayfasında Year, Version (2026: 1.2), Updated ve düzeltme notu var. Not şöyle
  özetlenebilir: veri olmayan bazı faktörler boş yerine 0 yazılmıştı (bazı hibrit/CNG/LPG araçların WTT
  değerleri ve bazı ülkelerin otel konaklaması); bu sürümde düzeltildi. "Factors by Category" sayfasında
  başlık 6. satırda; sütunlar
  `ID, Scope, Level 1, Level 2, Level 3, Level 4, Column Text, UOM, GHG/Unit, GHG Conversion Factor <yıl>`.
  Son sütunun adı yılı taşıyor.
- Satırlar: üç yılda da 8.740 satır. `ID` her yıl tekil. **ID kümesi 2024, 2025 ve 2026'da birebir aynı ve satır
  sırası da aynı.** Metin kararlı değil: 2025→2026'da aynı ID'li 1.962 satırın açıklaması değişmiş (Level 2'de
  1.920, Level 3'te 720, Column Text'te 42 satır). Örnekler: "HGV (all diesel)" → "HGV (non-refrigerated, all
  diesel)", atık "Incineration with Energy Recovery" → "Combustion". 2024→2025'te 42 satır değişmiş. Sonuç:
  kararlı anahtar ID, metin değil.
- ID biçimi gözlemi (DESNZ belgelemiyor): `<L1>_<L2>_<L3>_<UOM>_<gaz>`. Son ek 1 = kg CO2e toplam,
  2 = CO2, 3 = CH4, 4 = N2O. Son ek atılınca bir "faktör grubu" kalıyor (3.997 grup).
- `GHG/Unit` dağılımı: kg CO2e 3.425; CO2 1.639; CH4 1.581; N2O 1.581; ayrıca `kWh (Net CV)` 438 ve
  `kWh (net)` 76. Son ikisi emisyon faktörü değil, SECR kWh dönüşümü. Scope dağılımı: Scope 1 3.059,
  Scope 2 392, Scope 3 5.231, Outside of Scopes 58.
- Boş değer 1.705 (2026), sıfır 178. DESNZ'de boş hücre "veri yok" demek.
- 2025→2026 değer değişimi (8.740 satır): aynı 4.145; <%1 1.354; %1–5 766; %5–20 326; ≥%20 438; boş 1.711.
  UK elektrik (kg CO2e/kWh) 0,17700 → 0,13096 (−%26); T&D 0,01853 → 0,01299; WTT UK elektrik (üretim)
  0,04590 → 0,03682. Yakıt ve WTT-yakıt değerlerinin çoğu üç yıldır aynı.
- WTT satırları ayrı `Level 1` başlıkları altında: "WTT- fuels" 118, "WTT- bioenergy" 51, "WTT- UK electricity" 2,
  "WTT- heat and steam" 3, "WTT- pass vehs & travel- land" 228, "WTT- delivery vehs & freight" 338,
  "WTT- business travel- air/sea" 28/3. UK elektrik `Scope 2 / UK electricity` (4 satır: CO2e, CO2, CH4,
  N2O); T&D `Scope 3 / Transmission and distribution`.

### Eşleme olanağı (2025 sistem değerleri ↔ DESNZ 2025 flat file, değer + ad benzerliği tahmini)
- 1.478 adet 2025 DEFRA/WTT sabitinin sonuçları:
  - 719'u (%49) değerle tek bir DESNZ grubuna düşüyor.
  - 246'sı (%17) adayların arasından adı en çok benzeyen seçilince tekilleşiyor. Otomatik öneri toplamı
    ≈%65.
  - 491'i (%33) belirsiz. Neden: DESNZ aynı değeri birden çok `Level 1` altında tekrarlıyor (ör. "Supermini
    Diesel km" hem "Business travel- land", hem "Passenger vehicles", hem "Managed assets- vehicles" altında)
    ya da atık satırlarının değerleri aynı. Bunlar kategori → `Level 1` kural tablosuyla (ör. çalışan
    ulaşımı → "Business travel- land") büyük ölçüde çözülebilir.
  - 20'si (%1,4) hiç eşleşmiyor: 2025 dönemine taşınmış eski yıl değerleri (otel 2021, malzeme 2023),
    ısı-buhar gaz anomalisi ve ölçek farkı.
- Sistem DESNZ'nin 3.997 faktör grubundan yalnız ≈390'ını (≈%10) kullanıyor. Dağılım: Freighting goods 120,
  Waste disposal 95, Material use 69, Hotel stay 37, Passenger vehicles 27, air 14, WTT- fuels 9 ve diğerleri.
  Bu gruplarda 2025→2026: aynı 596; <%5 267; %5–20 27; ≥%20 13 (ör. International rail +%154, elektrikli
  van tonne.km +%26–35, Homeworking +%31). 195 satırın metni değişmiş.
- Sonuç: Eşleme bir kez kurulursa (step4 ↔ DESNZ ID grubu) sonraki yıllarda metinden bağımsız, ID ile
  otomatik çalışır. İlk kurulum yarı otomatik olur: değer tabanlı öneri + ROOT'un belirsizleri çözmesi.

### Kod tarafı doğrulamaları (İş Birimi'nin "doğrulanmalı" işaretledikleri)
1. **Gaz ayrımlı sabitte toplam CO2e'nin kaynağı (D-3).** `ICorporateEmissionCalculateService.getConstantSet`
   `is_equivalent=true` sabitte yalnız CO2E'yi, `false` sabitte CO2E dahil bütün gaz katsayılarını hesaba verir.
   `calculateEmission` argümanlarda CO2E görürse toplamı `çarpan × aktivite × CO2E` olarak yazar ve hemen döner. Bu
   yolda veritabanına bakılmaz, GWP hiç uygulanmaz, gaz alanları (`co2/ch4/n2oEmission`) ve GWP snapshot'ı boş
   kalır. CO2E yoksa gazlar çarpılır; veritabanı `DEFRA` değilse CH4 ve N2O GWP ile çarpılır, toplam gazların
   toplamıdır.
   **Sonuç:** Her DESNZ sabitinin CO2e taşıması (IK-53) bugünkü hesap yolunda her veritabanında çift GWP'yi önler.
   Ama bu durumda kayda gaz kırılımı yazılmaz. Bugün CO2e'siz 2.057 sabitin step4'lerinde kırılım kaybolur (S-11).
   Doğrulama Excel'i aynı mantığı izliyor: CO2e varsa CO2 sütunu CO2e katsayısıyla hesaplanır, CH4/N2O formülü `=0`
   olur. S-11 (a) seçilirse Excel formüllerinin de buna uyması gerekir.
2. **`BIOMASS_EMISSION` biyojenik CO2'yi ayrı tutuyor mu (D-6).** Evet: `BiomassEmissionCalculateService` CO2'yi
   `co2Emission` alanına yazıyor, toplamı yalnız CH4 + N2O alıyor. `CompanyEmissionDao`, `CompanyEmissionGroupDao`,
   `Iso14064ReportUtils` ve `Iso14064VerificationExcelUtils` biyokütle CO2'sini toplamlardan dışlayıp Kategori 1
   altında ayrı satırda gösteriyor. Ancak bu step4'ler `IPCC_2006` veritabanında, kg/TJ katsayısı ve NKD
   dönüşümüyle çalışıyor; GWP uygulanıyor. Sabitte CO2E olursa toplam sıfıra düşüyor (CO2E yolunda gaz alanları boş
   kalıyor, servis toplamı CH4 + N2O'dan yeniden kuruyor). DESNZ `Outside of Scopes` satırları ise tek bir biyojenik
   CO2 değeri veriyor (birim başına, ton/kWh). **Sonuç:** Bu işte `Outside of Scopes` satırları hiçbir step4'e
   eşlenmez. `BIOMASS_EMISSION` step4'leri de DESNZ ile eşlenmez (IK-20, IK-60).
3. **ISO doğrulama Excel'inin atfı ve baz yıl sayfası (D-4, D-9).**
   - Satır atfı: `getEmissionExcelDtos` her satırın kaynak sütununa sabitin atıf metnini
     (`greenhouseGasEmissionConstantReference`) yazıyor. IK-38'deki yeni kalıp (GWP temeli dahil) Excel'e
     kendiliğinden yansır; Excel'de ayrı bir değişiklik gerekmez. GWP sütunları ise snapshot'ı, yoksa o anki AR6
     değerini gösteriyor. DESNZ satırlarında bu yanlış GWP beyanı Ö-3 (ayrı iş) konusudur.
   - Baz yıl sayfası: `createSheetBaseYearCalculationAndResults` → `CompanyEmissionExcelOrchestrator.calculateNewEmissions`
     baz yılın aktivite verisini dönemdeki yılı **raporlama yılıyla** değiştirerek yeniden hesaplıyor (kaydetmeden).
     Yani "baz yılın güncel faktörlerle yeniden hesabı" sayfası **raporlama yılının sabitini** seçiyor; baz yılın
     sabitini ya da mutlak en güncel sabiti seçmiyor. WTT kategorileri ana kaydın WTT grubu üzerinden geliyor.
     **Sonuç:** Kodda değişiklik gerekmez. Ama 2026 partisi uygulandıktan sonra 2026 raporunun bu sayfası, eşlenmiş
     step4'lerde DESNZ 2026 sabitini (yeni yöntem dahil) kullanır; baz yılın kayıtlı rakamları değişmez (KK-65).
4. **WTT biyoenerji kullanımı (İş Birimi hesaplama notu).** Kullanılıyor: `WTT_BIOMASS_EMISSION` kategorisi
   (`WTT_DEFRA`, `wtt_biokutle_2025.csv`, "Other Primary Solid Biomass", 177 kg CO2e/ton, 2025–2050, atıf "Defra
   2025"). Bu step4'ler 2025'te değişen `WTT- bioenergy` grubunun eşleme adaylarıdır.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| ROOT (`ROLE_ADMIN_ROOT`, `sustable-admin`) | Yeni set kontrolünü tetikler, dosya yükler, partileri ve önizlemeyi görür, eşlemeyi (birim katsayısı dahil) yönetir, satır teyitlerini verir, partiyi onaylar ya da reddeder, geçmişi görür | Bu işin içe aktarma uçlarının ve ekranlarının tamamı yalnız ROOT'a açıktır. Şirket kapsamı yoktur: faktörler globaldir |
| Organizasyon / şirket yöneticisi (`ADMIN_ROLES`) | Parti uygulanınca bildirim alır (D-8). Kendi şirketinde "eski faktörle hesaplanmış kayıt" sayısını görür ve isteğe bağlı `/emission-recalculation` talebi açar | İçe aktarma uçlarına erişemez (403). Sayıyı yalnız erişebildiği şirket için görür (`hasAccessCompany`) |
| Kullanıcı, veri girişçisi, denetçi | Değişmez: onaydan sonra yeni girilen ya da yeniden kaydedilen emisyonlarda yeni dönem faktörünü görür | İçe aktarma uçlarına erişemez (403). Bildirim almaz |
| Sistem (zamanlanmış iş) | Yeni set ya da sürüm olup olmadığına bakar, dosyayı indirir, aday parti oluşturur | Faktör tablosuna yazmaz (IK-4) |

## İş kuralları
Kaynak ve tespit
- **IK-1:** Tek kaynak DESNZ'nin yıllık yayın sayfasındaki "flat file" ekidir; full set ve condensed set
  kullanılmaz.
- **IK-2:** Yıllık yayın sayfası ve eki GOV.UK Content API'den bulunur. Ekler arasından başlığında "flat file"
  geçen `.xlsx` seçilir.
- **IK-3:** Yeni yıl ve yeni sürüm kontrolü zamanlanmış bir işle düzenli aralıklarla yapılır (sıklık açık soru
  S-1). ROOT kontrolü ayrıca "şimdi kontrol et" ile elle de başlatabilir.
- **IK-4:** Kontrol ve indirme yalnız aday bir "içe aktarma partisi" oluşturur. Faktör tablosuna onaysız hiçbir
  şey yazılmaz.
- **IK-5:** Partiyi DESNZ yılı ve dosyanın içerik özeti tanımlar. Daha önce partisi oluşturulmuş aynı dosya
  ikinci kez indirilir ya da yüklenirse yeni parti oluşmaz (idempotent).
- **IK-6:** Aynı yılın içeriği değişmiş yeni bir dosyası (ör. 2026 v1.2) "düzeltme partisi" olarak ayrı bir
  parti olur.
- **IK-7:** Kaynağa ulaşılamazsa ya da dosya beklenen yapıda değilse (sayfa adı, başlık sütunları, yıl
  sütunu, tekil ID) parti "hatalı" durumuna geçer, mevcut faktörlere dokunulmaz ve hata nedeni ROOT'a
  gösterilir.
- **IK-8:** ROOT flat file'ı elle de yükleyebilir. Elle yüklenen dosya, indirilenle aynı doğrulama, önizleme ve
  onay akışından geçer (internet erişimi olmayan kurulumlar için).
- **IK-9:** Partiyle birlikte orijinal dosya, kaynak adresi (ya da "elle yüklendi" bilgisi ve yükleyen),
  DESNZ yılı, Front page'deki sürüm ve güncelleme notu, indirme zamanı ve içerik özeti saklanır. (Bağlantılar
  için ayrıca IK-68.)
- **IK-10:** Yeni parti oluştuğunda ROOT kullanıcılarına uygulama içi bildirim gider.

Eşleme
- **IK-11:** DESNZ satırı ile sistem arasındaki eşleme anahtarı DESNZ `ID`'sidir. `Level 1–4`, `Column Text`
  ve `UOM` metinleri eşleme için kullanılmaz; yalnız gösterilir ve metin değişikliği uyarısı üretir.
- **IK-12:** Eşlemenin hedefi bir faktör ucudur: step4, eşleme ülkeye özgüyse onunla birlikte ülke. Bir step4
  tek bir DESNZ faktör grubuna bağlanır (ID'nin gaz son eki hariç kısmı). Hangi grubun hangi hedefe
  bağlanabileceği IK-45–IK-48, IK-59 ve IK-60 ile sınırlıdır. (D-1, D-5)
- **IK-13:** Bir DESNZ faktör grubu birden çok step4'e bağlanabilir. Örnek: aynı araç satırı iş seyahati,
  çalışan ulaşımı ve ziyaretçi kategorilerinde kullanılıyor.
- **IK-14:** Eşleme kalıcıdır ve sonraki yıllarda aynen kullanılır. Eşlemeyi yalnız ROOT ekler, değiştirir ya
  da kaldırır; her değişikliğin kim tarafından ve ne zaman yapıldığı saklanır.
- **IK-15:** İlk eşleme önerisi, sistemdeki 2025 dönemi DESNZ kaynaklı sabitlerin değerleri DESNZ 2025 flat
  file ile karşılaştırılarak üretilir. Tek adaylı öneriler "önerildi" durumunda gelir ve ROOT onaylamadan
  kullanılmaz. ROOT önerileri toplu onaylayabilir. Birden çok aday arasında seçim, kategori → `Level 1` öncelik
  tablosuyla yapılır (S-4; Kapsam 3 step4'leri önce DESNZ'nin Kapsam 3 başlığına bağlanır). (D-5)
- **IK-16:** Birden çok adayı olan ya da hiç adayı olmayan step4'ler "eşlenmedi" listesinde görünür. ROOT
  bunları elle eşler ya da "DESNZ ile güncellenmez" olarak işaretler.
- **IK-17:** Eşlenmemiş ya da "DESNZ ile güncellenmez" işaretli step4'ler içe aktarmadan etkilenmez; mevcut
  sabitleri ve dönemleri değişmez.
- **IK-18:** Sistemde eşlemesi olmayan DESNZ satırları içe aktarılmaz. İçe aktarma yeni kategori ya da yeni
  step1..4 düğümü yaratmaz; yeni kalem açmak ayrı bir iştir.
- **IK-19:** Eşleme, emisyon veritabanının adına bakmaz. DESNZ kaynaklı sabit taşıyan başka veritabanlarındaki
  step4'ler de eşlenebilir (ör. `ETKB_2021` altındaki İngiltere elektriği, WTT elektrik). Bu serbestlik ülke
  kısıtıyla (IK-45, IK-46) sınırlıdır; GWP kuralı veritabanından bağımsızdır (IK-54). (D-1, D-3)
- **IK-20:** Şu satırlar emisyon faktörü olarak alınmaz ve kapsam dışıdır: `GHG/Unit` değeri `kWh (Net CV)` ya da
  `kWh (net)` olan satırlar (SECR kWh dönüşümleri) ve `Scope` değeri `Outside of Scopes` olan satırlar (biyojenik
  CO2). Bu satırlar eşleme önerisinde, eşleme ekranında ve önizlemede görünmez. (D-6)

Değer ve biçim
- **IK-21:** Yeni sabit, eşlendiği step4'ün o anki geçerli sabitiyle aynı biçimde yazılır. Mevcut sabit
  yalnız CO2e ise yeni sabit de yalnız `kg CO2e` değerini taşır. Mevcut sabit gaz ayrımlıysa yeni sabit CO2,
  CH4, N2O ve CO2e toplamının hepsini taşır; mevcut sabit CO2e'siz olsa bile (IK-53). Kayıtta gaz kırılımının
  kalıp kalmayacağı S-11'e bağlıdır. (D-3)
- **IK-22:** (iptal — D-2 gereği; yerine IK-49, IK-50) ~~DESNZ değeri hiçbir dönüşüm uygulanmadan yazılır.
  Birim farkı step4'ün mevcut çarpanıyla karşılanır.~~ Eşleme sırasında DESNZ `UOM` alanı ile step4 biriminin
  uyumu ROOT'a gösterilir (bu kısım geçerli).
- **IK-23:** DESNZ'de boş hücre "veri yok" demektir. Değeri boş gelen eşlenmiş grup için yeni sabit yazılmaz,
  step4'ün önceki sabiti kapatılmaz ve satır önizlemede "DESNZ'de veri yok" uyarısıyla görünür.
- **IK-24:** (iptal — D-7 gereği; yerine IK-61, IK-62, IK-63) ~~`0` değeri gerçek bir değer olarak alınır ama
  önizlemede uyarıyla gösterilir.~~
- **IK-25:** DESNZ CO2e değerlerinin içindeki GWP yeniden hesaplanmaz. GWP temeli her kalem için ayrı kaydedilir
  (IK-55, IK-56); "AR5" sabit bir ifade olarak yazılmaz. AR6 ile yeniden toplama yapılmaması İş Birimi görüşüdür;
  kesin karar S-3. (D-4)
- **IK-26:** Önceki yıl değerine göre mutlak değişimi eşiği aşan satırlar önizlemede işaretlenir. Önerilen
  eşik %20'dir ve sistem ayarı olarak değiştirilebilir. Eşiği aşan satır varsa onay için ROOT'tan tek bir toplu
  teyit ("N satır eşiği aşıyor, inceledim") istenir; satır satır teyit istenmez. (Ö-6)
- **IK-27:** Önceki partiye göre DESNZ metni değişmiş eşlenmiş satırlar önizlemede "metin değişti" olarak
  işaretlenir. Bu işaret, partinin "önemli değişiklikler" özetiyle (IK-66) aynı ekranda gösterilir. (D-9)

Dönem
- **IK-28:** DESNZ Y yılı seti, eşlenmiş step4'lere Y-01-01'den itibaren geçerli yeni sabit olarak eklenir
  (S-2).
- **IK-29:** Yeni sabit, bir sonraki set gelene kadar açık uçlu geçerlidir. Sistemin tek bir "açık uçlu" bitiş
  tarihi kuralı olur; 2030/2050/2100 karışıklığı yeni kayıtlarda sürmez.
- **IK-30:** Aynı step4'te (ve varsa aynı ülkede) Y-01-01'i kapsayan önceki sabitin bitişi Y-01-01 yapılır.
  Bir step4'ün aynı ülke için dönemleri hiçbir anda çakışmaz.
- **IK-31:** Yalnız sistemdeki en son uygulanmış DESNZ yılına eşit ya da daha büyük bir yıl uygulanabilir.
  Daha eski bir yıl partisi onaylanamaz. Geçmiş yıl sabitlerinin düzeltilmesi bu işin kapsamı dışındadır (IK-67). (D-9)
- **IK-32:** Düzeltme partisi (aynı yılın yeni sürümü) yeni dönem açmaz. Yalnız değeri değişen eşlenmiş
  step4'lerde o yılın sabitini yeni değerle değiştirir. Kayıtlı emisyonların bağlı olduğu eski sabit silinmez
  ve yerinde değiştirilmez; hangi emisyonun hangi değerle hesaplandığı izlenebilir kalır. Etkilenen şirketler
  IK-64'e göre bilgilendirilir. (D-8)

Onay ve uygulama
- **IK-33:** Partinin önizlemesinde şunlar görünür: eşlenmiş satır sayısı; yeni / değişen / aynı / boş / sıfır
  dağılımı; eşiği aşanlar; "olası birim hatası" satırları; "0 — veri yok kuşkusu" satırları; kapsam uyuşmazlığı
  uyarıları; GWP temeli tanımsız satırlar; metni değişenler; eşlemede olup dosyada bulunmayan ID'ler; eşlenmemiş
  step4 sayısı; partinin "önemli değişiklikler" özeti. Her satırda kategori, step1..4 adı, DESNZ ID, `Scope` ve
  metni, ham DESNZ değeri, birim katsayısı, eski değer, yeni değer, değişim yüzdesi ve GWP temeli yer alır.
  (D-2, D-4, D-5, D-7, D-9)
- **IK-34:** Partiyi yalnız ROOT onaylar ya da reddeder. Reddederken gerekçe zorunludur ve reddedilen parti
  hiçbir veriyi değiştirmez.
- **IK-35:** Onaylanan parti tümü-ya-hiç uygulanır: ya bütün eşlenmiş step4'ler güncellenir ya hiçbiri
  güncellenmez.
- **IK-36:** Uygulanmış ya da reddedilmiş bir parti yeniden uygulanamaz.
- **IK-37:** Herhangi bir şirkette `RUNNING` durumda emisyon yeniden hesaplama işi varken parti onaylanamaz.
  Böylece bir iş yarısı eski, yarısı yeni faktörle hesap yapmaz.
- **IK-38:** Yeni sabitin atıf metni TR ve EN için aynı tek kalıptadır: "UK Government GHG Conversion Factors for
  Company Reporting <yıl> (DESNZ), sürüm <sürüm>, <Level 1>, ID <grup ID>, GWP: IPCC <GWP temeli> (DESNZ yöntemi)".
  `<GWP temeli>` IK-55'teki alandan üretilir (AR4 / AR5 / AR6 / karışık). Her yeni sabit DESNZ grup ID'sini, hangi
  partiden geldiğini ve onaylayan ROOT kullanıcısını taşır. (D-4)
- **IK-39:** Uygulama kayıtlı emisyonları yeniden hesaplamaz. Kayıtlı emisyonlar mevcut değerleri ve bağlı
  oldukları sabitle kalır.
- **IK-40:** Uygulamadan sonra yeni dönem faktörü yalnız yeni hesaplamalarda kullanılır: kaydetme, onay,
  içe aktarma ve şirket yöneticisinin açtığı `/emission-recalculation`. Şirketlerin bilgilendirilmesi IK-64 ve
  IK-65'tedir. (D-8)
- **IK-41:** Parti geçmişi (durum, oluşturma, onay ya da ret kullanıcısı ve zamanı, sayaçlar) ve partinin
  orijinal dosyası ROOT tarafından görülebilir ve indirilebilir.

Yetki ve genişletilebilirlik
- **IK-42:** İçe aktarma, eşleme, önizleme, onay ve ret uçlarının ve ekranlarının tamamı yalnız
  `ROLE_ADMIN_ROOT`'a açıktır.
- **IK-43:** Parti, eşleme ve uygulama kayıtları hangi kaynaktan geldiklerini (DESNZ) taşır. İkinci bir kaynak
  eklemek DESNZ eşlemesini ve geçmişini değiştirmez.
- **IK-44:** İçe aktarma şirket veri kilidinden (`@CheckDataLock`) etkilenmez, çünkü emisyon kaydı yazmaz;
  faktör tablosu globaldir.

Ülke ve coğrafi geçerlilik (D-1)
- **IK-45:** `Level 1` değeri `UK electricity`, `Transmission and distribution`, `WTT- UK electricity`,
  `UK electricity for EVs`, `UK electricity T&D for EVs` ya da `Managed assets- electricity` olan DESNZ grupları
  yalnız ülkesi Birleşik Krallık olan bir step4 + ülke hedefine eşlenebilir. (D-1)
- **IK-46:** IK-45'teki bir grubun ülkesiz bir step4'e ya da Birleşik Krallık dışı ülkeli bir hedefe eşlenme
  isteği reddedilir. (D-1)
- **IK-47:** `WTT_DEFRA` altındaki ülke bazlı WTT elektrik sabitlerinden Birleşik Krallık dışındakiler "DESNZ ile
  güncellenmez" olarak işaretlenir. DESNZ yurt dışı elektrik ve WTT faktörü yayımlamıyor (Metodoloji 10.1–10.8). (D-1)
- **IK-48:** `Heat and steam` ve `WTT- heat and steam` grupları ülkesiz bir step4'e eşlenebilir. Bu eşleme, eşleme
  ekranında ve önizlemede "UK ortalaması, konum bazlı Kapsam 2 için vekil değer" uyarısı taşır. (D-1)

Birim ölçeği (D-2)
- **IK-49:** Her eşleme bir birim katsayısı taşır; varsayılan 1'dir. Sabite yazılan değer DESNZ değeri × birim
  katsayısıdır. (D-2)
- **IK-50:** DESNZ `UOM` ile step4 birimi sistemce eşdeğer tanınmıyorsa (ör. `tonnes` ↔ `kg`, `tonne.km` ↔
  `kg.km`), ROOT birim katsayısını ve gerekçesini açıkça girmeden eşleme onaylanamaz. Ham DESNZ değeri ve katsayı
  yeni sabitin denetim izinde görünür. (D-2)
- **IK-51:** Yeni değerin (katsayı uygulanmış) mevcut sabite oranı 10'un bir kuvvetine ±%10 yakınsa (ör.
  0,0009–0,0011, 9–11, 900–1100) satır "olası birim hatası" olarak işaretlenir. Bu satırların her biri için ROOT
  teyidi verilmeden parti onaylanamaz. (D-2)
- **IK-52:** DESNZ değerinin ×1000 / ÷1000 katı olarak saklanmış bilinen 6 sabitin step4'leri ilk eşleme
  önerisinde "olası birim hatası" ile gelir. Birim katsayısı ROOT tarafından teyit edilmeden bu eşlemeler "onaylı"
  olamaz. (D-2)

GWP ve gazlar (D-3, D-4)
- **IK-53:** DESNZ'den yazılan her sabit `kg CO2e` toplamını taşır ve hesapta toplam her zaman bu değerden gelir. (D-3)
- **IK-54:** DESNZ'den yazılan sabitin gaz alanları CO2e cinsindendir. Sabit hangi veritabanında olursa olsun bu
  değerler GWP ile çarpılmaz. (D-3)
- **IK-55:** Her yeni sabit GWP temelini (AR4 / AR5 / AR6 / karışık) atıf metninden ayrı, yapılandırılmış bir bilgi
  olarak taşır. (D-4)
- **IK-56:** GWP temeli bir `Level 1` → GWP temeli tablosundan gelir. Tablo DESNZ Metodoloji Tablo 1'den kurulur
  ve ROOT tarafından yönetilir. Eşlenmiş bir satırın `Level 1`'inin tabloda karşılığı yoksa parti onaylanamaz. (D-4)

Kapsam tutarlılığı (D-5, D-6)
- **IK-57:** Eşleme ve önizleme satırlarında DESNZ `Scope` değeri görünür. (D-5)
- **IK-58:** Step4'ün sistemdeki kapsamı (Kapsam 1 / 2 / 3) DESNZ `Scope` ile farklıysa eşleme ekranında ve
  önizlemede uyarı çıkar. Uyarı eşlemeyi ve onayı engellemez. (D-5)
- **IK-59:** `Level 1`'i `WTT-` ile başlayan gruplar ve iletim-dağıtım grupları (`Transmission and distribution`,
  `UK electricity T&D for EVs`) yalnız WTT kategorilerindeki step4'lere eşlenebilir. Diğer gruplar WTT
  kategorilerindeki step4'lere eşlenemez. Aykırı eşleme isteği reddedilir. Sistem T&D'yi WTT elektrik kategorisinde
  tutuyor (Kapsam 3 Kat. 3). (D-5)
- **IK-60:** `BIOMASS_EMISSION` kategorisindeki step4'ler hiçbir DESNZ grubuna eşlenemez (IPCC 2006 kaynaklı, farklı
  birim ve hesap yolu; bkz. "Kod tarafı doğrulamaları" 2). (D-6)

Sıfır değer (D-7)
- **IK-61:** Önceki sabiti sıfırdan farklı olan eşlenmiş bir grupta yeni değer `0` gelirse satır varsayılan olarak
  "veri yok" gibi ele alınır: yeni sabit yazılmaz, önceki sabit kapatılmaz. Satır önizlemede "0 — veri yok
  kuşkusu" uyarısıyla görünür. (D-7)
- **IK-62:** ROOT IK-61'deki bir satırı gerekçe yazarak teyit ederse `0` sabit olarak yazılır. Gerekçe satırın
  denetim izinde saklanır. (D-7)
- **IK-63:** Önceki sabiti de `0` olan grupta `0` gelirse sabit `0` olarak yazılır ve satır önizlemede uyarı
  taşır. (D-7)

Şirketlerin bilgilendirilmesi (D-8)
- **IK-64:** Yıllık ya da düzeltme partisi uygulandığında, güncellenen step4'lerden birini o DESNZ yılının
  döneminde kullanan kaydı olan şirketlerin yöneticilerine (`ADMIN_ROLES`) uygulama içi bildirim gider. Bildirim
  DESNZ yılını, sürümünü ve etkilenen kategorileri içerir. (D-8)
- **IK-65:** Şirket tarafında şirket-yıl bazında "eski faktörle hesaplanmış kayıt" sayısı görülür (yeniden
  hesaplama ekranında). Bu sayı, güncellenen bir step4'te artık o dönem için geçerli olmayan sabite bağlı kayıtları
  sayar. Kayıtlar kendiliğinden değişmez; yeniden hesaplama kararı şirketindir. (D-8)

Yöntem değişikliği ve baz yıl (D-9)
- **IK-66:** Yıllık parti, DESNZ'nin o yılki "önemli değişiklikler" özetini (ROOT'un girdiği kısa metin) ve
  metodoloji raporunun bağlantısını taşır. Özet önizlemede gösterilir ve onaylanan partiyle saklanır. Yıllık parti
  bu özet girilmeden onaylanamaz. (D-9)
- **IK-67:** İçe aktarma, uygulanan yıldan önceki yılların sabitlerinin değerini değiştirmez (yalnız IK-30'daki
  bitiş kapatması yapılır). Geçmiş yıl sabitlerinin yöntem değişikliğine göre düzeltilmesi ve baz yılın yeniden
  hesaplanması bu işin kapsamı dışındadır. (D-9)

Saklama ve kaynak bağlantıları (Ö-7, Ö-8)
- **IK-68:** Partiyle birlikte, aynı yayın sayfasındaki metodoloji raporunun ve full set'in adresleri de saklanır.
  (Ö-7)
- **IK-69:** Parti, orijinal dosyası, eşleme geçmişi ve onay, ret ve teyit kayıtları silinmez (soft-delete dahil);
  süresiz saklanır. (Ö-8)

## Kabul kriterleri
Her KK test edilebilir olmalı: "<koşul> olduğunda <beklenen sonuç>".

Tespit ve indirme
- **KK-1:** GOV.UK'te 2026 yayını varken ve sistemde 2026 partisi yokken kontrol çalıştığında flat file
  indirilir ve "önizlemede" durumunda bir 2026 partisi oluşur; `emission_constant` tablosunda satır sayısı
  değişmez. (IK-1, IK-2, IK-4)
- **KK-2:** ROOT "şimdi kontrol et"e bastığında KK-1'deki sonuç zamanlanmış işi beklemeden oluşur. (IK-3)
- **KK-3:** Aynı dosyayla kontrol ikinci kez çalıştığında ya da aynı dosya elle yüklendiğinde yeni parti
  oluşmaz ve ROOT'a "bu dosya zaten mevcut" bilgisi döner. (IK-5)
- **KK-4:** 2026 için içeriği farklı yeni bir flat file (ör. v1.2) bulunduğunda "düzeltme" türünde ayrı bir
  2026 partisi oluşur. (IK-6)
- **KK-5:** Kaynak zaman aşımına uğradığında ya da HTTP hatası döndüğünde parti "hatalı" olur ve hata nedeni
  görünür; faktör tablosu değişmez. (IK-7)
- **KK-6:** "Factors by Category" sayfası olmayan, başlık sütunları farklı olan ya da tekrarlanan ID içeren bir
  dosya yüklendiğinde yükleme hangi kuralın bozulduğunu söyleyen bir hata ile reddedilir; faktör tablosu
  değişmez. (IK-7, IK-8)
- **KK-7:** ROOT 2026 flat file'ını elle yüklediğinde KK-1'deki gibi bir parti oluşur ve partide "elle
  yüklendi" bilgisi ile yükleyen kullanıcı görünür. (IK-8, IK-9)
- **KK-8:** Bir partinin detayı açıldığında DESNZ yılı, sürümü, güncelleme notu, kaynak adresi, metodoloji raporu
  ve full set adresleri, indirme zamanı ve içerik özeti görünür ve orijinal dosya indirilebilir. (IK-9, IK-41,
  IK-68)
- **KK-9:** Yeni bir parti oluştuğunda her ROOT kullanıcısına bir uygulama içi bildirim düşer. (IK-10)

Eşleme
- **KK-10:** 2026 flat file'ında bir eşlenmiş grubun `Level 2` metni değiştiğinde (ör. "HGV (all diesel)" →
  "HGV (non-refrigerated, all diesel)") satır ID ile eşleşir, değeri önizlemeye gelir ve "metin değişti"
  işareti taşır. (IK-11, IK-27)
- **KK-11:** Bir DESNZ grubu üç farklı kategorideki üç step4'e eşlendiğinde parti onaylanınca üçü de aynı yeni
  değeri alır. (IK-12, IK-13)
- **KK-12:** ROOT bir step4'ün eşlemesini değiştirdiğinde değişiklik, eski değer, yeni değer, kullanıcı ve
  zamanla geçmişte görünür. Sonraki partiler yeni eşlemeyi kullanır. (IK-14)
- **KK-13:** İlk eşleme önerisi üretildiğinde 2025 dönemindeki DESNZ kaynaklı sabitler "önerildi", "eşlenmedi
  (çok aday)" ve "eşlenmedi (aday yok)" olarak listelenir. Çok adaylı bir çalışan ulaşımı step4'ünde öneri
  `Business travel- land` grubunu seçer (S-4 tablosu). Hiçbir öneri ROOT onayı olmadan bir partide kullanılmaz.
  (IK-15, IK-16)
- **KK-14:** ROOT "önerildi" durumundaki kayıtları toplu onayladığında hepsi "onaylı eşleme" olur; "olası birim
  hatası" taşıyanlar hariç (KK-47). (IK-15, IK-52)
- **KK-15:** "DESNZ ile güncellenmez" işaretli ya da eşlenmemiş bir step4 varken parti uygulandığında o step4'ün
  sabitleri ve dönemleri değişmez. (IK-16, IK-17)
- **KK-16:** Uygulamadan sonra step1..4 düğümü sayısı değişmez ve hiçbir eşlenmemiş DESNZ satırı sisteme
  girmez. (IK-18)
- **KK-17:** İngiltere elektriği (`ETKB_2021`, ülke=İngiltere) DESNZ "UK electricity" grubuna eşlendiğinde
  2026 partisi uygulanınca bu step4'e İngiltere için 2026-01-01 başlangıçlı yeni sabit eklenir; Türkiye, diğer
  ülke ve ülkesiz sabitler değişmez. (IK-12, IK-19, IK-45)
- **KK-18:** `GHG/Unit` değeri `kWh (Net CV)` olan bir satır ve `Scope` değeri `Outside of Scopes` olan bir satır
  eşleme önerisinde, eşleme ekranında ve önizlemede hiç görünmez. (IK-20) (D-6)

Değer ve biçim
- **KK-19:** Yalnız CO2e taşıyan bir step4 eşlenmişken parti uygulandığında yeni sabit yalnız CO2e değerini
  taşır. O step4 ile yapılan hesapta toplam, DESNZ `kg CO2e` değeri × birim katsayısı × aktivite × step4 çarpanına
  eşittir. (IK-21, IK-49) (D-2)
- **KK-20:** Gaz ayrımlı bir step4 eşlenmişken parti uygulandığında yeni sabit CO2, CH4, N2O ve CO2e
  değerlerini DESNZ'deki gibi taşır. Hesapta toplam CO2e değerinden gelir ve GWP uygulanmaz. (IK-21, IK-53, IK-54)
  (D-3)
- **KK-21:** Eşleme ekranında DESNZ `UOM` (ör. `tonnes`), step4 birimi (ör. `ton`), birim katsayısı ve DESNZ
  `Scope` yan yana gösterilir. Birimler eşdeğer tanınmıyorsa katsayı teyit edilmeden eşleme onaylanamaz (KK-45).
  (IK-22, IK-50, IK-57) (D-2, D-5)
- **KK-22:** Eşlenmiş bir grubun 2026 değeri boş geldiğinde o step4 için 2026 sabiti yazılmaz; önceki sabitin
  bitişi değişmez ve satır önizlemede "DESNZ'de veri yok" uyarısıyla görünür. (IK-23)
- **KK-23:** (iptal — D-7 gereği; yerine KK-57, KK-58, KK-59) ~~Eşlenmiş bir grubun değeri `0` geldiğinde sabit
  `0` olarak yazılır ve satır önizlemede uyarı işareti taşır.~~
- **KK-24:** Eşik %20 iken International rail CO2e değeri 0,00446'dan 0,01135'e çıktığında satır "eşik aştı
  (+%154)" işaretiyle görünür. Parti, eşik aşımı için toplu teyit verildikten sonra onaylanabilir (KK-66). (IK-26)
  (Ö-6)
- **KK-25:** Uygulanan bir sabitin atıf metni TR ve EN'de IK-38'deki kalıpla birebir aynıdır ve GWP temeli
  sabitin yapılandırılmış GWP temeli alanıyla aynıdır. Sabitin detayında DESNZ grup ID'si, parti, onaylayan
  kullanıcı, ham DESNZ değeri, birim katsayısı ve GWP temeli görünür. (IK-25, IK-38, IK-50, IK-55) (D-4)

Dönem
- **KK-26:** 2025 sabiti 2025-01-01 – 2030-01-01 olan eşlenmiş bir step4'te 2026 partisi uygulandığında eski
  sabitin bitişi 2026-01-01 olur. Yeni sabit 2026-01-01'de başlar ve açık uçlu bitiş tarihini taşır.
  (IK-28, IK-29, IK-30)
- **KK-27:** KK-26 sonrasında 2025-06 dönemli bir hesapta 2025 sabiti, 2026-03 dönemli bir hesapta 2026 sabiti
  seçilir. (IK-28, IK-30)
- **KK-28:** Uygulamadan sonra eşlenmiş hiçbir step4'te aynı ülke için dönemi çakışan iki sabit kalmaz
  (veritabanı sorgusuyla doğrulanır). (IK-30)
- **KK-29:** Sistemde 2026 uygulanmışken 2025 partisi onaylanmak istendiğinde istek reddedilir ve hiçbir veri
  değişmez. (IK-31)
- **KK-30:** 2026 v1 uygulanmışken 2026 v1.2 düzeltme partisi uygulandığında yeni dönem açılmaz. Yalnız değeri
  değişen step4'lerde 2026 değeri yeni değer olur. 2026 v1 sabitine bağlı kayıtlı emisyonlar o sabitin eski
  değerini göstermeye devam eder. (IK-32)

Onay ve uygulama
- **KK-31:** Önizleme açıldığında IK-33'teki sayaçlar ve satır alanları görünür. Sayaçların toplamı eşlenmiş
  grup sayısına eşittir. (IK-33)
- **KK-32:** ROOT partiyi gerekçe yazmadan reddetmek istediğinde işlem doğrulama hatası verir. Gerekçeyle
  reddettiğinde parti "reddedildi" olur ve faktör tablosu değişmez. (IK-34)
- **KK-33:** Uygulama sırasında bir step4'e yazma başarısız olduğunda (ör. test için zorlanan hata) hiçbir
  step4'e yeni sabit eklenmez ve hiçbir eski sabitin bitişi değişmez; parti "hatalı" olur. (IK-35)
- **KK-34:** "Uygulandı" ya da "reddedildi" durumundaki bir parti için onay isteği gönderildiğinde istek hata ile
  reddedilir. (IK-36)
- **KK-35:** Herhangi bir şirkette `RUNNING` yeniden hesaplama işi varken onay istendiğinde istek hata ile
  reddedilir. İş bittikten sonra aynı onay başarılı olur. (IK-37)
- **KK-36:** Parti uygulandığında daha önce kaydedilmiş hiçbir emisyon satırının değeri, `emission_constant_id`'si
  ya da GWP snapshot'ı değişmez. (IK-39)
- **KK-37:** Parti uygulandıktan sonra bir şirket yöneticisi 2026 için `/emission-recalculation` talebi
  açtığında, eşlenmiş step4'leri kullanan satırlar yeni sabitle hesaplanır ve kalem raporunda
  `constantChanged=true` görünür. (IK-40)
- **KK-38:** Parti listesi açıldığında her partinin durumu, yılı, sürümü, türü (yıllık / düzeltme), oluşturma
  bilgisi ve onay ya da ret bilgisi görünür. (IK-41)

Yetki
- **KK-39:** `ROLE_ADMIN_ROOT` olmayan bir kullanıcı (şirket yöneticisi dahil) içe aktarma, eşleme, önizleme,
  onay, ret ya da dosya indirme uçlarından birini çağırdığında 403 alır ve hiçbir veri değişmez. (IK-42)
- **KK-40:** CARBON veri kilidi açık bir şirket-yıl varken parti uygulandığında uygulama başarılı olur ve o
  şirketin emisyon kayıtları değişmez. (IK-39, IK-44)
- **KK-41:** Parti ve eşleme kayıtlarının hepsi kaynak bilgisi olarak "DESNZ" taşır. (IK-43)

Ülke (D-1)
- **KK-42:** `UK electricity` grubu ülkesiz bir step4'e ya da ülkesi Türkiye olan bir hedefe eşlenmek istendiğinde
  istek hata ile reddedilir ve eşleme kaydı oluşmaz. (IK-45, IK-46)
- **KK-43:** İlk eşleme önerisi üretildiğinde `WTT_DEFRA` altındaki Birleşik Krallık dışı ülke bazlı WTT elektrik
  sabitlerinin step4 + ülke hedefleri "DESNZ ile güncellenmez" durumunda gelir. 2026 partisi uygulandığında bu
  sabitler değişmez. (IK-47)
- **KK-44:** `Heat and steam` grubu ülkesiz bir ısı-buhar step4'üne eşlendiğinde eşleme kabul edilir. Eşleme
  ekranında ve önizlemede "UK ortalaması, konum bazlı Kapsam 2 için vekil değer" uyarısı görünür. (IK-48)

Birim ölçeği (D-2)
- **KK-45:** DESNZ `UOM` `tonnes`, step4 birimi `kg` iken katsayı girilmeden eşleme onaylanmak istendiğinde
  doğrulama hatası döner. Katsayı 0,001 ve gerekçe girilince eşleme onaylanır. Parti uygulandığında yeni sabit
  DESNZ değeri × 0,001 olur; sabitin denetim izinde ham DESNZ değeri, katsayı ve gerekçe görünür. (IK-49, IK-50)
- **KK-46:** Yeni değerin mevcut sabite oranı 0,00098 olan bir satır önizlemede "olası birim hatası" ile işaretlenir.
  Bu satır teyit edilmeden onay istendiğinde istek hata ile reddedilir; ROOT satırı teyit ettikten sonra onay
  başarılı olur. (IK-51)
- **KK-47:** İlk eşleme önerisinde bilinen 6 ölçek farklı sabitin step4'leri "olası birim hatası" ile gelir. ROOT
  önerileri toplu onayladığında bunlar katsayı teyit edilene kadar "önerildi" durumunda kalır. (IK-52)

GWP ve gazlar (D-3, D-4)
- **KK-48:** `ETKB_2021` altındaki UK elektrik step4'ü (ülke=UK) ve `WTT_DEFRA` altındaki gaz ayrımlı bir step4
  için 2026 partisi uygulandıktan sonra yapılan hesapta toplam = aktivite × DESNZ `kg CO2e` değeri × birim
  katsayısı × step4 çarpanıdır. Kaydın gaz kırılımı (varsa) GWP ile çarpılmış değer göstermez. (IK-53, IK-54)
- **KK-49:** Mevcut sabiti yalnız CO2 + CH4 + N2O olan (CO2e'siz) bir DEFRA step4'ü için 2026 partisi
  uygulandığında yeni sabit CO2, CH4, N2O ile birlikte DESNZ CO2e toplamını da taşır. (IK-21, IK-53)
- **KK-50:** (S-11 (a) seçilirse geçerlidir) KK-49'daki step4 ile 2026 dönemli bir hesap yapıldığında kaydın CO2,
  CH4 ve N2O alanları aktivite × DESNZ gaz değeri × katsayı × çarpan olur (GWP'siz). Toplam CO2e'den gelir ve
  gazların toplamına yuvarlama payı içinde eşittir. Doğrulama Excel'i bu satırda aynı kırılımı gösterir. (IK-21,
  IK-53, IK-54)
- **KK-51:** 2026 partisi uygulandığında `Material use` grubundan yazılan sabitin GWP temeli AR4, `Hotel stay`
  grubundan yazılanın "karışık", `Freighting goods` grubundan yazılanın AR5 olur. Atıf metinlerinde de aynı temel
  yazar. (IK-38, IK-55, IK-56)
- **KK-52:** GWP temeli tablosunda karşılığı olmayan bir `Level 1`'e eşlenmiş satır varken onay istendiğinde istek
  hata ile reddedilir ve satır önizlemede "GWP temeli tanımsız" olarak görünür. (IK-56)
- **KK-53:** 2026 partisi uygulandıktan sonra yeni sabitle hesaplanmış kaydı olan bir şirket için ISO doğrulama
  Excel'i alındığında, o satırın kaynak sütununda IK-38 kalıbındaki atıf metni (GWP temeli dahil) görünür.
  (IK-38, IK-55)

Kapsam tutarlılığı (D-5, D-6)
- **KK-54:** `Passenger vehicles` (Scope 1) grubu Kapsam 3'teki bir çalışan ulaşımı step4'üne eşlendiğinde eşleme
  kabul edilir. Eşleme ekranında ve önizlemede DESNZ `Scope` ile kapsam uyuşmazlığı uyarısı görünür. (IK-57, IK-58)
- **KK-55:** `WTT- fuels` grubu WTT olmayan bir step4'e ya da bir yanma (Kapsam 1) grubu WTT kategorisindeki bir
  step4'e eşlenmek istendiğinde istek hata ile reddedilir. `Transmission and distribution` grubu ülkesi UK olan WTT
  elektrik step4'üne eşlendiğinde kabul edilir. (IK-59, IK-45)
- **KK-56:** `BIOMASS_EMISSION` kategorisindeki bir step4'e herhangi bir DESNZ grubu eşlenmek istendiğinde istek
  hata ile reddedilir. İlk eşleme önerisi bu step4'ler için öneri üretmez. (IK-60)

Sıfır değer (D-7)
- **KK-57:** Önceki sabiti 0'dan farklı olan eşlenmiş bir grubun değeri `0` geldiğinde ve ROOT teyit vermediğinde,
  parti uygulanınca o step4'e yeni sabit yazılmaz, önceki sabitin bitişi değişmez. Satır önizlemede "0 — veri yok
  kuşkusu" uyarısıyla görünür. (IK-61)
- **KK-58:** ROOT KK-57'deki satırı gerekçe yazarak teyit ettiğinde parti uygulanınca sabit `0` olarak yazılır ve
  gerekçe satırın denetim izinde görünür. Gerekçesiz teyit doğrulama hatası verir. (IK-62)
- **KK-59:** Önceki sabiti de `0` olan bir grupta değer `0` geldiğinde parti uygulanınca sabit `0` olarak yazılır
  ve satır önizlemede uyarı taşır. (IK-63)

Şirketlerin bilgilendirilmesi (D-8)
- **KK-60:** 2026 partisi uygulandığında, 2026 döneminde güncellenen bir step4'ü kullanan kaydı olan şirketin
  yöneticisine DESNZ yılı, sürümü ve etkilenen kategorilerle bildirim düşer. Böyle kaydı olmayan şirkete ve
  şirketin yönetici olmayan kullanıcılarına bildirim düşmez. (IK-64)
- **KK-61:** 2026 v1.2 düzeltme partisi uygulandığında, değeri değişen bir step4'ün 2026 v1 sabitiyle hesaplanmış
  kaydı olan şirketin yöneticisine bildirim düşer. (IK-64, IK-32)
- **KK-62:** 2026 partisi uygulandıktan sonra, 2026 kayıtlarının bir kısmı 2025 sabitiyle hesaplanmış bir şirketin
  yöneticisi yeniden hesaplama ekranında 2026 için bu kayıtların sayısını görür. Kayıtlar bu sırada değişmez.
  Şirket `/emission-recalculation` ile 2026'yı yeniden hesapladıktan sonra sayı 0 olur. Başka bir şirketin sayısını
  istediğinde 403 alır. (IK-65, IK-39)

Yöntem değişikliği ve baz yıl (D-9)
- **KK-63:** "Önemli değişiklikler" özeti girilmemiş bir yıllık parti onaylanmak istendiğinde istek hata ile
  reddedilir. Özet girildikten sonra özet ve metodoloji bağlantısı önizlemede ve uygulanan partinin detayında
  görünür. (IK-66)
- **KK-64:** 2026 partisi uygulandığında 2025 ve önceki yılların sabitlerinin değerleri değişmez. Yalnız eşlenmiş
  step4'lerde 2026-01-01'i kapsayan sabitin bitişi 2026-01-01 olur. (IK-67, IK-30)
- **KK-65:** 2026 partisi uygulandıktan sonra raporlama yılı 2026, baz yılı 2024 olan bir şirket için ISO doğrulama
  Excel'i alındığında, "baz yılın güncel faktörlerle yeniden hesabı" sayfası eşlenmiş step4'lerde 2026 sabitini
  kullanır. Şirketin 2024 kayıtları değişmez. (IK-39, IK-67; mevcut davranış)

Toplu teyit ve saklama (Ö-6, Ö-8)
- **KK-66:** Eşiği aşan satırı olan bir parti toplu teyit verilmeden onaylanmak istendiğinde istek hata ile
  reddedilir. Tek bir toplu teyitten sonra onay başarılı olur; eşik aşan satırlar için satır satır teyit
  istenmez. (IK-26)
- **KK-67:** ROOT bir eşlemeyi kaldırdığında eşleme geçmişinde kaldırma kaydı ve eşlemenin önceki hâli görünmeye
  devam eder. Uygulanmış ya da reddedilmiş bir partinin kaydı ve orijinal dosyası sonradan da indirilebilir. (IK-69)

## Veri etkisi
- Yeni / değişen tablo ve alanlar (iş diliyle; şema Proje Yöneticisinin işi):
  - İçe aktarma partisi: kaynak, DESNZ yılı, sürüm, tür (yıllık / düzeltme), durum, orijinal dosya, içerik
    özeti, kaynak adresi, metodoloji raporu ve full set adresleri (IK-68), "önemli değişiklikler" özeti (IK-66),
    oluşturan / onaylayan / reddeden kullanıcı ve zamanlar, ret gerekçesi, eşik aşımı toplu teyidi (IK-26),
    sayaçlar.
  - Parti satırları: dosyadaki emisyon faktörü satırları (≈8.170; SECR kWh ve `Outside of Scopes` satırları hariç)
    ya da en azından eşlenmiş grupların satırları. Satır düzeyinde teyitler ("olası birim hatası", "0 — veri yok
    kuşkusu") gerekçesi, kullanıcısı ve zamanıyla saklanır (IK-51, IK-62).
  - Eşleme: step4 (+ülke) ↔ DESNZ grup ID'si, durum (önerildi / onaylı / güncellenmez), birim katsayısı ve
    gerekçesi (IK-49, IK-50), değişiklik geçmişi. İlk kurulumda ≈1.470 step4 için öneri üretilir.
  - İki ROOT ayar tablosu: kategori → `Level 1` öncelik tablosu (S-4) ve `Level 1` → GWP temeli tablosu (IK-56).
  - `emission_constant` / `emission_gas_constant` / `emission_constant_reference`: yeni yıl sabitleri eklenir,
    önceki sabitlerin `end_period` alanı kapatılır. Sabit; DESNZ grup ID'sine, partiye, ham DESNZ değerine, birim
    katsayısına ve GWP temeline izlenebilir olur (IK-38, IK-50, IK-55). Bugün CO2e'siz gaz ayrımlı step4'lerin yeni
    sabitlerine CO2e de yazılır (IK-53).
  - Şirket yöneticilerine bildirim kayıtları (IK-64); mevcut bildirim altyapısı (`/notifications`) kullanılır.
- Migration ya da veri düzeltmesi gerekiyor mu:
  - Yeni tablolar için Flyway şema migration'ı gerekir. `Level 1` → GWP temeli tablosunun ilk içeriği DESNZ
    Metodoloji Tablo 1'den (İş Birimi listesi) gelir.
  - İlk eşleme önerisi bir kez üretilir. Hangi ortamda üretileceği ve ortamlar arasında nasıl taşınacağı açık
    soru (S-6).
  - 2026 seti bu akışın ilk gerçek kullanımı olur; elle CSV hazırlanmaz.
  - ×1000 / ÷1000 katı 6 sabit ilk uygulamadan önce eşleme katsayısıyla çözülür (IK-52). Diğer veri kalitesi
    bulguları bu işte düzeltilmez (S-8, "Kapsam dışı / ayrı işler").
- Hesaplama etkisi (emisyon, faktör, toplamlar):
  - Onaydan sonra eşlenmiş step4'lerde Y-01-01 ve sonrası dönemli **yeni** hesaplamalar yeni değeri kullanır.
    Önemli bir örnek: İngiltere elektriği eşlenirse 2026 dönemi için −%26. Bu değer yalnız UK tesislerine
    uygulanır (IK-45).
  - Kayıtlı emisyonlar değişmez (IK-39). 2026'nın şimdiye kadar girilmiş ayları 2025 faktörüyle kayıtlı
    kalır, çünkü bugün 2025 sabitinin bitişi 2030 ve 2026 dönemleri onu seçiyor. Bu kayıtlar ancak şirket
    yöneticisinin `/emission-recalculation` talebiyle ya da kaydın yeniden kaydedilmesiyle güncellenir. Şirket bu
    durumdan bildirimle ve kayıt sayısıyla haberdar olur (IK-64, IK-65).
  - GWP: DESNZ CO2e değeri aynen toplamı belirler ve hiçbir veritabanında GWP uygulanmaz (IK-53, IK-54). Kaydın
    `gwp_ch4/gwp_n2o` snapshot'ı CO2e yolunda boş kalır (bugünkü davranış); snapshot ve rapor GWP metninin DESNZ
    satırlarında düzeltilmesi ayrı iştir (Ö-3).
  - Gaz kırılımı: S-11'e bağlı. (b) seçilirse bugün CO2e'siz 2.057 sabitin step4'lerinde yeni kayıtların CO2/CH4/N2O
    alanları boş kalır; ISO raporunun ve doğrulama Excel'inin gaz sütunları bu satırlar için 0 görünür. Toplam
    değişmez.
  - Birim katsayısı: ölçek farklı 6 sabitin step4'lerinde 1000 katlık hata 2026'ya taşınmaz (IK-52).
  - Düzeltme partisi (IK-32) yalnız ileriki hesaplamaları etkiler.
  - Baz yıl: kayıtlı baz yıl rakamları değişmez (IK-67). ISO doğrulama Excel'inin "baz yılın güncel faktörlerle
    yeniden hesabı" sayfası raporlama yılının sabitini kullandığı için 2026 raporunda DESNZ 2026 değerleri (yöntem
    değişikliği dahil) bu sayfaya yansır (KK-65). Kurumun baz yıl politikası için "önemli değişiklikler" özeti
    (IK-66) kaynak olur.

## Uç durumlar ve hatalar
- **Kaynak erişilemez / GOV.UK sayfa yapısı değişti:** parti "hatalı" olur, faktörler değişmez, ROOT dosyayı
  elle yükleyebilir (IK-7, IK-8).
- **Yıl henüz yayınlanmamış:** Content API 404 döner. Bu hata sayılmaz; "yeni set yok" olarak kaydedilir.
- **Ek başlığı değişti ya da birden çok "flat file" eki var:** parti oluşturulmaz, ROOT'a uyarı verilir. Hangi
  ek kullanılacağına ROOT elle yükleyerek karar verir.
- **Dosya bozuk / farklı biçim:** başlık satırı bulunamıyor, son sütunun yılı ile Front page'deki yıl
  uyuşmuyor ya da ID tekrarlanıyor. Yükleme reddedilir (KK-6).
- **Eşlenmiş ID yeni dosyada yok:** DESNZ ID'yi kaldırdı ya da değiştirdi. İlgili step4 güncellenmez,
  önizlemede "kaynakta bulunamadı" listesinde görünür, parti yine onaylanabilir.
- **Boş değer / 0 değeri:** IK-23 ve IK-61–IK-63.
- **Birim uyumsuzluğu / 1000 kat fark:** IK-50 ve IK-51; teyitsiz onay yok.
- **Yeni bir `Level 1` başlığı (GWP temeli tablosunda yok):** onay engellenir; ROOT tabloyu günceller (IK-56).
- **Aynı DESNZ grubu bir step4'te CO2e tek, diğerinde gaz ayrımlı biçimde kullanılıyor:** IK-21 her step4'e
  kendi biçiminde yazar; ikisi de CO2e taşır (IK-53).
- **Ülkeye özgü sabit:** İngiltere elektriği ve WTT elektrik gibi. Dönem kapatma yalnız aynı ülkenin
  sabitinde yapılır (IK-30). UK'ye özgü grupların ülkesiz ya da başka ülkeli hedefe eşlenmesi reddedilir (IK-46).
- **UK elektriği 2025 boşluğu:** UK ülkeli sabit 2025-01-01'de bittiği için 2026 partisinde kapatılacak önceki
  sabit yoktur; 2026 sabiti yalnız eklenir. 2025 dönemleri ülkesiz sabitle kalır (S-8).
- **Önizleme beklerken yeni sürüm geldi:** eski parti "yerine yenisi geldi" durumuna geçer ve onaylanamaz.
  Bu yalnız öneri, açık soru S-7.
- **Eşzamanlı onay:** iki ROOT aynı partiyi aynı anda onaylarsa yalnız biri uygulanır, diğeri KK-34 hatasını
  alır.
- **Yeniden hesaplama çalışıyor:** onay reddedilir (IK-37). Planlanmış (`SCHEDULED`) talepler engellenmez;
  bunlar başladıklarında yeni faktörü kullanır.
- **Yetkisiz erişim:** 403 (KK-39, KK-62).
- **Kilitli dönem:** içe aktarma etkilenmez (IK-44). Kilitli yılın kayıtları da yeniden hesaplanmaz
  (`/emission-recalculation` zaten `ERR254` verir). Bildirim ve kayıt sayısı kilitli yıl için de görünür.
- **Eksik faktör:** eşlenmiş step4'te Y yılının değeri yoksa önceki sabit açık kalır; o yıl için eski değer
  kullanılmaya devam eder (IK-23).

## İş planı
1. ~~İş Birimi incelemesi (`02-is-birimi.md`)~~ tamam; düzeltmeler bu sürüme işlendi.
2. Onay kapısı 1 (en üstteki karar listesi).
3. UI/UX (`03-tasarim.md`): `sustable-admin` için parti listesi, parti detayı ve önizleme (satır teyitleri, toplu
   teyit, önemli değişiklikler özeti), eşleme ekranı (öneri, belirsizler, toplu onay, elle eşleme, birim katsayısı,
   `Scope`/ülke uyarıları), elle yükleme, `Level 1` → GWP temeli ve kategori → `Level 1` ayar ekranları; isteğe
   bağlı eşleme Excel dışa aktarımı. `sustable-frontend` (carbon) yeniden hesaplama ekranına "eski faktörle
   hesaplanmış kayıt" sayısı (IK-65).
4. Proje Yöneticisi (`04-gorev-dagilimi.md`): veri modeli, API sözleşmesi ve kaynak bağdaştırıcısının sınırı
   (IK-43).
5. Backend (`sustable-backend`):
   - kaynak bağdaştırıcısı (Content API ile bulma, indirme, doğrulama, ayrıştırma)
   - parti ve satır kaydı
   - zamanlanmış kontrol işi ve ROOT bildirimi
   - ilk eşleme önerisi üretimi (değer + ad benzerliği + kategori kuralı)
   - eşleme yönetimi (ülke, WTT, biyokütle ve birim kuralları), önizleme ve fark hesabı
   - tümü-ya-hiç uygulama (dönem kapatma, atıf, GWP temeli, CO2e, katsayı)
   - S-11 kararına göre hesap yolunda gaz kırılımı (ve doğrulama Excel'i formülleri)
   - şirket yöneticisi bildirimi ve "eski faktörle hesaplanmış kayıt" sayısı ucu
   - yetki, hata kodları, API dokümanı (`docs/`), `AGENTS.md` domain haritası ve
     `docs/architecture/calculation.md` / `integrations.md` güncellemesi
6. Admin paneli (`sustable-admin`): ekranlar ve servisler. Frontend (`sustable-frontend`): kayıt sayısı gösterimi.
7. QA (`06-test-raporu.md`): 2025 ve 2026 flat file'ları ile KK-1…KK-67 (KK-23 iptal; KK-50 S-11'e bağlı).
   Gerçek dosyalarla, yerel ortamda.
8. Kod incelemesi + `yetki-denetcisi`.
9. Onay kapısı 2 ve kapanış. İlk gerçek kullanım: 2026 setinin ROOT onayıyla uygulanması.

## Kapsam dışı / ayrı işler
- **Ö-1 — Faktör yaşı göstergesi** (sabit detayında ve doğrulama Excel'inde "hangi DESNZ yılından"): ayrı iş.
  Atıf metni yılı zaten taşıyor (IK-38).
- **Ö-2 — Gaz kırılımını tercih et** (yalnız CO2e olan step4'e de gaz yazmak): ertelendi; IK-21'in "aynı biçim"
  kuralı korunuyor. S-11 (a) seçilirse ileride kolaylaşır.
- **Ö-3 — GWP snapshot'ı ve rapor GWP metninin DESNZ satırlarında düzeltilmesi:** ayrı iş (kayıtlı veriye dokunur).
- **Ö-4 — ROOT'un toplu yeniden hesaplama talebi / şirketlere "toplu talep" kısayolu:** ayrı iş.
- **Ö-5 — Mali yılı takvim yılından farklı şirketler için "tek set" seçeneği:** ayrı iş.
- **Ö-9 — Eşleme kaydında "coğrafi temsil: UK" bilgisi:** ayrı iş (bugün bunu kullanacak pedigri modülü yok;
  UK'ye özgü gruplar IK-45–IK-48 ile ele alındı).
- **Ayrı hızlı yol hata işi, yüksek öncelik (S-8 önerisi):** ısı-buhar 2025 CO2 alanı (≈%1 fazla), DESNZ 2025'ten
  sayısal olarak sapan 20 sabit (otel 2021, malzeme 2023; ilk kurulumda elle eşlenmeleri önerilir) ve UK
  elektriğinin 2025 boşluğu (UK tesisleri 2025'te ülkesiz sabitle hesaplanıyor).
- **Ayrı iş, düşük öncelik:** dört gazı aynı 6 WTT sabiti, eski atıf metinleri, WTT 2025 setinin çoğu kategoride
  eksik olması (sayısal etkisi yok).
- **Geçmiş yıl sabitlerinin yöntem değişikliğine göre düzeltilmesi ve baz yılın yeniden hesaplanması** (D-9, IK-67).
- **Biyojenik CO2'nin (`Outside of Scopes`) DESNZ ile güncellenmesi ve `BIOMASS_EMISSION` eşlemesi** (D-6, IK-60).
- DESNZ dışındaki kaynaklar (ETKB, EPA, ADEME, Ember, Climatiq, ecoinvent) ve şirkete özel (CUSTOM) faktörler
  (talepten).

## Açık sorular
- [ ] **S-1:** Zamanlanmış kontrol sıklığı ne olsun? Öneri: haftalık; Haziran–Ağustos arası günlük (yayın ve
  düzeltmeler bu dönemde geliyor). — kime: Direktör / kullanıcı
  İş Birimi görüşü: Standart açısından nötr. Haftalık kontrol, Haziran–Ağustos arası günlük kontrol uygun.
  Düzeltmeler yalnız yaz aylarında gelmeyebilir; haftalık kontrol yıl boyu sürmeli.
- [ ] **S-2:** DESNZ Y seti Y-01-01'den mi geçerli olsun? Mevcut düzen Y-01-01. DESNZ setin raporlama
  yılına göre seçilmesini öneriyor ve set Haziran'da yayınlanıyor; bu yüzden Ocak–Haziran'da girilen kayıtlar
  önceki yılın faktörüyle kalıyor. Kendi mali yılı farklı olan şirketler için ayrı kural gerekir mi? — kime:
  İş Birimi
  İş Birimi görüşü: Y-01-01 doğru (DESNZ 1.10). Ocak–Haziran boşluğu yayın takviminin sonucudur; çözümü D-8'deki
  bildirim ve şirketin yeniden hesaplamasıdır (IK-64, IK-65). Mali yılı farklı şirketler için ayrı kural bu işte
  gerekmez (Ö-5).
- [ ] **S-3:** GWP: DESNZ CO2e çoğu kalemde AR5 tabanlı (CH4 28, N2O 265), bazı kalemlerde AR4 ya da karışık; sistem
  AR6 (27 / 273). DESNZ CO2e aynen mi kullanılsın (bugünkü davranış, IK-25)? Yoksa gaz ayrımlı step4'lerde gazlar
  çözülüp AR6 ile yeniden mi toplansın? DEFRA kayıtlarının snapshot'ında 27/273 görünmesi rapor açısından kabul
  edilebilir mi? — kime: İş Birimi
  İş Birimi görüşü: DESNZ CO2e aynen kullanılsın; AR6 ile yeniden toplama yapılmasın. Etki önemsiz (−%0,27 …
  +%0,09). Yalnız CO2e verilen kalemler yeniden toplanamaz, karışık bir sistem daha zor açıklanır, AR4 kalemleri hata
  riski taşır. Tam uyum açıklamayla sağlanır: D-4 (yapılandırılmış GWP temeli, doğru atıf) zorunlu. Snapshot'ta
  27/273 görünmesi kabul edilebilir değil, ama kayıtlı veriye dokunduğu için Ö-3 olarak ayrı iş açılmalı. IFRS S2
  Aralık 2025 yetki alanı GWP muafiyeti DESNZ kullanan Türk şirketlerine uygulanmaz (KGK aktarımı doğrulanmalı).
- [ ] **S-4:** Kategori → DESNZ `Level 1` öncelik kuralları kimde? Örnekler: çalışan ulaşımı ve iş seyahati →
  "Business travel- land"; taşımacılık → "Freighting goods"; atık bertarafı → "Waste disposal". Bu kurallar ilk
  eşleme önerisindeki %33'lük belirsiz kısmı çözer. — kime: İş Birimi
  İş Birimi görüşü: Kural tablosu İş Birimi'nindir. Kapsam 3 step4'leri DESNZ'nin Kapsam 3 başlığına bağlanır;
  `Passenger vehicles`, `Delivery vehicles`, `Managed assets- vehicles` ikinci tercihtir. Önerilen tablo:
  | Sistem kategorisi | Birinci tercih `Level 1` | WTT karşılığı |
  |---|---|---|
  | İş seyahati (kara), çalışan ulaşımı, ziyaretçi/müşteri ulaşımı | `Business travel- land` | `WTT- pass vehs & travel- land` |
  | İş seyahati (hava) | `Business travel- air` | `WTT- business travel- air` |
  | İş seyahati (deniz) | `Business travel- sea` | `WTT- business travel- sea` |
  | Yukarı / aşağı akış taşımacılık | `Freighting goods` | `WTT- delivery vehs & freight` |
  | Atık bertarafı, ürün ömrü sonu | `Waste disposal` | — |
  | Satın alınan mal, sermaye malı (malzeme) | `Material use` | — |
  | Otel konaklaması | `Hotel stay` | — |
  | Uzaktan çalışma | `Homeworking` | — |
  | Su temini / arıtma | `Water supply` / `Water treatment` | — |
  | Isı-buhar (Kapsam 2) | `Heat and steam` (UK ortalaması uyarısıyla, IK-48) | `WTT- heat and steam` |
  | Elektrik (yalnız ülke = UK) | `UK electricity`; T&D: `Transmission and distribution` | `WTT- UK electricity` |
  | Yakıt / biyoenerji WTT'si | — | `WTT- fuels` / `WTT- bioenergy` |

  Tablo ROOT tarafından yönetilebilir bir ayar olmalı; yeni kategori eklendiğinde İş Birimi'ne sorulmalı.
- [ ] **S-5:** Uygulamadan sonra şirket yöneticilerine "yeni DESNZ faktörleri yayında, yeniden hesaplama
  yapabilirsiniz" bildirimi gitsin mi? ROOT tüm şirketler için toplu yeniden hesaplama başlatabilmeli mi?
  (Bugün yok; kapsamı büyütür.) — kime: Direktör / kullanıcı
  İş Birimi görüşü: Bildirim evet, zorunlu (D-8; IK-64, IK-65 olarak işlendi). Toplu ROOT yeniden hesaplaması bu
  işte hayır (Ö-4, ayrı iş). Kullanıcı bildirimi reddederse IK-64, IK-65 ve KK-60–KK-62 iptal edilir.
- [ ] **S-6:** Çok ortamlı kurulum: SaaS ve müşteri kurulumlarının (ör. Vakıfbank) her biri kendi veritabanında
  mı içe aktaracak? İlk eşleme bir kez üretilip ürünle (migration olarak) tüm ortamlara mı dağıtılacak? Öneri:
  onaylı eşleme ürünle dağıtılır, parti ve onay her ortamda yerel kalır. Müşteri kurulumunun internete çıkışı
  yoksa yalnız elle yükleme kullanılır. — kime: Proje Yöneticisi / Direktör
  İş Birimi görüşü: Öneriye katılıyor. Aynı faaliyetin SaaS ve müşteri kurulumunda farklı faktörle hesaplanması
  karşılaştırılabilirliği bozar. Ek koşul: ortamlar aynı DESNZ yılı/sürümünü uyguladığında atıf metni (GWP temeli
  dahil) birebir aynı olmalı. Birim katsayıları ve GWP temeli tablosu da eşlemeyle birlikte dağıtılmalı.
- [ ] **S-7:** Önizlemedeki bir parti onaylanmadan aynı yılın yeni sürümü gelirse eski parti otomatik olarak
  "yerine yenisi geldi" mi olsun, yoksa ikisi de onaylanabilir mi kalsın? — kime: Direktör
  İş Birimi görüşü: Eski parti "yerine yenisi geldi" olsun ve onaylanamasın. DESNZ düzeltmesi yayıncı hatası
  düzeltmesidir; bilinen hatalı sürümün uygulanmasına izin vermek için bir gerekçe yok.
- [ ] **S-8:** Mevcut veri kalitesi bulguları bu işte mi, ayrı bir hata işinde mi düzeltilsin? Bulgular:
  ısı-buhar 2025'te CO2 alanında CO2e toplamı (≈%1 fazla), 6 WTT sabitinde dört gaz aynı, 2025 döneminde
  2021/2023 değerleri ve atıfları (DESNZ 2025'ten sayısal olarak sapan 20 sabit), 2025 WTT setinin çoğu kategoride
  yüklenmemiş olması, açık uçlu bitiş tarihlerinin 2030/2050/2100 olarak karışık olması, ×1000 / ÷1000 katı 6
  sabit ve (yeni) UK elektriğinin 2025 boşluğu. — kime: Direktör / İş Birimi
  İş Birimi görüşü: Bu işte, ilk uygulamadan önce: ×1000 / ÷1000 katı 6 sabit (D-2; IK-52 olarak işlendi). Ayrı
  hızlı yol hata işi, yüksek öncelik: ısı-buhar 2025 CO2 alanı ve sapan 20 sabit; 2025 raporlama dönemi sürdüğü
  için bu kayıtları kullanan şirketlere ayrıca bilgi verilmeli. Ayrı iş, düşük öncelik: dört gazı aynı 6 WTT sabiti,
  atıf düzeltmeleri, WTT 2025 eksikliği. İş gerekmez: açık uçlu bitiş tarihleri (raporu etkilemez; IK-29/30 yeni
  kayıtları düzeltiyor). (UK elektriği 2025 boşluğu İş Birimi incelemesinden sonra bulundu; İş Analisti önerisi:
  yüksek öncelikli hata işine eklensin, çünkü Kapsam 2 ve konum bazlı faktör konusudur.)
- [ ] **S-9:** Önizlemede birim uyumsuzluğu (×1000 vb.) çıkan eşlemeler ne olsun? Öneri: eşleme reddedilsin,
  step4 "güncellenmez" kalsın. Eşleme düzeyinde bir katsayı tanımlanabilsin mi? — kime: İş Birimi
  İş Birimi görüşü: Eşleme düzeyinde katsayı tanımlanabilsin; gerekçesi ve ham değer saklansın; katsayı
  çözülmeden eşleme onaylanamasın (D-2; IK-49–IK-52 olarak işlendi). Reddetme önerisine katılmıyor: o kalemler her
  yıl eskiyen faktörle kalır.
- [ ] **S-10:** Değişim eşiği (öneri %20) tek ve global mi olsun, yoksa kategori bazında mı? Eşiği aşan satır
  onay için ek bir teyit istesin mi? — kime: İş Birimi
  İş Birimi görüşü: Tek ve global %20 yeterli. Eşiği aşan satırlar için toplu teyit yeterli (Ö-6; IK-26 olarak
  işlendi). Satır düzeyinde teyit yalnız olası birim hatası ve `0` değeri için (IK-51, IK-62).
- [ ] **S-11 (yeni):** DESNZ sabiti CO2e taşıdığında (IK-53) kayda gaz kırılımı yazılsın mı? Bugünkü hesap yolu
  CO2e görünce yalnız toplamı yazıyor ve gaz alanlarını boş bırakıyor ("Kod tarafı doğrulamaları" 1). Seçenekler:
  (a) kırılım korunur, hesap yolu ve doğrulama Excel'i formülleri değişir; (b) yalnız toplam kalır, CO2e'siz 2.057
  sabitin step4'lerinde 2026'dan itibaren raporların gaz sütunları boş görünür; (c) `DEFRA` veritabanında gaz
  ayrımlı sabit CO2e'siz yazılır (bugünkü gibi), diğer veritabanlarında CO2e ile yazılır. İş Analisti önerisi: (a).
  ISO 14064-1 gaz bazında raporlama beklentisi ve Ö-2 ile uyumlu. — kime: kullanıcı (İş Birimi görüşü alınmadı;
  D-3 toplamın CO2e'den gelmesini istiyor, kırılım konusunda bir şey söylemiyor)

## İş Birimi düzeltmelerinin işlenmesi
| D | İşlendiği IK / KK | Karar | Not |
|---|---|---|---|
| D-1 | IK-12, IK-19, IK-45, IK-46, IK-47, IK-48; KK-17, KK-42, KK-43, KK-44 | kabul | UK elektriği 2025 boşluğu ayrıca bulundu (S-8) |
| D-2 | IK-22 (iptal), IK-33, IK-49, IK-50, IK-51, IK-52; KK-14, KK-19, KK-21, KK-45, KK-46, KK-47 | kabul | "Olası birim hatası" eşiği: 10'un kuvvetine ±%10 |
| D-3 | IK-19, IK-21, IK-53, IK-54; KK-20, KK-48, KK-49, KK-50 | kabul | Kod doğrulandı: CO2e varsa toplam CO2e'den, GWP yok. Gaz kırılımının kaybı S-11'e açıldı |
| D-4 | IK-25, IK-33, IK-38, IK-55, IK-56; KK-25, KK-51, KK-52, KK-53 | kabul | Doğrulama Excel'i atfı sabitten okuyor; ek Excel işi gerekmez. GWP sütunları Ö-3 |
| D-5 | IK-12, IK-15, IK-33, IK-57, IK-58, IK-59; KK-13, KK-21, KK-54, KK-55 | kabul | T&D sistemde WTT elektrik kategorisinde; IK-59'a istisna olarak yazıldı |
| D-6 | IK-20, IK-60; KK-18, KK-56 | kabul | `BIOMASS_EMISSION` biyojenik CO2'yi ayrı tutuyor ama yapısal olarak uyumsuz; `Outside of Scopes` tamamen dışlandı |
| D-7 | IK-24 (iptal), IK-33, IK-61, IK-62, IK-63; KK-23 (iptal), KK-57, KK-58, KK-59 | kabul | |
| D-8 | IK-32, IK-40, IK-64, IK-65; KK-60, KK-61, KK-62 | kabul | Kullanıcı onayına bağlı (S-5). `sustable-frontend` etkisi eklendi |
| D-9 | IK-27, IK-31, IK-33, IK-66, IK-67; KK-63, KK-64, KK-65; Hesaplama etkisi | kabul | Baz yıl sayfası raporlama yılının sabitini kullanıyor (kod doğrulandı) |

Öneriler: Ö-6 (IK-26, KK-24, KK-66), Ö-7 (IK-68, KK-8) ve Ö-8 (IK-69, KK-67) bu işe alındı. Ö-1, Ö-2, Ö-3, Ö-4,
Ö-5 ve Ö-9 "Kapsam dışı / ayrı işler" bölümünde.
