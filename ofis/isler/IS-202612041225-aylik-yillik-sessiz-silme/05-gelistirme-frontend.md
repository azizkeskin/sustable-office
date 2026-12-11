# 05 — Geliştirme Raporu (frontend): IS-202612041225 aylik-yillik-sessiz-silme

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend` → `sustable-frontend/.claude/worktrees/is-202612041225` (yerel `develmaster`'dan açıldı; `node_modules` ana kopyaya bağlı)
- **Dal:** `feature/IS-202612041225-aylik-yillik-sessiz-silme` (commit yok)
- **Uygulama:** `platform/carbon`
- **Görevler:** G-2

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-2, KK-5 | `CalculationResults.save()` `calculate/save` yanıtını okur; başarı snackbar'ından sonra `replacedEmissions` doluysa bilgi mesajı gösterir, sonra diyaloğu kapatır. Ekrandan hesap diyaloğu ve toplu Excel önizleme diyaloğu ikisi de bu bileşeni kullandığı için tek noktadan karşılanır. | `src/views/calculate/create/calculate-dialog/calculation-results/index.tsx` |
| KK-4 | `useUploadExcelMutation` artık `response.body.content`'i (`IEmissionSaveResult`) döndürür; `UploadExcelDialog` sonucu okuyup mesajı gösterir. | `src/services/inventory/mutation/ghg-source/upload-excel.ts`, `src/components/ghg-source/upload-excel-dialog.tsx` |
| KK-6 | `useApprovePendingEmissionMutation` dönüşü `IEmissionSaveResult` olarak tiplendi; `ApproveEmissionDialog` sonucu okuyup mesajı gösterir. | `src/services/pending-emission/mutation/approve.ts`, `src/views/admin/pending-approvals/components/approve-emission-dialog.tsx` |
| KK-9 | `BulkOperationResponse.replacedEmissions?` eklendi; `handleBulkApproveSuccess` `showBulkResult` başarı mesajından sonra aynı yardımcıyı çağırır (`bulk-reject` yoluna dokunulmadı). | `src/services/pending-emission/types/index.ts`, `src/views/admin/pending-approvals/components/pending-approvals-table.tsx` |
| KK-3, KK-8 | Liste boş, `null` ya da alan yoksa (`undefined`) yardımcı hiçbir şey göstermez; eski yanıtlarla kırılmaz. | `src/utils/replaced-emission.ts`, `src/hooks/use-replaced-emission-notice.ts` |
| IK-5 (ortak) | Mesaj kurucu (saf fonksiyon) tesis + yıl + tür (yıllık/aylık) bazında gruplar; birden çok tesis varsa satır başına `"<tesis>: "` öneki; aylar `facilityPerformance.months.{n}` ile yerelleşir ve `", "` ile birleşir; son satır `replacedEmission.reason`. Hook `notistack` ile `variant: "info"`, `autoHideDuration: 10000` gösterir (çok satır, core `errorMutationMiddleware` desenindeki gibi `div`'ler). | `src/utils/replaced-emission.ts`, `src/hooks/use-replaced-emission-notice.ts` |
| Tipler | Global `IReplacedEmission`, `IEmissionSaveResult` (yeni `types/replaced-emission.d.ts`); `ICoorparateEmissionDto.replacedEmissions?`. | `types/replaced-emission.d.ts`, `types/calculation-form.d.ts` |
| i18n | Kök seviyede `replacedEmission.{annual,monthly,reason}` tr/en. | `src/app/locales/{tr,en}/common/index.ts` |

Bütün yollar `platform/carbon/` altındadır.

## Doğrulama
- **Prettier:** değişen/yeni 14 dosyada `npx prettier --check` → temiz.
- **ESLint** (değişen dosyalar, `--fix` yalnız import sırasını düzeltti): 0 hata; tek uyarı `calculation-results/index.tsx:51` `no-explicit-any`, bu iş öncesinden var (`UseParamDisclosureReturn<any>`).
- **tsc:** `npx tsc -p platform/carbon/tsconfig.json --noEmit` → yalnız `specs/index.spec.tsx` TS2307, bu hata `develmaster`'da da var; yeni hata yok.
- **Birim testi:** `npx jest -c platform/carbon/jest.config.ts platform/carbon/src/utils/replaced-emission.spec.ts` → 6/6 geçti (boş/eksik liste, yıllık, iki ay gruplama, çok tesis öneki, çok kaynak öneki, tesis – kaynak öneki ve sıralama).
- **Çakışma denemesi:** `approve-emission-dialog.tsx`, `calculation-form.d.ts`, `pending-emission/types/index.ts` için `feature/IS-202612032133-kategori3-tasima-parametreleri` dalıyla `git merge-file` → çakışma yok. `calculation-results/index.tsx` ve locale dosyalarına o dal dokunmuyor (`common/index.ts` dokunulmadı; o dal `calculate.ts`/`ghg-source.ts`'i değiştiriyor).
- Tarayıcıda uçtan uca deneme yapılmadı (backend paralel geliştiriliyor); QA'ya bırakıldı.

## Sözleşmeden sapma
- **Yalnız yazım:** Sözleşme tablosundaki yer tutucular `{{year}}`/`{{months}}` biçimindeydi; bu depo `next-intl` (ICU) kullandığı için anahtarlar `{year}`/`{months}` ile yazıldı (ör. mevcut `pendingEmission.bulkApproveSuccess: "{success} …"`). Metin ve anlam aynı.
- `year` çeviriye metin olarak verilir; sayı verilirse ICU tr'de `2.025` biçimler.

## Açık noktalar
- **QA ekran yolları** (carbon, `/carbon/{lang}/…`):
  - KK-1/2/3: `calculate` → kaynak seç → hesap diyaloğu → Adım 2 "Kaydet".
  - KK-5: `ghg-source` listesi → toplu Excel hesap diyaloğu (`excel-calculate-dialog`) → Adım 2 "Kaydet".
  - KK-4: `ghg-source` listesi → "Excel yükle" diyaloğu (`upload-excel-dialog`).
  - KK-6: `admin/pending-approvals` → satır menüsü "Onayla".
  - KK-9: `admin/pending-approvals` → satır seç → toplu onay.
- ~~Mesajda GHG kaynağı yok~~ → PY kararıyla kapandı (aşağıdaki "Değişiklik kaydı").
- Bilgi mesajı yanıt geldikten sonra, başarı snackbar'ının ardından gösterilir (react-query'de hook `onSuccess`'i `mutateAsync` çözülmeden önce çalışır).

## Değişiklik kaydı
- **2026-12-04 — PY kararı (`04-gorev-dagilimi.md` FE mesaj kuralı):** Gruplama anahtarı tesis + GHG kaynağı + yıl +
  tür oldu. Satır öneki listedeki farklı tesis/kaynak sayısına göre: tek tesis ve tek kaynakta önek yok; birden çok
  tesiste `"<tesis>: "`; birden çok kaynakta `"<kaynak>: "`; ikisi de birden çoksa `"<tesis> – <kaynak>: "`. Adlar
  yanıttaki `facility.name` / `ghgSource.name`'den gelir. Sıralama: tesis ve kaynağın ilk görüldüğü sıra, sonra yıl,
  aynı yılda yıllık satır önce. Yanıt alanları ve locale anahtarları değişmedi.
  - Dosyalar: `platform/carbon/src/utils/replaced-emission.ts`, `platform/carbon/src/utils/replaced-emission.spec.ts`
    (çoklu kaynak, çoklu tesis + çoklu kaynak senaryoları eklendi).
  - Doğrulama: prettier temiz; eslint 0 sorun; tsc yeni hata yok (yalnız eski `specs/index.spec.tsx`); jest 6/6 geçti.

## İnceleme düzeltmeleri (Onay 2)

Kullanıcı Onay 2'de "Hepsini düzelt" dedi; `07-inceleme.md` küçük bulgularından FE'ye düşenler, güncellenen
`04-gorev-dagilimi.md` "FE bilgi mesajı (IK-5)" kuralına göre düzeltildi. Hook (`use-replaced-emission-notice.ts`)
değişmedi; bütün kural saf fonksiyonda (`buildReplacedEmissionLines`) olduğu için birim testiyle sınanıyor.

| Bulgu | Değişiklik | Dosya |
|---|---|---|
| B-2 (FE) | Öğeler gruplanmadan önce süzülür: `year` ve `month` `Number.isInteger` değilse ya da ay `0..12` dışındaysa öğe mesaja alınmaz (`months.null`, `months.13` ya da "null yılına" çıkmaz). Tesis/kaynak sayısı (önek kararı) yalnız geçerli öğelerden hesaplanır; geçerli öğe kalmazsa mesaj gösterilmez. | `platform/carbon/src/utils/replaced-emission.ts` |
| B-3 | `facility` / `ghgSource` `… \| null`, `name` `string \| null` tiplendi. Önek, boş/boşluk ya da `null` ad kısımları atılarak kurulur: tek önekte ad yoksa satır öneksiz; "tesis – kaynak" önekinde yalnız boş kısım atlanır (ör. `"Kazan: "`). `": …"` ile başlayan satır çıkmaz. | `platform/carbon/types/replaced-emission.d.ts`, `platform/carbon/src/utils/replaced-emission.ts` |
| B-4 | Gruplanmış satır sayısı 5'i (`MAX_REPLACED_EMISSION_LINES`) aşarsa ilk 5 satır, ardından `replacedEmission.more` (`count` = kalan satır), en sonda `replacedEmission.reason`. Yeni anahtar tr `… ve {count} satır daha.`, en `… and {count} more.` (ICU). | `platform/carbon/src/utils/replaced-emission.ts`, `platform/carbon/src/app/locales/{tr,en}/common/index.ts` |
| Testler | 3 senaryo eklendi: geçersiz yıl/ay (`null`, `1.5`, `13`, metin `"2025"`) atlanır, hepsi geçersizse boş; boş/`null` tesis adı ve `facility: null` önekte atlanır; 5 satırda özet yok, 8 satırda ilk 5 + `more(count=3)` + gerekçe. | `platform/carbon/src/utils/replaced-emission.spec.ts` |

Doğrulama (worktree içinde):
- **Jest:** `npx jest -c platform/carbon/jest.config.ts platform/carbon/src/utils/replaced-emission.spec.ts` → 9/9 geçti.
- **tsc:** `npx tsc -p platform/carbon/tsconfig.json --noEmit` → yalnız önceden var olan `specs/index.spec.tsx` TS2307; yeni hata yok.
- **ESLint** (değişen 6 dosya): 0 hata, 0 uyarı (yalnız eslint yapılandırmasının `no-html-link-for-pages` "Pages directory" bilgi satırı).
- **Prettier:** değişen dosyalarda `--check` temiz.

Not: `year` / `month` tipleri sözleşmedeki gibi `number` bırakıldı (görev B-3 yalnız `facility` / `ghgSource` / `name`
alanlarını kapsıyor); BE `null` dönse bile FE koruması çalışma anında devrede.
