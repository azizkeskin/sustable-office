# 02 — İş Birimi İncelemesi: IS-202612032133 kategori3-tasima-parametreleri

Yazan: İş Birimi · İncelenen: `01-analiz.md` (taslak; 25 IK, 24 KK, 10 S)

Genel görüş: Analiz yöntem olarak sağlam. Yorum A (mevcut faktörler korunur, giriş biçimli kopya eklenir) standart
açısından doğru tercihtir: baz yıl ve önceki yıllar tutarlı kalır, geçmiş veride yeniden hesaplama gerekmez.
Eksikler üç yerde toplanıyor: (1) servis alanlarının tanımı yolcu-km üretecek biçimde kesinleşmemiş,
(2) kapsam sınırı ve çift sayım için kullanıcıya kural verilmemiş, (3) servis faktörünün dayandığı ortalama doluluk
varsayımı görünür değil. Ayrıca yerel referans veride analizde geçmeyen bir **"Özel > Servis"** faktörü bulundu
(aşağıda, "Analizde geçmeyen bulgu").

## İlgili standartlar
| Standart | Madde / bölüm | Neden ilgili |
|---|---|---|
| GHG Protokolü Kapsam 3 Standardı (2011) | Bölüm 5, Tablo 5.4 (kategori tanımları ve sınırları) | Kat. 4, 7 ve 9 yalnız raporlayan şirketin **sahip olmadığı ya da işletmediği** araçlardaki taşımayı kapsar. Şirketin kendi araçları Kapsam 1'dir. Kat. 4 şirketin ödediği taşımayı (giriş ve çıkış lojistiği), Kat. 9 ise şirketin ödemediği satış sonrası taşımayı kapsar |
| GHG Protokolü Kapsam 3 Teknik Rehberi (2013) | Bölüm 4 (Kat. 4) ve Bölüm 9 (Kat. 9), mesafe bazlı yöntem | Formül her taşıma ayağı için ayrı çarpımın toplamıdır: Σ(kütle (t) × ayak mesafesi (km) × taşıma türü faktörü (kg CO2e/t-km)). Alanları ayrı toplayıp sonra çarpmak bu formüle aykırıdır |
| GHG Protokolü Kapsam 3 Teknik Rehberi (2013) | Bölüm 7 (Kat. 7), mesafe bazlı ve ortalama veri yöntemi, karar ağacı | Mesafe ve taşıma türü biliniyorsa önerilen yol mesafe bazlı yöntemdir: Σ(çalışan/güzergâh bazında yolcu-km × türe özgü yolcu-km faktörü). Yakıt bazlı yöntem (servis firmasının yakıt verisi) daha da isabetlidir |
| GHG Protokolü Kurumsal Standart (2004) | Bölüm 1 (ilkeler: doğruluk, tutarlılık, şeffaflık), Bölüm 5 (baz yıl yeniden hesaplama, önemli hataların keşfi) | Excel toplama hatasının düzeltilmesi ve faktör varsayımlarının açıklanması |
| ISO 14064-1:2018 | md. 4 (ilkeler), md. 5.2 (raporlama sınırları; doğrudan/dolaylı ayrımı), Ek B (dolaylı emisyon kategorileri; Kategori 3 taşımacılık) | 3.1/3.2/3.3 Sustable'da ISO Kategori 3 alt kategorileridir; şirketin kontrolündeki araçlar Kategori 1'e girer. Madde numaraları **doğrulanmalı** (bilgi tabanındaki not geçerli) |
| ISO 14064-1:2018 | md. 6.2 (nicelleştirme yönteminin seçimi ve gerekçesi), md. 6.4 (baz yıl), md. 8 (kalite yönetimi), md. 9 (rapor içeriği: faktör kaynakları) | Faktör seçiminin gerekçesi, varsayımların rapora yazılması, veri kontrolü |
| DESNZ/DEFRA "Government GHG Conversion Factors for Company Reporting" | "Business travel – land" (Bus: Average local bus, yolcu-km) ve "Freighting goods" (t-km, araç-km), metodoloji belgesi | Faktörler İngiltere filosu ve İngiltere ortalama doluluk/yük oranlarına dayanır; yolcu-km faktörü ortalama doluluğu içinde taşır |

