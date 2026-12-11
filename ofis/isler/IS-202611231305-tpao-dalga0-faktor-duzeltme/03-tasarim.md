# 03 — Tasarım: IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: UI/UX · Dayanak: `../IS-202611231152-tpao-geri-bildirim/01-analiz.md` (onaylı; KK/IK numaraları oradan),
`../IS-202611231152-tpao-geri-bildirim/02-is-birimi.md` (D-1…D-6, D-15 terimleri)

Kapsam: Dalga 0'ın kullanıcıya dokunan kısımları. **Yeni ekran yok.** Değişiklikler mevcut veri güdümlü emisyon
formunda (`platform/carbon/src/components/emission-form`), faaliyet verisi girişinde
(`views/calculate/create/calculate-dialog/calculate-form`), mevcut yeniden hesaplama ekranında
(`views/admin/emission-recalculation`) ve ISO 14064 doğrulama Excel'inde (`util/Iso14064VerificationExcelUtils`).

Metinlerin çoğu **faktör verisinden** gelir (CSV `*_TURKISH` / `*_ENGLISH` sütunları: adım adları, birim, argüman
adları). Bu metinler aşağıda "veri" olarak işaretlidir ve backend'in veri migration'ıyla değişir; "locale" olanlar
`platform/carbon/src/app/locales/{tr,en}` altındadır.

## Ekran akışı

1. **Kaynak tanımı** (`/ghg-source/create`): kategori seçilir → Tier → Veritabanı → Adım 1…4 (Autocomplete/Select).
   Flare, ham petrol bbl ve petrol sektörü kaçak seçenekleri burada görünür; flare uyarıları burada çıkar.
2. **Faaliyet verisi girişi** (`/calculate` › kaynak satırı › hesap diyaloğu, adım 1): aynı emisyon formu salt
   okunur gösterilir (`EmissionFactorInformation`), altında dönem × argüman tablosu (`ConsumptionData`).
   "Hesapla" → argüman doğrulaması → sonuç adımı.
3. **Yeniden hesaplama** (`/admin/emission-recalculation`, ROLE_ADMIN): talep oluşturma diyaloğu → liste → detay.
4. **Doğrulama Excel'i** (mevcut ISO 14064 doğrulama dışa aktarımı, dosya `emisyon-sonuclari.xlsx`): yeniden
   hesaplanmış satırlarda iz sütunları.

Yetkisiz kullanıcı için tüm ekranlarda mevcut davranış korunur (rota `AccessLevelRoles` ile kapalı, menüde
görünmez); kilitli dönemde mevcut kilit davranışı korunur. Aşağıda yalnız değişen durumlar yazılmıştır.

## Ekranlar

### E-1 Emisyon formu — 1.4 petrol sektörü kaçak emisyonları (0-b) — uygulama: `platform/carbon`, yol: `/ghg-source/create`, `/calculate` (hesap diyaloğu)
- **Kullanılan mevcut bileşenler:** `baseForm.getEmissionStep1…4` (`components/emission-form/utils/form.tsx`),
  `EmissionStep1Input`…`EmissionStep4Input`; değişiklik yalnız etiket. Yeni bileşen yok.
- **Davranış:** `fugitive-emission.tsx` bugün sabit etiket verir ("Cihaz Tipi / Gaz Tipi / Cihaz Dolum Durumu").
  Seçili Adım 1 bir **petrol sektörü kaçak kaynağı** ise (bugün step1 kimliği `TPAO_FE_` ile başlayanlar; ayırt
  etme yolu PY kararı, bkz. Açık sorular) dört adımın etiketi aşağıdaki "petrol" setine geçer. Adım 1 henüz
  seçilmemişken etiket nötrdür. Soğutucu kaynaklarda bugünkü etiketler aynen kalır.
- **Alanlar:**
  | Alan | Tür | Zorunlu | Etiket (soğutucu, bugünkü) | Etiket (petrol sektörü) | KK |
  |---|---|---|---|---|---|
  | Adım 1 | Autocomplete | evet | Cihaz Tipi | Kaçak emisyon kaynağı | KK-31 |
  | Adım 2 | Autocomplete | evet | Gaz Tipi | Faaliyet | KK-31 |
  | Adım 3 | Autocomplete | evet | Cihaz Dolum Durumu | Ürün | KK-31 |
  | Adım 4 | Select | evet | Birim | Birim | KK-31, KK-74 |
