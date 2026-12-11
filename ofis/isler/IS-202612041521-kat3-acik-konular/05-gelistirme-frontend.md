# 05 — Geliştirme Raporu (frontend): IS-202612041521 kat3-acik-konular

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend` → `sustable-frontend/.claude/worktrees/is-202612041521`
  (`node_modules` ana kopyaya sembolik bağ)
- **Dal:** `feature/IS-202612041521-kat3-acik-konular`
- **Görevler:** hızlı yol — KK-1…KK-6 (frontend payı)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1, KK-2, KK-3 | `IEmissionListItem`'a sözleşmedeki `arg0HasDeviation…arg3HasDeviation` (boolean) eklendi; `getArgs` her alana `hasDeviation` (`argNHasDeviation ?? false`) taşıyor. Alan çipi rengi `!hasActivityAmount && arg.hasDeviation ? "warning" : "default"` oldu (önceden `arg.deviationPercent != null`). %0 sapmada bayrak `false` → `default`; eşiği aşan alan `warning`; çok alanlı birimde yalnız bayrağı `true` olan alan renklenir. | `platform/carbon/src/views/calculate/create/calculate-dialog/calculation-results/use-emission-table-data.tsx` |
| KK-4 | Eşik tanımsızken backend tüm alan bayraklarını `false` döner; alan eksik gelirse de `?? false` ile `default`. | aynı dosya |
| KK-5 | Çarpım formüllü birimde (`activityAmount != null`) `!hasActivityAmount` koşulu alan çiplerini `default` tutar; miktar çipi B-4 kuralı (`amountHasDeviation && item.hasDeviation`) değişmedi. | aynı dosya |
| KK-6 | Doğrulandı: hesap diyaloğu (`views/calculate/create/calculate-dialog/index.tsx`) ve toplu Excel diyaloğu (`components/ghg-source/excel-calculate-dialog.tsx`, satır 217) aynı `CalculationResults` bileşenini kullanıyor; o da `useEmissionTableData`'yı çağırıyor (`calculation-results/index.tsx:77`). Tek değişiklik iki diyaloğa da uygulanır. | — |

Değişmeyenler: satır vurgusu ve tooltip `row.hasDeviation`'a bağlı (`result-table-row.tsx`); tooltip/kayıt
öncesi uyarı listesi (`deviations`) hâlâ yüzdesi dolu tüm alanları listeler (sözleşme gereği).

## Doğrulama
- `npx prettier --check use-emission-table-data.tsx` → temiz.
- `npx nx lint carbon --skip-nx-cache` → başarılı (0 hata, 182 uyarı; hiçbiri değişen dosyada değil;
  `npx eslint <dosya>` → 0 sorun). Lint dosyalarda değişiklik yapmadı.
- `npx tsc -p platform/carbon/tsconfig.json --noEmit` → tek hata önceden var ve ilgisiz:
  `platform/carbon/specs/index.spec.tsx(4,18)` — `../src/app/[lang]/page` modülü yok (dosyaya bu işte
  dokunulmadı). Değişen dosyada tip hatası yok.
- Testler: hook için birim testi yok; yazılmadı.

## Sözleşmeden sapma
Yok. Alanlar sözleşmedeki gibi `IEmissionListItem`'a eklendi (global `IEmissionList` —
`platform/carbon/types/calculation-form.d.ts` — değiştirilmedi).

## Açık noktalar
- Backend alanı eklemeden FE çalışırsa (`argNHasDeviation` gelmez) hiçbir alan çipi `warning` olmaz; satır vurgusu
  ve tooltip etkilenmez. QA backend dalıyla birlikte test etmeli.
- QA ekran yolları (carbon uygulaması): Hesaplama → Yeni hesaplama → hesap diyaloğu sonuç adımı; ve Emisyon
  kaynağı listesi → Excel ile hesapla (veri girişçisi rolü, bulk-excel önizleme) sonuç adımı.
