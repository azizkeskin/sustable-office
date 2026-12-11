# 07 — İnceleme: IS-202612051706 Ana ekran — Faz 1

Yazan: IT Direktörü (inceleme sonuçlarının kaydı) · Tarih: 2026-12-05

İncelemeler (salt okunur):
- **Fable 5.2, high effort** — backend + frontend + admin diff'i, `04` sözleşmesine göre.
- **`yetki-denetcisi`** — `HomeController`, `service/home/**`, `DataEntryDashboardService`.

## Sonuç
KRİTİK bulgu yok. Yetki/IDOR temiz: `READ_ROLES` + `hasAccessCompany(#companyId, true)` + holding için
organizasyon rolü; servis katmanında tekrar kontrol; tercih yalnız principal'ın kullanıcı id'siyle. Veri
Girişçisi kırmızı çizgisi korunmuş: `data-entry-navigation.tsx`, `layouts/dashboard/layout.tsx`,
`data-entry-redirect.tsx`, `use-is-data-entry.ts`, `foundation/src/views/**` için diff boş.

## Bulgular ve işlem
| # | Önem | Bulgu | İşlem |
|---|---|---|---|
| 1 | ÖNEMLİ | `useSaveHomePreference.onSuccess` middleware'in eklediği `companyId`/`organizationId`'yi görmüyor, yanlış önbellek anahtarına yazıyordu | Düzeltildi: `invalidateQueries(["home","preference"])` |
| 2 | KÜÇÜK | `x + w > 6` tamsayı taşmasıyla geçilebiliyordu | Düzeltildi: `x > 6 - w`; test eklendi |
| 3 | KÜÇÜK | PUT gövdesinde toplam boyut ve `y` üst sınırı yok | Düzeltildi: `y ≤ 10000`, grafik bölümü ≤ 256 KB (adet sınırı yok, KK-11) |
| 4 | KÜÇÜK | V75 `NOT EXISTS` silinmiş satırı hesaba katmıyordu | Düzeltildi: `COALESCE(is_deleted, FALSE) = FALSE` |
| 5 | KÜÇÜK | `ModuleProvider.product` `"tsrs-navigator"` (sözleşme `"tsrs"`) | Kabul: katalog anahtarıyla tek anahtar uzayı; `04` güncellendi |
| 6 | KÜÇÜK | Jackson 3/jakarta uyarlaması kapsam dışı | Kabul: doğru, davranış değiştirmiyor; ayrı commit'e alınacak |
| Y1 | DÜŞÜK | `HomeContextResolver` şirket bulunamazsa kullanıcının organizasyonuna düşüyordu | Düzeltildi: `orElseThrow(AccessDenied)` |
| Y2 | DÜŞÜK | Holding şirket listesinde pasif/silinmiş şirket | Gerek yok: principal şirketleri yalnız aktif şirketlerden kuruluyor (`UserDetailsServiceImpl:52-64`) |

## Doğrulama (düzeltmelerden sonra)
- Backend: `mvn -o -q -DskipTests compile` temiz; `mvn -o test -Dtest='Home*'` → 25 test, 0 hata.
  Düzeltmelerden önce tam tur: 2777 test, 0 hata.
- Frontend: `tsc --noEmit -p platform/core` 0 hata; değişen dosyada Prettier + eslint temiz.

## Açık
- Tarayıcıda uçtan uca deneme yapıldı (06): TSRS/ESG ayrımı ve Veri Girişçisi geçti; yalnız TSRS / yalnız GRI
  lisanslı organizasyon senaryoları tarayıcıda denenmedi.
- Paydaş kullanıcı tiplerinin (`ESG_COMPANY`/`TSRS_COMPANY`) `/home/*` erişimi mevcut uçlarla aynı modelde;
  ayrıca bakılmadı.

---

# Faz 2a incelemesi (2026-12-05)

