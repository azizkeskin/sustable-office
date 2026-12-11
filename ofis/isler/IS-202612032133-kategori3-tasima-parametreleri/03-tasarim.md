# 03 — Tasarım: IS-202612032133 kategori3-tasima-parametreleri

Yazan: UI/UX · Dayanak: `01-analiz.md` (onaylı, 2026-12-03), `02-is-birimi.md`

**Tasarım ilkesi:** Yeni bileşen yok. Çok alanlı giriş bugün 3.4 Havayolu'nda çalışıyor: birim adı "Yolcu x km",
alanlar "km" ve "Yolcu Sayısı". Ekranda dönem satırında iki sütun, Excel şablonunda Dönem'den sonra iki sütun olarak
görünüyor. Yeni faktörler bu desene oturur. Sütun başlıkları step4 alan etiketlerinden (`emission_parameter`, ARG_0…ARG_3)
dinamik gelir. Bu iş yalnız şunları ekler:
- etiketler ve yardım metinleri;
- bir bilgi notu;
- birkaç eksik düzeltmesi (4. alanın gösterimi, zorunluluk, hata mesajı).

Bu belgede "kopya" 3.1/3.2'deki "ton x km (ton ve km ayrı)" birimlerini, "Servis" de 3.3'teki
"Otobüs (Servis) — yolcu-km" faktörünü anlatır.

## Ekran akışı
1. **GHG kaynağı tanımı** (`/ghg-source/create/{grupId}`). Kullanıcı faktörü seçer:
   - 3.1/3.2: veritabanı → taşıma türü → araç türü → girdi → **birim**;
   - 3.3: veritabanı → **Otobüs → Otobüs (Servis) — yolcu-km**.

   Yeni faktörlerden biri seçilince faktör kartının altında bilgi notu açılır (E-1). Kaydetme engellenmez.
2. **Hesaplama diyaloğu** (`/calculate` → kaynak → tesis/yıl → "Hesapla" diyaloğu, 1. adım). "Tüketim Verisi" tablosunda
   dönem satırları, alanlar kadar sütun içerir (2 ya da 4). Sütun başlığındaki ⓘ alan tanımını verir. Tablonun üstünde
   yöntem notu bulunur (E-2). "Hesapla" düğmesi zorunluluk kontrolü yapar ve 2. adıma geçer.
3. **Hesaplama sonuçları** (aynı diyalog, 2. adım; E-3). Dönem başına faaliyet verisi, faaliyet miktarı, emisyon ve
   sapma uyarısı gösterilir → "Kaydet".
4. **Excel ile toplu giriş:**
   - GHG kaynağı listesinde "Excel İndir" ile şablon indirilir (X-1).
   - Kullanıcı aynı tesis ve dönem için birden çok satır doldurur.
   - Şablon iki yoldan yüklenir:
     - şirket kullanıcısı "Excel Yükle" ile (doğrudan kayıt);
     - veri girişçisi "Excel ile Hesapla" ile (önizleme = E-3, sonra kaydet).
5. **Onay / admin:** Onaylayan, bekleyen kaydı onay diyaloğunda alan alan görür (E-4). Admin, kayıt güncelleme
   diyaloğunda alanları düzeltir (E-5).
6. **Raporlar:** ISO doğrulama Excel'i (X-2) ve ISO 14064-1 Word raporu (X-3).

## Ekranlar

### E-1 GHG kaynağı tanımı — uygulama: `platform/carbon`, yol: `/ghg-source/create/{id}`
Dosyalar: `views/ghg-source/create/index.tsx`, `views/ghg-source/create/components/ghg-source-data.tsx`,
`components/emission-form/inputs/{step2,step4}.tsx`.

- **Kullanılan mevcut bileşenler:**
  - Faktör seçicileri değişmez: `CardBlock` ("Form Verileri" kartı) ve `RHFTextField select`.
  - Bilgi notu için MUI `Alert severity="info"` kullanılır. Carbon'da aynı kullanım:
    `calculation-results/index.tsx` sapma uyarısı. Not, "Form Verileri" `CardBlock`'unun içinde, seçici ızgarasının
    altına konur.
- **Seçim listeleri (veri; FE değişikliği yok):**

  | Kategori | Liste | Görünen seçenekler (sıralama mevcut: ada göre artan) | KK |
  |---|---|---|---|
  | 3.1 / 3.2 | Birim (step4), ör. DEFRA > Karayolu-Ağır Yük Taşıtı (Dizel) > Dorsesiz Araç (3.5 - 7.5 ton) > %100 Dolu | `km` · `ton x km` · `ton x km (ton ve km ayrı)` (EN: `km` · `tonne x km` · `tonne x km (tonne and km entered separately)`) | KK-1, KK-6 |
  | 3.3 | Araç türü (step2), DEFRA > Otobüs | `Otobüs (Genel)` · `Otobüs (Servis) — yolcu-km` (EN: `Average Local Bus`* · `Bus (Employee shuttle) — passenger-km`) | KK-7 |
  | 3.3 | Birim (step4), Otobüs (Servis) | Tek seçenek, `Yolcu x km` (EN `Passenger x km`). "Varsayılan" değilse seçici görünür ve tek seçenekle dolu gelir (mevcut `EmissionStep4Input` davranışı) | KK-8 |
  | 3.3 | Özel > Servis | Değişmez; aynı ad, tek "km" alanı | KK-35 |

  \* EN step2 adı mevcut veride ne ise o kalır.