## Uyum değerlendirmesi
| Analiz öğesi | Değerlendirme | Gerekçe |
|---|---|---|
| IK-1, IK-2 | uygun | Yorum A ile geçmiş kayıtlar korunur. Yerel DB'de TON_X_KM faktörlerinin doluluk dallarında "%0 Dolu" yok; anlamsız (ton = 0) kopya riski görünmüyor |
| IK-3, IK-4 | düzeltilmeli | Formül doğru (t × km = t-km) ama "ton" ve "km" alanlarının ne olduğu tanımlanmamış → D-2 |
| IK-5, IK-6 | uygun | Faktör, yıl, ülke ve referansın birebir kopyası ile WTT bağı doğru. Taşıma WTT'si GHG Protokolü'nde Kat. 4/9'un isteğe bağlı yaşam döngüsü payıdır; Sustable'da ISO Kategori 3'te durması tutarlı |
| IK-7 | düzeltilmeli | Ad seçimi talebe uygun ama faktörün aslında DEFRA "Average local bus" (ortalama doluluklu yolcu-km) olduğu görünmüyor → D-5; mevcut "Özel > Servis" ile karışma riski → D-6 |
| IK-8, IK-9 | düzeltilmeli | Dört alanın çarpımı ancak alanlar belirli biçimde tanımlanırsa yolcu-km verir (S-3) → D-3 |
| IK-10 | uygun | Faktör değeri değişmeden kopyalanır; uygunluk notu D-5 ve Ö-2'de |
| IK-11, IK-12, IK-13 | uygun | Baz yıl tutarlılığı korunur (Kurumsal Standart Bölüm 5, ISO md. 6.4) |
| IK-14, IK-15 | düzeltilmeli | Step4 adı hem seçim listesinde ayırt edici ad hem doğrulama Excel'inde birim olarak kullanılıyor; iki kural çelişebilir → D-7 |
| IK-16, IK-17 | uygun | Eksik ya da negatif faaliyet verisi kabul edilmemeli; sıfırın kabulü (emisyon 0) uygun |
| IK-18, IK-19 | düzeltilmeli | Kural doğru ama yalnız yeni faktörlere sınırlanırsa bilinen bir hesap hatası (3.4 Havayolu, kiralama "Adet × …") yerinde kalır → D-1 |
| IK-20, IK-21, IK-22 | uygun | Şablon ve okuma sırasının tutarlılığı, boş satırın sessizce yutulmaması veri bütünlüğü için gerekli (ISO md. 8) |
| IK-23 | uygun | Tüm giriş yollarında aynı hesap kuralı tutarlılık ilkesinin gereği |
| IK-24 | uygun | Ö-8 ile otomatik kontrol önerilir |
| IK-25 | uygun (koşullu) | Standart, her seferin sistemde ayrı satır olarak saklanmasını zorunlu kılmaz; kanıt (irsaliye, sefer listesi) şirkette tutulmalıdır. Satır bazında saklama izlenebilirliği artırır → Ö-6 |
| — (eksik IK) | eksik | Kapsam sınırı (kendi araç → Kategori 1) ve çift sayım geçiş kuralı için IK yok → D-4, D-6 |
| KK-1, KK-2 | uygun | — |
| KK-3, KK-4, KK-5 | uygun | Eşdeğerlik testi (yeni biçim = eski biçime aynı t-km girilmesi) doğru doğrulama yöntemi |
| KK-6, KK-7 | uygun | — |
| KK-8 | düzeltilmeli | Sütun başlıklarının yanında alan tanımı (yardım metni) da doğrulanmalı → D-3 |
| KK-9 | uygun | 3 × 40 × 30 × 22 = 79.200 yolcu-km; D-3 tanımlarıyla ("40 km" = kişi başı günlük gidiş-dönüş, "30" = o vardiyada binen kişi) tutarlı. Örnekte bu varsayımlar açıkça yazılmalı |
| KK-10, KK-11 | uygun | — |
| KK-12, KK-13, KK-14 | düzeltilmeli | Var olan çok alanlı faktörler için de senaryo eklenmeli (3.4 Havayolu km × yolcu) → D-1 |
| KK-15, KK-16, KK-17 | uygun | — |
| KK-18 – KK-21 | uygun | — |
| KK-22 | düzeltilmeli | Birim sütununda fiziksel birim ("ton x km", "yolcu x km") görünmeli; seçim listesindeki ayırt edici ek taşınmamalı → D-7 |
| KK-23 | uygun | Kategori toplamı değişmez; yalnız yeni kaynaklar eklenir |
| KK-24 | uygun (koşullu) | S-2'ye bağlı; Ö-6 |
| — (eksik KK) | eksik | Kapsam sınırı ve çift sayım bilgilendirmesi (D-4, D-6) ve faktör açıklaması (D-5) için KK yok |