- **Metinler (tr / en), locale (`common/emission-form.ts`):**
  | Anahtar (öneri) | tr | en |
  |---|---|---|
  | `sourceType` (Adım 1, seçim öncesi nötr) | Kaynak Türü | Source Type |
  | `fugitiveSource` | Kaçak Emisyon Kaynağı | Fugitive Emission Source |
  | `fugitiveActivity` | Faaliyet | Activity |
  | `fugitiveProduct` | Ürün | Product |
- **Veri metinleri (backend, `sizinti_tpao_2.csv`):** `*_ENGLISH` sütunları bugün Türkçe; en karşılıklar:
  | tr | en |
  |---|---|
  | İletim (Boru) Hattından Kaynaklanan Kaçak Emisyonlar | Fugitive Emissions from Transmission (Pipeline) |
  | Karada Üretim Faaliyetleri | Onshore Production Activities |
  | Depolama Tankı Kaçak Emisyonları | Storage Tank Fugitive Emissions |
  | İletilen Ürün / Üretilen Ürün / Depolanan Ürün | Transmitted Product / Produced Product / Stored Product |
  | Ham Petrol / Doğal Gaz | Crude Oil / Natural Gas |
  | Birim: bbl / m³ (bugün "m3") | bbl / m³ |
  | Argüman: Üretilen ham petrol miktarı (bbl) · Üretilen doğal gaz miktarı (m³) · Depolanan ham petrol miktarı (bbl) | Crude oil produced (bbl) · Natural gas produced (m³) · Crude oil stored (bbl) |

  İletim hattı argümanları (bugün "Ham Petrol Botu Hattı Satılan Miktar", yoğunluk, hat uzunluğu) S-30 yanıtına
  bağlıdır (0-h); bu tasarımda yalnız birimlerin parantez içinde yazılması kuralı geçerlidir.
- **ISO raporu tablosu:** `locales/{tr,en}/iso/inventory.ts` içindeki `deviceType`/`gasType` sütun başlıkları da
  petrol sektörü satırlarında aynı kurala uyar (KK-31 "form adımları" ile sınırlı; raporda değişiklik yapılacaksa
  aynı metinler kullanılır).
- **Durumlar:** boş (Adım 1 listesi boş): mevcut snackbar · yükleniyor: mevcut · hata: mevcut · yetkisiz: mevcut ·
  salt okunur: hesap diyaloğunda adımlar `disabled`, etiket kuralı aynı.

