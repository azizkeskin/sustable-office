# 01 — Analiz: IS-202612041521 kat3-acik-konular

Yazan: IT Direktörü (hızlı yol) · Sürüm: taslak

## Amaç
IS-202612032133 kapanışında açık kalan iki konuyu kapatmak: (1) hesap sonucu tablosundaki alan çiplerinin, sapma
eşiği aşılmadığı halde uyarı renginde görünmesi; (2) toplu Excel hesaplama ucunun (`bulk-excel`) yalnız veri
girişçisi rollerine açık olmasının kasıtlı olup olmadığı ve kuralın netleştirilmesi.

## Mevcut durum

### Konu 1 — alan çiplerinde sapma rengi (koddan doğrulandı)
- BE `EmissionCalculateOrchestrator.enrichWithDeviations` (:582-697): kaynakta `deviationThreshold > 0` ise ve önceki
  kayıt varsa her alan için `argNDeviationPercent`'i **eşikten bağımsız** doldurur (sapma %0 ise `0.00`). Eşik kararı
  yalnız satır bazlı `hasDeviation`'dadır (herhangi bir alan `|sapma| ≥ eşik`).
- FE `platform/carbon/src/views/calculate/create/calculate-dialog/calculation-results/use-emission-table-data.tsx`
  (:196-202): alan çipi rengi `!hasActivityAmount && arg.deviationPercent != null ? "warning" : "default"`.
- Sonuç: eşiği tanımlı kaynakta önceki kaydı olan her dönemde, değer hiç değişmese (%0) bile tüm alan çipleri
  turuncu. Satır vurgusu, tooltip ve kayıt öncesi uyarı `hasDeviation`'a bağlı olduğu için doğru çalışıyor; yalnız
  çip rengi yanlış. Tasarım E-3 (IS-202612032133 `03-tasarim.md`) uyarı rengini yalnız eşik aşılınca öngörür.
- Faaliyet miktarı çipi (çarpım formüllü birimler) aynı kusurdan IS-202612032133 B-4 ile kurtarıldı
  (`amountHasDeviation && item.hasDeviation`); orada tek değer olduğu için satır bayrağı yeterli.
- Alan çiplerinde satır bayrağı yetmez: iki alanlı birimde arg0 %0, arg1 %50 ise satır `hasDeviation=true`, ama
  yalnız arg1 çipi renklenmeli. FE alan bazında eşiği bilmiyor (sonuç yanıtında eşik yok).
- Aynı tablo iki yerden kullanılır: hesap diyaloğu (`calculate-dialog`) ve toplu Excel diyaloğu
  (`components/ghg-source/excel-calculate-dialog.tsx`).

### Konu 2 — bulk-excel rol kısıtı (yetki-denetcisi raporu)
- `EmissionCalculatorController.calculateBulkFromExcel` (`POST /emission-calculator/calculate/bulk-excel`, :149-152):
  `hasAccessCompany && hasAccessFacility && hasAnyRole('ROLE_DATA_ENTRY_ORGANIZATION','ROLE_DATA_ENTRY_COMPANY')`.
  Sınıfta sabit yerine elle yazılmış tek rol ifadesi.
- Tarihçe: satır tek commit'le geldi (`ea678db1`, 2026-04-08, "genel düzenlemeler"); aynı commit veri girişçisinin
  onay akışını (`PendingEmissionApprovalService`, `savePending`) getirdi. Gerekçe yazılı değil; uç, veri girişçisi
  önizleme akışı için eklenmiş görünüyor → **büyük ihtimalle kasıtlı**.
- Uç kayıt yapmaz (önizleme); kayıt `/calculate/save` ile yapılır (yönetici doğrudan kaydeder, veri girişçisi onaya
  düşer). Servis yönetici rolüyle de çalışır (`validateDataEntryGhgSourceAccess` yalnız veri girişçisinde kontrol eder).
- FE de aynı ayrımı yapıyor: `isDataEntry` ise bulk-excel önizleme diyaloğu, değilse eski yükleme
  (`/emission-calculator/ghg-source/import`, `USER_ROLES`, önizlemesiz doğrudan kayıt).