İncelemeler (salt okunur): **Fable 5.2, high effort** (backend + frontend diff, `04` Faz 2 sözleşmesine göre),
**`yetki-denetcisi`** (`/v1/home/**`, yeni repository sorguları). Ayrıca Direktör tarayıcı denemesi (yerel
`sustable_dashboard`, organizasyon yöneticisi + Veri Girişçisi).

## Sonuç
KRİTİK bulgu yok. Yetki/IDOR temiz: 5 uç `HOME_ACCESS` + `HomeContextResolver`; memo istek başına `new` (sızıntı
yok); yeni sorgularda soft-delete süzmesi var. Hesaplar doğrulandı: holding Σ / Σpay-Σpayda, hedef kuralları 1–6,
CDP gruplu sorgu mevcut formülle eşdeğer (çift eşli 8 kalem bir kez). Girişçi koruması yapısal olarak yerinde;
korunan dosyaların diff'i boş.

## Bulgular ve işlem
| # | Önem | Bulgu | İşlem |
|---|---|---|---|
| F1 | ÖNEMLİ | Yan menüsüz ekranda ölü mobil menü düğmesi | Düzeltildi (tur 1) |
| F2 | ÖNEMLİ | Ayarlar/Hesap "geri" bağlantısı ana ekrana dönmüyor (`/organization/com/{id}/home` yok) | Düzeltildi |
| F3 | ÖNEMLİ | Başlık metni ve "Parent Company" bağlantısı girişçiye de yansıyor | Düzeltildi: yalnız `!hasDataEntryRole` |
| F4 | ÖNEMLİ | Holding'de ürün tıklaması şirket seçtiriyor; ürün ekranları organizasyon seviyesini zaten destekliyor | Düzeltildi: bugünkü `AppsPopover` davranışı (`/{module}{slug}`), dialog kaldırılır |
| F5 | ÖNEMLİ | `ENERGY_MONTHLY_ONLY` notu verisiz durumda gizli | Düzeltildi (BE + FE) |
| F6 | ÖNEMLİ | Enerji = kurum içi + dışı; CDP ekranının kurum içi MWh'ından farklı | Kullanıcı kararı 2026-12-05: **kurum içi + dışı** kalır (değişiklik yok) |
| F7–F17 | KÜÇÜK | `maxH 40`, kayıt hatası görünürlüğü, `cancelQueries`, şirket 29 kuralı Hızlı Erişim'de, "Veri yok", erişilebilirlik, `== null`, ölü kod, 20 anahtar ERR583, düzenleyici ve CDP testleri | Düzeltildi |
| F18 | KÜÇÜK | Holding yüklenme süresi ölçülmedi | Ölçüldü: KPI 1,31 sn, grafikler 0,27 sn, katalog+tercih 0,1 sn (12 şirket) — bütçe (3 sn) içinde |
| F10 | KÜÇÜK | `pagehide` kaydı en iyi çaba | Kabul (açık nokta) |
| Y1 | DÜŞÜK | Girişten sonra pasife alınan şirket yeniden girişe kadar holding toplamında | Kabul: diğer uçlarla aynı model (principal şirketleri) |
| Y2 | DÜŞÜK | ORGANIZATION USER/AUDITOR'da holding = tek şirket | Kabul: mevcut principal modeli; iş tarafına not |
| Y3 | NOT | Tesis kısıtlı kullanıcıda toplamlar şirket bazında | Kabul: mevcut `/dashboard/company` ve karbon panosu da tesis kısıtı uygulamıyor; aynı kapsam |

## Tarayıcı bulguları (Direktör)
- Holding ana ekranı açıldı (iniş `/home`), holding → şirket geçişi `/home/com/1/home` çalışıyor; Drawer üç sekme,
  sınır uyarıları, sayaçlar ve İptal doğru; mobilde grafikler alt alta.