- **Alanlar:** Yeni form alanı yoktur. Bilgi notu bir alan değildir, salt okunur bir bileşendir.

  | Öğe | Tür | Ne zaman görünür | KK |
  |---|---|---|---|
  | Bilgi notu (3.1/3.2 metni) | `Alert` info, kapatılamaz | Seçili birim bir kopya olduğunda (kategori 7 ya da 8) | KK-30 |
  | Bilgi notu (3.3 metni) | `Alert` info, kapatılamaz | Seçili step2 "Otobüs (Servis) — yolcu-km" olduğunda (kategori 9) | KK-30 |

  Not seçim değişince hemen görünür ya da kaybolur. "Kaydet" düğmesi nottan etkilenmez (IK-40).
- **Durumlar:**
  - boş: kategori seçilmemiş → mevcut "noSelectedCategory" boş içeriği; not görünmez.
  - yükleniyor: seçici listeleri yüklenirken not görünmez.
  - hata: mevcut "Bu seçim için veri bulunamadı" uyarısı.
  - yetkisiz: mevcut rota koruması (`AccessLevelRoles`).
  - salt okunur: tanım ekranında kilit kavramı yok. Mevcut kaynağın faktörü değiştirilemez (IK-13); tanımlı kaynakta
    seçiciler `disabled` kalır.
- **Metinler (tr / en):**

  `ghgSource.create.transportCopyNotice.title`
  - tr: "Kapsam ve çift sayım"
  - en: "Boundary and double counting"

  `ghgSource.create.transportCopyNotice.freight` (3.1/3.2)
  - tr: "Şirketin sahip olduğu ya da işlettiği araçlarla yapılan taşımalar bu kategoriye girmez; Kategori 1 (mobil
    yanma) altında raporlanır. Aynı taşıma akışı bir dönemde yalnız bir GHG kaynağında raporlanır. Tek alanlı
    \"ton x km\" kaynağından bu kaynağa geçtiyseniz, geçiş ayından itibaren eski kaynağa veri girmeyin."
  - en: "Transport in vehicles owned or operated by the company is not part of this category; report it under
    Category 1 (mobile combustion). Report each transport flow in only one GHG source per period. If you switch from
    a single-field \"tonne x km\" source to this one, stop entering data in the old source from the switch month on."

  `ghgSource.create.transportCopyNotice.shuttle` (3.3)
  - tr: "Şirketin sahip olduğu ya da işlettiği servis araçları bu kategoriye girmez; Kategori 1 (mobil yanma) altında
    raporlanır. Servis firmasının yakıtını şirketiniz alıp Kategori 1'de raporluyorsa aynı servisi burada girmeyin.
    Aynı servis hattı bir dönemde yalnız bir GHG kaynağında raporlanır. Aynı çalışanlar için \"Otobüs (Genel)\",
    \"Otobüs (Servis) — yolcu-km\" ve \"Özel > Servis\" aynı dönemde birlikte kullanılmaz."
  - en: "Shuttle vehicles owned or operated by the company are not part of this category; report them under
    Category 1 (mobile combustion). If your company buys the shuttle operator's fuel and reports it in Category 1, do
    not enter the same shuttle here. Report each shuttle line in only one GHG source per period. Do not use \"Average
    Local Bus\", \"Bus (Employee shuttle) — passenger-km\" and \"Custom > Shuttle\" for the same employees in the same
    period."

### E-2 Hesaplama diyaloğu, 1. adım "Tüketim Verisi" — uygulama: `platform/carbon`, yol: `/calculate` (diyalog)
Dosyalar: `views/calculate/create/calculate-dialog/calculate-form/{index.tsx, consumption-data/index.tsx}`.

- **Kullanılan mevcut bileşenler:**
  - Tablo değişmez: `CustomDataGrid` (`@sustable/mindash/custom-data-grid`), sayı girişi `BaseInputRenderer` ve
    dönem seçimi `MultiMonthPicker`.
  - Sütun başlığı yardımı için `GridColDef.renderHeader`: başlık metninin yanında `Iconify icon="eva:info-outline"`
    ve onu saran MUI `Tooltip` (`arrow`, `placement="top"`). Aynı desen
    `views/ghg-source/create/components/deviation-threshold-field.tsx`'te var.
  - Yöntem notu için MUI `Alert severity="info"`. Not `Card` içinde, `CardHeader` ile tablo arasında durur ve yalnız
    kopya ya da Servis biriminde görünür.
  - Hata bildirimi için `enqueueSnackbar` (warning). `selectPeriodFirst` için de aynı desen kullanılıyor.
- **Görünüm (dönem başına tek satır; S-2(a)):**

  3.1/3.2 kopya (KK-3, KK-4):

  | Dönem | ton ⓘ | km ⓘ | 🗑 |
  |---|---|---|---|
  | Ocak | 10,00 | 250,00 | |

  Otobüs (Servis) (KK-8, KK-9):

  | Dönem | Vardiya Sayısı ⓘ | Sefer (km) ⓘ | Servise Binen Kişi Sayısı ⓘ | Çalışma Günü ⓘ | 🗑 |
  |---|---|---|---|---|---|
  | Ocak | 3,00 | 40,00 | 30,00 | 22,00 | |

  - Sütun genişlikleri değişmez: 2 alanda 180 px, 4 alanda 4 × 180 px.
  - Sayı biçimi değişmez: `0,0.00[0000]` (tr: `2.500,00`, en: `2,500.00`).
  - Birim, alan etiketinde görünür: "ton", "km", "Sefer (km)". Sayım alanları (vardiya, kişi, gün) birimsizdir.