## Açık sorulara İş Birimi görüşü
- **S-3 (servis alanları):** Formül vardiya × sefer km × kişi × gün yalnız şu tanımlarla yolcu-km verir: bir
  satır tek bir vardiyayı (ya da aynı mesafe ve kişi sayısına sahip vardiyaları) temsil eder; "Servise Binen Kişi
  Sayısı" **bir vardiyada** servisi fiilen kullanan ortalama kişi sayısıdır (tüm vardiyaların toplamı değil);
  "Sefer (km)" **bir kişinin bir iş gününde** servisle kat ettiği **gidiş + dönüş** mesafesidir; "Çalışma Günü"
  dönem içinde servisin o vardiya için fiilen çalıştığı gün sayısıdır. Ayrıntı ve hata büyüklükleri D-3'te.
- **S-4 (Excel toplama kuralı):** Tüm çok alanlı faktörlere uygulanmalı. Bugünkü davranış hesap hatasıdır → D-1.
- **S-5 (adlar):** "Otobüs (Servis)" adı talebe uygundur, ancak 3.3'te "Özel" veritabanında zaten "Servis" adlı,
  araç-km girişli bir faktör var. Ad ve açıklama ikisini ayırmalı (D-5, D-6). Öneri: TR "Otobüs (Servis) — yolcu-km",
  EN "Bus (Employee shuttle) — passenger-km". 3.1/3.2 kopyaları için öneri: "ton x km (ton ve km ayrı)" /
  "tonne x km (tonne and km entered separately)"; birim sütunu için D-7.
- **S-6 (çift sayım):** Risk gerçek; sistem engelleyemez (geçiş yılında eski ve yeni kaynağın farklı aylarda
  birlikte kullanılması meşrudur). Asgari olarak kural ve bilgilendirme gerekir → D-6; otomatik uyarı → Ö-4.
- **S-7 (sapma normalizasyonu):** Sayım alanlarının (vardiya, kişi, sefer km, ton, km) ayrı ayrı ×12/÷12
  normalize edilmesi yanlıştır: aylık ↔ yıllık geçişte yalnız zamana bağlı büyüklük değişir. İki alanlı t-km'de
  her alanı ×12 yapmak çarpımı ×144 büyütür. Sapma, faaliyet miktarı (çarpım) üzerinden ölçülmelidir. Standart
  zorunluluğu değil, veri kontrolünün doğruluğu meselesidir → Ö-1 (bu işte yapılması önerilir).
- **S-8 (faktör uygunluğu):** Ayrıntı "Hesaplama ve raporlama notları" bölümünde. Kısaca: DEFRA "Average local bus"
  yolcu-km faktörü, GHG Protokolü Kat. 7 mesafe bazlı yöntemine uygun **kabul edilebilir bir ortalama veri**
  faktörüdür; talep açık olduğu için kopyalanabilir. Ancak faktör İngiltere yerel otobüs filosunun ortalama
  doluluğunu içinde taşır. Şirket servisinde gerçek doluluk bilindiği için yolcu-km yöntemi doluluk yüksek
  servislerde emisyonu belirgin biçimde **fazla**, az dolu servislerde **eksik** gösterir. Varsayım rapora yazılmalı
  (D-5). Daha temsil edici yol araç-km ya da yakıt bazlı yöntemdir (Ö-2).
