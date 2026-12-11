# 05 — Geliştirme Raporu (frontend): IS-202612032133 kategori3-tasima-parametreleri

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend/.claude/worktrees/is-202612032133` (yerel `develmaster`'dan açıldı;
  `node_modules` ana kopyaya symlink)
- **Dal:** `feature/IS-202612032133-kategori3-tasima-parametreleri` (commit yok)
- **Uygulama:** `platform/carbon` (başka uygulamaya ve `libs/`'e dokunulmadı)
- **Görevler:** G-6, G-7, G-8, G-9

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-7, KK-35 | Seçim listeleri veriden gelir, FE değişikliği gerekmedi. `IUnit` tipine sözleşme §1 alanları eklendi: `identifier`, `inputKind`, `methodNote`, `arg0Help…arg3Help`. | `types/calculation-form.d.ts` |
| KK-30 | E-1: GHG kaynağı tanımında seçili step4'ün `inputKind` değeri `FREIGHT_SPLIT` ya da `SHUTTLE` ise "Form Verileri" kartında, seçicilerin altında `Alert info` görünür. Not kapatılamaz ve kaydı engellemez. Seçim değişince hemen görünür ya da kaybolur. Liste yüklenirken görünmez. Step4 listesi birim seçicisiyle aynı sorgudan, önbellekten okunur. | `views/ghg-source/create/components/ghg-source-data.tsx`, locale `ghg-source.ts` (tr/en) `create.transportCopyNotice.{title,freight,shuttle}` |
| KK-3, KK-4, KK-8, KK-9 | E-2: Birimde tanımlı 2 ya da 4 alan sütun olarak çıkar. Sütun tanımları tek döngüde kuruldu; genişlik, hizalama ve sayı biçimi aynı kaldı. 4. alan (arg3) zaten destekleniyordu. | `calculate-form/consumption-data/index.tsx` |
| KK-15 | E-2: `schema.shape` hatası düzeltildi. Artık tanımlı **her** alan zorunlu (bütün birimler, sıfır geçerli). Boş alan varsa `missingArgument` uyarı snackbar'ı ilk eksik alanın etiketini ve dönemini gösterir, diyalog ilerlemez. Çok alanlı birimde (≥ 2 alan) yeni dönem satırının alanları "0" yerine boş açılır; boş hücre "0,00" yerine boş görünür. Su ayak izi formlarının davranışı değişmedi (boş açılma `emptyMultiArgDefaults` ile açılan bir seçenek). | `calculate-form/index.tsx`, `consumption-data/index.tsx`, `consumption-data/reducer.ts`, locale `calculate.ts` `form.missingArgument` |
| KK-16 | Ekranda negatif değer girilemez: mevcut giriş bileşeni "-" almaz, onay diyaloğunda `allowNegative={false}`. Sunucudan gelen `ERR064` mevcut `errorMutationMiddleware` ile gösterilir. | `approve-emission-dialog.tsx` |
| KK-28, KK-29 | E-2: `arg{n}Help` doluysa sütun başlığında ⓘ ikonu ve `Tooltip` (arrow, top) görünür. Desen `deviation-threshold-field.tsx` ile aynıdır. `methodNote` doluysa `CardHeader` ile tablo arasında `Alert info` görünür. Metinler backend'den gelir; FE'de `methodNotice.*` anahtarı yoktur (K-2). | `consumption-data/index.tsx`, `calculate-form/index.tsx` |
| KK-12, KK-13, KK-14, KK-25, KK-26 | E-3: `activityAmount` doluysa "Faaliyet miktarı: {value} {activityUnit}" çipi görünür (`primary`, soft). `rowCount ≥ 2` ise alan çipleri yerine "{n} satır" çipi gösterilir. Excel önizlemesinde `consumptionList[].rowCount`, kaydetme isteğine yanıttaki değerle aynen aktarılır (§4). | `calculation-results/use-emission-table-data.tsx`, `result-table-row.tsx`, `components/ghg-source/excel-calculate-dialog.tsx` |
| KK-8 (E-3), KK-27 | Alan çipleri birimde tanımlı her alanı (arg3 dahil) değeri 0 olsa da gösterir. Bir alan, `argNDto` doluysa tanımlı sayılır. Tek alanlı, `STOK_` ve özel formüllü birimlerde (`activityAmount` null) miktar çipi görünmez; hücre bugünkü gibi kalır. | `use-emission-table-data.tsx` |
| KK-32, KK-33 | `activityAmount` doluysa sapma tek satırdır: tooltip'te "Faaliyet miktarı ({unit}): ±X% (…)". Kayıt öncesi sapma onayında mevcut ve önceki değer görünür (`activityAmountDeviation`). Uyarı rengi miktar çipine uygulanır. Diğer birimlerde alan bazlı gösterim aynen kalır. | `use-emission-table-data.tsx` |
| KK-34 | Excel önizlemesinde açıklama alanı, yanıttaki birleşik `description` ile dolu açılır. Her yeni önizlemede sonuç adımı `key` ile yeniden kurulur; böylece yeni açıklama da görünür. | `excel-calculate-dialog.tsx` |
| KK-19 | E-4: Alanlar indeksle değil, `arguments[].argument` (ARG_n → argn) ile eşlenir; kod yoksa sıraya düşer. Alanlar mevcut değerleriyle dolu açılır ve zorunludur: boş alanda `missingArgument` (alan + onaylanan dönem) alan altında görünür, kayıt gönderilmez. `rowCount ≥ 2` ise "{n} satır" çipi görünür, alanlar `disabled` olur ve `arg0…arg3` null gönderilir (değişmez); açıklama ve dönem düzenlenebilir kalır. | `views/admin/pending-approvals/components/approve-emission-dialog.tsx`, `services/pending-emission/types/index.ts` |
| KK-15, KK-21 | E-5: Admin kayıt güncellemede "Hesapla" ve "Kaydet" öncesinde tanımlı her alan zorunlu (`missingArgument` snackbar'ı). Boş hücre artık "0" gibi görünmez. Kopyada 2, Servis'te 4 sütun mevcut `argNUnit` mantığıyla gelir. | `views/admin/emission-records/components/emission-update-dialog/index.tsx` |

Tipler (G-6):
- `IEmissionList`: `activityAmount`, `activityUnit`, `rowCount`, `activityAmountDeviationPercent`,
  `activityAmountDeviation`.
- `ConsumptionList`: `rowCount`.
- `PendingEmissionArgumentDto`: `argument`.
- `PendingCompanyEmissionDto`: `rowCount`.

Eski backend'e karşı kırılmasın diye hepsi isteğe bağlıdır (`?`).

Locale (tr/en):
- `ghgSource.create.transportCopyNotice.{title,freight,shuttle}`
- `calculate.calculateDialog.form.missingArgument`
- `calculate.calculateDialog.results.{activityAmount,activityAmountDeviation,rowCount}`

**Değişen dosyalar (15):** 4 locale, 2 tip, 9 bileşen/view. Hepsi `platform/carbon` altında.

## QA için ekran yolları (carbon, basePath `/carbon`)
- E-1: `/ghg-source/create/{grupId}`. 3.1/3.2 kopya birimi ya da 3.3 "Otobüs (Servis)" → "Yolcu x km" seçilir.
- E-2/E-3: `/calculate` → kaynak → tesis/yıl → "Hesapla" diyaloğu (1. ve 2. adım).
- E-3 Excel: GHG kaynağı listesi → "Excel ile Hesapla" (veri girişçisi).
- E-4: `/admin/pending-approvals` → onay diyaloğu.
- E-5: `/admin/emission-records` → kayıt güncelleme (ROLE_ADMIN).

## Doğrulama
Komutlar worktree içinde çalıştırıldı:
- `npx eslint --fix <değişen .ts/.tsx>` → 0 hata. 5 uyarının hepsi önceden vardı (`any`, `exhaustive-deps`).
- `npx prettier --write` ardından `npx prettier --check <değişen 15 dosya>` → "All matched files use Prettier code
  style!"
- `npx nx lint carbon --skip-nx-cache` → 0 hata, 182 uyarı. Uyarılar önceden vardı; lint ek dosya değiştirmedi.
- `npx tsc -p platform/carbon/tsconfig.json --noEmit` → yalnız önceden var olan
  `platform/carbon/specs/index.spec.tsx(4,18) TS2307` hatası çıktı. Değişen dosyalarda hata yok.
- Test: carbon'da bu ekranlar için birim testi yok (`specs/index.spec.tsx` zaten bozuk). Uçtan uca deneme (lokal-e2e)
  backend G-1…G-4 bittikten sonra QA'da yapılmalı.

## Sözleşmeden sapma
Yok. Uç yolları ve alan adları §1, §4, §5, §6 ve §7 ile birebir aynıdır. Tasarımdan iki küçük uygulama farkı var:
- **Locale parametre biçimi:** Tasarımda `{{field}}` / `{{n}}` yazıyor. next-intl ICU biçimi kullandığı için kodda
  `{field}` / `{n}` kullanıldı. Görünen metin aynıdır.
- **E-4 alanları dolu açılır:** Bugün onay diyaloğundaki alanlar boş açılıyor ve "null = değiştirme" anlamına geliyor.
  "Her alan zorunlu" kuralıyla birlikte boş açılsalardı onaylayan her değeri yeniden yazmak zorunda kalırdı. Bu
  yüzden alanlar mevcut değerlerle dolu açılır. Değiştirilmeyen değer aynen geri gönderilir; sonuç değişmez.
  Birleşmiş Excel kaydında (`rowCount ≥ 2`) null gönderilir.

## Açık noktalar
- **R-3 (aynı sürümde yayın):** FE, onay diyaloğunda `argument` alanını bekler. Eski backend'e karşı indeks sırasına
  döner; bu bugünkü (HashSet sıralı) davranıştır.
- **Excel önizlemesine dönüş:** Diyalog geri dönüp yeni dosya yüklenirse sonuç adımı sıfırlanır; 2. adımda eklenen
  kanıt dosyaları da temizlenir. Önceden eski açıklama ve ekler yeni önizlemede kalıyordu.
- **Ay adı:** Ekrandaki `missingArgument` mesajındaki ay adı, tablonun dönem sütunuyla aynı biçimdedir
  (`date-fns` `MMMM`, mevcut davranış).
- **Uçtan uca doğrulama yapılmadı:** Kontroller yalnız tip, lint ve biçim düzeyinde. Backend ek alanları döndüğünde
  QA şunları doğrulamalı: tooltip/yöntem notu (KK-28/29), miktar çipi ve sapma (KK-32/33), "{n} satır" çipi
  (KK-12/13/14).

## İnceleme düzeltmeleri (07-inceleme.md)
| Bulgu | Düzeltme | Dosya |
|---|---|---|
| B-4 (önemli, KK-32/33) | Faaliyet miktarı çipi yalnız eşik aşıldığında `warning` olur: renk koşulu `activityAmountDeviationPercent != null && item.hasDeviation`. Backend yüzdeyi eşikten bağımsız dolduruyor; eşik aşılmazsa çip `primary` kalır (E-3). Tooltip ve kayıt öncesi sapma listesi zaten `hasDeviation`'a bağlı; değişmedi. | `calculation-results/use-emission-table-data.tsx` |
| B-11 (küçük) | `argHelps` `useMemo([unit])` ile sabitlendi; sütun tanımları artık her render'da yeniden kurulmuyor. | `calculate-form/index.tsx` |

- Alan çiplerindeki aynı eski koşul (`argNDeviationPercent != null`) bu işte değiştirilmedi. İnceleme bunu ayrı küçük iş
  olarak bıraktı; mevcut tek alanlı birimlerin davranışına dokunur.
- B-3'ün FE kısmı (onay diyaloğunun canlı denenmesi) QA'ya ait; kod değişikliği gerekmedi.
- **Doğrulama:** iki dosya için şunlar çalıştırıldı:
  - `npx eslint --fix` → 0 hata; 2 uyarı önceden vardı (`any`).
  - `npx prettier --check` → temiz.
  - `npx tsc -p platform/carbon/tsconfig.json --noEmit` → iki dosyada hata yok.

  Dev sunucusuna (4201) dokunulmadı. QA KK-32 senaryosunda (%0 sapma) çipin `primary` kaldığını ekranda doğrulamalı.