- **Alanlar:**

  | Alan (etiket tr / en) | Tür | Zorunlu | Doğrulama | KK |
  |---|---|---|---|---|
  | ton / tonne | sayı, ondalıklı | evet | boş olamaz; ≥ 0 (negatif girilemez; mevcut giriş bileşeni "-" kabul etmiyor) | KK-3, KK-4, KK-15, KK-16, KK-28 |
  | km / km | sayı, ondalıklı | evet | aynı | KK-3, KK-4, KK-15, KK-16, KK-28 |
  | Vardiya Sayısı / Number of Shifts | sayı | evet | aynı | KK-8, KK-9, KK-15, KK-29 |
  | Sefer (km) / Trip (km) | sayı, ondalıklı | evet | aynı | KK-8, KK-9, KK-15, KK-29 |
  | Servise Binen Kişi Sayısı / Shuttle Riders per Shift | sayı | evet | aynı | KK-8, KK-9, KK-15, KK-29 |
  | Çalışma Günü / Working Days | sayı | evet | aynı | KK-8, KK-9, KK-15, KK-29 |

  - Etiketler referans veriden gelir (`emission_parameter` tr/en). FE'de sabit metin yoktur.
  - **Zorunluluk düzeltmesi (KK-15):** Kontrol yalnız ARG_0'a değil, birimde tanımlı her alana uygulanır.
    `calculate-form/index.tsx`'teki `schema.shape(...)` sonucu atanmadığı için bugün ARG_1–ARG_3 zorunlu değil. Bu
    düzeltme bütün birimleri kapsar; mevcut tek alanlı birimlerde davranış değişmez.
  - Sıfır kabul edilir; emisyon 0 olur.
- **Durumlar:**
  - boş: dönem seçilmemişse mevcut "selectPeriodFirst"/"noRows" içeriği. Birim yoksa "emptyContent".
  - yükleniyor: mevcut `LoadingContent`.
  - hata (istemci): boş alan → snackbar `missingArgument` (alan adı ve dönemle; KK-15). Hatalı ilk hücre gösterilir.
    Diyalog ilerlemez.
  - hata (sunucu): negatif değer (Excel/admin yolu) → mevcut `ERR064`. Kilitli yıl ya da yeniden hesaplama sürüyor →
    mevcut kilit / `ERR446` mesajı (KK-18). Sunucu hataları mevcut `errorMutationMiddleware` snackbar'ıyla gösterilir.
  - yetkisiz: atanmamış kaynak → mevcut erişim reddi (KK-20).
  - salt okunur: kilitli dönemde form açılır ama kayıt sunucuda reddedilir (mevcut davranış, değişmez; KK-18).
- **Yardım metinleri (ⓘ tooltip; KK-28, KK-29):** Ekran ve Excel şablonu **aynı metni** kullanır (bkz. Açık soru
  UX-1). Metinler:

  | Alan | tr | en | IK |
  |---|---|---|---|
  | ton | "Bu taşımada taşınan yükün kütlesi (ton). Ambalaj dahildir; araç darası ve araç kapasitesi girilmez." | "Mass of the goods carried in this shipment (tonnes), packaging included. Do not enter vehicle tare weight or vehicle capacity." | IK-26 |
  | km | "Yükün bu taşıma ayağında kat ettiği fiili yol mesafesi (km). Tek yöndür; boş dönüş eklenmez." | "Actual road distance travelled by the goods on this transport leg (km). One way only; do not add the empty return." | IK-27 |
  | Vardiya Sayısı | "Bu satırın temsil ettiği vardiya sayısı. Vardiyalar arasında kişi sayısı ya da mesafe farklıysa her vardiyayı Excel'de ayrı satırda girin (vardiya = 1)." | "Number of shifts this row represents. If rider count or distance differs between shifts, enter each shift on its own Excel row (shifts = 1)." | IK-33 |
  | Sefer (km) | "Bir kişinin bir iş gününde servisle kat ettiği gidiş + dönüş mesafesi (km). Mümkünse ortalama yolcu mesafesini girin; güzergâhın tam uzunluğu emisyonu bir miktar yüksek gösterir." | "Round-trip distance one person travels by shuttle in one working day (km). Use the average passenger distance where possible; the full route length slightly overstates emissions." | IK-31, IK-34 |
  | Servise Binen Kişi Sayısı | "Bir vardiyada servisi fiilen kullanan ortalama kişi sayısı. Kayıtlı kişi sayısı ya da tüm vardiyaların toplamı değildir." | "Average number of people actually riding the shuttle in one shift. Not the registered headcount and not the total of all shifts." | IK-30 |
  | Çalışma Günü | "Dönemde servisin bu vardiya için fiilen çalıştığı gün sayısı. Resmî tatil, kapalı gün ve uzaktan çalışma günleri hariçtir. Aylık dönemde o ayın, yıllık dönemde yılın gün sayısı girilir." | "Days in the period on which the shuttle actually ran for this shift, excluding public holidays, closure days and remote-work days. For a monthly period enter that month's days; for an annual period, the year's days." | IK-32 |

