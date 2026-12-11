# 06 — Test Raporu: IS-202612051706 Ana ekran — Faz 1

Yazan: IT Direktörü (yerel uçtan uca deneme kaydı) · Tur: 1 · Tarih: 2026-12-05

Faz 1 yalnız altyapıdır (TSRS ayrıştırması, katalog, tercih ve KPI uçları); ana ekran arayüzü Faz 2'dedir.
Arayüze bağlı KK'lar (KK-5, KK-7, KK-13, KK-20, KK-24 vb.) Faz 2 testinde kapanır.

## Ortam
- Backend: `feature/dashboard` 88caac2c (worktree), `dev` profili, DB `sustable_dashboard`
  (`sustable_prod`'un yerel kopyası; V75 bu kopyada uygulandı, TSRS GRI'li 66 organizasyona atandı).
- Frontend: `feature/dashboard` 1662b1de9 (worktree), foundation 4204, esg 4202, carbon 4201.
- Kullanıcılar: organizasyon yöneticisi (ROLE_ADMIN, organizasyon 1); Veri Girişçisi (şirket 3).
- Dönem: 2025.

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-58 | `GET /home/catalog` | Ürünler ve KPI'lar katalog verisinden | 6 KPI, ürünler modül listesinden | geçti | istek-yanıt |
| KK-10, KK-11 | `PUT /home/preference` 5 KPI / çok grafik | 5 KPI ERR582; grafik adedi serbest | Entegrasyon testleri | geçti | `HomeControllerIntegrationTest` (25) |
| KK-14, KK-25, KK-32 | Tercih kaydet → başka oturumda oku | Kullanıcı + organizasyon (+ şirket/holding) bazında aynı | Testlerde ve API'de aynı içerik | geçti | test + istek-yanıt |
| KK-15, KK-31 | Holding ve şirket bağlamında `GET /home/kpis` | Yalnız yetkili şirket ve lisanslı modüller | Holding 12 şirket toplamı (1343 ms), şirket 1 (128 ms) | geçti | istek-yanıt; IDOR testleri |
| KK-55 | Yönetici → `/home/com/1/home` yan menü | Carbon, ESG, TSRS ayrı ürün | Carbon, ESG, TSRS, for Banks, EMS | geçti | ekran |
| KK-55 | `4202/esg/com/1/tsrs/home` | Ayrı ürün: başlık "Sustable TSRS", yalnız TSRS menüsü | Beklendiği gibi | geçti | ekran |
| KK-55 | `4202/esg/com/1/home` | ESG'de TSRS öğesi yok | "Sustable ESG", menüde TSRS yok, çağrılar 200 | geçti | ekran + ağ |
| KK-73 | Veri Girişçisi ile `4204` girişi | Girişçi ana ekranı, birleşik menü, yönlendirme değişmez | `/home`'a iniş; "Data Entry Screens": Carbon Footprint (Calculate, Results, My Pending Approvals), EMS (Waste Information); girişçi dashboard uçları 200 | geçti | ekran + ağ |
| KK-73 | Girişçi token'ıyla `GET /home/catalog`, `/home/preference` | Erişim yok | 403 / 403; sayfa `/home/*` çağırmıyor | geçti | istek-yanıt |

## Hatalar
Bu işten kaynaklanan hata yok. develmaster'da da bulunan, kapsam dışı iki gözlem:
- **G-1:** `ReportBanner` (`platform/core/src/components/banner/report-banner.tsx`) ve `TileCard`
  (`libs/mindash/src/components/tile-layout/tile-card.tsx`) zaten çevrilmiş başlığı yeniden `t()`'den
  geçiriyor; geliştirme kipinde `IntlError: MISSING_MESSAGE` uyarıları ("6 Issues") çıkıyor. Ekranda metin
  doğru. Faz 2'de `TileCard` kullanılırsa düzeltilmesi önerilir.
- **G-2:** Çıkış sonrası yönlendirme `.env` kök adresine (`my.sustable.com`) gidiyor; yerelde nginx
  olmadığından sayfa JS yüklemeden açılıyor ve form düz GET ile gönderiliyor (kimlik bilgisi adres
  satırına düşüyor). Yalnız yerel ortam sorunu; girişte doğrudan `localhost:4204/auth/login` kullanılmalı.

## Kapsam dışı kalanlar
- Yalnız TSRS lisanslı, yalnız GRI lisanslı organizasyon senaryoları tarayıcıda denenmedi; erişim kuralları
  entegrasyon testlerinde.