| Rol | bulk-excel | ghg-source/import | Ekran |
|---|---|---|---|
| ADMIN_ORG, ADMIN_COMPANY, USER_COMPANY | 403 | izinli | eski yükleme (önizlemesiz) |
| USER_ORG | 403 | 403 | buton görünür, çağrı 403 (ayrı doğrulanmalı) |
| DATA_ENTRY_ORG/COMPANY | izinli | 403 | iki aşamalı önizleme |

- Genişletme riski (`DATA_ENTRY_ROLES` sabitine geçmek): yeni IDOR yok (`ghgSourceId` şirket kapsamlı, tesis
  `hasAccessFacility` ile); FE'de yöneticinin de önizleme diyaloğuna yönlendirilmesi gerekir.

## Kabul kriterleri
- **KK-1:** Eşiği %20 olan tek alanlı kaynakta önceki ay 100, bu ay 100 girildiğinde (sapma %0) alan çipi
  `default` renktedir; satır vurgusu ve tooltip çıkmaz.
- **KK-2:** Aynı kaynakta bu ay 130 girildiğinde (sapma %30) alan çipi `warning` renktedir; tooltip ve kayıt öncesi
  uyarı bugünkü gibi çıkar.
- **KK-3:** Çok alanlı (çarpım formülü olmayan) bir birimde yalnız eşiği aşan alanın çipi `warning`, eşiği aşmayan
  alanlarınki `default` renktedir.
- **KK-4:** Eşik tanımsız (null/0) kaynakta hiçbir alan çipi `warning` olmaz (bugünkü gibi).
- **KK-5:** Çarpım formüllü çok alanlı birimlerde alan çipleri `default`, miktar çipi B-4 kuralıyla kalır (değişmez).
- **KK-6:** KK-1…KK-5 hem hesap diyaloğunda hem toplu Excel diyaloğunda aynı davranır.
- **KK-7:** bulk-excel rol kuralı değişmez: veri girişçisi rolleri izinli, ADMIN_ORG/ADMIN_COMPANY/USER_COMPANY/
  USER_ORG 403 alır (bugünkü gibi). Kural ifadesinin üstünde kararı ve gerekçeyi anlatan yorum bulunur.
- **KK-8:** Hesap yanıtında (`EmissionCalculateDetailDto`) her alan için `arg0HasDeviation…arg3HasDeviation` (boolean)
  döner: o alanın `|argNDeviationPercent| ≥ deviationThreshold` ise `true`, aksi halde (yüzde null, eşik tanımsız,
  çarpım formüllü birim dahil) `false`. Satır `hasDeviation` = alan bayraklarından herhangi biri (tek alanlı/çok
  alanlı birimde) — bugünkü değeriyle aynı kalır.

## Kararlar (◆ Onay 1, 2026-12-04)
- **S-1:** kullanıcı "Backend alan bayrağı (Önerilen)" seçti → KK-8; FE çip rengi `arg.hasDeviation`'a bağlanır.
- **S-2:** kullanıcı "Olduğu gibi kalsın (Önerilen)" seçti → KK-7; kod değişmez, yalnız açıklayıcı yorum.

## API sözleşmesi (hızlı yol; Direktör sabitledi)
- `POST /api/v1/emission-calculator/calculate` ve `/calculate/bulk-excel` yanıtındaki `consumptionList[]` (ve kayıt
  yanıtı aynı DTO'yu kullanıyorsa o da) öğesine dört alan eklenir: `arg0HasDeviation`, `arg1HasDeviation`,
  `arg2HasDeviation`, `arg3HasDeviation` — `boolean`, her zaman dolu (varsayılan `false`). Mevcut alanlar değişmez.
- Doküman: `docs/GHG_SOURCE_DEVIATION_THRESHOLD_API.md` alan tablosu ve örnekleri; gerekiyorsa
  `docs/EMISSION_INPUT_GUIDE_API.md` §'deki sapma notu.
- FE: `IEmissionListItem`'a dört alan eklenir; alan çipi rengi `!hasActivityAmount && arg.hasDeviation ?
  "warning" : "default"`. Tooltip ve kayıt öncesi uyarı listesi bugünkü gibi kalır (satır `hasDeviation` true ise
  yüzdesi dolu tüm alanlar listelenir).

## Açık sorular
- [x] S-1 — Alan bazlı eşik kararı nerede verilsin? → BE alan bayrağı
- [x] S-2 — bulk-excel'e yönetici/şirket kullanıcısı erişmeli mi? → Hayır, olduğu gibi kalır