- Düzeltilecek: launcher popover dar (iki sütun sığmıyor) ve yarı saydam (mindash blur görselleri 404); `hideNav`
  kipinde yatay kaydırma çubuğu; mobilde üst bar taşıyor; EMS logosu açık zeminde görünmüyor.
- Veri gözlemi: yerel kopyadaki deneme hedefleri yüzünden "Hedef Gerçekleşmesi" holding'de −1.768.212,7% — kural
  gereği kırpılmıyor (kullanıcı onaylı); gerçek veride anlamlı olması beklenir.
- Veri Girişçisi (şirket seviyesi): ana ekran, menü ve üst bar değişmedi.

## Düzeltme turu 1 sonrası doğrulama
- Backend: derleme temiz, `Home*` 42/42, tam tur 2795/0. Frontend: `tsc` core 0 hata (foundation'da yalnız önceden
  var olan `specs/index.spec.tsx`), prettier/eslint temiz, jest düzenleyici testi 7/7, korunan dosyaların diff'i boş.
- Tarayıcı: launcher, yatay taşma, geri bağlantısı, Drawer kaydı doğrulandı (06).

## Commit öncesi son inceleme (Fable 5.2, high)
Hüküm: commit edilebilir; KRİTİK/ÖNEMLİ yok. F1–F5, F7–F17 kapalı; kırmızı çizgi dosyalarının diff'i boş.

| # | Önem | Bulgu | İşlem |
|---|---|---|---|
| S1 | KÜÇÜK | Yıl değişince grafikler önceki yılın verisini yer tutucu olarak gösteriyordu | Düzeltildi: yıl değiştiyse yer tutucu veri atılır, iskelet görünür (grafik eklemede eski veri kalır); tarayıcıda doğrulandı |
| S2 | KÜÇÜK | Yüzde göstergelerinde önceki %0 iken puan değişimi çıkmıyordu (`HomeKpiService`) | Düzeltildi: sıfır denetimi yalnız yüzde-değişim dalında; `HomeKpiServiceTest` (2) eklendi, Home 44/44 |
| S3 | KÜÇÜK | Sürükle-bırak ve tur 1 sonrası girişçi tarayıcıda denenmedi | Sürükle-bırak denendi, geçti (06). Girişçi yeniden denemesi push öncesine kaldı (oturum değişimi gerekiyor) |
| S4 | KÜÇÜK | `04` plan tablosu #17 eskimiş | Düzeltildi |

---

# Faz 2b incelemesi (2026-12-05)
**Fable 5.2 high:** KRİTİK/ÖNEMLİ yok; 35 anahtar BE ↔ FE birebir, EMS/PCAF eşlemesi sekmelerle aynı, çıplak olmayan
`TileCard` yolu değişmemiş, korunan 58 dosyanın diff'i boş. **`yetki-denetcisi`:** bulgu yok; roller principal'dan,
GRI rol kümesi uçlarla tutarlı, holding dışlaması çalışıyor, Faz 2a'ya göre gerileme yok.

| # | Önem | Bulgu | İşlem |
|---|---|---|---|
| 1 | KÜÇÜK | Sunucu `keys` süzmesinin testi yok | Düzeltildi: `serverChartKeys` saf fonksiyon + 3 jest testi |
| 2 | KÜÇÜK | Locale eklemesi raporda yok | Rapora işlendi (`05-gelistirme-frontend.md`), tarayıcıda doğrulandı |
| 3 | KÜÇÜK | `GRI_ROLES` ↔ `USER_ROLES` yalnız yorumla bağlı | Düzeltildi: `HomeChartCatalogTest` |
| 4 | KÜÇÜK | `ROLE_USER_COMPANY` / `ROLE_AUDITOR_ORGANIZATION` testleri yok | Düzeltildi: 2 entegrasyon testi |
| 5 | KÜÇÜK | Ek istek olmaması `staleTime`'a da dayanıyor | Yorum eklendi |
| 6 | KÜÇÜK | İç kart sıfırlaması tüm ürün grafiklerine | Kabul; yorum eklendi |
| Y | BİLGİ | Tesis kısıtlı kullanıcı ürün uçlarından şirket geneli görür | Mevcut ürün davranışı; açık nokta |

