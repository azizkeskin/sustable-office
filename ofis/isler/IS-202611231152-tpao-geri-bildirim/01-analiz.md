# 01 — Analiz: IS-202611231152 tpao-geri-bildirim

Yazan: İş Analisti · Sürüm: onaylı (2026-11-23; kullanıcı kararları 3. tur dahil) (onaylı; Dalga 0 tasarım ve inceleme netleştirmesi)

## Yönetici özeti

- **Ana şikâyet doğru:** platform bir kaynak-tesis-dönem için tek toplam saklıyor; Excel yüklemesi satırları toplayıp kuyu/ekipman/sefer ayrıntısını atıyor. TPAO bu ayrıntıyı doğrulayıcıya gösteremiyor.
- **Kararınız (S-1):** aynı Excel'deki aynı kaynak-tesis-dönem satırları **tek kayıtta toplanır**, satırlar o kaydın **kırılımı** olarak saklanır ve görünür. Hesap toplam üzerinden yapılır; TPAO'nun kuyu adıyla görme (T-2) ve her verinin ayrı izlenmesi (T-4) talepleri kırılımla karşılanır (bkz. "S-1 kararı ve TPAO talepleri").
- **Koddan çıkan yeni hata:** bugünkü Excel yüklemesi çok argümanlı (çarpımlı) kaynaklarda argümanları ayrı ayrı toplayıp sonra çarpıyor; ör. 3×10 kg + 1×50 kg = 80 kg yerine 240 kg hesaplanıyor. Yeni modelde satır miktarı önce satırda bulunur (IK-141).
- **Yanlış sayı üreten faktör hataları (Dalga 0):** doğal gaz flare'de CO₂/CH₄ yer değiştirmiş (~29 kat fazla), ham petrol flare birim/dönüşüm hatası, petrol sektörü kaçak faktörleri referanssız, ham petrolde 470 kgCO₂e/bbl yaşam döngüsü faktörü yanlış kategoride.
- **Kapanan kararlar:** S-42 — TPAO ortamı güncellemesi faktör düzeltmeleriyle birlikte dağıtılır. S-37 — CH₄ GWP 29,8 yalnız TPAO petrol-gaz kaynaklarında; platform geneli iş açılmaz.
- **Kapanan kararlar (2. tur):** S-44 — aynı kaynak-tesis-dönem için yeniden yüklemede eski kayıt ve kalemleri soft-delete edilir, yenisi yerine geçer. S-45 — geçmiş kayıtlara dokunulmaz; çarpımlı argüman hatası yalnız yeni yüklemelerde düzelir. S-3 — onay toplu, dönem bazında. S-4 — kanıt dosyası dönem başına. S-9 — TPAO faktörleri tüm müşterilere görünür. S-20 — TPAO ortamı geliştirme aşamasında, 1–2 haftada bir güncelleniyor; 0-a bu döngüye bağlandı. S-38 — kilitli yıllardaki hatalı kayıtlar için işlem yapılmaz. S-40 — "Satılan Ürünlerin İşlenmesi"ndeki IPCC yanma faktörleri yeni tanımda kapanır, mevcut kayıtlar korunur. S-41 — elle girilen baz yıl/geçmiş değerler CDP çıktısına girmez.
- **Dalgalar:** 0 faktör düzeltmeleri, hatalar, TPAO dağıtımı (~1,5–2 hafta) → 1 kırılımlı kayıt ve Excel (ana şikâyet) → 2 taşımacılık ve seyahat → 3 ısıl değer, NAICS, atık, geçmiş yıl karşılaştırma (1 ile paralel olabilir).
- **Kapanan kararlar (3. tur):** S-39 — flare faktörleri henüz hiçbir müşteride kullanılmadığı için diğer müşterilerde yeniden hesaplama ve bilgilendirme yapılmaz; düzeltmeden önce kullanımın sıfır olduğu teyit edilir (IK-132, IK-159…IK-161). S-43 — ortaklık payı bu işin kapsamı dışında; TPAO'ya soru olarak gider (S-46), olumlu yanıtta yeni iş açılır.
- **Bekleyen kararlarınız:** kullanıcı kararı bekleyen soru yok.
- **Dışarıdan beklenenler:** TPAO yanıtları (özellikle S-30 kaçak faktör kaynağı, S-13 demo ekranları, S-14 kuyu bazında ayrı emisyon raporu isteniyor mu, S-46 ortak girişim sahaları; düz liste belgenin sonunda "TPAO'ya iletilecek sorular" başlığında) ve İş Birimi teyitleri (S-21…S-28).

> Şemsiye analiz. Bu belge 14 talep kalemini (T-1…T-14) mevcut kodla karşılaştırır, ortak ihtiyacı tek bir
> yatay yetenek (Y-1) olarak tanımlar ve uygulamayı dalgalara böler. Onaydan sonra her dalga ayrı alt işe
> dönüşür; alt işler buradaki IK/KK numaralarına atıf yapar (numaralar kalıcıdır).
>
> Bu sürümde `02-is-birimi.md`'deki D-1…D-15 işlendi (ilgili satırlarda `(D-n)`), Ö-1, Ö-3, Ö-6, Ö-7, Ö-8, Ö-9,
> Ö-11 plana alındı (`(Ö-n)`), Ö-2, Ö-4, Ö-5, Ö-10 sonraki işlere bırakıldı. Reddedilen D-n yok; D-4, D-6, D-12 ve
> D-15'te koddan doğrulanan mevcut durum İş Birimi'nin varsayımından farklı çıktı, fark aşağıda yazılıdır.
>
> Bu sürümde onay kapısı 1'deki kullanıcı kararları işlendi: S-1 (toplam kayıt + kırılım; IK-1…IK-16, IK-84,
> IK-85, IK-135 ve ilgili KK'ler yerinde güncellendi, IK-140…IK-149 ve KK-128…KK-137 eklendi), S-42 (birlikte
> dağıtım) ve S-37 (29,8 yalnız TPAO). Silinen numara yoktur.
>
> 2. tur (2026-11-23): S-44, S-45, S-3, S-4, S-9, S-20, S-38, S-40, S-41 kararları işlendi. IK-11, IK-70, IK-78,
> IK-123, IK-131, IK-135, IK-147 yerinde güncellendi; IK-150…IK-158 ve KK-138…KK-147 eklendi; KK-10, KK-16, KK-55,
> KK-79, KK-119, KK-124, KK-132, KK-134, KK-135 notları güncellendi. Kilit açma ile ilgili bir KK yoktu; kapsam dışı
> işaretlenecek numara çıkmadı. S-39 ve S-43 açıktı (3. turda kapandı). Silinen numara yoktur.
>
> 3. tur (2026-11-23): S-39 ve S-43 kararları işlendi. IK-132 ve KK-120 kapsam dışı bırakılmadı, "düzeltmeden önce
> kullanımın sıfır olduğunun teyidi" olarak yeniden tanımlandı; IK-159…IK-161 ve KK-148, KK-149 eklendi; KK-116,
> KK-117 notları, 0-i kapsamı, Veri etkisi, Uç durumlar ve sonraki işler (Ö-2) güncellendi; TPAO'ya S-46 sorusu ve
> belgenin sonuna "TPAO'ya iletilecek sorular" listesi eklendi. Kullanıcı kararı bekleyen soru kalmadı. Silinen
> numara yoktur.
>
> Dalga 0 tasarım netleştirmesi (2026-11-23, `IS-202611231305` tasarım soruları 4–6): KK-51, KK-117, KK-119 ve
> KK-145'e yerinde netleştirme notu eklendi; KK-150 eklendi (birden çok yeniden hesaplamada Excel izi). İş kuralı
> değişmedi; silinen numara yoktur.
>
> Dalga 0 inceleme netleştirmesi (2026-11-23, `IS-202611231305` 07-inceleme B-2): IK-50 ve KK-51'in kg birimi
> kapsamı S-40 ve S-45 kararlarına göre netleştirildi (yeni tanımda kg yalnız miktar ister; "Adet × kg" ile
> tanımlanmış eski kaynak ve kayıtlar değişmez). Yeni numara ve silinen numara yoktur.

## Amaç

TPAO (upstream petrol ve doğal gaz) GHG envanterini yıllardır Excel'de, kaynak başına çok satırlı
(kuyu, ekipman, sefer, uçuş bacağı) olarak tutuyor ve akredite doğrulayıcıya bu satırları tek tek gösteriyor.
Platform bugün aynı kaynak, tesis ve dönem için yalnız **tek bir toplam değer** saklıyor; Excel yüklemesi de
satırları toplayıp tek kayda indiriyor. Bu yüzden veri hem "Excel'e göre hantal" hem de doğrulanabilir
ayrıntıyı kaybediyor. Ek olarak petrol sektörüne özgü bazı kaynaklar (flare, kaçak emisyonlar 1.4.2,
ham petrol bbl, sondaj atığı) eksik ya da TPAO ortamında görünmüyor ve 5.1'de CO₂e hesaplanmıyor.
İş Birimi incelemesi ayrıca TPAO'ya özel petrol-gaz faktörlerinde **yanlış sayı üreten hatalar** buldu
(D-1, D-2, D-5, D-6); bunlar doğrulayıcının ilk bakacağı yer olduğu için Dalga 0'a alındı.
Bu iş; (1) faktör hatalarının düzeltilmesini ve izli yeniden hesaplamayı, (2) kaynak-tesis-dönem toplamının
altında satır kırılımını saklama ve şablonla toplu yükleme yeteneğini (S-1 kararı), (3) kategoriye özgü eksik alan ve faktörleri, (4) hataları ve
(5) geçmiş yıl karşılaştırmasını tanımlar.

## Mevcut durum

Koddan doğrulanmış hâl (yollar `sustable-backend/src/main/java/io/sustable/api/` ve
`sustable-frontend/platform/carbon/src/` altına göredir).

### Ortak: kayıt yapısı ve Excel

- **Başlık = GHG kaynağı.** Bir GHG kaynağı (`model/EmissionGhgSource`) tek bir faktör zinciri seçer:
  veritabanı → step1 → step2 → step3 → step4 (birim). Kaynaklar isteğe bağlı gruplanır
  (`EmissionGhgSourceGroup`). Kaynak birden çok tesise bağlanabilir.
- **Kayıt = kaynak × tesis × step4 × dönem (yıl ya da ay).** Faaliyet verisi `company_emission`
  satırında `arg0…arg3` olarak tutulur; kalem adı, kuyu, ekipman, sefer gibi bir alt kırılım alanı **yoktur**,
  yalnız serbest `description` vardır. Kaydetmede aynı kaynak/tesis/step4/dönem/ay için mevcut satır
  soft-delete edilip yeniden yaratılır (`.claude/rules/emission-calculator.md`, Değişmezler). Yani aynı
  dönem için ikinci bir kayıt açılamaz.
- **Excel ile kaydetme** (`POST /emission-calculator/ghg-source/import`, `EmissionGhgSourceImportService`,
  roller: ADMIN, USER): şablon kaynak bazlıdır (`POST /emission-ghg-source/template`; sütunlar: tesis kodu,
  tesis adı, tier, veritabanı, faktör, dönem, arg0–3, açıklama + "Tesisler" sayfası). Satırlar
  **tesis + dönem anahtarına göre gruplanıp argümanları toplanır**, açıklamalar virgülle birleştirilir
  (`getKey()` = `facilityId_period`, satır 245–284). Kilit kontrolü yapılır; **onay akışı, sapma kontrolü ve
  kanıt dosyası atlanır** (bilinen tuzak).
- **Excel ile önizleme** (`POST /emission-calculator/calculate/bulk-excel`, `BulkEmissionCalculateService`,
  yalnız DATA_ENTRY rolleri): kaydetmez; aynı döneme ait satırları yine toplar; yıllık veride dosyada tek
  satıra izin verir (`BULK_CALC_ANNUAL_MULTIPLE_RECORDS`). Kayıt, ardından normal kaydet akışıyla yapılır.
- Ekran: `views/calculate/create/source/activity-data-source-table.tsx` — kaynak satırında "Excel yükle" ve
  "Excel indir"; veri girişçisi iki aşamalı önizleme diyaloğuna gider.
- **S-1 için doğrulanan ayrıntılar** (`EmissionGhgSourceImportService`):
  - Kullanıcının S-1 kararı (aynı kaynak-tesis-dönem satırlarının toplamı tek kayıt) bugünkü toplama davranışıyla
    **aynı yöndedir**; eksik olan, toplanan satırların kırılım olarak saklanmamasıdır (satır adı, satır değeri
    kayboluyor; yalnız açıklamalar virgülle birleşiyor). Aynı tesis-dönemin tekrarı yalnız log'a uyarı olarak
    yazılıyor (satır 184–195), kullanıcıya gösterilmiyor.
  - Faktör zinciri (veritabanı, step1–step4) **kaynaktan** alınır; bir dosyadaki tüm satırlar aynı faktörle
    hesaplanır, satır başına faktör seçilemez (satır 241–248).
  - **Hata:** argümanlar ayrı ayrı toplanıyor (satır 255–281), ortak formül ise argümanları **çarpıyor**
    (`ICorporateEmissionCalculateService` satır 218–228). Tek argümanlı ve kütle dengesi (`STOK_`, toplama/çıkarma)
    formüllerinde sonuç doğru; çok argümanlı formüllerde (ör. 5.1 IPCC yakıt kayıtları "Adet × kg") yanlış:
    3 adet × 10 kg ve 1 adet × 50 kg satırları 80 kg yerine 4 × 60 = 240 kg olarak hesaplanıyor. Satırlar
    saklanmadığı için geçmişte bu yolla yüklenmiş kayıtlar sonradan ayırt edilemez. Kullanıcı kararıyla (S-45)
    geçmiş kayıtlara dokunulmaz; hata yalnız bu işten sonraki yüklemelerde düzelir (IK-150).
- **Sonuç:** "Tek veri girişi" şikâyeti doğrudur. Bugün tek geçici çözüm, her kuyuyu/ekipmanı ayrı **tesis**
  olarak tanımlamaktır (import tesis bazında ayrı kayıt tutar); bu tesis kavramını bozar.
- Faktör verisi backend'de CSV + veri migration'ı (`init/migration/migrations/**`, `data_init_history`)
  ile yüklenir. Faktör tabloları **şirkete göre ayrılmaz**; her eklenen faktör tüm müşterilere görünür.
  Kullanıcı kararıyla (S-9) bu davranış TPAO faktörleri için de korunur; görünürlük kısıtı eklenmez (IK-153).
  Admin panelindeki faktör ekranı (`/admin/emission-factor`, ROLE_ADMIN_ROOT) salt okunurdur.

### GWP ve yeniden hesaplama (D-4, D-15 için doğrulandı)

- Platform genelinde CH₄ GWP'si 27,0'dır (`init/GwpConstantInitializer`, satır 29). Ancak birim kimliğinde
  `_GWP_2980_` geçen kayıtlarda hesap motoru CH₄ GWP'sini **29,8**'e çeker
  (`ICorporateEmissionCalculateService.calculateTotalEmission`, satır 301–302; commit `44f0303d`, `tpao` ve
  `develmaster`'da var). TPAO flare ve petrol sektörü kaçak birimlerinin tümü bu eki taşır. Yani D-4'ün
  "platform tek CH₄ GWP'si uyguluyor" tespiti **TPAO petrol-gaz kaynakları için geçerli değil**. Kullanıcı
  kararıyla (S-37, kapandı) 29,8 yalnız TPAO için uygulanır; platform genelindeki diğer fosil metan kaynakları
  27,0'da kalır ve ayrı iş açılmaz.
- Kullanılan GWP değeri her emisyon kaydında anlık görüntü olarak saklanır (`Emission.gwpCh4`, `gwpN2o`).
- Yeniden hesaplama işi (`/emission-recalculation`, `service/calculator/recalculation/**`) şirket-yıl ve
  kategori bazında çalışır; her kayıt için **önceki ve yeni toplam, önceki ve yeni faktör kimliği, önceki ve
  yeni CH₄/N₂O GWP'si, WTT önceki/yeni** değerlerini, isteyen kullanıcıyı ve zamanları saklar
  (`EmissionRecalculationItem`, `EmissionRecalculationRequest`). **Neden** alanı yoktur; iz doğrulama
  Excel'inde görünmez. Kilitli (CARBON) şirket-yılı için iş açılamaz (`EmissionRecalculationRequestService`
  satır 104); çalışırken kilitlenirse o yıl atlanır. D-15'in "satır yerinde güncelleniyor, iz yok" tespiti
  kısmen geçerlidir: değer izi var, neden ve görünürlük yok.

### TPAO ortamı ve faktörleri (T-3, T-5, T-13 için kritik)

- TPAO'ya ayrılmış dağıtım dalları var: backend `tpao` (son commit 2026-11-06), frontend `tpao`
  (`config/tpao/{prod,test}`).
- Kullanıcı bilgisi (S-20): TPAO ortamı şu an geliştirme aşamasındadır ve 1–2 haftada bir güncelleme geçilir.
  Yani 0-a ayrı bir acil dağıtım değildir; düzenli güncelleme döngüsüne bağlanır (İş planı, Dalga 0 sırası).
- TPAO'ya özel faktör commit'i `3ed7da0a` ("tpao yeni emisyon kayıtları", 2026-11-07) `develmaster`,
  `test` ve `prod`'da var, **`tpao` dalında yok** (`git merge-base --is-ancestor` ile doğrulandı). Bu commit
  şunları getiriyor:
  - 1.4 altında IPCC 2006 veritabanında petrol sektörü kaçak emisyon kaynakları: "İletim (Boru) Hattından
    Kaynaklanan Kaçak Emisyonlar", "Karada Üretim Faaliyetleri" (ham petrol bbl, doğal gaz m3),
    "Depolama Tankı Kaçak Emisyonları" (`sizinti_tpao_2.csv`, step1 `TPAO_FE_*`).
  - Bu kaynakların doğru hesaplayıcıya yönlenmesi (`FugitiveEmissionCalculateService`: `TPAO_` ile başlayan
    step1 → genel formül). Bu düzeltme olmadan kaynaklar soğutucu gaz formülüyle hesaplanır.
  - 4.1 altında CUSTOM_TIER1 veritabanında "Yakıt › Ham Petrol" (bbl, 470 kgCO₂e/bbl, eşdeğer faktör)
    (`purchase_goods_tpao.csv`).
  - Sabit yanmada doğal gaz (sm3), propan, benzin, motorin için IPCC kayıtları (`sabit_yanma_tpao_2.csv`).
- **Dikkat:** `3ed7da0a` olduğu gibi TPAO ortamına taşınırsa D-5 ve D-6'daki hatalı faktörler (ref1, 470) de
  TPAO'ya gider. Dağıtım faktör düzeltmeleriyle birlikte yapılır (S-42, kullanıcı kararı: "Birlikte").
- Flare faktörleri (`15179f6b`, 2026-11-03) `tpao` dalında **var**.
- **Flare satırları (D-1, D-2 teyit):** `sabit_yanma_tpao.csv` satır 2 "Flare Tüketimi Ham Petrol": CO₂ 0,056;
  CH₄ 0,000034; N₂O 0,00000088; birim "kg/Tj"; dönüşüm 0,158987 (bbl→m³); başlatıcıda çarpan 1'e sabitleniyor
  (`StationaryDataInitializer.init_tpao`, satır 275). Satır 3 "Flare Tüketimi Doğal Gaz": **CO₂ 0,000001;
  CH₄ 0,0016** (yer değiştirmiş); birim "kg/Tj". Adım etiketleri "Default" ve "bbl › bbl".
- **Petrol sektörü kaçak satırları (D-5 teyit ve ek):** referans sütunu her satırda "ref1". Karada üretim
  ham petrol CH₄ 0,5173 kg/bbl (dönüşüm 0,45, anlamı belirsiz); doğal gaz CH₄ 0,000911, birim "kg/bbl" (faaliyet
  m3); depolama tankı CH₄ 0,886 kg/bbl. **Ek bulgu:** "İletim hattı › Ham Petrol" satırında faktör CO₂e
  sütununda (0,48) ama eşdeğer işareti `false`, birim "tCO2e/MWh", üç argüman (satılan miktar, yoğunluk kg/m3,
  hat uzunluğu km) ve dönüşüm 0,0129 var; bu satır da D-5 kapsamında düzeltilmelidir. Aynı CSV'nin bir kopyası
  `stationaryEmission/` klasöründe de duruyor.