- **Yöntem notu (`Alert` info, tablo üstü):**

  `calculate.calculateDialog.form.methodNotice.freight` (3.1/3.2 kopya; KK-28, IK-28, IK-29)
  - tr: "Faaliyet miktarı ton × km (ton-km) olarak hesaplanır. Farklı taşıma türlerinden oluşan bir sevkiyatın (ör. deniz
    + kara) her ayağını kendi faktörüyle ayrı GHG kaynağında girin. Aracın tamamı size tahsisliyse (komple yük)
    \"km\" (araç-km) birimi, parsiyel ya da paylaşımlı taşımada (parsiyel, kargo, deniz, hava) bu birim daha temsil
    edicidir. 3.1: bedelini şirketin ödediği giriş ve çıkış taşımaları; 3.2: şirketin ödemediği, satış sonrası
    taşımalar. Ekranda dönem başına tek satır girilir; bir dönemde birden çok sevkiyat varsa Excel ile her sevkiyatı
    ayrı satırda girin."
  - en: "Activity amount is calculated as tonnes × km (tonne-km). Enter each leg of a multimodal shipment (e.g. sea +
    road) in a separate GHG source with its own factor. If the whole vehicle is dedicated to you (full truckload), the
    \"km\" (vehicle-km) unit is more representative; for part loads or shared transport (LTL, parcel, sea, air) this
    unit is. 3.1: inbound and outbound transport paid for by the company; 3.2: post-sale transport not paid for by the
    company. The screen takes one row per period; if a period has several shipments, use the Excel upload and enter
    each shipment on its own row."

  `calculate.calculateDialog.form.methodNotice.shuttle` (Servis; KK-29, IK-33, IK-34, IK-37)
  - tr: "Faaliyet miktarı vardiya × sefer (km) × kişi × gün = yolcu-km olarak hesaplanır. Ekranda dönem başına tek satır
    girilir. Vardiyalar arasında kişi sayısı ya da mesafe farklıysa ya ağırlıklı ortalama kullanın ya da vardiyaları
    ayrı GHG kaynağında tanımlayın. En doğru yol, Excel ile her vardiyayı aynı dönem için ayrı satırda girmektir.
    Faktör DEFRA \"Average local bus\" yolcu-km faktörüdür ve İngiltere yerel otobüslerinin ortalama doluluğunu
    varsayar. Araç-km ya da yakıt verisi biliniyorsa o yöntem daha temsil edicidir."
  - en: "Activity amount is calculated as shifts × trip (km) × riders × days = passenger-km. The screen takes one row
    per period. If rider count or distance differs between shifts, either use a weighted average or define each
    shift as a separate GHG source. The most accurate way is the Excel upload with one row per shift for the same
    period. The factor is the DEFRA \"Average local bus\" passenger-km factor and assumes UK average local-bus
    occupancy. If vehicle-km or fuel data is known, that method is more representative."

- **Hata metni:** `calculate.calculateDialog.form.missingArgument`
  - tr: "\"{{field}}\" alanı boş bırakılamaz ({{period}})."
  - en: "\"{{field}}\" cannot be empty ({{period}})."
  - `{{field}}` sütun etiketidir; `{{period}}` satırın gösterilen dönemidir ("Ocak", "2025").

### E-3 Hesaplama sonuçları / toplu Excel önizlemesi — uygulama: `platform/carbon`, yol: `/calculate` (diyalog, 2. adım) ve GHG kaynağı listesi → "Excel ile Hesapla"
Dosyalar: `calculation-results/{use-emission-table-data.tsx, result-table-row.tsx}`,
`components/ghg-source/excel-calculate-dialog.tsx`.

- **Kullanılan mevcut bileşenler:**
  - "Faaliyet Verisi" hücresindeki `Chip` (`variant="soft"`) listesi;
  - sapma için `Tooltip` ve `WarningAmberRoundedIcon`;
  - kayıt öncesi sapma onayı için `ConfirmDialog` ve `Alert` (mevcut).
- **Faaliyet Verisi hücresi:**

  | Öğe | Gösterim | KK |
  |---|---|---|
  | Alan çipleri | `ton: 10` · `km: 250`; Servis'te dört çip | KK-3, KK-8, KK-19 |
  | Faaliyet miktarı çipi (yeni, mevcut `Chip`) | `Faaliyet miktarı: 2.500 ton x km`, renk `primary` (soft). Birim fiziksel birimdir: "ton x km" / "yolcu x km" (IK-15) | KK-3, KK-9, KK-12, KK-13, KK-14, KK-25, KK-26 |

  - **Düzeltme:** Çip listesi bugün yalnız arg0–arg2'yi gösteriyor ve değeri 0 olan alanı gizliyor
    (`use-emission-table-data.tsx`). Birimde tanımlı her alan (en fazla 4) değeri 0 da olsa gösterilir. Bu düzeltme
    olmadan Servis'in "Çalışma Günü" alanı görünmez (KK-8).
  - **Çok satırlı Excel dönemi** (KK-12/13/25/26): dönemin faaliyet miktarı Σ(satır çarpımı)'dır ve miktar çipinde
    görünür. Alan çiplerinin bu durumda ne göstereceği, kaydın alanlarının nasıl saklanacağına bağlıdır (Açık soru
    UX-2). Tasarım kuralı: miktar çipi her zaman doğru toplamı gösterir. Alan çipleri yanıltıcı olacaksa yerlerine
    `{{n}} satır` çipi (`default`) gösterilir.
  - Miktar çipi yalnız çarpım formüllü çok alanlı birimlerde görünür (yeni birimler, 3.4 Havayolu, kiralama
    "Adet × …"). Tek alanlı birimlerde, `STOK_` birimlerinde ve özel formüllü birimlerde görünmez; o birimlerde hücre
    bugünkü gibidir (KK-6, KK-27).