- Holding toplam emisyonu (37.219.373 tCO₂e, önceki yıl 732.472) veriye bağlı; doğruluğu iş tarafınca
  doğrulanmadı.
- Paydaş kullanıcı tipleri (`ESG_COMPANY`/`TSRS_COMPANY`) için `/home/*` erişimi ayrıca denenmedi.

---

# Faz 2a — Tur 1 (2026-12-05)

Yazan: IT Direktörü (yerel uçtan uca deneme kaydı)

## Ortam
- Backend `feature/dashboard` 88caac2c + commit edilmemiş Faz 2a değişiklikleri (düzeltme turu 1 dahil), `dev`
  profili, DB `sustable_dashboard`. Tam tur: 2795 test, 0 hata; `Home*` 42 test.
- Frontend `feature/dashboard` 1662b1de9 + Faz 2a değişiklikleri; jest `home-preference-editor.spec.tsx` 7/7.
- Kullanıcılar: organizasyon yöneticisi (12 şirket); Veri Girişçisi (şirket 3).

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç |
|---|---|---|---|---|
| KK-1, KK-53–56 | Sol üst 9 nokta | Seri gruplu panel, sayaç, logo/ad/açıklama, dışarı tıklayınca kapanır | Engine/Navigator/Manager/Radar, "7 Products", iki sütun, düz zemin | geçti |
| KK-2 | Üst bar | Organizasyon seçimi, dil, bildirim, ayarlar, profil | Hepsi var | geçti |
| KK-3 | Holding → şirket seçimi | `/home` ↔ `/home/com/{id}/home` | Türkiye Sigorta Demo seçilince `/home/com/1/home`, başlıkta şirket adı | geçti |
| KK-3 | Yönetici girişi | Holding ana ekranına iniş | `/home` holding görünümü | geçti |
| KK-4 | Karşılama | "Hello, {Ad}" + tarih | Var | geçti |
| KK-5, KK-6 | Hızlı Erişim | ≤6 ürün + "Tüm Ürünler" paneli açar | 6 ürün + All Products | geçti |
| KK-7 | Yıl | Göstergeler ve grafikler yıla göre | Holding'de 2025 → 2024: göstergeler ve grafikler iskelete düştü (önceki yılın değeri gösterilmedi, S1), 2024 verisi geldi | geçti |
| KK-8, KK-17 | Düzenle ikonu | Sağdan Drawer, 3 sekme | Var | geçti |
| KK-10, KK-20, KK-28 | Drawer sınırları | 6 ürün / 4 gösterge, sınırda pasif | "You can select up to 6/4", diğerleri pasif | geçti |
| KK-18, 19, 21, 26, 27, 33, 34 | Drawer listeleri | Seçili/Diğer, arama, sayaç, ürün etiketi | Var | geçti |
| KK-24, KK-32 | İptal / Kaydet | İptal uygulamaz, Kaydet uygular | İptal değişiklik yapmadı; Kaydet sonrası yenilemede gösterge değişikliği kalıcı | geçti |
| KK-14, KK-25 | Bağlam bazında saklama | Holding ve şirket tercihleri ayrı | Şirket 1'de değişiklik holding'i etkilemedi | geçti |
| KK-15, KK-31, KK-38 | Lisans | Lisanssız (WATER) gösterge/grafik yok | Su göstergeleri listelenmedi | geçti |
| KK-16 | Görünüm | Gölgesiz, ince çerçeve, responsive | Masaüstü uygun; 375 px'te grafikler alt alta | geçti (üst bar taşması tur 1'de düzeltildi, mobil yeniden denenmedi) |
| KK-12, KK-37 | Grafik sürükle-bırak (1400 px) | Yeni yerleşim kaydedilir | Emisyon Performansı ↔ Enerji ve Su yer değişti, `PUT /home/preference` 200, yenilemede kaldı; sonra geri alındı | geçti |
| KK-22, KK-29, KK-35 | Drawer içi sıralama, boyutlandırma | Sıra/boyut kaydı | Kod + jest testleri; tarayıcıda denenmedi | kısmen |
| KK-57 | Ürün ekranında launcher | Carbon ekranında 9 nokta | Var | geçti |
| KK-73 | Veri Girişçisi (şirket) | Ana ekran, menü, üst bar değişmez | Girişçi dashboard'u, girişçi menüsü, launcher yok | geçti (düzeltme turu 1'den önce; tur 1 koşulları yalnız daralttı, tarayıcıda yeniden denenmedi) |
| — | Ayarlar → geri | Ana ekrana dönüş | `/settings/com/1/home` → `/home/com/1/home` | geçti |
| — | Holding yükleme | ≤3 sn | KPI 1,31 sn, grafikler 0,27 sn (12 şirket) | geçti |