- **Ham petrol faktörleri (D-6 teyit):** 470 kgCO₂e/bbl kaydının referansı "How green is my oil? … CO₂-EOR"
  makalesi; birim etiketi "bll". IPCC ham petrol yanma faktörü (73.300 kg CO₂/TJ, CH₄ 3, N₂O 0,6 kg/TJ, kg
  biriminde, "Adet × kg") **hem "5.1 – Ürün Kullanım Aşaması › Yakıt"** (`useOfProductEmission/ipcc_2006.csv`)
  **hem "5.1 – Satılan Ürünlerin İşlenmesi › Yakıt"** (`processingOfSoldProducts/ipcc_2006.csv`) altında var.
  Yani D-6'nın istediği "yanma faktörünü Kullanım Aşaması'na taşıma" gerekmiyor; orada zaten var, eksik olan bbl
  girişidir. İki alt kategori ekranda adlarıyla ayrışıyor (`EmissionCategory`: "5.1 - Ürün Kullanım Aşaması",
  "5.1 - Satılan Ürünlerin İşlenmesi").
- **US EPA harcama bazlı faktörler (D-12 teyit):** argüman "Satın Alma Fiyatı ($)" (`PURCHASER_PRICE_USD`),
  faktör birimi "kg CO2e/2022 USD, purchaser price", referans "SupplyChainGHGEmissionFactors_v1.3.0". Platform
  **TL→USD dönüşümü yapmaz**; kullanıcı USD girer. Kur, faktör yılı ve seri kayıtta tutulmaz.
- **Soğutucu dolum (D-8.3 için):** 1.4 soğutucu kaynaklarında step3 "Dolum Yapılmış" (dolum yapılan gaz
  miktarı, kg) ve "Dolum Yapılmamış" (toplam cihaz kapasitesi, kg) seçenekleri var; "ilk dolum" ayrımı yok.

### Kalem bazında

| T | Bugün ne var (koddan) | Boşluk | Büyüklük | Depo |
|---|---|---|---|---|
| T-1 Doğal gaz üst ısıl değer | Sabit yanma formunda (`components/emission-form/forms/direct-emissions/stationary-combustion.tsx`) yalnız **Tier 3** kaynaklarda NKD (net/alt ısıl değer) ve yoğunluk girilebiliyor; değer hesaplamadaki tüm dönemlere aynen uygulanıyor (`calculate-form/index.tsx` 140–157). Tier 1/2'de faktör tablosundaki sabit NKD kullanılıyor. Excel yüklemesinde ısıl değer sütunu yok. **Üst ısıl değer (GCV)** kavramı yok. | GCV girişi, GCV→NCV dönüşümü, birim ve referans koşulu, dönem bazında değer, Excel sütunu, Tier 1/2'de de kullanılabilirlik (D-7) | M | backend, carbon |
| T-2 Motorin, çok kuyu | Motorin 1.1 kaynağı tanımlanabiliyor. Excel ile yüklemede aynı tesis + dönemdeki kuyu satırları **toplanıyor**; kuyu adı yalnız birleştirilmiş açıklamada kalıyor. | Y-1 (toplam kayıt altında kuyu kırılımı + satır adı + kırılım listesi) | Y-1'e bağlı; Y-1 sonrası S | backend, carbon |
| T-3 Flare | 1.1 › IPCC 2006 › "Enerji Sektörü" altında "Flare Tüketimi Ham Petrol" (bbl) ve "Flare Tüketimi Doğal Gaz" (m3) var. Faktörler IPCC Tablo 4.2.5'in **üretim hacmi bazlı** Tier 1 değerleri; ad ise "tüketim" diyerek yakılan hacmi girmeye yönlendiriyor (D-2). Doğal gaz satırında CO₂ ile CH₄ yer değiştirmiş (D-1). Etiketler bozuk ("Default", "bbl › bbl", "kg/Tj"). Yakılan hacim bazlı yöntem yok (D-3). | Faktör düzeltmesi, doğru adlandırma, hacim bazlı yöntem, bileşim bazlı yöntem, izli yeniden hesaplama | S (düzeltme) / S (hacim bazlı varsayılan) / M (bileşim bazlı) | backend (veri), carbon |
| T-4 Soğutucu kaçak, çok kayıt | 1.4 soğutucu kaynaklar gaz türü bazında tanımlı (`fugitive-emission.tsx`: cihaz tipi › gaz türü › dolum durumu). Excel satırları aynı tesis + dönemde toplanıyor. | Y-1; kırılım satır adı olarak ekipman/envanter no; servis dolumu notu (D-8) | Y-1'e bağlı; Y-1 sonrası S | backend, carbon |
| T-5 1.4.2 petrol sektörü ekranları | Petrol sektörü kaçak kaynakları kodda var (`3ed7da0a`) ama **TPAO dalında yok** → demo büyük olasılıkla `test`/`prod` üzerindeydi. Platformda "1.4.2" diye alt kategori numarası yok. Form adım etiketleri soğutucuya göre. Faktörler referanssız ("ref1"), birimleri tutarsız, CO₂ bileşeni yok (D-5). Bu kaynaklar ortak IPCC veritabanında olduğu için **tüm müşterilere** görünür. | TPAO ortamının güncellenmesi, faktörlerin kaynaklı düzeltilmesi, etiketler (S-9 kararı: tüm müşterilere görünür kalır, görünürlük kısıtı yok) | S (TPAO kaynağı gelirse) | backend (veri, dağıtım), carbon |
| T-6 3.1 Yukarı yönlü taşımacılık | Form: ulaşım türü › taşıt türü › doluluk/girdi › birim (`forms/transportation.tsx`). DEFRA kayıtlarında tek argüman "ton x km". Farklı ulaşım türleri ayrı kaynak olarak tanımlanabildiği için gemi/kara/hava zaten bağımsız hesaplanabiliyor. Ancak bir kaynak altında sefer bazında ton-km tutulamıyor; tek toplam giriliyor. Ton ve km ayrı girilemiyor. | Y-1 (sefer = kalem); ton ve km ayrı sütun → sistem ton-km hesaplar | M | backend, carbon |
| T-7 3.2 Aşağı yönlü taşımacılık | 3.1 ile aynı yapı (tek "ton x km"). Taşınan ürün için litre→ton dönüşümü yok. | Y-1; ton ve km ayrı; litre/bbl girişinde yoğunlukla tona çevirme; yoğunluk kaynağı (D-11) | M | backend, carbon |
| T-8 3.3 İşe gidiş geliş | DEFRA kayıtları "km" ya da "yolcu x km" tek argümanlı; uzaktan çalışma "saat". Gün sayısı, güzergâh, vardiya alanı yok; toplam km kullanıcı tarafından dışarıda hesaplanıyor. | Bireysel ve servis hesap tipleri (D-9), Y-1 ile güzergâh bazında kalem | M | backend, carbon |
| T-9 3.5 İş seyahati (uçuş) | Havayolu DEFRA kayıtlarında argüman "yolcu x km". Aktarmalı uçuş yalnız ayrı **ICAO hesaplayıcısında** var (en fazla 3 varış, `IcaoSummaryReq`); bu hesaplayıcı envantere kaydetmiyor, yalnız CO₂ veriyor ve sol menüde **kapalı** (`config/navigation.tsx`). Excel satırları toplanıyor. | Bacaklı seyahat kaydı, kabin sınıfı, RF kararı, mesafe tanımı (D-10), Y-1 | L | backend, carbon |
| T-10 3.5 Konaklama | "Oda sayısı x gece sayısı" tek argüman. Kayıt kopyalama özelliği yok. Kayıt güncelleme: kullanıcı aynı dönemi yeniden kaydederek üzerine yazabiliyor; ayrıca yalnız ADMIN için `POST /calculate/admin-update` var. | Bir kaydı seçilen tesislere kopyalama, kopyayı düzenleme, "düzenlenmedi" işareti (Ö-8) | M | backend, carbon |
| T-11 4.1/4.2/4.5 faaliyet kodu | US EPA (NAICS tabanlı) faaliyetler 4.1, 4.2, 4.5'te var (ör. NAICS 325998, `us_epa_2023.csv`). **NAICS kodu veride saklanmıyor**; kullanıcı yalnız adla arayabiliyor. Harcama USD giriliyor; kur, dolar yılı ve seri kayıtta yok (D-12). | Kodla arama/seçme, faktör meta verisinin görünmesi, isteğe bağlı TL girişi | S–M | backend (veri), carbon |
| T-12 4.3 Atık türleri | 4.3 DEFRA atık türleri: inşaat, elektrik, metal, plastik, kâğıt, evsel/organik/endüstriyel, diğer, atık su + atık taşımacılığı. **Sondaj atığı ve tank dibi çamuru yok.** Admin panelinden faktör eklenemiyor. | Yeni atık türleri, bertaraf yöntemleri, referanslı Tier 3 / bileşim formülü, yerinde arıtım ayrımı (D-13) | M | backend (veri), carbon |
| T-13 5.1 Ham petrol bbl, CO₂e yok | IPCC ham petrol yanma faktörü 5.1'in **iki** alt kategorisinde de (Kullanım Aşaması ve Satılan Ürünlerin İşlenmesi) **kg** biriminde ve iki argümanla ("Adet" × "kg") tanımlı. bbl'li 470 kgCO₂e/bbl faktörü ise 4.1 altında; yaşam döngüsü (CO₂-EOR) değeri olduğu için hiçbir yerde kullanılmamalı (D-6); TPAO dalında yok. CO₂e'nin oluşmamasının olası nedenleri (yeniden üretilmeli): (1) TPAO ortamında bbl faktörünün bulunmaması; (2) "Adet" alanının 0/boş girilmesi (frontend `arg1…arg3` zorunluluğunu fiilen uygulamıyor: `schema.shape(...)` sonucu atanmıyor, `calculate-form/index.tsx` 161–163); (3) kullanıcının bbl'li kaydı 5.1'de bulamaması. | bbl girişi, doğru alt kategori (Kat. 11 yanma / Kat. 10 rafinaj), "Adet"in kaldırılması, 470'in kaldırılması | S (hata) + S (bbl) | backend, carbon |
| T-14 Geçmiş yıl karşılaştırma | `/emission/history` (`EmissionHistory`: şirket, **kategori**, dönem, toplam CO₂e) ve ekranı (`custom-inventory/emission-history`) var; **sol menüde kapalı**. `/emission/history/save` uç noktasında **şirket erişim kontrolü yok** (yalnız `USER_ROLES`). Kapsam düzeyinde (1/2/3) giriş yok. | Kapsam düzeyinde geçmiş toplam, karşılaştırılabilirlik meta verisi, baz yıl kuralı (D-14), karşılaştırma görünümü, yetki açığının kapatılması | M | backend, carbon |

## Kullanıcılar ve roller

| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| ROLE_ADMIN (ORGANIZATION / COMPANY) | Kaynak tanımlar, kalem girer, Excel yükler, kopyalar, geçmiş toplam girer, kayıt düzeltir | Şirket erişimi (`hasAccessCompany`) ve tesis erişimi zorunlu |
| ROLE_USER_COMPANY | Admin ile aynı veri girişi; kaynak tanımlama | ROLE_USER_ORGANIZATION şirket verisini yalnız okur (`USER_ROLES` kasıtlı olarak dışarıda bırakır) |
| ROLE_DATA_ENTRY (ORGANIZATION / COMPANY) | Yalnız izinli kaynak ve tesislerde kalem girer, Excel yükler | Kaynak izni `CompanyRoleGhgSource` (varsayılan ret); onay akışı açıksa kayıtlar bekleyen onaya düşer; dönem başına kanıt dosyası (≥10 KB) |
| ROLE_AUDITOR | Kalemleri, kalem listesini, karşılaştırmayı ve yeniden hesaplama izini görür | Yazamaz |
| ROLE_ADMIN_ROOT (admin paneli) | Faktörleri görür/dışa aktarır; yeniden hesaplama işini başlatır | Faktör ekleme/düzeltme bugün yalnız backend veri migration'ıyla |

Veri kilidi: CARBON kilidi (`DataLockService.validateNotLocked`, `@CheckDataLock(category = "CARBON")`)
kilitli şirket-yılına yazmayı engeller; yeniden hesaplama işi çalışırken de (`ERR446`). Yeniden hesaplama
işi kilitli şirket-yılı için açılamaz.

## İş kuralları

### Yatay yetenek Y-1: toplam kayıt, satır kırılımı ve şablonla toplu yükleme (S-1 kararı)

> **Terimler (S-1 kararından sonra):** **Kayıt** = bir kaynak × tesis × dönem için tek toplam faaliyet verisi ve
> onun emisyonu (envanter, rapor ve toplamlar bunu okur). **Kalem** = kaydın **kırılım satırı** (kuyu, ekipman,
> sefer, güzergâh, uçuş bacağı); adı, değerleri ve izi saklanır, ekranda ve doğrulama Excel'inde görünür.
> Belgenin geri kalanında "kalem" bu anlamdadır.

- **IK-1:** Bir GHG kaynağı altında aynı tesis ve aynı dönem için tek kayıt tutulur. (S-1)
- **IK-2:** Aynı Excel dosyasında aynı kaynak, tesis ve döneme ait satırlar tek kayıtta toplanır. (S-1)
- **IK-3:** Her kalem kullanıcının yazdığı bir kalem adı taşır (ör. kuyu adı, ekipman/envanter no, sefer no, güzergâh).
- **IK-4:** Kalem adı aynı kayıt (kaynak, tesis, dönem) içinde tekildir.
- **IK-5:** Kaydın emisyonu, kaydın toplam faaliyet verisi üzerinden kaynağın faktörüyle bir kez hesaplanır. (S-1; D-8: belirsizlik IK-84'e göre, kütle dengesi IK-85/IK-86'ya göre)
- **IK-6:** Kaydın toplam faaliyet verisi, kalemlerinin faaliyet miktarlarının toplamıdır. (S-1, D-8)
- **IK-7:** Kaynak bazlı Excel şablonu, kaynağın argüman sütunlarına ek olarak kalem adı sütununu içerir.
- **IK-8:** Excel yüklemesi bütün ya da hiç çalışır: tek satır hatalıysa hiçbir satır kaydedilmez.
- **IK-9:** Hatalı Excel yüklemesinde her hatalı satır, satır numarası ve nedeniyle kullanıcıya listelenir.
- **IK-10:** Excel'den gelen kayıtlar elle girilen kayıtlarla aynı kontrollerden geçer (veri kilidi, kaynak/tesis izni, onay akışı, sapma kontrolü, kanıt dosyası).
- **IK-11:** Aynı kaynak-tesis-dönem için ikinci bir Excel yüklemesi, o kaydın toplamının ve bütün kalemlerinin yerine geçer; dosyada yer almayan tesis-dönem kayıtları değişmez. (S-44 kararı) Yerine geçilen kalemler ve önceki toplam IK-135'e göre soft-delete edilir. (Ö-1)
- **IK-12:** Kalemler kaydın altında kalem adıyla ayrı satırlar hâlinde listelenir.
- **IK-13:** Kalem listesi dönem ve kalem adına göre filtrelenebilir.
- **IK-14:** Tek bir kalem düzenlenebilir ya da silinebilir; diğer kalemler değişmez.
- **IK-15:** Doğrulama amacıyla dışa aktarılan kayıt Excel'inde her kalem ayrı satırdır ve ait olduğu kaydın toplamıyla mutabakatı gösterilir.
- **IK-16:** Bu işten önce girilmiş kayıtlar tek kalemli kayıt sayılır; toplamları değişmez.
- **IK-17:** Y-1 ilk dalgada 1.1, 1.4, 3.1, 3.2, 3.3 ve 3.5 kategorilerinde açılır (diğerleri sonraki alt işlerde).
- **IK-84 (D-8):** Kaydın belirsizliği kayıt düzeyinde hesaplanır; kalem sayısı belirsizliği değiştirmez ve faktör belirsizliği kayda bir kez uygulanır. (S-1)
- **IK-85 (D-8):** Kütle dengesi (`STOK_`) formüllü kaynakta net değeri negatif çıkan bir kalem uyarıyla kabul edilir ve kayıt toplamına negatif değeriyle girer (sıfıra kırpılmaz). (S-1)
- **IK-86 (D-8):** Kütle dengesi formüllü kaynakta kaydın toplamı negatifse kayıt reddedilir.
- **IK-87 (D-8):** Soğutucu kaleminde girilen dolum miktarı yalnız servis amaçlı yeniden dolumdur; yeni ekipmanın ilk dolumu emisyon olarak girilmez ve bu not form ile şablonda gösterilir.
- **IK-133 (Ö-1):** Her kalemde isteğe bağlı belge referansı (fatura no, sayaç/ölçer no, sefer belgesi) girilebilir.
- **IK-134 (Ö-1):** Her kalemde isteğe bağlı veri kalitesi göstergesi (ölçüm / hesap / tahmin) seçilebilir.
- **IK-135 (Ö-1):** Yeniden yüklemeyle ya da silmeyle kaldırılan kalemler ve yerine geçilen kayıt toplamı fiziksel olarak silinmez, soft-delete edilir (deponun soft-delete kuralı: silinmiş işaretli satır sorgulara ve envanter toplamlarına girmez); "kaldırıldı" durumu, tarihi ve kaldıran kullanıcıyla izlenebilir kalır. (S-1, S-44)
- **IK-139 (Ö-11):** Başarılı Excel yüklemesinin sonunda kaynak ve tesis bazında satır sayısı, oluşan kayıt sayısı, toplam faaliyet verisi ve toplam tCO₂e içeren bir mutabakat özeti gösterilir. (S-1)
- **IK-140 (S-1):** Toplanan her Excel satırı, ait olduğu kaydın kalemi olarak ayrıca saklanır.
- **IK-141 (S-1):** Kalemin faaliyet miktarı önce kalemin kendi değerleriyle bulunur (argümanların çarpımı, ton × km, litre × yoğunluk, yolcu × km, gün × km); argümanlar kalemler arasında ayrı ayrı toplanıp sonra çarpılmaz.
- **IK-142 (S-1):** Bir kaydın bütün kalemleri kaynağın tek faktörüyle hesaplanır; farklı faktör gerektiren veri (farklı yakıt, gaz türü, ulaşım/taşıt türü, uçuş mesafe ya da kabin sınıfı) kendi kaynağına girilir.
- **IK-143 (S-1):** Kalemin emisyon payı, kalemin faaliyet miktarının kayıt toplamındaki oranıyla bilgi amaçlı gösterilir; raporlanan emisyon kaydın emisyonudur.
- **IK-144 (S-1):** Bir kaydın son kalemi silindiğinde kayıt da kaldırılır.
- **IK-145 (S-1):** Bir kalem eklendiğinde, düzenlendiğinde ya da silindiğinde kaydın toplamı ve emisyonu yeniden hesaplanır.
- **IK-146 (S-1):** Kalem değişikliği, kayıt değişikliğiyle aynı kontrollerden (kilit, kaynak/tesis izni, onay akışı, sapma kontrolü) geçer.
- **IK-147 (S-1):** Birden çok kalemi olan bir kaydın toplamı formdan doğrudan değiştirilemez; değişiklik kalem üzerinden yapılır. (varsayım: S-44 yanıtı yalnız yeniden yüklemeyi kapsadı; formdan değiştirme kısmı analist önerisi olarak durur)
- **IK-148 (S-1):** Formdan girilen yeni kayıt tek kalemli kayıt sayılır.
- **IK-149 (S-1, T-9):** Bir seyahatin bacakları farklı faktör gerektirdiğinde her bacak kendi faktörünün kaydına kalem olarak girer ve bacaklar seyahat numarasıyla birbirine bağlı kalır.
- **IK-150 (S-45):** Bu işten önce Excel ile yüklenmiş kayıtların değerleri taranmaz, düzeltilmez ve argüman toplama hatası nedeniyle yeniden hesaplanmaz; IK-141 yalnız bu işten sonraki yüklemelerde uygulanır.
- **IK-151 (S-3):** Onay akışı açıkken kayıt, kalemleriyle birlikte tek onay talebi olarak dönem bazında onaylanır ya da reddedilir; kalem kalem onay yoktur.
- **IK-152 (S-4):** Veri girişçisinden kanıt dosyası kayıt (dönem) başına istenir; kalem başına kanıt dosyası istenmez.

#### Hesap toplam üzerinden mi, kalem üzerinden mi (S-1 incelemesi)

- **Kural:** emisyon kaydın toplamı üzerinden bir kez hesaplanır (IK-5); toplam, kalemlerin önceden bulunmuş
  faaliyet miktarlarının toplamıdır (IK-6, IK-141).
- **Aynı faktörde eşdeğerlik:** tek argümanlı doğrusal formüllerde (miktar × faktör) "toplam × faktör" ile
  "kalem emisyonlarının toplamı" aynı sonucu verir (KK-2). Kütle dengesi (`STOK_`, toplama/çıkarma) da doğrusaldır;
  negatif kalem toplamda doğal olarak dengelenir, yalnız kayıt toplamı negatifse ret (IK-85, IK-86).
