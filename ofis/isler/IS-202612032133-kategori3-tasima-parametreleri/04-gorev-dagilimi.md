# 04 — Görev Dağılımı: IS-202612032133 kategori3-tasima-parametreleri

Yazan: Proje Yöneticisi · Dayanak: `01-analiz.md` (onaylı, 48 IK / 37 KK), `02-is-birimi.md`, `03-tasarim.md`

## Dal
`feature/IS-202612032133-kategori3-tasima-parametreleri` — her depoda **yerel** `develmaster`'dan.
Worktree: `sustable-backend/.claude/worktrees/is-202612032133`, `sustable-frontend/.claude/worktrees/is-202612032133`.
`sustable-ai`, `sustable-admin`, `media-sustable` etkilenmez (admin "emission-factors" listesi yeni faktörleri kod
değişikliği olmadan listeler).

## Temel kararlar

### K-1 Kopyaların kaynağı ve yüklenmesi (IK-1, IK-2, IK-5…IK-7, IK-10, IK-24, IK-46…IK-49)
- **Yöntem: türetilmiş yeni CSV + `CsvBackedDataMigration` + `data_init_history` V-script'i.** Kaynak CSV'ler
  (`defra_2025_yeni.csv`, `wttdefra_2025.csv`, `wtt_defra_2024.csv`) sağlama toplamına **bağlanmaz**. Gerekçe: bu
  dosyalar eski `init` düzeniyle yüklenmiş ve düzeltilmeye açık (3.3 dosyasında bilinen `MINI_DIESEL` hatası var);
  sağlama toplamına bağlanırlarsa ileride yapılacak her düzeltme uygulamanın açılmasını engeller.