- **Sapma (KK-32, KK-33):**
  - Çarpım formüllü çok alanlı birimde sapma tek satırla gösterilir: tooltip'te
    `• Faaliyet miktarı (ton x km): +X% (ortalamanın üzerinde)`.
  - Uyarı rengi (`warning`) alan çiplerine değil, miktar çipine uygulanır.
  - Diğer birimlerde bugünkü alan bazlı gösterim aynen kalır.
- **Açıklama:** Excel önizlemesinde açıklama alanı (`showDescriptionInput`) mevcut. Satır açıklamalarından birleşen
  metin varsayılan değer olarak bu alanda görünür (KK-34). Birleştirme biçimi X-1'de.
- **Durumlar:**
  - boş: Excel'de geçerli satır yoksa sunucu hatası döner (önizleme açılmaz).
  - yükleniyor: mevcut `LoadingButton` yükleniyor durumu.
  - hata: X-1 hata tablosundaki mesajlar snackbar'da (KK-16, KK-17, KK-18).
  - yetkisiz: KK-20 erişim reddi.
  - salt okunur: kilitli yıl → kaydetmede kilit hatası.
- **Metinler (tr / en):**
  - `calculate.calculateDialog.results.activityAmount`
    - tr: "Faaliyet miktarı: {{value}} {{unit}}"
    - en: "Activity amount: {{value}} {{unit}}"
  - `calculate.calculateDialog.results.rowCount`
    - tr: "{{n}} satır"
    - en: "{{n}} rows"
  - `calculate.calculateDialog.results.activityAmountDeviation`
    - tr: "Faaliyet miktarı ({{unit}})"
    - en: "Activity amount ({{unit}})"
  - Değer `fNumberFormat` ile biçimlenir (mevcut).

### E-4 Onay diyaloğu — uygulama: `platform/carbon`, yol: `/admin/pending-approvals`
Dosya: `views/admin/pending-approvals/components/approve-emission-dialog.tsx`.
- Mevcut alan tablosu (`row.arguments`, en fazla 4) değişmeden kullanılır. Kopyada 2, Servis'te 4 satır görünür ve
  düzenlenebilir (KK-19).
- Her alan zorunludur. Boş alanda kaydetme engellenir ve E-2'deki `missingArgument` metni kullanılır (KK-15).
  `{{period}}` yerine onaylanan dönem yazılır.
- Yardım tooltip'i ve yöntem notu burada **yoktur**: KK-28/29 yalnız giriş ekranını ister.

### E-5 Admin kayıt güncelleme — uygulama: `platform/carbon`, yol: `/admin/emission-records`
Dosya: `views/admin/emission-records/components/emission-update-dialog/index.tsx`.
- Sütunlar zaten `arg0Unit…arg3Unit` etiketlerinden dinamik gelir. Kopyada iki, Servis'te dört sütun görünür ve
  düzenlenir (KK-21).
- Boş alan için E-2'deki doğrulama ve metin kullanılır. Negatif değer için mevcut `ERR064` gösterilir (KK-15, KK-16).

### Ortak durumlar — veri kilidi ve onay akışı
Kilit (KK-18), onay akışı (KK-19) ve erişim reddi (KK-20) için yeni bir ekran ya da metin yoktur. Bunlar mevcut
mesajlarla gösterilir. QA, bu mesajların yeni birimlerde de çıktığını doğrular.

## Excel / PDF / Word çıktısı

### X-1 Excel toplu giriş şablonu ve içe aktarma
- **Üreten taraf:** backend `EmissionGhgSourceService.emissionImportTemplate` (`ExcelUtils`, Apache POI).
  Okuyan taraf: `EmissionGhgSourceImportService` (kullanıcı) ve `BulkEmissionCalculateService` (veri girişçisi).
- **Dosya ve sekmeler (değişmez):**
  - dosya adı = GHG kaynağı adı;
  - 1. sekme = kaynak adı (veri girişi);
  - 2. sekme "Tesisler" = çok gizli, korumalı.
