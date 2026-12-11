# 06 — Test Raporu: IS-202612041521 kat3-acik-konular

Yazan: QA Developer · Tur: 1

## Ortam
- Dal: `feature/IS-202612041521-kat3-acik-konular` (BE ve FE iş worktree'leri, commit'lenmemiş çalışma kopyası; BE temeli d5bdb837).
- BE: `sustable-backend/.claude/worktrees/is-202612041521`; FE: `sustable-frontend/.claude/worktrees/is-202612041521`.
- Canlı ekran testi yapılamadı (ortam engeli, aşağıda). Kanıt: BE testleri + FE kod okuması (diff) + DTO/FE alan adı karşılaştırması.

## Backend test turu
- `mvn -o -q -DskipTests compile` → temiz.
- `mvn -o test -Dtest='EmissionCalculateOrchestratorDeviationTest,Kategori3GirisExcelIntegrationTest'` → 51 test, 0 hata, BUILD SUCCESS.
- Geniş tur `-Dtest='io/sustable/api/service/calculator/**/*Test,*Emission*Test,*PendingEmission*Test'` (çıktı: `/tmp/claude-1000/s/100389366081/scratchpad/x.log`) → 151 test, 0 hata/başarısızlık, BUILD SUCCESS.

## FE okuma (use-emission-table-data.tsx)
- `IEmissionListItem` dört yeni alan: `arg0HasDeviation…arg3HasDeviation?: boolean`; `getArgs` her alana `hasDeviation: argNHasDeviation ?? false` taşıyor.
- BE `EmissionCalculateDetailDto`: `private boolean arg0HasDeviation … arg3HasDeviation` — adlar FE tipiyle birebir aynı; BE testi `calculateJsonCarriesFieldFlags` JSON adlarını MockMvc ile doğruluyor.
- Çip rengi: `!hasActivityAmount && arg.hasDeviation ? "warning" : "default"`. Satır vurgusu/tooltip `row.hasDeviation`'da kaldı.
- Hesap diyaloğu ve toplu Excel diyaloğu aynı `CalculationResults` → `useEmissionTableData` bileşenini kullanıyor (FE raporu; `calculation-results/index.tsx:77` referansı).

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | Eşik %20, önceki 100 → bu ay 100 | `arg0HasDeviation=false` → çip `default`, satır vurgusu yok | BE: yüzde 0, bayrak false; FE rengi bayrağa bağlı → `default` | geçti (canlı ekran doğrulanmadı) | `EmissionCalculateOrchestratorDeviationTest`, `fieldFlagFollowsThreshold`; FE diff |
| KK-2 | Aynı kaynak, bu ay 130 | bayrak true → `warning`; tooltip/uyarı bugünkü gibi | BE: %30, true; sınır %20 true, %19,99 false, −%30 true; FE `warning` | geçti (canlı ekran doğrulanmadı) | aynı testler; FE diff |
| KK-3 | Çok alanlı, çarpımsız: arg0 %0 / arg1 %50 | yalnız arg1 `warning` | BE: yalnız `arg1HasDeviation=true`, satır true; FE alan başına bayrak | geçti | `DeviationTest` KK-3 iki senaryo; FE `getArgs` |
| KK-4 | Eşik null/0 | hiç `warning` yok | BE erken dönüş, tüm bayraklar false (null ve 0); FE `?? false` | geçti | `DeviationTest` KK-4; `fieldFlagFalseWithoutThreshold` |
| KK-5 | Çarpım formüllü birim | alan çipleri `default`, miktar çipi B-4 kuralıyla | BE alan bayrakları hep false, miktar sapınca satır true; FE `!hasActivityAmount` koşulu ve miktar çipi (`amountHasDeviation && item.hasDeviation`) değişmedi | geçti | `DeviationTest` KK-5; KK-32 testi; FE diff |
| KK-6 | Hesap diyaloğu ve toplu Excel diyaloğu | aynı davranış | Tek ortak bileşen/hook; BE `bulk-excel` aynı `calculate` yolunu kullanıyor, iki dönemli dosyada 1. dönem false, 2. dönem true | geçti (kod ve BE testi; iki diyalog ekranda ayrı denenmedi) | `bulkPreviewCarriesFieldFlag`; FE okuma |
| KK-7 | bulk-excel rol kuralı değişmez; karar yorumu var | DATA_ENTRY izinli; ADMIN_ORG/ADMIN_COMPANY/USER_COMPANY/USER_ORG 403 | MockMvc: 4 rol 403, tesise/kaynağa atanmış DATA_ENTRY_COMPANY 200; `@PreAuthorize` ifadesi değişmedi (diff yalnız Javadoc); yorum "Rol kuralı (kasıtlı)" | geçti | `Kategori3GirisExcelIntegrationTest` KK-7 rol testleri (41 test geçti) |
| KK-8 | Yanıtta `arg0..3HasDeviation` (boolean) | `\|yüzde\| ≥ eşik` ise true; null/eşiksiz/çarpım formüllü false; satır = OR | DTO alanları `boolean` (varsayılan false); `exceedsThreshold` yardımcısı; JSON adları doğrulandı; `calculate`, `bulk-excel`, `save` aynı DTO | geçti | `DeviationTest` (10 test); `calculateJsonCarriesFieldFlags` |

Özet: 8 KK geçti (KK-1, KK-2, KK-6 ekranda canlı doğrulanmadı), kalan yok.

## Hatalar
Yok.

## Kapsam dışı kalanlar
- **Canlı ekran testi — ortam engeli.** `:4204` portunda başka bir oturumun Next sunucusu çalışıyor (`next-server`, ana kopya `sustable-frontend/node_modules` altında, 12:52'den beri, yüksek CPU); `lokal-e2e` bu portu ve ana kopyayı kullanıyor, iş worktree'sinden FE ayağa kalkmaz. Hiçbir süreç durdurulmadı. Bu yüzden çip renginin %0'da `default`, eşik üstünde `warning` olduğu tarayıcıda görülmedi; kanıt BE testleri ve FE kod okumasıdır. Ekran görüntüsü alınmadı (`qa/` boş).
- FE hook'u için birim testi yok (FE raporu da belirtiyor); iki dilli (en) ekran kontrolü bu işte metin değişmediği için ve ekran açılamadığı için yapılmadı.
- FE `tsc`/`lint` tarafı geliştirici raporuna dayanıyor, QA yeniden koşmadı.
- Not: BE değişiklikleri iş worktree'sinde mevcut (yama uygulanmış, `git status` ile görüldü).