## Gözlemler
- Holding'de ürün tıklaması organizasyon seviyesi ürün yoluna gidiyor (`/ems/home`); yerelde nginx olmadığından
  4204 üzerinden 404, ürün portundan (`4201/carbon/home`) açılıyor. Carbon'un organizasyon seviyesi ana sayfası
  içeriksiz (bu fazda değişmedi; bugünkü `AppsPopover` ile aynı hedef).
- Deneme verisindeki hedefler yüzünden holding "Hedef Gerçekleşmesi" −1.768.212,7% (kural gereği kırpılmıyor).
- Yeni KPI/grafik değerleri (enerji, su ayak izi) yerel kopyada şirket 1 için "veri yok"; değer doğruluğu iş
  tarafınca kontrol edilmedi.

## Kapsam dışı / denenmeyen
- Yalnız TSRS / yalnız GRI organizasyonu, organizasyon seviyesi ve karma rollü girişçi tarayıcıda denenmedi
  (kod incelemesi: bugünkü `SustainabilityPerformance` + `AppsPopover`).
- Mevcut ürün widget'larının kataloğa alınması 2b'de.

---

# Faz 2b — Tur 1 (2026-12-05)

Yazan: IT Direktörü · Ortam: BE/FE `feature/dashboard` + commit edilmemiş Faz 2b, `sustable_dashboard`, organizasyon
yöneticisi, şirket 1 (lisans: CARBON, GRI, TSRS, EMS, PCAF; WATER yok).

| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç |
|---|---|---|---|---|
| KK-33, KK-34, KK-38 | Şirket 1 → Drawer → Grafikler | Lisanslı ürün grafikleri listelenir, su yok | 4 sunucu + Carbon 3, GRI 8, EMS 7, PCAF 10 (32); su grafiği yok | geçti |
| KK-38 | Holding (`/home`) → Grafikler | Ürün grafiği yok | Yalnız 4 sunucu grafiği | geçti |
| KK-32 | Her üründen 8 grafik seç → Kaydet | Kaydedilir, çizilir | PUT 200; 12 kart; tek çerçeve, sekme boyutları (ör. ısı haritası tam genişlik) | geçti |
| — | Ağ | Her grafik yalnız kendi ucu | `/dashboard/company`, `/facility/list`, `/iso-14064-1/.../total-emission`, `/dashboard/report`, `/esg/prioritization-analysis/chart`, 2 EMS, 2 PCAF ucu; hepsi 200; `/home/charts` yalnız sunucu anahtarlarıyla | geçti |
| KK-16 | 400 px | Ürün grafikleri alt alta, hata yok | 10 başlık yığında, yatay taşma yok, hata durumu yok | geçti |
| KK-12 | ⋮ → Kaldır (ürün grafiği) | Kaldırılır | Isı haritası kaldırıldı | geçti |
| — | Boş durum | Çevrilmiş metin | Önce ham `noDataDisplay` → foundation çevirisi eklendi → "No data to display" | geçti (düzeltmeyle) |
| — | ESG GRI ürün panosu (`4202/esg/com/1/home`) | Değişmez | 8 kart, başlık + sürükleme tutamağı | geçti |
| — | Temizlik | Tercih eski hâli | Şirket 1 yine 4 sunucu grafiği | — |

Denenmeyen: yerel kopyada şirket 1'de EMS/PCAF verisi yok (grafikler boş durumda); ağ hatasında ürün grafiğinin
hata durumu tarayıcıda denenmedi (kod + inceleme); karma rollü girişçinin eski sekmesi (TileCard çıplak olmayan yol
ESG GRI panosunda doğrulandı).

---

# Faz 3 — Detaylı Analiz, Tur 1 (2026-12-05/06)

## Ortam
Yerel `sustable_dashboard` (V75_1 uygulandı), backend + foundation dev sunucusu, `feature/dashboard` worktree'leri
(inceleme düzeltmeleri dahil). Kullanıcılar: organizasyon yöneticisi (holding, 12 şirket) ve şirket yöneticisi (Sustable,
şirket 3). Otomatik: BE tam tur 2850/0 (`Home*` 97/97), FE jest 82/82, `tsc` temiz.