- **Sütun sırası (KK-10, KK-11; IK-20, IK-21):**

  | Sütun | A | B | C | D | E | F | G | H | I | J | K |
  |---|---|---|---|---|---|---|---|---|---|---|---|
  | 3.1/3.2 kopya | Tesis Kodu | Tesis | Tier | Veritabanı | Emisyon Faktörü Bilgileri | Dönem | **ton** | **km** | **Açıklama** | | |
  | Otobüs (Servis) | Tesis Kodu | Tesis | Tier | Veritabanı | Emisyon Faktörü Bilgileri | Dönem | **Vardiya Sayısı** | **Sefer (km)** | **Servise Binen Kişi Sayısı** | **Çalışma Günü** | **Açıklama** |

  - **Düzeltme:** Şablon bugün yalnız ARG_0–ARG_2 başlığını yazıyor. ARG_3 başlığı da yazılır ve "Açıklama" her zaman
    son alan sütunundan sonra gelir. Bu, bugünkü 4 alanlı birimleri de düzeltir.
  - Alan başlıkları, ekrandaki gibi referans veri etiketidir (kullanıcı dili). Diğer başlıklar bugünkü gibi Türkçedir.
  - "Emisyon Faktörü Bilgileri" hücresi mevcut kuralla oluşur ("Varsayılan" adımlar atlanır). Örnekler:
    - `Karayolu-Van Tipi Araç > 1.305 tona kadar > Dizel > ton x km (ton ve km ayrı)`
    - `Otobüs > Otobüs (Servis) — yolcu-km > Yolcu x km`
  - Sütun genişliği: alan sütunları en az 18 karakter, "Açıklama" en az 40 karakter. A–E bugünkü gibi otomatik.
  - Alan hücrelerinde biçim zorlanmaz (sayı). Ondalık ayırıcı Excel'in yerel ayarına bağlıdır (mevcut).
- **Satırlar:**
  - Şablon bugünkü gibi her tesis için bir satır ve Dönem'i dolu olarak gelir.
  - Kullanıcı aynı tesis ve dönem için satırı kopyalayıp çoğaltabilir. Her satır bir sevkiyat, ayak ya da vardiyadır.
  - Örnek doldurma (KK-12, KK-34):

    | Tesis | Dönem | ton | km | Açıklama |
    |---|---|---|---|---|
    | Gebze | 2025-03 | 10 | 100 | Güzergâh A |
    | Gebze | 2025-03 | 20 | 50 | Güzergâh B |

    Sonuç: Mart 2025'in faaliyet miktarı 2.000 ton x km. Kayıt açıklaması "Güzergâh A; Güzergâh B" olur.
- **Başlık notları (hücre yorumu; KK-28, KK-29):** "Dönem" başlığındaki mevcut yorum deseni kullanılır
  (`Drawing.createCellComment`). Yorum kutusu 4 sütun × 6 satır boyutundadır.

  | Başlık hücresi | Yorum metni | KK |
  |---|---|---|
  | Dönem (mevcut yorum, metne ek) | Mevcut metin + "Aynı tesis ve dönem için birden çok satır girebilirsiniz; her satırın çarpımı ayrı hesaplanıp toplanır." | KK-12, KK-13 |
  | Her alan başlığı (G…J) | E-2 yardım tablosundaki o alanın metni | KK-28, KK-29 |
  | Emisyon Faktörü Bilgileri | E-2 yöntem notu (freight ya da shuttle metni) | KK-28, KK-29 |
  | Açıklama | "Güzergâh, irsaliye no vb. yazın. Aynı dönemdeki satırların açıklamaları kayıtta birleştirilir." / "Enter route, waybill no., etc. Descriptions of rows in the same period are merged in the record." | KK-34 |

  Yorum dili alan başlıklarının diliyle aynıdır (kullanıcı dili).
- **Açıklama birleştirme (KK-34; IK-44):**
  - Aynı dönemin satır açıklamaları, dosyadaki sırayla `; ` ayracıyla birleştirilir.
  - Boş açıklamalar atlanır. Aynı metin tekrar ederse bir kez yazılır.
  - Mevcut birleştirme bunlardan farklıysa Proje Yöneticisi mevcut olanı korumayı seçebilir. KK-34 için iki ifadenin
    de görünmesi yeterlidir.
- **İçe aktarma hataları:** Hata olursa dosyanın tamamı reddedilir ve hiçbir satır kaydedilmez (KK-17). Hatalar
  snackbar'da gösterilir.

  | Durum | Mesaj tr / en | KK |
  |---|---|---|
  | Bir satırda alan hücresi boş | "{0}. satırdaki \"{1}\" değeri boş olamaz. Lütfen excelinizi kontrol ediniz." / "The \"{1}\" value in row {0} cannot be empty. Please check your excel." (`{0}` Excel satır numarası, başlık 1. satır; `{1}` alan başlığı). Mevcut `ERR118` biçimine benzer; yeni kod mu, ERR118 mi kullanılacağına backend karar verir | KK-17 |
  | Negatif değer | Mevcut `ERR064` "Emisyon değeri negatif olamaz." / "Emission value cannot be negative." Satır numarası eklenmesi önerilir: "{0}. satırda…" | KK-16 |
  | Kilitli yıl, yeniden hesaplama sürüyor | Mevcut mesajlar | KK-18 |
  | Atanmamış kaynak | Mevcut erişim reddi | KK-20 |

  Bugün `BulkEmissionCalculateService` ARG_0'ı boş satırı sessizce atlıyor; bu davranış yerini hataya bırakır
  (IK-22). Tamamen boş satırlar (tesis, dönem ve alanlar boş) yine sessizce atlanır.

