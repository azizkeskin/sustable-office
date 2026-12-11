# 01 — Analiz: IS-202612032133 kategori3-tasima-parametreleri

Yazan: İş Analisti · Sürüm: onaylı. Onay kapısı 1 geçti (2026-12-03). İş Birimi düzeltmeleri D-1…D-7 ve
öneriler Ö-1, Ö-6, Ö-7, Ö-8 işlendi; tüm açık sorular kapandı.

**Değişiklik notu (onay sonrası netleştirme, kapsam değişmedi):** UI/UX soruları `03-tasarim.md` UX-3…UX-5
karara bağlandı.
- UX-3: KK-16'daki hata metni mevcut `ERR064` ("Emisyon değeri negatif olamaz") olarak düzeltildi. Sıfırın kabulü
  değişmedi.
- UX-4: IK-16 ve KK-15'e, çok alanlı birimlerde yeni dönem satırı alanlarının boş açılması eklendi. Bu, IK-16'daki
  zorunluluğun uygulanma biçimidir.
- UX-5: 3.1/3.2 yardım metnindeki "birden çok sevkiyat için Excel" yönlendirmesi IK-29'a eklendi. Kaynağı IK-18 ve
  S-2(a).
- S-PY-1 (`04-gorev-dagilimi.md`): IK-22 ve KK-17'ye eklendi. Tüm giriş alanları ve açıklaması boş Excel satırı
  "veri yok" sayılır ve atlanır. Kısmen boş satır yine reddedilir.

**Değişiklik notu 2 (inceleme sonrası kullanıcı kararları, 2026-12-04):**
- B-2 (`07-inceleme.md`), kullanıcı: "Yıllıkta da izin ver." Veri girişçisinin toplu Excel'i (bulk-excel) yıllık
  dönemde de aynı kaynak/tesis için çok satırı kabul eder ve satır çarpımlarını toplar; iki Excel yolu aynı
  davranır. IK-18 ve KK-14 güncellendi; IK-50 ve KK-39 eklendi.
- Yetki, kullanıcı: "Bu dalda düzelt." Hesap/kayıt uçlarında GHG kaynağı şirket kapsamıyla yüklenir; `/calculate`
  ucuna veri girişçisi atama kontrolü eklenir. Bu açık bu işten önce de vardı ve bu dalda düzeltiliyor. IK-51 ve
  KK-40 eklendi.
- YB-1 (`07-inceleme.md` tekrar kontrol): IK-50 netleştirildi. Yıllık "tek satır" sınırı tüm birimlerde kalkar.
  Birleştirme aylıktaki kuralla aynıdır: çarpım formüllüde satır çarpımlarının toplamı, diğerlerinde mevcut alan alan
  toplama. Bu, kullanıcının "iki Excel yolu aynı davranır" kararının sonucudur.
- Onay kapısı 2 küçük bulgular (B-5, B-6; kullanıcı kararı 2026-12-04):
  - KK-16: Excel yolunda negatif değer artık `ERR579` ile reddedilir; mesajda satır numarası ve alan adı vardır.
    Ekran yolunda `ERR064` aynen kalır.
  - IK-22 ve KK-17: hiç dolu veri satırı olmayan Excel (ör. doldurulmamış şablon) iki yolda da `ERR578` ile
    reddedilir.
  - Hata kodu çakışması (`test` dalı ve PCAF işiyle) nedeniyle kodlar yeniden numaralandı: `ERR572` → `ERR577`,
    `ERR573` → `ERR578`, `ERR574` → `ERR579`. Analizdeki atıflar güncellendi.

## Amaç
ISO 14064-1 Kategori 3'ün üç alt kategorisinde faaliyet verisi bugün tek bir toplam değer olarak giriliyor:
3.1 Yukarı Yönlü ve 3.2 Aşağı Yönlü Taşımacılıkta "ton x km", 3.3 Çalışan İşe Gidiş Gelişte "Yolcu x km".
Kullanıcı bu toplamı sistem dışında hesaplıyor; girdinin dayanağı izlenemiyor ve doğrulayıcıya gösterilemiyor.

İş tamamlandığında:
- 3.1/3.2'de ağırlık (ton) ve mesafe (km) ayrı girilecek.
- 3.3'te yeni "Otobüs (Servis)" faktörü için vardiya sayısı, sefer mesafesi, servise binen kişi sayısı ve
  çalışma günü ayrı alınacak.

Faaliyet miktarını sistem bu girdilerden türetecek. DEFRA faktörlerinin yeni giriş biçimli kopyaları, kullanıcının
belirttiği CSV dosyalarındaki satırlardan eklenir.

Aynı işte şunlar da yapılır:
- Excel içe aktarmada çok alanlı faktörlerin yanlış toplanması düzeltilir.
- Sapma kontrolünün çok alanlı faktörlerde yanlış uyarı üretmesi düzeltilir.
- Kapsam sınırı ve çift sayım kuralları kullanıcıya gösterilir.

## Mevcut durum
**Kaynaklar:**
- backend `develmaster` kodu ve kaynak CSV'ler (`src/main/resources/data/...`);
- yerel geliştirme veritabanı (`sustable`). Referans verisi `V2__reference_data.sql` ile aynıdır; sonraki
  migration'lar taşıma faktörlerine dokunmuyor;
- İş Birimi incelemesi (`02-is-birimi.md`);
- Onay 1'de kullanıcının verdiği bilgi.

Üretim verisine doğrudan bakılmadı. Kullanıcıya göre DEFRA 2026 değerleri (`defra_2025_yeni.csv`, commit
`95985d52`) **üretimde yüklüdür**; mevcut faktörlerin 2025+ dönemi bu değerleri kullanır. Aşağıda "yerel DB" diye
belirtilen 2025 değerleri yalnız yerel ortamın durumudur.

**1. Faktör yapısı ve hesap**
- **Faktör ağacı:** veritabanı → step1 → step2 → step3 → step4 (birim) → `emission_constant` (dönem aralığı + gaz
  faktörleri). DEFRA yılları ayrı kopya değildir; aynı step4 altında yıllık sabitlerdir.
- **Sabit seçimi** (`EmissionStep4.getEmissionConstant`): dönemi kapsayan sabit seçilir. Dönemi kapsayan sabit
  yoksa **başlangıcı en geç olan sabit sessizce kullanılır**; hata verilmez.
- **Giriş alanları:** Her step4'ün en fazla 4 giriş alanı vardır (`emission_parameter`, ARG_0…ARG_3; TR/EN
  etiketli).
- **Hesap:** Tanımlı alanlar çarpılır: emisyon = ARG_0 × … × ARG_n × 0,001 × faktör.
  - İstisnalar: `STOK_` (toplama/çıkarma), kaçak gaz dolumu, atık su arıtma, Tanap (özel formüller).
  - Taşıma birimlerine özgü kod dalı yoktur.
- **Çok alanlı birim bugün de çalışıyor:** 3.4 Havayolu (DEFRA `PASSENGER_KM`: "km" × "Yolcu Sayısı") ve
  kiralama/ürün kullanımı "Adet × …". Yeni hesap mantığı gerekmez.
- **WTT:** DEFRA step4'ü `emission_wtt_id` ile WTT_DEFRA step4'üne bağlıdır. WTT aynı giriş değerleriyle, alan
  koduna göre hesaplanır.