## Sonuçlar
| KK | Sonuç | Kanıt |
|---|---|---|
| KK-9, KK-39 | Geçti | Ana ekranda "Detaylı Analiz" → `/home/analysis`; "Genel Bakışa Dön" holding'de `/home`, şirket görünümünde `/home/com/1/home` |
| KK-40, KK-41 | Geçti | "Tümü (3 alan)": Karbon, GRI, TSRS (organizasyonda WATER lisansı yok); metrik listesi 7 (karbon 5 + GRI + TSRS) |
| KK-42 | Geçti | Şirket bazlı 12 şirket; lokasyon bazlı "Tümünü seç" → 20 lokasyon + "en fazla 20" uyarısı; GRI'da lokasyon bazlı pasif + açıklama |
| KK-43 | Geçti | Aylık 2024 (+ "2024 yıllık" sütunu), yıllık 2020–2024; çeyreklik menüde |
| KK-44 | Geçti | Her filtre değişikliğinde tek `POST /query` (200) ve grafik + tablo yenilendi |
| KK-45 | Geçti | Sütun / çizgi / yığılı geçişi; yüzde metrikte yığılı yok |
| KK-46 | Geçti | Tooltip: dönem başlığı, her seri ve Toplam (2024: 732.466 tCO₂e) |
| KK-47 | Geçti | Holding 2024 analiz genel toplamı 732.473 = ana ekran Toplam Emisyon KPI'sı 732.473; aylık satır toplamı = yıllık (SASA 724.752); GRI 2024 %20,9 = KPI %20,9; Sustable lokasyonları toplamı 4.745 = şirket satırı |
| KK-48 | Geçti | "şube" araması 4 satır (Türkçe harf duyarsız); toplam satırı değişmedi + not |
| KK-49 | Geçti | "Lokasyon emisyon 2022-2024" kaydedildi (`POST /filters` 200), varsayılan yapıldı (`PUT /filters/1/default` 200), yeniden açılışta otomatik uygulandı (yıldızlı çip, "Varsayılanı Kaldır") |
| KK-50 | Geçti | Şirket yöneticisinde organizasyon yöneticisinin filtresi görünmüyor |
| KK-51 | Geçti (2026-12-06 ek tur) | Excel: `detayli-analiz-carbon.totalEmission-2024.xlsx` (4,8 KB); Veri sayfası tabloyla birebir (Sustable / Ana Merkez 2024 toplam 3.080,098), Filtre sayfası metrik/alan/karşılaştırma/dönem/kırılım/genel toplam/notlar. PNG: `detayli-analiz-…-2024.png`, `data:image/png` (~157 KB) |
| KK-52 | Geçti | Şirket yöneticisi yalnız Sustable'ı görüyor; uçlar `?companyId=3` ile 200; IDOR/girişçi/denetçi senaryoları entegrasyon testlerinde |

## Gözlemler
- Seçim 40 sınırını aşınca (GRI, 12 şirket × 5 yıl) doğru uyarı çıktı; grafik başlığı önceki metriği gösteriyordu →
  Direktör düzeltti (doğrulama sorunu varken başlık seçili metriğe ait).
- Doğrulama sorunu varken "Filtreyi Kaydet" pasif (F2 düzeltmesi).
- Mobil (375 px): filtreler "Filtreler" düğmesiyle Drawer'da, kayıtlı filtre çipi görünüyor.

## Denenmeyen
- ~~Veri Girişçisi yönlendirmesi~~ ve ~~Excel/PNG indirme~~: 2026-12-06 ek turda denendi, geçti (Faz 4 bölümü ve KK-51 satırı).
- WATER lisanslı organizasyon (yerel veride yok); tesis kısıtlı kullanıcı ve organizasyon denetçisi (entegrasyon testlerinde).

# Faz 4 — Lokasyon Görünümü, Tur 1 (2026-12-06)

## Ortam
- Yerel: backend `dev` profili, DB `sustable_dashboard` (V75_2 uygulandı), foundation 4204; yerleşik tarayıcı.
- Kullanıcılar: şirket yöneticisi (Sustable, şirket 3), organizasyon yöneticisi (holding), Veri Girişçisi.
- Test medyası: `tesis.jpg` (1600×900), `tesis.mp4` (ftyp `isom`), `sahte.mp4` (ftyp `qt  `, MOV), 26 MB boş `.jpg`.
- Tur, inceleme düzeltmelerinden önce yapıldı; düzeltmeler sonra yeniden denendi (aşağıda "Düzeltme sonrası").