- **S-9 (güzergâh):** Standart ayrı alan istemez. Satır açıklamasında güzergâh adı yeterli; S-2(b) seçilirse
  satır alanı olarak tutulması izlenebilirliği artırır (Ö-6).
- **S-10:** Talebe uygun olarak yalnız 3.3 yeterli. 3.1/3.2 araç-km ("km") faktörleri kapsam dışında kalabilir;
  bu faktörler zaten iki alana gerek duymaz (tek alan araç-km). Kullanım rehberi için Ö-7.

## Zorunlu düzeltmeler
- **D-1 (kritik) — Excel'de satır bazında çarpım tüm çok alanlı faktörlere uygulanmalı (S-4).** Aynı dönem için
  birden çok satırda alanları ayrı toplayıp sonra çarpmak, mesafe bazlı yöntemin Σ(kütle × mesafe × faktör)
  formülüne (Kapsam 3 Teknik Rehberi Bl. 4, 7, 9) ve doğruluk ilkesine (ISO md. 4; Kurumsal Standart Bl. 1) aykırıdır.
  Hata bugün 3.4 Havayolu (km × yolcu sayısı) ve kiralama/ürün kullanımı "Adet × …" birimlerinde de var; bir
  doğrulayıcı örneklemde yeniden hesap yaptığında tutmaz. IK-18/IK-19 "yeni faktörler" diye sınırlandırılmamalı,
  bütün çok alanlı birimler için geçerli olmalı. Daha önce kaydedilmiş kayıtların kendiliğinden değişmediği
  sürüm notunda kullanıcıya açıkça söylenmeli (geçmiş kayıtlar için Ö-5).
  → etkilediği: IK-18, IK-19, KK-12, KK-13, KK-14; yeni KK: 3.4 Havayolu kaynağına aynı ay için (100 km × 2 yolcu)
  ve (300 km × 1 yolcu) satırları içe aktarıldığında faaliyet miktarı 500 yolcu-km olur (800 değil).
- **D-2 — 3.1/3.2 "ton" ve "km" alanları tanımlanmalı ve ekranda/şablonda açıklanmalı.** "ton": o taşımada
  taşınan yükün kütlesi (ambalaj dahil, araç darası ve araç kapasitesi değil). "km": yükün **o taşıma ayağında**
  kat ettiği fiili yol mesafesi, tek yön (boş dönüş eklenmez; boş sefer payı DEFRA "Ortalama Doluluk" faktörlerinde
  ortalama olarak vardır — **doğrulanmalı**). Farklı taşıma türlerinden oluşan bir sevkiyatın (ör. deniz + kara)
  her ayağı kendi faktörüyle, yani ayrı GHG kaynağında girilir (Teknik Rehber Bl. 4: "her taşıma ayağı için").
  Bu tanımlar yoksa kullanıcı araç kapasitesini ya da gidiş-dönüş mesafeyi girer; hata sistemli olur.
  → etkilediği: IK-3, IK-4, KK-3, KK-10 (UI/UX yardım metni, Excel şablonu başlık notu)