### X-2 ISO 14064-1 doğrulama Excel'i
- **Üreten taraf:** backend `Iso14064VerificationExcelUtils` (`CompanyEmissionExcelDto`, `@ExportAware`).
- **Düzen:** Sekme, sütun ve dosya adı değişmez. Yeni kaynaklar mevcut satır yapısına girer.
- **Değişen hücreler:**

  | Sütun (tr) | Kopya 3.1/3.2 satırı | Otobüs (Servis) satırı | KK |
  |---|---|---|---|
  | Kategori adı (`categoryName`, sabitin adı) | CSV'deki sabit adı (mevcut faktörünkiyle aynı) | tr "Otobüs - Otobüs (Servis) — yolcu-km" / en "Bus - Bus (Employee shuttle) — passenger-km" | KK-22 |
  | Faaliyet Verisi | Σ(ton × km), ör. 2.000 | Σ(vardiya × km × kişi × gün), ör. 34.650 | KK-22 |
  | Birim | tam olarak `ton x km` (en `tonne x km`); ayırt edici ek **yok** | tam olarak `yolcu x km` (en `passenger x km`) | KK-22 |
  | Referanslar | CSV referans metni ("…Company Reporting, 2026, Freighting goods") | IK-37 metni (X-3'teki öneri) | KK-31 |

  - Birim sütununda seçim listesindeki ad değil fiziksel birim yazar.
  - Mevcut `UNIT_CONVERSION_MAP` (step4 koduna göre birim etiketi) bu ihtiyaç için bir yol olabilir; seçim Proje
    Yöneticisinindir.
  - Sayı biçimi mevcut sütun biçimidir.
- **Regresyon:** Tek alanlı "ton x km" ve "Otobüs (Genel)" satırları aynen kalır (KK-6).

### X-3 ISO 14064-1 Word raporu
- **Üreten taraf:** backend `Iso14064ReportUtils`. Düzende değişiklik yok; yeni kaynaklar veriyle gelir.
- **Emisyon tabloları:** Kopya ve Servis kaynaklarının emisyonları ilgili satırlarda ve kategori toplamlarında yer
  alır:
  - 3.1 Yukarı Yönlü Taşımacılık;
  - 3.2 Aşağı Yönlü Taşımacılık;
  - 3.3 Çalışan İşe Gidiş Geliş.

  WTT emisyonları mevcut WTT satırlarına girer (KK-23).
- **Faktör kaynak tablosu:** Mevcut sütunlar No, Kategori, Alt kategori, Referanslanan veri, Faktör ve Referans'tır.
  "Otobüs (Servis)" satırı (KK-31, IK-37):
  - Referanslanan veri (`description`):
    - tr: "Otobüs - Otobüs (Servis) — yolcu-km"
    - en: "Bus - Bus (Employee shuttle) — passenger-km"
  - Faktör: 0,10151 (mevcut `numberFormat`)
  - Referans (önerilen metin):
    - tr: "DEFRA – UK Government GHG Conversion Factors for Company Reporting, 2026, Business travel – land > Bus >
      Average local bus (yolcu-km, İngiltere ortalama doluluğu)"
    - en: "DEFRA – UK Government GHG Conversion Factors for Company Reporting, 2026, Business travel – land > Bus >
      Average local bus (passenger-km, UK average occupancy)"
  - WTT satırının referansı: "DEFRA 2024" + aynı parantez eki.
  - Faktör açıklaması (sabitin `description`'ı), raporda değil, veride durur:
    - tr: "Ortalama doluluk varsayımlı yolcu-km faktörüdür; gerçek doluluk ve araç-km biliniyorsa araç-km ya da yakıt
      bazlı yöntem daha temsil edicidir."
    - en: "Passenger-km factor with an average-occupancy assumption; if actual occupancy and vehicle-km are known,
      a vehicle-km or fuel-based method is more representative."
- 3.1/3.2 kopyalarının referans metni CSV'den aynen gelir; rapordaki görünüşleri mevcut faktörle aynıdır.

## KK kapsama tablosu
| KK | Tasarım öğesi |
|---|---|
| KK-1, KK-7, KK-35 | E-1 seçim listeleri |
| KK-2, KK-5, KK-36, KK-37, KK-38 | Veri/migration: ekran etkisi yok (birim listesinde kopyalar görünür) |
| KK-3, KK-4, KK-8, KK-9 | E-2 sütunlar, E-3 alan ve miktar çipleri |
| KK-6 | E-1 (mevcut seçenekler), E-3 (tek alanlı birim hücresi değişmez), X-2 regresyon |
| KK-10, KK-11 | X-1 sütun sırası |
| KK-12, KK-13, KK-14, KK-25, KK-26 | X-1 çok satır, E-3 miktar çipi |
| KK-15, KK-16, KK-17 | E-2 zorunluluk ve hata metni, E-4/E-5, X-1 hata tablosu |
| KK-18, KK-19, KK-20, KK-21 | Ortak durumlar, E-4, E-5 |
| KK-22 | X-2 |
| KK-23 | X-3 emisyon tabloları |
| KK-27 | E-3 (miktar çipi `STOK_`'ta yok) |
| KK-28, KK-29 | E-2 tooltip ve yöntem notu, X-1 başlık yorumları |
| KK-30 | E-1 bilgi notu |
| KK-31 | X-2 Referanslar, X-3 faktör kaynak tablosu |
| KK-32, KK-33 | E-3 sapma gösterimi |
| KK-34 | X-1 açıklama birleştirme, E-3 açıklama alanı |

## Maket

E-1 GHG kaynağı tanımı (3.3, Servis seçili):
```
┌ Form Verileri ─────────────────────────────────────────────────────────┐
│ [Tier ▾ Tier 1]                     [Veritabanı ▾ DEFRA]               │
│ [Ulaşım türü ▾ Otobüs]              [Araç türü ▾ Otobüs (Servis) —     │
│                                                  yolcu-km]             │
│ [Birim ▾ Yolcu x km]                                                   │
│ ┌ ⓘ Kapsam ve çift sayım ────────────────────────────────────────────┐ │
│ │ Şirketin sahip olduğu ya da işlettiği servis araçları bu kategoriye │ │
│ │ girmez; Kategori 1 (mobil yanma) altında raporlanır. …              │ │
│ └─────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘
```

E-2 Tüketim Verisi (Servis):
```
┌ Tüketim Verisi ──────────────────────────────────────── [📅 Dönem Seç] ┐
│ ┌ ⓘ Faaliyet miktarı vardiya × sefer (km) × kişi × gün = yolcu-km … ┐ │
│ └────────────────────────────────────────────────────────────────────┘ │
│ Dönem │ Vardiya Sayısı ⓘ │ Sefer (km) ⓘ │ Servise Binen… ⓘ │ Çalışma Günü ⓘ │ 🗑 │
│ Ocak  │            3,00  │       40,00  │           30,00  │         22,00  │ 🗑 │
└────────────────────────────────────────────────────────────────────────┘
```

E-3 Sonuç satırı (Servis, Ocak 2025):
```
Ay    │ Faaliyet Verisi                                              │ … │ WTT (ton) │ tCO2e
Ocak  │ (Vardiya Sayısı: 3) (Sefer (km): 40) (Servise Binen Kişi     │   │ 2,098     │ 8,0396
      │  Sayısı: 30) (Çalışma Günü: 22) (Faaliyet miktarı: 79.200    │   │           │
      │  yolcu x km)                                                 │   │           │
```

## Açık sorular
- **UX-1 (Proje Yöneticisi — kaynak ve sözleşme):** FE'nin iki bilgiye ihtiyacı var:
  - (a) seçili birimin kopya mı, Servis mi olduğu (bilgi notu ve yöntem notu için);
  - (b) alan yardım metinleri.

  Bugün `/emission/data/step4` yalnız `localization{id,name}` ve `arg0…arg3` etiketlerini dönüyor; step4 kodu
  (`identifier`) ve açıklama yok. Ekran ve Excel şablonu aynı metni göstermeli (KK-28/29). Bu yüzden metinlerin tek
  kaynakta, backend'de durması önerilir: ör. `emission_parameter.localizations[].description`, ki bugün yalnız
  etiketin kopyası. Step4 yanıtı da alan başına yardım metnini ve birim türünü dönebilir. Alternatif: FE'de locale
  anahtarı + step4 kodu. Bu durumda Excel yorumları backend'de ikinci kez yazılır. Seçim Proje Yöneticisinindir;
  metinler bu belgededir.
- **UX-2 (Proje Yöneticisi — veri):** Çok satırlı Excel döneminde kayıt tek satırdır (`arg0…arg3`).
  - Önizleme → kaydet akışında (`excel-calculate-dialog.tsx`) FE, önizlemenin döndürdüğü `arg0…arg3`'ü kaydetme
    isteğine geri gönderiyor. Bu yüzden saklanan alanların çarpımı Σ(satır çarpımı)'na eşit olmalı. Aksi halde
    kaydetme adımında sonuç yeniden yanlışlanır.
  - Seçilen saklama biçimi E-3, E-4 ve E-5'teki alan gösterimini belirler. Örneğin alanlar anlamlı değilse E-3'te
    `{{n}} satır` çipi gösterilir; onay ve admin ekranlarında da alanların düzenlenmesi buna göre sınırlanmalıdır.
- **UX-3 (İş Analisti):** KK-16 "sıfırdan büyük olmalı" hatası diyor, ama IK-17 ve "Uç durumlar" sıfırı kabul
  ediyor. Tasarım mevcut `ERR064` "negatif olamaz" metnini kullanıyor (sabit adı `EMISSION_ARGUMENT_GREATER_ZERO`).
  KK-16'nın bu metinle karşılandığı teyit edilmeli.
- **UX-4 (İş Analisti, öneri):** Ekranda yeni dönem satırlarının alanları "0" ile dolu açılıyor (`reducer.ts`). Bu
  yüzden "km"yi girmeyi unutan kullanıcı hata almaz, emisyon sessizce 0 olur. KK-15'in amacı için çok alanlı
  birimlerde alanların boş açılması önerilir. KK değişikliği gerektirdiği için tasarıma alınmadı.
- **UX-5 (İş Analisti, teyit):** 3.1/3.2 yöntem notunun son cümlesi ("bir dönemde birden çok sevkiyat varsa Excel ile
  … ayrı satırda girin") IK-29'da sayılmıyor. S-2(a) ve IK-18'den türetildi; ekranda Σt × Σkm hatasını önlemek
  için eklendi.