- **GWP:** DEFRA'da GWP uygulanmaz; satırda CO2E varsa doğrudan o kullanılır. Faktör değişince otomatik yeniden
  hesaplama yoktur.

**2. 3.1 / 3.2 ton-km faktörleri** (yerel DB = V2)

| Kategori | step4 `TON_X_KM` | DEFRA sabit | WTT karşılığı | Diğer birimler |
|---|---|---|---|---|
| 3.1 | 120 | 601 (2021–2025) | 120 (480 sabit; 2021–2024, 2024 sabiti 2030'a kadar) | `KM` 79 (araç-km), IPCC `LT`/`M3` |
| 3.2 | 120 | 720 (2021–2025; 2025 sabiti mükerrer) | 120 (480 sabit; 2021–2024) | `KM` 79, IPCC `LT`/`M3` |

- Kapsanan türler: deniz tankeri, kargo gemisi, ağır yük taşıtı (dizel/soğutmalı), van, havayolu nakliye, yük
  treni.
- Her `TON_X_KM` step4'ünün tek alanı vardır: "ton x km".

**3. 3.3 servis/otobüs faktörleri** (yerel DB = V2)

| Veritabanı | Yol | step4 | Giriş | Sabitler | Referans |
|---|---|---|---|---|---|
| DEFRA | Otobüs → Otobüs (Genel) → Varsayılan | 1153 `PASSENGER_X_KM` | "Yolcu x km" | 2021–2025; 2025 sabiti (2025–2030) üretimde CO2E 0,10151, yerel DB'de 0,12525 | "UK Government GHG Conversion Factors for Company Reporting, <yıl>, Business travel- land" |
| WTT_DEFRA | Otobüs → Otobüs (Genel) → Varsayılan | 4666 | "Yolcu x km" | 2021–2024; 2024 sabiti CO2E 0,02649 (2024–2030) | "DEFRA 2024" |
| Özel (`CUSTOM_TIER1`) | Servis → Servis → Varsayılan | 6670 `KM` | "km" (araç-km) | 1 (2021–2100); CO2 1,7007 / CH4 0,0000032 / N2O 0,0000030; birim etiketi yanlışlıkla `kg/km.yolcu` | "GHG Protocol – Table 14 … Bus Diesel (region other)"; WTT yok |

- "Özel > Servis" `employeeCommutingTransportation/sasa_servis.csv` dosyasından gelir. Yeni "Otobüs (Servis)" ile
  karışma riski IK-7, IK-39 ve KK-30 ile karşılanır.

**4. Faaliyet verisi girişi**
- **GHG kaynağı:** Tek bir step4'e bağlanır ve faktörü sonradan değiştirilemez. Kaynak adı şirket içinde tekildir.
- **Ekran** (carbon `calculate-form/consumption-data`): her dönem (yıl ya da ay) için tek satır; sütunlar step4
  alanlarından dinamik gelir (en fazla 4).
- **Kayıt modeli:** `company_emission.arg0…arg3`. Şirket + kaynak + step4 + tesis + dönem + ay için tek kayıt
  tutulur.
- **FE doğrulama hatası:** ARG_1–ARG_3 ekranda zorunlu tutulmuyor (`calculate-form/index.tsx` 162–165). Backend
  boş ve negatif değeri reddediyor, sıfırı kabul ediyor.

**5. Excel ile toplu giriş**
- **Şablon** (`/emission-ghg-source/template`) yalnız ARG_0–ARG_2 başlıklarını yazıyor. 4 alanlı birimde Açıklama
  başlığı ARG_3 sütununa düşüyor.
- **Okuma** iki yoldan yapılıyor: `/emission-calculator/ghg-source/import` (kullanıcı) ve `/calculate/bulk-excel`
  (veri girişçisi).
  - Aynı tesis ve dönem için birden çok satır kabul ediliyor; açıklamalar birleştiriliyor.
  - **Her alan ayrı toplanıp sonra çarpılıyor.** Tek alanlı ton-km'de sonuç doğru, çok alanlı birimde yanlış.
    Örnek: (10 t × 100 km) + (20 t × 50 km) = 2.000 ton-km olmalı; sistem 4.500 hesaplıyor. Hata bugün 3.4
    Havayolu ve kiralama "Adet × …" birimlerinde de var.

**6. Raporlar ve kontroller**
- **ISO Word:** faaliyet verisi sütununda faktör adı, faktör kaynak tablolarında sabitin referans metni yazar.
- **Doğrulama Excel'i:**
  - faaliyet verisi = arg0 × arg1 × arg2 × arg3;
  - birim = step4 adı;
  - faktör kaynağı = referans metni.
- **Sapma kontrolü:** alanlar ayrı karşılaştırılır; aylık ↔ yıllık geçişte her alan ×12/÷12 normalize edilir.
- **Admin paneli** (`sustable-admin` emission-factors): faktörleri listeler.

**7. "Kopyalama" yorumu**
- **Yorum A (Onay 1'de seçildi, S-1(a)):** mevcut faktörler korunur, yanlarına yeni giriş biçimli kopya eklenir.
- **Yorum B:** mevcut faktörlerin girişi yerinde değişir; eski kayıtlar düzenlenemez ve yeniden hesaplanamaz hâle
  gelir.

**8. Kaynak CSV'ler (kullanıcının belirttiği dosyalar)**

Klasör: `src/main/resources/data/corporateEmissionData/indirectEmissions/transportationEmissions/`. Dosyalar `;`
ayraçlı, 30 sütunludur. Giriş alanı sütunları yalnız **ARG_0–ARG_2**'dir (ARG_3 sütunu yok).

| Dosya | Veri satırı | İlgili satırlar | Dönem (start–end) | Referans metni |
|---|---|---|---|---|
| `upstreamTransportation/defra_2025_yeni.csv` | 199 | `TON_X_KM` 120 (+ `KM` 79) | 2025–2030 | "…Company Reporting, **2026**, Freighting goods" |
| `upstreamTransportation/wttdefra_2025.csv` | 199 | `TON_X_KM` 120 | 2025–2030 | "DEFRA 2024" |
| `downstreamTransportation/defra_2025_yeni.csv` | 199 | `TON_X_KM` 120 | 2025–2030 | "…**2026**, Freighting goods" |
| `downstreamTransportation/wttdefra_2025.csv` | 199 | `TON_X_KM` 120 | 2025–2030 | "DEFRA 2024" |
| `employeeCommutingTransportation/defra_2025_yeni.csv` | 89 | "Otobüs (Genel)" 1 (`EC_BUS_AVERAGE_LOCAL_BUS_DEFAULT`, `PASSENGER_X_KM`) | 2025–2030 | "…**2026**, Business travel- land" |
| `employeeCommutingTransportation/wtt_defra_2024.csv` | 86 | "Otobüs (Genel)" 1 (`WTT_EC_BUS_…`) | 2024–2030 | "DEFRA 2024" |

Bulgular:
- **Kayıt sayısı uyumlu:** 3.1 ve 3.2 CSV'lerindeki 120'şer `TON_X_KM` satırının step3 kodları, yerel DB'deki
  120'şer faktörle birebir aynı (fark 0). WTT CSV'lerinde de 120'şer satır var.
- **Her CSV satırında tek yıl var.** Yani bu dosyalardan üretilen kopyanın tek sabiti olur: DEFRA 2025–2030; WTT
  3.1/3.2 2025–2030; WTT 3.3 2024–2030. 2021–2024 yılları bu dosyalarda yok ve kopyalanmaz (S-13 kararı).
- **`defra_2025_yeni` değerleri üretimdeki mevcut faktörlerle aynı.**
  - Bu dosyalar DEFRA'nın 2026 yayınının değerlerini 2025 dönemine yazıyor (commit `95985d52` "defra 2026
    katsayıları eklendi", Haziran 2026).
  - Değerler tek seferlik bir başlatıcıyla yüklendi: `InitFixService`, `init.data=true` iken
    `CarbonCalculatorInitializer.init2025_yeni` ve `WttInitService.init_2025_yeni`'yi çağırıyordu. Yükleme
    Flyway/`data_init_history` üzerinden yapılmadı.
  - Kullanıcıya göre değerler üretimde yüklü. V2'de ve yerel DB'de ise yoklar; yerel 2025 değerleri
    `defra_2025.csv`'den.
  - Yerel ortamla fark: ton-km'de 120 satırın 64'ü (−%35,4 … +%18,3; ör. van sınıf I dizel 0,87423 → 0,87948),
    3.3 otobüs 0,12525 → 0,10151.
  - Bu fark yalnız yerel ve test ortamlarında kopya ile mevcut faktör arasında 2025 farkı olarak görünür.
- **WTT dosyaları:**
  - `wttdefra_2025.csv` (3.1/3.2) yerel DB'de yüklü değil; üretimde `init_2025_yeni` ile yüklüdür. 120 satırın
    24'ünde 2024 dosyasından farklıdır.
  - 3.3 WTT "Otobüs (Genel)" satırı (0,02649, 2024–2030) DB'deki mevcut WTT sabitiyle aynı.
- **Yıl farkı 3.3'te:** DEFRA kopyası 2025'ten, WTT kopyası 2024'ten başlar. Kopya 2025 dönemi için DEFRA 2025
  (yeni) + WTT 2024 değerini kullanır; mevcut "Otobüs (Genel)"de de WTT 2025 yok.
- **Kapsam dışı veri hatası:** 3.3 `defra_2025_yeni.csv`'de `EC_CARS_BY_MARKET_SEGMENT_MINI_DIESEL` satırında END
  2025 ve faktör birimi "2025" yazıyor. Kapsam dışıdır; Direktör'e not.

**9. Yükleme düzeni**
- **Eski düzen** (`init/indirect/*Initializer` → `EmissionAddService` → `DataInitializerService.emissionStep1Map` →
  `EmissionStep1Service.saveEmissionExist`):
  - CSV satırları kodlarına göre mevcut ağaca birleştirilir; aynı step3 altında yeni birim kodu yeni step4 olur.
  - Okuyucu yalnız ARG_0–ARG_2 sütunlarını okur.
  - WTT bağı (`enrichWttStep4`) kodların **sonek eşleşmesiyle** kurulur. Örneğin "KM" ile biten her WTT birimi
    "KM" birimine bağlanabilir.
- **Bugünkü kurallı düzen** (`init/migration`, `docs/architecture/migrations.md`):
  - Bir `CsvBackedDataMigration` sınıfı yazılır (anahtar + CSV'nin sha256 sağlama toplamı).
  - `data_init_history`'ye kayıt ekleyen bir Flyway V-script'i eklenir.
  - `DataMigrationRunner` yalnız kayıtlı anahtarları ve bir kez çalıştırır.
  - Yüklenmiş CSV değişirse uygulama açılmaz (sağlama toplamı taşıma prosedürü gerekir).
  - Örnek: `UpstreamTransportationUsEpaMigration` (`us_epa_2023_upstream_transportation`).
- **Kopyalar için iki engel:**
  - CSV satırları kopyanın biçiminde değil: birim `TON_X_KM`, tek alan "ton x km".
  - Servis için gereken 4. alan CSV biçiminde ve okuyucuda yok.

  Kopyanın nasıl türetileceğini (dönüştüren migration ya da türetilmiş yeni CSV) Proje Yöneticisi belirler.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| Şirket/organizasyon yöneticisi, şirket kullanıcısı (`USER_ROLES`) | Yeni faktörle GHG kaynağı tanımlar, Excel şablonu indirir, Excel'i içe aktarır, ekrandan veri girer | `hasAccessCompany` + `USER_ROLES`. `/ghg-source/import` kilit, onay, sapma ve kanıt kontrolü yapmıyor (mevcut tuzak; bu işte değişmez) |
| Veri girişçisi (`ROLE_DATA_ENTRY_*`) | Atandığı kaynakta ekrandan veri girer, toplu Excel önizler ve kaydeder | Kaynak erişimi `CompanyRoleGhgSourceService`'e bağlı; `/calculate` önizlemesinde de uygulanır (IK-51). Onay akışı açıksa kayıt bekler; kanıt dosyası zorunlu |
| Onaylayan (yönetici) | Bekleyen kaydın alanlarını görür, düzeltir, onaylar ya da reddeder | Onayda kilit yeniden kontrol edilir |
| Admin (`ADMIN_ROLES`) | Kayıt güncelleme ekranında alanları düzeltir | Mevcut yetki |
| Okuyucu/denetçi | Rapor ve doğrulama Excel'ini görür | Değişiklik yok |
| Sistem (referans veri) | Faktör kopyaları veri migration'ıyla eklenir | Ekrandan faktör tanımlama yok |

Veri kilidi (CARBON) ve onay akışı mevcut kurallarla aynen geçerlidir.

## İş kuralları
**Faktör kopyaları**
- **IK-1:** 3.1'deki her DEFRA "ton x km" faktörünün, aynı ağaç konumunda (aynı step1/step2/step3) yeni giriş
  biçimli bir kopyası bulunur.
- **IK-2:** 3.2'deki her DEFRA "ton x km" faktörünün, aynı ağaç konumunda yeni giriş biçimli bir kopyası bulunur.
- **IK-3:** 3.1/3.2 kopyalarında faaliyet verisi iki ayrı alanla girilir: "ton" ve "km" (tanımlar IK-26, IK-27).
  (D-2)
- **IK-4:** 3.1/3.2 kopyasının faaliyet miktarı ton × km'dir (ton-km).
- **IK-5:** Kopyanın faktör değerleri, dönem aralığı, birimi ve referans metni IK-46'daki CSV satırından alınır.
  Bu değerler üretimdeki mevcut faktörün 2025+ değerleriyle aynıdır. "Otobüs (Servis)" referans metni için IK-37
  geçerlidir. (D-5; S-12(a))
- **IK-6:** Kopyalanan faktörün WTT karşılığı varsa, kopyanın da aynı giriş alanlarına sahip bir WTT kopyası
  bulunur ve kopyaya bağlanır.
- **IK-7:** 3.3'te DEFRA > "Otobüs" altına "Otobüs (Genel)"in kopyası eklenir. Adı TR "Otobüs (Servis) —
  yolcu-km", EN "Bus (Employee shuttle) — passenger-km" olur. (D-5, D-6; S-5(a))
- **IK-8:** "Otobüs (Servis)" faaliyet verisi dört alanla girilir: "Vardiya Sayısı", "Sefer (km)",
  "Servise Binen Kişi Sayısı", "Çalışma Günü" (tanımlar IK-30…IK-33). (D-3)
- **IK-9:** "Otobüs (Servis)" faaliyet miktarı vardiya sayısı × sefer km × kişi sayısı × çalışma günüdür
  (yolcu-km). (D-3; S-3(a))
- **IK-10:** "Otobüs (Servis)" faktör değeri ve WTT karşılığı, "Otobüs (Genel)"in IK-46'daki CSV satırlarından
  alınır. Ortalama doluluk varsayımı IK-37 ile görünür kılınır. (D-5)
- **IK-11:** Mevcut faktörler değişmeden kalır ve seçilebilir olmaya devam eder: "ton x km" (tek alan), "km",
  "Otobüs (Genel)" ve "Özel > Servis". Değerleri bu işte güncellenmez. (S-1(a), S-12(a))
- **IK-12:** Mevcut GHG kaynakları ve kayıtlı emisyonlar bu işten etkilenmez ve kendiliğinden yeniden
  hesaplanmaz.
- **IK-13:** Yeni giriş biçimini kullanmak için yeni GHG kaynağı tanımlanır. Mevcut kaynağın faktörü
  değiştirilemez (mevcut kural).
- **IK-14:** 3.1/3.2 kopyalarının seçim listesindeki adı TR "ton x km (ton ve km ayrı)", EN "tonne x km (tonne and
  km entered separately)" olur. (D-7; S-5(a))
- **IK-15:** Rapor ve doğrulama Excel'indeki birim sütununda yalnız fiziksel birim görünür: "ton x km" ve
  "yolcu x km". Seçim listesindeki ayırt edici ek birim sütununa taşınmaz. (D-7)
- **IK-16:** Her giriş alanı zorunludur. Çok alanlı birimlerde (en az iki giriş alanı) ekranda yeni dönem satırının
  alanları boş açılır, "0" ile önceden doldurulmaz. Böylece girilmeyen alan kayıtta eksik değer olarak yakalanır.
  Sıfır yalnız kullanıcı yazarsa girilir. (UX-4)
- **IK-17:** Hiçbir giriş alanı negatif olamaz.
- **IK-24:** DEFRA faktörleri ileride güncellendiğinde (yeni yıl ya da yeni yayın) kopyalar da güncellenir. Kopya
  ile kaynak CSV satırının değerleri denetlenebilir biçimde eşit tutulur. (Ö-8)
- **IK-46:** Kopyaların kaynağı kullanıcının belirttiği CSV satırlarıdır:
  - 3.1: `upstreamTransportation/defra_2025_yeni.csv` ve `wttdefra_2025.csv`'deki `TON_X_KM` satırları (120 + 120);
  - 3.2: `downstreamTransportation/defra_2025_yeni.csv` ve `wttdefra_2025.csv`'deki `TON_X_KM` satırları (120 + 120);
  - 3.3: `employeeCommutingTransportation/defra_2025_yeni.csv` ve `wtt_defra_2024.csv`'deki yalnız
    "Otobüs (Genel)" satırları (1 + 1).

  Aynı dosyalardaki `KM`, `HOUR` ve diğer satırlar kopyalanmaz.
- **IK-47:** Kopyaların geçerlilik dönemi CSV satırındaki dönemdir: DEFRA 2025–2030, WTT 3.1/3.2 2025–2030,
  WTT 3.3 2024–2030. Kopyalara 2025 öncesi (3.3 WTT'de 2024 öncesi) yıl değeri eklenmez. Bu dönemlere yapılan
  kayıtta sistemin mevcut davranışı doğru kabul edilir: hata verilmez, kopyanın en son sabiti kullanılır. (S-13)
- **IK-48:** Kopyalar her ortama bir kez ve izlenebilir biçimde (veri migration kaydıyla) eklenir. Uygulamanın
  yeniden açılması kopyaları çoğaltmaz. Sıfır kurulumda da aynı kopyalar oluşur.
- **IK-49:** Kopyaların eklenmesi, mevcut faktörlerin (ton x km, km, Otobüs (Genel)) WTT bağlarını değiştirmez.

**Excel toplu giriş**
- **IK-18:** Bir dönem için birden çok faaliyet satırı girildiğinde, dönemin faaliyet miktarı her satırın kendi
  çarpımlarının toplamıdır: Σ(ARG_0 × … × ARG_n). Kural çarpım formüllü **tüm** çok alanlı birimlerde geçerlidir:
  yeni kopyalar, 3.4 Havayolu "km × yolcu", kiralama/ürün kullanımı "Adet × …". Kural aylık ve yıllık dönemde,
  iki Excel yolunda (içe aktarma ve veri girişçisi toplu Excel'i) aynıdır (IK-50). (D-1; B-2)
- **IK-19:** Çarpım formüllü çok alanlı birimlerde alanların ayrı ayrı toplanıp sonra çarpılması kabul edilmez.
  (D-1)
- **IK-41:** IK-18/IK-19'un etki alanı:
  - Toplamalı birimler (`STOK_`, `WTT_STOK_`) bunun dışındadır; davranışları değişmez.
  - Özel formüllü birimler (kaçak gaz dolumu, atık su arıtma, Tanap) bu işin kapsamı dışındadır.
  (D-1)
- **IK-45:** IK-18'den önce çok satırlı Excel'le içe aktarılmış kayıtlar kendiliğinden değişmez. Bu durum sürüm
  notunda kullanıcıya bildirilir. (D-1)
- **IK-20:** Excel şablonu, kaynağın faktöründe tanımlı her giriş alanı için (en fazla 4) birer sütun içerir.
- **IK-21:** Excel şablonundaki sütun sırası, içe aktarmada okunan sütun sırasıyla aynıdır. Açıklama son sütundur.
- **IK-22:** Excel'de giriş alanlarından biri boş olan bir satır hesaba sessizce katılmaz. Dosya, satır numarasını
  belirten bir hatayla reddedilir. İstisna: tüm giriş alanları ve açıklaması boş satır (yalnız şablonun doldurduğu
  Dönem/tesis bilgisi var) veri içermez; hata vermeden atlanır. Dosyada hiç dolu veri satırı yoksa dosya
  `ERR578` ile reddedilir; bu kural iki Excel yolunda aynıdır. (S-PY-1, B-5)
- **IK-44:** Aynı dönemdeki Excel satırlarının açıklamaları (güzergâh, irsaliye no vb.) dönemin kayıt
  açıklamasında birleştirilerek korunur. (Ö-6)

**Alan tanımları ve yardım metinleri**
- **IK-26:** "ton", o taşımada taşınan yükün kütlesidir (ambalaj dahil; araç darası ve kapasitesi değil). (D-2)
- **IK-27:** "km", yükün o taşıma ayağında kat ettiği fiili yol mesafesidir. Tek yöndür; boş dönüş eklenmez.
  (D-2)
- **IK-28:** Farklı taşıma türlerinden oluşan bir sevkiyatın her ayağı, kendi faktörüyle ayrı GHG kaynağında
  girilir. (D-2)
- **IK-29:** 3.1/3.2 kopyalarının giriş alanlarında (ekran ve Excel şablonu) bir yardım metni bulunur. Metin
  şunları içerir:
  - IK-26…IK-28 tanımları;
  - komple yükte araç-km, parsiyel taşımada t-km rehberi;
  - 3.1 (şirketin ödediği giriş/çıkış taşıması) ile 3.2 (şirketin ödemediği satış sonrası taşıma) ayrımı;
  - bir dönemde birden çok sevkiyat varsa her sevkiyatın Excel ile ayrı satırda girilmesi yönlendirmesi. Ekranda
    toplam ton ile toplam km'nin çarpılması (Σt × Σkm) hatasını önler. (IK-18, S-2(a))

  (D-2, Ö-7, UX-5)
- **IK-30:** "Servise Binen Kişi Sayısı", bir vardiyada servisi fiilen kullanan ortalama kişi sayısıdır. Kayıtlı
  kişi sayısı ya da tüm vardiyaların toplamı değildir. (D-3)
- **IK-31:** "Sefer (km)", bir kişinin bir iş gününde servisle kat ettiği gidiş + dönüş mesafesidir. (D-3;
  S-3(a))
- **IK-32:** "Çalışma Günü", dönemde servisin o vardiya için fiilen çalıştığı gün sayısıdır; resmî tatil, kapalı
  gün ve uzaktan çalışma günleri hariçtir. (D-3)
- **IK-33:** Vardiyalar arasında kişi sayısı ya da mesafe farklıysa, her vardiya Excel'de aynı dönem için ayrı
  satırda girilir (vardiya = 1) ve IK-18'e göre toplanır. Ekranda dönem başına tek satır olduğundan, ekranda
  girecek kullanıcı ya ağırlıklı ortalama kullanır ya da vardiyaları ayrı kaynakta tanımlar. Bu yönlendirme yardım
  metninde yer alır. (D-3; S-2(a))
- **IK-50:** Veri girişçisi toplu Excel'i (bulk-excel), yıllık dönemde de aynı kaynak ve tesis için birden çok
  satırı kabul eder. Yıllık dönemdeki "tek satır" sınırı **tüm birimlerde** kalkar. Satırlar aylık dönemdeki
  kuralla tek kayda birleşir:
  - çarpım formüllü çok alanlı birimlerde satır çarpımlarının toplamı alınır (IK-18);
  - diğer birimlerde mevcut kural geçerlidir (alan alan toplama).

  İki Excel yolu (içe aktarma ve toplu Excel) aynı dosyayı aynı sonuca götürür. (B-2, YB-1; kullanıcı kararı
  2026-12-04)
- **IK-34:** "Otobüs (Servis)" alanlarında (ekran ve Excel şablonu) IK-30…IK-33 tanımlarını ve "mümkünse ortalama
  yolcu mesafesi" yönlendirmesini veren bir yardım metni bulunur. (D-3)

**Kapsam sınırı, şeffaflık ve çift sayım**
- **IK-35:** Şirketin sahip olduğu ya da işlettiği araçlarla yapılan taşıma ve servis 3.1/3.2/3.3'e girmez;
  Kategori 1 mobil yanmada raporlanır. Servis firmasının yakıtı şirketçe alınıp Kategori 1'de raporlanıyorsa aynı
  servis 3.3'te girilmez. (D-4)
- **IK-36:** IK-35 ve IK-38/IK-39 kuralları, yeni faktörlerden biri GHG kaynağı tanımında seçildiğinde bilgi notu
  olarak gösterilir. (D-4, D-6)
- **IK-37:** "Otobüs (Servis)" faktörünün rapordaki kaynak metni DEFRA kaynağını ve faktör türünü belirtir.
  Örnek: "… Business travel – land > Bus > Average local bus (yolcu-km, İngiltere ortalama doluluğu)". Faktör
  açıklamasında ortalama doluluk varsayımı ve araç-km/yakıt bazlı yöntemin daha temsil edici olduğu notu bulunur.
  (D-5)
- **IK-38:** Aynı taşıma akışı ya da servis hattı bir dönemde yalnız bir GHG kaynağında raporlanır. Eski kaynaktan
  kopyaya geçişte, geçiş ayından itibaren eski kaynağa veri girilmez. (D-6)
- **IK-39:** 3.3'te aynı çalışanlar için "Otobüs (Genel)", "Otobüs (Servis)" ve "Özel > Servis" aynı dönemde
  birlikte kullanılmaz. (D-6)
- **IK-40:** Sistem IK-38/IK-39'u engelleyici kural olarak uygulamaz; kural bilgi notuyla duyurulur. (D-6)

**Sapma kontrolü**
- **IK-42:** Çarpım formüllü çok alanlı birimlerde sapma kontrolü, faaliyet miktarı (alanların çarpımı) üzerinden
  yapılır. (Ö-1)
- **IK-43:** Aylık ↔ yıllık normalizasyon (×12/÷12) çok alanlı birimlerde yalnız faaliyet miktarına uygulanır.
  (Ö-1)

**Giriş yolları**
- **IK-23:** Yeni giriş biçimi; ekran girişi, Excel içe aktarma, veri girişçisi toplu Excel'i, onay akışı ve admin
  kayıt güncellemesinde aynı şekilde çalışır.
- **IK-51:** Emisyon hesap ve kayıt uçlarında (`/emission-calculator/calculate`, `/calculate/save`) GHG kaynağı,
  istekteki şirketin kapsamında yüklenir. Başka şirkete ait kaynak kimliği reddedilir; hesap sonucu dönmez, kayıt
  oluşmaz. `/calculate` (önizleme) ucu da kayıt ve toplu Excel'deki veri girişçisi kaynak atama kontrolünü uygular.
  Bu açık bu işten önce de vardı; bu dalda kapatılır. (Kullanıcı kararı 2026-12-04)
- **IK-25:** (kaldırıldı — S-2(a): ekranda dönem başına çoklu satır kapsam dışı)

## Kabul kriterleri
- **KK-1:** 3.1'de DEFRA > "Karayolu-Ağır Yük Taşıtı (Dizel)" > "Dorsesiz Araç (3.5 - 7.5 ton)" > "%100 Dolu"
  seçildiğinde birim listesinde "ton x km", "km" ve "ton x km (ton ve km ayrı)" birlikte görünür. (IK-1, IK-11,
  IK-14; D-7)
- **KK-2:** Referans veride 3.1 ve 3.2 için 120'şer DEFRA kopyası ve kopyaya bağlı 120'şer WTT kopyası bulunur.
  Her kopyanın step3 kodu IK-46'daki CSV satırıyla aynıdır. CO2E/CO2/CH4/N2O değerleri, dönemi ve referans metni
  CSV satırıyla birebir eşittir; eşitlik bir kontrol sorgusu ya da test ile gösterilir. (IK-1, IK-2, IK-5, IK-6,
  IK-24, IK-46; Ö-8)
- **KK-3:** 3.1 kopyasıyla tanımlı kaynakta "Karayolu-Van Tipi Araç > 1.305 tona kadar > Dizel" için dönem
  satırında "ton" ve "km" sütunları görünür. 2025 dönemine 10 ton ve 250 km girildiğinde:
  - faaliyet miktarı 2.500 ton-km olur;
  - emisyon 2.500 × CSV'deki CO2E (0,87948) / 1000 = 2,1987 t CO2e olur;
  - WTT emisyonu 2.500 × 0,20817 / 1000 = 0,5204 t CO2e olur. Bu değeri test ortamının `wttdefra_2025.csv`
    satırından doğrulayın.

  Üretimde bu sonuç, aynı döneme tek alanlı "ton x km" faktörüne 2.500 girilerek hesaplanan değerle aynıdır.
  Yerel ve test ortamında "2026" değerleri yüklü değilse karşılaştırma CSV değerine göre yapılır. (IK-3, IK-4,
  IK-5, IK-6; S-12(a))
- **KK-4:** 3.2 kopyası için KK-3'teki senaryo, `downstreamTransportation` CSV değerleriyle aynı biçimde
  hesaplanır. (IK-2, IK-3, IK-4)
- **KK-5:** Kopyalı kaynakta 2025 ve 2026 dönemleri için girilen kayıtlar, kopyanın 2025–2030 sabitini kullanır.
  Kopyada 2025'ten başka DEFRA yıl sabiti yoktur. (IK-5, IK-47; S-13)
- **KK-6:** Bu işten önce tek alanlı "ton x km" ve "Otobüs (Genel)" ile kaydedilmiş bir emisyon; listede, ISO Word
  raporunda ve doğrulama Excel'inde aynı faaliyet verisi ve emisyonla görünür. Yeniden kaydedildiğinde tek alanla
  hesaplanmaya devam eder. (IK-11, IK-12)
- **KK-7:** 3.3'te DEFRA > "Otobüs" seçildiğinde "Otobüs (Genel)" ve "Otobüs (Servis) — yolcu-km" birlikte
  listelenir. "Otobüs (Genel)"in giriş alanı "Yolcu x km" olarak kalır. (IK-7, IK-11)
- **KK-8:** "Otobüs (Servis)" ile tanımlı kaynakta dönem satırında dört sütun görünür: "Vardiya Sayısı",
  "Sefer (km)", "Servise Binen Kişi Sayısı", "Çalışma Günü". (IK-8)
- **KK-9:** "Otobüs (Servis)" kaynağında bir vardiyada ortalama 30 kişi biniyor, kişi başı günlük gidiş-dönüş
  40 km, 3 vardiya, ayda 22 iş günü olsun. 2025'in bir ayı için bu değerler girildiğinde:
  - faaliyet miktarı 79.200 yolcu-km olur;
  - emisyon 79.200 × 0,10151 / 1000 = 8,0396 t CO2e olur;
  - WTT emisyonu 79.200 × 0,02649 / 1000 = 2,0980 t CO2e olur.

  Üretimde bu sonuç, "Otobüs (Genel)"e aynı döneme 79.200 yolcu x km girilerek hesaplanan değerle aynıdır. İş
  Birimi notundaki ≈ 9,92 t, yerel DB'nin eski 0,12525 değerine dayanır ve geçersizdir. (IK-9, IK-10,
  IK-30…IK-32; D-3; S-12(a))
- **KK-10:** Kopyalı 3.1 kaynağı için indirilen Excel şablonunda Dönem sütunundan sonra "ton", "km", "Açıklama"
  sütunları bu sırayla yer alır. "Otobüs (Servis)" şablonunda dört alan sütunu ve ardından "Açıklama" bulunur.
  (IK-20, IK-21)
- **KK-11:** "Otobüs (Servis)" şablonu doldurulup içe aktarıldığında dört alan ve açıklama doğru okunur.
  Açıklama bir alan değeri olarak yorumlanmaz. (IK-20, IK-21)
- **KK-12:** Kopyalı 3.1 kaynağına aynı tesis ve ay için iki satır (10 t × 100 km ve 20 t × 50 km) içe
  aktarıldığında ayın faaliyet miktarı 2.000 ton-km olur (4.500 değil). (IK-18, IK-19)
- **KK-13:** "Otobüs (Servis)" kaynağına aynı tesis ve ay için iki vardiya satırı (1 × 40 × 30 × 22 ve
  1 × 25 × 15 × 22) içe aktarıldığında ayın faaliyet miktarı 26.400 + 8.250 = 34.650 yolcu-km olur. (IK-18,
  IK-19, IK-33; D-3)
- **KK-14:** KK-12, KK-13 ve KK-25 senaryoları veri girişçisinin toplu Excel önizlemesinde ve kaydında da aynı
  sonucu verir. Yıllık dönem için KK-39 geçerlidir. (IK-18, IK-23, IK-50)
- **KK-15:** Ekranda kopyalı kaynakta "km" boş bırakılarak kayıt denendiğinde kayıt oluşmaz ve alan adını içeren
  "eksik değer" uyarısı gösterilir. Aynı durum "Otobüs (Servis)"in dört alanı için de geçerlidir. Ekranda yeni
  dönem satırı eklendiğinde çok alanlı birimin alanları boş gelir, "0" ile dolu gelmez. (IK-16; UX-4)
- **KK-16:** Herhangi bir alana negatif değer girildiğinde kayıt oluşmaz. Ekranda mevcut `ERR064` hatası ("Emisyon
  değeri negatif olamaz") gösterilir. Excel'in iki yolunda `ERR579` gösterilir; mesaj satır numarasını ve alan adını
  içerir (ör. "3. satırdaki "km" değeri negatif olamaz"). Hiçbir satır kaydedilmez. Sıfır değer kabul edilir.
  (IK-17; UX-3, B-6)
- **KK-17:** İçe aktarılan Excel'de bir satırın "km" hücresi boş olduğunda hiçbir satır kaydedilmez. Hata mesajı
  satır numarasını içerir. Kısmen boş satırı olmayan bir dosyada tüm giriş alanları ve açıklaması boş bir satır
  hata vermez: o satır atlanır, diğer satırlar kaydedilir. Doldurulmamış şablon (tüm satırlar boş) içe aktarma ve
  toplu Excel yollarının ikisinde de `ERR578` ile reddedilir, kayıt oluşmaz. (IK-22; S-PY-1, B-5)
- **KK-18:** CARBON verisi kilitli bir yıl için kopyalı ya da "Otobüs (Servis)" kaynağında kayıt denendiğinde
  mevcut kilit hatası alınır. (IK-23)
- **KK-19:** Onay akışı açıkken veri girişçisinin kopyalı kaynakta yaptığı kayıt beklemeye düşer. Onaylayan iki
  alanı (servis için dört alanı) görür ve düzeltebilir. Onay sonrası emisyon KK-3 kuralıyla hesaplanır. (IK-23)
- **KK-20:** Veri girişçisi kendisine atanmamış bir kopyalı kaynak için kayıt yapmak ya da toplu Excel yüklemek
  istediğinde mevcut erişim reddi alınır. (IK-23)
- **KK-21:** Admin kayıt güncelleme ekranında kopyalı kaynağın kaydı iki alanla (servis için dört alanla) ayrı
  görünür ve güncellenebilir. Emisyon KK-3/KK-9 kuralıyla yeniden hesaplanır. (IK-23)
- **KK-22:** ISO doğrulama Excel'inde:
  - kopyalı 3.1 kaynağı için faaliyet verisi Σ(ton × km), birim tam olarak "ton x km";
  - "Otobüs (Servis)" için faaliyet verisi Σ(çarpım), birim tam olarak "yolcu x km".

  (IK-15, IK-18; D-7)
- **KK-23:** ISO 14064-1 Word raporunda kopyalı ve servis kaynaklarının emisyonları ilgili 3.1/3.2/3.3 satırlarında
  ve kategori toplamlarında yer alır. (IK-23)
- **KK-24:** (kaldırıldı — S-2(a): ekranda dönem başına çoklu satır kapsam dışı)
- **KK-25:** 3.4 Havayolu kaynağına aynı tesis ve ay için (100 km × 2 yolcu) ve (300 km × 1 yolcu) satırları içe
  aktarıldığında faaliyet miktarı 500 yolcu-km olur. Alan alan toplama 1.200 verirdi. (IK-18, IK-19; D-1)
- **KK-26:** Kiralama "Adet × kg" birimli bir kaynağa aynı ay için (2 adet × 50 kg) ve (1 adet × 100 kg)
  satırları içe aktarıldığında faaliyet miktarı 200 kg olur (450 değil). (IK-18, IK-19; D-1)
- **KK-27:** `STOK_` birimli bir kaynağa aynı ay için birden çok satır içe aktarıldığında sonuç bu işten önceki
  sürümle aynıdır. (IK-41; D-1)
- **KK-28:** Kopyalı 3.1/3.2 kaynağında "ton" ve "km" yardım metni ekranda ve Excel şablonunun başlık notunda
  görünür ve IK-26…IK-29 tanımlarını içerir. (IK-26…IK-29; D-2, Ö-7)
- **KK-29:** "Otobüs (Servis)" kaynağında dört alanın yardım metni ekranda ve Excel şablonunun başlık notunda
  görünür. Metin IK-30…IK-34 tanımlarını, farklı vardiyalar için Excel'de ayrı satır yönlendirmesini de içerir.
  (IK-30…IK-34; D-3)
- **KK-30:** GHG kaynağı tanımında 3.1/3.2 kopyalarından biri ya da "Otobüs (Servis)" seçildiğinde bilgi notu
  görünür. Not iki kuralı içerir: şirket araçlarının Kategori 1'de raporlanacağı, aynı akış/hat ya da aynı
  çalışanların bir dönemde tek kaynakta raporlanacağı (Genel/Servis/Özel > Servis birlikte kullanılmaz). Kaynak
  kaydı bu nottan dolayı engellenmez. (IK-35, IK-36, IK-38…IK-40; D-4, D-6)
- **KK-31:** "Otobüs (Servis)" kaynağıyla kayıt yapılmış şirketin ISO Word faktör kaynak tablosunda ve doğrulama
  Excel'inin faktör kaynağı sütununda, kaynak metni "DEFRA … Average local bus" ve ortalama doluluk ifadesini
  içerir. (IK-37; D-5)
- **KK-32:** Sapma eşiği %20 olan kopyalı 3.1 kaynağında önceki ay 10 t × 100 km, bu ay 20 t × 50 km
  girildiğinde (ikisi de 1.000 ton-km) sapma uyarısı çıkmaz. (IK-42; Ö-1)
- **KK-33:** Aynı kaynakta önceki yıl yıllık 12.000 ton-km, bu yıl Ocak ayında 1.000 ton-km girildiğinde sapma
  uyarısı çıkmaz. (IK-43; Ö-1)
- **KK-34:** Kopyalı kaynağa aynı ay için açıklaması "Güzergâh A" ve "Güzergâh B" olan iki satır içe aktarıldığında,
  ayın kaydının açıklamasında iki ifade de görünür. (IK-44; Ö-6)
- **KK-35:** Bu işten sonra 3.3 "Özel > Servis" faktörü seçim listesinde aynı adla ve tek "km" alanıyla görünür.
  Aynı girdiyle emisyonu öncekiyle aynıdır. (IK-11)
- **KK-36:** Kopyalı 3.1 kaynağında 2024 dönemi için 10 t × 250 km girildiğinde kayıt hatasız oluşur. Emisyon,
  kopyanın en son sabitiyle hesaplanır (KK-3 ile aynı: 2,1987 t CO2e). Tek alanlı mevcut faktör aynı dönemde kendi
  2024 sabitini kullanmaya devam eder. (IK-47; S-13)
- **KK-37:** Kopyaları ekleyen veri migration'ı bir ortamda çalıştıktan sonra uygulama yeniden başlatıldığında
  kopya sayısı değişmez (3.1: 120 + 120 WTT, 3.2: 120 + 120 WTT, 3.3: 1 + 1 WTT). Sıfır kurulumda da aynı sayılar
  oluşur. (IK-48)
- **KK-38:** Kopyalar eklendikten sonra:
  - mevcut "ton x km", "km" ve "Otobüs (Genel)" faktörlerinin WTT bağı önceki WTT faktörüne bağlı kalır;
  - her kopya kendi WTT kopyasına bağlanır;
  - örneğin aynı step3'teki "km" (araç-km) faktörüyle yapılan bir kaydın WTT emisyonu öncekiyle aynıdır.

  (IK-6, IK-49)
- **KK-39:** Veri girişçisi, "Otobüs (Servis)" kaynağına aynı tesis ve 2025 yıllık dönemi için iki vardiya
  satırını (1 × 40 × 30 × 250 ve 1 × 25 × 15 × 250) toplu Excel ile yükler. Önizleme hatasız döner. Faaliyet
  miktarı 300.000 + 93.750 = 393.750 yolcu-km olur, kayıt tek satırdır. Aynı dosya `/ghg-source/import` ile içe
  aktarıldığında da aynı miktar çıkar. Kopyalı 3.1 kaynağında yıllık iki satır (10 t × 100 km, 20 t × 50 km) da
  2.000 ton-km verir. (IK-18, IK-50; B-2)
- **KK-40:** Yetki:
  - A şirketinin kullanıcısı, A şirketi adına B şirketine ait bir GHG kaynağı kimliğiyle `/calculate` ve
    `/calculate/save` çağırdığında istek reddedilir. Hesap sonucu dönmez, `company_emission`'da kayıt oluşmaz.
  - Veri girişçisi kendisine atanmamış bir kaynakla `/calculate` çağırdığında mevcut erişim reddini alır. Atandığı
    kaynakta önizleme bugünkü gibi çalışır.
  - Şirket kullanıcısının kendi şirketinin kaynağıyla yaptığı hesap ve kayıt değişmez.

  (IK-51; kullanıcı kararı 2026-12-04)

## Veri etkisi
- **Yeni / değişen tablo ve alanlar:**
  - Faktörler için yalnız referans veri eklenir:
    - 3.1/3.2: 240 DEFRA + 240 WTT kopyası; her biri 2 alanlı ve tek sabitli (IK-47).
    - "Otobüs (Servis)": DEFRA ve WTT ağacında step2/step3/step4, 4 alan, birer sabit; referans metni IK-37'ye
      göre.
  - Kayıt tarafında yeni alan gerekmez.
  - Ad/birim ayrımı (IK-14/IK-15), yardım metinleri ve bilgi notu (IK-29, IK-34, IK-36) için çözümü Proje
    Yöneticisi ve UI/UX belirler.
- **Migration:**
  - Veri migration'ı gerekir (IK-48). Bugünkü kurallı yol: `CsvBackedDataMigration` + `data_init_history` kaydı
    ekleyen V-script.
  - Kaynak CSV'ler kopyanın biçiminde değil, ARG_3 sütunu da yok (Mevcut durum §9). Dönüşüm yolunu Proje
    Yöneticisi seçer:
    - CSV'yi dönüştürerek okuyan bir migration, ya da
    - IK-46 satırlarından türetilmiş yeni bir CSV.
  - Mevcut CSV'lere dokunulursa sağlama toplamı kuralı geçerli olur.
  - WTT bağında sonek eşleşmesi riski var: KK-38 bunu doğrular.
- **Mevcut kayıtlar:** veri düzeltmesi yoktur (Yorum A). Mevcut faktör değerleri değişmez.
  - D-1 öncesi çok satırlı Excel'le yüklenmiş 3.4/kiralama kayıtları kendiliğinden düzelmez. Yalnız sürüm notunda
    duyurulur (S-11(a)).
- **Hesaplama etkisi:**
  - Üretimde kopya ile mevcut faktör 2025+ dönemlerinde aynı sonucu verir.
  - 2025 öncesi dönemde kopya en son sabiti, mevcut faktör kendi yıl sabitini kullanır; sonuçlar farklı olabilir.
    Kullanıcı bunu kabul etti (S-13).
  - Excel'de çarpım formüllü çok alanlı birimlerin sonucu değişir (doğru hâle gelir).
  - Sapma kontrolü çok alanlı birimlerde çarpım üzerinden çalışır.
  - Şablon düzeltmesi bugünkü 4 alanlı birimleri de düzeltir.
  - Bakım: DEFRA güncellemelerinde kopyalar da güncellenir (IK-24).

## Uç durumlar ve hatalar
- **Boş/negatif alan:** reddedilir (KK-15–KK-17). FE'deki ARG_1–ARG_3 zorunluluk hatası bu işte düzeltilir.
- **Sıfır değer:** kabul edilir; emisyon 0 olur.
- **Kilitli dönem ve yeniden hesaplama sürerken yazma** (`ERR446`): mevcut kural (KK-18).
- **Yetkisiz kaynak/tesis:** mevcut erişim reddi (KK-20).
- **2025 öncesi dönem:** kopyada yalnız 2025 (3.3 WTT'de 2024) sabiti var. Sistem en son sabiti kullanır; bu
  davranış doğru kabul edildi (S-13, KK-36).
- **Yerel ve test ortamı:** "2026" değerleri V2'de yok. Yerel/test DB'de mevcut faktörün 2025 değeri kopyadan
  farklı görünür. Test beklentileri CSV değerlerine göre kurulur (KK-3, KK-9).
- **Yıl karışımı:** 3.3'te DEFRA kopyası 2025 değerini, WTT kopyası 2024 değerini kullanır (mevcut "Otobüs
  (Genel)" ile aynı durum).
- **Referans yılı:** `defra_2025_yeni` satırlarının referans metni "…2026…" diyor, dönem 2025. Raporda 2025 dönemi
  için kaynak "2026 yayını" görünür. Bu, üretimdeki mevcut faktörlerle aynıdır.
- **Çift sayım:** sistem engellemez; bilgi notu gösterilir (KK-30).
- **Kapsam dışı formüller:** kaçak gaz dolumu, atık su ve Tanap'ta Excel toplama davranışı değişmez (IK-41).
- **Kapsam dışı CSV hatası:** 3.3 `defra_2025_yeni.csv`'deki `EC_CARS_BY_MARKET_SEGMENT_MINI_DIESEL` satırında dönem
  sonu ve birim hatalı (Direktör'e not).
- **Kapsam dışı tuzak:** `/ghg-source/import` kilit, onay, sapma ve kanıt kontrolü yapmıyor (mevcut tuzak).

**İşlenmeyen İş Birimi önerileri**

| Öneri | Konu | Neden işlenmedi |
|---|---|---|
| Ö-2 | Yakıt ya da araç-km bazlı servis yöntemi | Ayrı iş |
| Ö-3 | "Özel > Servis" birim etiketi düzeltmesi | Ayrı küçük iş |
| Ö-4 | Otomatik çift sayım uyarısı | İsteğe bağlı; ileride |
| Ö-5 | Geçmiş hatalı kayıtların tespit listesi | S-11(a): yalnız sürüm notu |
| Ö-9 | Önemlilik/veri kalitesi notu | Kapsam dışı |

## İş planı
1. ◆ Onay 1: tamamlandı (2026-12-03).
2. UI/UX: alan etiketleri, yardım metinleri (IK-29, IK-34), bilgi notu (IK-36), Excel şablonu başlık notları.
3. Proje Yöneticisi: kopya türetme ve veri migration'ı (IK-46…IK-49), ad/birim ayrımı, Excel toplama ve sapma
   kuralları.
4. Backend:
   - kopya migration'ı (3.1/3.2 DEFRA + WTT, 3.3 Otobüs (Servis) + WTT, 4 alan desteği);
   - kopya-CSV eşitlik kontrolü;
   - şablon sütunları;
   - iki Excel yolunda satır bazlı çarpım ve boş alan reddi;
   - sapma kontrolü;
   - doğrulama Excel'inde birim;
   - sürüm notu (IK-45).
5. Frontend (carbon): alan zorunluluğu düzeltmesi, yardım metinleri ve bilgi notu.
6. QA: KK-1–KK-40 (KK-24 kaldırıldı).

## Açık sorular
Yok. Tüm sorular Onay kapısı 1'de (2026-12-03) kapandı.

**Kapanan sorular**
- [x] S-12 — (a) Kopyalar `defra_2025_yeni.csv` / WTT CSV değerleriyle eklenir; mevcut faktörler aynen kalır
  (kullanıcı, Onay 1). DEFRA 2026 değerleri üretimde yüklü olduğundan kopya ile mevcut faktör üretimde 2025+
  dönemlerinde aynı sonucu verir. IK-5 ve IK-11 güncellendi; KK-3 ve KK-9 CSV değerleriyle kesinleşti.
- [x] S-13 — Kopyalara yalnız 2025 ve sonrası (3.3 WTT'de 2024) eklenir. 2025 öncesi dönemde sistemin en son
  sabiti kullanması doğru kabul edildi; hata verilmez (kullanıcı, Onay 1). IK-47, KK-5 ve KK-36 güncellendi.
- [x] S-1 — (a) Mevcut faktörler korunur, kopyalar eklenir (kullanıcı, Onay 1).
- [x] S-9 — (a) Güzergâh bilgisi satır açıklamasına yazılır; Excel'de açıklamalar birleşip korunur (IK-44).
- [x] S-10 — (a) Servis kopyası yalnız 3.3'te olur; 3.4/3.5 ve 3.1/3.2 araç-km faktörleri kapsam dışı.
- [x] S-11 — (a) Geçmiş hatalı Excel kayıtları yalnız sürüm notunda duyurulur (IK-45).
- [x] S-2 — (a) Çoklu satır yalnız Excel'de; ekranda dönem başına tek satır kalır (kullanıcı, Onay 1). IK-25 ve
  KK-24 kaldırıldı; IK-33 güncellendi.
- [x] S-3 — (a) "Sefer (km)" kişi başı günlük gidiş + dönüş km; formül değişmez (kullanıcı, Onay 1). IK-31
  kesinleşti.
- [x] S-4 — Excel toplama kuralı tüm çarpım formüllü çok alanlı birimlere uygulanır (D-1).
- [x] S-5 — (a) İş Birimi'nin önerdiği ayırt edici adlar (kullanıcı, Onay 1). IK-7 ve IK-14 kesinleşti.
- [x] S-6 — Çift sayım: engel yok, kural ve bilgi notu var (D-6).
- [x] S-7 — Sapma çarpım üzerinden ölçülür (Ö-1).
- [x] S-8 — Faktör kabul edilebilir; varsayım raporda görünür (D-5).