Doğrulama: BE `Home*` 54/54 (tam tur düzeltmelerden önce 2804/0); FE tsc temiz, eslint/prettier temiz, jest 51/51.

---

# Faz 3 incelemesi — Detaylı Analiz (2026-12-05)
İncelemeler (salt okunur): **Fable 5.2 high** (BE + FE diff, `04` Faz 3 sürüm 2'ye göre) ve **`yetki-denetcisi`**
(`/v1/home/analysis/**`, `service/home/analysis/**`, yeni sorgular). Direktör doğrulaması: BE `Home*` 83/83, FE `tsc`
temiz, korunan dosyaların diff'i boş; geliştirici tam turu 2836/0, FE jest 76/76.

## Sonuç
KRİTİK/ÖNEMLİ bulgu yok; Fable hükmü "commit edilebilir". Yetki: 11 uçta `HOME_ACCESS` + `?companyId=`, servis içi
girişçi reddi (karma rol dahil), şirket = principal ∩ bağlam organizasyonu, tesisin şirketi DB'den + `getUserFacilities`,
başkasının filtresi 404 (ERR589). KPI yolu: ortak `where` kurucusu boş gruplamada eski HQL'i üretiyor; YEAR = MONTH satır
toplamı = KPI. Sözleşme BE ↔ FE uyumlu (`share` 0–100, `BAR/LINE/STACKED`, filtre POST/PUT DTO döner).

## Bulgular ve işlem
| # | Kaynak | Önem | Bulgu | İşlem |
|---|---|---|---|---|
| F1 | Fable | KÜÇÜK | Tüm tesisler sınır dışıyken boş durumda sınır dışı açıklaması yok | Düzeltildi (FE) |
| F2 | Fable | KÜÇÜK | Doğrulama sorunu varken "Filtreyi Kaydet" açık | Düzeltildi (FE) |
| F3 | Fable | KÜÇÜK | Holding açılışında 20'ye kırpma uyarısız | Düzeltildi (FE) |
| F4 | Fable | KÜÇÜK | FACILITY filtresinden Şirket Bazlı'ya geçişte seçim boş | Düzeltildi (FE) |
| F5 | Fable | KÜÇÜK | `/facilities`'e tüm şirket id'leri gidiyor | Düzeltildi (FE) |
| F6 | Fable | KÜÇÜK | Süpervizörde şirket başına tesis sorgusu (1+N) | Düzeltildi (BE) |
| F7 | Fable + yetki #4 | KÜÇÜK | Filtre listesinde tesis sorgusu filtre başına iki kez | Düzeltildi (BE) |
| F8 | Fable | KÜÇÜK | `carbon.totalEmission` tüm kategorileri topluyor; KPI kapsam kümelerini | Düzeltildi (BE): kapsam kümeleriyle süzme + 48/48 kategori testi |
| F9 | Fable | KÜÇÜK | Varsayılan atamada ikinci index ihlali 500 | Düzeltildi (BE): ERR584 |
| F10 | Fable | KÜÇÜK | Yüzde metrikte Excel çok yıllı genel toplam | Düzeltildi (BE): yazılmaz |
| Y1 | yetki | ORTA (doğrulanmalı) | Tesis kısıtlı kullanıcı şirket karşılaştırmasında şirket geneli toplam görür | Kabul: Faz 2a Y3 ve onaylı plan (04 Riskler) ile aynı; `HOME_ANALYSIS_API.md` "Bilinçli kabuller"e yazıldı |
| Y2 | yetki | DÜŞÜK | Filtre kaydında kullanılmayan seri listesi temizlenmiyor | Düzeltildi (BE + FE; içerikte `[]`) |
| Y3 | yetki | DÜŞÜK | Excel'de `=` ile başlayan ad formül gibi yorumlanabilir | Düzeltildi (BE) |
| N | Fable / geliştirici | NOT | `WaterDashboardService`'te `periodMonth` boş su satırında NPE/ayrışma riski (mevcut kod) | Kapsam dışı; açık nokta |

Y3 işlemi: POI metin hücresi yazıyor (formül değil); ayrıca `=`, `+`, `-`, `@`, sekme/satır başıyla başlayan değerlere
`quotePrefix` stili verildi. F6 notu: `AnalysisAccess` `getUserFacilities` yerine aynı kuralı istek belleğinde uyguluyor
(süpervizör = şirketin tüm tesisleri, diğerleri principal tesisleri; tesisin şirketi DB'den) — Direktör karşılaştırdı, eşdeğer.

## Düzeltmeler sonrası doğrulama
- BE: `Home*` 97/97, tam tur **2850/0**, BUILD SUCCESS. FE: `tsc` temiz, eslint/prettier temiz, jest 82/82, korunan
  dosyaların diff'i boş.
- Tarayıcı (06 Faz 3): KK-9, KK-39…KK-50, KK-52 geçti; KK-51 indirme denenmedi.
- Direktör ek düzeltmesi: doğrulama sorunu varken grafik başlığı seçili metriği gösterir (`analysis-screen.tsx`).

# Faz 4 incelemesi — Lokasyon Görünümü (2026-12-06)
İncelemeler (salt okunur): **Fable 5.2 high** (BE + FE, `04` Faz 4 sürüm 2'ye göre) ve **`yetki-denetcisi`**
(`/v1/home/location-view/**`, `service/home/location/**`, medya uçları). Direktör tarayıcı turu (06, Faz 4).

## Sonuç (ilk tur)
Fable: 1 ÖNEMLİ, 9 KÜÇÜK; hüküm "commit'e hazır değil" (#1). Yetki: Kritik/Yüksek/Orta yok, 2 Low.
Temiz bulunanlar: ETag/304 yetki denetiminden sonra; `nosniff`; içerikten tür algılama (ftyp ana markası); medya IDOR
kapalı; paylaşma yalnız organizasyon/şirket yöneticisi; S/M/L tablosu ve hata kodları iki tarafta aynı; korunan
dosyaların diff'i boş; TR/EN anahtarları eşit.

## Bulgular ve işlem
| # | Kaynak | Önem | Bulgu | İşlem |
|---|---|---|---|---|
| 1 | Fable + tarayıcı | ÖNEMLİ | Kendi (paylaşılmamış) görünümü olan yetkili, başkasının kurum görünümünü `shared=true` ile değiştiremiyor: auto-flush unique index'i ihlal ediyor → ERR593 | Düzeltildi: eski paylaşım önce kapatılıp flush, sonra kendi görünümü yazılıyor; regresyon testi; tarayıcıda yeniden denendi |
| 2 | Fable | KÜÇÜK | Gizli kartın boyutu büyütülünce sahneye kırpılmıyor → ERR591 | Düzeltildi: `setSize` sonrası `clampRect` (gizli kart dahil); jest; tarayıcıda denendi |
| 3 | Fable | KÜÇÜK | Paylaşma hakkını kaybeden sahip kendi paylaşılmış görünümünde kilitleniyor (her PUT 403) | Düzeltildi: taslak `shared = canShare && OWN && shared`; BE `shared=false` ile sahibin paylaşımını kapatıyor (test + doküman) |
| 4 | Fable | KÜÇÜK | Dosya silme işlem içinde (S3/Local'da tutarsızlık riski) | Düzeltildi: silme `afterCommit`'te, ayrı `REQUIRES_NEW` işlemde; yükleme geri dönerse sahipsiz nesne bilinen sınır (doküman) |
| 5 | Fable | KÜÇÜK | Eşzamanlı medya bırakma/bağlama yarışı → `media: null` | Kabul (hata üretmiyor) |
| 6 | Fable | KÜÇÜK | Lisanssız kartlar PUT'ta kalıcı siliniyor; FE'deki koruma yolu ölü | Düzeltildi: BE `LocationLayout.keepUnlicensed` mevcut lisanssız kartları koruyor; FE yolu kaldırıldı |
| 7 | Fable + yetki | KÜÇÜK / Low | Denetçi kişisel görünüm kaydedip medya yükleyebiliyor (okuma rolleri) | Kabul: Faz 1 tercih kaydıyla tutarlı; kullanıcı × tesis başına en çok 2 medya |
| 8 | Fable | KÜÇÜK | Yükleme/indirmede 25 MB'a kadar bellekte birden çok kopya | Kabul: dağıtım notu (eşzamanlı ilk indirme); ileride stream/Range |
| 9 | Fable + tarayıcı | KÜÇÜK | Paylaşım çipi, video düğmesi ve konumlandırma ipucu kartlarla çakışıyor; oran ilk yüklemede sıçrıyor | Düzeltildi: üçü sahne altındaki satıra taşındı; oran medya kimliğine göre önbellekte |
| 10 | Fable | KÜÇÜK | Eskimiş yorumlar (`CARD_SIZES`, `FileStoreRepository`), 05'te `serverData=true` | Düzeltildi |
| Y1 | yetki | Low | Medya GET tesis erişimi yoksa 403, yoksa 404 → medya id varlığı sızıyor | Düzeltildi: tesis erişimi yoksa da 404 ERR594 |
| Y2 | yetki | Low | = #7 | Kabul |

## Düzeltmeler sonrası doğrulama
- BE: `Home*` 143/143 (6 yeni test), tam tur 2896 test, hata yok (geliştirici); backend yeniden başlatıldı.
- FE: location-view jest 34/34, home 116/116; ESLint 0 hata; `tsc`'de yalnız bu dalda değişmemiş `specs/index.spec.tsx` hatası; korunan dosyaların diff'i boş; TR/EN 79/79.
- Tarayıcı: #1, #2, #9 yeniden denendi, geçti (06).
- Direktör: BE `Home*` 143/143 BUILD SUCCESS; FE home jest 116/116, ESLint temiz.

## Düzeltme doğrulaması (Fable 5.2 high, ikinci tur)
KRİTİK/ÖNEMLİ yok; #1, #2, #3, #4, #6 ve Y1 "kapandı"; FE portal hedefi widget başına (aynı sayfada birden çok
widget çakışmaz), oran önbelleği sızıntısız. Hüküm: commit'e hazır.

| # | Önem | Bulgu | İşlem |
|---|---|---|---|
| D1 | KÜÇÜK | `afterCommit` + `REQUIRES_NEW` silme yolu otomatik testte gerçek işlemle koşmuyor | Direktör dev ortamında elle doğruladı: ara medya (id 3) soft-delete, `file_store` 242 commit sonrası silindi, log "Dosya file_store tablosundan silindi" |
| D2 | KÜÇÜK | Silme ikinci havuz bağlantısı alıyor; hata `log.warn` ile yutuluyor, Database deposunda sahipsiz satır kalabilir | Kabul (seyrek işlem); dağıtım notu |
| D3 | KÜÇÜK | Korunan lisanssız kartlar lisans geri gelince görünür kartlarla çakışabilir; konumlandırmada "Konumu Kaydet" ERR591 verebilir | Sonraki tura (lisans kaybı + geri gelme yerelde yok) |
| D4 | KÜÇÜK | Paylaşma hakkını kaybeden sahip kaydedince paylaşım uyarısız kapanıyor | Sonraki tura (Drawer bilgi notu) |
| D5 | KÜÇÜK | Paylaşım/video yokken konumlandırmaya girince alt satır belirip sahne 36 px küçülüyor | Kozmetik, sonraki tura |
