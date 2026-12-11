# 02 — İş Birimi İncelemesi: IS-202611231152 tpao-geri-bildirim

Yazan: İş Birimi · İncelenen: `01-analiz.md` (taslak), `ek-tpao-notlar.txt`
Ek inceleme: TPAO faktör CSV'leri (`sabit_yanma_tpao.csv`, `fugitiveEmission/sizinti_tpao_2.csv`,
`purchase_goods_tpao.csv`) satır düzeyinde okundu; IPCC 2006 Cilt 2 Bölüm 4 Tablo 4.2.4 ve 4.2.5 birincil
PDF'ten kontrol edildi (2026-11-23).

> Genel görüş: Analiz, TPAO'nun ana şikâyetini (kalem bazlı kayıt, Y-1) doğru teşhis ediyor ve Y-1 kuralları
> (IK-1…IK-17) doğrulanabilirlik açısından yerinde. Ancak **petrol-gaz faktörlerinde hesap hatası** var
> (doğal gaz flare satırında CO₂ ile CH₄ yer değiştirmiş; ham petrol flare'de birim dönüşümü yanlış; faktör
> kaynağı "ref1"). Bu hatalar TPAO'nun akredite doğrulayıcısının ilk bakacağı yerdir; Dalga 0'a alınmalıdır.

## İlgili standartlar

| Standart | Madde / bölüm | Neden ilgili |
|---|---|---|
| GHG Protokolü Kurumsal Standart (2004) | Bölüm 4 (operasyonel sınır), Bölüm 5 (baz yıl, yeniden hesaplama), Bölüm 6 (yöntem, faktör) | Kapsam 1 kaynak türleri, baz yıl ve geçmiş yıl karşılaştırması (T-14) |
| GHG Protokolü Kapsam 3 Standardı (2011) ve Teknik Rehberi (2013) | Kat. 1, 2 (harcama bazlı), 4, 5, 6, 7, 9, 10, 11 | T-6…T-13 |
| ISO 14064-1:2018 | md. 5.2 (raporlama sınırları), 6.2 (nicelleştirme), 6.4 (baz yıl), 8 (kalite yönetimi, belirsizlik), 9.3 (rapor içeriği); Kategori 1, 3, 4, 5 | TPAO envanteri ISO 14064-1'e göre doğrulatıyor |
| IPCC 2006 Kılavuzları | Cilt 2 Bölüm 1 §1.4.1.2 (ısıl değer, NCV/GCV); Bölüm 2 Tablo 2.2 (sabit yanma); **Bölüm 4 Tablo 4.2.4 / 4.2.5 ve dipnot e** (kaçak, venting, flaring); Cilt 1 Bölüm 3 (belirsizlik); Cilt 5 Bölüm 5 (yakma) | T-1, T-3, T-5, T-12, Y-1 belirsizlik |
| IPCC AR6 WG1 Tablo 7.15 | CH₄ fosil 29,8 / fosil olmayan 27,0; N₂O 273 | Petrol-gaz metanı fosildir |
| IPIECA/API/IOGP Petroleum Industry Guidelines for Reporting GHG Emissions (2. baskı, 2011) ve API Compendium (2021) | Flare, venting, kaçak yöntemleri; operasyonel ve özkaynak payı raporlaması | Upstream sektör pratiği (bölüm numaraları doğrulanmalı) |
| IPIECA Scope 3 rehberi (2016) | Petrol sektöründe Kat. 10 ve 11 | T-13 (S-11) |
| DEFRA/DESNZ Dönüşüm Faktörleri ve Metodoloji Belgesi | Freight (t-km), havayolu (mesafe sınıfı, %8 rota payı, RF), otel | T-6…T-10 |
| US EPA Supply Chain GHG Emission Factors (USEEIO, NAICS-6) | kgCO₂e/USD, satın alıcı fiyatı | T-11 |
| GRI 11 Petrol ve Gaz (V1.1) — İklim değişikliği konusu | Flare ve venting hacimleri, Kapsam 1 kaynak kırılımı | Ö-3 (açıklama numarası doğrulanmalı) |

## Uyum değerlendirmesi

