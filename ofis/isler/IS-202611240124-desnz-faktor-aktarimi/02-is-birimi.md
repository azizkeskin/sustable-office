# 02 — İş Birimi İncelemesi: IS-202611240124 desnz-faktor-aktarimi

Yazan: İş Birimi · İncelenen: `01-analiz.md` (taslak)

## İlgili standartlar
| Standart | Madde / bölüm | Neden ilgili |
|---|---|---|
| GHG Protokolü Kurumsal Standardı (2004) | Bölüm 1 (ilkeler: tutarlılık, şeffaflık, doğruluk); Bölüm 5 (baz yıl ve yeniden hesaplama: yöntem/faktör iyileştirmesi tetikleyicidir); Bölüm 7 (envanter kalitesi); Bölüm 9 (raporlama: kullanılan yöntem ve faktör kaynakları) — bölüm numaraları **doğrulanmalı** | Faktörün yıllık değişmesi tutarlılık ve baz yıl konusudur; atıf ve denetim izi şeffaflık konusudur |
| GHG Protokolü Kapsam 2 Rehberi (2015) | Konum bazlı yöntem: faktör, tüketimin gerçekleştiği şebekenin ortalamasıdır; faktör hiyerarşisi (Bölüm 6) — **doğrulanmalı** | UK elektrik faktörü yalnız UK'deki tüketime uygulanabilir (D-1) |
| GHG Protokolü Kapsam 3 Standardı (2011) ve Teknik Rehberi (2013) | Kat. 3 (WTT, iletim/dağıtım kaybı), Kat. 1, 4, 5, 6, 7, 9, 12; ikincil veri kalitesi göstergeleri (teknolojik, zamansal, coğrafi temsil) | Sistemdeki DESNZ faktörlerinin neredeyse tamamı Kapsam 3'tür; WTT ve T&D Kat. 3'tür |
| ISO 14064-1:2018 | 6.2 (nicelleştirme yaklaşımı), 6.4 (baz yıl, yeniden hesaplama), 8 (envanter kalite yönetimi, kayıt saklama, belirsizlik), 9.3.1 (rapor içeriği: faktör ve GWP kaynağı, yöntem/faktör değişiklikleri) — madde numaraları **doğrulanmalı** (`ofis/bilgi/iso14064.md`) | Doğrulayıcı (ISO 14064-3) her satırda faktörün kaynağını, sürümünü ve GWP temelini izleyebilmelidir |
| TSRS 2 / IFRS S2 | md. 29(a) ve B21–B22 (GWP: raporlama tarihindeki en güncel IPCC değerlendirmesi, 100 yıl); ölçüm yaklaşımı, girdiler ve varsayımların açıklanması; Aralık 2025 değişikliği (yetki alanı GWP muafiyeti, 01.01.2027'den itibaren) — TSRS'ye aktarımı **doğrulanmalı** | Sistem AR6 kullandığını beyan ediyor, DESNZ CO2e değerleri AR5/AR4 tabanlı (S-3, D-4) |
| TSRS 1 / IFRS S1 | Karşılaştırmalı bilgi ve önceki dönem hatalarının düzeltilmesi (madde numarası **doğrulanmalı**) | DESNZ düzeltme sürümü (v1.x) ve bilinen veri hataları (S-8) |
| DESNZ 2026 Metodoloji Raporu | 1.4 (UK kuruluşları ve UK operasyonları için), 1.9 (AR5: CH4 28, N2O 265; gaz değerleri CO2e cinsinden), 1.10 (Y seti, tamamı ya da çoğu Y yılına düşen faaliyet verisi için), 1.13 (2026'da elektrik faktöründe yöntem değişikliği), 1.14–1.20 (yıllarca sabit tutulan kalemler), Tablo 1 (AR4/AR5 temeli), 3.1 (UK elektrik Kapsam 2, T&D ve WTT Kapsam 3), 3.22 + Ek 2 (geriye dönük tutarlı elektrik zaman serisi), 10.1–10.8 (yurt dışı elektrik ve WTT faktörü artık verilmiyor) | Analizin dayandığı kaynağın kendi kullanım kuralları |

## Uyum değerlendirmesi
| Analiz öğesi | Değerlendirme | Gerekçe |
|---|---|---|
| IK-1, IK-2 | uygun | Flat file DESNZ'nin otomatik işleme için tasarladığı biçim; condensed set 2026'dan itibaren zaten yayımlanmıyor (Metodoloji 3.3). Kullanım rehberi full set'in "Introduction" sayfasında: bağlantısı partiyle saklanmalı (Ö-7) |
| IK-3, IK-5, IK-6, IK-7, IK-8, IK-10 | uygun | Standart açısından nötr; IK-6 düzeltme sürümlerini ayrı ele aldığı için gerekli |
| IK-4, IK-34–IK-36 | uygun | ISO 14064-1 md. 8 (kalite yönetimi): faktör değişikliği kontrol ve onay adımından geçiyor |
| IK-9, IK-41 | uygun | Denetim izi için gerekli. Saklama süresi yazılmalı (Ö-8) |
| IK-11, IK-13, IK-14, IK-16–IK-18 | uygun | ID ile eşleme izlenebilirliği artırır; aynı araç satırının birden çok Kapsam 3 kategorisinde kullanılması DESNZ'de değerleri aynı olduğu için doğrudur |
| IK-12, IK-19 | düzeltilmeli | UK'ye özgü (şebeke tabanlı) faktörler ülkesiz ya da başka ülkeli bir step4'e eşlenebiliyor → D-1 |
| IK-15 | uygun | Değer tabanlı öneri ROOT onayına bağlı. Belirsizlerin çözümü için kategori → `Level 1` tablosu S-4 görüşünde |
| IK-20 | eksik | SECR kWh satırları dışlanmış ama `Outside of Scopes` (biyojenik CO2) satırları dışlanmamış → D-6 |
| IK-21 | düzeltilmeli | Gaz ayrımlı sabitte CO2e toplamının yazılması doğru; ancak DESNZ gaz değerlerinin zaten CO2e cinsinden olduğu ve hiçbir veritabanında GWP ile yeniden çarpılmayacağı kural olarak yazılmamış (DEFRA istisnası yalnız `DEFRA` veritabanında) → D-3 |
| IK-22 | düzeltilmeli | "Birim farkı step4'ün mevcut çarpanıyla karşılanır" varsayımı, sistemde DESNZ değerinin ×1000 / ÷1000 katı olarak saklanmış sabitlerle çelişiyor; ham değer yazılırsa 1000 katlık hata oluşur → D-2 |
| IK-23 | uygun | Boş = veri yok. Önceki yılın değeri vekil olarak açık kalır; bu durum faktör detayında görünmeli (Ö-1) |
| IK-24 | düzeltilmeli | DESNZ 2026 v1'de veri olmayan faktörlere yanlışlıkla 0 yazılmış ve v1.2'de düzeltilmiş (Front page notu). 0 doğrudan yazılırsa emisyon sıfırlanır ve eksik raporlanır → D-7 |
| IK-25 | düzeltilmeli | DESNZ CO2e'nin aynen kullanılması kabul edilebilir (S-3 görüşü), ama GWP temeli her kalemde AR5 değil → D-4 |
| IK-26, IK-27 | uygun | Eşik global %20 yeterli (S-10). `Level 1/2` metin değişikliği yöntem değişikliğine işaret edebilir (ör. "Incineration" → "Combustion"); D-9'daki "önemli değişiklikler" notuyla birlikte gösterilmeli |
| IK-28 | uygun | DESNZ 1.10: Y seti, tamamı ya da çoğu Y'ye düşen faaliyet verisi içindir. Aylık dönem bazlı seçim bunun ay düzeyindeki karşılığıdır (S-2) |
| IK-29, IK-30 | uygun | Dönem çakışmaması, faktör seçiminin belirli olması (tutarlılık) için şart |
| IK-31 | uygun | Eski yıl sabitlerinin geriye dönük değiştirilmesi baz yıl konusudur ve bu işin kapsamı dışında kalmalı; kapsam dışı olduğu açıkça yazılmalı → D-9 |
| IK-32 | uygun | DESNZ düzeltmesi bir yayıncı hatası düzeltmesidir; eski sabitin korunması izlenebilirlik için doğru. Etkilenen kayıtların görünür olması gerekir → D-8 |
| IK-33 | eksik | Satır alanlarına `Scope`, GWP temeli ve birim katsayısı eklenmeli (D-2, D-4, D-5); "önemli değişiklikler" notu (D-9) |
| IK-37 | uygun | Bir yeniden hesaplama işinin yarısı eski, yarısı yeni faktörle çalışmamalı |
| IK-38 | düzeltilmeli | Atıfta sabit "GWP AR5" ifadesi Material use, Bioenergy, WTT bioenergy (AR4) ve Hotel stay (karışık) için yanlış → D-4 |
| IK-39 | uygun | Kayıtlı ve muhtemelen raporlanmış rakamların sessizce değişmemesi GHG Protokolü tutarlılık ilkesi ve denetim izi için doğru |
| IK-40 | eksik | Şirketlerin yeni faktörden haberdar olmaması, aynı yılın kayıtlarının iki farklı faktör setiyle kalmasına yol açar → D-8 (S-5) |
| IK-42–IK-44 | uygun | Faktörler global; şirket veri kilidi faktör tablosunu etkilemez |
| KK-1–KK-16, KK-18 | uygun | Test edilebilir ve IK'lerle tutarlı. KK-18'e `Outside of Scopes` eklenmeli (D-6) |
| KK-17 | düzeltilmeli | Olumsuz durum eksik: UK elektrik grubunun ülkesiz ya da Türkiye step4'üne eşlenememesi → D-1 |
| KK-19, KK-20 | eksik | DEFRA dışındaki veritabanında (ör. `ETKB_2021` UK elektrik, `WTT_DEFRA`) GWP'nin yeniden uygulanmadığını gösteren bir KK yok → D-3 |
| KK-21 | düzeltilmeli | Yalnız yan yana gösterim yetmez; birim uyumsuzluğu çözülmeden eşleme onaylanamamalı → D-2 |
| KK-22 | uygun | |
| KK-23 | düzeltilmeli | D-7'ye göre değişmeli |
| KK-24 | uygun | |
| KK-25 | düzeltilmeli | Atıf kalıbı D-4'e göre değişmeli |
| KK-26–KK-36, KK-38–KK-41 | uygun | |
| KK-37 | uygun | D-8'deki bildirim KK'si ayrıca eklenmeli |

## Zorunlu düzeltmeler
Kritik olanlar **D-1, D-2, D-3**: üçü de yanlış hesaba (yanlış ülke faktörü, 1000 kat hata, çift GWP) yol açar ve
onaylı bir partide sessizce tüm şirketlere yayılır.

- **D-1 (kritik) — UK'ye özgü faktörler yalnız UK'ye uygulanır.** Analize şu kural eklenmeli: `Level 1` değeri
  `UK electricity`, `Transmission and distribution`, `WTT- UK electricity`, `UK electricity for EVs`,
  `UK electricity T&D for EVs` ve `Managed assets- electricity` olan DESNZ grupları yalnız ülkesi Birleşik Krallık olan
  bir step4 + ülke hedefine eşlenebilir. Ülkesiz bir step4'e ya da başka ülkeli bir sabite eşleme isteği reddedilir.
  `WTT_DEFRA` altındaki ülke bazlı WTT elektrik sabitlerinden (12 adet) UK dışındakiler "DESNZ ile güncellenmez"
  olarak kalır: DESNZ 2016'dan beri yurt dışı elektrik ve yurt dışı WTT faktörü yayımlamıyor (Metodoloji 10.1–10.8).
  `Heat and steam` ve `WTT- heat and steam` UK ortalamasıdır. Ülkesiz step4'e eşlenmesi bugünkü uygulamayı sürdürür,
  bu yüzden engellenmez, ama eşleme ekranında "UK ortalaması, konum bazlı Kapsam 2 için vekil değer" uyarısı taşır.
  Gerekçe: Kapsam 2 Rehberi'nde konum bazlı faktör tüketimin olduğu şebekenin faktörüdür. DESNZ 1.4 ve 3.1'e göre bu
  faktörler UK operasyonları içindir. UK elektriği yanlışlıkla ülkesiz bir step4'e bağlanırsa Türkiye tesislerinin
  Kapsam 2'si UK şebekesiyle (2026'da 0,131 kg CO2e/kWh; Türkiye şebekesinin yaklaşık üçte biri — oran
  **doğrulanmalı**) hesaplanır ve ciddi eksik raporlama olur.
  → etkilediği: IK-12, IK-19, KK-17 (olumsuz durum KK'si eklenmeli: "UK elektrik grubu ülkesiz ya da Türkiye ülkeli
  bir step4'e eşlenmek istendiğinde istek hata ile reddedilir").

- **D-2 (kritik) — Birim ölçeği eşlemede çözülür; çözülmeden eşleme onaylanamaz.** IK-22'deki "birim farkı step4'ün
  mevcut çarpanıyla karşılanır" varsayımı her step4 için doğru değil: analist 6 sabitin DESNZ değerinin ×1000 / ÷1000
  katı olarak saklandığını buldu. Bu step4'lere ham DESNZ değeri yazılırsa emisyon 1000 kat düşer ya da artar. Eşiği
  aşma işareti (IK-26) bunu yakalar ama onayı engellemez. Kural önerisi:
  1. Eşleme kaydı bir **birim katsayısı** taşır (varsayılan 1). DESNZ `UOM` ile step4 birimi farklıysa (ör. `kg` ↔ `ton`,
     `tonne.km` ↔ `kg.km`) katsayı ROOT tarafından açıkça girilir ve gerekçesi saklanır. Yazılan değer
     DESNZ değeri × katsayıdır. Katsayı ve DESNZ'nin ham değeri sabitin denetim izinde görünür.
  2. Mevcut sabit ile yeni değer arasındaki oran 10'un kuvvetine yakınsa (ör. 0,0009–0,0011, 900–1100) satır
     "olası birim hatası" olarak işaretlenir. Bu işaret, %20 eşiğinden farklı olarak, satır düzeyinde açık ROOT teyidi
     olmadan partinin onaylanmasını engeller.
  3. Bilinen 6 sabit ilk uygulamadan önce bu kurala göre çözülür.
  S-9'daki "eşleme reddedilsin, step4 güncellenmez kalsın" önerisine katılmıyoruz: bu yol o kalemleri her yıl eskiyen
  faktörle bırakır (zamansal temsil kaybı, Kapsam 3 Teknik Rehberi veri kalitesi).
  Dayanak: ISO 14064-1 md. 8 (kalite yönetimi, birim tutarlılığı kontrolü); GHG Protokolü doğruluk ilkesi.
  → etkilediği: IK-22, IK-26, IK-33, KK-21 (KK eklenmeli: "UOM `tonnes`, step4 birimi `kg` iken katsayı girilmeden
  eşleme onaylanamaz; katsayı 0,001 girilince yeni sabit DESNZ değeri × 0,001 olur ve denetim izinde ham değer
  ile katsayı görünür").

- **D-3 (kritik) — DESNZ gaz değerlerine hiçbir veritabanında GWP yeniden uygulanmaz.** Flat file'da gaz satırlarının
  birimi açıkça `kg CO2e of CH4 per unit` ve `kg CO2e of N2O per unit`: GWP (AR5) zaten uygulanmış. Bugün çift GWP'yi
  önleyen tek kural `DEFRA` veritabanı istisnası. Ama IK-19 eşlemeyi veritabanından bağımsız kılıyor (`ETKB_2021`
  UK elektrik, `WTT_DEFRA`), ve `WTT_DEFRA` için bu istisna yok. Analize şu kural açıkça yazılmalı: "DESNZ'den yazılan
  her sabit `kg CO2e` toplamını taşır; toplam her zaman bu değerden gelir; sabitin gaz alanları CO2e cinsindendir ve
  hangi veritabanında olursa olsun GWP ile çarpılmaz." Mevcut sabit "yalnız CO2 + CH4 + N2O" biçimindeyse (V2'de 2.057
  adet) yeni sabite CO2e toplamı da eklenir (IK-21 bunu söylüyor; hesap yolunun buna uyduğu geliştirme sırasında
  **doğrulanmalı**). Bu kural yazılmazsa `WTT_DEFRA` ya da `ETKB_2021` altındaki gaz ayrımlı bir sabitte CH4 payı
  27 kez, N2O payı 273 kez fazla sayılır.
  Dayanak: GHG Protokolü (`ofis/bilgi/ghg-protokolu.md` 2.5: "çifte GWP uygulanmadı"); DESNZ Metodoloji 1.9.
  → etkilediği: IK-19, IK-21, KK-19, KK-20 (KK eklenmeli: "`ETKB_2021` altındaki UK elektrik step4'ü (ülke=UK) ve
  `WTT_DEFRA` altındaki gaz ayrımlı bir step4 için 2026 partisi uygulandıktan sonra yapılan hesapta toplam, aktivite ×
  DESNZ `kg CO2e` değeri × birim katsayısına eşittir; kaydın gaz kırılımı GWP ile çarpılmış değer göstermez").

- **D-4 — GWP temeli kalem bazında doğru kaydedilir; atıftaki sabit "GWP AR5" ifadesi kaldırılır.** DESNZ 2026
  Metodoloji Tablo 1'e göre çoğu kalem AR5 temelli. Ama **Material use, Bioenergy ve WTT- bioenergy AR4**, **Hotel
  stay karışık** (AR4/AR5; otellerin bildirimine göre), soğutucu akışkanların bir kısmı AR6. Sistemin kullandığı ≈390
  grubun 69'u Material use, 37'si Hotel stay; yani atıf bu kalemlerde yanlış GWP beyan eder. İstenen:
  1. Her yeni sabit, GWP temelini atıf metninin yanında yapılandırılmış bir alan olarak taşır (AR4 / AR5 / karışık / AR6).
     Değer `Level 1` → GWP temeli tablosundan gelir. Tablo DESNZ Tablo 1'den kurulur ve her yıl partiyle birlikte ROOT
     tarafından gözden geçirilir.
  2. IK-38 kalıbının sonundaki "GWP AR5" bu alandan üretilir (ör. "GWP: IPCC AR4 (DESNZ yöntemi)").
  3. Doğrulama Excel'inde (`Iso14064VerificationExcelUtils`) satır bazında faktörün kaynağı ve GWP temeli
     izlenebilmelidir. Atıf metninin bugün o Excel'e çıkıp çıkmadığı **doğrulanmalı**; çıkmıyorsa bu işe eklenmeli.
  Dayanak: ISO 14064-1 md. 9.3.1 (GWP kaynağının açıklanması); TSRS 2 / IFRS S2 B21–B22 ve ölçüm girdilerinin
  açıklanması (en güncel IPCC GWP'si kullanılmıyorsa bunun bilinmesi gerekir).
  → etkilediği: IK-25, IK-38, KK-25.

- **D-5 — DESNZ `Scope` sütunu eşlemede görünür ve tutarlılığı denetlenir.** Eşleme ve önizleme satırlarına DESNZ
  `Scope` değeri eklenmeli. Bir step4'ün sistem kategorisinin kapsamı (Kapsam 1/2/3, ISO kategori 1–6) ile DESNZ
  `Scope` farklıysa eşleme ekranında uyarı çıkar. Örnek: DESNZ'de `Passenger vehicles` ve `Delivery vehicles` Kapsam 1
  (kendi filo), `Business travel- land` ve `Freighting goods` Kapsam 3. Değerler çoğu zaman aynı olduğundan uyarı
  engelleyici değildir, ama izlenebilirlik için Kapsam 3 step4'lerinin DESNZ'nin Kapsam 3 başlığına bağlanması
  tercih edilir (S-4 tablosu). WTT gruplarının yalnız WTT step4'lerine (Kapsam 3 Kat. 3 / ISO Kategori 4 ya da 3)
  bağlanması ise zorunludur: yanma faktörünün WTT step4'üne bağlanması Kapsam 1 ile çift sayım demektir.
  Dayanak: GHG Protokolü Kapsam 3 Standardı Kat. 3 (Kapsam 1–2 ile çift sayım yasağı); ISO 14064-1 kategori eşlemesi.
  → etkilediği: IK-12, IK-15, IK-33, KK-13, KK-21.

- **D-6 — `Outside of Scopes` satırları kapsam içi step4'lere eşlenemez.** DESNZ'nin `Outside of Scopes` başlığı
  (2026'da 58 satır) biyokütle ve biyoyakıt yanmasının biyojenik CO2'sidir. GHG Protokolü ve ISO 14064-1 biyojenik CO2'nin
  kapsamların dışında, ayrı raporlanmasını ister. Bu satırlar normal bir step4'e eşlenirse biyojenik CO2 Kapsam 1/3
  toplamına girer. IK-20'deki dışlamaya `Scope = Outside of Scopes` eklenmeli. Sistemde biyojenik CO2 için ayrı bir
  step4 / alan varsa (ör. `BIOMASS_EMISSION`) yalnız oraya eşlenebilir; bu düğümün biyojenik CO2'yi ayrı tuttuğu
  **doğrulanmalı**. Tutmuyorsa dışlanır.
  → etkilediği: IK-20, KK-18.

- **D-7 — DESNZ'de `0` değeri "veri yok" kuşkusu taşır; varsayılan olarak uygulanmaz.** 2026 v1.2 "Front page" notu,
  v1'de veri olmayan bazı faktörlerin (bazı hibrit/CNG/LPG araç WTT'leri, bazı ülkelerin otel konaklaması) boş yerine
  `0` yazıldığını söylüyor. `0` faktör yazılırsa ilgili faaliyetin emisyonu sıfır görünür (eksiksizlik ilkesi ihlali).
  Kural önerisi: önceki sabiti sıfırdan farklı olan bir grupta yeni değer `0` gelirse satır varsayılan olarak "veri
  yok" (IK-23) gibi ele alınır. `0` ancak ROOT satır düzeyinde gerekçe yazarak teyit ederse yazılır. Önceki sabit de
  `0` ise `0` uyarıyla yazılabilir.
  Dayanak: GHG Protokolü eksiksizlik ve doğruluk ilkeleri; ISO 14064-1 md. 8.
  → etkilediği: IK-24, KK-23.

- **D-8 — Uygulamadan sonra etkilenen şirketler bilgilendirilir ve etkilenen kayıtlar görünür olur (S-5'in ilk
  yarısı).** DESNZ 1.10'a göre Y seti Y yılı faaliyeti içindir. Ama set Haziran'da yayımlanıyor; o güne kadar girilen
  Y kayıtları Y-1 faktörüyle kalıyor (IK-39). Şirket bundan haberdar olmazsa aynı yılın aynı faaliyeti iki farklı
  faktör setiyle raporlanır. Bu, GHG Protokolü tutarlılık ilkesine aykırıdır ve denetçinin ilk bulacağı
  tutarsızlıklardan biridir. Düzeltme partisi (IK-32) de aynı durumdadır: v1 değerleriyle hesaplanmış kayıtlar yayıncının
  düzelttiği bir hatayı taşır (TSRS 1 önceki dönem hatası mantığı). İstenen:
  1. Yıllık ya da düzeltme partisi uygulandığında, güncellenen step4'leri Y döneminde kullanan kaydı olan şirketlerin
     yöneticilerine (`ADMIN_ROLES`) uygulama içi bildirim gider: hangi DESNZ yılı/sürümü, hangi kategoriler.
  2. Şirket tarafında şirket-yıl bazında "eski faktörle hesaplanmış kayıt" sayısı görülebilir (ör. yeniden hesaplama
     ekranında). Kayıtlar kendiliğinden değişmez; karar şirketindir.
  ROOT'un toplu yeniden hesaplaması zorunlu değildir (Ö-4).
  → etkilediği: IK-32, IK-39, IK-40, KK-30, KK-37 (KK eklenmeli: "2026 partisi uygulandığında, 2026 döneminde
  güncellenen bir step4'ü kullanan kaydı olan şirketin yöneticisine bildirim düşer; kaydı olmayan şirkete düşmez").

- **D-9 — Yöntem değişikliği ve baz yıl etkisi kayıt altına alınır; geçmiş yıl düzeltmesinin kapsam dışı olduğu
  açıkça yazılır.** DESNZ yıllık güncellemelerinin bir kısmı gerçek değişimdir (filo, yakıt karışımı), bir kısmı yöntem
  değişikliğidir. Örnek: 2026'da UK elektrik faktörünün hesap yöntemi değişti, −%26 düşüşün bir kısmı buradan
  geliyor (Metodoloji 1.13); atıkta "Incineration" → "Combustion". GHG Protokolü Kurumsal Standardı (Bölüm 5) ve
  ISO 14064-1 (md. 6.4) yöntem ya da faktör iyileştirmesinin baz yılda önemli bir etkisi varsa baz yılın yeniden
  hesaplanmasını ister. Gerçek değişimi yansıtan yıllık faktör güncellemesi ise baz yılı yeniden hesaplamayı
  gerektirmez (**doğrulanmalı**: Kapsam 2 Rehberi'nin ilgili bölümü). DESNZ bu amaçla elektrik ve ısı-buhar için
  geriye dönük tutarlı bir zaman serisi de yayımlıyor (Metodoloji 3.22, Ek 2). Analizde istenen:
  1. Parti, DESNZ'nin o yılki "önemli değişiklikler" özetini (metodoloji raporu bölüm 1.13 ve kalem bölümlerinin
     "Summary of changes" kısımları) ve bağlantısını taşır. Önizlemede gösterilir, onaylanan partiyle saklanır. Bu
     alan ROOT'un girdiği kısa bir metin olabilir; otomatik çıkarım beklenmiyor.
  2. Analize "Geçmiş yıl sabitlerinin yöntem değişikliğine göre düzeltilmesi ve baz yılın yeniden hesaplanması bu
     işin kapsamı dışındadır" maddesi eklenir. Bugün baz yıl dönemleri yine o yılın sabitini seçeceği için yeni yöntem
     baz yıla yansımaz. Kurumların baz yıl politikası (önemlilik eşiği) için bu bilgi gerekir.
  3. ISO doğrulama Excel'indeki "baz yılın güncel faktörlerle yeniden hesabı" sayfasının hangi sabiti seçtiği (dönem
     sabiti mi, en güncel sabit mi) **doğrulanmalı**. Bu işten sonra davranışı değişiyorsa analize yazılmalı.
  → etkilediği: IK-27, IK-31, IK-33, Veri etkisi / Hesaplama etkisi bölümü.

## Öneriler (zorunlu değil)
- **Ö-1 — Faktör yaşı göstergesi.** Sabitin detayında ve doğrulama Excel'inde "bu sabit hangi DESNZ yılından" ve
  hesaplanan dönem yılından farkı gösterilsin. Şu durumlar görünür olur: eşlenmemiş ya da "güncellenmez" step4'lerin
  eskiyen faktörleri (IK-17), boş gelen değer nedeniyle açık kalan Y-1 sabiti (IK-23), 2025'e taşınmış 2021/2023
  değerleri. Denetçi açısından en değerli tek göstergedir (Kapsam 3 Teknik Rehberi zamansal temsil).
- **Ö-2 — Gaz kırılımını tercih et.** DESNZ'nin gaz kırılımı verdiği grupta mevcut sabit yalnız CO2e olsa bile gaz
  alanları da yazılabilir (toplam yine CO2e'den gelir, D-3). Böylece ileride AR6 ile yeniden toplama ya da ISO
  14064-1'in gaz bazında raporlama beklentisi için veri hazır olur. IK-21'in "aynı biçim" kuralı korunacaksa bu öneri
  ertelenebilir.
- **Ö-3 — GWP snapshot'ının DESNZ satırlarında düzeltilmesi (ayrı iş).** DESNZ faktörüyle hesaplanan kayıtlarda
  `gwp_ch4/gwp_n2o` snapshot'ı 27/273 gösteriyor, ama faktörün içindeki GWP AR5/AR4. Rapor ve Excel'de bu satırlar için
  "GWP faktöre gömülü (D-4'teki temel)" gösterilmeli. Rapor varsayılan metni ("IPCC AR6") DESNZ kaynaklı faktör
  kullanıldığında bu istisnayı açıklamalı. Kayıtlı veriye dokunduğu için bu işin dışında tutulması uygun.
- **Ö-4 — ROOT'un toplu yeniden hesaplama talebi (ayrı iş, S-5'in ikinci yarısı).** Kayıtlı rakamları değiştirmek
  şirketin kararıdır (onay akışı, veri kilidi, yayımlanmış rapor). Bu yüzden zorunlu değil. İleride ROOT'un şirket adına
  talep açması değil, şirketlere "toplu talep oluştur" kısayolu sunulması daha uygun olur.
- **Ö-5 — Mali yılı takvim yılından farklı şirketler (ayrı iş).** DESNZ 1.10'a göre dönemin "çoğu" hangi yıla
  düşüyorsa o yılın seti kullanılır. Sistem ay bazında seçtiği için Nisan–Mart mali yılı iki setle hesaplanır. Bu
  daha hassas ve savunulabilir bir yöntemdir, ama rapor metninde açıklanmalı. Şirket ayarı olarak "mali yıl için tek
  set" seçeneği ayrı iş olarak değerlendirilebilir.
- **Ö-6 — Eşik aşımında toplu teyit.** %20 eşiğini aşan satırlar için onay ekranında satır satır değil, tek bir
  "N satır eşiği aşıyor, inceledim" teyidi istenebilir. Satır düzeyinde teyit yalnız D-2 (olası birim hatası) ve D-7
  (`0` değeri) için.
- **Ö-7 — Kullanım rehberi ve metodoloji bağlantıları.** Partiyle birlikte aynı yayın sayfasındaki metodoloji
  raporunun ve full set'in ("Introduction" sayfası kullanım rehberidir, Metodoloji 1.12) adresleri de saklansın.
  Denetçi ilk bunları ister.
- **Ö-8 — Saklama süresi.** Parti dosyaları, eşleme geçmişi ve onay kayıtları silinmemeli (soft-delete dahil
  süresiz). Baz yıl ve doğrulama için geçmiş yılların kanıtı gerekir (ISO 14064-1 md. 8 kayıt saklama).
- **Ö-9 — Coğrafi temsil notu.** DESNZ araç, yük taşımacılığı, ev ofisi ve elektrikli araç faktörleri UK filosu
  ve UK şebekesine dayanır. Türkiye'deki faaliyet için vekil değerdir. Eşleme kaydına "coğrafi temsil: UK" bilgisi
  eklenirse ileride belirsizlik ve veri kalitesi (pedigri) modülü bunu kullanabilir.

## Hesaplama ve raporlama notları
- **AR5 → AR6 yeniden toplamanın etkisi önemsiz (2026 flat file üzerinde hesaplandı).** Gaz kırılımı olan 1.268 DESNZ
  grubunda CO2e = CO2 + CH4 × 27/28 + N2O × 273/265 ile yeniden toplanınca fark en az −%0,27, medyan +%0,02, en çok
  +%0,09 çıkıyor (fosil CH4 için 29,8 kullanılsa da büyüklük aynı mertebede kalır). Etkinin belirgin olabileceği CH4
  ağırlıklı kalemler (atık depolama, otel) DESNZ'de yalnız CO2e olarak veriliyor ve yeniden toplanamıyor. Saf CH4
  kaleminde fark en çok ≈ −%3,6 olurdu. Bu nedenle S-3'te DESNZ CO2e'nin aynen kullanılmasını öneriyoruz.
- **WTT 2025 eksikliğinin sayısal etkisi yok.** 2024 ve 2025 flat file'larında `WTT- fuels`, `WTT- pass vehs &
  travel- land`, `WTT- delivery vehs & freight`, `WTT- business travel- air/sea`, `WTT- heat and steam` ve
  `WTT- UK electricity` gruplarının değerlerinin tamamı aynı. DESNZ bu kalemleri 2023/2024 yayınından sabit tutuyor
  (Metodoloji 1.17–1.18). Yalnız `WTT- bioenergy` 2025'te değişmiş (51 satırın 37'si). Eksiklik bu yüzden yalnız atıf ve
  izlenebilirlik sorunudur. 2025 raporlarının rakamını değiştirmez (WTT biyoenerji kullanan step4'ler hariç;
  kullanılıp kullanılmadığı **doğrulanmalı**).
- **"Defra 2023" atıfları kısmen doğru köken bilgisidir.** DESNZ otel konaklamasını 2022 yayınından, WTT yakıtlarını
  2023 yayınından sabit tutuyor (Metodoloji 1.18–1.19). Değer aynıysa denetçi iki yayında da bulabildiği için
  izlenebilirlik bozulmaz. Asıl sorun, değeri DESNZ 2025'tekinden farklı olan kayıtlardır (analistin "aday yok"
  bulduğu 20 sabit: otel 2021, malzeme 2023). Bunlar 2025 raporlarında DESNZ 2025'ten sapma yaratır.
- **Isı-buhar 2025 hatası Kapsam 2'dir ve bilinen bir hatadır.** Toplamı ≈%1 fazla gösteriyor ve gaz kırılımında CO2'yi
  yanlış veriyor. Tek başına tipik %5 önemlilik eşiğinin altında, ama bilinen hatanın düzeltilmemesi ISO 14064-1 md. 8
  (düzeltici faaliyet) açısından bulgu olur. DESNZ ısı-buhar değerleri 2025 → 2026 aynı olduğundan 2026 partisi ileriye
  dönük doğru değeri yazar; 2025 kayıtları hatalı kalır.
- **Açık uçlu bitiş tarihleri (2030/2050/2100) raporu etkilemez.** Hesap sonucunu değiştirmez; IK-29/IK-30 yeni
  kayıtlarda tutarlılığı sağlıyor. 2030'da 2025 sabitlerinin bitişi gelince en son sabite geri dönüş devreye girer;
  bu, eşlenmemiş step4'ler için ayrıca izlenmeli (Ö-1).
- **Belirsizlik:** DESNZ faktör başına sayısal belirsizlik vermiyor. Step4'ün mevcut faktör belirsizliği varsayılanı
  korunur. Yeni sabit eklendiğinde belirsizlik değerinin taşınması (boş kalmaması) geliştirmede **doğrulanmalı**.
- **Kapsam ve kategori:** Aktarılan faktörlerin çoğu Kapsam 3 (ISO Kategori 3 ve 4). UK elektrik Kapsam 2'dir ve
  yalnız UK tesisleri için kullanılır (D-1). T&D ve tüm WTT'ler Kapsam 3 Kat. 3'tür.
- **Raporlama dönemi:** Y seti Y-01-01'den itibaren aylık dönem bazında seçilir (DESNZ 1.10 ile uyumlu). Haziran
  öncesi Y kayıtlarının Y-1 faktörüyle kalması D-8 ile görünür kılınır.

## Açık sorulara İş Birimi görüşü
- **S-1 (sıklık):** Standart açısından nötr. Haftalık kontrol, Haziran–Ağustos günlük uygun. Düzeltmeler yalnız
  yaz aylarında gelmeyebilir; haftalık kontrol yıl boyu sürmeli.
- **S-2 (dönem başlangıcı):** Y-01-01 doğru (DESNZ 1.10). Ocak–Haziran boşluğu sistemin değil yayın takviminin
  sonucudur; çözümü D-8'deki bildirim ve şirketin yeniden hesaplamasıdır. Mali yılı farklı şirketler için ayrı kural
  bu işte gerekmez (Ö-5).
- **S-3 (GWP):** DESNZ CO2e aynen kullanılsın (IK-25 korunur); gaz ayrımlı step4'lerde AR6 ile yeniden toplama
  yapılmasın. Gerekçeler:
  1. Etki önemsiz (−%0,27 … +%0,09; notlara bakınız).
  2. Yalnız CO2e verilen kalemler yeniden toplanamaz; gaz ayrımlı kalemler AR6'ya çevrilirse sistemde aynı veritabanından
     gelen faktörlerin bir kısmı AR6, bir kısmı AR5/AR4 olur. Bu, bugünkü durumdan daha zor açıklanır.
  3. AR4 temelli kalemler (Material use, Bioenergy) farklı bölenle çözülmek zorunda kalır; hata riski yüksek.
  TSRS 2 / IFRS S2 B21 en güncel IPCC GWP'sini istediğinden tam uyum ancak açıklamayla sağlanır. Bunun için D-4
  (yapılandırılmış GWP temeli ve doğru atıf) zorunlu, Ö-3 (snapshot ve rapor metni) ayrı iş. DEFRA kayıtlarının
  snapshot'ında 27/273 görünmesi bugünkü hâliyle **kabul edilebilir değil**: denetçiye yanlış GWP beyan eder. Ama bu
  kayıtlı veriye dokunduğu için bu işi büyütmemeli; Ö-3 olarak ayrı iş açılmalı. Aralık 2025 IFRS S2 değişikliği
  (yetki alanı GWP muafiyeti) yalnız düzenleyici başka GWP zorunlu kıldığında geçerlidir. DESNZ'yi kullanan
  Türk şirketleri için geçerli değildir (KGK'nın aktarımı **doğrulanmalı**).
- **S-4 (kategori → `Level 1` öncelikleri):** Kural tablosu İş Birimi'nindir. Öneri (Kapsam 3 step4'leri DESNZ'nin
  Kapsam 3 başlığına bağlanır; değer aynı olsa da Kapsam 1 başlıkları `Passenger vehicles`, `Delivery vehicles`,
  `Managed assets- vehicles` ikinci tercihtir):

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
  | Isı-buhar (Kapsam 2) | `Heat and steam` (UK ortalaması uyarısıyla, D-1) | `WTT- heat and steam` |
  | Elektrik (yalnız ülke = UK) | `UK electricity`; T&D: `Transmission and distribution` | `WTT- UK electricity` |
  | Yakıt / biyoenerji WTT'si | — | `WTT- fuels` / `WTT- bioenergy` |

  `Level 1` adları 2026 flat file'dan alındı. Tablo ROOT tarafından yönetilebilir bir ayar olmalı; yeni kategori
  eklendiğinde İş Birimi'ne sorulmalı.
- **S-5 (şirket bildirimi / toplu yeniden hesaplama):** Bildirim **evet, zorunlu** (D-8). Toplu ROOT yeniden hesaplaması
  **bu işte hayır** (Ö-4, ayrı iş).
- **S-6 (çok ortamlı kurulum):** Önerine katılıyoruz: onaylı eşleme ürünle dağıtılsın, parti ve onay ortamda yerel
  kalsın. Gerekçe: aynı faaliyetin SaaS ve müşteri kurulumunda farklı faktörle hesaplanması karşılaştırılabilirliği
  bozar. Ek koşul: ortamlar aynı DESNZ yılı/sürümünü uyguladığında atıf metni (D-4 dahil) birebir aynı olmalı.
- **S-7 (bekleyen partiye yeni sürüm gelmesi):** Eski parti "yerine yenisi geldi" olsun ve onaylanamasın. DESNZ
  düzeltmesi yayıncı hatası düzeltmesidir; bilinen hatalı sürümün uygulanmasına izin vermek için bir gerekçe yok.
- **S-8 (mevcut veri kalitesi bulguları):** Ayrı iş(ler), şu ayrımla:
  - Bu işin içinde, ilk uygulamadan önce: **×1000 / ÷1000 katı 6 sabit** (D-2'ye bağlı). Çözülmeden uygulama yapılırsa
    hata 2026'ya taşınır.
  - Ayrı hızlı yol hata işi, **yüksek öncelik**: **ısı-buhar 2025 CO2 alanı** (Kapsam 2, ≈%1 fazla, gaz kırılımı
    yanlış) ve DESNZ 2025'ten **sayısal olarak sapan 20 sabit** (otel 2021, malzeme 2023). 2025 raporlama dönemi
    sürdüğü için bu kayıtları kullanan şirketlere ayrıca bilgi verilmeli. Bu 20 step4 ilk eşlemede "aday yok"
    listesine düşecek; ROOT elle eşlemezse sonraki yıllarda da güncellenmez (IK-17). İlk kurulumda elle eşlenmeleri
    önerilir.
  - Ayrı iş, **düşük öncelik**: dört gazı aynı olan 6 WTT sabiti (CO2e varsa toplam etkilenmez; yalnız gaz kırılımı),
    atıf metni düzeltmeleri, WTT 2025 setinin eksikliği (sayısal etkisi yok, notlara bakınız).
  - **İş gerekmez**: açık uçlu bitiş tarihlerinin karışıklığı (raporu etkilemez; IK-29/30 yeni kayıtları düzeltiyor).
- **S-9 (birim uyumsuzluğu):** Eşleme düzeyinde katsayı tanımlanabilsin, gerekçesi ve ham değer saklansın; katsayı
  çözülmeden eşleme onaylanamasın (D-2). Reddetme önerisine katılmıyoruz.
- **S-10 (eşik):** Tek ve global %20 yeterli; kategori bazında eşik gerekmez. DESNZ'nin kendisi yöntem değişikliklerini
  yıl bazında duyuruyor (D-9). Eşiği aşan satırlar için toplu teyit yeterli (Ö-6). Satır düzeyinde teyit yalnız olası
  birim hatası ve `0` değeri için (D-2, D-7).

### S-11 — Gaz kırılımı kayıtta kalsın mı?
**Görüş: (a), iki koşulla.** Toplam DESNZ CO2e'den gelir (D-3). Kırılım DESNZ gaz değerlerinden GWP'siz yazılır.

Gerekçe:
- **GHG Protokolü:** Kurumsal Standart'ın zorunlu rapor içeriği Kapsam 1 ve Kapsam 2 için gazları ayrı ayrı ister
  (Bölüm 9 — madde **doğrulanmalı**). DESNZ'den beslenen step4'lerin bir kısmı Kapsam 2'dir: ısı-buhar ve ülke=UK
  elektrik. (b) seçilirse bu satırlarda zorunlu kırılım 2026'dan itibaren kaybolur.
- **ISO 14064-1:** md. 9.3.1 gaz bazında nicelleştirmeyi kesin olarak doğrudan emisyonlar (Kategori 1) için ister;
  dolaylı kategoriler için bu beklenti daha zayıf (madde **doğrulanmalı**). Kapsam 3 / Kategori 3–4 için kırılım
  zorunlu olmasa da 2025 kayıtlarında kırılım varken 2026'da yoksa aynı rapordaki iki yıl birbiriyle
  karşılaştırılamaz. Bu, tutarlılık ilkesi açısından denetçi bulgusudur.
- **TSRS 2 / IFRS S2:** Yalnız CO2e toplamı (yedi gazın toplamı) istenir; gaz kırılımı istenmez. Bu açıdan üç seçenek
  de uygundur; karar GHG Protokolü ve ISO'ya göre verilir.
- **(c) önerilmez:** Toplamın CO2e'den gelmesi veritabanına göre iki farklı kurala bağlanır. `DEFRA` istisnası bir gün
  değişirse çift GWP riski geri gelir. D-3'ün amacı veritabanından bağımsız tek bir değişmez kural koymaktır.
  Ayrıca KK-49 (her DESNZ sabiti CO2e taşır) zaten kabul edildi.
- **(b) önerilmez:** Toplam doğru kalır, ama yukarıdaki iki standart açısından geriye gidilir. Ayrıca Ö-2 ve ileride
  AR6 ile yeniden toplama seçeneği için gereken veri kaybolur.

Koşullar:
1. **(a) yalnız gaz değerleri CO2e cinsinden olan sabitlere uygulanır.** Bunlar DESNZ kaynaklı sabitlerdir: kaynak
   bilgisi IK-43'te, GWP temeli D-4'te tutuluyor. Başka veritabanlarında hem CO2e hem gaz taşıyan sabitlerin
   (V2'de 2.068 adet) gaz değerleri kütle cinsinden (kg CH4, kg N2O) olabilir. Bu sabitlerde hesap yolu bu işte
   değişmemeli; değişirse kayda kütle ile CO2e karışık yazılır.
2. **Kayıttaki gaz alanlarının birimi bellidir: "gazın CO2e katkısı".** Raporlar ve doğrulama Excel'i bu alanlara
   sistem GWP'sini (27/273) bir daha uygulamaz. Gaz kütlesi (t CH4, t N2O) gösterilecekse değer, sistem GWP'sine değil
   faktörün kendi GWP temeline bölünür: AR5 için CH4 28, N2O 265; AR4 için 25 ve 298. Bugün raporların gaz
   sütunlarını kütle olarak mı CO2e olarak mı okuduğu geliştirmede **doğrulanmalı**. Bugünkü `DEFRA` gaz ayrımlı
   kayıtlar zaten CO2e katkısı taşıdığı için davranış değişmiyorsa ek iş çıkmaz.

KK-50 bu koşullarla yeterli. Koşul 1 için bir olumsuz KK önerilir: "DESNZ kaynaklı olmayan, CO2e ve gaz taşıyan bir
sabitle yapılan hesapta kayıt bugünkü gibi yalnız toplamı taşır."

## Kaynaklar
- `ofis/bilgi/ghg-protokolu.md` (2.5 GWP, 2.6 baz yıl), `ofis/bilgi/iso14064.md` (md. 6.4, 8, 9.3.1), `ofis/bilgi/tsrs.md`
- `sustable-backend/.claude/rules/emission-calculator.md` (DEFRA GWP istisnası, GWP snapshot, yeniden hesaplama),
  `sustable-backend/.claude/rules/iso14064.md`
- DESNZ, *2026 Government greenhouse gas conversion factors for company reporting: Methodology paper* —
  https://assets.publishing.service.gov.uk/media/6a2940543b15d05a7ce3202e/2026-GHG-conversion-factors-methodology-report.pdf
  (md. 1.4, 1.9, 1.10, 1.13–1.20, Tablo 1, 3.1, 3.22, Ek 2, 10.1–10.8, 12)
- DESNZ flat file 2024 v1.1, 2025 v1, 2026 v1.2 ("Front page" düzeltme notu; `GHG/Unit` değerleri
  `kg CO2e of CH4/N2O per unit`). Karşılaştırmalar bu dosyalar üzerinde İş Birimi tarafından yapıldı.
- IFRS Vakfı, "ISSB issues targeted amendments to IFRS S2" (Aralık 2025) —
  https://www.ifrs.org/news-and-events/news/2025/12/issb-issues-targeted-amendments-ifrs-s2/
- GHG Protocol Corporate Standard — https://ghgprotocol.org/corporate-standard ; Scope 2 Guidance —
  https://ghgprotocol.org/scope-2-guidance ; Scope 3 Standard — https://ghgprotocol.org/corporate-value-chain-scope-3-standard

## Bilgi tabanı notu
- `ghg-protokolu.md` 2.5: "DEFRA CO2e faktörlerine gömülü GWP" maddesine şu eklenebilir: DESNZ çoğunlukla AR5
  (CH4 28, N2O 265) kullanır, ama Bioenergy, WTT bioenergy ve Material use AR4, Hotel stay karışık; gaz satırları
  `kg CO2e of <gaz>` cinsindendir (DESNZ 2026 Metodoloji 1.9, Tablo 1).
- `ghg-protokolu.md`'ye kısa bir "Faktör kaynakları — DESNZ" bölümü eklenebilir: Haziran yayını, yıl içi düzeltme
  sürümleri (v1.x), Y setinin "tamamı ya da çoğu Y'ye düşen faaliyet" için olması (1.10), yurt dışı elektrik faktörü
  verilmemesi (10.x), geriye dönük tutarlı elektrik zaman serisi (Ek 2).
- `tsrs.md`: IFRS S2 Aralık 2025 hedefli değişiklikleri (yetki alanı GWP muafiyeti dahil, 01.01.2027) not edilmeli.
  KGK'nın TSRS 2'ye aktarıp aktarmadığı **doğrulanmalı**.