- **D-3 (kritik) — "Otobüs (Servis)" alanlarının tanımı yolcu-km üretecek biçimde kesinleştirilmeli (S-3).**
  - "Servise Binen Kişi Sayısı" = bir vardiyada servisi fiilen kullanan ortalama kişi (kayıtlı/hak sahibi değil).
    Tüm vardiyaların toplamı girilirse vardiya sayısıyla ikinci kez çarpılır (3 vardiyada 3 kat fazla).
  - "Sefer (km)" = bir kişinin bir iş gününde servisle kat ettiği gidiş + dönüş mesafesi. Sahada "sefer" genelde
    tek yön araç seferi demektir; tek yön girilirse emisyon yarıya düşer. Etiket talep gereği "Sefer (km)" kalabilir
    ama yardım metni "kişi başı günlük gidiş-dönüş km" demeli (ya da analiz formüle ×2 ekleyip alanı tek yön
    tanımlamalı; iki seçenekten biri seçilmeli, belirsiz bırakılmamalı).
  - Güzergâhın tam uzunluğu girilirse (yolcular farklı duraklardan bindiği için) yolcu-km bir miktar fazla çıkar.
    İhtiyatlı yaklaşım olarak kabul edilebilir; yardım metninde "mümkünse ortalama yolcu mesafesi" denmeli.
  - Vardiyalar arasında kişi sayısı ya da mesafe farklıysa her vardiya ayrı satır girilir (vardiya = 1). Tek
    ekran satırına izin verilen durumda (S-2(a)) bu, kullanıcıyı ağırlıklı ortalama hesaplamaya iter; S-2 kararında
    dikkate alınmalı.
  - "Çalışma Günü" = dönemde servisin o vardiya için fiilen çalıştığı gün (resmî tatil, kapalı gün, uzaktan çalışma
    günleri hariç). Aylık dönemde o ayın günü, yıllık dönemde yılın günü girilir.
  → etkilediği: IK-8, IK-9, KK-8, KK-9 (varsayımlar örneğe yazılmalı), KK-13; UI/UX yardım metni
- **D-4 — Kapsam sınırı kuralı eklenmeli: şirketin sahip olduğu ya da işlettiği araçlar 3.1/3.2/3.3'e girmez.**
  GHG Protokolü Kat. 4, 7, 9 tanımı yalnız raporlayan şirketin sahip olmadığı ya da işletmediği araçları kapsar
  (Kapsam 3 Standardı Tablo 5.4); şirketin kendi kamyonu ya da kendi işlettiği servis aracı ISO Kategori 1 mobil
  yanmadır (Kapsam 1) ve yakıt verisiyle hesaplanır (ISO md. 5.2, Ek B — **doğrulanmalı**). Ayrıca şirket servis
  firmasının yakıtını kendisi alıp Kategori 1'de raporluyorsa aynı servis 3.3'te ikinci kez sayılır. Yeni
  faktörlerin açıklamasında ve kaynak tanımı yardım metninde bu kural yazmalı; analizde bir IK ve bir KK
  (açıklamanın görünürlüğü) olmalı.
  → etkilediği: yeni IK, yeni KK; IK-7, IK-1/IK-2 açıklama metni
- **D-5 — "Otobüs (Servis)" faktörünün kaynağı ve doluluk varsayımı şeffaf olmalı (S-8).** "Otobüs (Servis)"
  Sustable'ın verdiği bir addır; değer DEFRA "Business travel – land > Bus > Average local bus" yolcu-km faktörüdür
  ve İngiltere yerel otobüslerinin ortalama doluluğunu varsayar. Faktör referans metni (rapordaki faktör kaynağı) bu
  bilgiyi aynen taşımalı ("servise özgü faktör" izlenimi vermemeli); faktör açıklamasında "ortalama doluluk
  varsayımlı yolcu-km faktörüdür; gerçek doluluk ve araç-km biliniyorsa araç-km/yakıt bazlı yöntem daha temsil
  edicidir" notu bulunmalı. Gerekçe: şeffaflık ilkesi ve yöntem seçiminin gerekçelendirilmesi (ISO md. 4, md. 6.2,
  md. 9 faktör kaynakları).
  → etkilediği: IK-7, IK-10, IK-5 (referans metni kopyalanır, ad değişmez); yeni KK: ISO Word raporu ve doğrulama
  Excel'inde "Otobüs (Servis)" satırının faktör kaynağı "DEFRA … Average local bus" olarak görünür