### E-2 Emisyon formu — 1.1 flare seçenekleri (0-d, 0-g) — uygulama: `platform/carbon`, yol: `/ghg-source/create`, `/calculate` (hesap diyaloğu)
- **Kullanılan mevcut bileşenler:** `stationary-combustion.tsx` form tanımı, `EmissionStep2Input` (MUI Autocomplete;
  varsayılan filtre "içerir", büyük/küçük harf duyarsız → "Flare" yazınca üç seçenek de gelir), `EmissionStep4Input`;
  uyarılar için MUI `Alert` (aynı uygulamada `calculation-results/index.tsx`'teki kullanım). Yeni bileşen yok.
- **Adım zinciri (veri, `sabit_yanma_tpao.csv` + yeni hacim bazlı satır):** Veritabanı IPCC 2006 › Adım 1
  "Enerji Sektörü" › **Adım 2 = flare seçeneği** › Adım 3 "Varsayılan" (gizli) › Adım 4 birim.
  | Adım 2 adı (tr) | Adım 2 adı (en) | Adım 4 birim | Argüman (arg0) tr / en | KK |
  |---|---|---|---|---|
  | Flare — Ham petrol üretimi bazlı (Tier 1) | Flare — Crude oil production basis (Tier 1) | bbl | Ham petrol üretim miktarı (bbl) / Crude oil production (bbl) | KK-26, KK-27, KK-28 |
  | Flare — Doğal gaz üretimi bazlı (Tier 1) | Flare — Natural gas production basis (Tier 1) | m³ | Doğal gaz üretim miktarı (m³) / Natural gas production (m³) | KK-26, KK-65 |
  | Flare — Yakılan gaz hacmi bazlı (IPCC varsayılan) | Flare — Flared gas volume basis (IPCC default) | m³ | Yakılan gaz hacmi (m³) / Flared gas volume (m³) | KK-26, KK-67 |

  Kurallar: üç ad da "Flare" ile başlar (en'de "Flaring" değil, "Flare"; aksi hâlde en arayüzde "Flare" araması
  eşleşmez — KK-26). Hiçbir adımda "Default", "bbl › bbl", "kg/Tj", "Tüketimi" görünmez (KK-27). Bugün CSV'de
  `ACTIVITY_ENGLISH` sütununa "Default" kaymış durumda (en arayüzde Adım 2 `isDefault` yüzünden **gizleniyor**);
  backend veri düzeltmesinde en adı yukarıdaki gibi doldurulmalı. Adım 3 her iki dilde "Varsayılan"/"Default"
  kalır ki gizli kalsın.
- **Faktör birimi ve referans metni (veri; Excel "Birim" ve "Referanslar" sütunlarında görünür):**
  | Seçenek | Faktör birimi | Referans biçimi (KK-66) |
  |---|---|---|
  | Ham petrol üretimi | kg/m³ ham petrol üretimi (bbl girişi 1 bbl = 0,158987 m³ ile çevrilir) | IPCC 2006, Cilt 2, Bölüm 4, Tablo 4.2.x, "Oil production – flaring"; seçilen değer: <üst/orta/alt> — <gerekçe> |
  | Doğal gaz üretimi | kg/m³ gaz üretimi | IPCC 2006, Cilt 2, Bölüm 4, Tablo 4.2.x, "Gas production – flaring"; seçilen değer: … — … |
  | Yakılan gaz hacmi | kg/m³ yakılan gaz | IPCC 2006, Cilt 2, Bölüm 4, Tablo 4.2.4 dipnot e (%98 yanma verimi) |

  Tablo numarası (4.2.4/4.2.5) ve gerekçe S-22 kararına bağlıdır; metin kalıbı sabittir, en karşılığı
  "IPCC 2006, Vol. 2, Ch. 4, Table 4.2.x, … ; selected value: … — …".
- **Uyarılar** (MUI `Alert`, Adım 4'ün altında, formun tam genişliğinde; engelleyici değil; kaynak tanımında ve hesap
  diyaloğunda aynı form bileşeni içinde görünür):
  | Uyarı | Ne zaman | Önem | tr | en | KK |
  |---|---|---|---|---|---|
  | `flareProductionBasisWarning` | Adım 2 = üretim bazlı (ham petrol ya da doğal gaz) | `info` | Bu yöntem flare emisyonunu üretim miktarından tahmin eder (IPCC Tier 1). Yakılan gaz hacmi biliniyorsa "Flare — Yakılan gaz hacmi bazlı" seçeneğini kullanın. | This method estimates flaring emissions from production volume (IPCC Tier 1). If the flared gas volume is known, use "Flare — Flared gas volume basis". | KK-68 |
  | `flareDoubleCountingWarning` | Adım 2 = herhangi bir flare seçeneği | `warning` | Flare'e gönderilen gaz, 1.1 doğal gaz tüketimi kaynaklarında ayrıca sayılmamalıdır; aksi hâlde aynı gaz iki kez raporlanır. | Gas sent to flare must not also be counted in 1.1 natural gas consumption sources; otherwise the same gas is reported twice. | KK-71 |

  Hacim bazlı seçenekte yalnız `flareDoubleCountingWarning` görünür (KK-68 "hacim bazlıda görünmez"). İki uyarı
  birlikteyse sıra: önce `warning`, sonra `info`; aralarında 8 px boşluk.
- **Hesap ayrıntısı, CH₄ GWP (KK-75):** ekranda yeni alan yok; GWP doğrulama Excel'inin "GWP › CH₄" sütununda
  (S sütunu) 29,8 olarak görünür (bkz. X-1).
- **Durumlar:** boş: "Flare" araması sonuç vermezse MUI Autocomplete'in mevcut "No options" metni (mevcut) ·
  yükleniyor/hata/yetkisiz: mevcut · salt okunur (hesap diyaloğu): adımlar `disabled`, uyarılar yine görünür.

### E-3 Emisyon formu — 5.1 ham petrol bbl ve kapatılan yanma faktörleri (0-c) — uygulama: `platform/carbon`, yol: `/ghg-source/create`, `/calculate`
- **Kullanılan mevcut bileşenler:** 5.1 alt kategori formları, `EmissionStep4Input` (birim Select). Yeni bileşen yok.
- **"5.1 – Ürün Kullanım Aşaması › Yakıt › IPCC 2006"** (veri, `useOfProductEmission/ipcc_2006.csv`): Adım 1
  sektör › Adım 2 "Ham Petrol / Crude Oil" › Adım 3 "Varsayılan" (gizli) › **Adım 4 birim: "bbl"** seçeneği eklenir.
  | Alan | Tür | Zorunlu | Doğrulama | Metin tr / en | KK |
  |---|---|---|---|---|---|
  | Birim (Adım 4) | Select | evet | — | seçenek "bbl" / "bbl" ("bll" görünmez) | KK-52 |
  | Ham petrol miktarı | sayı (arg0) | evet | ≥ 0 | Ham petrol miktarı (bbl) / Crude oil quantity (bbl) | KK-50, KK-51 |

  **"Adet" sütunu kaldırılır** (ham petrol kayıtlarında arg0 = miktar, arg1 yok): faaliyet tablosunda tek sayı
  sütunu görünür (KK-51). kg birimli mevcut ham petrol seçeneği de aynı kurala uyar: tek sütun "Ham petrol miktarı
  (kg) / Crude oil quantity (kg)".
- **4.1 "Yakıt › Ham Petrol (bbl)"** listelenmez; 470 kgCO₂e/bbl hiçbir kategoride seçilemez (KK-52, KK-76).
  Ekranda metin değişikliği yok; yalnız seçenek yok olur.
- **"5.1 – Satılan Ürünlerin İşlenmesi › Yakıt › IPCC 2006"** (KK-79, KK-144):
  - Yeni kaynak tanımında yanma faktörü listelenmez. Bu durumda Adım 1 listesi boş kalırsa bugünkü kalıcı kırmızı
    snackbar ("Bu seçim için veri bulunamadı.", sabit Türkçe) **gösterilmez**; onun yerine Veritabanı alanının altında
    `info` Alert: tr "Bu alt kategoride IPCC 2006 yanma faktörleri yeni kaynak tanımında kullanılamaz. Yakıtın son
    kullanımdaki yanması için "5.1 – Ürün Kullanım Aşaması"nı seçin." / en "IPCC 2006 combustion factors cannot be
    used for new sources in this sub-category. For combustion at end use, select "5.1 – Use of Sold Products"."
    (Tercih edilen: veritabanının bu alt kategoride hiç listelenmemesi; o durumda Alert gerekmez. Bkz. Açık sorular.)
  - **Mevcut kaynak** (bu faktörlerle önceden tanımlanmış): kaynak detayında ve hesap diyaloğunda seçili adımlar bugünkü
    gibi adlarıyla görünür ve yeni dönem verisi girilebilir. Dikkat: adım listeleri filtrelenirse
    `EmissionStep1Input` `value`'yu listeden bulamaz ve alan **boş görünür**; mevcut kaynağın kendi seçimi listede
    kalmalıdır (backend/frontend uygulama notu).
- **Durumlar:** boş (yukarıdaki Alert) · yükleniyor/hata/yetkisiz: mevcut · salt okunur: mevcut.

### E-4 Faaliyet verisi girişi — argüman zorunluluğu hata durumu (0-f) — uygulama: `platform/carbon`, yol: `/calculate` › hesap diyaloğu, adım 1
- **Kullanılan mevcut bileşenler:** `ConsumptionData` (MUI DataGrid, `editable` hücreler), `enqueueSnackbar`
  (notistack). Yeni bileşen yok.
- **Davranış:** birimin tanımladığı her argüman (arg0 ve varsa arg1…arg3) her seçili dönem satırında zorunludur.
  "Hesapla"ya basıldığında boş argüman varsa istek gönderilmez ve:
  1. boş hücreler kırmızı çerçeveyle işaretlenir (`error.main`, hücre `cellClassName`), hücre üzerinde tooltip
     hata metni;
  2. tek bir `error` snackbar çıkar (ilk eksik satır ve argüman);
  3. kullanıcı hücreyi doldurunca o hücrenin işareti kalkar.
  Bugün `schema.shape(...)` sonucu atılıyor ve `validate` hatası yakalanmıyor (sessiz kalıyor); tasarım beklentisi
  yukarıdaki görünür hata durumudur.
- **Alanlar:**
  | Alan | Tür | Zorunlu | Doğrulama | KK |
  |---|---|---|---|---|
  | arg0…arg3 (başlık = birimdeki argüman adı, birim parantez içinde) | sayı | birimde tanımlıysa evet | boş olamaz, ≥ 0; biçim `0,0.00[0000]` (mevcut) | KK-51 |
- **Metinler (tr / en), locale `common/emission-form.ts`** (mevcut "Arg0 zorunludur" anahtarlarının yerine):
  | Anahtar | tr | en |
  |---|---|---|
  | `argRequired` | {period} dönemi için "{arg}" değeri girilmedi. | No value entered for "{arg}" in {period}. |
  | `argRequiredCell` | Bu alan zorunludur | This field is required |
  | `argNegative` | "{arg}" negatif olamaz. | "{arg}" cannot be negative. |

  `{period}` biçimi `formatPeriod` (`@sustable/utilities`): yıllık "2025", aylık "2025-03".
- **Durumlar:** boş (dönem seçilmemiş): mevcut `selectPeriodFirst` uyarısı · yükleniyor: buton `loading` · hata:
  yukarıdaki · yetkisiz/salt okunur (kilitli dönem): mevcut davranış.

### E-5 Yeniden hesaplama — talep, liste, detay (0-i) — uygulama: `platform/carbon`, yol: `/admin/emission-recalculation`, `/admin/emission-recalculation/[id]` (ROLE_ADMIN)
`sustable-admin`'de yeni ekran **açılmaz**; mevcut carbon ekranı kullanılır.
- **Kullanılan mevcut bileşenler:** `DialogBlock`, `RHFYearInput` (`@core/components`), `RHFMultiSelect`,
  `RHFDateTimePicker`, `RHFSelect`, `RHFMultilineTextField` (`@sustable/mindash`), `CardBlock`, `Label` (durum),
  mevcut `recalculation-table.tsx` ve `detail/item-table.tsx`.
- **Talep diyaloğu — yeni alanlar** (`create-recalculation-dialog.tsx`, "Başlangıç tarihi" alanından sonra):
  | Alan | Tür | Zorunlu | Doğrulama | Metin tr / en | KK |
  |---|---|---|---|---|---|
  | Neden türü | `RHFSelect` | evet | listeden | Neden / Reason | KK-116 |
  | Neden açıklaması | `RHFMultilineTextField` (2–4 satır) | evet | 5–500 karakter | Açıklama / Description; ipucu: "Ör. Flare doğal gaz CO₂/CH₄ faktörleri düzeltildi (D-1)" / "E.g. Flare natural gas CO₂/CH₄ factors corrected (D-1)" | KK-116 |

  Neden türü seçenekleri: `FACTOR_CORRECTION` "Faktör düzeltmesi / Factor correction", `GWP_UPDATE`
  "GWP güncellemesi / GWP update", `OTHER` "Diğer / Other". Doğrulama metinleri: "Neden seçilmelidir / Reason is
  required", "Açıklama en az 5 karakter olmalıdır / Description must be at least 5 characters".
- **Liste** (`recalculation-table.tsx`): "Kategoriler"den sonra **Neden** sütunu (tür etiketi; açıklama tooltip'te).
  Yıl kilitliyse satırın durumu yeni değer **"Kilitli — atlandı" / "Locked — skipped"** (`Label` rengi `default`,
  gri); bu satırda "İptal"/"Sil" dışında işlem yok; kilit açma ya da bildirim düğmesi **yok** (KK-119, KK-145).
- **Detay — Özet kartı** (`detail/index.tsx`): mevcut alanlara ek:
  | Alan | Biçim | tr / en | KK |
  |---|---|---|---|
  | Neden | tür + açıklama | Neden / Reason | KK-116 |
  | Önceki toplam | `fNumber`, 3 ondalık, binlik ayırıcı, birim "tCO₂e" | Önceki toplam / Previous total | KK-118 |
  | Yeni toplam | aynı | Yeni toplam / New total | KK-118 |
  | Fark | işaretli (+/−), 3 ondalık, "tCO₂e" | Fark / Difference | KK-118 |
  | Yüzde fark | `fPercent`, 2 ondalık, işaretli; önceki toplam 0 ise "—" | Yüzde fark / Change (%) | KK-118 |

  Toplamlar yalnız iş bittiğinde (COMPLETED / COMPLETED_WITH_ERRORS) gösterilir; öncesinde "—". Kilitli — atlandı
  durumunda dört toplam alanı yerine `info` Alert: tr "Bu yıl CARBON kilidi nedeniyle yeniden hesaplanmadı; kayıtlar
  değişmedi." / en "This year was not recalculated because of the CARBON lock; records are unchanged." (KK-119).
- **Detay — satır tablosu** (`item-table.tsx`): mevcut "Eski (tCO2e) / Yeni (tCO2e) / Değişim" sütunlarına ek
  **"Önceki faktör / Previous factor"** ve **"Yeni faktör / New factor"** (faktör adı; değişmediyse "—") (KK-116).
  Birim yazımı mevcut başlıklarda "tCO2e" → "tCO₂e" olarak düzeltilir.
- **Bilgi metni** (`list.description`, değişiklik): sonuna tr "Kilitli (CARBON) yıllar atlanır ve değişmez." / en
  "Locked (CARBON) years are skipped and remain unchanged." eklenir.
- **Durumlar:** boş: mevcut liste boş durumu · yükleniyor: mevcut · hata: mevcut `detail.error` · yetkisiz: menüde
  yok, rota ROLE_ADMIN · salt okunur: kilitli yıl satırı yukarıdaki gibi.
- **UI'sı olmayan KK'ler:** KK-120, KK-148, KK-149 (flare kullanım teyidi: ortam bazında sorgu/rapor, Direktöre
  iletilir), KK-58 (yetki; ekranda mevcut 403 davranışı), KK-29, KK-147 (veri/dağıtım), KK-77 (taşıma sonrası iz:
  E-5 ve X-1'de görünür).

## Excel / PDF / Word çıktısı

### X-1 ISO 14064 doğrulama Excel'i — yeniden hesaplama izi (KK-117, KK-72, KK-75)
- **Üreten taraf:** backend, `util/Iso14064VerificationExcelUtils` (`createExcelHeaders` / `createSheetEmissionCalculation`),
  mesajlar `resources/messages/text-message{,_tr}.properties`. Dosya adı değişmez: `emisyon-sonuclari.xlsx` /
  `emisson-data-results.xlsx`.
- **Sayfa düzeni:** yalnız "Emisyon Hesaplamaları" sayfası (ve aynı metodu kullanan baz yıl hesap sayfası). "Kontrol"
  sayfası ve sonuç sayfaları değişmez (Kontrol sayfası Y–AF'yi kendi fark sütunları için kullanır; bu ek ona
  taşınmaz).
- **Sütunlar:** bugünkü A–X aynen kalır (X = "Toplam tCO₂e" = **yeni değer**). X'ten sonra iki satırlık başlıkla
  yeni grup; 0. satırda Y–AD birleştirilmiş grup başlığı, 1. satırda alt başlıklar (mevcut "Emisyon Faktörleri"/"GWP"
  gruplarıyla aynı `HEADER_STYLE4`):
  | Sütun | Alt başlık tr | Alt başlık en | Değer | Biçim |
  |---|---|---|---|---|
  | (grup Y–AD) | Yeniden Hesaplama İzi | Recalculation Trail | — | — |
  | Y | Önceki toplam (tCO₂e) | Previous total (tCO₂e) | son yeniden hesaplamadan önceki toplam | `EXCEL_NUMBER_FORMAT_DECIMAL` (mevcut) |
  | Z | Yeni toplam (tCO₂e) | New total (tCO₂e) | formül `=X{n}` | aynı |
  | AA | Fark (tCO₂e) | Difference (tCO₂e) | formül `=Z{n}-Y{n}` | aynı; ≠ 0 ise mevcut kırmızı/yeşil koşullu biçim |
  | AB | Önceki emisyon faktörü | Previous emission factor | faktör adı + değerler + birim, ör. "Flare — Doğal gaz üretimi bazlı: CO₂ 0,000001; CH₄ 0,0016; N₂O 0,000000029 kg/m³" | metin, kaydır |
  | AC | Yeniden hesaplama tarihi | Recalculation date | uygulanma zamanı | `dd.MM.yyyy HH:mm` |
  | AD | Neden | Reason | "{tür} — {açıklama}", ör. "Faktör düzeltmesi — Flare doğal gaz CO₂/CH₄ düzeltmesi (D-1)" | metin, kaydır |
- **Boş değer:** yeniden hesaplanmamış ya da değeri değişmemiş satırlarda Y–AD **boş** hücre (0 ya da "-" yazılmaz);
  Z ve AA formülü de yazılmaz.
- **Birden çok yeniden hesaplama:** satırda en son yapılan gösterilir (Y = o işten önceki değer). Bkz. Açık sorular.
- **Toplam satırı:** sayfada bugün toplam satırı yok; eklenmez (şirket-yıl toplam farkı E-5 detayında, KK-118).
- **Hacim bazlı flare (KK-72):** G "Faaliyet Verisi" = yakılan gaz hacmi, H "Birim" = "m³"; her hacim bazlı flare
  satırında G dolu. Kaynak bazlı "Excel indir" (`activity-data-source-table.tsx`) arg sütununun başlığı aynı argüman
  adını taşır ("Yakılan gaz hacmi (m³)").
- **GWP (KK-75):** flare ve petrol sektörü kaçak satırlarında S "GWP › CH₄" = 29,8 (mevcut sütun, yeni iş yok;
  kontrol amaçlı).
- **Faktör birim sütunları (KK-27, KK-74):** J/L/N/P birim hücrelerinde "kg/Tj" yerine E-2'deki faktör birimleri.

## Maket

İstenmedi. Uyarı yerleşimi (E-2, kaynak tanımı):

```
 Tier            [ Tier 1                ▾ ]   Veritabanı [ IPCC 2006          ▾ ]
 Kaynak          [ Enerji Sektörü        ▾ ]   Kaynak     [ Flare — Ham petrol üretimi bazlı (Tier 1) ▾ ]
 Birim           [ bbl                   ▾ ]
 ┌ ⚠ Flare'e gönderilen gaz, 1.1 doğal gaz tüketimi kaynaklarında ayrıca sayılmamalıdır; ...         ┐
 └──────────────────────────────────────────────────────────────────────────────────────────────────┘
 ┌ ⓘ Bu yöntem flare emisyonunu üretim miktarından tahmin eder (IPCC Tier 1). Yakılan gaz hacmi ...   ┐
 └──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

## Açık sorular
- [ ] **Flare ve petrol sektörü kaçak seçeneklerinin ön yüzde ayırt edilmesi** (E-1 etiketleri, E-2 uyarıları): step
  kimliği önekine (`TPAO_FE_`, `…_FLARE_…`) mi bakılacak, yoksa API adım listesinde bir işaret/yöntem alanı mı
  dönecek? — kime: Proje Yöneticisi (API sözleşmesi).
- [ ] **5.1 Satılan Ürünlerin İşlenmesi'nde IPCC 2006 veritabanı:** yanma faktörleri kapanınca veritabanı bu alt
  kategoride yeni tanımda hiç listelenmesin mi (tercih), yoksa E-3'teki Alert mi gösterilsin? — kime: Proje Yöneticisi.
- [ ] **Faktör düzeltmesi işlerinin başlatılması:** 0-c/0-h yeniden hesaplamaları şirket-yıl başına mevcut talep
  kaydıyla mı açılacak (bu tasarım öyle varsayar; liste şirket yöneticisine de görünür), yoksa platform düzeyinde
  tek iş + şirket-yıl özeti mi gerekir? İkincisi yeni bir ekran ya da rapor ister; KK-118 için yeterli mi? — kime:
  Proje Yöneticisi / İş Analisti.
- [ ] **Kilitli yıl için talep:** bugün kilitli yıl için talep açılamıyor (`EmissionRecalculationRequestService`);
  KK-119'un "kilitli — atlandı olarak listelenir" ifadesi talebin açılıp atlanmış olarak kaydedilmesini mi, yoksa
  iş çalışırken kilitlenen yılın atlanmasını mı kasteder? — kime: İş Analisti.
- [ ] **Excel'de birden çok yeniden hesaplama:** yalnız sonuncusu mu (bu tasarım), yoksa ilk özgün değer de mi
  gösterilsin? — kime: İş Birimi.
- [ ] **Argüman değeri 0:** 0-f yalnız boş argümanı engeller; "Adet" gibi çarpan argümanlarda 0 girilmesi de CO₂e'yi
  sıfırlar. 0 için uyarı istenir mi? (KK yok, tasarıma eklenmedi.) — kime: İş Analisti.