- **Eşdeğer olmayan durum 1 — çok argümanlı formül:** argümanlar çarpıldığı için kalem miktarı önce kalemde
  bulunmalıdır (IK-141, KK-128). Bugünkü Excel yüklemesi bunu yapmıyor (Mevcut durum, S-45). Taşıma (ton × km),
  işe gidiş (kişi × gün × km × 2) ve uçuş (yolcu × km) da bu kurala tabidir (KK-32).
- **Eşdeğer olmayan durum 2 — farklı faktör:** kaynak tek faktör zinciri seçtiği için farklı faktörlü satır aynı
  kayda giremez (IK-142, KK-129). Bugün de satır başına faktör seçilemiyor; davranış değişmiyor, yalnız hata
  mesajı netleşiyor. Doğal istisna uçuş bacaklarıdır: bacaklar mesafe/kabin sınıfına göre ayrı kayıtlara girer,
  seyahat numarasıyla bağlı kalır (IK-149, KK-136).
- **Kalem düzeyinde değişen hesap parametresi:** yoğunluk (T-7) kalemde uygulanır (IK-31, IK-141). Doğal gaz
  ısıl değeri (T-1) dönem düzeyindedir (IK-18), yani kayıt düzeyinde uygulanır; kalem başına farklı ısıl değer
  bu işin kapsamında değildir.
- **Toplam üzerinden hesabın getirisi:** sapma kontrolü, WTT, onay akışı, kanıt dosyası ve veri kilidi bugünkü gibi
  kayıt (dönem) düzeyinde kalır; S-3 ve S-4 kararlarıyla onay ve kanıt dosyası dönem bazındadır (IK-151, IK-152).

#### S-1 kararı ve TPAO talepleri

| TPAO talebi | Model nasıl karşılıyor | Dayanak |
|---|---|---|
| T-2: motorin altında çok kuyulu Excel yüklemesi, **kuyu adıyla ayrı görüntüleme** | Kuyu satırları tek kayıtta toplanır, her kuyu kalem olarak adıyla saklanır; kayıt açıldığında kuyular ayrı satırlarda listelenir, filtrelenir, emisyon payı görünür, doğrulama Excel'inde ayrı satırdır | IK-2, IK-3, IK-12, IK-13, IK-15, IK-140, IK-143 · KK-1, KK-11, KK-20, KK-130 |
| T-4: aynı gaz türünde Excel ile çok kayıt, **envanter doğrulaması için her verinin ayrı kaydı** | Her ekipmanın dolumu kendi envanter no'suyla kalem olarak saklanır; kalem adı tekildir, belge referansı ve veri kalitesi taşır, tek tek düzeltilir/silinir, kaldırılanlar izlenir; doğrulama Excel'inde her kalem ayrı satırdır ve kayıt toplamıyla mutabakat verir | IK-3, IK-4, IK-14, IK-15, IK-133, IK-134, IK-135, IK-140 · KK-3, KK-12, KK-14, KK-21, KK-122, KK-124 |