- **D-6 — Çift sayım için geçiş kuralı ve kullanıcı bilgilendirmesi (S-6).** Analize şu kural eklenmeli: aynı taşıma
  akışı ya da aynı servis hattı bir dönemde **tek** GHG kaynağında raporlanır; eski tek alanlı kaynaktan yeni kopyaya
  geçişte, geçiş ayından itibaren eski kaynağa veri girilmez. 3.3'te aynı çalışanlar için "Otobüs (Genel)",
  "Otobüs (Servis)" ve mevcut "Özel > Servis" birlikte kullanılmamalıdır. Bu kural yeni faktörlerin açıklamasında ve
  kullanım notunda görünmeli. Gerekçe: Kapsam 3 Standardı ve ISO 14064-1 envanter içinde çift sayımı yasaklar
  (doğruluk/tamlık ilkeleri). Sistem engeli gerekmez (geçiş yılında iki kaynağın farklı aylarda kullanımı meşru);
  otomatik uyarı Ö-4.
  → etkilediği: yeni IK, yeni KK (bilgilendirme metninin görünürlüğü); "Uç durumlar" bölümündeki çift sayım maddesi
- **D-7 — Rapor ve doğrulama Excel'inde birim fiziksel birim olmalı (IK-14 ↔ IK-15 çelişkisi).** Doğrulama Excel'i
  birimi step4 adından aldığı için seçim listesinde ayırt edici ad ("ton x km (ton ve km ayrı)") birim sütununa da
  düşer. Doğrulayıcının gördüğü birim "ton x km" / "yolcu x km" olmalı (ISO md. 9: faaliyet verisinin birimiyle
  açıklanması). Analiz ya birim sütununun ayrı bir kaynaktan ("ton x km") gelmesini ya da adın birimle başlayıp
  açıklamanın parantez içinde kalmasını kural olarak yazmalı; KK-22 buna göre netleşmeli.
  → etkilediği: IK-14, IK-15, KK-1, KK-22

## Öneriler (zorunlu değil)
- **Ö-1 (öncelikli):** Sapma kontrolü (S-7) çok alanlı faktörlerde faaliyet miktarı (çarpım) üzerinden yapılsın;
  aylık ↔ yıllık normalizasyon yalnız çarpıma uygulansın. Aksi halde yeni faktörlerde sürekli yanlış sapma uyarısı
  çıkar ve kullanıcı uyarıları önemsememeyi öğrenir (ISO md. 8 kalite kontrolünün etkinliği).
- **Ö-2:** Servis için daha temsil edici yöntemin ileride sunulması: (a) yakıt bazlı — servis firmasından araç başı
  yakıt (lt motorin) alınıp yakıt faktörüyle Kat. 7'ye yazılması (Teknik Rehber Bl. 7'de yakıt bazlı yöntem en
  isabetli seçenek); (b) araç-km — sefer sayısı × güzergâh km × araç faktörü. Sustable'da (b) için "Özel > Servis"
  faktörü zaten var (aşağıdaki bulgu). Bu işte değil, ayrı iş olarak değerlendirilsin.
- **Ö-3:** Mevcut "Özel > Servis" faktörünün birim etiketinin düzeltilmesi (ayrı küçük iş): giriş alanı "km"
  (araç-km), kaynak GHG Protocol "Bus Diesel, vehicle distance" iken sabitin birimi "kg/km.yolcu" yazıyor; doğrusu
  araç-km başına kg'dir. Doğrulama Excel'inde ve raporda yanlış birim görünür.
