# 05 — Geliştirme Raporu (frontend): IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend` · `sustable-frontend/.claude/worktrees/is-202611231305` (uygulama: `platform/carbon`; `node_modules` ana kopyaya sembolik bağ)
- **Dal:** `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme` (yerel `develmaster`'dan; commit yok)
- **Görevler:** G-9, G-10, G-11, G-12, G-13 (G-14 bu turda yok)
- **Admin (`sustable-admin`):** görev yok, dokunulmadı.

## Yapılanlar

Ortak altyapı (G-9, G-10, G-11):
- `EmissionFormProvider` bağlamına `stepKinds` (`step1`, `step2`) ve `setStepKind` eklendi. Adım 1 ve Adım 2 girdileri seçili
  öğenin `kind` değerini bağlama yazıyor; kategori/dönem değişince ve girdi kaldırılınca sıfırlanıyor.
- Adım etiketi artık sabit anahtar ya da `(context) => anahtar` olabilir (`EmissionStepLabel`, `resolveStepLabel`). Diğer
  formların sabit etiketleri değişmedi.
- Ön yüz adım kimliğine/önekine bakmıyor; yalnız sözleşmedeki `kind` ve `newSourceClosed` alanlarına bakıyor.

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-31 (G-9, E-1) | 1.4 formunda etiketler seçili Adım 1'in `kind === "OIL_GAS_FUGITIVE"` değerine göre değişiyor: Adım 1 seçilmeden "Kaynak Türü", petrol sektöründe "Kaçak Emisyon Kaynağı / Faaliyet / Ürün", soğutucuda bugünkü "Cihaz Tipi / Gaz Tipi / Cihaz Dolum Durumu"; Adım 4 her iki durumda "Birim". Hesap diyaloğunda da aynı form tanımı kullanıldığı için kural aynı. ISO rapor tablosu başlıklarına dokunulmadı. | `components/emission-form/forms/direct-emissions/fugitive-emission.tsx`, `emission-form-context.tsx`, `utils/labels.ts`, `utils/form.tsx`, `inputs/step1…3.tsx`, locale `common/emission-form.ts` (`sourceType`, `fugitiveSource`, `fugitiveActivity`, `fugitiveProduct`) |
| KK-26, KK-27, KK-68, KK-71 (G-10, E-2) | Adım 2 `kind` `FLARE_PRODUCTION`/`FLARE_VOLUME` ise Adım 4'ün altında, formun tam genişliğinde (`gridColumn: 1 / -1`): önce `warning` `flareDoubleCountingWarning` (tüm flare), sonra 8 px (`spacing={1}`) boşlukla `info` `flareProductionBasisWarning` (yalnız `FLARE_PRODUCTION`). Hacim bazlıda yalnız çift sayım uyarısı. Uyarılar Adım 4 gizli olsa da (hesap diyaloğu) görünür. "Flare" araması MUI Autocomplete'in mevcut "içerir" filtresiyle yapılır; ad metni ve `isDefault` gizlemesi veriye bağlı (aşağıda açık nokta). | `inputs/flare-warnings.tsx` (yeni), `inputs/step2.tsx`, `inputs/step4.tsx`, locale `common/emission-form.ts` |
| KK-72 (G-10) | Kaynak bazlı "Excel indir" dosyası backend'de üretiliyor; ön yüz yalnız adım kimliklerini gönderiyor (`components/ghg-source/download-excel-dialog.tsx`). Arg sütun başlığı backend/G-3 verisinin argüman adından gelir; ön yüz değişikliği gerekmedi. QA G-3 verisiyle dosyada doğrulamalı. | — |
| KK-52, KK-79, KK-144 (G-11, E-3) | `includeId` tüm adım sorgularına (`step1…step4`) `defaultValue` varsa gönderiliyor; mevcut kaynak kendi kapalı seçimini kaynak tanımında, hesap diyaloğunda, Excel indir diyaloğunda ve senaryo diyaloğunda (ortak girdiler) görür. Hesap formunun birim sorgusu (`calculate-form/index.tsx`) da kaynağın `emissionStep4.id`'sini `includeId` olarak gönderir; aksi hâlde kapalı birimde faaliyet tablosu açılmazdı. `newSourceClosed=true` ve yeni tanımda (`defaultValue` yok) Adım 1 sorgulanmıyor, kırmızı "veri bulunamadı" snackbar'ı çıkmıyor; Veritabanı alanının altında tam genişlikte E-3 `info` Alert'i (`newSourceClosedInfo`) gösteriliyor. Kapalılık bilgisi `DatabaseInput` ile aynı sorgu anahtarından okunuyor (ek istek yok, yarış yok). 4.1 "Ham Petrol (bbl)" seçeneğinin listede görünmemesi backend filtresiyle (S-1…S-3) olur. | `inputs/use-new-source-closed.ts` (yeni), `inputs/database.tsx`, `inputs/step1…4.tsx`, `utils/form.tsx` (Adım 1'e `tierId`), `services/inventory/types/forms/calculate.ts`, `services/inventory/query/forms/step1.ts`, `step2.ts`, `types/calculation-form.d.ts`, `views/calculate/create/calculate-dialog/calculate-form/index.tsx` |
| KK-51 (G-11 + G-12, E-3/E-4) | Ham petrolde tek sayı sütunu: `ConsumptionData` sütunları birimin `arg0…arg3` alanlarından üretildiği için G-4 verisiyle kendiliğinden tek sütun olur (ön yüz değişikliği gerekmedi). Argüman zorunluluğu: "Hesapla"da birimin tanımladığı her argüman her dönem satırında denetleniyor; boşsa istek gönderilmiyor, boş hücreler `error.main` çerçeveyle işaretleniyor (tooltip "Bu alan zorunludur"), tek `error` snackbar ilk eksik satırı ve argümanı veriyor (`argRequired`); hücre doldurulunca işaret kendiliğinden kalkıyor (satırlardan canlı hesap). Negatif değer `argNegative`. **0 geçerli**, uyarı yok (İA yanıtı 6). Atılan `schema.shape(...)` ve yakalanmayan `validate` kaldırıldı; sayı çevirme locale'a duyarlı `numeral` ile sürüyor (lessons.md 2026-02-24 kuralı). Eski `arg0…2Required` anahtarları (kullanılmıyordu) yerine `argRequired`, `argRequiredCell`, `argNegative`. | `calculate-form/consumption-data/validate.ts` (yeni) + `validate.spec.ts` (yeni), `calculate-form/consumption-data/index.tsx`, `calculate-form/index.tsx`, locale `common/emission-form.ts` |
| KK-116 (G-13, E-5) | Talep diyaloğuna "Başlangıç tarihi"nden sonra `reasonType` (`RHFSelect`: Faktör düzeltmesi / GWP güncellemesi / Diğer) ve `reasonDescription` (`RHFMultilineTextField`, 2–4 satır, ipucu metni, kırpılmış 5–500, `maxLength=500`); ikisi de zorunlu, istekle gönderiliyor (S-6). Listede "Kategoriler"den sonra **Neden** sütunu (tür; açıklama tooltip'te; eski talepte "—"). Detay özetinde "Neden: tür — açıklama". Satır tablosunda **Önceki faktör / Yeni faktör** sütunları (`oldEmissionConstantName` / `newEmissionConstantName`; `constantChanged=false` ise "—"); başlıklarda "tCO2e" → "tCO₂e". | `services/emission-recalculation/types/index.ts`, `views/admin/emission-recalculation/components/create-recalculation-dialog.tsx`, `recalculation-table.tsx`, `detail/index.tsx`, `detail/item-table.tsx`, locale `emission-recalculation.ts` |
| KK-118 (G-13) | Detay özetine Önceki toplam, Yeni toplam (3 ondalık, binlik ayırıcı, "tCO₂e"), Fark (işaretli), Yüzde fark (2 ondalık, işaretli; `null` → "—"). Yalnız `COMPLETED` / `COMPLETED_WITH_ERRORS` iken değer; öncesinde "—". | `components/status.ts` (`hasTotals`, `fTotal`, `fSignedPercent`, `EMPTY_VALUE`), `detail/index.tsx` |
| KK-119, KK-145 (G-13) | Kilitli yıl durumu listede ve detayda "Kilitli — atlandı / Locked — skipped" etiketiyle (gri, `default`) görünür; detayda dört toplam alanı yerine `info` Alert ("Bu yıl CARBON kilidi nedeniyle yeniden hesaplanmadı; kayıtlar değişmedi."). Satırda yalnız backend'in `deletable`/`cancellable` bayraklarına bağlı mevcut Sil/İptal ve Detay bağlantısı var; yeniden deneme, kilit açma ya da bildirim düğmesi yok. `list.description` sonuna "Kilitli (CARBON) yıllar atlanır ve değişmez." eklendi. **Durum değeri sözleşmede yok — bkz. Sözleşmeden sapma.** | `services/emission-recalculation/types/index.ts` (`LOCKED_SKIPPED_STATUS`), `components/status.ts`, `detail/index.tsx`, locale `emission-recalculation.ts` |

## QA için ekran yolları (uygulama: carbon, basePath `/carbon`, port 4201)

- E-1 / E-2 / E-3 kaynak tanımı: `/carbon/tr/ghg-source/create` (1.4 kaçak, 1.1 sabit yanma › IPCC 2006 › Enerji Sektörü › Flare, 5.1 alt kategorileri)
- E-1…E-4 hesap diyaloğu: `/carbon/tr/calculate` › kaynak satırı › hesap diyaloğu adım 1 (boş hücre için bir argümanı silip "Hesapla")
- Kaynak bazlı Excel indir: `/carbon/tr/calculate/source/[id]` › "Excel indir"
- E-5: `/carbon/tr/admin/emission-recalculation` ve `/carbon/tr/admin/emission-recalculation/[id]` (ROLE_ADMIN)
- en arayüz için `/carbon/en/...`

## Doğrulama
Tümü worktree içinde çalıştırıldı.
- `npx prettier --check <değişen 30 dosya>` → "All matched files use Prettier code style!"
- `npx nx lint carbon --skip-nx-cache` → 0 hata, 178 uyarı (proje geneli). Değişen dosyalarda 14 uyarı; hepsi önceden var olan
  `exhaustive-deps` / `no-explicit-any` uyarıları. Lint düzeltmesi yalnız bir satırı yeniden biçimledi, içerik değişmedi.
- `npx tsc -p platform/carbon/tsconfig.json --noEmit` → yalnız `platform/carbon/specs/index.spec.tsx(4,18) TS2307`. Bu hata
  değişiklikler stash'lenmiş `develmaster` hâlinde de var (önceden var olan, bu işle ilgisiz).
- `npx nx test carbon --testFile=validate.spec.ts` → PASS, 5/5 (zorunlu argüman, 0 geçerli, negatif, tanımsız argüman, boş metin).
- Tarayıcıda uçtan uca deneme yapılmadı. Backend G-2/G-7 uçları hazır olmadığı için QA'nın G-3/G-4/G-7 verisiyle denemesi gerekiyor.

## Sözleşmeden sapma
- **Kilitli yıl durum değeri (KK-119, KK-145):** `04-gorev-dagilimi.md` S-7 "yeni durum değeri ya da alan bu sürümde sabitlenmedi"
  diyor ve "Değişiklik kaydı"nda güncelleme yok. Direktör yönergesiyle ("kilitli yıl listede 'kilitli — atlandı' görünür") ön yüz
  hazırlandı ve tek bir sabite bağlandı: `EmissionRecalculationStatus` içine **geçici** `LOCKED_SKIPPED_STATUS = "SKIPPED_LOCKED"`
  (`services/emission-recalculation/types/index.ts`). Locale anahtarı da `status.SKIPPED_LOCKED`. **Proje Yöneticisi değer adını
  sözleşmeye yazmalı ve backend (G-7) aynı değeri dönmeli**; farklı bir ad ya da ayrı bir alan seçilirse sabit ve iki locale anahtarı
  değişir. Değer gelmezse ekran bugünkü gibi çalışır (yalnız bu durum hiç görünmez).
- Başka sapma yok. Uç yolları ve alan adları S-1…S-8'deki gibi; `/api/v1` öneki yazılmadı; uydurma alan eklenmedi.

## Açık noktalar
- **Doğrulama metni (tasarımda yok):** açıklamanın 500 karakter üst sınırı için "Açıklama en fazla 500 karakter olabilir / Description
  must be at most 500 characters" eklendi; alan zaten `maxLength=500` olduğundan pratikte görünmez. Boş açıklama da "en az 5 karakter"
  metniyle reddediliyor.
- **`{period}` biçimi:** `argRequired` metninde dönem tasarım örnekleriyle aynı olacak şekilde satırın ham değeriyle yazılıyor (yıllık
  "2025", aylık "2025-03"). `formatPeriod` aylıkta "Mart 2025" ürettiği için kullanılmadı; istenirse tek satırlık değişiklik.
- **Excel indir diyaloğu:** mevcut kaynakta (Adım 4 varsayılanı varken) form zaten tümüyle gizli; E-2 uyarıları orada görünmez (bugünkü
  davranış korunuyor). Kaynak tanımında ve hesap diyaloğunda görünür.
- **KK-26 "Default" gizlenmesi:** `isDefault` yalnız tam "Default"/"Varsayılan" adını gizler; en arayüzde Adım 2'nin gizlenmemesi G-3'teki
  `ACTIVITY_ENGLISH` düzeltmesine bağlı. Ön yüzde değişiklik gerekmedi; QA en arayüzde "Flare" aramasıyla üç seçeneği doğrulamalı.
- **Veri bağımlı doğrulamalar:** G-10 ← G-3 (flare adları, `kind`), G-11 ← G-4 (bbl birimi, tek sütun, 470 ve IPCC yanma kapatması,
  `newSourceClosed`), G-13 ← G-7 (neden alanları, toplamlar, faktör adları). Backend hazır olunca QA bu ekranları gerçek veriyle denemeli.
- **Geriye uyumluluk:** S-6'daki zorunlu `reasonType`/`reasonDescription` nedeniyle bu carbon sürümü backend G-7 ile birlikte dağıtılmalı.
- **G-14 (tpao provası)** bu turda yapılmadı.

## QA turu 1 (2026-11-23)

Worktree: `sustable-frontend/.claude/worktrees/is-202611231305`, dal `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme`, uygulama `platform/carbon`.

### H-3 (KK-51) — 0 faaliyet verisi sonuç tablosunda görünmüyordu
- **Kök neden:** `calculation-results/use-emission-table-data.tsx` argüman varlığını değerin doğruluğuyla ölçüyordu
  (`firstItem.arg0 && …`); `arg0 = 0` olunca "Faaliyet Verisi" başlığı ve çipi hiç üretilmiyordu. Ayrıca `hasArgs1/2`
  `arg0Dto`'ya bakıyordu (yanlış alan).
- **Düzeltme:** varlık `value != null && dto?.text` ile ölçülüyor (`hasArg`), her argüman kendi `argNDto`'suna bakıyor.
  0 değeri çipte "Ham petrol miktarı (bbl): 0,00" olarak görünür.
- **Aynı desen, aynı ekran:** "Toplam" satırı `.filter(Boolean)` ile 0 toplamlı sütunları düşürüyordu (QA ekran
  görüntüsündeki boş Toplam satırı). Toplam ve satır hücreleri artık başlıktaki sütun bayraklarıyla (`hasCo2/hasCh4/hasN2o/hasWtt`)
  kuruluyor; 0 olan hücre düşmüyor, sütun kayması olmuyor. Gaz sütununun görünürlük kuralı (ilk satırdaki değere göre) değiştirilmedi.
  Önlenen emisyon satırında toplam `!= null` ile biçimleniyor. Satır tipleri açık yazıldı (`ResultRow`/`ResultTableData`), çünkü
  daraltılan tip birleşimi `index.tsx`'te `deviations` alanını kaybettiriyordu.
- **Tarama:** dalın değiştirdiği bileşenlerde (`consumption-data`, `emission-recalculation/*`, `emission-form/*`) sayısal değer için
  falsy kontrol yok; değerler `?? EMPTY_VALUE` / `!= null` ile ele alınıyor. Dal dışı `simulation/view/add-scenario-dialog.tsx`
  eşleşmeleri birim argüman adına (metin) bakıyor, dokunulmadı.

### H-4 (KK-116) — "Faktör Düzeltmesi" / "Faktör düzeltmesi"
- **Kök neden:** metin iki dilde de tasarımdaki gibi ("Faktör düzeltmesi" / "Factor correction"); `@sustable/mindash` `RHFSelect`
  seçili değere `textTransform: "capitalize"` uyguluyor.
- **Düzeltme:** yalnız neden seçiminde `sx={{ "& .MuiSelect-select": { textTransform: "none" } }}`; ortak bileşen değiştirilmedi
  (başka ekranları etkilememek için). Diğer neden türleri ve en metni de çeviri dosyasındaki gibi görünür.

### Değişen / eklenen dosyalar
- `platform/carbon/src/views/calculate/create/calculate-dialog/calculation-results/use-emission-table-data.tsx`
- `platform/carbon/src/views/calculate/create/calculate-dialog/calculation-results/use-emission-table-data.spec.ts` (yeni)
- `platform/carbon/src/views/admin/emission-recalculation/components/create-recalculation-dialog.tsx`

### Doğrulama
- `npx prettier --check` (3 dosya) → temiz.
- `npx eslint` (değişen dosyalar) → 0 hata, 0 uyarı.
- `npx nx lint carbon` → 1 hata, 178 uyarı. Tek hata `platform/carbon/next-env.d.ts` (triple-slash `./.next/types/routes.d.ts`):
  dosya git'te izlenmiyor, worktree'de çalışan carbon dev sunucusu yeniden üretiyor; bu işin kodu değil (ilk turda 0 hataydı).
- `npx tsc -p platform/carbon/tsconfig.json --noEmit` → yalnız önceden var olan `specs/index.spec.tsx(4,18) TS2307`.
- `npx nx test carbon --testFile=use-emission-table-data.spec.ts` → PASS 3/3 (0 faaliyet verisinde sütun ve çip, tanımsız argümana
  çip yok, Toplam satırı başlık sütunlarıyla aynı uzunlukta). `validate.spec.ts` → PASS 5/5.
- Tarayıcıda yeniden denenmedi; dev sunucusu (4201) sıcak yeniden yükleme ile değişiklikleri almış olmalı.

### QA için yeniden deneme
- H-3: `http://localhost:4201/carbon/tr/calculate` → "QA-IS-202611231305 ham petrol bbl" kaynağı, 2025, miktar 0 → Hesaplama Sonuçları:
  "Faaliyet Verisi" sütunu ve "Ham petrol miktarı (bbl): 0,00" çipi, Toplam satırı dolu.
- H-4: `http://localhost:4201/carbon/tr/admin/emission-recalculation` → Talep oluştur → Neden türü "Faktör düzeltmesi" seçili hâlde de
  küçük harfle; en arayüzde "Factor correction".