Fark ve kalan risk: TPAO notunda gerekçe "envanter kayıtları ile doğrulama yapıldığından verilerin toplu olarak
girilmesi doğrulama sürecini zorlaştırabilecektir" (`ek-tpao-notlar.txt`, T-4). Yani amaç her verinin
doğrulayıcıya ayrı gösterilebilmesidir. Model bunu kalem düzeyinde saklama, iz, belge referansı ve kayıt
toplamıyla mutabakatla karşılar; hesap, envanter ve raporlar ise kayıt toplamını okur. TPAO'nun ISO raporunda
ya da analiz panolarında kuyu/ekipman bazında ayrı emisyon kaydı görmek isteyip istemediği teyit edilmelidir
(S-14'e eklendi).

### Faktör düzeltmeleri ve yeniden hesaplama izi (Dalga 0)

Flare (T-3):
- **IK-22 (T-3):** Flare faaliyetleri 1.1 altında adında "Flare" ve yöntem adı (üretim bazlı / yakılan hacim bazlı) geçen seçenekler olarak listelenir. (D-2, D-3)
- **IK-23 (T-3):** Üretim bazlı Tier 1 flare seçeneklerinin argüman adı "Ham petrol üretim miktarı (bbl)" ve "Doğal gaz üretim miktarı (m³)" olur; adım ve birim etiketleri anlamlıdır ("bbl › bbl", "Default", "kg/Tj" görünmez). (D-2)
- **IK-24 (T-3):** Flare faktörlerinin CO₂, CH₄ ve N₂O değerleri IPCC tablosundaki doğru gaz sütunlarından alınır. (D-1)
- **IK-63 (T-3):** Üretim bazlı flare faktörlerinin birimi tablonun ölçü birimine uyar ve bbl girişi 1 bbl = 0,158987 m³ ile dönüştürülür. (D-2)
- **IK-64 (T-3):** Flare faktörünün referansında kullanılan IPCC tablosu (4.2.4 ya da 4.2.5) ve aralıktan seçilen değer gerekçesiyle yazılır. (D-2; tablo seçimi S-22)
- **IK-65 (T-3):** Flare için yakılan gaz hacmi bazlı yöntem, IPCC varsayılan faktörüyle (m³ yakılan gaz başına 2,0 kg CO₂, 0,012 kg CH₄, 0,000023 kg N₂O) seçilebilir. (D-3)
- **IK-66 (T-3):** Üretim bazlı flare seçeneğinde "yakılan hacim biliniyorsa hacim bazlı yöntemi kullanın" uyarısı gösterilir. (D-3)
- **IK-67 (T-3):** Flare için bileşim bazlı yöntemde kullanıcı gaz bileşimini (% mol) ve yanma verimini (varsayılan 0,98) girer; CO₂ ve CH₄ bileşimden hesaplanır. (D-3; formül teyidi S-28)
- **IK-68 (T-3):** Flare kaynak tanımında "flare'e giden gaz 1.1 doğal gaz tüketiminde ayrıca sayılmamalıdır" uyarısı gösterilir. (D-3)
- **IK-69 (T-3):** Flare kayıtlarında yakılan gaz hacmi (m³) faaliyet verisi olarak saklanır ve dışa aktarılır. (Ö-3)

Metan GWP'si:
- **IK-70:** Petrol-gaz kaynaklı metanda (flare, petrol sektörü kaçak) CH₄ GWP'si 29,8 (AR6 fosil) uygulanır. Bugün `_GWP_2980_` kimlikli birimlerde zaten uygulanıyor; düzeltilen ve yeni eklenen petrol-gaz faktörleri de bu kurala uyar. 29,8 yalnız TPAO için eklenen bu petrol-gaz birimlerinde uygulanır (mevcut `_GWP_2980_` yapısı); platformun diğer fosil metan kaynaklarında 27,0 değişmez (S-37 kararı). Bu birimler ortak veritabanında olduğundan başka bir müşteri seçerse o da 29,8 ile hesaplanır; S-9 kararıyla bu birimler tüm müşterilere görünür (IK-153). (D-4)

Petrol sektörü kaçak emisyonları (T-5):
- **IK-25 (T-5):** Petrol sektörü kaçak emisyon kaynakları (iletim hattı, karada üretim, depolama tankı) TPAO ortamında 1.4 altında seçilebilir.
- **IK-26 (T-5):** Petrol sektörü kaçak emisyon kaynaklarında form adım etiketleri soğutucu terimleri yerine faaliyet terimleriyle gösterilir.
- **IK-153 (S-9):** TPAO için eklenen faktörler (flare, petrol sektörü kaçak, ham petrol bbl, sondaj atığı ve tank dibi çamuru dahil) tüm müşterilerin kaynak tanımında görünür; şirkete özel görünürlük kısıtı uygulanmaz.
- **IK-71 (T-5):** Petrol sektörü kaçak emisyon faktörleri yer tutucu ("ref1") değil, gerçek kaynak referansıyla tanımlanır. (D-5; kaynak S-30)
- **IK-72 (T-5):** Petrol sektörü kaçak faktörlerinin birim etiketi faaliyet birimiyle tutarlıdır (m³ faaliyet için hacim başına, bbl faaliyet için bbl başına). (D-5)
- **IK-73 (T-5):** Kaynakta CO₂ bileşeni varsa faktörde CO₂ de tanımlanır; yoksa nedeni faktör referansında yazılır. (D-5)
- **IK-74 (T-5):** Petrol sektörü kaçak kaynaklarında faktörün referansı ve birimi kaynak tanımında kullanıcıya gösterilir. (D-5)

Ham petrol, 5.1 (T-13):
- **IK-48 (T-13):** 5.1'de ham petrol miktarı varil (bbl) cinsinden girilebilir.
- **IK-49 (T-13):** Ham petrolün son kullanımdaki yanma emisyonu "5.1 – Ürün Kullanım Aşaması"nda IPCC yanma faktörüyle hesaplanır ve CO₂e sıfırdan büyüktür. (D-6)
- **IK-50 (T-13):** 5.1 ham petrol kaydında anlamı belirsiz "Adet" argümanı istenmez. (Dalga 0 inceleme netleştirmesi: kural yeni kaynak tanımına ve tüm birimlere — bbl ve kg — uygulanır; "Adet × kg" ile önceden tanımlanmış kaynaklar ve kayıtları S-40/S-45 gereği değişmez, ayrıntı KK-51.)
- **IK-51 (T-13):** Ham petrolün yanma faktörü "5.1 – Ürün Kullanım Aşaması"nda, rafinaj faktörü "5.1 – Satılan Ürünlerin İşlenmesi"nde bbl girişiyle listelenir. (D-6)
- **IK-75 (T-13):** 470 kgCO₂e/bbl yaşam döngüsü (CO₂-EOR) faktörü hiçbir kategoride seçilemez. (D-6)
- **IK-76 (T-13):** 4.1'deki ham petrol bbl kaydı kaldırılır; bu kaydı kullanan bir kaynak varsa sahibi şirket listelenir ve kaynak kullanıcıyla birlikte doğru 5.1 alt kategorisine taşınır. (D-6)
- **IK-77 (T-13):** "5.1 – Satılan Ürünlerin İşlenmesi"ndeki ham petrol rafinaj faktörü (kgCO₂e / bbl işlenen ham petrol) referansıyla tanımlanır. (D-6; faktör kaynağı S-25)
- **IK-78 (T-13):** "5.1 – Satılan Ürünlerin İşlenmesi"ndeki IPCC 2006 **yanma** faktörleri (ham petrol dahil, "Yakıt" altındaki 88 yakıt kaydının tümü) platform genelinde yeni kaynak tanımında seçilemez. (D-6; S-40 kararı)
- **IK-154 (S-40):** IK-78'de kapatılan faktörleri kullanan mevcut kaynak tanımları ve kayıtları değişmez, yeniden hesaplanmaz ve silinmez; bu kaynaklara yeni dönem verisi girilebilir. (yeni dönem girişi varsayım: karar "yeni tanımda kapat" dediği için kapatma yalnız yeni tanıma uygulanır)
- **IK-79 (T-13):** Ham petrol bbl seçeneklerinin birim etiketi "bbl" olarak yazılır ("bll" gibi hatalı etiket görünmez). (D-6)

Yeniden hesaplama izi:
- **IK-127 (D-15):** Faktör düzeltmesi nedeniyle yeniden hesaplanan her kayıt için önceki değer, yeni değer, önceki ve yeni faktör, tarih ve neden saklanır.
- **IK-128 (D-15):** Yeniden hesaplama izi doğrulama Excel'inde kayıt satırıyla birlikte görünür.
- **IK-129 (D-15):** Etkilenen her şirket-yıl için önceki toplam, yeni toplam, fark ve yüzde fark raporlanır.
- **IK-130 (D-15):** Düzeltme bir şirketin baz yılını etkiliyor ve fark baz yıl yeniden hesaplama eşiğini aşıyorsa kullanıcı uyarılır. (eşik S-24)
- **IK-131 (D-15):** Kilitli (CARBON) şirket-yıllarındaki kayıtlar düzeltme sırasında değişmez ve atlanan şirket-yıllar listelenir. (S-38)
- **IK-155 (S-38):** Kilitli şirket-yıllarındaki hatalı faktörlü kayıtlar için kilit açma, düzeltme talebi ya da şirkete bildirim akışı sunulmaz.
- **IK-132 (D-15):** Flare faktörü düzeltmesi uygulanmadan önce doğal gaz ve ham petrol flare faktörlerini kullanan kayıt sayısı, TPAO ortamı dahil bütün ortamlarda şirket bazında çıkarılarak kullanımın sıfır olduğu teyit edilir. (S-39 kararıyla yeniden tanımlandı; eski tanım "etkilenen şirketler listelenir" idi)
- **IK-159 (S-39):** Flare faktörlerini kullanan kayıt sayısı sıfır olduğunda flare düzeltmesi için yeniden hesaplama çalıştırılmaz.
- **IK-160 (S-39):** Flare faktör düzeltmesi nedeniyle hiçbir müşteriye bilgilendirme yapılmaz.
- **IK-161 (S-39):** IK-132 teyidinde en az bir flare kaydı bulunursa flare düzeltmesi uygulanmadan önce şirket ve kayıt sayısı kullanıcıya iletilir. (S-39 kararı "kullanım yok" varsayımına dayanır; varsayım bozulursa karar yeniden kullanıcıya gider)

### Kategoriye özgü kurallar

Doğal gaz ısıl değer (T-1):
- **IK-18 (T-1):** 1.1 doğal gaz kaynaklarında, tier'dan bağımsız olarak, kullanıcı her dönem için üst ısıl değer (GCV) ya da doğrudan alt ısıl değer (NCV) girebilir. (D-7)
- **IK-19 (T-1):** GCV→NCV dönüşümü faktörün ısıl değer temeline göre uygulanır: faktör NCV bazlıysa GCV oranla NCV'ye çevrilir, GCV bazlıysa dönüşüm uygulanmaz. (D-7)
- **IK-20 (T-1):** Isıl değer girilmezse faktör tablosundaki varsayılan ısıl değer kullanılır.
- **IK-21 (T-1):** Kullanılan ısıl değer, birimi, dönüşüm oranı, referans koşulu ve kaynağı (kullanıcı/varsayılan) kayıtta saklanır ve raporun "hesaplamada kullanılan referanslar" bölümünde görünür. (D-7)
- **IK-80 (T-1):** Varsayılan GCV→NCV oranı 0,9'dur; kullanıcı ölçülmüş bir oran girebilir. (D-7)
- **IK-81 (T-1):** Isıl değer kcal/Sm³, MJ/Sm³ ya da kWh/Sm³ girilebilir; 1 kcal = 4,1868 kJ kabul edilir. (D-7)
- **IK-82 (T-1):** Doğal gaz kaynağında hacim referans koşulu (Sm³: 15 °C, 1,01325 bar / Nm³: 0 °C) seçilir ve faaliyet verisi ile ısıl değer bu koşulda kabul edilir. (D-7)
- **IK-83 (T-1):** Tier 1 kaynakta kullanıcı ısıl değeri girilen kayıt raporda Tier 2 olarak görünür. (D-7)

Taşımacılık (T-6, T-7):
- **IK-27 (T-6, T-7):** 3.1 ve 3.2'de her taşıma faaliyeti (sefer) kaydın ayrı kalemi olarak girilir. (S-1)
- **IK-28 (T-6, T-7):** Taşıma kaleminde ton (taşınan yükün kütlesi; araç ve ambalaj hariç) ve km ayrı girildiğinde ton-km sistem tarafından ton × km olarak hesaplanır. (D-11)
- **IK-29 (T-6, T-7):** Farklı ulaşım türleri (deniz, kara, hava, demiryolu) ayrı kaynaklar olarak birbirinden bağımsız hesaplanır.
- **IK-30 (T-7):** Taşınan miktar litre girildiğinde yoğunlukla tona çevrilir.
- **IK-31 (T-7):** Yoğunluk kalem bazında girilebilir; girilmezse ürün için tanımlı varsayılan yoğunluk kullanılır.
- **IK-97 (T-7):** Kullanılan yoğunluk değeri ve kaynağı ("kullanıcı" / "varsayılan: <referans>") kalemde saklanır ve raporun "hesaplamada kullanılan referanslar" bölümünde görünür. (D-11)
- **IK-98 (T-7):** Ham petrol taşımasında miktar bbl girilebilir. (D-11)
- **IK-99 (T-7):** Ham petrolde yoğunluk API gravitesinden hesaplanabilir: özgül ağırlık = 141,5 / (131,5 + °API); yoğunluk = özgül ağırlık × 0,999 kg/L. (D-11)
- **IK-100 (T-7):** Varsayılan yoğunluk tablosunda her ürünün yoğunluk kaynağı yazılıdır. (D-11)
- **IK-136 (T-6, T-7):** Taşıma kaleminde "taşımayı kim ödedi" (şirket / karşı taraf) bilgisi seçilir. (Ö-7)
- **IK-137 (T-7):** 3.2'de şirketçe ödenen bir taşıma girildiğinde kullanıcı "şirketçe ödenen taşıma yukarı yönlü taşımacılıktır (3.1)" uyarısıyla bilgilendirilir. (Ö-7)

İşe gidiş geliş (T-8):
- **IK-32 (T-8):** 3.3 kaleminde hesap tipi (bireysel ulaşım / servis aracı) seçilir ve güzergâh adı, tek yön km ve gün sayısı girilir. (D-9)
- **IK-33 (T-8):** Bireysel ulaşımda toplam mesafe = kişi sayısı × gidiş-dönüş günü × tek yön km × 2 olarak hesaplanır. (D-9)
- **IK-88 (T-8):** Servis aracında toplam araç-km = günlük tek yön sefer sayısı × güzergâh km × gün olarak hesaplanır; kişi sayısı çarpan değildir. (D-9)
- **IK-89 (T-8):** Vardiya sayısı bilgi alanıdır; hesaba girmez. (D-9)
- **IK-90 (T-8):** Bireysel özel araçta faktör araç-km başına olduğundan kişi sayısı, araç başına kişi sayısına bölünür (varsayılan 1). (D-9)
- **IK-91 (T-8):** Servis aracı kaynak tanımında "şirketin sahip olduğu ya da kontrol ettiği araçlar Kapsam 1 mobil yanmada raporlanır" uyarısı gösterilir. (D-9)
- **IK-92 (T-8):** Gün alanı takvim günü değil fiilen yapılan gidiş-dönüş sayısıdır; alan açıklaması rotasyonlu çalışmayı örnekler. (D-9)

İş seyahati (T-9):
- **IK-34 (T-9):** 3.5 uçuş seyahati birden çok bacaktan oluşabilir.
- **IK-35 (T-9):** Her bacak kalkış noktası, varış noktası, ulaşım türü, km ve kabin sınıfı taşır. (D-10)
- **IK-36 (T-9):** Bacak km'si büyük daire mesafesi olarak doğrudan girilir; sistem ayrıca rota payı (%8) eklemez. (D-10; teyit S-27)
- **IK-37 (T-9):** Bacak, km'sine göre ilgili mesafe sınıfının faktörüyle hesaplanır; farklı sınıfa düşen bacaklar IK-149'a göre ayrı kayıtlara girer. (D-10, S-1)
- **IK-38 (T-9):** Seyahatin emisyonu bacak emisyonlarının toplamıdır.
- **IK-39 (T-9):** Yolcu sayısı ve km ayrı girilir; yolcu-km sistem tarafından hesaplanır.
- **IK-93 (T-9):** Kabin sınıfı bilinmiyorsa "ortalama yolcu" faktörü kullanılır. (D-10)
- **IK-94 (T-9):** RF (ışınım zorlaması) dahil/hariç seçimi kaynak düzeyinde yapılır, aynı kaynakta karıştırılmaz ve raporda açıklanır. (D-10)
- **IK-95 (T-9):** Türkiye iç hat ve Türkiye çıkışlı uçuşların DEFRA mesafe sınıfı eşlemesi İş Birimi kararıyla sabitlenir ve faktör referansında yazılır. (D-10; S-27)
- **IK-96 (T-9):** ICAO hesaplayıcısının yalnız CO₂ sonucu envanter kaydına aktarılmaz. (D-10)

Konaklama (T-10):
- **IK-40 (T-10):** Bir kayıt aynı dönem için seçilen diğer tesislere kopyalanabilir.
- **IK-41 (T-10):** Kopya, kaynağından bağımsız bir kayıttır; kopyanın düzenlenmesi kaynak kaydı etkilemez.
- **IK-42 (T-10):** Hedef tesiste aynı dönem için kayıt varsa kopyalama o tesisi atlar ve kullanıcıya bildirir.
- **IK-43 (T-10):** Kopyalama yalnız kullanıcının erişebildiği ve kaynağın bağlı olduğu tesislere yapılabilir.
- **IK-138 (T-10):** Kopya "kopya — düzenlenmedi" işaretiyle oluşur; işaret kopya ilk kez düzenlendiğinde kalkar. (Ö-8)

Harcama bazlı faktörler (T-11):
- **IK-44 (T-11):** 4.1, 4.2 ve 4.5'teki NAICS tabanlı faaliyetler kodlarıyla birlikte görüntülenir.
- **IK-45 (T-11):** Kaynak tanımlarken faaliyet NAICS koduyla aranıp seçilebilir; seçim faktör zincirini otomatik doldurur.
- **IK-101 (T-11):** Harcama bazlı faktörün para birimi, dolar yılı (bugün 2022 USD), fiyat serisi (satın alıcı fiyatı) ve veri seti sürümü kaynak tanımında ve raporda görünür. (D-12)
- **IK-102 (T-11):** Harcama TL girilirse kayıt, kullanıcının girdiği yıl ortalaması döviz kuruyla USD'ye çevrilir; kur girilmeden kayıt yapılamaz. (D-12)
- **IK-103 (T-11):** Harcama yılı faktörün dolar yılından farklıysa uygulanan fiyat düzeltmesi kayıtta saklanır. (D-12; yöntem S-23)
- **IK-104 (T-11):** NAICS kodu faktör tanımlayıcısıdır; kodla seçilen faaliyet bulunduğu kategoride (4.1 / 4.2 / 4.5) raporlanır ve ayrı bir rapor kategorisi oluşturmaz. (D-12)
- **IK-105 (T-11):** NAICS kodu sürümüyle (ör. NAICS 2017) birlikte saklanır. (D-12)
- **IK-106 (T-11):** Harcama bazlı kaynaklarda yöntem "harcama bazlı" olarak kaynak tanımında ve raporda görünür. (D-12)
- **IK-107 (T-11):** 4.2 sermaye malı harcaması satın alındığı yılda tamamen raporlanır; amortismana yayılmaz. (D-12)

Atık (T-12):
- **IK-46 (T-12):** 4.3'te "sondaj atığı (su bazlı)", "sondaj atığı (yağ bazlı)" ve "tank dibi çamuru" ayrı atık türleri olarak seçilebilir. (D-13)
- **IK-47 (T-12):** Bu atık türlerinin bertaraf yöntemleri yakma, termal desorpsiyon/geri kazanım, düzenli depolama (tehlikeli / tehlikesiz), kuyuya geri basma ve biyolojik arıtım/landfarming'dir. (D-13)
- **IK-108 (T-12):** 4.3 yalnız üçüncü tarafa verilen atığı kapsar; kaynak tanımında "şirket kontrolündeki tesiste yapılan arıtım Kapsam 1'de raporlanır" uyarısı gösterilir. (D-13; Kapsam 1 karşılığı S-21)
- **IK-109 (T-12):** Bu atık türlerinde DEFRA endüstriyel atık faktörü sunulmaz. (D-13)
- **IK-110 (T-12):** Bu atık türlerinin faktörü ya kullanıcının referansıyla girdiği Tier 3 faktör ya da IK-111'deki bileşim formülüdür; referanssız faktör kabul edilmez. (D-13)
- **IK-111 (T-12):** Bileşim formülü: CO₂ = atık kütlesi × kuru madde oranı × karbon oranı × fosil karbon oranı × oksidasyon oranı × 44/12. (D-13)
- **IK-112 (T-12):** Atık taşıması emisyonu bertaraf emisyonundan ayrı satırda hesaplanır. (D-13)
- **IK-113 (T-12):** Atık kaleminde isteğe bağlı atık kodu ve R/D bertaraf kodu girilebilir. (Ö-6)

Geçmiş yıl karşılaştırma (T-14):
- **IK-52 (T-14):** Geçmiş yıllar için Kapsam 1, Kapsam 2 ve Kapsam 3 toplamları (tCO₂e) elle girilebilir.
- **IK-53 (T-14):** Elle girilen geçmiş toplam "elle girildi" olarak işaretlenir ve hesaplanmış envanterle karıştırılmaz.
- **IK-54 (T-14):** Karşılaştırma görünümü yıl bazında kapsam toplamlarını yan yana gösterir.
- **IK-55 (T-14):** Bir yıl için hem hesaplanmış envanter hem elle girilmiş toplam varsa karşılaştırmada hesaplanmış envanter kullanılır. (D-14)
- **IK-56 (T-14):** Elle girilen geçmiş toplamlar cari yılın envanter hesaplarına, önemlilik ve belirsizlik hesaplarına girmez. (D-14)
- **IK-114 (T-14):** Her geçmiş yıl için GWP seti (AR4 / AR5 / AR6) zorunludur. (D-14)
- **IK-115 (T-14):** Her geçmiş yıl için konsolidasyon yaklaşımı (operasyonel kontrol / finansal kontrol / özkaynak payı) zorunludur. (D-14)
- **IK-116 (T-14):** Her geçmiş yıl için Kapsam 2 yöntemi zorunludur: konum bazlı ve piyasa bazlı ayrı değerler ya da tek değerin hangi yöntem olduğu. (D-14)
- **IK-117 (T-14):** Her geçmiş yıl için Kapsam 3'e dahil edilen kategoriler zorunludur. (D-14)
- **IK-118 (T-14):** Her geçmiş yıl için doğrulama durumu zorunludur; "doğrulanmış" seçilirse doğrulayıcı, güvence düzeyi ve beyan dosyası da zorunludur. (D-14)
- **IK-119 (T-14):** Karşılaştırmada GWP seti ya da konsolidasyon yaklaşımı farklı olan yıllar uyarıyla gösterilir. (D-14)
- **IK-120 (T-14):** Doğrulanmış bir elle girilmiş yıl baz yıl olarak seçilebilir. (D-14)
- **IK-121 (T-14):** Baz yıl elle girilmiş bir yılsa "yeniden hesaplanamaz; yeniden hesaplanmış değer elle girilmelidir" uyarısı gösterilir. (D-14)
- **IK-122 (T-14):** Yeniden hesaplanmış baz yıl değeri gerekçe (yapısal değişiklik / yöntem-faktör-GWP değişikliği / hata) ve tarihle girilir; önceki değer silinmez. (D-14)
- **IK-123 (T-14):** Elle girilen toplamlar ISO 14064 raporunun baz yıl ve karşılaştırma bölümlerinde "elle girildi" etiketiyle kullanılabilir. (D-14)
- **IK-156 (S-41):** Elle girilen baz yıl ve geçmiş yıl toplamları CDP çıktısına girmez; CDP çıktısı yalnız hesaplanmış kayıtlardan oluşur.
- **IK-124 (T-14):** Bir yıl için hem hesaplanmış hem elle girilmiş değer varsa karşılaştırmada ikisi arasındaki fark ve yüzde fark gösterilir. (D-14)
- **IK-125 (T-14):** Biyojenik CO₂ kapsam toplamlarının dışında ayrı alanda girilir. (D-14)
- **IK-126 (T-14):** Geçmiş yılda ISO 14064-1 Kategori 1–6 ve Kapsam 3 kategori kırılımı isteğe bağlı girilebilir. (Ö-9)

### Yetki ve kilit kuralları (tüm kalemler)

- **IK-57:** Kalem ekleme, Excel yükleme, kopyalama ve geçmiş toplam girişi yalnız kullanıcının erişebildiği şirkette yapılabilir.
- **IK-58:** Veri girişçisi yalnız izinli olduğu kaynak ve tesislerde kalem girebilir, yükleyebilir ve kopyalayabilir.
- **IK-59:** AUDITOR ve ROLE_USER_ORGANIZATION kalemleri, karşılaştırmayı ve yeniden hesaplama izini görür, yazamaz.
- **IK-60:** Kilitli şirket-yılına kalem ekleme, Excel yükleme, kalem düzenleme/silme, kopyalama ve geçmiş toplam girişi reddedilir.
- **IK-61:** Yeniden hesaplama işi çalışan şirket-yılına yazma reddedilir.
- **IK-62:** Onay akışı açıkken veri girişçisinin kalemleri (elle ya da Excel) bekleyen onaya düşer ve onaylanana kadar toplamlara girmez.
- **IK-157 (S-44):** Yeniden yükleme herhangi bir kontrolde (kilit, kaynak/tesis izni, dosya doğrulaması) reddedilirse eski kayıt ve kalemleri soft-delete edilmez, değişmeden kalır.
- **IK-158 (S-44, S-3):** Onay akışı açıkken veri girişçisinin yeniden yüklemesinde eski kayıt ve kalemleri yeni kayıt onaylanana kadar envanterde geçerli kalır; onayla birlikte soft-delete edilir.

## Kabul kriterleri

Her KK test edilebilir olmalı: "<koşul> olduğunda <beklenen sonuç>". Sayısal beklenen değerlerde
hassasiyet aksi yazılmadıkça ±0,001 (aynı birimde) kabul edilir.

### Y-1 toplam kayıt, kırılım (kalem) ve Excel

- **KK-1:** Motorin kaynağı için aynı tesis ve "2025-03" dönemine ait 3 kuyu satırı (Kuyu-A 100 L, Kuyu-B 200 L, Kuyu-C 300 L) içeren Excel yüklendiğinde, Mart 2025 için toplam faaliyet verisi 600 L olan tek kayıt oluşur ve kaydın kalem listesinde kuyu adları ve miktarlarıyla 3 satır görünür. (IK-1, IK-2, IK-3, IK-6, IK-12, IK-140) (S-1)
- **KK-2:** Doğrusal formüllü (miktar × faktör) bir kaynakta KK-1'deki yüklemeden sonra kaydın emisyonu 600 L × faktör olarak hesaplanır ve üç kalemin ayrı ayrı faktörle çarpılıp toplanmasıyla bulunan değere eşittir. (IK-5, IK-6) (D-8, S-1)
- **KK-3:** Aynı kaynak, tesis ve dönemde aynı kalem adı iki satırda yer aldığında yükleme reddedilir ve her iki satır numarası "kalem adı tekrarı" nedeniyle listelenir. (IK-4, IK-9)
- **KK-4:** 10 satırlık Excel'de 7. satırın miktarı negatif olduğunda hiçbir satır kaydedilmez ve "Satır 7: değer sıfırdan küçük olamaz" türünde hata gösterilir. (IK-8, IK-9)
- **KK-5:** Kalem adı sütunu boş bir satır içeren Excel yüklendiğinde yükleme reddedilir ve satır numarası "kalem adı zorunlu" nedeniyle listelenir. (IK-3, IK-9)
- **KK-6:** Şablonda tanımsız bir tesis kodu bulunan Excel yüklendiğinde yükleme reddedilir ve ilgili satır "tesis bulunamadı" nedeniyle listelenir. (IK-8, IK-9)
- **KK-7:** Veri satırı olmayan (yalnız başlık içeren) Excel yüklendiğinde yükleme reddedilir ve "dosyada veri yok" mesajı gösterilir. (IK-8)
- **KK-8:** Excel olmayan ya da şablon sütun düzenine uymayan bir dosya yüklendiğinde yükleme reddedilir ve "şablon uyumsuz" mesajı gösterilir. (IK-7, IK-8)
- **KK-9:** Bir kaynağın Excel şablonu indirildiğinde dosyada kalem adı sütunu ve kaynağın argüman sayısı kadar değer sütunu bulunur. (IK-7)
- **KK-10:** Mart 2025 kaydı 3 kalemle (600 L) varken aynı kaynak-tesis-dönem için 2 kalemli (Kuyu-D 50 L, Kuyu-E 70 L) yeni Excel yüklendiğinde kaydın toplamı 120 L olur ve kalem listesinde yalnız Kuyu-D ve Kuyu-E görünür. (IK-11; S-44 kararı)
- **KK-11:** Kalem listesinde dönem "2025-03" ve kalem adı "Kuyu-B" ile filtrelendiğinde yalnız o kalem görünür. (IK-13)
- **KK-12:** KK-1'deki kayıtta Kuyu-B kalemi silindiğinde Kuyu-A ve Kuyu-C değişmez, kaydın toplamı 400 L olur ve emisyon 400 L üzerinden yeniden hesaplanır. (IK-14, IK-6, IK-145) (S-1)
- **KK-13:** KK-1'deki kayıtta Kuyu-A kaleminin miktarı 100'den 150'ye güncellendiğinde Kuyu-B ve Kuyu-C değişmez, kaydın toplamı 650 L olur ve emisyon 650 L üzerinden yeniden hesaplanır. (IK-14, IK-5, IK-6, IK-145) (S-1)
- **KK-14:** Kaynak kayıtları dışa aktarıldığında Excel'de her kalem ayrı satırdır, kalem adı sütunu doludur ve her kaydın kalemlerinin toplamı kaydın toplam faaliyet verisine eşittir. (IK-15) (S-1)
- **KK-15:** Bu işten önce kaydedilmiş bir 2024 kaydı açıldığında tek kalemli olarak listelenir ve 2024 kaynak/kategori/kapsam toplamları önceki değerle aynıdır. (IK-16)
- **KK-16:** Onay akışı açık ortamda veri girişçisi 3 satırlı (aynı tesis-dönem) Excel yüklediğinde tek kayıt, 3 kalemiyle birlikte bekleyen onaya düşer ve onaylanana kadar envanter toplamına eklenmez. (IK-10, IK-62, IK-151) (S-1, S-3)
- **KK-17:** Sapma eşiği tanımlı bir kaynağa önceki dönemden eşiği aşan bir değer Excel ile yüklendiğinde, elle girişte olduğu gibi sapma uyarısı oluşur. (IK-10)
- **KK-18:** Veri girişçisi kanıt dosyası eklemeden Excel ile kayıt yapmak istediğinde, elle girişte olduğu gibi kanıt dosyası istenir. (IK-10)
- **KK-19:** 1.1, 1.4, 3.1, 3.2, 3.3 ve 3.5 kaynaklarında kalem adı alanı ve kalem listesi görünür; diğer kategorilerde davranış değişmez. (IK-17)
- **KK-85 (D-8):** Aynı dönem faaliyet toplamı bir kaynağa önce 1 kalem, sonra 100 kalem olarak girildiğinde kaydın raporlanan belirsizliği iki durumda aynıdır. (IK-84) (S-1)
- **KK-86 (D-8):** Kütle dengesi (`STOK_`) formüllü bir soğutucu kaynağında kalem A −5 kg, kalem B +12 kg net değer verdiğinde A uyarıyla kabul edilir, A sıfıra kırpılmaz ve kaydın toplamı 7 kg gaz emisyonuna karşılık gelir. (IK-85) (S-1)
- **KK-87 (D-8):** Kütle dengesi formüllü kaynakta kaydın kalem toplamı negatif çıktığında kayıt reddedilir ve "kayıt toplamı negatif olamaz" hatası gösterilir. (IK-86)
- **KK-88 (D-8):** Soğutucu kaynağının formu ve Excel şablonu açıldığında "dolum miktarı yalnız servis dolumudur; yeni ekipmanın ilk dolumu girilmez" notu görünür. (IK-87)
- **KK-122 (Ö-1):** Belge referansı sütunu dolu bir Excel yüklendiğinde her kalemin belge referansı kalem listesinde ve doğrulama Excel'inde görünür; sütun boşsa yükleme yine kabul edilir. (IK-133)
- **KK-123 (Ö-1):** Kalemde veri kalitesi "tahmin" seçildiğinde kalem listesinde ve doğrulama Excel'inde "tahmin" görünür. (IK-134)
- **KK-124 (Ö-1):** KK-10'daki yeniden yüklemeden sonra eski 3 kalem ve önceki 600 L'lik toplam veritabanında silinmiş işaretli (soft-delete) olarak durur, envanter toplamlarına girmez ve kayıt geçmişinde "kaldırıldı" durumu, tarih ve kullanıcıyla görünür. (IK-135, IK-11) (S-1, S-44)
- **KK-127 (Ö-11):** Tek tesisli 5 kuyu × 12 ay = 60 satırlık başarılı bir Excel yüklemesinden sonra mutabakat özetinde 60 satır, 12 kayıt, toplam faaliyet verisi ve toplam tCO₂e görünür ve toplamlar kaydedilen kalemlerin toplamına eşittir. (IK-139) (S-1)
- **KK-128 (S-1):** İki argümanlı (çarpımlı) bir kaynağa aynı tesis-dönem için "3 × 10" ve "1 × 50" satırları yüklendiğinde kaydın toplam faaliyet miktarı 80 olarak hesaplanır (240 değil). (IK-141)
- **KK-129 (S-1):** Excel'de bir satırın faktör bilgisi (veritabanı/faktör sütunu) kaynağın faktöründen farklı olduğunda yükleme reddedilir ve satır "bu kaynak tek faktörlüdür; farklı faktörlü veriyi kendi kaynağına yükleyin" nedeniyle listelenir. (IK-142, IK-8, IK-9)
- **KK-130 (S-1):** KK-1'deki kayıtta kalem listesi açıldığında Kuyu-A, B, C'nin emisyon payları kayıt emisyonunun 1/6, 2/6 ve 3/6'sı olarak görünür ve payların toplamı kaydın emisyonuna eşittir. (IK-143)
- **KK-131 (S-1):** Tek kalemli bir kaydın kalemi silindiğinde kayıt kaldırılır, kaynak-dönem toplamından düşer ve kayıt geçmişinde "kaldırıldı" olarak görünür. (IK-144, IK-135)
- **KK-132 (S-1):** 3 kalemli bir kaydın toplamı formdan doğrudan değiştirilmek istendiğinde değişiklik kabul edilmez ve kullanıcı kalem listesine yönlendirilir. (IK-147; varsayım — S-44 yanıtı bu kısmı kapsamadı)
- **KK-133 (S-1):** Formdan yeni bir kayıt girildiğinde kayıt kalem listesinde tek satır olarak görünür. (IK-148)
- **KK-134 (S-1):** Onay akışı açıkken veri girişçisi bir kalemin miktarını değiştirdiğinde kayıt, bütün kalemleriyle tek onay talebi olarak bekleyen onaya düşer ve onaylanana kadar kaydın envanterdeki toplamı eski değerde kalır. (IK-146, IK-62, IK-151) (S-3)
- **KK-135 (S-1):** İkinci Excel yalnız Tesis A / 2025-03 satırlarını içerdiğinde Tesis B / 2025-03 ve Tesis A / 2025-04 kayıtları ve kalemleri değişmez. (IK-11; S-44 kararı)
- **KK-137 (S-1):** Aynı Excel'de "2025-03" dönemi için Tesis A'ya 2, Tesis B'ye 3 satır bulunduğunda iki ayrı kayıt oluşur (A: 2 kalem, B: 3 kalem); tesisler birbirinin toplamına karışmaz. (IK-1, IK-2, IK-140)
- **KK-138 (S-45):** Bu işten önce iki argümanlı bir kaynağa Excel ile "3 × 10" ve "1 × 50" satırlarından yüklenmiş ve 240 olarak kaydedilmiş bir kayıt, bu iş devreye alındıktan sonra 240 olarak kalır (taranmaz, düzeltilmez, yeniden hesaplanmaz); aynı satırlar bu işten sonra yeniden yüklendiğinde kayıt 80 olur ve 240'lık eski kayıt soft-delete edilir. (IK-150, IK-141, IK-11, IK-135)
- **KK-139 (S-3):** Onay akışı açıkken 3 kalemli bekleyen kayıt onaycı ekranında tek onay talebi olarak görünür; onaylandığında 3 kalem birlikte toplamlara girer, reddedildiğinde hiçbiri girmez; tek bir kalem ayrı onaylanamaz ya da reddedilemez. (IK-151)
- **KK-140 (S-4):** Veri girişçisi aynı tesis-dönem için 5 kalemli bir kayıt girdiğinde (elle ya da Excel) tek kanıt dosyası istenir ve tek dosyayla kayıt tamamlanır; kalem başına dosya istenmez. (IK-152, IK-10)
- **KK-141 (S-4):** Veri girişçisinin Excel'i 3 farklı ayı (3 kayıt) içerdiğinde her ay için kanıt dosyası istenir; bir ayın kanıtı eksikse kayıt tamamlanmaz. (IK-152, IK-10)
- **KK-142 (S-44):** 2025 CARBON kilidi varken 2025-03 için yeniden yükleme denendiğinde yükleme reddedilir ve Mart 2025'in eski kaydı ile kalemleri soft-delete edilmeden, değişmeden kalır. (IK-157, IK-60)
- **KK-143 (S-44, S-3):** Onay akışı açıkken veri girişçisi KK-10'daki yeniden yüklemeyi yaptığında yeni kayıt onaylanana kadar envanterde 600 L'lik eski kayıt görünür; onaydan sonra 120 L'lik kayıt geçerli olur ve eski kayıt soft-delete edilir. (IK-158, IK-11)

### Faktör düzeltmeleri ve yeniden hesaplama (Dalga 0)

Flare:
- **KK-26 (T-3):** 1.1 kaynak tanımında arama kutusuna "Flare" yazıldığında üretim bazlı ham petrol flare, üretim bazlı doğal gaz flare ve yakılan hacim bazlı flare seçenekleri listelenir ve her birinin adında yöntem görünür. (IK-22) (D-2, D-3)
- **KK-27 (T-3):** Üretim bazlı ham petrol flare seçeneğinin argüman etiketi "Ham petrol üretim miktarı (bbl)" olarak görünür; adım zincirinde aynı etiket iki kez art arda, "Default" ya da "kg/Tj" görünmez. (IK-23) (D-2)
- **KK-28 (T-3):** Üretim bazlı ham petrol flare kaynağına 1.000 bbl girildiğinde (Tablo 4.2.5 üst değerleri; CH₄ GWP 29,8; N₂O 273) sonuç CO₂ 8,903 t, CH₄ 0,00541 t, N₂O 0,000140 t ve **toplam 9,103 tCO₂e**'dir. (IK-24, IK-63, IK-70) (D-1, D-2, D-4; tablo S-22 ile değişirse beklenen değer İş Analisti tarafından güncellenir)
- **KK-65 (T-3):** Üretim bazlı doğal gaz flare kaynağına 1.000.000 m³ gaz üretimi girildiğinde sonuç CO₂ 1,6 t, CH₄ 0,001 t, N₂O 0,000029 t ve **toplam 1,638 tCO₂e**'dir; CH₄ bileşeni CO₂ bileşeninden büyük çıkmaz. (IK-24, IK-63) (D-1, D-2)
- **KK-66 (T-3):** Flare faktörlerinin referansında IPCC tablo numarası (4.2.4 ya da 4.2.5) ve aralıktan seçilen değerin gerekçesi görünür. (IK-64) (D-2)
- **KK-67 (T-3):** Hacim bazlı flare kaynağına 1.000.000 m³ yakılan gaz girildiğinde sonuç CO₂ 2.000 t, CH₄ 12 t, N₂O 0,023 t ve **toplam 2.363,879 tCO₂e**'dir (CH₄ 29,8; N₂O 273). (IK-65, IK-70) (D-3)
- **KK-68 (T-3):** Üretim bazlı flare seçeneği seçildiğinde "yakılan hacim biliniyorsa hacim bazlı yöntemi kullanın" uyarısı görünür; hacim bazlı seçenekte görünmez. (IK-66) (D-3)
- **KK-69 (T-3):** Bileşim bazlı flare kaleminde bileşen yüzdelerinin toplamı 100'den farklı girildiğinde kayıt reddedilir ve "bileşim toplamı %100 olmalı" hatası gösterilir. (IK-67) (D-3)
- **KK-70 (T-3):** Bileşim bazlı flare kaleminde yanma verimi boş bırakıldığında 0,98 kullanılır ve hesap ayrıntısında "verim 0,98 (varsayılan)" görünür. Sayısal beklenen değer formül teyidinden (S-28) sonra eklenecektir. (IK-67) (D-3)
- **KK-71 (T-3):** Flare kaynağı tanımlanırken "flare'e giden gaz 1.1 doğal gaz tüketiminde ayrıca sayılmamalıdır" uyarısı görünür. (IK-68) (D-3)
- **KK-72 (T-3):** Hacim bazlı flare kayıtları dışa aktarıldığında yakılan gaz hacmi (m³) sütunu her kayıtta doludur. (IK-69) (Ö-3)
- **KK-75:** Doğal gaz flare, ham petrol flare ve petrol sektörü kaçak kayıtlarının hesap ayrıntısında CH₄ GWP'si 29,8 görünür. (IK-70) (D-4)

Petrol sektörü kaçak emisyonları:
- **KK-29 (T-5):** TPAO ortamında 1.4 › IPCC 2006 seçildiğinde "İletim (Boru) Hattından Kaynaklanan Kaçak Emisyonlar", "Karada Üretim Faaliyetleri" ve "Depolama Tankı Kaçak Emisyonları" listelenir. (IK-25)
- **KK-147 (S-9):** TPAO dışındaki bir şirketin kullanıcısı genel ortamda 1.4 › IPCC 2006 ve 1.1 flare seçeneklerini açtığında petrol sektörü kaçak kaynakları ve flare seçenekleri TPAO'daki ile aynı adlarla listelenir. (IK-153)
- **KK-30 (T-5):** "Karada Üretim Faaliyetleri › Ham Petrol" için 1.000 bbl girildiğinde CO₂e = CH₄ × 29,8 + CO₂ (faktörde varsa) olarak hesaplanır; faktörün referansı ve birimi kaynak tanımında görünür. Sayısal beklenen değer TPAO'nun faktör kaynağı (S-30) geldikten sonra eklenecektir. (IK-25, IK-70, IK-73, IK-74) (D-4, D-5)
- **KK-31 (T-5):** Petrol sektörü kaçak kaynağı seçildiğinde form adımlarında "Cihaz tipi / Gaz türü / Dolum durumu" etiketleri görünmez. (IK-26)
- **KK-73 (T-5):** Petrol sektörü kaçak kaynaklarının hiçbirinin faktör referansında "ref1" ya da boş referans görünmez. (IK-71) (D-5)
- **KK-74 (T-5):** "Karada Üretim › Doğal Gaz" seçeneğinde faktör birimi m³ başına gösterilir ("kg/bbl" görünmez); "İletim Hattı › Ham Petrol" seçeneğinde "tCO2e/MWh" görünmez. (IK-72) (D-5)

Ham petrol, 5.1:
- **KK-50 (T-13):** "5.1 – Ürün Kullanım Aşaması"nda ham petrol için 1.000 bbl girildiğinde (yoğunluk 0,85 kg/L, NKD 42,3 TJ/Gg, 73.300 kg CO₂/TJ) CO₂ bileşeni **419,01 t** (±0,01) hesaplanır ve CO₂e sıfırdan büyüktür. (IK-48, IK-49) (D-6; NKD kararı S-26 ile değişirse beklenen değer güncellenir)
- **KK-51 (T-13):** 5.1 ham petrol kaydında "Adet" alanı istenmez; yalnız miktar girilerek kayıt tamamlanır. (IK-50) (Dalga 0 tasarım netleştirmesi, 0-f: birimde tanımlı argümanların zorunluluğu yalnız **boş** değeri engeller; 0 geçerli bir değerdir, kabul edilir ve uyarı gösterilmez. Üretimin ya da flare'in olmadığı dönemde 0 meşru veridir. 0 için uyarı yeni bir iş kuralı olur; Dalga 0 kapsamında değildir.) (Dalga 0 inceleme netleştirmesi, `IS-202611231305` 07-inceleme B-2; S-40 ve S-45 kararlarına göre: KK-51 **yeni kaynak tanımı** için geçerlidir ve hem bbl hem kg birimini kapsar. (a) "5.1 – Ürün Kullanım Aşaması › Ham Petrol"de yeni kaynak tanımlanırken kg birimi seçilebilir kalır ve yalnız tek miktar alanı "Ham petrol miktarı (kg)" istenir; "Adet × kg" seçeneği yeni tanımda listelenmez. 1.000 kg girildiğinde emisyon, aynı sektörde eski yolla "Adet 1 × 1.000 kg" girilmiş kaydın emisyonuna eşittir (faktör ve hesap değişmez). (b) Bu işten önce "Adet × kg" ile tanımlanmış kaynakların kayıtları olduğu gibi kalır: Adet ve kg değerleri değiştirilmez, birleştirilmez, silinmez; yeniden hesaplanırlarsa önceki sonucu verirler (S-45, IK-154 ile aynı ilke). (c) Bu eski kaynaklara yeni dönem verisi girilebilir ve o girişte "Adet" ile "kg" istenmeye devam eder; KK-51 bu kaynaklar için aranmaz (varsayım: S-40 "yeni tanımda kapat" dediği için kapatma yalnız yeni tanıma uygulanır; IK-154 ile aynı yorum). Yeni ve eski kayıtların ayrımı tanım anına göredir; çözümün teknik biçimi Proje Yöneticisinindir.)
- **KK-52 (T-13):** Ham petrol bbl yanma seçeneği "5.1 – Ürün Kullanım Aşaması"nda listelenir ve birimi "bbl" olarak görünür; 4.1'de "Yakıt › Ham Petrol (bbl)" seçeneği listelenmez. (IK-51, IK-76, IK-79) (D-6)
- **KK-76 (T-13):** Hiçbir kategoride 470 kgCO₂e/bbl ya da CO₂-EOR referanslı bir faktör seçilemez. (IK-75) (D-6)
- **KK-77 (T-13):** 4.1 ham petrol bbl kaydını kullanan bir kaynak varken düzeltme yapıldığında kaynağın sahibi şirket listelenir; kaynak 5.1'e taşındıktan sonra kaydın önceki ve yeni değeri yeniden hesaplama izinde görünür. (IK-76, IK-127) (D-6)
- **KK-78 (T-13):** "5.1 – Satılan Ürünlerin İşlenmesi"nde ham petrol rafinaj seçeneği bbl birimiyle ve referansıyla listelenir. (IK-77) (D-6; S-25'e bağlı)
- **KK-79 (T-13):** "5.1 – Satılan Ürünlerin İşlenmesi"nde yeni kaynak tanımlanırken ham petrol yanma faktörü seçilemez; bu faktörle yapılmış mevcut kayıtlar değişmeden görüntülenir. (IK-78, IK-154) (D-6; S-40 kararı)
- **KK-144 (S-40):** "5.1 – Satılan Ürünlerin İşlenmesi › Yakıt › IPCC 2006" altında yeni kaynak tanımlanırken motorin, doğal gaz ya da kömür gibi hiçbir yanma faktörü listelenmez; bu faktörlerle daha önce tanımlanmış bir kaynağa 2026 dönemi verisi girildiğinde kayıt kabul edilir ve önceki dönem kayıtlarının değerleri değişmez. (IK-78, IK-154)

Yeniden hesaplama izi:
- **KK-116 (D-15):** D-1 düzeltmesinden sonra bir şirketin 2025 doğal gaz flare kaydı yeniden hesaplandığında kayıt için önceki değer, yeni değer, önceki ve yeni faktör, tarih ve "faktör düzeltmesi" türünde neden saklanır. (IK-127) (S-39 notu: canlı ortamlarda flare kaydı yoktur; bu KK iz yeteneğini doğrular ve test ortamında örnek kayıtla çalıştırılır. Canlıda iz, D-5/D-6 düzeltmelerinde ve TPAO'nun S-30 yanıtından sonraki kaçak faktör değişikliğinde kullanılır)
- **KK-117 (D-15):** KK-116'daki şirket-yılın doğrulama Excel'i alındığında yeniden hesaplanan kaydın satırında önceki değer, yeni değer ve neden görünür. (IK-128) (S-39 notu: KK-116 gibi test ortamında örnek kayıtla) (Dalga 0 tasarım netleştirmesi, D-15'e dayanarak: satırda o kaydın **en son** yeniden hesaplaması gösterilir; "önceki değer" o yeniden hesaplamadan hemen önceki değerdir. İlk özgün değer ayrıca gösterilmez; D-15 her yeniden hesaplamanın izinin saklanmasını (IK-127) ve kayıt satırında görünmesini ister, ilk değeri ayrı bir alan olarak istemez. Önceki yeniden hesaplamaların izi saklanmaya ve yeniden hesaplama detayında görünmeye devam eder; bkz. KK-150. Yeniden hesaplanmamış ya da değeri değişmemiş satırlarda iz alanları boş kalır.)
- **KK-118 (D-15):** Yeniden hesaplama bittiğinde etkilenen her şirket-yıl için önceki toplam, yeni toplam, fark ve yüzde fark listelenir. (IK-129)
- **KK-119 (D-15):** 2024 CARBON kilidi olan bir şirkette faktör düzeltmesi uygulandığında 2024 kayıtları değişmez ve 2024 "kilitli — atlandı" olarak listelenir. (IK-131) (S-38) (Dalga 0 tasarım netleştirmesi: "uygulandığında" düzeltmenin o şirket-yıla uygulanacağı anı kasteder. Yıl düzeltme başlarken zaten kilitliyse de, iş sürerken kilitlenirse de sonuç aynıdır: o şirket-yılda hiçbir kayıt değişmez ve şirket-yıl KK-118 listesinde toplam/fark değerleri olmadan "kilitli — atlandı" durumuyla görünür. Bugünkü "kilitli yıl için talep açılamaz" hatası tek başına bu KK'yi karşılamaz, çünkü atlanan yıl listede iz bırakmaz; iş sürerken kilitlenen yıl bugün "başarısız" sonuçlanır, bu durumda da kayıtlar değişmez ve durum "kilitli — atlandı" olur. Atlamanın nasıl kaydedileceği Proje Yöneticisi kararıdır. Bu netleştirme yalnız faktör düzeltmesi kaynaklı yeniden hesaplamalar içindir; şirket yöneticisinin kendi açtığı olağan yeniden hesaplama talebinde kilitli yıl için bugünkü ret davranışı değişmez.)
- **KK-145 (S-38):** KK-119'daki düzeltme bittiğinde 2024 için kilit açma talebi, bekleyen düzeltme kaydı ya da şirkete bildirim oluşmaz ve 2024 kilidi kilitli kalır. (IK-155) (Dalga 0 tasarım netleştirmesi, S-38: "kilitli — atlandı" son durumdur, bekleyen düzeltme sayılmaz; o satırda yeniden deneme, kilit açma ya da bildirim işlemi sunulmaz. Kilit sonradan açılsa da otomatik yeniden hesaplama başlamaz.)
- **KK-150 (D-15):** Bir kayıt önce 100 tCO₂e'den 120 tCO₂e'ye, sonra ikinci bir faktör düzeltmesiyle 120 tCO₂e'den 110 tCO₂e'ye yeniden hesaplandığında doğrulama Excel'inde satır önceki değer 120, yeni değer 110 ile ikinci yeniden hesaplamanın tarihini ve nedenini gösterir; birinci yeniden hesaplamanın izi (100 → 120) yeniden hesaplama detayında görünmeye devam eder. (IK-127, IK-128) (Dalga 0 tasarım netleştirmesi, KK-117 notu)
- **KK-120 (D-15):** Flare faktörleri düzeltilmeden önce teyit çalıştırıldığında, TPAO ortamı ve ana canlı ortam için doğal gaz ve ham petrol flare faktörlerini kullanan kayıt sayısı şirket bazında alınır; beklenen sonuç her ortamda 0'dır. (IK-132) (S-39 kararıyla yeniden tanımlandı; eski tanım "etkilenen şirket listesi alınabilir" idi)
- **KK-148 (S-39):** KK-120 teyidi 0 kayıt döndürdüğünde flare faktörleri düzeltildikten sonra flare için yeniden hesaplama işi açılmaz ve hiçbir şirkete bildirim oluşmaz. (IK-159, IK-160)
- **KK-149 (S-39):** KK-120 teyidi en az bir flare kaydı döndürdüğünde flare faktör düzeltmesi uygulanmaz ve şirket bazında kayıt sayısı kullanıcıya iletilir. (IK-161)
- **KK-121 (D-15):** Baz yılı 2023 olan bir şirkette düzeltme 2023 toplamını eşiğin üstünde değiştirdiğinde kullanıcıya baz yıl yeniden hesaplama uyarısı gösterilir; eşiğin altındaysa gösterilmez. (IK-130; eşik S-24)

### Kategoriye özgü

- **KK-20 (T-2):** Motorin kaynağına tek tesiste 5 kuyunun Ocak–Aralık 2025 aylık tüketimleri (60 satır) Excel ile yüklendiğinde her ay için bir kayıt (12 kayıt) oluşur, her kaydın toplamı o ayın 5 kuyusunun toplamıdır ve her kaydın kalem listesinde 5 kuyu adıyla ayrı görünür. (IK-1, IK-2, IK-6, IK-12, IK-140) (S-1)
- **KK-21 (T-4):** R-410A soğutucu kaynağına aynı tesis ve dönem için 4 ekipmanın (envanter no ile) servis dolumu miktarları Excel ile yüklendiğinde toplamı 4 dolumun toplamı olan tek kayıt oluşur ve kalem listesinde 4 ekipman envanter no'suyla ayrı listelenir. (IK-1, IK-2, IK-3, IK-12, IK-87, IK-140) (D-8, S-1)
- **KK-22 (T-1):** NCV bazlı faktörlü doğal gaz kaynağında Ocak 2025 için GCV 9.155 kcal/Sm³ girildiğinde ve 1.000 Sm³ tüketimde NCV 8.239,5 kcal/Sm³ (34,497 MJ/Sm³) kullanılır ve CO₂ bileşeni **1.935,3 kg** (±0,1) hesaplanır. (IK-18, IK-19, IK-80) (D-7)
- **KK-23 (T-1):** Doğal gaz kaynağında ısıl değer boş bırakıldığında emisyon varsayılan ısıl değerle hesaplanır. (IK-20)
- **KK-24 (T-1):** Üst ya da alt ısıl değer sıfır veya negatif girildiğinde kayıt reddedilir ve alan hatası gösterilir. (IK-18)
- **KK-25 (T-1):** Kullanıcı ısıl değeriyle hesaplanan kayıt ISO raporunun "hesaplamada kullanılan referanslar" tablosunda girilen değer, birimi, dönüşüm oranı, referans koşulu ve "kullanıcı tanımlı" kaynağıyla görünür. (IK-21) (D-7)
- **KK-80 (T-1):** GCV bazlı faktörlü bir doğal gaz kaynağında GCV girildiğinde 0,9 oranı uygulanmaz ve hesap ayrıntısında "dönüşüm uygulanmadı" görünür. (IK-19) (D-7)
- **KK-81 (T-1):** KK-22'deki kayıtta oran 0,905 girildiğinde CO₂ bileşeni **1.946,0 kg** (±0,1) hesaplanır. (IK-80) (D-7)
- **KK-82 (T-1):** KK-22'deki değer 38,330 MJ/Sm³ olarak girildiğinde sonuç kcal girişiyle aynıdır (±0,1 kg). (IK-81) (D-7)
- **KK-83 (T-1):** Referans koşulu seçilmemiş bir doğal gaz kaynağında ısıl değer girilmek istendiğinde koşul seçimi istenir; seçilen koşul raporun referans tablosunda görünür. (IK-82) (D-7)
- **KK-84 (T-1):** Tier 1 doğal gaz kaynağında GCV girilen bir kayıt ISO raporunda Tier 2 olarak görünür. (IK-83) (D-7)
- **KK-32 (T-6):** 3.1 "Karayolu-Ağır Yük Taşıtı" kaynağına aynı tesis-dönem için 3 sefer (12 t × 450 km, 8 t × 300 km, 20 t × 120 km) yüklendiğinde kalemlerin ton-km değerleri 5.400, 2.400 ve 2.400 olarak hesaplanır ve kaydın toplamı **10.200 ton-km** olur (ton ve km ayrı toplanıp çarpılsaydı çıkacak 34.800 değil). (IK-27, IK-28, IK-141) (S-1)
- **KK-33 (T-6):** 3.1'de denizyolu ve karayolu kaynaklarına aynı dönem için veri girildiğinde her biri kendi faktörüyle ayrı hesaplanır ve kategori toplamı ikisinin toplamıdır. (IK-29, IK-6)
- **KK-34 (T-6):** Taşıma kaleminde ton ya da km eksik olduğunda kalem reddedilir ve eksik alan bildirilir. (IK-28)
- **KK-35 (T-7):** 3.2'de 10.000 L ham petrol taşıması, yoğunluk 0,85 kg/L ve 200 km ile girildiğinde ton-km = 8,5 × 200 = 1.700 olarak hesaplanır ve kalemde yoğunluk kaynağı "kullanıcı" olarak saklanır. (IK-30, IK-31, IK-28, IK-97) (D-11)
- **KK-36 (T-7):** 3.2'de litre girilip yoğunluk boş bırakıldığında ürünün varsayılan yoğunluğu kullanılır ve kaynağı "varsayılan: <referans>" olarak saklanır; ürün için varsayılan yoğunluk yoksa kalem reddedilir. (IK-31, IK-97, IK-100) (D-11)
- **KK-97 (T-7):** 3.2'de 1.000 bbl ham petrol, 35 °API ve 200 km girildiğinde yoğunluk 0,849 kg/L, kütle 134,980 t ve ton-km **26.996,0** (±0,5) hesaplanır. (IK-98, IK-99) (D-11)
- **KK-98 (T-7):** Taşıma kalemi içeren bir yılın ISO raporu alındığında "hesaplamada kullanılan referanslar" bölümünde yoğunluk değeri ve kaynağı görünür. (IK-97) (D-11)
- **KK-125 (T-6, T-7):** 3.2'de "taşımayı kim ödedi = şirket" seçildiğinde 3.1'e yönlendiren uyarı görünür; seçim kalemde saklanır ve dışa aktarmada görünür. (IK-136, IK-137) (Ö-7)
- **KK-37 (T-8):** 3.3'te bireysel ulaşım (otobüs) tipinde güzergâh "Batman–Saha", tek yön 25 km, 220 gidiş-dönüş günü ve 30 kişi girildiğinde toplam **330.000 yolcu-km** hesaplanır ve kalem güzergâh adıyla listelenir. (IK-32, IK-33) (D-9)
- **KK-38 (T-8):** 3.3'te gün sayısı 366'dan büyük girildiğinde kalem reddedilir. (IK-32, IK-92)
- **KK-89 (T-8):** 3.3'te servis aracı tipinde günlük 4 tek yön sefer, 25 km güzergâh ve 220 gün girildiğinde **22.000 araç-km** hesaplanır; kişi sayısı 30 ya da 10 girilse de sonuç değişmez. (IK-88) (D-9)
- **KK-90 (T-8):** KK-89'daki kalemde vardiya sayısı 2'den 3'e değiştirildiğinde emisyon değişmez. (IK-89) (D-9)
- **KK-91 (T-8):** 3.3'te bireysel özel araç tipinde 30 kişi, araç başına 3 kişi, 220 gün ve tek yön 25 km girildiğinde **110.000 araç-km** hesaplanır. (IK-90) (D-9)
- **KK-92 (T-8):** 3.3'te servis aracı kaynağı tanımlanırken "şirket aracıysa Kapsam 1 mobil yanmada raporlayın" uyarısı görünür. (IK-91) (D-9)
- **KK-39 (T-9):** 3.5'te Ankara–İstanbul–Londra uçuşu iki bacak olarak (km doğrudan girilerek) kaydedildiğinde her bacak kendi mesafe sınıfı faktörüyle hesaplanır ve seyahat emisyonu iki bacağın toplamıdır. (IK-34, IK-35, IK-36, IK-37, IK-38) (D-10)
- **KK-40 (T-9):** Seyahat kaydı listelendiğinde aktarma noktası ve her bacağın ulaşım türü, km'si ve kabin sınıfı ayrı görünür. (IK-35) (D-10)
- **KK-41 (T-9):** 3 yolcu ve 500 km girildiğinde yolcu-km 1.500 olarak hesaplanır. (IK-39)
- **KK-42 (T-9):** 20 seyahatlik (aktarmalılar dahil) Excel yüklendiğinde 20 seyahatin her bacağı, faktörüne karşılık gelen kaydın kalemi olarak saklanır ve seyahat numarasıyla listelendiğinde 20 seyahat bacaklarıyla görünür. (IK-2, IK-34, IK-140, IK-149) (S-1)
- **KK-136 (T-9, S-1):** Ankara–İstanbul ve İstanbul–Londra bacakları farklı mesafe sınıfına düştüğünde her bacak kendi sınıfının kaydına kalem olarak girer; seyahat görünümünde iki bacak aynı seyahat numarasıyla birlikte görünür ve seyahat emisyonu iki bacağın emisyon paylarının toplamıdır. (IK-149, IK-37, IK-38)
- **KK-93 (T-9):** Bacak km'si 1.000 girildiğinde hesapta kullanılan mesafe 1.000 km'dir (1.080 değil). (IK-36) (D-10)
- **KK-94 (T-9):** Aynı bacak "business" sınıfıyla girildiğinde DEFRA business faktörüyle, kabin sınıfı boş bırakıldığında "ortalama yolcu" faktörüyle hesaplanır. (IK-93) (D-10)
- **KK-95 (T-9):** RF dahil tanımlanmış bir seyahat kaynağında bütün bacaklar RF dahil faktörle hesaplanır, bacak düzeyinde RF hariç seçilemez ve raporda "RF dahil" ibaresi görünür. (IK-94) (D-10)
- **KK-96 (T-9):** Ankara–İstanbul bacağı İş Birimi'nin sabitlediği mesafe sınıfıyla hesaplanır ve faktör referansında eşleme kuralı görünür. (IK-95) (D-10; S-27'ye bağlı)
- **KK-43 (T-10):** Tesis A'daki Mart 2025 konaklama kaydı Tesis B ve C'ye kopyalandığında B ve C'de aynı değerlerle bağımsız kayıtlar oluşur. (IK-40)
- **KK-44 (T-10):** Tesis B'deki kopya 40 geceden 55 geceye güncellendiğinde Tesis A ve C'deki kayıtlar değişmez. (IK-41)
- **KK-45 (T-10):** Tesis C'de Mart 2025 için kayıt zaten varken kopyalama yapıldığında C atlanır, B'ye kopyalanır ve kullanıcıya "C atlandı: kayıt var" bildirimi gösterilir. (IK-42)
- **KK-46 (T-10):** Veri girişçisi yetkili olmadığı Tesis D'yi hedef seçemez; istek doğrudan gönderilirse reddedilir. (IK-43, IK-58)
- **KK-126 (T-10):** Kopyalanan kayıt "kopya — düzenlenmedi" işaretiyle listelenir; kopya düzenlenip kaydedildiğinde işaret kalkar. (IK-138) (Ö-8)
- **KK-47 (T-11):** 4.1 kaynak tanımında "325998" arandığında "Diğer Tüm Muhtelif Kimyasal Ürün ve Müstahzar İmalatları" kodu ile birlikte listelenir ve seçildiğinde faktör zinciri otomatik dolar. (IK-44, IK-45)
- **KK-48 (T-11):** Var olmayan bir NAICS kodu arandığında "sonuç yok" gösterilir. (IK-45)
- **KK-99 (T-11):** US EPA tabanlı bir kaynak tanımlandığında kaynak tanımında ve ISO raporunda "USD, 2022 dolar yılı, satın alıcı fiyatı, v1.3.0" bilgisi görünür. (IK-101) (D-12)
- **KK-100 (T-11):** Harcama TL girilip kur boş bırakıldığında kayıt reddedilir; kur girildiğinde USD karşılığı, kur ve faktör yılı kayıtta görünür. (IK-102) (D-12)
- **KK-101 (T-11):** 325998 koduyla seçilen kaynağın emisyonu raporda 4.1 altında görünür ve NAICS kodu adına ayrı bir başlık oluşmaz; kod "NAICS 2017" gibi sürümüyle görünür. (IK-104, IK-105) (D-12)
- **KK-102 (T-11):** Harcama bazlı kaynaklar kaynak tanımında ve raporda "harcama bazlı" yöntem etiketiyle görünür. (IK-106) (D-12)
- **KK-49 (T-12):** 4.3 kaynak tanımında "Sondaj Atığı (su bazlı)", "Sondaj Atığı (yağ bazlı)" ve "Tank Dibi Çamuru" türleri ile IK-47'deki bertaraf yöntemleri seçilebilir; bu türlerde DEFRA endüstriyel atık faktörü sunulmaz. (IK-46, IK-47, IK-109) (D-13)
- **KK-103 (T-12):** Bu atık türlerinde referans alanı boş bir Tier 3 faktör girildiğinde kayıt reddedilir. (IK-110) (D-13)
- **KK-104 (T-12):** Bileşim formülüyle 10 t yağ bazlı çamur, kuru madde 0,6, karbon 0,3, fosil karbon 1, oksidasyon 1 girildiğinde **6,6 t CO₂** hesaplanır. (IK-111) (D-13)
- **KK-105 (T-12):** Sondaj atığı ya da tank dibi çamuru için 4.3 kaynağı tanımlanırken "şirket kontrolündeki tesiste yapılan arıtım Kapsam 1'de raporlanır" uyarısı görünür. (IK-108) (D-13)
- **KK-106 (T-12):** Bertaraf ve taşıma bilgisi birlikte girilen bir atık kaleminde taşıma emisyonu bertaraf emisyonundan ayrı satırda görünür. (IK-112) (D-13)
- **KK-107 (T-12):** Atık kodu "01 05 05*" ve bertaraf kodu girilen kalem dışa aktarıldığında kodlar ayrı sütunlarda görünür; kodlar boşken kayıt yine kabul edilir. (IK-113) (Ö-6)
- **KK-53 (T-14):** Kullanıcı 2020–2023 için Kapsam 1/2/3 toplamlarını zorunlu meta veriyle girdiğinde karşılaştırma görünümünde bu yıllar "elle girildi" işaretiyle, 2024–2025 hesaplanmış envanterle yan yana görünür. (IK-52, IK-53, IK-54) (D-14)
- **KK-54 (T-14):** 2024 için hem hesaplanmış envanter hem elle girilmiş toplam varken karşılaştırmada 2024 hesaplanmış değerle gösterilir; elle girilen değer, aradaki fark ve yüzde fark görünür. (IK-55, IK-124) (D-14)
- **KK-55 (T-14):** 2022 elle toplamı girildikten sonra cari yıl (2025) envanter toplamları, önemlilik ve belirsizlik sonuçları değişmez. (IK-56) (D-14; CDP davranışı KK-146'da)
- **KK-56 (T-14):** Geçmiş toplamda negatif değer girildiğinde kayıt reddedilir. (IK-52)
- **KK-108 (T-14):** GWP seti, konsolidasyon yaklaşımı, Kapsam 2 yöntemi, Kapsam 3 dahil kategoriler ya da doğrulama durumu alanlarından biri boşken geçmiş toplam kaydedilmek istendiğinde kayıt reddedilir ve boş alan bildirilir. (IK-114, IK-115, IK-116, IK-117, IK-118) (D-14)
- **KK-109 (T-14):** Doğrulama durumu "doğrulanmış" seçilip doğrulayıcı, güvence düzeyi ya da beyan dosyası boş bırakıldığında kayıt reddedilir. (IK-118) (D-14)
- **KK-110 (T-14):** 2021 AR5, 2024 AR6 ile girildiğinde karşılaştırma görünümünde 2021 için "GWP seti farklı" uyarısı görünür. (IK-119) (D-14)
- **KK-111 (T-14):** Doğrulanmış elle girilmiş 2019 yılı baz yıl seçildiğinde seçim kabul edilir ve "yeniden hesaplanamaz; yeniden hesaplanmış değer elle girilmelidir" uyarısı görünür; doğrulanmamış bir elle yıl baz yıl seçilemez. (IK-120, IK-121) (D-14)
- **KK-112 (T-14):** 2019 baz yılı için yeniden hesaplanmış değer gerekçe seçilmeden girildiğinde reddedilir; gerekçeyle girildiğinde yeni değer kullanılır ve önceki değer tarihçede görünür. (IK-122) (D-14)
- **KK-113 (T-14):** Baz yılı elle girilmiş 2019 olan şirketin 2025 ISO 14064 raporunda baz yıl bölümü 2019 değeriyle ve "elle girildi" etiketiyle dolar. (IK-123) (D-14)
- **KK-114 (T-14):** Geçmiş yılda biyojenik CO₂ girildiğinde değer kapsam toplamlarına eklenmez ve ayrı satırda görünür. (IK-125) (D-14)
- **KK-146 (S-41):** Baz yılı elle girilmiş 2019 ve elle girilmiş 2020–2023 toplamları olan bir şirketin 2020–2023 ya da 2025 CDP çıktısı alındığında elle girilmiş hiçbir değer çıktıda yer almaz; çıktı elle giriş yapılmadan önceki hâliyle aynıdır. (IK-156)
- **KK-115 (T-14):** Geçmiş yıl kategori kırılımı girilmeden kayıt yapılabilir; kırılım girildiğinde karşılaştırma görünümünde kategori bazında görünür. (IK-126) (Ö-9)

### Yetki, kilit ve olumsuz senaryolar

- **KK-57:** Kullanıcı erişimi olmayan bir şirketin kimliğiyle kalem, Excel, kopyalama ya da geçmiş toplam isteği gönderdiğinde istek 403 ile reddedilir. (IK-57)
- **KK-58:** Bugünkü `/emission/history/save` uç noktasına erişimi olmayan şirket kimliğiyle istek gönderildiğinde istek reddedilir (mevcut açığın kapandığının kanıtı). (IK-57)
- **KK-59:** Veri girişçisi izinli olmadığı bir kaynağa Excel yüklediğinde yükleme reddedilir ve hiçbir kalem kaydedilmez. (IK-58, IK-8)
- **KK-60:** AUDITOR kullanıcısı kalem listesini, karşılaştırmayı ve yeniden hesaplama izini görür; ekle/yükle/kopyala/düzenle/sil düğmeleri görünmez ve yazma uç noktaları 403 döner. (IK-59)
- **KK-61:** 2025 CARBON kilidi açıkken 2025 dönemine kalem ekleme, Excel yükleme, kalem düzenleme, kalem silme ve kopyalama denendiğinde her biri kilit hatasıyla reddedilir ve veri değişmez. (IK-60)
- **KK-62:** Excel'de satırlar 2024 (kilitsiz) ve 2025 (kilitli) dönemlerine yayıldığında yükleme bütünüyle reddedilir; kilit yalnız ilk satırın dönemine göre değil, tüm satırların dönemlerine göre denetlenir. (IK-60, IK-8)
- **KK-63:** 2022 için veri kilidi varken 2022 geçmiş toplamı girilmek istendiğinde kilit hatası döner. (IK-60)
- **KK-64:** Şirketin 2025 yılı için yeniden hesaplama işi çalışırken Excel yüklemesi denendiğinde istek `ERR446` ile reddedilir. (IK-61)

## Veri etkisi

- **Yeni / değişen veri (iş diliyle):**
  - Kayıt (kaynak × tesis × dönem) bugünkü gibi tek toplam olarak kalır (S-1); altına kırılım kalemleri eklenir.
    Her kalemde kalem adı, faaliyet değerleri, kalem düzeyinde bulunan faaliyet miktarı, emisyon payı, açıklama,
    isteğe bağlı belge referansı ve veri kalitesi göstergesi; kaldırılan kalemlerin ve yerine geçilen toplamların
    izi (Y-1, Ö-1). Bugünkü "aynı dönemde tek kayıt" kuralı **değişmez**; uçuşta bacaklar seyahat numarasıyla
    bağlanır (IK-149).
  - Kategoriye özgü kalem alanları: doğal gazda ısıl değer, türü (GCV/NCV), birimi, oranı ve referans koşulu (T-1);
    taşımada ton, km, litre/bbl, yoğunluk, yoğunluk kaynağı, API gravitesi, "kim ödedi" (T-6/T-7); işe gidişte hesap
    tipi, gün, güzergâh, tek yön km, sefer sayısı, vardiya, kişi, araç başına kişi (T-8); seyahatte bacaklar,
    kabin sınıfı ve kaynak düzeyinde RF seçimi (T-9); konaklama kopyasında "düzenlenmedi" işareti (T-10); flare'de
    yakılan hacim ve gaz bileşimi (T-3); atıkta atık kodu, bertaraf kodu ve bileşim değerleri (T-12).
  - Faaliyetlerde NAICS kodu ve sürümü; harcama kayıtlarında para birimi, kur ve fiyat düzeltmesi (T-11).
  - Geçmiş yıl kapsam toplamları, "elle girildi" işareti ve zorunlu meta veri (GWP seti, konsolidasyon, Kapsam 2
    yöntemi, Kapsam 3 kategorileri, doğrulama durumu ve beyanı), baz yıl seçimi ve yeniden hesaplanmış baz yıl
    tarihçesi, biyojenik CO₂, isteğe bağlı kategori kırılımı (T-14). Bugünkü kategori bazlı geçmiş tablo ya
    genişletilir ya da yerine yenisi gelir (PM kararı).
  - Yeniden hesaplama izine "neden" bilgisi (D-15).
  - Faktör verisi: doğal gaz flare CO₂/CH₄ düzeltmesi (D-1); flare adı, argüman adı, birim, referans (D-2); hacim
    bazlı flare faktörü (D-3); petrol sektörü kaçak faktörlerinin referansı, birimi, CO₂ bileşeni ve iletim hattı
    satırı (D-5); 470 faktörünün kaldırılması, 5.1 bbl seçenekleri, rafinaj faktörü (D-6); sondaj atığı ve tank dibi
    çamuru türleri (D-13).
- **Migration ya da veri düzeltmesi gerekiyor mu:**
  - Evet: mevcut kayıtlara tek kalem eklenir; toplamlar değişmemelidir (IK-16, KK-15). Geçmişte Excel ile
    toplanmış satırlar saklanmadığı için geri getirilemez; bu kayıtların tek kalemi birleştirilmiş açıklamayı taşır.
  - Geçmişte çok argümanlı kaynaklara Excel ile yüklenmiş kayıtlar yanlış toplanmış olabilir; kullanıcı kararıyla
    (S-45) **taranmaz ve düzeltilmez** (IK-150). Veri düzeltmesi yoktur.
  - Yeniden yüklemede (S-44) eski kayıt ve kalemleri fiziksel silinmez, deponun soft-delete kuralıyla silinmiş
    işaretlenir (IK-11, IK-135); kayıt geçmişi bu satırlardan okunur.
  - "5.1 – Satılan Ürünlerin İşlenmesi"ndeki IPCC yanma faktörleri yeni tanıma kapatılır; mevcut kaynak ve
    kayıtlarda veri düzeltmesi yoktur (S-40, IK-78, IK-154).
  - Flare ve petrol sektörü kaçak faktör satırları düzeltilir; faktör ve adım kimlikleri değişirse bunlara bağlı
    kaynak ve kayıtlar korunmalıdır.
  - 4.1 ham petrol bbl kaydını kullanan kaynaklar 5.1'e taşınır (IK-76).
  - TPAO ortamı (`tpao` dalı) `3ed7da0a` ve sonrasını içerecek şekilde, **faktör düzeltmeleriyle birlikte**
    güncellenir (S-42 kararı).
- **Hesaplama etkisi:**
  - **D-1 doğal gaz flare:** CH₄ faktörü yerinde 0,0016 ve GWP 29,8 ile çarpıldığı için emisyon doğru değerin
    yaklaşık 29 katı çıkıyor. S-39 kararına göre bu faktör henüz hiçbir müşteride kullanılmadı; düzeltme mevcut
    kaydı etkilemez, yeniden hesaplama ve bilgilendirme yapılmaz. Düzeltmeden önce kullanımın sıfır olduğu teyit
    edilir (IK-132, KK-120); teyit kayıt bulursa karar kullanıcıya döner (IK-161, KK-149).
  - **D-2 ham petrol flare:** değer ve dönüşüm sütunu arasındaki tutarsızlık nedeniyle sonuç doğru değerin 1.000
    katı kadar düşük olabilir; motorun bu satırı nasıl okuduğu Backend tarafından doğrulanacak. S-39 kararına göre
    bu faktörle hesaplanmış kayıt yoktur; yeniden hesaplama yapılmaz (teyit D-1 ile aynı: IK-132, KK-120). Yakılan
    hacmin "üretim" faktörüyle girilmesi riski bundan sonraki girişler içindir; uyarıyla (IK-66) ve hacim bazlı
    yöntemle (IK-65) önlenir.
  - **D-5 petrol sektörü kaçak:** TPAO kaynağı gelince faktör değerleri değişebilir; kayıtlar yeniden hesaplanır.
  - **D-6 ham petrol:** 470 kgCO₂e/bbl (4.1, Kategori 4) kaldırılır; yerine 5.1 Ürün Kullanım Aşaması yanma faktörü
    (yaklaşık 0,42 tCO₂/bbl, Kategori 5) gelir. Kategori 4 toplamı düşer, Kategori 5 toplamı artar; şirket toplamı
    yaklaşık %10 değişir. Rafinaj (Kat. 10) ayrıca eklenirse ek emisyon doğar, çift sayım olmaz.
  - **D-4:** TPAO petrol-gaz birimleri zaten 29,8 kullanıyor; GWP kaynaklı yeniden hesaplama yok. S-37 kararıyla
    platform geneli değişiklik yapılmaz; diğer müşterilerin kayıtları etkilenmez.
  - **D-15:** Her yeniden hesaplanan kayıtta önceki/yeni değer, faktör, tarih ve neden saklanır; şirket-yıl fark
    raporu üretilir; kilitli yıllar atlanır ve bu yıllar için ayrıca işlem yapılmaz (S-38, IK-155). Flare
    düzeltmesinde yeniden hesaplanacak kayıt yoktur (S-39); iz D-5/D-6 düzeltmelerinde ve S-30 yanıtından sonraki
    kaçak faktör değişikliğinde kullanılır. Diğer müşterilere bilgilendirme yapılmaz (IK-160).
  - **S-45:** geçmiş kayıtlar değişmez; çarpımlı argüman hatası yalnız bu işten sonraki yüklemelerde düzelir
    (IK-150). Geçmiş yıl toplamları bu nedenle değişmez.
  - **S-41:** elle girilen geçmiş/baz yıl değerleri CDP çıktısına girmez (IK-156); bugünkü CDP enerji çıktısı
    (`/cdp/in-house`, `/cdp/outside`) zaten yalnız hesaplanmış kayıtları (`company_emission`) okuyor, geçmiş
    tabloyu okumuyor; davranış korunur.
  - **Y-1 (S-1 kararı):** hesap kayıt toplamı üzerinden bir kez yapılır. Tek argümanlı doğrusal formüllerde ve
    kütle dengesinde (`STOK_`) sonuç bugünkü toplam kayıtla aynıdır. Çok argümanlı formüllerde kalem miktarı önce
    kalemde bulunur (IK-141); bu, bugünkü Excel yüklemesinin hatalı sonucunu düzeltir, yani aynı dosya yeniden
    yüklenirse sonuç **değişebilir** (doğru değere iner). Kütle dengesinde negatif kalem kırpılmaz, kayıt toplamı
    negatifse ret (IK-85, IK-86). Belirsizlik, sapma kontrolü ve WTT bugünkü gibi kayıt düzeyinde kalır; kalem sayısı
    belirsizliği yapay olarak küçültmez (IK-84; D-8).
  - **T-1:** kullanıcı ısıl değeri emisyonu değiştirir; geçmiş kayıtlar yeniden hesaplanmaz (değer yalnız yeni
    girişlerde). Tier 1 kayıt Tier 2 olarak raporlanır.
  - **T-8:** servis aracı hesabında kişi sayısı çarpan olmaktan çıkar; bugün kişi × km girmiş kullanıcılar varsa
    mevcut kayıtlar değişmez, ancak yeni tip seçilerek yeniden girilmelidir.
  - **T-14:** elle girilen geçmiş toplamlar cari yıl hesaplarına girmez; baz yıl ve karşılaştırma bölümlerinde
    etiketli kullanılır (IK-56, IK-123).
  - Raporlar: ISO 14064 Word raporu, doğrulama Excel'i, analiz panoları kaynak toplamını okumaya devam eder;
    doğrulama Excel'i kalem satırlarını (IK-15) ve yeniden hesaplama izini (IK-128) de gösterir; referans
    tablosuna ısıl değer, yoğunluk ve harcama meta verisi eklenir.

## Uç durumlar ve hatalar

- Excel: boş dosya, başlık dışında satır yok, şablon dışı sütun düzeni, metin olan sayı hücresi, negatif
  değer, tanımsız tesis, tekrarlayan kalem adı, yıllık ve aylık dönem karışık, yıl uyuşmazlığı → tümü
  satır numarasıyla reddedilir (IK-8, IK-9).
- Büyük dosya: TPAO aylık × kuyu sayısıyla binlerce satır yükleyebilir; bugünkü import 20'lik gruplarla
  belleği boşaltıyor. Üst satır sınırı ve süre beklentisi PM'nin kararıdır (S-2).
- Kilit: bugün kilit yalnız ilk tüketim satırının dönemine bakıyor (bilinen tuzak); çok satırlı Excel'de
  tüm dönemler denetlenmeli (KK-62).
- Onay: bekleyen onay tek dönemlik ve aynı dönemin eski bekleyenlerini reddediyor. S-3 kararıyla kayıt,
  kalemleriyle birlikte tek talep olarak dönem bazında onaya gider (IK-151, KK-139); yeniden yüklemede eski kayıt
  onaya kadar geçerli kalır (IK-158, KK-143).
- Kanıt dosyası: S-4 kararıyla dönem başına bir dosya; kalem düzeyinde yalnız isteğe bağlı belge referansı
  (IK-133) vardır. Çok dönemli Excel'de her dönem kendi kanıtını ister (KK-141); yükleme ekranında dönem başına
  kanıt ekleme düzeni UI/UX'e kalır.
- Aynı Excel'de aynı kalem adı aynı kayıtta iki kez geçerse bugün log'a düşüp toplanıyor; yeni kuralda ret
  (IK-4, KK-3).
- İkinci Excel yüklemesi (S-44 kararı): yeni yükleme eski kaydın ve kalemlerinin yerine geçer, eskiler soft-delete
  edilir (IK-11, IK-135); yükleme reddedilirse eskiler değişmez (IK-157, KK-142). Kalemli kaydın formdan
  değiştirilememesi (IK-147) S-44 yanıtının dışında kaldı; analist varsayımı olarak durur.
- **Çok argümanlı kaynaklarda geçmiş Excel yüklemeleri (S-45 kararı):** bugünkü argüman toplama hatası (Mevcut
  durum) geçmişte yanlış toplam üretmiş olabilir. Bu kayıtlara **dokunulmaz**: taranmaz, listelenmez, düzeltilmez,
  müşteriye bu nedenle bildirim yapılmaz (IK-150). Sonuçları:
  - Hata **yalnız yeni yüklemelerde** düzelir. Müşteri aynı dosyayı bu işten sonra yeniden yüklerse kayıt doğru
    değere iner ve eski kayıt soft-delete edilir (KK-138); yeniden yüklemezse yanlış değer kalır.
  - IK-16 ile eski kayıtlara eklenen tek kalem, toplanmış argümanları taşır; bu kayıt bir faktör düzeltmesi
    (0-i) ya da kalem düzenlemesiyle yeniden hesaplanırsa aynı yanlış çarpım korunur. Bu, kararın bilinçli sonucudur.
  - Aynı şirkette geçmiş (hatalı olabilir) ve yeni (doğru) yüklemeler yan yana durabileceği için yıllar arası
    karşılaştırmada çok argümanlı kaynaklarda sıçrama görülebilir; neden ayırt edilemez.
- Kütle dengesi kaleminde negatif sonuç: kalem uyarıyla kabul, kaynak toplamı negatifse ret (KK-86, KK-87).
- Faktörsüz atık türü (T-12): referanssız faktör kabul edilmez (KK-103).
- TPAO için eklenen faktörler (T-5, T-13, T-12) S-9 kararıyla tüm müşterilere görünür kalır; görünürlük kısıtı
  yoktur (IK-153, KK-147). Başka bir müşteri bu petrol-gaz birimlerini seçerse CH₄ 29,8 ile hesaplanır (IK-70).
  Faktör düzeltmeleri (D-1, D-2) ortak IPCC kayıtlarındadır; S-39 kararına göre flare faktörleri henüz hiçbir
  müşteride kullanılmadığı için mevcut kayıt etkilenmez, yeniden hesaplama ve bilgilendirme yapılmaz. Bu varsayım
  düzeltmeden önce teyit edilir (KK-120); TPAO ortamında flare faktörleri `15179f6b` ile 2026-11-03'ten beri
  bulunduğundan teyit TPAO ortamını da kapsar. Kayıt çıkarsa düzeltme durur ve kullanıcıya gidilir (KK-149).
- Kilitli yıllardaki hatalı faktörlü kayıtlar düzeltme sırasında atlanır (KK-119) ve S-38 kararıyla bunlar için
  işlem yapılmaz: kilit açma, düzeltme talebi ya da bildirim akışı yoktur (IK-155, KK-145). Şirket kilidi kendi
  olağan akışıyla sonradan açarsa bu işin yeniden hesaplaması o yılı kendiliğinden düzeltmez; kilitli yıl
  doğrulayıcıya hatalı faktörlü değerle görünmeye devam eder.
- "5.1 – Satılan Ürünlerin İşlenmesi"ndeki yanma faktörlerini kullanan kaynaklar (S-40): yeni tanım kapanır, mevcut
  kaynaklar veri almaya devam eder (IK-154, KK-144); bu kaynakların Kategori 10'da yanma emisyonu raporlamayı
  sürdürmesi bilinen bir yöntem sapmasıdır, karar gereği düzeltilmez.
- CDP enerji çıktısı kaydın argümanlarını çarparak (`arg0 × arg1 × arg2`) okuyor (`EnergyCdpEmissionRepository`).
  Kalemli kayıtta toplamın kayda nasıl yazılacağı bu sorguyla tutarlı olmalıdır (PM, 1-a).
- Güvenlik bulgusu: `/emission/history/save` şirket erişimini denetlemiyor (KK-58). Dalga 0'da kapatılmalı.
- Excel ile kaydetme (`/ghg-source/import`) bugün onay, sapma ve kanıt kontrolünü atlıyor; IK-10 bu farkı
  kapatır. Bu, bugün ADMIN/USER'ın Excel ile doğrudan kaydetme alışkanlığını değiştirebilir.
- Hacim bazlı flare seçeneği gelince, daha önce yakılan hacmi üretim bazlı seçeneğe girmiş kullanıcıların
  kayıtları yeniden hesaplamayla düzelmez; kullanıcı veriyi doğru seçeneğe yeniden girmelidir (TPAO'ya bildirim).

## İş planı

Uygulama dört dalgaya bölünür. Her dalga ayrı alt iş (kendi dalı ve `00-talep.md`'si) olur; KK
numaraları bu belgeden gelir.

### Dalga 0 — Faktör düzeltmeleri, hatalar ve hızlı kazanımlar (öncelik: en yüksek, ~1,5–2 hafta)

| Alt iş | Kapsam | KK | Büyüklük | Depo |
|---|---|---|---|---|
| 0-a TPAO ortamını güncelle | `tpao` dallarını `3ed7da0a` ve sonrasını içerecek şekilde güncelle; petrol sektörü kaçak kaynakları ve hesaplayıcı yönlendirmesi devreye girer. **0-c, 0-d, 0-h düzeltmeleriyle birlikte** dağıtılır (S-42 kararı: "Birlikte"). TPAO ortamı geliştirme aşamasında ve 1–2 haftada bir güncelleniyor (S-20): 0-a ayrı acil dağıtım değil, düzeltmeler hazır olduktan sonraki ilk düzenli güncellemeye bağlanır | KK-29, KK-147 | S | backend (dağıtım), frontend (dağıtım) |
| 0-b Kaçak emisyon etiketleri | Petrol sektörü kaynaklarında form adım etiketleri | KK-31 | S | carbon |
| 0-c 5.1 ham petrol (D-6) | Hatanın yeniden üretilmesi, 5.1 Ürün Kullanım Aşaması'nda bbl girişi, "Adet"in kaldırılması, 470 faktörünün ve 4.1 kaydının kaldırılması, kullanan kaynakların taşınması; S-40 kararıyla "Satılan Ürünlerin İşlenmesi"ndeki IPCC yanma faktörlerinin yeni tanımda kapatılması (mevcut kaynak ve kayıtlar korunur) | KK-50, KK-51, KK-52, KK-76, KK-77, KK-79, KK-144 | S | backend (veri), carbon |
| 0-d Flare Tier 1 düzeltmesi (D-1, D-2) | Doğal gaz CO₂/CH₄ yer değişimi, ham petrol birim/dönüşüm doğrulaması, adlandırma, argüman adları, birim etiketleri, tablo referansı, "Flare" ile bulunabilirlik | KK-26, KK-27, KK-28, KK-65, KK-66, KK-75 | S | backend (veri), carbon |
| 0-e Geçmiş toplam güvenlik açığı | `/emission/history/save` şirket erişim denetimi | KK-58 | S | backend |
| 0-f Frontend argüman zorunluluğu | `arg1…arg3` zorunluluğunun gerçekten uygulanması (T-13'ün olası nedeni) | KK-51 | S | carbon |
| 0-g Hacim bazlı flare (D-3 yöntem 1) | Yakılan gaz hacmi × IPCC varsayılan faktörü, üretim bazlı seçenekte uyarı, çift sayım uyarısı, hacmin dışa aktarılması | KK-67, KK-68, KK-71, KK-72 | S | backend (veri), carbon |
| 0-h Petrol sektörü kaçak faktörleri (D-5) | Referans, birim, CO₂ bileşeni, iletim hattı satırı, 0,45 dönüşümünün anlamı. **TPAO'nun faktör kaynağına (S-30) bağlı**; yanıt gelmezse 0-a'da bu kaynaklar "referans bekleniyor" notuyla açılır ya da açılmaz (S-42) | KK-30, KK-73, KK-74 | S | backend (veri) |
| 0-i Yeniden hesaplama ve iz (D-15) | **Flare düzeltmesinden (0-d) önce** flare faktörü kullanımının sıfır olduğunun teyidi (TPAO ve ana canlı ortam); sıfırsa flare için yeniden hesaplama ve bilgilendirme yok, değilse düzeltme durur ve kullanıcıya gidilir (S-39). Yeniden hesaplama izine neden bilgisi, doğrulama Excel'inde iz, şirket-yıl fark raporu, kilitli yıl davranışı (atlanır, ayrıca işlem yok — S-38); yeniden hesaplama yalnız kullanımı olan düzeltmelerde (0-c 4.1 ham petrol taşıması, 0-h kaçak faktörleri) çalıştırılır. Diğer müşterilere yeniden hesaplama ve bilgilendirme kapsam dışı (S-39) | KK-116, KK-117, KK-118, KK-119, KK-120, KK-145, KK-148, KK-149, KK-150 | S–M | backend, admin (iş başlatma ekranı varsa) |

Sıra: 0-i kullanım teyidi (KK-120) → 0-d, 0-c ve 0-h (veri düzeltmeleri) → 0-i (iz, yeniden hesaplama) → 0-a (TPAO dağıtımı). 0-b, 0-e, 0-f,
0-g bağımsızdır. S-20 kararıyla 0-a, TPAO ortamının 1–2 haftalık düzenli güncelleme döngüsüne bağlanır: veri
düzeltmeleri ve 0-i tamamlandığında ilk güncellemeyle birlikte gider; bağımsız alt işler (0-b, 0-f, 0-g) hazır
oldukları güncellemeye eklenebilir. Ortam geliştirme aşamasında olduğu için ayrı bir dağıtım penceresi beklenmez.

### Dalga 1 — Yatay altyapı Y-1 (öncelik: yüksek, TPAO'nun ana şikâyeti)

| Alt iş | Kapsam | KK | Büyüklük | Depo |
|---|---|---|---|---|
| 1-a Toplam kayıt + kırılım modeli (S-1) | Kaynak-tesis-dönem kaydı tek toplam olarak kalır; altında kalemler (kırılım), kalem adı, toplamın kalem miktarlarından oluşması, kalem düzeyinde miktar (çok argümanlı formül), emisyon payı, kalem değişince toplamın yeniden hesabı, son kalem silinince kaydın kaldırılması, mevcut kayıtlara tek kalem eklenmesi; sapma/WTT/onay/kilit/kanıt kayıt düzeyinde kalır; belirsizlik ve kütle dengesi (D-8); kaldırılan kalem ve toplamların soft-delete ile izi (Ö-1, S-44); toplu dönem onayı (S-3) ve dönem başına kanıt (S-4); geçmiş kayıtlara dokunulmaması (S-45) | KK-1, KK-2, KK-10, KK-12, KK-13, KK-15, KK-16, KK-17, KK-18, KK-61, KK-62, KK-64, KK-85, KK-86, KK-87, KK-124, KK-128, KK-131, KK-134, KK-135, KK-138, KK-139, KK-140, KK-141, KK-142, KK-143 | L | backend |
| 1-b Şablon ve Excel yükleme | Kalem adı ve belge referansı sütunlu şablon, aynı kaynak-tesis-dönem satırlarını toplayıp kalemlerini saklayan yükleme, farklı faktörlü satırın reddi, bütün-ya-hiç doğrulama, satır bazlı hata listesi, mutabakat özeti (Ö-11), veri girişçisi ve ADMIN/USER akışlarının birleşmesi | KK-3…KK-9, KK-59, KK-122, KK-127, KK-129, KK-137 | M | backend, carbon |
| 1-c Kalem listesi ve dışa aktarma | Kayıt detayında kalem listesi ve emisyon payları, filtre, tek kalem düzenleme/silme, kalemli kaydın formdan korunması, veri kalitesi göstergesi, doğrulama Excel'i ve mutabakat | KK-11, KK-14, KK-60, KK-123, KK-130, KK-132, KK-133 | M | carbon, backend |
| 1-d Pilot kategoriler | 1.1 (motorin, kuyu) ve 1.4 (soğutucu, envanter no, servis dolumu notu) | KK-19, KK-20, KK-21, KK-88 | S | carbon |

Tasarım (UI/UX) gerekir: kalem listesi, Excel hata ekranı, mutabakat özeti, şablon düzeni.

### Dalga 2 — Taşımacılık ve seyahat (Y-1'e bağlı)

| Alt iş | Kapsam | KK | Büyüklük | Depo |
|---|---|---|---|---|
| 2-a 3.1 / 3.2 sefer bazlı | Ton ve km ayrı, ton-km hesabı, litre/bbl→ton, API gravitesi, yoğunluk kaynağı, ulaşım türlerinin bağımsızlığı, "kim ödedi" (Ö-7) | KK-32…KK-36, KK-97, KK-98, KK-125 | M | backend, carbon |
| 2-b 3.3 işe gidiş | Bireysel ve servis hesap tipleri, güzergâh, gün, sefer, vardiya (bilgi), araç paylaşımı, Kapsam 1 uyarısı | KK-37, KK-38, KK-89…KK-92 | M | backend, carbon |
| 2-c 3.5 aktarmalı seyahat | Bacaklı seyahat, km doğrudan (ek %8 yok), kabin sınıfı, RF kaynak düzeyinde, mesafe sınıfı eşlemesi, farklı sınıftaki bacakların seyahat numarasıyla bağlı ayrı kayıtlara girmesi (S-1), yolcu-km, Excel | KK-39…KK-42, KK-93…KK-96, KK-136 | L | backend, carbon |
| 2-d 3.5 konaklama kopyalama | Tesislere kopyalama, bağımsız kopya, çakışmada atlama, "düzenlenmedi" işareti (Ö-8) | KK-43…KK-46, KK-126 | M | backend, carbon |

### Dalga 3 — Kategori genişletmeleri ve karşılaştırma

| Alt iş | Kapsam | KK | Büyüklük | Depo |
|---|---|---|---|---|
| 3-a Doğal gaz ısıl değer | GCV/NCV girişi, oran, birim, referans koşulu, faktör temeline göre dönüşüm, Tier 2 raporlama, referans tablosu | KK-22…KK-25, KK-80…KK-84 | M | backend, carbon |
| 3-b NAICS ve harcama meta verisi | Faaliyetlere kod ve sürüm, kodla arama ve seçme, para birimi/dolar yılı/seri görünürlüğü, isteğe bağlı TL girişi ve kur, yöntem etiketi | KK-47, KK-48, KK-99…KK-102 | M | backend (veri), carbon |
| 3-c Atık türleri | Sondaj atığı (su/yağ bazlı), tank dibi çamuru, bertaraf yöntemleri, referanslı Tier 3, bileşim formülü, yerinde arıtım uyarısı, atık kodu (Ö-6) | KK-49, KK-103…KK-107 | M | backend (veri), carbon |
| 3-d Geçmiş yıl karşılaştırma ve baz yıl | Kapsam bazlı geçmiş giriş, zorunlu meta veri, karşılaştırma görünümü ve uyarılar, fark gösterimi, baz yıl seçimi ve yeniden hesaplanmış baz yıl, biyojenik CO₂, isteğe bağlı kırılım (Ö-9), ISO raporu baz yıl bölümü, elle değerlerin CDP çıktısına girmemesi (S-41), D-15 baz yıl uyarısı | KK-53…KK-57, KK-63, KK-108…KK-115, KK-121, KK-146 | M–L | backend, carbon |
| 3-e Bileşim bazlı flare (D-3 yöntem 2) | Gaz bileşimi ve yanma verimiyle CO₂/CH₄ hesabı (formül teyidi S-28 sonrası) | KK-69, KK-70 | M | backend, carbon |
| 3-f 5.1 rafinaj faktörü | Kat. 10 ham petrol rafinaj faktörü (kaynak S-25 sonrası) | KK-78 | S | backend (veri) |

Sıra gerekçesi: Dalga 0 TPAO'nun "ekranlar yok / hesap çalışmıyor" algısını hemen düzeltir, doğrulayıcının
itiraz edeceği yanlış sayıları ortadan kaldırır ve neredeyse yalnız veri ve dağıtım işidir. Dalga 1, e-postadaki
ana şikâyeti (tek veri girişi, Excel'e göre hantallık) çözer ve Dalga 2'nin önkoşuludur. Dalga 3 bağımsızdır;
İş Birimi ve TPAO yanıtları geldikçe Dalga 1 ile paralel yürüyebilir.

### Bu işin dışında bırakılanlar (sonraki işler)

- **Ö-2** ortaklık payı / özkaynak payı raporlaması: **bu işin kapsamı dışında** (S-43 kararı). Konsolidasyon modelini değiştirir. TPAO'ya ortak girişim sahalarını nasıl raporladığı ve doğrulayıcının özkaynak payı bazında rapor isteyip istemediği sorulur (S-46); yanıt olumluysa **yeni bir iş açılır**, bu analizdeki numaralar o işe taşınmaz.
- **Kilitli yıllarda düzeltme / kilit açma akışı:** yapılmayacak (S-38 kararı).
- **Ö-4** venting, kuyu testi, sondaj ve bakım flare/venting kaynakları: TPAO'nun yanıtına (S-13) göre ayrı alt iş.
- **Ö-5** ekipman bazlı Tier 3 metan (bileşen sayımı, LDAR/OGI, OGMP 2.0): Y-1 üzerine ayrı iş.
- **Ö-10** saha gazı için bileşim bazlı karbon içeriği: 3-a ve 3-e'den sonra ayrı iş.
- **D-4** platform geneli fosil/fosil olmayan CH₄ ayrımı: **ayrı iş açılmayacak** (S-37 kararı: 29,8 yalnız TPAO
  petrol-gaz birimlerinde, mevcut `_GWP_2980_` yapısıyla; IK-70).

## Kullanıcı kararı gerekenler

| Soru | Karar | Önerim |
|---|---|---|
| ~~S-37 (D-4)~~ | **Kapandı (2026-11-23):** "Sadece TPAO için uygulansın; sistemde zaten buna benzer bir yapı var." 29,8 yalnız TPAO petrol-gaz birimlerinde (`_GWP_2980_`); platform geneli iş açılmaz. | İşlendi: IK-70, Mevcut durum, Veri etkisi, sonraki işler (D-4) |
| ~~S-1~~ | **Kapandı (2026-11-23):** Aynı Excel'deki aynı kaynak-tesis-dönem satırlarının toplamı tek kayıt olur; satırlar kaydın kırılımı olarak saklanır ve görünür ("Evet, kırılım da kalsın"). | İşlendi: IK-1…IK-16, IK-84, IK-85, IK-135, IK-139, IK-140…IK-149; ilgili KK'ler |
| ~~S-44~~ | **Kapandı (2026-11-23):** "eğer aynı kaynak,tesis ve dönem için tekrar yükleme yaparsa eski kayıt soft-delete şeklinde silinecektir." Yeni yükleme yerine geçer; eski kayıt ve kalemleri soft-delete edilir. Not: sorunun ikinci kısmı (kalemli kaydın toplamı formdan değiştirilebilsin mi) yanıtlanmadı; IK-147 analist varsayımı olarak durur. | İşlendi: IK-11, IK-135, IK-147 (not), IK-157, IK-158; KK-10, KK-124, KK-132 (not), KK-135, KK-142, KK-143 |
| ~~S-45~~ | **Kapandı (2026-11-23):** "geçmişteki kayıtlara dokunma." Geçmiş Excel yüklemeleri taranmaz, düzeltilmez; çarpımlı argüman hatası yalnız yeni yüklemelerde düzelir. | İşlendi: IK-150; KK-138; Mevcut durum, Veri etkisi, Uç durumlar |
| ~~S-3~~ | **Kapandı (2026-11-23):** "Onerin geçerlidir." Onay toplu, dönem bazında: kayıt kalemleriyle birlikte tek talep. | İşlendi: IK-151, IK-158; KK-16, KK-134, KK-139, KK-143 |
| ~~S-4~~ | **Kapandı (2026-11-23):** "Dönemi başına kanıt girmesi yeterli." | İşlendi: IK-152; KK-140, KK-141 |
| ~~S-9~~ | **Kapandı (2026-11-23):** "Tüm müşteriler görebilir." Görünürlük kısıtı yok. | İşlendi: IK-70, IK-153; KK-147; Mevcut durum, Uç durumlar |
| ~~S-20~~ | **Kapandı (2026-11-23):** "TPAO ortamı şuan için geliştirme aşamasında. 1-2 haftada bir güncelleme geçilmektedir." | İşlendi: Mevcut durum (TPAO ortamı), Dalga 0 (0-a ve sıra) |
| ~~S-38 (D-15)~~ | **Kapandı (2026-11-23):** "Kilitli yıllaradaki hatalı kayıtlar için bir işlem yapma." Kilitli yıllar yeniden hesaplamada atlanır; kilit açma akışı yok. | İşlendi: IK-131, IK-155; KK-119, KK-145; 0-i. Kilit açmaya ait KK bulunmadığından kapsam dışı işaretlenen numara yok |
| ~~S-39 (D-15)~~ | **Kapandı (2026-11-23):** "S-39 yapma bu veri henüz sistemde kimse tarafından hesaplanması." Flare faktörleri henüz hiçbir müşteride kullanılmadı; diğer müşteriler için yeniden hesaplama ve bilgilendirme yapılmaz. | İşlendi: IK-132 ve KK-120 kullanım teyidi olarak yeniden tanımlandı; IK-159…IK-161, KK-148, KK-149 eklendi; KK-116, KK-117 notları; Veri etkisi, Uç durumlar, 0-i |
| ~~S-40 (D-6)~~ | **Kapandı (2026-11-23):** "Yeni tanımda kapat, mevcut kayıtları koru" | İşlendi: IK-78 (tüm IPCC yanma faktörlerine genişletildi), IK-154; KK-79, KK-144; 0-c |
| ~~S-41 (D-14)~~ | **Kapandı (2026-11-23):** "Elle girilen baz yıl geçmiş değerler CDP'de çıkmasın." | İşlendi: IK-123 (not kaldırıldı), IK-156; KK-55, KK-146; 3-d |
| ~~S-42~~ | **Kapandı (2026-11-23):** "Birlikte" — 0-a, faktör düzeltmeleriyle (0-c, 0-d, 0-h) birlikte dağıtılır. Not: S-30 gecikirse kaçak kaynakların açılıp açılmayacağı ayrıca yanıtlanmadı; 0-h satırındaki öneri ("referans bekleniyor" notuyla açma) varsayım olarak durur. | İşlendi: Mevcut durum, Veri etkisi, Dalga 0 (0-a) |
| ~~S-43 (Ö-2)~~ | **Kapandı (2026-11-23):** "S-43 için şuan ortalık payını yapma TPAO'dan geri dönüş gelirse tekrar yeni bir iş açılır." Ortaklık payı bu işin kapsamı dışında. | İşlendi: sonraki işler (Ö-2); TPAO'ya S-46 sorusu eklendi; olumlu yanıtta yeni iş açılır |

## Açık sorular

İş Birimi'ne (yanıtlananlar):
- [x] **S-5 (T-1):** GCV→NCV oranı, birim, referans koşulu — yanıtlandı → D-7 (IK-18, IK-19, IK-21, IK-80…IK-83).
- [x] **S-6 (T-8):** İşe gidiş formülü — yanıtlandı → D-9 (IK-32, IK-33, IK-88…IK-92).
- [x] **S-7 (T-3):** Flare yöntemi ve mevcut faktörün doğruluğu — yanıtlandı → D-1, D-2, D-3 (IK-22…IK-24, IK-63…IK-69).
- [x] **S-8 (T-12):** Sondaj atığı ve tank dibi çamuru faktörü — yanıtlandı → D-13 (IK-46, IK-47, IK-108…IK-112).
- [x] **S-10 (T-14):** Geçmiş toplamların baz yıl kullanımı — yanıtlandı → D-14 (IK-55, IK-56, IK-114…IK-125).
- [x] **S-11 (T-13):** 470 kgCO₂e/bbl faktörünün kategorisi — yanıtlandı → D-6 (IK-49, IK-51, IK-75…IK-78).
- [x] **S-12 (T-9):** Aktarmalı uçuş — yanıtlandı → D-10 (IK-35…IK-37, IK-93…IK-96).

İş Birimi'ne (yeni):
- [ ] **S-21 (D-13):** Şirket kontrolündeki tesiste yapılan atık arıtımı (yakma, termal desorpsiyon, landfarming) Kapsam 1'de hangi Sustable alt kategorisinde girilmeli (1.1 sabit yanma, 1.2 proses, başka)? — kime: İş Birimi
- [ ] **S-23 (D-12):** TL harcama yılı faktörün dolar yılından (2022) farklıysa fiyat düzeltmesi hangi endeksle (ABD TÜFE, sektör fiyat endeksi) yapılmalı; kullanıcıya mı bırakılmalı? — kime: İş Birimi
- [ ] **S-24 (D-15, D-14):** Baz yıl yeniden hesaplama önemlilik eşiği varsayılanı ne olmalı (ör. %5); şirket bazında değiştirilebilir mi? — kime: İş Birimi
- [ ] **S-25 (D-6):** "5.1 – Satılan Ürünlerin İşlenmesi" için ham petrol rafinaj yoğunluğu faktörünün (kgCO₂e/bbl) kaynağı ve değeri? — kime: İş Birimi (TPAO verisi yoksa literatür)
- [ ] **S-26 (D-6):** Ham petrol yanmasında NKD: platformdaki kayıt 10.500 kcal/kg (≈43,96 TJ/Gg), İş Birimi örneği IPCC 42,3 TJ/Gg kullanıyor. Hangisi esas alınmalı; yoğunluk varsayılanı 0,85 kg/L mi? (KK-50'nin beklenen değeri buna bağlı) — kime: İş Birimi
- [ ] **S-27 (D-10):** DEFRA uçuş faktörlerinin %8 rota payını içerdiğinin teyidi ve Türkiye iç hat / Türkiye çıkışlı uçuşların DEFRA mesafe sınıfı eşlemesi? — kime: İş Birimi
- [ ] **S-28 (D-3):** Bileşim bazlı flare formülünün (molar hacim, referans koşulu, CO₂ ve CH₄ denklemleri) ve API Compendium bölüm numarasının teyidi; KK-70 için sayısal bir örnek. — kime: İş Birimi

TPAO'ya (Direktör üzerinden):
- [ ] **S-13 (T-5, Ö-4, D-3):** Demoda gösterilen "1.4.2" ekranları "İletim hattı / Karada üretim / Depolama tankı" kaçak emisyon kaynakları mı? Venting (ham petrol, gaz, ham CO₂), kuyu testi, kuyu sondajı, kuyu bakımı flare/venting kaynakları bekleniyor mu? "Ham petrol flare" kuyu testinde yakılan **sıvı** ham petrol mü, yoksa üretim bazlı hesap mı? Hangi ortamı (adres) kullanıyorlar? — kime: TPAO
- [ ] **S-14 (T-2):** "Motorin başlığı" bir GHG kaynağı mı, kaynak grubu mu? Kuyular ayrı tesis olarak tanımlanmalı mı, yoksa tek tesis (saha) altında kalem olarak mı? (S-1 kararından sonra ek:) Kuyu/ekipman satırlarının kayıt toplamı altında kırılım olarak saklanıp doğrulama Excel'inde ayrı gösterilmesi yeterli mi, yoksa ISO raporunda ya da panolarda kuyu/ekipman bazında ayrı emisyon da görülmek isteniyor mu? — kime: TPAO
- [ ] **S-15 (T-10):** "Tüm bölgeler" platformdaki tesisler mi, tesis grupları mı? — kime: TPAO
- [ ] **S-16 (T-11, D-12):** "Faaliyet kodunu doğrudan kategori olarak tanımlama" kod ile arayıp seçmek mi? (NAICS kodu faktör tanımlayıcısıdır; rapor kategorisi 4.1/4.2/4.5 olarak kalır.) Harcamalar TL mi, USD mi tutuluyor? — kime: TPAO
- [ ] **S-17 (T-6/T-7):** Excel şablonlarında hangi sütunlar var (örnek bir şablon paylaşılabilir mi)? ton ve km ayrı mı, ton-km hazır mı geliyor? Litre/bbl girilen ürünler hangileri; ham petrolün API gravitesi biliniyor mu? — kime: TPAO
- [ ] **S-18 (T-14, D-14):** Geçmiş yıllar yalnız kapsam toplamı mı, kategori kırılımı da girilecek mi? Kaç yıl geriye? Baz yıl hangisi ve doğrulanmış mı? — kime: TPAO
- [ ] **S-19 (T-13, D-6):** CO₂e'nin oluşmadığı kaydın ekran görüntüsü / adımları (hangi kategori, veritabanı, girilen değerler)? TPAO ham petrol satın alıyor mu? — kime: TPAO
- [ ] **S-22 (D-2, D-4, D-14):** Önceki doğrulanmış envanterlerde flare ve kaçak için hangi IPCC tablosu (4.2.4 gelişmiş / 4.2.5 gelişmekte olan) ve aralıktan hangi değer kullanıldı; hangi GWP seti (AR5 / AR6) kullanıldı? — kime: TPAO
- [ ] **S-29 (D-3, Ö-3):** Yakılan (flare) ve atmosfere salınan (venting) gaz hacmi ölçülüyor mu; gaz bileşimi (kromatograf) analizi var mı? — kime: TPAO
- [ ] **S-30 (D-5):** Petrol sektörü kaçak faktörlerinin (karada üretim ham petrol 0,5173 kg/bbl, doğal gaz 0,000911, depolama tankı 0,886 kg/bbl, iletim hattı 0,48) kaynağı nedir; ham petrol satırındaki 0,45 dönüşüm değeri ne anlama geliyor; kaynak CO₂ bileşeni veriyor mu? — kime: TPAO
- [ ] **S-31 (D-6):** 5.1'de raporlanmak istenen ham petrolün rafinajı (Kat. 10) mı, son kullanımda yanması (Kat. 11) mı, ikisi birden mi? Notlardaki "satın alınan ürünlerin işlenmesi" "satılan" mı demek istiyor? — kime: TPAO
- [ ] **S-32 (D-13):** Sondaj atığı ve tank dibi çamuru üçüncü tarafa mı veriliyor, yerinde mi arıtılıyor? Hidrokarbon/karbon içeriği analiz raporları var mı? — kime: TPAO
- [ ] **S-33 (D-9):** Personel servisleri sözleşmeli mi, şirket aracı mı? Rotasyonlu (ör. 14/14) çalışan saha personeli var mı? — kime: TPAO
- [ ] **S-46 (Ö-2, S-43):** Ortak girişim (ortaklı) sahalarınızı GHG envanterinde nasıl raporluyorsunuz: operatörü olduğunuz sahaların tamamını mı, yalnız ortaklık payınızı mı, ikisini birden mi? Doğrulayıcınız özkaynak (ortaklık) payı bazında ayrı bir rapor istiyor mu? Yanıt olumluysa ortaklık payı yeni bir iş olarak açılır; bu işin kapsamında değildir. — kime: TPAO

Proje Yöneticisi'ne:
- [ ] **S-2:** Excel'de satır üst sınırı ve kabul edilebilir yükleme süresi? — kime: PM

Kullanıcı kararı gerekenler (açık: yok; kapandı: S-1, S-3, S-4, S-9, S-20, S-37, S-38, S-39, S-40, S-41, S-42, S-43, S-44, S-45)
yukarıdaki "Kullanıcı kararı gerekenler" bölümündedir.

## TPAO'ya iletilecek sorular

Aşağıdaki sorular TPAO'ya olduğu gibi iletilebilir. Yanıtlar geldikçe ilgili geliştirme adımları netleşecektir.

1. Son toplantıdaki demoda gösterilen "Kaçak Emisyonlar (1.4.2)" ekranları; "İletim (boru) hattı", "Karada üretim faaliyetleri" ve "Depolama tankı" kaçak emisyon kaynakları mıdır? Bunlara ek olarak atmosfere salım (venting: ham petrol, doğal gaz, ham CO₂), kuyu testi, kuyu sondajı ve kuyu bakımı sırasındaki flare/salım kaynaklarını da girmeyi bekliyor musunuz?
2. "Ham petrol flare" ile kastettiğiniz, kuyu testinde yakılan sıvı ham petrol müdür, yoksa ham petrol üretim miktarına göre yapılan bir hesap mıdır?
3. Platforma hangi adresten (ortamdan) giriş yapıyorsunuz?
4. "Motorin başlığı" bir emisyon kaynağı mı, yoksa birden çok kaynağı toplayan bir grup mu? Kuyuları platformda ayrı tesisler olarak mı tanımlamak istersiniz, yoksa tek bir saha (tesis) altında satır olarak mı?
5. Kuyu ve ekipman satırlarının, ilgili kaynağın toplamı altında ayrı ayrı saklanması ve doğrulama Excel'inde satır satır görünmesi sizin için yeterli mi? Yoksa ISO 14064 raporunda ya da panolarda kuyu veya ekipman bazında ayrı emisyon değeri de görmek istiyor musunuz?
6. Konaklama kayıtlarının kopyalanmasında "tüm bölgeler" ifadesi platformdaki tesislerin tamamı mı, yoksa tesis grupları (bölgeler) mı anlamına geliyor?
7. "Faaliyet kodunun doğrudan kategori olarak tanımlanması" talebi, faaliyeti kodla (ör. 325998) arayıp seçebilmek mi demek? Bu kod emisyon faktörünü belirler; raporda kategori yine "Satın alınan ürün ve hizmetler", "Sermaye malları" ya da "Satın alınan hizmetler" olarak kalır. Bu harcamaları TL olarak mı, USD olarak mı tutuyorsunuz?
8. Taşımacılık için kullandığınız Excel şablonunun bir örneğini paylaşabilir misiniz? Şablonda ton ve km ayrı sütunlarda mı, yoksa ton-km hazır bir değer olarak mı geliyor? Litre veya varil (bbl) ile girilen ürünler hangileri; ham petrolün API gravitesi (ya da yoğunluğu) biliniyor mu?
9. Geçmiş yıllar için yalnız Kapsam 1, 2 ve 3 toplamlarını mı gireceksiniz, kategori kırılımını da mı? Kaç yıl geriye gidilecek? Baz yılınız hangisi ve bu yılın envanteri doğrulanmış mı?
10. Ham petrol girildiğinde CO₂e oluşmadığını gördüğünüz kaydın ekran görüntüsünü ya da adımlarını (hangi kategori, hangi veri tabanı, girilen değerler) paylaşabilir misiniz? Kurumunuz ham petrol satın alıyor mu?
11. Önceki doğrulanmış envanterlerinizde flare ve kaçak emisyonlar için IPCC'nin hangi tablosunu (gelişmiş ülkeler için olan mı, gelişmekte olan ülkeler için olan mı) ve verilen aralıktan hangi değeri kullandınız? Hangi küresel ısınma potansiyeli setini (IPCC AR5 mi, AR6 mı) kullandınız?
12. Flare'de yakılan ve atmosfere salınan (venting) gaz hacmi ölçülüyor mu? Gaz bileşimi (kromatograf) analiziniz var mı?
13. Platforma girilen petrol sektörü kaçak emisyon faktörlerinin (karada üretim ham petrol 0,5173 kg/bbl, doğal gaz 0,000911, depolama tankı 0,886 kg/bbl, iletim hattı 0,48) kaynağı nedir? Karada üretim ham petrol satırındaki 0,45 dönüşüm değeri ne anlama geliyor? Kaynak, metanın yanında CO₂ bileşeni için de faktör veriyor mu?
14. Ham petrol için raporlamak istediğiniz, satılan ham petrolün rafinerideki işlenmesinden doğan emisyon mu, son kullanımda yakılmasından doğan emisyon mu, yoksa ikisi birden mi? Notlarınızdaki "satın alınan ürünlerin işlenmesi" ifadesi "satılan ürünlerin işlenmesi" anlamında mı?
15. Sondaj atıkları ve tank dibi çamurları üçüncü bir firmaya mı veriliyor, yoksa kendi tesislerinizde mi arıtılıyor? Bu atıkların hidrokarbon veya karbon içeriğini gösteren analiz raporları var mı?
16. Personel servisleri sözleşmeli bir firmadan mı sağlanıyor, yoksa şirket araçları mı kullanılıyor? Rotasyonla (ör. 14 gün çalışma / 14 gün izin) çalışan saha personeliniz var mı?
17. Ortak girişim (ortaklı) sahalarınızı GHG envanterinde nasıl raporluyorsunuz: operatörü olduğunuz sahaların tamamını mı, yalnız ortaklık payınızı mı, yoksa ikisini birden mi? Doğrulayıcınız özkaynak (ortaklık) payı bazında ayrı bir rapor istiyor mu?