| Analiz öğesi | Değerlendirme | Gerekçe |
|---|---|---|
| IK-1…IK-4, IK-7…IK-10, IK-12…IK-16 | uygun | Kalem (kuyu, ekipman, sefer) düzeyinde kayıt, ISO 14064-1 md. 8 kayıt/izlenebilirlik beklentisini ve doğrulayıcının örneklem testini karşılar. IK-10 (Excel'in onay/sapma/kanıt kontrolünü atlamaması) özellikle önemli. |
| IK-5, IK-6 | düzeltilmeli | Doğrusal formülde doğru; ancak belirsizlik toplaması ve `STOK_` formülü kalem düzeyinde farklı davranır (D-8). |
| IK-11 | uygun (Ö-1 ile) | Yerine geçme kabul edilebilir; değiştirilen kalemlerin izi korunmalı. |
| IK-17 | uygun | Pilot kapsam makul. |
| IK-18…IK-21 (T-1) | düzeltilmeli | Oran, birim ve referans koşulu eksik; faktörün NCV/GCV temeli ile tutarlılık kuralı yok (D-7). |
| IK-22, IK-23 (T-3) | düzeltilmeli | Yalnız etiket değil, argümanın anlamı yanlış: Tier 1 faktörleri **üretim hacmi** başınadır, "flare tüketimi" değil (D-2). |
| IK-24 (T-3) | eksik | Mevcut faktörler hatalı (D-1, D-2); hacim bazlı yöntem tanımlı değil (D-3). |
| IK-25, IK-26 (T-5) | düzeltilmeli | Faktör kaynağı "ref1", birim etiketi yanlış, CO₂ bileşeni yok (D-5); CH₄ GWP'si (D-4). |
| IK-27…IK-29 (T-6/T-7) | uygun | Sefer bazında ton ve km ayrı girişi DEFRA t-km yöntemine uygun. |
| IK-30, IK-31 (T-7) | düzeltilmeli | Yoğunluk değeri ve kaynağı kayıtta saklanmalı; ham petrolde bbl ve API gravitesi desteklenmeli (D-11). |
| IK-32, IK-33 (T-8) | düzeltilmeli | Kişi bazlı (yolcu-km / araç-km) ve servis bazlı (araç-km) hesap ayrılmalı; vardiya çarpanı yanlış kurulursa çift sayım olur (D-9). |
| IK-34…IK-39 (T-9) | düzeltilmeli | Bacak bazlı hesap doğru; mesafe tanımı, %8 rota payı, kabin sınıfı ve RF kararı eksik (D-10). |
| IK-40…IK-43 (T-10) | uygun (Ö-8 ile) | Kopyalama teknik olarak sorun değil; düzenlenmemiş kopya fazla sayım riski taşır. |
| IK-44, IK-45 (T-11) | düzeltilmeli | Harcama bazlı faktörde para birimi, yıl ve fiyat temeli kayda girmeli; NAICS kodu raporlama kategorisi değildir (D-12). |
| IK-46, IK-47 (T-12) | düzeltilmeli | Yerinde arıtım Kapsam 1'dir; DEFRA endüstriyel atık faktörü bu atıklara uygun değil (D-13). |
| IK-48…IK-51 (T-13) | düzeltilmeli | 470 kgCO₂e/bbl faktörü yanlış kategoride ve yanlış türde (D-6). |
| IK-52…IK-56 (T-14) | düzeltilmeli | Geçmiş toplamın karşılaştırılabilirlik meta verisi yok; IK-56 baz yıl açıklamasını engelliyor (D-14). |
| IK-57…IK-62 | uygun | Yetki ve kilit kuralları standart açısından sorunsuz. |
| Veri etkisi › Hesaplama etkisi | düzeltilmeli | "Belirsizlik toplaması kalem düzeyine inmelidir" ifadesi yanlış (D-8); faktör düzeltmesi sonrası yeniden hesaplamanın izi tanımlı değil (D-15). |
| KK-1…KK-21 | uygun | KK-2 yalnız doğrusal formül için geçerli; `STOK_` için ayrı KK gerekir (D-8). |
| KK-22…KK-25 | düzeltilmeli | KK-22'de beklenen sayı yok (D-7). |
| KK-26, KK-27 | düzeltilmeli | Etiket "üretim miktarı" ve "yakılan gaz hacmi" ayrımını göstermeli (D-2, D-3). |
| KK-28 | düzeltilmeli | Beklenen değer sayıyla yazılmalı (D-2). |
| KK-29, KK-31 | uygun | |
| KK-30 | düzeltilmeli | "CO₂e = CH₄ × GWP" eksik: CO₂ bileşeni ve GWP değeri (D-4, D-5). |
| KK-32…KK-34 | uygun | |
| KK-35, KK-36 | düzeltilmeli | Yoğunluk kaynağı ve kayıtta saklanması (D-11). |
| KK-37, KK-38 | düzeltilmeli | Formül belirsiz (D-9). KK-38: rotasyonlu çalışmada gün sınırı uygun. |
| KK-39…KK-42 | düzeltilmeli | Kabin sınıfı, RF ve mesafe tanımı (D-10). |
| KK-43…KK-46 | uygun | |
| KK-47, KK-48 | düzeltilmeli | Para birimi/yıl doğrulaması KK'si eksik (D-12). |
| KK-49 | düzeltilmeli | Yerinde arıtım ve faktör kaynağı (D-13). |
| KK-50…KK-52 | düzeltilmeli | Kategori ve faktör kararı (D-6). |
| KK-53…KK-56 | düzeltilmeli | Meta veri ve baz yıl (D-14). |
| KK-57…KK-64 | uygun | |

## Zorunlu düzeltmeler

### Petrol-gaz faktörleri (Dalga 0'a alınmalı)

- **D-1 (kritik): Doğal gaz flare faktöründe CO₂ ile CH₄ yer değiştirmiş.**
  `sabit_yanma_tpao.csv` satır 3 ("Flare Tüketimi Doğal Gaz"): CO₂ = 0,000001, CH₄ = 0,0016. IPCC 2006 Tablo 4.2.5,
  "Gas Production / Flaring": **CH₄ 7,6E-07…1,0E-06; CO₂ 1,2E-03…1,6E-03**; N₂O 2,1E-08…2,9E-08 (Gg / 10⁶ m³ gaz
  üretimi). Sonuç: CH₄ GWP ile çarpıldığı için emisyon yaklaşık 30 kat fazla çıkıyor. Değerler doğru sütunlara
  yazılmalı; mevcut doğal gaz flare kayıtları yeniden hesaplanmalı ve fark kayda geçmeli (D-15).
  → etkilediği: IK-24, KK-28; Veri etkisi (T-3). Dayanak: IPCC 2006 C2 B4 Tablo 4.2.5; ISO 14064-1 md. 6.2 (doğruluk).

- **D-2 (kritik): Flare Tier 1 faktörleri üretim hacmi başınadır; argüman adı ve birim dönüşümü yanlış.**
  1. Tablo 4.2.4/4.2.5'teki flaring satırları "toplam **ham petrol üretimi** (10³ m³)" ve "toplam **gaz üretimi**
     (10⁶ m³)" başına verilir; yakılan gaz hacmi başına değil. Bugünkü ad "Flare Tüketimi Ham Petrol / Doğal Gaz"
     kullanıcıyı yakılan hacmi girmeye yönlendirir. Örnek: 1.000.000 m³ yakılan gaz, üretim bazlı faktörle
     ~1,6 tCO₂e verir; hacim bazlı IPCC faktörüyle (D-3) ~2.364 tCO₂e. Fark ~1.400 kattır.
     Argüman adı "Ham petrol üretim miktarı (bbl)" ve "Doğal gaz üretim miktarı (m³)" olmalı; kaynak adı
     "Flare — Tier 1, üretim bazlı" gibi yöntemi söylemeli.
  2. Ham petrol satırında faktör Gg/10³ m³ (= t/m³) birimindedir. 0,056 Gg/10³ m³ = **56 kg CO₂/m³ = 8,903 kg CO₂/bbl**.
     CSV'de birim "kg/Tj" yazıyor, dönüşüm değeri 0,158987 (bbl→m³); hesap motoru değeri kg/m³ olarak
     okuyorsa sonuç **1.000 kat düşük** çıkar. Motorun bu satırı nasıl okuduğu Backend tarafından doğrulanmalı;
     analizdeki "çarpan 1 / 0,001" bilgisiyle CSV'deki dönüşüm sütunu uyuşmuyor.
  3. Birim etiketi "kg/Tj" her iki satırda yanlış; "Gg/10³ m³ ham petrol üretimi" ve "Gg/10⁶ m³ gaz üretimi"
     (ya da dönüştürülmüş kg/bbl, kg/m³) yazılmalı.
  4. Tablo seçimi: CSV Tablo 4.2.5'in (gelişmekte olan ülkeler ve geçiş ekonomileri) **üst sınırını** kullanıyor.
     Türkiye için 4.2.4 (gelişmiş ülkeler; ham petrol flare CO₂ 4,1E-02, CH₄ 2,5E-05, N₂O 6,4E-07) mi, 4.2.5 mi
     kullanılacağı ve aralıktan hangi değerin seçildiği gerekçeyle referansa yazılmalı — **doğrulanmalı**
     (TPAO'nun doğrulanmış önceki envanterinde ve Türkiye Ulusal Envanter Raporu'nda hangisi kullanılıyor).
  5. KK-28'in beklenen değeri sayıyla yazılmalı. Tablo 4.2.5 üst değerleri ve CH₄ 29,8 / N₂O 273 ile 1.000 bbl
     ham petrol üretimi: CO₂ 8,903 t; CH₄ 0,00541 t; N₂O 0,000140 t; **toplam 9,103 tCO₂e**
     (CH₄ 27,0 ile 9,087 tCO₂e). Doğal gaz için 1.000.000 m³ gaz üretimi: CO₂ 1,6 t; CH₄ 0,001 t; N₂O 0,000029 t;
     **toplam 1,638 tCO₂e**. Doğal gaz için de ayrı bir KK eklenmeli.
  → etkilediği: IK-22, IK-23, IK-24, KK-26, KK-27, KK-28. Dayanak: IPCC 2006 C2 B4 Tablo 4.2.4/4.2.5 "Units of measure" sütunu.

- **D-3: Flare için hacim bazlı yöntem tanımlanmalı; Tier 1 üretim bazlı yöntem yalnız yedek olmalı (S-7'nin yanıtı).**
  IPCC Tablo 4.2.4 dipnot e, yakılan hacim biliniyorsa üretim bazlı faktör yerine o hacmin kullanılmasını ister.
  TPAO gibi akredite doğrulama alan bir upstream şirkette yakılan gaz hacmi ölçülür; doğrulayıcı üretim bazlı Tier 1'i
  kabul etmeyebilir. Analizde şu üç yöntem tanımlanmalı:
  1. **Yakılan gaz hacmi × varsayılan faktör** (IPCC dipnot e; %98 yanma verimi, tipik gaz bileşimi):
     10⁶ m³ yakılan gaz başına CO₂ 2,0 Gg, CH₄ 0,012 Gg, N₂O 0,000023 Gg (m³ başına 2,0 kg CO₂, 0,012 kg CH₄,
     0,000023 kg N₂O). Bu değerler PDF'ten okundu.
  2. **Yakılan gaz hacmi × bileşim** (Tier 3, API Compendium / IPIECA): CO₂ = hacim × Σ(bileşen mol oranı ×
     karbon sayısı) × yanma verimi × 44/molar hacim + gazdaki CO₂; CH₄ = hacim × CH₄ oranı × (1 − verim).
     Kullanıcı bileşim (CH₄, C₂H₆, C₃H₈…, CO₂ % mol) ve verim (varsayılan 0,98) girer. Formül ayrıntısı ve
     Compendium bölüm numarası **doğrulanmalı**.
  3. **Tier 1 üretim bazlı** (bugünkü; D-2 düzeltmeleriyle), yalnız hacim verisi yoksa.
  Ek kurallar: (a) "Ham petrol flare" gerçekte kuyu testinde yakılan **sıvı** ham petrolü kastediyorsa, doğru faktör
  ham petrolün yanma faktörüdür (IPCC Tablo 2.2: 73.300 kg CO₂/TJ × NKD); TPAO'ya sorulmalı (S-13'e eklenmeli).
  (b) Flare'e giden gaz, 1.1 doğal gaz tüketiminde de sayılmamalı (çift sayım). (c) IPCC flaring'i 1.B.2
  (kaçak) altında sınıflar, IPIECA/API yanma kaynağı sayar; ikisi de ISO Kategori 1'dir. TPAO'nun 1.1 tercihi
  kabul edilebilir, yeter ki yöntem raporda açıklansın.
  → etkilediği: IK-22, IK-24, KK-26, KK-28; S-7. Dayanak: IPCC 2006 C2 B4 Tablo 4.2.4 dipnot e; ISO 14064-1 md. 6.2
  (belirsizliği azaltan yöntem tercih edilir).

- **D-4: Petrol-gaz kaynaklı metanda AR6 fosil CH₄ GWP'si (29,8) kullanılmalı ya da sapma açıklanmalı.**
  Platform tek bir CH₄ GWP'si uyguluyor: 27,0 (AR6 fosil olmayan değer). Flare, kaçak ve venting metanı fosildir;
  AR6'da 29,8'dir. 27,0 ile emisyon %9,4 düşük kalır; TSRS 2 ve GHG Protokolü en güncel IPCC değerini ister,
  doğrulayıcı itiraz eder. TPAO faktör kimliklerinde `GWP_2980` geçmesi, verinin hazırlanırken 29,8 değerinin
  amaçlandığını gösteriyor. Bu platform geneline yayılan bir karardır; bu işte en az şunlar yapılmalı: KK-30
  ve KK-28 hangi değeri beklediğini yazmalı; konu ayrı bir alt iş olarak Direktör'e taşınmalı (fosil/fosil olmayan
  ayrımı, tüm müşterilerin yeniden hesaplanması, D-15'teki iz).
  → etkilediği: KK-28, KK-30, IK-24, IK-25. Dayanak: IPCC AR6 WG1 Tablo 7.15; `ofis/bilgi/ghg-protokolu.md` §2.5.

- **D-5: Petrol sektörü kaçak emisyon faktörleri belgelenmemiş ve eksik.**
  `fugitiveEmission/sizinti_tpao_2.csv`: (a) referans sütunu **"ref1"** gibi yer tutucu bir değer taşıyor
  (karada üretim ham petrol CH₄ 0,5173 kg/bbl; doğal gaz 0,000911; depolama tankı 0,886 kg/bbl). Doğrulayıcı
  kaynaksız faktörü kabul etmez. Değerler IPCC tablolarıyla birebir eşleşmiyor (ör. 4.2.4 karada kaçak üst
  sınırı 3,6E-03 Gg/10³ m³ = 0,572 kg/bbl); kaynağı TPAO'dan alınmalı — **doğrulanmalı**. (b) Doğal gaz satırının
  birimi m³ iken faktör birimi "kg/bbl" yazıyor. (c) Yalnız CH₄ var; IPCC kaçak satırları CO₂ de verir
  (ör. karada ham petrol kaçağı CO₂ 1,1E-07…4,3E-03 Gg/10³ m³). Kaynak CO₂ içeriyorsa eklenmeli, içermiyorsa
  neden olmadığı referansta yazılmalı. (d) Ham petrol satırındaki 0,45 dönüşüm değerinin anlamı belirsiz —
  **doğrulanmalı**. KK-30 şöyle düzeltilmeli: "CO₂e = CH₄ × GWP(CH₄, D-4) + CO₂ (faktörde varsa); faktörün
  referansı ve birimi kaynak tanımında görünür."
  → etkilediği: IK-25, KK-29, KK-30. Dayanak: ISO 14064-1 md. 6.2 ve 9.3 (faktör kaynağının açıklanması);
  GHG Protokolü Kurumsal Standart Bölüm 6 ve 9.

- **D-6 (kritik): Ham petrol 470 kgCO₂e/bbl faktörü yanlış kategoride ve yanlış türde (S-11'in yanıtı).**
  1. Faktörün kaynağı `purchase_goods_tpao.csv`'de "How green is my oil? … CO₂-EOR" makalesi
     (Int. J. GHG Control). Bu bir **yaşam döngüsü** değeri; çıkarma ve rafinaj aşamalarının yanı sıra yanmayı da
     içerir. Bu faktör TPAO'nun ürettiği ham petrole uygulanırsa, TPAO'nun kendi Kapsam 1'inde zaten sayılan üretim
     emisyonları ikinci kez sayılır. Üstelik değer CO₂ ile geliştirilmiş petrol kurtarma (CO₂-EOR) sahalarına özgüdür.
     Bu nedenle hiçbir kategoride doğrudan kullanılmamalı.
  2. **4.1 Satın alınan ürün yanlıştır.** TPAO ham petrolü satın almıyor, satıyor (satın alıyorsa ayrı durum, S-19).
  3. Petrol sektöründe ham petrolün **son kullanımındaki yanma** GHG Protokolü Kat. 11 "satılan ürünlerin
     kullanımı"dır (doğrudan kullanım aşaması emisyonu; sektör için genellikle en büyük Kapsam 3 kalemi). Sustable'da
     karşılığı **"5.1 – Ürün Kullanım Aşaması"** (`USE_OF_PRODUCT_EMISSION`). Faktör: ham petrolün yanma faktörü
     (IPCC Tablo 2.2: 73.300 kg CO₂/TJ, NKD 42,3 TJ/Gg) → bbl başına yaklaşık **0,42 tCO₂** (yoğunluk 0,85 ile;
     yoğunluğa göre değişir).
  4. **Kat. 10 "Satılan ürünlerin işlenmesi"** (Sustable "5.1 – Satılan Ürünlerin İşlenmesi") rafineride ham petrolün
     işlenmesinden doğan emisyondur ve **rafinaj yoğunluğu** faktörü ister (kgCO₂e/bbl işlenen ham petrol; rafineri
     verisi ya da literatür). Bugün bu alt kategoride duran IPCC yanma faktörü (73.300 kg/TJ) yanlış alt kategoridedir;
     "Ürün Kullanım Aşaması"na taşınmalıdır.
  5. TPAO notundaki "5.1 Satın alınan ürünlerin işlenmesi" ifadesi muhtemelen "satılan" demek istiyor. Hangi
     emisyonu (rafinaj mı, yanma mı, ikisi birden mi) raporlamak istedikleri TPAO'ya sorulmalı (S-11 → TPAO'ya
     da yönlendirilmeli). İkisi birden raporlanırsa çift sayım olmaz, çünkü aşamalar farklıdır.
  6. Etiket hatası: birim "bll" yazıyor.
  IK-51 şöyle yeniden yazılmalı: "Ham petrolün yanma faktörü 5.1 Ürün Kullanım Aşaması'nda, rafinaj faktörü 5.1
  Satılan Ürünlerin İşlenmesi'nde bbl girişiyle listelenir; yaşam döngüsü faktörü kullanılmaz; 4.1'deki kayıt
  kaldırılır (bu kaydı kullanan kaynak varsa taşınır)." KK-50'nin beklenen değeri seçilecek faktörle sayıyla yazılmalı.
  → etkilediği: IK-48, IK-49, IK-50, IK-51, KK-50, KK-51, KK-52; S-11. Dayanak: GHG Protokolü Kapsam 3 Standardı
  Kat. 10 ve 11 tanımları; IPIECA Scope 3 rehberi (2016) — bölüm numaraları doğrulanmalı; ISO 14064-1 Kategori 5.

### Sabit yanma (T-1)

- **D-7: Üst ısıl değer (GCV) → alt ısıl değer (NCV) dönüşümü tam tanımlanmalı (S-5'in yanıtı).**
  1. **Oran:** IPCC 2006 C2 B1 §1.4.1.2, doğal gazda NCV'nin GCV'den yaklaşık %10 düşük olduğunu kabul eder:
     varsayılan **NCV = 0,9 × GCV**. Kullanıcı ölçülmüş bir oran ya da doğrudan NCV girebilmeli; girilen
     değer kayıtta "kullanıcı" kaynağıyla saklanmalı.
  2. **Birim:** kcal/Sm³ (BOTAŞ faturası ve kromatograf raporları), MJ/Sm³ ve kWh/Sm³ kabul edilmeli;
     1 kcal = 4,1868 kJ (uluslararası tablo kalorisi).
  3. **Referans koşulu:** Sm³ (15 °C, 1,01325 bar) ile Nm³ (0 °C) arasında yaklaşık %5,5 fark vardır. Faaliyet
     verisinin hacim birimi ile ısıl değerin hacim birimi aynı koşulda olmalı; kaynak tanımında koşul seçilmeli.
  4. **Faktörle tutarlılık:** IPCC faktörleri NCV bazlıdır (kg/TJ); GCV'ye göre verilmiş bir faktörle (ör. US EPA
     kg/MMBtu HHV) birlikte kullanılırsa dönüşüm **uygulanmamalıdır**. IK-19, "faktörün ısıl değer temeline göre
     dönüşüm uygulanır" şeklinde yazılmalı.
  5. **Tier:** Kullanıcının ısıl değer girmesi Tier 2'dir (ülkeye ya da tesise özgü NKD, varsayılan faktör). IK-18'in
     yalnız Tier 3'te değil Tier 1/2 kaynaklarında da açılması doğru; raporda tier "2" görünmeli.
  6. KK-22'ye sayı eklenmeli. Örnek: GCV 9.155 kcal/Sm³ → NCV 8.239,5 kcal/Sm³ = 34,497 MJ/Sm³; 1.000 Sm³ →
     0,034497 TJ × 56.100 kg CO₂/TJ = **1.935,3 kg CO₂** (CH₄ ve N₂O ayrıca).
  → etkilediği: IK-18, IK-19, IK-20, IK-21, KK-22, KK-25; S-5. Dayanak: IPCC 2006 C2 B1 §1.4.1.2 ve B2 Tablo 2.2;
  ISO 14064-1 md. 6.2.

### Y-1 hesap etkisi

- **D-8: Kalem bazlı belirsizlik ve stok formülü için kurallar düzeltilmeli.**
  1. Analizdeki "belirsizlik toplaması kalem düzeyine inmelidir" ifadesi hatalı. Aynı kaynağın kalemleri aynı
     emisyon faktörünü paylaşır; faktör belirsizliği kalemler arasında **tam korelasyonludur**. Platformun kullandığı
     √Σ(...)² toplaması bağımsızlık varsayar. Kalem başına uygulanırsa kalem sayısı arttıkça belirsizlik yapay olarak
     küçülür (100 kuyuda faktör belirsizliği yaklaşık 10 kat düşük görünür). Kural şöyle olmalı: faaliyet verisi
     belirsizliği kalem düzeyinde (bağımsız sayaçlar) birleştirilebilir; faktör belirsizliği **kaynak toplamına**
     bir kez uygulanır. Böylece bugünkü kaynak düzeyindeki sonuç korunur.
  2. `STOK_` (kütle dengesi: başlangıç stoku + alım − bitiş stoku − elden çıkan) formülünde kalem = ekipman
     olduğunda tek bir kalem negatif çıkabilir (bir ekipmana başka ekipmanın stokundan dolum yapıldığında). Negatif
     kalem **sıfıra kırpılmamalı**; kırpılırsa toplam, kaynak düzeyindeki kütle dengesinden farklı olur. Kural:
     kalem sonucu negatifse kayıt uyarıyla kabul edilir, kaynak toplamı negatifse reddedilir. KK-2'nin bir benzeri
     `STOK_` birimi için eklenmeli.
  3. KK-21 "dolum miktarı": GHG Protokolü HFC aracının basitleştirilmiş kütle dengesinde, **yeni ekipmanın ilk
     dolumu** emisyon değildir; servis amaçlı yeniden dolum emisyon kabul edilir. Kalem şablonunda dolumun türü
     (ilk dolum / servis dolumu) ayrılmalı ya da açıklama zorunlu tutulmalı.
  → etkilediği: IK-5, IK-6, KK-2, KK-21; "Hesaplama etkisi" maddesi. Dayanak: IPCC 2006 C1 B3 §3.2.3
  (korelasyonlu girdiler); ISO 14064-1 md. 8.3; GHG Protokolü HFC aracı (bölüm doğrulanmalı).

### Kapsam 3 / ISO Kategori 3–4

- **D-9: İşe gidiş geliş formülünde kişi bazlı ve servis bazlı hesap ayrılmalı (S-6'nın yanıtı).**
  GHG Protokolü Kapsam 3 Teknik Rehberi Kat. 7, mesafe bazlı yöntemde her ulaşım türü için mesafeyi o türün
  faktörüyle çarpar. Faktörün birimi hesabı belirler:
  - **Bireysel ulaşım** (özel araç, toplu taşıma): toplam km = kişi × çalışılan gün × tek yön km × 2. Özel araçta
    DEFRA faktörü **araç-km** başınadır; araç paylaşımı varsa kişi sayısı araçtaki kişiye bölünmeli. Otobüs ve raylı
    sistemde faktör **yolcu-km** başınadır.
  - **Servis aracı** (sözleşmeli): toplam km = günlük tek yön sefer sayısı × güzergâh km × gün; faktör **araç-km**
    (otobüs ya da minibüs). Burada kişi sayısı çarpan **değildir**; çarpılırsa emisyon doluluk kadar (ör. 30 kat)
    fazla çıkar. Vardiya, sefer sayısını belirlediği için bilgi alanı olarak tutulur; çarpan olarak sefer sayısı
    girilir. Alternatif: yolcu-km = araç-km × doluluk, yolcu-km faktörüyle.
  - **Şirketin sahip olduğu ya da kontrol ettiği servis araçları** Kapsam 1 mobil yanmadır (ISO Kategori 1); 3.3'te
    sayılmamalı. Kaynak tanımında bu ayrım uyarı olarak gösterilmeli.
  - Rotasyonlu saha çalışmasında (ör. 14/14) gün sayısı takvim günü değil fiilen yapılan **gidiş-dönüş** sayısıdır.
  IK-32 ve IK-33 bu iki hesap tipine göre yeniden yazılmalı; KK-37'nin beklenen değeri her tip için sayıyla verilmeli
  (örnekteki veriyle bireysel: 25 × 2 × 220 × 30 = 330.000 yolcu-km; servis: sefer sayısına göre).
  → etkilediği: IK-32, IK-33, KK-37; S-6. Dayanak: GHG Protokolü Kapsam 3 Teknik Rehberi Kat. 7; Kurumsal Standart
  Bölüm 4 (Kapsam 1 / Kapsam 3 ayrımı).

- **D-10: Aktarmalı uçuşta mesafe tanımı, rota payı, kabin sınıfı ve RF kararı tanımlanmalı (S-12'nin yanıtı).**
  1. **Her bacak kendi mesafe sınıfıyla** hesaplanmalı (IK-37 doğru). Aktarmalı yolculuğun toplamını tek sınıfa
     koymak, kısa bacaklarda (km başına daha yüksek faktör) emisyonu düşük gösterir.
  2. Girilen km **büyük daire mesafesi** olmalı. DEFRA uçuş faktörleri dolaylı rota ve bekleme için **%8 mesafe payını
     zaten içerir**; sistem ayrıca %8 eklememeli (çift sayım). Bu bilgi DEFRA metodoloji belgesinden teyit edilmeli —
     **doğrulanmalı**.
  3. Bacakta **kabin sınıfı** (ekonomi, premium ekonomi, business, first; bilinmiyorsa "ortalama yolcu") alanı
     olmalı; DEFRA faktörleri sınıfa göre değişir.
  4. **RF (ışınım zorlaması)** dahil/hariç kararı kaynak düzeyinde verilmeli ve raporda açıklanmalı; aynı envanterde
     karıştırılmamalı.
  5. DEFRA mesafe sınıfları İngiltere merkezlidir ("domestic" İngiltere iç hattı; kısa/uzun mesafe eşiği yaklaşık
     3.700 km; İngiltere dışı uçuşlar için "International, to/from non-UK" satırları). Türkiye iç hatları ve
     Türkiye çıkışlı uçuşlar için hangi satırın kullanılacağı kararlaştırılıp referansa yazılmalı — **doğrulanmalı**.
  6. Analizdeki DEFRA havayolu faktörleri CO₂e'dir; ICAO hesaplayıcısı yalnız CO₂ verir. İkisi aynı envanterde
     karıştırılmamalı.
  → etkilediği: IK-35, IK-36, IK-37, KK-39, KK-40, KK-42; S-12. Dayanak: GHG Protokolü Kapsam 3 Teknik Rehberi
  Kat. 6; DESNZ/DEFRA metodoloji belgesi (havayolu bölümü).

- **D-11: Taşımada litre→ton dönüşümünün yoğunluğu ve kaynağı kayıtta saklanmalı.**
  1. t-km'deki ton, taşınan **yükün** kütlesidir (araç ve ambalaj hariç). IK-28 bunu açıkça söylemeli.
  2. Kullanılan yoğunluk değeri ve kaynağı ("kullanıcı" / "varsayılan: <referans>") kalemde saklanmalı ve raporun
     "hesaplamada kullanılan referanslar" bölümünde görünmeli (IK-21 ile aynı kural).
  3. Ham petrol için giriş bbl de olmalı. Yoğunluk API gravitesinden hesaplanabilmeli:
     özgül ağırlık = 141,5 / (131,5 + °API); yoğunluk ≈ özgül ağırlık × 0,999 kg/L (15,6 °C). Varsayılan yoğunluk
     tablosunun kaynağı (ör. IPCC NKD tablosu, ürün spesifikasyonu) yazılmalı.
  4. KK-36'daki "varsayılan yoğunluk yoksa reddet" kuralı doğru.
  → etkilediği: IK-28, IK-30, IK-31, KK-35, KK-36. Dayanak: ISO 14064-1 md. 6.2 ve 9.3 (veri ve dönüşüm kaynağının
  açıklanması); DEFRA freight faktör tanımı.

- **D-12: Harcama bazlı (NAICS / US EPA) faktörlerde para birimi, yıl ve fiyat temeli zorunlu olmalı.**
  1. US EPA tedarik zinciri faktörleri **ABD doları** başına ve belirli bir **dolar yılına** göredir (veri setinin
     sürümüne göre 2021 ya da 2022 USD — **doğrulanmalı**); "marjlı" (satın alıcı fiyatı) ve "marjsız" (üretici
     fiyatı) olarak iki seri vardır. TL harcama kullanılırken döviz kuru (yıl ortalaması), faktör yılına enflasyon
     düzeltmesi ve hangi serinin seçildiği kayıtta saklanmalı ve raporda açıklanmalı. Platformun bugün bu dönüşümü
     nasıl yaptığı analizde yazılmamış — İş Analisti koddan doğrulamalı.
  2. NAICS kodu **faktör tanımlayıcısıdır**, raporlama kategorisi değildir. Kod 4.1 (Kat. 1), 4.2 (Kat. 2) ya da
     4.5 (hizmetler) altında aranıp seçilir; rapor kategorisi değişmez. S-16 TPAO'ya bu çerçevede sorulmalı.
  3. Kodun NAICS sürümü (ör. 2017) faktörle birlikte saklanmalı. TPAO notundaki "Müteşebbis" çevirisi yanlış;
     325998 = "All Other Miscellaneous Chemical Product and Preparation Manufacturing" (analizdeki "Müstahzar"
     doğru).
  4. 4.2 sermaye mallarında harcamanın tamamı **satın alındığı yılda** raporlanır; amortismana yayılmaz.
  5. Harcama bazlı yöntem en düşük veri kalitesindedir; kaynak tanımında yöntem "harcama bazlı" olarak görünmeli.
  KK eklenmeli: "TL harcama girildiğinde kur, faktör yılı ve seri kayıtta görünür; kur girilmeden kayıt yapılamaz."
  → etkilediği: IK-44, IK-45, KK-47. Dayanak: GHG Protokolü Kapsam 3 Teknik Rehberi Kat. 1 ve 2 (harcama bazlı
  yöntem); US EPA Supply Chain GHG Emission Factors belgesi.

- **D-13: Sondaj atığı ve tank dibi çamurunda yerinde arıtım Kapsam 1'dir; faktör yöntemi tanımlanmalı (S-8'in yanıtı).**
  1. **Yerinde** (TPAO'nun kontrolündeki tesiste) yakma, termal desorpsiyon ya da landfarming emisyonu ISO
     Kategori 1 / Kapsam 1'dir; 4.3 yalnız **üçüncü tarafa** verilen atıktır (Kat. 5). Kaynak tanımında bu ayrım
     yapılmalı.
  2. DEFRA'nın "commercial and industrial waste" düzenli depolama faktörü bu atıklara uygun değildir. Su bazlı sondaj
     çamuru ve kesintileri büyük ölçüde inorganiktir; düzenli depolamada metan üretimi ihmal edilebilir düzeydedir
     (bozunabilir organik karbon ≈ 0). Yağ bazlı çamur ve tank dibi çamuru hidrokarbon içerir; asıl emisyon yakma ya
     da termal arıtımda fosil CO₂'dir: CO₂ = atık kütlesi × kuru madde oranı × karbon oranı × fosil karbon oranı ×
     oksidasyon oranı × 44/12 (IPCC 2006 Cilt 5 Bölüm 5, Denklem 5.1/5.2). Hidrokarbon içeriğini TPAO'nun analiz
     raporları verir.
  3. Önerilen bertaraf yöntemleri: yakma, termal desorpsiyon/geri kazanım, düzenli depolama (tehlikeli/tehlikesiz),
     kuyuya geri basma (cuttings re-injection), biyolojik arıtım/landfarming. Her yöntem için faktör, kullanıcının
     **referansıyla birlikte** girdiği Tier 3 faktör ya da yukarıdaki bileşim formülü olmalı. Referanssız faktör
     kabul edilmemeli.
  4. Atık taşıması ayrı satırda hesaplanmalı (mevcut "atık taşımacılığı" yapısı).
  KK-49 bu ayrımlara göre bölünmeli (üçüncü taraf / yerinde; bileşim bazlı hesap için sayısal beklenen değer).
  → etkilediği: IK-46, IK-47, KK-49; S-8. Dayanak: GHG Protokolü Kapsam 3 Standardı Kat. 5 (yalnız üçüncü taraf
  arıtımı); IPCC 2006 Cilt 5 Bölüm 3 ve 5; ISO 14064-1 Kategori 1 / 4.

### Geçmiş yıl ve yeniden hesaplama

- **D-14: Elle girilen geçmiş toplamlar karşılaştırılabilirlik meta verisi taşımalı; baz yıl kuralı netleşmeli (S-10'un yanıtı).**
  1. Her geçmiş yıl için zorunlu alanlar: **GWP seti** (AR4/AR5/AR6), **konsolidasyon yaklaşımı** (operasyonel
     kontrol / finansal kontrol / özkaynak payı), **Kapsam 2 yöntemi** (konum bazlı ve piyasa bazlı ayrı iki değer ya da
     hangisi olduğu), **Kapsam 3'e dahil kategoriler**, **doğrulama durumu** (doğrulayıcı, güvence düzeyi, beyan
     dosyası) ve kaynak belge. Bu bilgiler olmadan yıllar arası karşılaştırma yanıltıcıdır: AR5'ten AR6'ya geçiş tek
     başına metan ağırlıklı bir upstream envanterini birkaç puan değiştirir.
  2. Karşılaştırma görünümünde GWP seti ya da konsolidasyon yaklaşımı farklı olan yıllar **uyarıyla** gösterilmeli.
  3. **Baz yıl:** Elle girilen bir yıl, doğrulanmış bir envantere dayanıyorsa baz yıl olarak seçilebilir. Ancak
     platform onu faaliyet verisinden yeniden hesaplayamaz. Bu yüzden: (a) baz yıl elle girilmiş bir yılsa ekranda
     "yeniden hesaplanamaz; yeniden hesaplanmış değer elle girilmelidir" uyarısı gösterilmeli; (b) kullanıcı yeniden
     hesaplanmış baz yıl değerini **gerekçe** (yapısal değişiklik / yöntem-faktör-GWP değişikliği / hata), **tarih** ve
     **önceki değerle** birlikte girebilmeli; eski değer silinmemeli.
  4. **IK-56 fazla kısıtlayıcı.** ISO 14064-1 md. 9.3 raporda baz yıl emisyonlarını ister. TPAO'nun baz yılı
     platform öncesi bir yılsa ISO raporunun baz yıl bölümü boş kalır. Düzeltme: elle girilen toplamlar cari yılın
     envanter hesaplarına, önemlilik ve belirsizlik hesaplarına girmez; ama baz yıl ve karşılaştırma bölümlerinde
     "elle girildi" etiketiyle kullanılabilir. KK-55 buna göre yeniden yazılmalı (CDP çıktısı için ayrı karar).
  5. IK-55 (hesaplanmış envanter öncelikli) kabul edilebilir, ancak doğrulanmış resmî rakam elle girilmiş olandır.
     İkisi arasında fark varsa fark ve yüzdesi gösterilmeli; bu fark doğrulayıcı için bir yeniden hesaplama işaretidir.
  6. Biyojenik CO₂ girilecekse kapsam toplamlarının dışında ayrı alanda girilmeli.
  → etkilediği: IK-52, IK-53, IK-54, IK-55, IK-56, KK-53, KK-54, KK-55; S-10. Dayanak: GHG Protokolü Kurumsal Standart
  Bölüm 5; ISO 14064-1 md. 6.4 ve 9.3; TSRS 2 karşılaştırmalı bilgi gereklilikleri (`ofis/bilgi/tsrs.md`).

- **D-15: Faktör düzeltmesi sonrası yeniden hesaplamanın izi tutulmalı.**
  D-1, D-2, D-5 ve D-6 düzeltmeleri geçmiş TPAO kayıtlarını (ve aynı faktörü kullanan diğer müşterileri) değiştirir.
  Bugünkü yeniden hesaplama işi satırı **yerinde** günceller. GHG Protokolü ve ISO 14064-1, önemli bir hata ya da yöntem
  değişikliğinde önceki raporlanan değerin, yeni değerin ve nedenin açıklanmasını ister. Ayrıca baz yıl etkileniyorsa
  önemlilik eşiğine göre baz yıl yeniden hesaplanmalıdır. Analizin "Hesaplama etkisi" bölümüne şu eklenmeli: yeniden
  hesaplanan her kayıt için önceki ve yeni değer, faktör sürümü, tarih ve neden saklanır ve doğrulama Excel'inde
  görünür; etkilenen şirket-yıl için toplam fark raporlanır. Kilitli yıllarda (CARBON kilidi) düzeltmenin nasıl
  yapılacağı (kilit açma onayı) Direktör kararıdır.
  → etkilediği: Veri etkisi › Hesaplama etkisi (T-3, T-13), KK-28, KK-50. Dayanak: GHG Protokolü Kurumsal Standart
  Bölüm 5 (önemli hata ile yeniden hesaplama); ISO 14064-1 md. 6.4 ve 8.

## Öneriler (zorunlu değil)

- **Ö-1:** Her kalemde **belge referansı** alanı (fatura no, sayaç/ölçer no, sefer belgesi) ve isteğe bağlı veri
  kalitesi göstergesi (ölçüm / hesap / tahmin). IK-11 ile değiştirilen kalemler silinmiş olarak görünür kalsın. Doğrulayıcı
  örneklemesini doğrudan platformdan yapabilir; TPAO'nun Excel'den vazgeçme gerekçesini güçlendirir.
- **Ö-2:** Tesis ya da kalem düzeyinde **ortaklık payı** (%) ve "operatör biz miyiz" alanı. IPIECA rehberi upstream
  şirketlerin hem operasyonel hem özkaynak payı bazında raporlamasını önerir; TPAO'nun ortak girişim sahaları vardır.
  Sözleşmeli sondaj kulelerinin yakıtı operasyonel kontrol kararına bağlıdır; kaynak tanımında not alanı olsun.
- **Ö-3:** Flare ve venting kaynaklarında **yakılan / atmosfere salınan gaz hacmi** (m³) faaliyet verisi olarak
  saklansın. GRI 11 (İklim değişikliği konusu) flare ve venting hacimlerinin ve Kapsam 1'in kaynak türüne göre
  (yanma, flare, proses, venting, kaçak) kırılımının raporlanmasını ister — açıklama numaraları V1.1 için **doğrulanmalı**.
  Bu kırılım ESG modülüne veri sağlayabilir.
- **Ö-4:** Upstream için eksik kaynaklar: **venting** (ham petrol üretimi, gaz üretimi, ham CO₂ venting), **kuyu testi**,
  **kuyu sondajı** ve **kuyu bakımı** flare/venting satırları IPCC Tablo 4.2.4/4.2.5'te ayrı verilir. Eksiksizlik
  ilkesi gereği bunlar ya eklenmeli ya da TPAO raporunda hariç tutma gerekçesi yazılmalı. S-13'e eklensin.
- **Ö-5:** Metan için ekipman bazlı Tier 3 kalem şablonu: bileşen sayımı × bileşen kaçak faktörü (API Compendium)
  ya da LDAR/OGI ölçümü. OGMP 2.0 seviyeleriyle uyumlu bir alan yapısı (kaynak düzeyi / saha düzeyi ölçüm)
  ileride AB metan yönetmeliği soruları için de değer taşır.
- **Ö-6:** Atık kalemlerinde **atık kodu** (ör. 01 05 05* yağ içeren sondaj çamurları, 01 05 04 tatlı su sondaj
  çamurları, 05 01 03* tank dibi çamurları — kodlar Atık Yönetimi Yönetmeliği ekinden **doğrulanmalı**) ve R/D
  bertaraf kodu. TPAO'nun bakanlığa yaptığı atık beyanıyla mutabakatı kolaylaştırır; EMS atık modülüyle bağ kurulabilir.
- **Ö-7:** 3.1/3.2 kalemlerinde **"taşımayı kim ödedi"** alanı. GHG Protokolü'nde satılan ürünün şirketçe ödenen
  taşıması Kat. 4'tür (yukarı akış); Kat. 9 yalnız şirketçe ödenmeyen taşımadır. ISO Kategori 3 alt bölümleriyle eşleme
  bu alana göre yapılırsa TSRS/GHG raporunda doğru kategori çıkar. Ayrıca taşıyıcıdan yakıt verisi alınabiliyorsa
  yakıt bazlı yöntem seçeneği (t-km'den daha doğru).
- **Ö-8:** Kopyalanan konaklama kayıtlarında **"kopya — düzenlenmedi"** işareti; işaret düzenlemeyle kalksın. Konaklama
  faktörü otelin bulunduğu ülkeye göredir; kopyada ülke alanı öne çıkarılsın.
- **Ö-9:** Geçmiş yıl girişinde ISO 14064-1 Kategori 1–6 ve Kapsam 3 kategori kırılımı isteğe bağlı olsun (S-18);
  doğrulama beyanı PDF'i eklenebilsin.
- **Ö-10:** TPAO'nun kendi ürettiği yakıt gazı için bileşim bazlı karbon içeriği (Tier 3) girişi. Saha gazı boru hattı
  gazından farklıdır; D-7'deki ısıl değer girişinin doğal devamıdır.
- **Ö-11:** Excel yüklemesinin sonunda **mutabakat özeti** (satır sayısı, toplam faaliyet verisi, toplam tCO₂e, kaynak ve
  tesis bazında). TPAO kendi Excel toplamıyla tek bakışta karşılaştırır; doğrulayıcının "veri aktarımı eksiksiz mi"
  sorusunu yanıtlar.

## Hesaplama ve raporlama notları

- **Kapsam ve kategori eşlemesi (bu işin kaynakları):**
  | Kaynak | ISO 14064-1 | GHG Protokolü |
  |---|---|---|
  | Doğal gaz, motorin (kuyu, jeneratör) | Kat. 1 (1.1) | Kapsam 1 sabit yanma (iş makinesi/araçsa mobil) |
  | Flare | Kat. 1 (TPAO tercihi 1.1; IPCC'de 1.B.2) | Kapsam 1 |
  | Kaçak (soğutucu, petrol-gaz), venting | Kat. 1 (1.4) | Kapsam 1 |
  | Yerinde atık arıtımı | Kat. 1 | Kapsam 1 |
  | Yukarı / aşağı akış taşımacılık | Kat. 3 | Kapsam 3 Kat. 4 / 9 (kim ödedi, Ö-7) |
  | İşe gidiş geliş (sözleşmeli servis dahil) | Kat. 3 | Kapsam 3 Kat. 7 (şirket aracıysa Kapsam 1) |
  | İş seyahati, konaklama | Kat. 3 | Kapsam 3 Kat. 6 |
  | Satın alınan mal/hizmet, sermaye malı | Kat. 4 | Kapsam 3 Kat. 1 / 2 |
  | Üçüncü tarafa verilen atık | Kat. 4 (4.3) | Kapsam 3 Kat. 5 |
  | Ham petrolün rafinajı / yanması | Kat. 5 (5.1 işleme / 5.1 kullanım) | Kapsam 3 Kat. 10 / 11 |
- **Sustable'da iki ayrı alt kategori aynı "5.1" kodunu taşıyor** ("Ürün Kullanım Aşaması" ve "Satılan Ürünlerin
  İşlenmesi", `EmissionCategory`). D-6 kararı bu iki alt kategori arasında verilmeli; ekranda ve raporda adlarıyla
  ayrışmaları önemli.
- **IPCC Tablo 4.2.4/4.2.5 birimleri:** "Gg / 10³ m³" sayısal olarak t/m³'e eşittir; "Gg / 10⁶ m³" sayısal olarak
  kg/m³'e eşittir. 1 bbl = 0,158987 m³. Ham petrol satırlarında bbl girişi için çarpan 0,158987 × 1.000 = 158,987
  (kg/bbl'ye), gaz satırlarında 1'dir.
- **GWP:** Bu işin bütün metan kaynakları fosildir (D-4). DEFRA CO₂e faktörlerine (taşıma, seyahat, otel, atık)
  ikinci kez GWP uygulanmaz.
- **Veri kalitesi:** Hacim bazlı flare, sayaçlı yakıt, sefer bazlı t-km birincil veridir. Üretim bazlı Tier 1 flare ve
  kaçak, harcama bazlı NAICS ve varsayılan yoğunluk düşük kalitededir; ISO raporunun belirsizlik bölümünde ayrı
  gösterilmeleri doğrulayıcıyla tartışmayı kısaltır.
- **Dalga önceliği:** D-1, D-2, D-5 ve D-6 yanlış sayı üretir; Dalga 0'daki 0-c ve 0-d alt işlerinin kapsamına
  "faktör düzeltmesi + yeniden hesaplama + iz (D-15)" olarak eklenmeli. D-3 (hacim bazlı flare) ayrı ve orta büyüklükte
  bir alt iş olabilir. D-4 platform geneli bir karardır; Direktör'e ayrı karar olarak gitmeli.
- **Raporlama dönemi:** Isıl değer (D-7) ve yoğunluk (D-11) dönem ya da kalem bazında değişebilir; raporun referans
  tablosunda dönem ağırlıklı ortalama ve aralık gösterilmesi yeterlidir.

## Açık soruların yanıt özeti (İş Birimi'ne yöneltilenler)

| Soru | Yanıt | Ayrıntı |
|---|---|---|
| S-5 | Varsayılan NCV = 0,9 × GCV; kullanıcı oranı ya da doğrudan NCV kabul edilir; kcal/Sm³, MJ/Sm³ ve kWh/Sm³ kabul edilir; referans koşulu kaydedilir | D-7 |
| S-6 | Kişi bazlı: kişi × gün × tek yön km × 2; servis: sefer × güzergâh km × gün (araç-km); vardiya çarpan değil, bilgi alanı | D-9 |
| S-7 | Hacim bazlı yöntem birincil olmalı (IPCC dipnot e ya da bileşim bazlı); Tier 1 üretim bazlı yalnız yedek. Mevcut faktörlerde birim/etiket hatası var, gaz satırında CO₂ ile CH₄ yer değiştirmiş | D-1, D-2, D-3 |
| S-8 | Faktör DEFRA'dan alınmamalı; bileşim bazlı (IPCC Cilt 5) ya da referanslı Tier 3 kullanıcı faktörü kullanılmalı; yerinde arıtım Kapsam 1'dir | D-13 |
| S-10 | Doğrulanmışsa baz yıl olabilir; meta veri zorunlu; yeniden hesaplanmış değer gerekçe ve izle birlikte elle girilir; ISO raporunun baz yıl bölümünde etiketli olarak kullanılabilir | D-14 |
| S-11 | 470 kgCO₂e/bbl (CO₂-EOR yaşam döngüsü değeri) hiçbir kategoride kullanılmamalı. Yanma faktörü → 5.1 Ürün Kullanım Aşaması (Kat. 11); rafinaj faktörü → 5.1 Satılan Ürünlerin İşlenmesi (Kat. 10); 4.1 yanlış | D-6 |
| S-12 | Her bacak kendi sınıfıyla hesaplanır; DEFRA faktörü kullanılıyorsa %8 ayrıca eklenmez (doğrulanmalı); kabin sınıfı alanı olmalı (bilinmiyorsa ortalama); RF kaynak düzeyinde seçilir ve açıklanır | D-10 |

TPAO'ya eklenecek sorular (Direktör üzerinden): "Ham petrol flare" yakılan sıvı ham petrol mü, üretim bazlı hesap mı
(D-3); yakılan gaz hacmi ve bileşimi ölçülüyor mu (D-3); kaçak emisyon faktörlerinin (0,5173 ve 0,886 kg/bbl)
kaynağı nedir (D-5); 5.1'de rafinaj mı, yanma mı, ikisi birden mi raporlanacak (D-6); önceki envanterlerde hangi
GWP seti ve IPCC tablosu (4.2.4 / 4.2.5) kullanıldı (D-2, D-4, D-14); baz yıl hangisi.

## Bilgi tabanı notu

- `ofis/bilgi/` altında **petrol-gaz sektörü** dosyası yok. IPCC Tablo 4.2.4/4.2.5 birimleri, flare yöntemleri (üretim
  bazlı / hacim bazlı / bileşim bazlı), IPIECA/API kaynakları ve Kat. 10/11 kararı bu işte ilk kez derlendi. Yeni bir
  `petrol-gaz.md` (ya da `ghg-protokolu.md`'ye sektör bölümü) önerilir.
- `ghg-protokolu.md` §2.5'teki AR6 değerleri (CH₄ fosil 29,8 / fosil olmayan 27,0, N₂O 273) için "doğrulanmalı"
  işareti, AR6 WG1 Tablo 7.15'e göre kaldırılabilir (Direktör teyidiyle). Aynı dosyanın "Sustable'da mevcut durum"
  bölümüne, petrol-gaz müşterisinde 27,0 kullanımının etkisi (D-4) eklenmeli.
- `ghg-protokolu.md` §2.8'e not: DEFRA uçuş faktörlerinin %8 rota payını içermesi ve İngiltere merkezli mesafe
  sınıfları (D-10, doğrulanmalı).
- `ghg-protokolu.md` §2.4 Kat. 4 / Kat. 9 ayrımına "satılan ürünün şirketçe ödenen taşıması Kat. 4'tür" notu eklenmeli.
- `iso14064.md` Sustable karşılığına not: iki ayrı alt kategori aynı "5.1" kodunu taşıyor
  (`USE_OF_PRODUCT_EMISSION` ve satılan ürünlerin işlenmesi).
- IPCC 2006 C2 B4 PDF'i bu işte birincil kaynak olarak okundu (Tablo 4.2.4 s. 4.48–4.54, Tablo 4.2.5 s. 4.55–4.58);
  bilgi tabanına kaynak olarak eklenebilir.

## Kaynaklar

- `ofis/bilgi/ghg-protokolu.md`, `ofis/bilgi/iso14064.md`, `ofis/bilgi/gri.md`
- `sustable-backend/.claude/rules/emission-calculator.md`, `sustable-backend/.claude/rules/iso14064.md`
- `sustable-backend/src/main/resources/data/corporateEmissionData/directEmission/stationaryEmission/sabit_yanma_tpao.csv` (satır 2–3)
- `sustable-backend/src/main/resources/data/corporateEmissionData/directEmission/fugitiveEmission/sizinti_tpao_2.csv` (satır 3–5)
- `sustable-backend/src/main/resources/data/corporateEmissionData/indirectEmissions/inputSourcedEmissions/purchasedGoods/purchase_goods_tpao.csv` (satır 2)
- `sustable-backend/src/main/java/io/sustable/api/model/enums/EmissionCategory.java` (5.x alt kategorileri)
- IPCC 2006 Kılavuzları, Cilt 2 Bölüm 4 "Fugitive Emissions", Tablo 4.2.4, 4.2.5 ve dipnotlar (birincil PDF'ten okundu) —
  https://www.ipcc-nggip.iges.or.jp/public/2006gl/pdf/2_Volume2/V2_4_Ch4_Fugitive_Emissions.pdf
- IPCC 2006 Kılavuzları, Cilt 2 Bölüm 1 (§1.4.1.2 ısıl değer) ve Bölüm 2 (Tablo 2.2); Cilt 1 Bölüm 3 (belirsizlik);
  Cilt 5 Bölüm 3 ve 5 (atık) — https://www.ipcc-nggip.iges.or.jp/public/2006gl/ (bölüm ve denklem numaraları bu işte
  yeniden açılmadı — doğrulanmalı)
- IPCC AR6 WG1, Bölüm 7, Tablo 7.15 — https://www.ipcc.ch/report/ar6/wg1/
- GHG Protokolü Kurumsal Standart; Kapsam 3 Standardı; Kapsam 3 Teknik Rehberi — https://ghgprotocol.org/
- IPIECA/API/IOGP, Petroleum Industry Guidelines for Reporting GHG Emissions, 2. baskı (2011); IPIECA, Estimating
  Petroleum Industry Value Chain (Scope 3) GHG Emissions (2016) — https://www.ipieca.org/ (bölüm numaraları doğrulanmalı)
- API, Compendium of GHG Emissions Methodologies for the Natural Gas and Oil Industry (2021) — https://www.api.org/
  (flare bölümü doğrulanmalı)
- DESNZ/DEFRA, Greenhouse gas reporting: conversion factors ve metodoloji belgesi —
  https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting
- US EPA, Supply Chain Greenhouse Gas Emission Factors for US Industries and Commodities —
  https://www.epa.gov/climateleadership/scope-3-inventory-guidance (sürüm ve dolar yılı doğrulanmalı)
- Web araması ikincil bağlam: Climate Accountability Institute, "Ancillary Flaring/Venting" —
  https://climateaccountability.org/wp-content/uploads/2023/10/Ancillary-FlaringVenting-16p.pdf