## Sonuçlar
| KK | Sonuç | Kanıt |
|---|---|---|
| KK-60 | Geçti | Panoyu Düzenle → Grafikler → "Lokasyon Görünümü" eklendi; boş durum "yetkili tesis ya da lokasyon seçin" |
| KK-61 | Geçti | Şirket yöneticisinde yalnız Sustable'ın 8 tesisi; holding'de tesisler şirket adına göre gruplu, seçili değer "Sustable / Ana Merkez" |
| KK-62 | Geçti | JPG ve MP4 yüklendi (`POST /media` 200), önizleme göründü; MOV içerikli `sahte.mp4` 400 ERR590 + "Yalnız en fazla 25 MB … JPG, PNG ve MP4"; 26 MB dosya istemcide "Dosya 25 MB'tan büyük olamaz" (istek gitmedi). Video sessiz, otomatik, döngülü oynuyor (`readyState 4`) |
| KK-63 | Geçti | ⋮ → "Lokasyon Görünümü Ayarları" Drawer'ı; boş durumdaki "Görsel ekle" de aynı Drawer'ı açıyor |
| KK-64 | Geçti | Kapsam 1 eklendi; kart değerleri `/cards` uç noktasından (manuel giriş alanı yok) |
| KK-65 | Geçti | S/M/L ve görünürlük; gizli kart L yapılıp kaydedildi (düzeltme sonrası, hata yok), yeniden görünür yapılınca sahneye kırpılmış yerleşti |
| KK-66 | Geçti | "Konumlandır" modunda tutamaçlar; sürükle-bırak; hizalama çizgileri `positioning-layer.tsx` ve jest'te (anlık görüntüde yakalanmadı) |
| KK-67 | Geçti | Kapsam 1, Toplam Emisyon'un üstüne bırakılınca yerinde kaldı; boş alana bırakılınca taşındı |
| KK-68 | Geçti | Kayıt ve sayfa yenileme sonrası aynı yerleşim; 375 px'te ve görselden videoya geçişte göreli yerleşim korunuyor |
| KK-69 | Geçti | "Konumu Kaydet" değişiklik olmadan pasif, sonra kalıcı; "İptal" taşımayı geri aldı |
| KK-70 | Geçti | Ana Merkez 2024: Toplam 3.080,098 = Detaylı Analiz lokasyon bazlı satırı 3.080 (Excel 3.080,098); Kapsam 1+2+3 = 3.080,10; yıl 2023'e geçince `/cards?year=2023` ve "Veri yok" |
| KK-71 | Geçti | Şirket yöneticisi paylaştı ("Kurum genelinde paylaşılıyor"); organizasyon yöneticisi aynı görünümü ve videoyu "Mustafa Uysal tarafından paylaşıldı" ile gördü |
| KK-72 | Geçti | Organizasyon yöneticisi düzenleyince kendi kopyası oluştu (OWN > SHARED), "Kurum görünümüne dön" onay penceresiyle paylaşılana döndü |
| KK-73 | Geçti | Veri Girişçisi: birleşik menü (Ana Sayfa, Hesaplama, Sonuçlar, Onay Bekleyen Kayıtlarım, Atık Bilgileri) ve girişçi panosu değişmedi; Lokasyon Görünümü ve Detaylı Analiz yok; `/home/analysis` → `/home` |

## Düzeltme sonrası
- İnceleme #1: organizasyon yöneticisi kendi kopyasını "Tüm kurum kullanıcılarıyla paylaş" ile kaydetti → 200,
  "Kurum genelinde paylaşılıyor" (önceden ERR593 "aynı anda başka bir istekle değiştirildi"). Şirket yöneticisinin
  görünümü paylaşımdan çıktı, kendi kopyası olarak kaldı ve "Kurum görünümüne dön" seçeneği geldi.
- Paylaşım çipi, konumlandırma ipucu ve video düğmesi sahnenin altındaki satırda; kartlarla çakışmıyor (masaüstü ve 375 px).

## Gözlemler
- Mobilde Lokasyon Görünümü salt görüntüleme (plan gereği); tesis seçici de gizli, mobilde ilk kez açan kullanıcı tesis seçemez.
- Dışa aktarma dosya adında metrik anahtarı geçiyor (`detayli-analiz-carbon.totalEmission-2024.xlsx`); işlevsel sorun değil.

## Denenmeyen
- WATER lisanslı organizasyon (yerel veride yok); denetçi ve tesis kısıtlı kullanıcı (entegrasyon testlerinde).
- S3/Local dosya deposu (yerel kurulum Database deposu).