- **Yeni CSV:** `src/main/resources/data/corporateEmissionData/indirectEmissions/transportationEmissions/inputCopies/defra_2025_kategori3_giris_kopyalari.csv`
  - Biçim: bugünkü 30 sütun + sona eklenen 2 sütun `ARG_3_TURKISH;ARG_3_ENGLISH` (toplam 32, `;` ayraçlı).
    Sütunlar sona eklendiği için mevcut indeksler değişmez.
  - 482 satır: 3.1 DEFRA 120 + WTT 120, 3.2 DEFRA 120 + WTT 120, 3.3 DEFRA 1 + WTT 1. Satırlar IK-46'daki kaynak
    satırlardan türetilir; `EMISSION_CATEGORY_IDENTIFIER` / `EMISSION_FACTOR_DATABASE_IDENTIFIER` sütunları kaynaktaki
    gibi kalır (migration grupları bunlardan okur).
  - Gaz değerleri (CO2E/CO2/CH4/N2O), `start`/`end`, `EMISSION_FACTOR_UNIT` ve (3.1/3.2'de) referans metni kaynak satırla
    **birebir** aynıdır.
- **Kopya kodları ve adları:**

  | Kopya | step1 / step2 / step3 | step4 kodu | step4 adı (tr / en) | Alanlar (ARG_0…ARG_3; tr / en) |
  |---|---|---|---|---|
  | 3.1/3.2 DEFRA ve WTT | kaynak satırla aynı (mevcut ağaca eklenir) | `TON_X_KM_SPLIT` | `ton x km (ton ve km ayrı)` / `tonne x km (tonne and km entered separately)` | `ton`/`tonne`, `km`/`km` |
  | 3.3 DEFRA | `EC_BUS` (mevcut) / `EC_BUS_EMPLOYEE_SHUTTLE` "Otobüs (Servis) — yolcu-km" / "Bus (Employee shuttle) — passenger-km" / `EC_BUS_EMPLOYEE_SHUTTLE_DEFAULT` "Varsayılan"/"Default" | `PASSENGER_X_KM_SHUTTLE` | `Yolcu x km` / `Passenger x km` | `Vardiya Sayısı`/`Number of Shifts`, `Sefer (km)`/`Trip (km)`, `Servise Binen Kişi Sayısı`/`Shuttle Riders per Shift`, `Çalışma Günü`/`Working Days` |
  | 3.3 WTT | `WTT_EC_BUS` (mevcut) / `WTT_EC_BUS_EMPLOYEE_SHUTTLE` / `WTT_EC_BUS_EMPLOYEE_SHUTTLE_DEFAULT` (adlar DEFRA ile aynı) | `PASSENGER_X_KM_SHUTTLE` | aynı | aynı |

  - Kodlar bilinçli olarak `…KM` ile **bitmez**: eski `enrichWttStep4` sonek eşleşmesi (`endsWith`) ileride bir DEFRA
    yüklemesinde çalışırsa mevcut `KM`/`TON_X_KM`/`PASSENGER_X_KM` birimleri kopyalara bağlanamaz (KK-38).
  - 3.3 referans metni (IK-37, X-3): DEFRA tr "DEFRA – UK Government GHG Conversion Factors for Company Reporting, 2026,
    Business travel – land > Bus > Average local bus (yolcu-km, İngiltere ortalama doluluğu)", en "… (passenger-km, UK
    average occupancy)"; WTT tr "DEFRA 2024 (yolcu-km, İngiltere ortalama doluluğu)", en "DEFRA 2024 (passenger-km, UK
    average occupancy)". Gaz değerleri ve dönem kaynak satırla aynı (DEFRA 0,10151 · 2025–2030; WTT 0,02649 · 2024–2030).
- **Migration:** `init/migration/migrations/carbon/transportation/_2025/Kategori3GirisKopyaMigration`
  (`CsvBackedDataMigration`), anahtar `defra_2025_kategori3_giris_kopyalari`. V-script sürümünü
  `python3 .claude/skills/flyway-migration/scripts/surum.py` verir (bugün öneri `V54_4__kategori3_giris_kopyalari.sql`);
  içerik yalnız `insert into data_init_history (migration_key, checksum, applied_at) values ('defra_2025_kategori3_giris_kopyalari', null, null);`.
- **`migrate()` kuralları:**
  1. Satırlar (kategori, veritabanı) çiftine göre gruplanır; her grup mevcut ağaca birleştirilir
     (`DataInitializerService.emissionStep1Map` + `EmissionStep1Service.saveEmissionExist` ya da eşdeğeri). Sabitin
     başlangıcı CSV `start`'ından alınır (dönem parametresi verilmez). **Mevcut hiçbir `emission_constant`'ın dönemi
     değişmez.**
  2. Okuyucu ARG_3'ü okur: `EmissionInitializerUtil.ConstantIndex.EmissionArgument` içine `ARGUMENT_3_TURKISH_CONTENT = 30`,
     `ARGUMENT_3_ENGLISH_CONTENT = 31`; `emissionParameterMapper` satır 32 sütunluysa ve değer doluysa ARG_3 üretir.
     30 sütunlu CSV'lerde davranış değişmez.
  3. Ön koşul: 3.1/3.2 satırlarının step1/step2/step3'ü ve 3.3'ün step1'i (`EC_BUS`, `WTT_EC_BUS`) mevcut olmalı. Yoksa
     **yeni step1/2/3 yaratılmaz**; migration açık mesajla hata verir (eksik kod listesi). Böylece sessiz eksik yükleme
     olmaz.
  4. Yükleme sonrası sayım: yeni step4 sayısı tam olarak 120/120/120/120/1/1 değilse hata.
  5. **WTT bağı açıkça kurulur** (`enrichWttStep4` / `addedWttEmission` çağrılmaz): her yeni DEFRA step4'ü için, ilgili
     WTT kategorisinde (`WTT_UPSTREAM…`, `WTT_DOWNSTREAM…`, `WTT_EMPLOYEE_COMMITTING…`) step4 kodu **aynı** olan ve
     step3/step2/step1 kodları DEFRA kodlarıyla biten **tek** yeni WTT step4'ü bulunur, `emission_wtt_id` ona yazılır.
     Aday sayısı 1 değilse hata. Yalnız yeni step4'lerin `emission_wtt_id`'si yazılır (IK-49, KK-38).
  6. 3.3 DEFRA ve WTT sabitlerinin `localizations[].description` alanına faktör açıklaması yazılır (X-3): tr
     "Ortalama doluluk varsayımlı yolcu-km faktörüdür; gerçek doluluk ve araç-km biliniyorsa araç-km ya da yakıt bazlı
     yöntem daha temsil edicidir.", en "Passenger-km factor with an average-occupancy assumption; if actual occupancy and
     vehicle-km are known, a vehicle-km or fuel-based method is more representative."
- **Denetlenebilir eşitlik (IK-24, KK-2):** türetilmiş CSV ile kaynak CSV satırlarını karşılaştıran birim testi
  (DB'siz) ve yükleme sonrası DB ↔ CSV eşitliğini doğrulayan entegrasyon testi. Bakım kuralı
  `.claude/rules/emission-calculator.md`'ye yazılır: "DEFRA taşıma faktörleri güncellendiğinde
  `inputCopies/…` CSV'si de yeni migration ile güncellenir".

### K-2 Giriş biçimi rehberi — UX-1 kararı (tek kaynak backend)
- Yeni backend sınıfı `service/calculator/input/EmissionInputGuide` (enum). Step4 koduna göre çözülür:

  | `inputKind` | step4 kodu | Fiziksel birim (tr / en) | Yöntem notu | Alan yardımları |
  |---|---|---|---|---|
  | `FREIGHT_SPLIT` | `TON_X_KM_SPLIT` | `ton x km` / `tonne x km` | `03-tasarim.md` E-2 "methodNotice.freight" tr/en metni | ARG_0 = "ton", ARG_1 = "km" yardımı (E-2 tablosu) |
  | `SHUTTLE` | `PASSENGER_X_KM_SHUTTLE` | `yolcu x km` / `passenger x km` | E-2 "methodNotice.shuttle" tr/en metni | ARG_0…ARG_3 = Vardiya, Sefer (km), Kişi, Çalışma Günü yardımları (E-2 tablosu) |

- Metinler `03-tasarim.md` E-2'den **aynen** alınır; dil `SystemLanguage.getUserLoginLanguage()` ile seçilir
  (`LocalizationUtil` ile aynı kaynak).
- Kullanıldığı yerler: step4 yanıtı (ekran tooltip'i ve yöntem notu), Excel şablonu başlık yorumları, doğrulama
  Excel'i birim sütunu, hesap yanıtındaki `activityUnit`. Ekran ve Excel aynı metni gösterir (KK-28, KK-29).
- FE'de yalnız **ekrana özgü** metinler locale anahtarı olarak durur: E-1 bilgi notu
  (`ghgSource.create.transportCopyNotice.*`), `missingArgument`, E-3 çip metinleri. `methodNotice.*` anahtarları FE'ye
  **eklenmez** (metin backend'den gelir).

### K-3 Çok satırlı Excel döneminin saklanması — UX-2 kararı (normalize saklama)
- Tanım — **çarpım formüllü çok alanlı birim:** step4'ün en az 2 `emission_parameter`'ı var VE hesabı standart çarpım
  dalına gider. Hariç: `STOK_`/`WTT_STOK_` birimleri; kaçak gaz `DOLUM_YAPILMIS_GAZLAR`; atık su arıtma
  (`WasteWaterTreatmentEmissionCalculateService`'e giden kategori); Tanap (step1 `SE_CUSTOM_NATURAL_GAS`). Bu kural tek
  bir yardımcıda (`EmissionInputRules.isProductFormulaMultiArg(EmissionStep4)` gibi) yazılır; Excel'in iki yolu, sapma ve
  `activityAmount` aynı yardımcıyı kullanır (IK-18, IK-19, IK-41, IK-42).
- Bu birimlerde Excel'den gelen bir dönemde:
  - **tek satır** varsa alanlar olduğu gibi saklanır, `rowCount = null`;
  - **≥ 2 satır** varsa: `arg0 = Σ(satır çarpımı)`, birimde tanımlı diğer alanlar = `1`, `rowCount = n`. Saklanan
    alanların çarpımı her zaman Σ(satır çarpımı)'dır; önizleme → kaydet akışında FE'nin geri gönderdiği değerler sonucu
    değiştirmez (KK-12, KK-13, KK-14, KK-25, KK-26).
- Diğer birimler (tek alanlı, `STOK_`, özel formüllü) bugünkü gibi alan alan toplanır (KK-6, KK-27).
- `rowCount` `company_emission`'a **yazılmaz** (şema değişikliği yok). Yalnız önizleme yanıtında, kaydetme isteğinde ve
  bekleyen kaydın `request_json`'unda taşınır.
- Gösterim sonucu:
  - E-3: `rowCount ≥ 2` → alan çipleri yerine `{{n}} satır` çipi + faaliyet miktarı çipi.
  - E-4: `rowCount ≥ 2` → `{{n}} satır` çipi; alan değerleri **salt okunur** (onaylayan değeri düzeltemez, gerekirse
    reddeder; açıklama ve dönem düzenlenebilir kalır).
  - E-5 ve kayıt listeleri: kayıt alanları saklandığı gibi görünür (`arg0 = Σ`, diğerleri `1`). Kabul edilen sınırlama;
    Riskler R-4.

## API sözleşmesi
Tüm uçlar mevcuttur; **yeni uç yok**. Yetki ifadeleri değişmez. Yeni alanlar **eklemedir**; eski istemciler etkilenmez.
FE yolları `/api/v1` öneki taşımaz.

### 1. `GET /api/v1/emission/data/step4?step3Id={id}[&period=]` — yanıt alanı eklenir
- **Yetki:** değişmez (oturum açmış kullanıcı; metot düzeyi `@PreAuthorize` yok).
- **Yanıt:** `RestResponse` → `body.content: LocalizationUnitDto[]`

  | Alan | Tür | Not |
  |---|---|---|
  | `localization` | `{id: number, name: string}` | mevcut |
  | `arg0`…`arg3` | `string \| null` | mevcut alan etiketleri |
  | `identifier` | `string` | **yeni** — step4 kodu |
  | `inputKind` | `"FREIGHT_SPLIT" \| "SHUTTLE" \| null` | **yeni** — K-2 |
  | `methodNote` | `string \| null` | **yeni** — kullanıcı dilinde yöntem notu; `inputKind` null ise null |
  | `arg0Help`…`arg3Help` | `string \| null` | **yeni** — alan yardım metni; `inputKind` null ise null |
- **Davranış:** `period` verilirse mevcut filtre çalışır (kopyaların yalnız 2025+ sabiti var). carbon `period`
  göndermiyor; bu korunmalı (R-6).
- **KK:** KK-1, KK-7, KK-8, KK-28, KK-29, KK-30, KK-35. Etkilenen diğer çağıran: `platform/carbon` simülasyon
  (`add-scenario-dialog.tsx`) — ek alanlar zararsız.

### 2. `POST /api/v1/emission-ghg-source/template` — şablon düzeni
- **Yetki:** değişmez (`hasAccessCompany` + `hasAccessEmissionGhgSource` + `DATA_ENTRY_ROLES`).
- **İstek/yanıt:** değişmez (Excel dosyası).
- **Davranış (X-1):**
  - Dönem (F) sütunundan sonra birimde tanımlı **her** alan (ARG_0…ARG_3, en fazla 4) başlık yazılır; "Açıklama" her
    zaman son alan sütunundan sonra gelir (bugünkü 4 alanlı birimleri de düzeltir).
  - Başlık yorumları: alan başlıklarına `arg{n}Help`, "Emisyon Faktörü Bilgileri" (E) başlığına `methodNote` (yalnız
    `inputKind` dolu ise); "Dönem" yorumuna ek cümle ve "Açıklama" yorumu tüm birimler için (metinler X-1). Yorum kutusu
    4 sütun × 6 satır.
  - Alan sütunları en az 18, "Açıklama" en az 40 karakter genişlik.
- **KK:** KK-10, KK-11, KK-28, KK-29.

### 3. Excel okuma — `POST /api/v1/emission-calculator/ghg-source/import` ve `POST /api/v1/emission-calculator/calculate/bulk-excel`
- **Yetki:** değişmez (import: `hasAccessCompany` + `USER_ROLES`; bulk: `hasAccessCompany` + `hasAccessFacility` +
  mevcut rol). Kaynak ataması (KK-20), kilit/`ERR446` (KK-18) mevcut kontrollerle kalır.
- **İstek:** değişmez (multipart).
- **Ortak satır kuralları (iki yol aynı):**
  - Alan hücreleri F'den sonra sırayla okunur (birimin alan sayısı kadar), sonraki hücre "Açıklama"dır.
  - Atlanan satırlar bugünkü koşulla aynıdır (import: A ve B boş; bulk: başlık, A+B+F boş ya da F boş). Ayrıca birimde
    tanımlı **tüm** alan hücreleri ve "Açıklama" boş olan satır "veri yok" sayılır ve atlanır (KK-17, S-PY-1 kararı).
    Alan hücrelerinden biri ya da birkaçı boş olan (**kısmen** boş; yalnız açıklaması dolu satır dahil) satır dosyanın
    tamamını reddeder: **`ERR577`** (aşağıda). Bulk yolundaki "ARG_0 boşsa satırı atla" davranışı kalkar.
  - Negatif alan değeri → **`ERR579`** (satır no + alan adı), toplamadan **önce** satır bazında kontrol edilir; hiçbir
    satır kaydedilmez. Ekrandaki hesap/kayıt yolunda `ERR064` değişmez.
  - Atlanmayan hiçbir veri satırı yoksa (ör. doldurulmamış şablon) iki yol da **`ERR578`** ile reddeder.
  - bulk-excel'de yıllık dönem için de birden çok satır kabul edilir ve aylık dönemle aynı biçimde birleşir (K-3;
    `ERR259` kuralı kalktı, kullanıcı kararı B-2). Tek yıl (`ERR257`) ve yıllık/aylık karışmama (`ERR258`) kuralları
    sürer.
  - Toplama K-3'e göre: çarpım formüllü çok alanlı birimde satır çarpımlarının toplamı + normalize saklama; diğer
    birimlerde alan alan toplama (bugünkü gibi).
  - Açıklama birleştirme: boş olmayan, tekrar etmeyen açıklamalar dosya sırasıyla mevcut `", "` ayracıyla birleşir
    (import'ta dönem bazında — bugünkü gibi; bulk'ta dosyadaki tüm satırlardan tek metin).
- **bulk-excel yanıtı** (`CompanyEmissionRespDto`): `description` = birleştirilmiş açıklama (bugün yalnız ilk satırınki);
  `emissionList[]` 5. maddedeki ek alanları taşır (`rowCount` dahil).
- **Hata kodları:**

  | Kod | Sabit (öneri) | tr | en | Parametre |
  |---|---|---|---|---|
  | `ERR577` (yeni) | `EMISSION_EXCEL_ARGUMENT_EMPTY` | `{0}. satırdaki "{1}" değeri boş olamaz. Lütfen excelinizi kontrol ediniz.` | `The "{1}" value in row {0} cannot be empty. Please check your excel.` | `{0}` Excel satır no (başlık = 1), `{1}` alan başlığı (kullanıcı dili) |
  | `ERR579` (yeni) | `EMISSION_EXCEL_ARGUMENT_NEGATIVE` | `{0}. satırdaki "{1}" değeri negatif olamaz. Lütfen excelinizi kontrol ediniz.` | `The "{1}" value in row {0} cannot be negative. Please check your excel.` | `ERR577` ile aynı |
  | `ERR578` (yeni) | `EMISSION_EXCEL_NO_DATA` | Excel dosyasında veri içeren satır bulunamadı. Lütfen excelinizi kontrol ediniz. | No data rows were found in the Excel file. Please check your excel. | — |
  | `ERR259` (kalktı) | `BULK_CALC_ANNUAL_MULTIPLE_RECORDS` | Artık verilmez; sabit "kullanılmıyor" diye işaretli, numara yeniden verilmez | | |
  | mevcut | `FACILITY_NOT_FOUND`, `BULK_CALC_MULTIPLE_YEARS` (`ERR257`), `BULK_CALC_MIXED_PERIOD_TYPE` (`ERR258`), `BULK_CALC_PERIOD_YEAR_MISMATCH`, kilit, `ERR446` | değişmez | | |

  Kod `ERR577`'dir (600 bloğu ortak istek hatalarına ayrılmış; bkz. Değişiklik kaydı). FE kodu numaraya bağlı değil;
  mesaj sunucudan gelir.
- **KK:** KK-11, KK-12, KK-13, KK-14, KK-16, KK-17, KK-18, KK-20, KK-25, KK-26, KK-27, KK-34.

### 4. `POST /api/v1/emission-calculator/calculate/save` — istek alanı eklenir
- **Yetki:** rol ifadesi değişmez. **IDOR düzeltmesi (kullanıcı kararı):** GHG kaynağı `ghgSourceId` + `companyId` ile
  yüklenir; başka şirketin kaynağı mevcut **`ERR066`** (`GHG_SOURCE_NOT_FOUND`) ile reddedilir, kayıt oluşmaz.
- **İstek:** `consumptionList[]` (`ConsumptionRequest`) içine **`rowCount: number | null`** (isteğe bağlı). Hesaba
  katılmaz; onay akışında `request_json`'a yazılır. FE bulk önizlemesinden gelen değeri aynen geri gönderir.
- **KK:** KK-14, KK-19.

### 5. Hesap yanıtı — `POST /api/v1/emission-calculator/calculate`, `…/calculate/bulk-excel` (ve `…/calculate/save` yanıtı)
- **Yetki:** rol ifadeleri değişmez. `/calculate`'te de kaynak şirket kapsamında yüklenir; başka şirketin kaynağı
  **`ERR066`** ile reddedilir. Veri girişçisi `/calculate`'te de yalnız atandığı kaynağı kullanabilir
  (`validateDataEntryGhgSourceAccess`, mevcut erişim reddi). bulk-excel yetkisi değişmez.
- **Yanıt** `emissionList[]` (`EmissionCalculateDetailDto`) ek alanları:

  | Alan | Tür | Ne zaman dolu |
  |---|---|---|
  | `activityAmount` | `number \| null` | Yalnız çarpım formüllü çok alanlı birimde: saklanan alanların çarpımı (= Σ satır çarpımı) |
  | `activityUnit` | `string \| null` | `activityAmount` ile birlikte: `EmissionInputGuide` fiziksel birimi, yoksa step4'ün yerelleştirilmiş adı (ör. 3.4 "Yolcu x km") |
  | `rowCount` | `number \| null` | Excel'de aynı dönemde ≥ 2 satır birleştiyse satır sayısı |
  | `activityAmountDeviationPercent` | `number \| null` | Sapma (K-4) |
  | `activityAmountDeviation` | `number \| null` | Sapma referans değeri (normalize edilmiş) |
  - `arg3`/`arg3Dto` mevcut; FE gösterir.
- **Sapma (K-4, IK-42, IK-43):** çarpım formüllü çok alanlı birimde sapma yalnız faaliyet miktarı üzerinden hesaplanır.
  Referans = önceki kaydın (DB) ya da istekteki önceki dönemin alan çarpımı; aylık ↔ yıllık ×12/÷12 yalnız çarpıma
  uygulanır. Bu birimlerde `arg0…arg3DeviationPercent` ve `arg0…arg3Deviation` **null** döner; `hasDeviation`
  `activityAmountDeviationPercent`'ten belirlenir. Diğer birimlerde bugünkü alan bazlı sapma aynen kalır.
- **KK:** KK-3, KK-4, KK-8, KK-9, KK-12, KK-13, KK-14, KK-25, KK-26, KK-27, KK-32, KK-33.

### 6. `GET /api/v1/pending-emission/list`, `GET /api/v1/pending-emission/list/my` — yanıt alanı eklenir
- **Yetki:** değişmez.
- **Yanıt** `PendingCompanyEmissionDto`:
  - `arguments[]` (`PendingEmissionArgumentDto`) içine **`argument: "ARG_0" | "ARG_1" | "ARG_2" | "ARG_3"`**; liste
    ARG_0 → ARG_3 sırasıyla döner. (Bugün sıra `HashSet` sırasıdır; FE indeksle eşlediği için 4 alanlı Servis'te alanlar
    karışabilir.)
  - **`rowCount: number | null`** — `request_json`'daki ilk tüketimin `rowCount`'u.
- `POST /api/v1/pending-emission/{id}/approve` isteği değişmez (`arg0…arg3`); FE değerleri `argument` alanına göre
  gönderir. Onayda emisyon K-3 değerleriyle yeniden hesaplanır.
- **KK:** KK-19.

### 7. `POST /api/v1/emission-calculator/calculate/admin-update` — değişmez
- Alanlar `arg0Unit…arg3Unit` ile adlandırılmış geliyor; FE yalnız zorunluluk doğrulamasını düzeltir. Negatif değer
  mevcut `ERR064` (Excel dışı yol).
- **KK:** KK-15, KK-16, KK-21.

### 8. Raporlar (uç değişmez)
- **ISO doğrulama Excel'i** (`Iso14064VerificationExcelUtils`): birim sütunu, step4 `EmissionInputGuide`'da varsa
  fiziksel birim (`ton x km` / `yolcu x km`, kullanıcı dili), yoksa bugünkü gibi. Faaliyet verisi ve referans sütunu
  mevcut kodla doğru gelir (`getActivityData` çarpım; referans sabitten). → KK-22, KK-31, KK-6.
- **ISO 14064-1 Word** (`Iso14064ReportUtils`): kod değişikliği beklenmez; yeni kaynaklar kategori satırlarına ve
  toplamlarına, Servis referansı faktör kaynak tablosuna veriyle girer. Backend bunu testle doğrular. → KK-23, KK-31.

## Veri değişiklikleri
- **Şema:** yok (`company_emission`, `pending_company_emission` değişmez).
- **Referans veri:** 482 step4 (+ parametre, sabit, gaz sabiti, sabit referansı), 3.3 için 2 step2 + 2 step3; yalnız
  K-1 migration'ı ile.
- **Flyway:** 1 V-script (`data_init_history` kaydı). **Java veri migration'ı:** 1 sınıf.
- **Mevcut kayıtlar:** değişmez; yeniden hesaplama yok (IK-12). D-1 öncesi çok satırlı Excel kayıtları kendiliğinden
  düzelmez (IK-45) → sürüm notu.

## Görevler
| # | Ajan | Depo | Görev | Bağımlılık | KK |
|---|---|---|---|---|---|
| G-1 | backend-developer | sustable-backend | **Kopya referans verisi (K-1):** türetilmiş CSV (482 satır, 32 sütun), ARG_3 okuma desteği, `Kategori3GirisKopyaMigration` + V-script, açık WTT bağı, Servis sabit açıklaması. Testler: CSV ↔ kaynak CSV birim testi (sayı, kod, gaz değerleri, dönem, referans); entegrasyon testi: kopya sayıları ve runner'ın ikinci çalışmasında değişmezlik, DB ↔ CSV eşitliği, WTT bağları, mevcut `TON_X_KM`/`KM`/`PASSENGER_X_KM` ve "Özel > Servis" step4'lerinin `emission_wtt_id` ve sabitlerinin değişmediği; `/calculate` ile KK-3, KK-4, KK-5, KK-9, KK-36 değerleri (CSV değerlerine göre) ve tek alanlı mevcut birimle aynı girdide eşitlik | — | KK-1, KK-2, KK-3, KK-4, KK-5, KK-6, KK-7, KK-8, KK-9, KK-35, KK-36, KK-37, KK-38 |
| G-2 | backend-developer | sustable-backend | **Giriş rehberi ve step4 yanıtı (K-2):** `EmissionInputGuide` (metinler 03-tasarim E-2'den), `LocalizationUnitDto` ek alanları (sözleşme §1) | G-1 kodları (`TON_X_KM_SPLIT`, `PASSENGER_X_KM_SHUTTLE`) | KK-28, KK-29, KK-30 |
| G-3 | backend-developer | sustable-backend | **Excel (sözleşme §2, §3, §4):** şablonda ARG_3 + "Açıklama" son sütun + başlık yorumları + genişlik; iki okuma yolunda ortak satır kuralları (tamamen boş satır atlanır, kısmen boş satır `ERR577`, negatif `ERR579` toplamadan önce, veri satırı yoksa `ERR578`, bulk'ta yıllık çoklu satır), `isProductFormulaMultiArg` yardımcısı, K-3 normalize toplama ve `rowCount`, bulk `description` birleştirme; `ERR577` ekleme (`hata-kodu-ekle`; tr `\uXXXX` kaçışlı). Testler: KK-11, KK-12, KK-13, KK-14 (önizleme + kaydet), KK-16, KK-17, KK-25, KK-26, KK-27 (önceki sürümle aynı), KK-34; kilit (KK-18) ve atanmamış kaynak (KK-20) regresyonu | G-2 (yorum metinleri) | KK-10, KK-11, KK-12, KK-13, KK-14, KK-16, KK-17, KK-18, KK-20, KK-25, KK-26, KK-27, KK-28, KK-29, KK-34 |
| G-4 | backend-developer | sustable-backend | **Hesap yanıtı, sapma ve onay (sözleşme §5, §6):** `activityAmount`, `activityUnit`, `rowCount`, `activityAmountDeviation*`; çarpım üzerinden sapma ve normalizasyon; `PendingEmissionArgumentDto.argument` + ARG sırası + `rowCount`; onay akışında 2/4 alanlı kopya kaydının beklemeye düşmesi ve onay sonrası hesap. Testler: KK-32, KK-33, KK-19, KK-21 (admin-update ile kopya kaydı) | G-3 yardımcısı | KK-3, KK-9, KK-15, KK-19, KK-21, KK-32, KK-33 |
| G-5 | backend-developer | sustable-backend | **Raporlar ve belgeler:** doğrulama Excel'i birim sütunu (§8); Word ve doğrulama Excel'i için KK-22, KK-23, KK-31 testi/doğrulaması (tek alanlı mevcut satırların değişmediği dahil, KK-6); API dokümanı (`api-dokumani`: step4 ek alanları, hesap yanıtı ek alanları, Excel kuralları, `ERR577`/`ERR578`/`ERR579`; `PENDING_EMISSION_APPROVAL_API.md` ve `GHG_SOURCE_DEVIATION_THRESHOLD_API.md` güncellemesi, `docs/README.md` indeksi); `.claude/rules/emission-calculator.md` (çok alanlı Excel kuralı, kopya bakım kuralı), `AGENTS.md` emission satırına `EmissionInputGuide`; IK-45 sürüm notu metni `05-gelistirme-backend.md`'de | G-1…G-4 | KK-6, KK-22, KK-23, KK-31 |
| G-6 | frontend-developer | sustable-frontend | **Tipler ve E-1 bilgi notu** (`platform/carbon`): `IUnit` (`identifier`, `inputKind`, `methodNote`, `arg0Help…arg3Help`), hesap sonucu (`activityAmount`, `activityUnit`, `rowCount`, `activityAmountDeviation*`), bekleyen kayıt (`arguments[].argument`, `rowCount`) tipleri; GHG kaynağı tanımında seçili step4'ün `inputKind`'ine göre `transportCopyNotice.freight`/`.shuttle` `Alert`'i; tr/en locale anahtarları (yalnız ekrana özgü olanlar, K-2) | §1 sözleşmesi | KK-1, KK-7, KK-30, KK-35 |
| G-7 | frontend-developer | sustable-frontend | **E-2 hesaplama formu:** tanımlı her alan için zorunluluk (`schema.shape` düzeltmesi, tüm birimler), `missingArgument` snackbar'ı (alan + dönem), çok alanlı birimde yeni dönem satırı alanlarının boş açılması (`reducer.ts`), sütun başlığında `arg{n}Help` tooltip'i, `methodNote` doluysa tablo üstü `Alert`; 4 sütunlu Servis görünümü | §1 sözleşmesi | KK-3, KK-4, KK-8, KK-9, KK-15, KK-16, KK-28, KK-29 |
| G-8 | frontend-developer | sustable-frontend | **E-3 sonuçlar / Excel önizlemesi:** alan çiplerinde arg3 ve değeri 0 olan alanlar da görünür; `activityAmount` doluysa miktar çipi (`activityUnit`); `rowCount ≥ 2` ise alan çipleri yerine `{{n}} satır` çipi; çarpım birimlerinde tek satırlık sapma gösterimi (`activityAmountDeviationPercent`, uyarı rengi miktar çipinde); `excel-calculate-dialog.tsx`'te açıklama alanına yanıt `description`'ının ön dolması ve `consumptionList[].rowCount`'un kaydetme isteğine aynen aktarılması | §4, §5 sözleşmesi | KK-12, KK-13, KK-14, KK-25, KK-26, KK-27, KK-32, KK-33, KK-34 |
| G-9 | frontend-developer | sustable-frontend | **E-4 / E-5:** onay diyaloğunda alanların `arguments[].argument`'a göre `arg0…arg3`'e eşlenmesi (indeks değil), her alan zorunlu (`missingArgument`), `rowCount ≥ 2` ise `{{n}} satır` çipi ve alanlar salt okunur; admin kayıt güncellemede tanımlı her alan zorunlu | §6, §7 sözleşmesi | KK-15, KK-19, KK-21 |

Her geliştirici kendi `05-gelistirme-<alan>.md` raporunda karşıladığı KK'leri bu numaralarla yazar.

## Paralel çalışma
- **Grup A (aynı anda başlar):** backend-developer G-1 → G-2 → G-3 → G-4 → G-5 (tek worktree, sırayla);
  frontend-developer G-6 → G-7 → G-8 → G-9 (sözleşmeye göre; backend beklenmez).
- FE, backend bitmeden yerel denemede ek alanları sahte veriyle doğrulayabilir; uçtan uca deneme (lokal-e2e) G-1…G-4
  tamamlandıktan sonra yapılır.
- **QA** (06) yalnız iki taraf da bittikten sonra; KK-24 kaldırıldığı için 37 KK test edilir. Yerel/test DB'de "2026"
  değerleri olmadığından beklentiler CSV değerlerine göre kurulur (KK-3, KK-9).
- **Kod İnceleyici** backend diff'inde `yetki-denetcisi`'ni çalıştırır (yetki değişmiyor; yine de Excel yolları ve
  onay DTO'su için).

## KK → görev kontrol tablosu
| KK | Görev | KK | Görev |
|---|---|---|---|
| KK-1 | G-1, G-6 | KK-20 | G-3 |
| KK-2 | G-1 | KK-21 | G-4, G-9 |
| KK-3 | G-1, G-4, G-7 | KK-22 | G-5 |
| KK-4 | G-1, G-7 | KK-23 | G-5 |
| KK-5 | G-1 | KK-25 | G-3, G-8 |
| KK-6 | G-1, G-5 | KK-26 | G-3, G-8 |
| KK-7 | G-1, G-6 | KK-27 | G-3, G-8 |
| KK-8 | G-1, G-7 | KK-28 | G-2, G-3, G-7 |
| KK-9 | G-1, G-4, G-7 | KK-29 | G-2, G-3, G-7 |
| KK-10 | G-3 | KK-30 | G-2, G-6 |
| KK-11 | G-3 | KK-31 | G-5 |
| KK-12 | G-3, G-8 | KK-32 | G-4, G-8 |
| KK-13 | G-3, G-8 | KK-33 | G-4, G-8 |
| KK-14 | G-3, G-8 | KK-34 | G-3, G-8 |
| KK-15 | G-4, G-7, G-9 | KK-35 | G-1, G-6 |
| KK-16 | G-3, G-7 | KK-36 | G-1 |
| KK-17 | G-3 | KK-37 | G-1 |
| KK-18 | G-3 | KK-38 | G-1 |
| KK-19 | G-4, G-9 | KK-24 | kaldırıldı |

Sahipsiz KK yok (37/37).

## Riskler
- **R-1 Migration açılışı durdurabilir.** K-1 ön koşulu ya da sayım tutmazsa `DataMigrationRunner` hatası uygulamanın
  açılmasını engeller (bilinçli: sessiz eksik yükleme yerine). Üretim/müşteri ortamlarına çıkmadan önce salt okunur bir
  kontrol sorgusu (3.1/3.2'de DEFRA altında `TON_X_KM` step4 sayısı 120'şer, `EC_BUS`/`WTT_EC_BUS` var) backend raporunda
  verilmeli; Direktör deploy öncesi çalıştırır. Kod tabanı aynı V2 referans verisine dayandığı için sorun beklenmez.
- **R-2 V-script sürüm çakışması:** başka dal `V54_4`'ü alabilir; `surum.py` merge öncesi yeniden çalıştırılır
  (`out-of-order=true` sıra dışı uygulamaya izin veriyor).
- **R-3 Onay diyaloğunda alan sırası:** bugün `arguments` `HashSet` sırasıyla geliyor ve FE indeksle eşliyor; 3.4
  Havayolu gibi mevcut 2 alanlı birimlerde de gizli hata. §6 sözleşmesi bunu düzeltir; FE ve BE birlikte gitmeli
  (FE `argument` alanını beklerken eski backend'e karşı çalışmaz → aynı sürümde yayın).
- **R-4 Normalize saklamanın görünümü:** çok satırlı Excel kaydı admin güncelleme ekranında, kayıt listesinde ve
  "argüman geçmişi"nde `ton = Σ(t×km), km = 1` biçiminde görünür. Hesap, rapor ve sapma doğrudur; açıklama satır
  açıklamalarını taşır. Kalıcı işaret için `company_emission`'a kolon gerekir; bu işte yapılmadı.
- **R-5 Excel'de boş alan kuralı (S-PY-1 ile kapandı):** şablon her tesis için Dönem'i dolu getirir; alanları ve
  açıklaması tamamen boş tesis satırları atlanır, yalnız kısmen boş satır `ERR577` verir. Kalan risk: kullanıcı veri
  girmediği satıra yalnız açıklama yazarsa dosya reddedilir (bilinçli, KK-17).
- **R-6 Dönem filtreli faktör listesi:** `step2/3/4` uçları `period` verilirse yalnız o dönemi kapsayan sabitli
  birimleri döner; kopyaların yalnız 2025+ sabiti var. carbon bugün `period` göndermiyor (satırlar yorumda); açılırsa
  2025 öncesi için kopyalar listede görünmez (KK-36'ya ters düşer).
- **R-7 Yerel/test değerleri:** "2026" DEFRA değerleri V2'de yok; yerelde kopya ile mevcut faktör 2025'te farklı
  sonuç verir. KK-3/KK-9 testleri CSV değerleriyle kurulur; "üretimde eşittir" karşılaştırması yerelde yapılmaz.
- **R-8 Bakım:** ileride yeni bir DEFRA taşıma dosyası eklenirse kopya CSV'si unutulabilir. G-1 testi yalnız
  `defra_2025_yeni` ile eşitliği bağlar; kural `.claude/rules/emission-calculator.md`'ye yazılır (IK-24).
- **R-9 Performans:** Excel yollarında ek iş satır başına çarpım; ihmal edilebilir. Sapma için yeni sorgu yok (önceki
  kayıt zaten tek satır okunuyor).
- **Kapsam dışı not (Direktör):** `employeeCommutingTransportation/defra_2025_yeni.csv`'de
  `EC_CARS_BY_MARKET_SEGMENT_MINI_DIESEL` satırının dönem sonu ve birimi hatalı (01-analiz §8). Bu işte dokunulmaz.

## Açık sorular
Yok.

**Kapanan sorular**
- [x] S-PY-1 — İş Analisti kararı, `01-analiz.md` IK-22 ve KK-17: tüm giriş alanları ve açıklaması boş Excel satırı
  atlanır; kısmen boş satır (yalnız açıklamalı satır dahil) dosyayı `ERR577` ile reddeder. §3 ve G-3 buna göre.

## Değişiklik kaydı
- **2026-12-03 — Hata kodu ve S-PY-1.**
  - Neden: Backend Developer (`05-gelistirme-backend.md`) boş Excel alanı hatasına `ERR605` yerine `ERR577` verdi.
    `hata-kodu-ekle` kuralına göre 600 bloğu (`ERR600`–`ERR604`) ortak istek hatalarına ayrılmış; domain hatası
    oraya eklenmez. Sabit adı (`EMISSION_EXCEL_ARGUMENT_EMPTY`), tr/en mesajlar ve parametreler değişmedi. FE kodu
    hata numarasına atıf yapmıyor (Direktör kontrol etti). Ayrıca S-PY-1 İş Analisti kararıyla kapandı (KK-17).
  - Değişen: §3 satır kuralları ve hata tablosu, G-3, G-5, R-5, Açık sorular.
  - Etkilenen görevler: G-3 ve G-5 (backend, zaten bu biçimde uygulandı). FE görevlerinde (G-6…G-9) değişiklik yok.
- **2026-12-04 — Onay kapısı 2 öncesi düzeltmeler (`05-gelistirme-backend.md` B-2, B-5, B-6 ve yetki ek işi).**
  - Neden: İnceleme bulguları ve kullanıcı kararları.
    - Excel'de veri satırı olmayan dosya `ERR578` ile reddediliyor; önceden import hatasız dönüyordu, bulk `ERR001`
      veriyordu.
    - Excel'deki negatif değer için satır no ve alan adını veren `ERR579` eklendi; ekran yolunda `ERR064` aynı kaldı.
    - bulk-excel yıllık dönemde birden çok satırı kabul ediyor (`ERR259` kalktı).
    - `/calculate` ve `/calculate/save`, başka şirketin GHG kaynağını `ERR066` ile reddediyor (IDOR düzeltmesi).
    - FE bu kodlara atıf yapmıyor (Direktör kontrol etti).
  - Değişen: §3 satır kuralları ve hata tablosu, §4 ve §5 yetki, §7, G-3, G-5.
  - Etkilenen görevler: G-3, G-4, G-5 (backend, uygulandı). FE görevlerinde değişiklik yok.
  - Not: KK-16'nın "Excel'de `ERR064`" ifadesi artık `ERR579` ile karşılanıyor. KK metnini yalnız İş Analisti
    güncelleyebilir; QA, KK-16'nın Excel kısmını `ERR579` ile doğrular.
- **2026-12-04 — Hata kodları yeniden numaralandı (çakışma).**
  - Neden: Bu dalın aldığı kodlar `test` ve `pcaf-yeniden-yazim` dallarında başka hatalara verilmişti. Merge'de aynı
    numara iki ayrı hata anlamına gelirdi.
  - Yeni numaralar:
    - boş Excel alanı: `ERR572` → `ERR577`;
    - dolu veri satırı yok: `ERR573` → `ERR578`;
    - Excel'de negatif değer: `ERR574` → `ERR579`.
  - Sabit adları, mesajlar ve parametreler değişmedi. Önceki kayıtlarda geçen numaralar da yenileriyle düzeltildi
    (`ERR605` → `ERR577` kaydı dahil). FE bu kodlara atıf yapmıyor.
  - Değişen: §3 hata tablosu ve satır kuralları, G-3, G-5, R-5, kapanan sorular, değişiklik kaydı.
  - Etkilenen görevler: G-3, G-5 (backend).