- **Ö-4:** Aynı tesis ve aynı step3 (taşıma türü/doluluk) için hem eski tek alanlı hem yeni kopyalı kaynakta aynı
  dönemde kayıt varsa (ya da 3.3'te aynı tesiste "Otobüs (Genel)" ve "Otobüs (Servis)" aynı ayda doluysa) engellemeyen
  bir bilgi uyarısı gösterilsin.
- **Ö-5:** D-1'den sonra, Excel'le çok satırlı olarak içe aktarılmış eski çok alanlı kayıtlar (3.4 Havayolu,
  kiralama) için bir tespit listesi çıkarılması ve etkilenen müşterilerin bilgilendirilmesi. Satır ayrıntısı
  saklanmadığı için otomatik düzeltme mümkün değil; şirket aynı Excel'i yeniden yükleyerek düzeltebilir. Fark
  önemliyse baz yıl yeniden hesaplama politikası devreye girer (Kurumsal Standart Bl. 5 "önemli hataların keşfi",
  ISO md. 6.4).
- **Ö-6 (S-2, S-9):** Standart zorunlu kılmasa da sefer/güzergâh satırlarının ayrı saklanması doğrulamada
  örnekleme izini kolaylaştırır (ISO 14064-3 kanıt incelemesi). S-2(a) seçilirse en azından satır açıklamalarının
  (güzergâh, irsaliye no) birleştirilmiş açıklamada korunması ve kanıt dosyası eklenmesi önerilir.
- **Ö-7:** 3.1/3.2 yardım metnine yöntem rehberi: aracın tamamı şirkete tahsisli (komple yük, FTL) ise araç-km
  ("km") faktörü, parsiyel/paylaşımlı taşımada (LTL, kargo, deniz, hava) t-km faktörü daha temsil edicidir. Ayrıca
  3.1 ↔ Kat. 4 (şirketin ödediği giriş ve çıkış taşıması), 3.2 ↔ Kat. 9 (şirketin ödemediği satış sonrası taşıma)
  ayrımı kısa bir notla verilsin; GHG Protokolü raporunda yanlış kategoriye düşmeyi önler.
- **Ö-8 (IK-24):** Kopya ile kaynak faktörün yıl sabitlerinin ve gaz katsayılarının eşit olduğunu denetleyen bir
  test ya da kontrol sorgusu; yıllık DEFRA güncellemesinde kopyanın unutulmasını yakalar (tutarlılık ilkesi).
- **Ö-9:** "Otobüs (Servis)" kaynaklarında önemlilik değerlendirmesindeki veri kalitesi için yardım notu: faktör
  ikincil/ortalama veridir (İngiltere filosu ve doluluğu); faaliyet verisi birincildir. Belirsizlik ve önemlilik
  derecelendirmesinde bu ayrım gözetilsin.

## Hesaplama ve raporlama notları
- **Kapsam ve kategori:** 3.1 ≈ GHG Kat. 4, 3.2 ≈ Kat. 9, 3.3 ≈ Kat. 7; hepsi ISO Kategori 3 (taşımacılıktan
  dolaylı). Şirketin kendi/işlettiği araçları Kategori 1 (Kapsam 1). Taşıma WTT'leri ISO Kategori 3'te kalır.
- **t-km hesabı:** Her satır (sevkiyat/ayak) için ton × km, sonra dönem toplamı: Σ(tᵢ × kmᵢ). Faktör DEFRA t-km
  (kg CO2e/t-km); DEFRA CO2e'dir, ikinci kez GWP uygulanmaz. Hava taşımasında "With RF" dalları ışınım zorlaması
  çarpanı içerir; kopyalar bu ayrımı aynen taşımalı ve raporda RF kullanımı belirtilmeli.
- **Servis yolcu-km hesabı:** Σ(vardiya × kişi başı günlük gidiş-dönüş km × vardiyadaki binen kişi × gün), D-3
  tanımlarıyla. KK-9 örneği DEFRA 2025 "Average local bus" (0,12525 kg CO2e/yolcu-km, yerel DB) ile:
  79.200 × 0,12525 ≈ 9,92 t CO2e.
- **Doluluk varsayımının etkisi (S-8, örnek; mertebe göstermek içindir):** Aynı senaryoda her vardiyada tek araç
  günde 40 km yapsa araç-km = 3 × 40 × 22 = 2.640. Mevcut "Özel > Servis" araç-km faktörüyle (GHG Protocol, Bus
  Diesel, CO2 ≈ 1,70 kg/araç-km) ≈ 4,5 t CO2 eder. Yolcu-km yöntemi bu 30 kişilik dolu serviste emisyonu yaklaşık
  2 kat yüksek gösterir; servis az doluysa tersine düşük gösterir. İki faktör farklı kaynak ve filolara
  dayandığından karşılaştırma yalnız yöndür; DEFRA'nın kullandığı ortalama doluluk değeri metodoloji belgesinden
  **doğrulanmalı**. Sonuç: yöntem kabul edilebilir, ama varsayım rapora yazılmalı (D-5) ve daha iyi yöntem sunulmalı (Ö-2).
- **Dönem:** Aylık girişte "Çalışma Günü" o ayın günüdür; yıllık girişte yılın günüdür. Diğer alanlar dönemden
  bağımsızdır (S-7, Ö-1).
- **Baz yıl:** Yorum A'da faktör değeri değişmediği için baz yıl yeniden hesaplaması gerekmez. D-1'in geçmiş
  kayıtlara etkisi için Ö-5.
- **Veri kalitesi:** 3.1/3.2'de birincil faaliyet verisi (irsaliye, konşimento) + ikincil faktör (DEFRA); 3.3'te
  birincil faaliyet verisi (servis listesi, vardiya çizelgesi) + ortalama doluluklu ikincil faktör.

## Analizde geçmeyen bulgu
Yerel geliştirme DB'sinde (`sustable`, referans verisi `V2__reference_data.sql` ile aynı) 3.3
`EMPLOYEE_COMMITTING_EMISSION` altında **"Özel" veritabanında** (emission_database id 13) step1 `ECE_CUSTOM_BUS`
→ step2 `ECE_CUSTOM_BUS_SHUTTLE_SERVICE` "Servis" → step4 `KM` (id 6670), ARG_0 "km", tek sabit 2021–2100, WTT bağı
yok; referans "GHG Protocol – Table 14 … by Vehicle Distance > Bus Diesel (region other)", gaz katsayıları CO2
1,7007 / CH4 0,0000032 / N2O 0,0000030; sabitin birimi "kg/km.yolcu" (Ö-3). Analizin "3.3'te bu tek kopyadır"
cümlesi DEFRA için doğru ama 3.3'te servis için zaten bir araç-km seçeneği olduğu analize ve S-5/S-6/S-8'e
eklenmeli (D-5, D-6). Üretim verisinde aynı durum **doğrulanmalı**.

## Kaynaklar
- `ofis/bilgi/ghg-protokolu.md`, `ofis/bilgi/iso14064.md`
- `sustable-backend/.claude/rules/emission-calculator.md`
- Yerel geliştirme veritabanı (`docker exec sustable psql`): `emission_step1–4`, `emission_parameter`,
  `emission_constant`, `emission_gas_constant`, `emission_constant_reference` (salt okunur sorgular)
- GHG Protocol, Corporate Value Chain (Scope 3) Standard, 2011, Tablo 5.4 —
  https://ghgprotocol.org/corporate-value-chain-scope-3-standard
- GHG Protocol, Technical Guidance for Calculating Scope 3 Emissions, 2013, Bölüm 4, 7, 9 —
  https://ghgprotocol.org/sites/default/files/2022-12/Chapter4.pdf ,
  https://ghgprotocol.org/sites/default/files/2022-12/Chapter7.pdf
- GHG Protocol, Corporate Accounting and Reporting Standard, 2004, Bölüm 1 ve 5 — https://ghgprotocol.org/corporate-standard
- DESNZ, 2025 Government GHG Conversion Factors for Company Reporting — Methodology Paper (otobüs doluluk varsayımı
  bu belgeden **doğrulanmalı**) — https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting
- ISO 14064-1:2018 — https://www.iso.org/standard/66453.html (madde numaraları lisanslı metinle **doğrulanmalı**)

## Bilgi tabanı notu
- `ofis/bilgi/ghg-protokolu.md` §2.4'e Kat. 4/7/9'un "raporlayan şirketin sahip olmadığı ya da işletmediği araçlar"
  sınırı ve Kat. 4 (şirketin ödediği) ↔ Kat. 9 (ödemediği) ayrımı eklenebilir; mesafe bazlı formül (Σ ayak bazında
  kütle × mesafe × faktör) kontrol listesine girebilir.
- `ofis/bilgi/iso14064.md` "Sustable'da mevcut durum" bölümüne 3.3'teki "Özel > Servis" araç-km faktörü ve birim
  etiketi hatası (Ö-3) not edilebilir.
- Çok alanlı birimlerde Excel içe aktarmanın alan alan toplama hatası (D-1) düzeltilene kadar
  `ofis/bilgi/ghg-protokolu.md` "Sık yapılan hatalar"a Sustable'a özgü bilinen sorun olarak yazılabilir.
