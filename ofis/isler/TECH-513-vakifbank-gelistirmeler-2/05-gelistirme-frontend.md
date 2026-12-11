# 05 — Geliştirme Raporu (frontend): TECH-513 vakifbank-gelistirmeler-2

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend` · `sustable-frontend/.claude/worktrees/tech-513`
- **Dal:** `feature/TECH-513-vakifbank-gelistirmeler-2` (taban yerel `develmaster`; commit yok)
- **Görevler:** G-5 (madde 6 ve madde 1'in FE kısmı)
- **Uygulama:** `platform/esg` (ESG/GRI ve TSRS paydaş portalları, token ve şirket portalı; AI EFR ve AI TSRS kartı)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-9 | "Rapor Gönderin" diyaloğu istek atmadan önce **tamamlanmamış zorunlu soruları** (yeni), bölümleri ve tabloları gruplar hâlinde başlıklarıyla listeler. Sorularda "soru kategorisi başlığı — soru adı" gösterilir; raporun bütün kategorileri taranır (GRI Ek Sorular `GRI_CUSTOM`, Ek Sorular `CUSTOM_QUESTION`/`ESG_CUSTOM` dahil). Soru durumu, listedeki ve sekme sayaçlarındaki kuralın aynısıdır (`griQuestionProgress` / `tsrsQuestionProgress` → `state === "complete"`); iç paydaşta rapor yanıtı şirket cevabını taşıdığından eksik hesabı ekrandaki ilerlemeyle tutarlıdır. Zorunlu eksik varken "Gönder" kapalıdır, `/send` çağrılmaz. Her başlık ilgili sekmeye geçer (soru → kategori sekmesi; mevcut korumalı `tabs.handleTabChange`). | `views/sholder/send/send-utils.ts` (`incompleteQuestions`, `questionLabel`), `views/sholder/send/send-form-dialog-base.tsx`, `views/sholder/banner/send-form-dialog.tsx`, `views/sholder-tsrs/banner/send-form-dialog.tsx` |
| KK-10 | Zorunlu eksik yokken ikinci bir uyarı kutusu (`send-notice`, bilgi rengi) **tamamlanmamış opsiyonel sorular, bölümler, tablolar** ve **açık paneldeki kaydedilmemiş bölüm/tablolar** başlıklarını listeler; düğme "Yine de gönder" / "Send anyway" olur ve mevcut gönderim akışı çalışır. Hiç eksik yoksa diyalog bugünkü onay penceresidir ("Gönder"). Zorunlu eksik varken opsiyonel/kaydedilmemiş kalemler de görünür ama "Gönder" kapalı kalır (ipucu metni "yine de gönderebilirsiniz" demez). | `send-utils.ts` (`incompleteOptionalSections`, `incompleteOptionalTables`), `use-send-rule.ts`, `send-form-dialog-base.tsx` |
| KK-10 (kaydedilmemiş) | `contentDirty` boolean'ı kaldırıldı; paneller `onDirtyChange(boolean)` yerine `onUnsavedChange(items)` ile kaydedilmemiş başlık listesini (`{id, label}`) bildirir (bölüm: `sectionLabel` "1.1 Strateji"; tablo: başlık). Liste ana görünümde `useUnsavedContent(contentTab)` hook'unda tutulur; `dirty` (= liste dolu) sekme/sayfa korumasına (`useUnsavedTabGuard`) aynen verilir, `unsaved` banner üzerinden diyaloğa gider. Aynı liste yeniden bildirilince render olmaz (`sameUnsavedItems`). | `views/sholder/send/use-unsaved-content.ts` (yeni), `sections/sections-panel.tsx`, `tables/tables-panel.tsx`, `views/sholder/index.tsx`, `views/sholder-tsrs/index.tsx`, `views/sholder/banner/index.tsx`, `views/sholder-tsrs/banner/index.tsx` |
| Madde 1 (FE) | EFR/TSRS AI kartında "Sustable AI" ya da "Taslakları birleştir" basılınca, ilk akış parçası gelene kadar editörün üstünde `CircularProgress` + "Metin hazırlanıyor… Bu işlem birkaç dakika sürebilir." (birleştirmede "Taslaklar birleştiriliyor…") görünür (`role="status"`, `data-testid="ai-preparing"`). İlk metinde ya da akış bitince/hata olunca kalkar. Birleştirme aynı hook'u (`useAiContentStream`) kullandığı için orada da var. Hook değişmedi. | `views/ai/shared/ai-card-block.tsx` |
| i18n | TR + EN: `portal.send.incomplete.questions`, `portal.send.notice.{title,hint,hintBlocked}`, `portal.send.optional.{questions,sections,tables}`, `portal.send.unsaved.{sections,tables}`, `portal.send.sendAnyway`; `portal.send.checking` metni "Bölüm ve tablolar denetleniyor…" oldu; `gri.ai.preparing`, `gri.ai.consolidate.preparing`. | `app/locales/{tr,en}/sholder/portal/index.ts`, `app/locales/{tr,en}/esg/gri/index.ts` |

Not: Gönder diyaloğu ESG ve TSRS'nin ortak bileşeni olduğu için davranış iki portalda da aynıdır (TSRS soruları da listelenir). Backend'e dokunulmadı; ERR413/ERR414 yarış hatası diyalogda, ERR096 snackbar'da bugünkü gibi.

### Değişen dosyalar (`platform/esg/`)
- `src/views/sholder/send/send-utils.ts`, `send-form-dialog-base.tsx`, `use-send-rule.ts`, `index.ts`, `use-unsaved-content.ts` (yeni)
- `src/views/sholder/index.tsx`, `banner/index.tsx`, `banner/send-form-dialog.tsx`, `sections/sections-panel.tsx`, `tables/tables-panel.tsx`
- `src/views/sholder-tsrs/index.tsx`, `banner/index.tsx`, `banner/send-form-dialog.tsx`
- `src/views/ai/shared/ai-card-block.tsx`
- `src/app/locales/{tr,en}/sholder/portal/index.ts`, `src/app/locales/{tr,en}/esg/gri/index.ts`
- Testler: `specs/sholder-send-form.spec.tsx`, `specs/sholder-portal-header.spec.tsx`, `specs/sholder-sections.spec.tsx`, `specs/sholder-tables.spec.tsx`

## Doğrulama
- Prettier: `npx prettier --check <değişen dosyalar>` → "All matched files use Prettier code style!"
- ESLint: `npx eslint <değişen .ts/.tsx>` → 0 hata; 2 uyarı `sholder-tsrs/banner/index.tsx:56-57` (önceden var olan `any` ve hook bağımlılığı satırları, bu işte değişmedi).
- Tip: `npx tsc -p platform/esg/tsconfig.json --noEmit` → yalnız `specs/index.spec.tsx(4,18) Cannot find module '../src/app/page'` (develmaster'da da var; `src/app/page` yok).
- Testler:
  - `npx jest -c platform/esg/jest.config.ts specs/sholder-{send-form,portal-header,sections,tables}.spec.tsx` → 4 suite, 305 test geçti.
  - Tam tur `npx jest -c platform/esg/jest.config.ts` → 79/80 suite, 1585/1585 test geçti; düşen tek suite yukarıdaki önceden var olan `index.spec.tsx` (modül bulunamadı).
  - Yeni testler: opsiyonel bölüm/tablo süzgeci; `incompleteQuestions` (bütün kategoriler, Ek Sorular, zorunlu/opsiyonel ayrımı, boş girdi); `questionLabel`; `sameUnsavedItems`; diyalogda (ESG/TSRS × token/şirket) KK-9 soru listesi + Gönder kapalı + `/send` yok, zorunlu + opsiyonel birlikte, KK-10 opsiyonel liste + "Yine de gönder" ile gönderim, kaydedilmemiş bölüm/tablo listesi, soru bağlantısının kategori sekmesine geçmesi; panellerin kaydedilmemiş başlık bildirimi; ana görünümün başlıkları diyaloğa taşıması.
  - AI kartının "hazırlanıyor" durumu için birim testi yazılmadı (bileşeni render eden spec yok; Quill editörü ve akış taklidi gerekir). QA tarayıcıda doğrulamalı.

## QA için test adımları
Rota: esg uygulaması (port 4202) — public `…/esg/sholder/gri?accessToken=<token>` ve TSRS `…/esg/sholder/tsrs?accessToken=<token>`; şirket portalı `…/esg/sholder/gri/company`, `…/esg/sholder/tsrs/company`.
1. **KK-9:** Zorunlu bir soruyu boş bırak → "Formu Gönder": "Tamamlanmamış zorunlu sorular (n)" altında "Soru kategorisi — Soru" satırları; Gönder pasif; ağ sekmesinde `/send` isteği yok. Satıra tıkla → diyalog kapanır, sorunun kategori sekmesi açılır. Zorunlu bölüm/tablo eksikleri de aynı kutuda.
2. GRI Ek Sorular ve Ek Sorular sekmelerinde zorunlu/opsiyonel soru bırakıp listede göründüklerini doğrula.
3. **KK-10:** Bütün zorunluları tamamla, bir opsiyonel soru/bölüm/tablo boş kalsın → bilgi kutusunda listelenir, düğme "Yine de gönder"; basınca rapor gönderilir.
4. **KK-10 kaydedilmemiş:** Rapor Bölümleri'nde bir bölüm metnini değiştir, kaydetme → "Formu Gönder": "Kaydedilmemiş rapor bölümleri (1)" + başlık. Tablolar'da bir değer değiştir → "Kaydedilmemiş tablolar (1)". Sekme değiştirmeye çalışınca mevcut "Kaydedilmemiş değişiklikler" onayı hâlâ çıkmalı; "Kaydetmeden ayrıl" sonrası liste boşalır.
5. Hiç eksik yokken diyalog yalnız "Raporu göndermek istediğinizden emin misiniz?" + "Gönder".
6. **İç paydaş (Vakıfbank, INTERNAL):** şirket cevabı dolu bir zorunlu soru eksik listesinde çıkmamalı; liste, soru listesindeki yeşil/sarı/kırmızı durumlarla ve sekme sayaçlarıyla aynı olmalı.
7. EN dilinde aynı akış (metinler İngilizce).
8. **Madde 1:** AI ESG (EFR) ve AI TSRS raporunda bir başlıkta "Sustable AI" → ilk metin gelene kadar editör üstünde dönen gösterge + "Metin hazırlanıyor…"; metin akmaya başlayınca kaybolur. "Taslakları birleştir" ile "Taslaklar birleştiriliyor…". Hata (ör. 400) durumunda gösterge kalkar, önceki metin geri gelir.

## Sözleşmeden sapma
Yok. Yeni uç yok; mevcut public/şirket paydaş uçları (`questions`/rapor, `sections`, `tables`, `send`) kullanıldı.

## Açık noktalar
- Kaydedilmemiş taslaklar panelin yerel durumudur; panel kaldırılınca (sekme değişince, onaydan sonra) taslaklar atılır ve liste de boşalır. Diyalog panel açıkken açıldığından listede kayıp yok; ancak kullanıcı başka sekmeye "Kaydetmeden ayrıl" ile geçmişse o taslaklar zaten yoktur ve listelenmez (bilinçli).
- Soru zorunluluğu sorunun `mandatory` işaretinden okunur; FE "cevaplandı" kuralı ile backend ERR096 kuralı bir uç durumda ayrışırsa backend yine reddeder (snackbar, bugünkü gibi).
- `03-tasarim.md` yok; görsel düzen mevcut diyalog desenine göre yapıldı (zorunlu: sarı uyarı kutusu; opsiyonel/kaydedilmemiş: mavi bilgi kutusu). UI/UX isterse renk/metin ayarlanabilir.
- "Hazırlanıyor" göstergesi akış hook'unun 200 ms'lik güncelleme aralığı nedeniyle ilk parçadan en çok ~200 ms sonra kalkar.

## İnceleme düzeltmeleri (`07-inceleme.md` Frontend, F-1–F-5)

| # | Yapılan | Dosyalar |
|---|---|---|
| F-1 | Soru denetimi ortak `useSendQuestions` hook'una taşındı. Rapor verisi (`useReport().data`) yokken `groups = null`: yükleniyorsa "Sorular, bölümler ve tablolar denetleniyor…" gösterilir; rapor sorgusu hata verdiyse (`isError`, veri yok) hata kutusu (`send-questions-error`) çıkar. İkisinde de "Gönder" kapalıdır ve `/send` çağrılmaz. ESG ve TSRS aynı hook'u kullanır; portal yapılandırmalarındaki `useReport` tipine `isError?` eklendi (gerçek sorgu zaten döndürüyor). Soru listesi yalnız diyalog açıkken hesaplanır (F-5). | `views/sholder/send/use-send-questions.ts` (yeni), `send-form-dialog-base.tsx`, `views/sholder/banner/send-form-dialog.tsx`, `views/sholder-tsrs/banner/send-form-dialog.tsx`, `views/sholder/portal-config.ts`, `views/sholder-tsrs/portal-config.ts` |
| F-2 | Direktör kararına göre engelleme backend'le aynı: zorunlu soru, backend'in `DETAIL_ANSWERED` kuralındaki gibi hiç cevabı yoksa engeller (`hasAnyAnswer`: koşul cevabı verilmemiş, cevap satırı yok, serbest metin yok; iç paydaşta satırlar şirket cevabından gelir). Cevabı olan ama ekran kuralına göre tamamlanmamış zorunlu sorular yeni "Kısmen doldurulmuş zorunlu sorular (n)" grubunda uyarı olarak listelenir; "Yine de gönder" ile gönderilebilir. Ekrandaki sarı/kırmızı durum ve sayaçlar değişmedi. | `send-utils.ts` (`hasAnyAnswer`, `SendQuestionGroups.partialMandatory`), `send-form-dialog-base.tsx`, i18n `portal.send.partial.questions` |
| F-3 | Sorular ekran sırasıyla listelenir: sekme sırası (`tabs.tabItems`), sekme içinde alt kategori sırası (rapor yanıtının `esgCategories`'i, araç çubuğunun kullandığı sıra), sonra yanıttaki soru kategorisi/soru sırası. Sekmesi olmayan kategorinin soruları atlanmaz (backend yine sayar), sona konur ve bağlantısız düz metin gösterilir. | `send-utils.ts` (`incompleteQuestions` seçenekleri `tabOrder`, `subcategoryOrder`; `SendQuestionItem.inTabs`), `send-form-dialog-base.tsx` |
| F-4 | (a) AI kartı için birim testi: Sustable AI'da gösterge görünür, boş parçada kalır, ilk metinle kalkar; metin gelmeden biten akışta kalkar ve eski metin döner; birleştirmede "Taslaklar birleştiriliyor…" görünür ve ilk metinle kalkar. (b) Panel testlerinde `lastDirty()` kaldırıldı; boş liste iddiaları `expect(onUnsavedChange).toHaveBeenLastCalledWith([])` ile en az bir bildirimi de doğruluyor. (c) Kaydedilmemiş içerikle "Yine de gönder" → `send` çağrısı test ediliyor. | `specs/ai-card-block-preparing.spec.tsx` (yeni), `specs/sholder-sections.spec.tsx`, `specs/sholder-tables.spec.tsx`, `specs/sholder-send-form.spec.tsx` |
| F-5 | Bölüm panelinde `isDirty` `useCallback` oldu, kaydedilmemiş liste aynı fonksiyonu kullanıyor (tekrar kalktı). Uyarı ipucundaki "Kaydedilmemiş değişiklikler rapora dahil edilmez; göndermeden önce kaydedin." cümlesi yalnız kaydedilmemiş öğe varken gösteriliyor (`portal.send.notice.unsavedHint`). ESG/TSRS sarmalayıcılarının ortak kısmı `useSendQuestions`'a taşındı; sarmalayıcılarda yalnız "tamamlandı" kuralı farklı. | `sections/sections-panel.tsx`, `send-form-dialog-base.tsx`, i18n |

Yeni/değişen metinler (TR + EN): `portal.send.checking` → "Sorular, bölümler ve tablolar denetleniyor…", `portal.send.questionsError`,
`portal.send.partial.questions`, `portal.send.notice.unsavedHint`; `notice.hint`/`hintBlocked` kaydedilmemiş cümlesi olmadan.

### Doğrulama (düzeltmelerden sonra)
- Prettier `--check` değişen dosyalarda temiz. ESLint 0 hata; yalnız önceden var olan 2 uyarı (`sholder-tsrs/banner/index.tsx:56-57`).
- `npx tsc -p platform/esg/tsconfig.json --noEmit` → yalnız önceden var olan `specs/index.spec.tsx` hatası.
- `npx jest -c platform/esg/jest.config.ts platform/esg/specs/sholder- platform/esg/specs/ai-` → 24 suite, 713 test geçti.
- Tam tur: 80/81 suite, 1614/1614 test geçti; düşen yalnız önceden var olan `index.spec.tsx` (modül bulunamadı).
- Yeni testler: rapor yüklenirken/hata verirken Gönder kapalı ve `send` çağrılmıyor; kısmi zorunlu soru engellemiyor, ayrı başlıkla listeleniyor, "Yine de gönder" ile gönderiliyor; `hasAnyAnswer` backend kuralı; sekme/alt kategori sırası ve sekmesi olmayan kategori; ipucunun kaydedilmemiş cümlesi; AI kartı hazırlanıyor durumu.

### QA için ek adımlar
- Sayfa açılır açılmaz (rapor sorgusu sürerken) "Formu Gönder": "denetleniyor" satırı, Gönder kapalı. Ağ sekmesinde rapor isteğini engelleyip açınca hata kutusu çıkmalı, Gönder kapalı kalmalı.
- Zorunlu çok satırlı bir soruda (ör. bağlı özel satırlı) yalnız bir satırı doldur → "Kısmen doldurulmuş zorunlu sorular" altında görünür, "Yine de gönder" ile gönderim backend'de kabul edilir (ERR096 yok).
- Eksik soruların sırası sekme ve alt kategori seçicisindeki sırayla aynı olmalı.

### Açık noktalar (güncel)
- F-2 ile gönderim kuralı backend'le aynı; ekrandaki "kısmi" (sarı) zorunlu soru gönderimi engellemez, yalnız uyarıdır. `01-analiz.md`'ye bu kararın işlenmesi İş Analisti'nin işi.
- `hasAnyAnswer` serbest metni (`answer`) cevap sayar; backend'de karşılığı farklıysa FE yalnız daha gevşek kalır (backend ERR096 ile reddeder, bugünkü gibi snackbar).

## QA tur 2 düzeltmesi (H-1)
- Bölüm/tablo listeleri ya da rapor (sorular) yüklenirken, rapor hata verdiyse ya da zorunlu eksik varken düğme "Gönder"/"Send" yazar ve kapalıdır. Uyarı kutusunun ipucu bu durumlarda "yine de gönderebilirsiniz" demez (`notice.hintBlocked`). "Yine de gönder" ve gönderim öneren ipucu yalnız denetim bitip gönderim mümkünken görünür (`canSend = !blocked && !checking && !questions.isError`). Dosya: `views/sholder/send/send-form-dialog-base.tsx`.
- Testler (`specs/sholder-send-form.spec.tsx`, ESG/TSRS × token/şirket): listeler yüklenirken ve rapor yüklenirken düğme "Gönder" ve kapalı, "Yine de gönder" yok, ipucu gönderim önermiyor; denetim bitince "Yine de gönder" açık ve ipucu gönderimi öneriyor.
- Doğrulama: prettier ve eslint temiz (değişen dosyalarda). tsc'de yalnız önceden var olan `specs/index.spec.tsx` hatası. Paydaş testleri 20 suite, 701 test geçti; `sholder-send-form` 126/126.

---

# Faz 2 (G-10, G-8, G-9)

Yazan: frontend-developer · Worktree `sustable-frontend/.claude/worktrees/tech-513` · Dal
`feature/TECH-513-vakifbank-gelistirmeler-2` (Faz 1 commit'i `a19c30438` üstüne; commit yok) · Uygulama `platform/esg`
(+ `libs/mindash` editörde küçük, geriye uyumlu bir seçenek).

Not: `04-gorev-dagilimi.md` Faz 2 raporu için `05-gelistirme-frontend-faz2.md` adını veriyor; Direktör'ün talimatıyla
bu dosyaya "Faz 2" bölümü olarak yazıldı.

## G-10 — EFR kart editöründe aktarılan tablo: **DÜŞÜYOR (görünümde ve kayıtta)**

Sonuç: Şirketin AI ESG / AI TSRS kart editörü (`views/ai/shared/ai-card-block.tsx` → `@sustable/mindash/editor`
`Editor` = react-quill 2.0.0 / Quill 1.3.7) paydaştan aktarılan tabloyu **korumuyor**. G-13'e geçilmedi; karar
Direktör'de.

Kanıt (kod):
- Quill 1.3.7'de tablo biçimi (blot) yok (`node_modules/quill/formats/` altında `table` yok; mindash `formats`
  listesindeki `"table"` karşılıksız). Açılışta HTML `clipboard.convert` ile Delta'ya çevrilirken `<table>/<tr>/<td>`
  yapısı atılır, hücre yazıları düz metne iner.
- react-quill `componentDidMount` önce olayları bağlar (`hookEditor`), sonra `setEditorContents` → `editor.setContents`
  çağırır. Bu, `source = "api"` ile `text-change` üretir; düzleşmiş HTML gelen değerden farklı olduğu için
  `onChange` çağrılır.
- `ai-card-block.tsx:368` `onChange` kaynağı (`source`) ayırmaz: `setTextValue(value)`. Böylece kartın değeri
  açılır açılmaz düzleşmiş HTML olur, `isChanged = true` (kırmızı çerçeve ve kırmızı kaydet simgesi, kullanıcı
  dokunmadan) ve **herhangi bir Kaydet** (dokunmadan ya da bir kelime değiştirip) tabloyu kalıcı olarak siler.

Kanıt (birim testi, gerçek Quill ile): `specs/ai-card-editor-table.spec.tsx` (3 test, geçiyor)
- Tablosuz içerik açılışta değişmez, dokunmadan Kaydet aynı HTML'i gönderir (kontrol).
- Tablolu içerik: editörde `table/tr/td` yok, hücre yazıları duruyor.
- Dokunmadan Kaydet: `saveContent` gövdesi `<p>Giriş metni</p><p>KapsamDeğerKapsam 11250</p>` (jsdom); `<table`
  ve `<td` yok. Tarayıcıda Quill satır kararını hesaplanan `display`'e göre verdiği için hücrelerin birleşme
  biçimi farklı olabilir; tablo yapısının düşmesi aynıdır.
- Bu testler G-13'te tersine çevrildi; artık TipTap ile tablonun korunduğunu doğruluyor (aşağıda).

Ara önlem (kod yok): Aktarılan tablo, kart kaydedilmediği sürece şirket içeriğinde `<table>` olarak durur ve Word'e
tablo basılır (G-7). Kart açılıp kaydedilirse tablo kaybolur. Tarayıcıyla uçtan uca deneme (adım 1–5, `lokal-e2e`)
yapılmadı: sunucu başlatma QA'nın işi; QA'nın aynı adımları tarayıcıda doğrulaması önerilir.

## G-13 — EFR kart editörü Quill → TipTap (KK-6; Direktör kararı, G-10 "düşüyor")

Kapsam: Editörü kullanan tek bileşen `views/ai/shared/ai-card-block.tsx`. Bu bileşen `ai-card-tabs` → `ai-report-parts`
üzerinden AI ESG (EFR) ve AI TSRS raporlarının bütün kartlarında kullanılır. Ayrı UI/UX turu yapılmadı. G-8'deki
`AnswerRichTextEditor` ve `use-answer-editor-settings` ayarları aynen kullanıldı: aynı araç çubuğu (B/I/U/S, iki liste,
bayrakla Tablo ekle), 10×50 sınırı, yapıştırma uyarıları ve `quillToTiptap`. Eski Quill "simple" araç çubuğunda da
yalnız B/I/U/S ve iki liste vardı; düğme kümesi aynı, yalnız tablo düğmesi eklendi.

| Konu | Davranış | Kanıt |
|---|---|---|
| Aktarılan tablo | Tablo editörde tablo olarak görünür. Dokunmadan Kaydet HTML'i aynen gönderir. Düzenleyip kaydedince tablo durur. Bayrak kapalıyken düğme yoktur ama tablo korunur. | `specs/ai-card-editor-table.spec.tsx`: G-10 testi tersine çevrildi, gerçek TipTap ile 10 test |
| Eski Quill HTML'i | Hizalama, kalın, liste ve girinti kayıpsız açılır. Açılış kirli sayılmaz ve dokunmadan Kaydet aynı HTML'i gönderir. Düzenleme TipTap HTML'i (`ql-` sınıfı olmadan) olarak kaydedilir. | aynı dosya |
| AI akışı (Sustable AI, Taslakları birleştir) | Parçalar `value` ile gelir. Editör bunları `setContent(…, false)` ile kurar; bu `onChange` çağırmaz ve geri alma geçmişine yazılmaz. Akış sürerken kullanıcının yazdıkları yok sayılır (önceki koruma aynen), sonraki parça içeriği yeniden kurar. Metin gelmeden biten akışta eski metin (tablo dahil) geri gelir. Faz 1'in "Metin hazırlanıyor…" göstergesi korundu. | aynı dosya + `ai-card-block-preparing.spec.tsx` |
| Kaydet, kirlilik, kırmızı çerçeve | Aynı kural: `textValue !== initialTextValue`. Kırmızı çerçeve ve kırmızı kaydet simgesi aynen. Artık yalnız kullanıcı düzenlemesi ya da AI metni kirletir; açılış kirletmez (G-10'daki hata giderildi). | aynı dosya |
| Tamamlandı, başlık ayarı, derin odak | Değişmedi. "Derin odak" etiketi TipTap araç çubuğunun `customHeader`'ına taşındı (`AnswerRichTextEditor`'e `customHeader` prop'u eklendi). | aynı dosya |
| Salt okunur / kilit, kelime sayacı | Kartta bunlar yok (Quill editörüne `disabled` verilmiyordu, sayaç yoktu), bu yüzden değişiklik gerekmedi. | kod |
| Stil | Quill'e özel `ai-card-block.css` (`.ql-editor p { margin: 10px 0 }`) silindi. Aynı boşluk `sx` ile `.ProseMirror p`'ye verildi; global CSS sızıntısı yok. | — |

Değişen dosyalar:
- `views/ai/shared/ai-card-block.tsx`
- `views/ai/shared/ai-text-to-html.ts` (yalnız yorum)
- `views/ai/shared/ai-card-block.css` (silindi)
- `components/answer-editor/answer-rich-text-editor.tsx` (`customHeader`)
- `specs/ai-card-editor-table.spec.tsx` (yeniden yazıldı)
- `specs/ai-card-block-preparing.spec.tsx` (editör taklidi `RichTextEditor`, `useFeatures`)

**Word yolu (backend, salt okunur inceleme):** `HtmlToWordConverter`
(`sustable-backend` `util/word/HtmlToWordConverter.java`) TipTap çıktısını taşıyor, risk görmedim:
- `colgroup` ve `col` `SKIPPED` kümesinde.
- `table` üzerindeki `style="min-width…"` yok sayılır.
- Hücre içindeki `<p>` hücre walker'ıyla paragraf olur. `th` kalın ve gölgeli basılır; `colspan` ve `rowspan` desteklenir.
- `<li><p>` için `numberedItems` yalnız ilk paragrafı numaralar. İç içe `ol/ul` `listLevel` ile işlenir.
- `text-align` style'ı hem `ql-align-*` sınıfıyla hem CSS'ten okunur.
- Mevcut testler bunları kapsıyor: `writesShareHolderSectionTable` (TipTap biçimli `<td><p>`), `<ol><li><p>ilk</p><p>devam</p></li></ol>`, iç içe tablo düzleştirme.

Küçük farklar:
- `<li><p>` paragrafında boşluk, listenin 60 twip'i yerine paragraf boşluğu olabilir (görsel, içerik kaybı yok).
- ~~Şemada olmayan biçimler düşer~~ → inceleme P-3 ile giderildi: EFR kartı görsel, başlık, renk, hizalama ve girintiyi korur (aşağıda).
- Uçtan uca Word ve tarayıcı denemesi QA'da.

Doğrulama (G-13 sonrası):
- Prettier temiz.
- ESLint 0 hata; tek uyarı önceden var olan `as any`.
- tsc'de yalnız bilinen `index.spec.tsx` hatası.
- `ai-card-editor-table` 10/10, `ai-card-block-preparing` 3/3.
- esg tam tur 84/85 suite, 1706/1706 test geçti; düşen yalnız bilinen `index.spec.tsx`.

QA ek adımları (AI ESG `/esg/ai/efr/…`, AI TSRS `/esg/ai/tsrs/…`):
1. Paydaşın aktardığı tablolu bölümü açın. Tablo görünmeli ve kırmızı çerçeve olmamalı. Bir kelime değiştirip kaydedin, sayfayı yenileyin: tablo durmalı. Word çıktısında tablo görünmeli.
2. Eski metinli bir kartı açın. Kırmızı çerçeve olmamalı, biçim korunmalı.
3. Sustable AI ile metin üretin. Üretim sırasında "Metin hazırlanıyor…" görünmeli, metin akarak gelmeli, editör takılmamalı; bitince kart kırmızı olmalı. Kaydedin.
4. Taslakları birleştir için aynı adımları tekrarlayın.
5. `answerTable` kapalıyken Tablo ekle düğmesi olmamalı.

## G-8 — Portal bölüm editörü Quill → TipTap (KK-6, KK-7, KK-8)

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-6 | Bölüm satırı `AnswerRichTextEditor` kullanır (yeni, `AnswerEditor`'ün RHF'siz kardeşi, `value`/`onChange`). Ayarlar ortak kaynaktan: `ANSWER_SCHEMA`, `answerToolbar(answerTable)` (`useFeatures`; bayrak kapalıyken "Tablo ekle" yok, kayıtlı tablolu içerik gösterilir ve korunur), `ANSWER_TABLE_LIMITS` (10×50), `normalizePastedTables`, yapıştırma ve sınır uyarıları, `transformContent = quillToTiptap`, tablo kaydırma stili. Salt okunurda editör `disabled`, tablo görünür. ESG/TSRS, token ve şirket portalı aynı paneli kullanır; dördü testte. | `components/answer-editor/{answer-rich-text-editor.tsx (yeni), use-answer-editor-settings.ts (yeni), answer-editor.tsx, index.ts}`, `views/sholder/sections/section-row.tsx` |
| KK-7 | Boşluk kuralı backend ile aynı: dolu hücreli tablo içeriktir (yalnız tablo olan bölüm tamamlanabilir), hücreleri boş tablo boştur ("Tamamlandı" kapalı). Boş tablo **taslaktır**: Kaydet açık, kaydedilmemiş listesinde görünür, kayıt HTML'i gönderir (G-7 saklar). Bölüm boş ve tablo içeriyorsa ipucu `emptyTableHint`; değilse bayrağa göre `emptyHint` (tablo önerir) ya da `emptyHintText`. `ERR570` → `portal.sections.errors.tableLimit` (snackbar, taslak korunur). `errors.empty` metni güncellendi. | `section-row.tsx`, `section-utils.ts` (`sameContent`, `ERROR_KEYS`), locales |
| KK-8 | Yükleme dönüşümü taslak sayılmaz: TipTap `onChange`'i yalnız kullanıcı düzenlemesinde çağırır (ilk içerik ve dışarıdan gelen değer `setContent(…, false)`). Panelin `source !== "user"` kuralı kaldırıldı (`onEdit(value)`). Eski Quill HTML'i (hizalama, girinti, liste, kalın) kayıpsız açılır; Kaydet pasif, `onUnsavedChange` boş kalır. Kullanıcı düzenleyince TipTap HTML'i (`ql-` sınıfı yok) kaydedilir. Faz 1 `onUnsavedChange` sözleşmesi ve gönderim pop-up'ı değişmedi. | `sections-panel.tsx`, `section-row.tsx` |

**Tasarımdan sapma (küçük, FE içi):** Tasarım §B bölüm editörüne `emptyWhenBlank` diyor; ama aynı bölüm "boş tablo taslak
olarak kaydedilebilir" ve `containsTable` ile `emptyTableHint` istiyor. `emptyWhenBlank` (ve TipTap'in `isEmpty`'si,
boş hücreli tabloyu boş sayar) boş tabloyu `""` bildirdiği için bu ikisi mümkün olmuyordu. Çözüm: mindash
`RichTextEditor`'e geriye uyumlu `keepEmptyTables` seçeneği eklendi (varsayılan kapalı; yalnız belgede tablo varken
`""` yerine HTML bildirilir). `AnswerEditor` davranışı değişmedi (`emptyWhenBlank`), diğer kullanımlar etkilenmez.
`sameContent`: tablosuz iki boş metin eşittir; boş tablo boş metne eşit değildir (taslak).

## G-9 — Sürüm şeridi ve kopya kipi (KK-15, KK-16)

Sözleşme: `04-gorev-dagilimi.md` §API sözleşmesi (Faz 2), sapma yok. Uçlar henüz yok; tipli servis + taklitli testler.

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-15 | Paydaş adı başlığının altında, sekmelerin üstünde sürüm şeridi (ESG + TSRS ortak `ShareHolderReportDetail`). Varsayılan "Güncel içerik" (S-1). Menü: Güncel içerik (+ iç paydaş notu), "Gönderilen sürümler (n)", en yeniden eskiye öğeler; çipler: "İlk gönderim" (`versionNo == 1 && !untrackedSubmission`), "Geri çekildi · {date}", "Geçerli" (**sunucunun `current` alanı**); `untrackedSubmission` ise sonda bilgi satırı. Sağda "Son gönderim: {date} · {sender}". Seçim adreste `?version=<id>` (sekme parametresiyle birlikte, yenilemede kalır). Sürüm seçiliyken her sekmede bilgi kutusu (gönderim, gönderen, geri çekme tarihi, iç paydaşın Sorular sekmesinde KK-15 notu; tür içerikteki `shareHolderType`'tan) ve "Güncel içeriğe dön". Güncel içerikte iç paydaş notu, gönderim varsa `internalAnswersWithVersions`. Görünen sekmeler: bugünkü kural ∪ kopyada öğesi olan türler. | `components/share-holder/report-detail/{version-strip.tsx (yeni), version-utils.ts (yeni), report-detail-tabs.tsx, questions-content.tsx}` |
| KK-16 | Kopya kipi salt okunur: seçim panelleri, sekme rozetleri, `ReadOnlyNotice`, aktarma çipi/düğmeleri, "Tümünü aktar", aktarma bilgi satırı, `invalidReason`, pasif çipi ve "silinen bölüm" notu çizilmez. İçerik bileşenleri aynı (yeni `snapshot` kipi), kopyalanmadı. Tablo render'ı kart açılınca kopya ucundan (`…/versions/{versionId}/table/{id}/render`) istenir, şirket render'ı istenmez. Kopyayı yazan/silen istemci yok (yalnız GET). Hatalar: `ERR571` ya da sayı olmayan/listede olmayan `?version` → sessizce Güncel içerik ve parametre silinir; 403 ya da kapsam hatası (`ERR088`/`ERR501`) → `versions.forbidden`; diğerleri → `contentError` + Tekrar dene + Güncel içeriğe dön. Sürüm listesi `ready`'yi beklemez; yüklenirken seçici kapalı + küçük çark; liste hatasında `listError` + Tekrar dene. Boş durumlar: hiç gönderim yok → `none`; yalnız kopyasız eski gönderim → seçici kapalı + `untrackedOnly` (iç paydaşta ek cümle). 4xx yeniden denenmez. | `services/share-holder-content/{versions.ts (yeni), types.ts, paths.ts, company.ts}`, `tables-content.tsx`, `sections-content.tsx`, `questions-content.tsx` |

Servis: `sholderReportBase` `paths.ts`'e taşındı (`company.ts` yeniden export eder), `sholderVersionsPath` eklendi.
Sorgular `companyIdMiddleware` ile; ESG `/esg/share-holder/{id}/versions…`, TSRS `/tsrs/share-holder/data/{id}/versions…`.

## Metinler (TR + EN)
- `sholder` `portal.sections.*`: `emptyHint` (değişti), `emptyHintText`, `emptyTableHint`, `errors.empty` (değişti),
  `errors.tableLimit` — tasarım §B'deki metinler.
- `esg` `template.report.versions.*` (29 anahtar, tasarım §A tablosu) ve `template.report.content.internalAnswersWithVersions`.

## Değişen dosyalar
- `libs/mindash/src/components/editor/rich-text-editor/{rich-text-editor.tsx, types.ts}` (`keepEmptyTables`), `libs/CLAUDE.md`
- `platform/esg/CLAUDE.md` (answer-editor ve rapor detayı satırları)
- `platform/esg/src/components/answer-editor/`: `answer-editor.tsx`, `index.ts`, yeni `answer-rich-text-editor.tsx`, `use-answer-editor-settings.ts`
- `platform/esg/src/views/sholder/sections/`: `section-row.tsx`, `sections-panel.tsx`, `section-utils.ts`
- `platform/esg/src/components/share-holder/report-detail/`: `report-detail-tabs.tsx`, `questions-content.tsx`, `sections-content.tsx`, `tables-content.tsx`, yeni `version-strip.tsx`, `version-utils.ts`
- `platform/esg/src/services/share-holder-content/`: `types.ts`, `paths.ts`, `company.ts`, yeni `versions.ts`
- `platform/esg/src/app/locales/{tr,en}/sholder/portal/index.ts`, `{tr,en}/esg/template.ts`
- Testler: yeni `specs/ai-card-editor-table.spec.tsx` (G-10), `specs/sholder-section-editor.spec.tsx` (G-8, gerçek TipTap),
  `specs/share-holder-report-versions.spec.tsx`, `specs/share-holder-versions-service.spec.ts` (G-9); güncellenen
  `specs/sholder-sections.spec.tsx`, `specs/sholder-report-detail.spec.tsx` (sürüm servisi ve popover taklidi).

## Doğrulama
- Prettier `--check` (bütün değişen/yeni dosyalar): temiz.
- ESLint (değişen .ts/.tsx): 0 hata; 1 uyarı `rich-text-editor.tsx:145` `as any[]` (önceden var, bu işte değişmedi).
- `npx tsc -p platform/esg/tsconfig.json --noEmit`: yalnız bilinen `specs/index.spec.tsx(4,18)`.
- Hedefli: `sholder-sections` 72/72, `sholder-section-editor` 9/9, `ai-card-editor-table` 3/3,
  `share-holder-report-versions` 41/41, `share-holder-versions-service` 13/13, `sholder-report-detail` +
  `sholder-company-content-service` 147/147.
- Tam tur `npx jest -c platform/esg/jest.config.ts`: 84/85 suite, 1699/1699 test geçti; düşen yalnız bilinen
  `index.spec.tsx` (modül bulunamadı).

## QA için adımlar (esg, port 4202)
G-8 — paydaş portalı (token `…/esg/sholder/gri?accessToken=…`, `…/esg/sholder/tsrs?accessToken=…`; şirket portalı `…/esg/sholder/gri/company`, `…/esg/sholder/tsrs/company`), `answerTable` açık ve kapalı:
1. Rapor Bölümleri → bölümü aç: araç çubuğu B/I/U/S, iki liste, (bayrak açıkken) Tablo ekle. Tablo ekle, hücre doldur → Kaydet → sayfayı yenile: tablo durur (KK-6). Tamamlandı işaretlenebilir (yalnız tablo).
2. Boş tablo ekle: ipucu "Tablonun hücreleri boş…", Tamamlandı kapalı, Kaydet açık; kaydet → yenile → boş tablo durur, durum Devam Ediyor. "Formu Gönder" kaydedilmemiş listesinde boş tablolu taslak görünür (kaydetmeden).
3. 11. sütun / 51. satır eklenemez (snackbar); büyük tablo yapıştır → kırpılır + uyarı. Sunucu sınırı: (BE G-7) `ERR570` → "Bölümdeki bir tablo en fazla 10 sütun ve 50 satır olabilir…".
4. KK-8: eski (Quill) bölüm metni olan raporda bölümü aç: hizalama/liste/kalın görünür, Kaydet pasif, sekme değiştirince "kaydedilmemiş" onayı çıkmaz, gönderim pop-up'ında listelenmez. Bir harf yaz → Kaydet açılır.
5. Tamamlanmış/süresi dolmuş raporda editör düzenlenemez, tablo görünür.
6. Şirkete aktar → AI ESG/TSRS'de kart: G-10 bulgusunu doğrula (tablo düzleşir, kart kırmızı çerçeveli açılır, kaydedince tablo gider); Word çıktısını kart kaydedilmeden al (tablo basılmalı).

G-9 — `/esg/sholders/{id}/report/{reportId}` ve `/esg/tsrs/share-holders/…/period/…` (G-11 uçları hazır olunca):
7. Gönderilmiş raporda şerit "Güncel içerik" + "Son gönderim: …". Menüde sürümler ve çipler (Geçerli, İlk gönderim, Geri çekildi · tarih).
8. Gönderim seç: adres `?version=<id>`, bilgi kutusu, seçim panelleri/aktarma düğmeleri/rozetler yok; Sorular/Bölümler/Tablolar kopyadan (tabloyu aç → kopya render'ı). Sayfayı yenile → seçim kalır. "Güncel içeriğe dön".
9. INTERNAL: birim gönderir, şirket cevabı değiştirir → kopyada birimin değeri, Sorular sekmesinde KK-15 notu; Güncel içerikte "…yukarıdan bir gönderim seçin." notu.
10. Geri çek → yeniden gönder: iki sürüm, ilki "Geri çekildi". Yeniden paylaşımdan sonra hiçbir öğede "Geçerli" yok.
11. `?version=abc`, `?version=<başka raporun sürümü>` → sessizce Güncel içerik, parametre silinir. Denetçi rolü sürüm seçebilir.
12. Eski (özellik öncesi) gönderilmiş rapor: seçici kapalı + "Bu rapor, gönderim kopyası özelliğinden önce gönderildi…".

## Açık noktalar
- **G-10 kararı:** Direktör G-13'ü onayladı ve G-13 yapıldı (yukarıda). Ayrı UI/UX turu yapılmadı; araç çubuğu G-8 ile aynı.
- `keepEmptyTables` mindash değişikliği (yukarıda gerekçe). İnceleyici isterse alternatifi: boş tablo taslağını kapsam dışı bırakmak (o zaman `emptyTableHint` yalnız kayıtlı boş tabloda görünür).
- Tasarım §A "tablolar kopyada hazır gelir, ayrıca render isteği yok" diyordu; PM S-5 kararı ve sözleşmeye göre render kart açılınca ayrı uçtan isteniyor.
- Menüde iç paydaş için `currentHintInternal`, `currentHint`'in altına ek satır olarak gösterildi (tasarım metni ikisinin yerine mi eki mi açık değildi).
- Kopyadaki bir tablonun render'ı hata verirse (ör. `ERR571`) yalnız o kartta `contentError` gösterilir; sürümden düşülmez.
- G-9 gerçek uçlarla denenmedi (G-11 bekleniyor); sözleşme alan adları birebir kullanıldı.

## İnceleme düzeltmeleri (Faz 2)

Kaynak: `07-inceleme.md` "Faz 2" bölümü ve Direktör kararları. Değişiklikler aynı worktree'de; commit yapılmadı.

| # | Yapılan | Dosyalar | Test |
|---|---|---|---|
| P-1 | `aiTextToHtml`: blok etiketi olmayan metinde (EFR istemi düz metin ister) boş satırla ayrılan her parça `<p>…</p>`, parça içindeki tek satır sonu `<br/>` olur. Birden çok boş satır, yalnız boşluk içeren satır ve CRLF tek paragraf sınırı sayılır. Parçanın başındaki/sonundaki boşluk ve boş parçalar atılır. HTML gelen metinde davranış değişmedi. Editörde de kaydedilen HTML'de de (Quill dönemindeki gibi) metin paragraflıdır. | `views/ai/shared/ai-text-to-html.ts` | `ai-text-to-html.spec.ts` (düz metin, ara parça, CRLF, satır içi etiket); `ai-card-editor-table.spec.tsx` "düz metin akışı …" (ara ve son parça, kaydedilen HTML) |
| P-2 | Backend değişmedi. Boş editörde (`""`) kayıt `<p></p>` gönderir (`efrSaveContent`; Quill'in `<p><br></p>`'sinin eşi, `@NotBlank` geçer). `handleSave` kirliliği yalnız başarıda sıfırlar; hatada kırmızı çerçeve ve metin kalır (mesaj mutasyonun hata ara katmanında). | `ai-text-to-html.ts`, `ai-card-block.tsx` | "metin silinip kaydedilince boş paragraf …", "kayıt reddedilirse kirlilik kalır …" |
| P-3 | Bunlar yalnız EFR kartı için (`AnswerRichTextEditor variant="efr"`): `EFR_SCHEMA` = cevap şeması + başlık, yazı/arka plan rengi (TextStyle + Color + yeni `BackgroundColor`), Quill paragraf girintisi (yeni `indent` özelliği, `ql-indent-N` sınıfı korunur; Word bunu girinti basar). Hizalama zaten şemadaydı. Görseller (base64 dahil) korunur ve yapıştırılabilir (yeni `keepPastedImages`). Yükleme dönüşümü `efrQuillToTiptap`: başlık ve paragraf girintisi kalır, liste girintisi iç içe listeye, `ql-align-*` stile döner. Araç çubuğu aynı (`efrToolbar`: başlık/renk düğmesi yok). Girinti editörde Quill gibi 3em adımla görünür. Paydaş bölüm editörü (G-8) ve soru cevabı editörü `answer` türünde kalır; cevap kuralları değişmedi. | `libs/mindash/…/rich-text-editor/{extensions.ts, types.ts, rich-text-editor.tsx}`, `components/answer-editor/{answer-schema.ts, quill-to-tiptap.ts, use-answer-editor-settings.ts, answer-rich-text-editor.tsx}`, `ai-card-block.tsx` | `ai-card-editor-table.spec.tsx` "kayıpsız gidiş-dönüş" (görsel, `h1–h3`, `style="color"`/`background-color`, `ql-align-*`, `ql-indent-*`: dokunmadan aynı HTML, düzenleyince eşdeğer HTML; liste girintisi; yapıştırılan görsel; yeni düğme yok); `sholder-section-editor.spec.tsx` "cevap kuralları": bölüm editöründe yapıştırılan görsel atılır, başlık/girinti/renk düşer |
| P-4 | Metinler düzeltildi: `currentHintInternal`, `untrackedOnlyInternal`, `internalAnswersWithVersions` artık güncel görünümün de "birimin son kaydettiği cevaplar" olduğunu söylüyor (TR/EN). Kopya kipinde iç paydaşın Sorular sekmesindeki bilgi kutusuna yeni `snapshotInternalMissing` notu eklendi: "Birimin kendisinin hiç kaydetmediği, formda şirketinizin cevabıyla görünen sorular kopyada yer almaz." | `app/locales/{tr,en}/esg/template.ts`, `report-detail/version-strip.tsx` | `share-holder-report-versions.spec.tsx` (metin anlamı, yeni not, anahtar eşitliği) |
| P-7 | Akış ve kayıt sürerken editör düzenlenemez (`disabled={loadingData}`); ekranda görünen metin kaydedilen metindir. Hook önce `onEnd`, sonra son birikmiş metni verir; son parça editöre ve `textValue`'ya girer, editör yeniden düzenlenebilir olur. Yalnız son parçada metin gelirse eski metin değil son parça kalır. | `ai-card-block.tsx` | "akış bitince gelen son parça …", "yalnız son parçada metin …", akış testinde `isEditable` |

Notlar:
- `libs/mindash` değişiklikleri geriye uyumlu. Tek yan etki: `color` özelliği açık olan editörler (varsayılan şema) artık yüklenen içerikteki `background-color` span'ını da koruyor; daha önce bu atılıyordu.
- P-4'teki sözleşme sapması (kopyanın şirket cevabı değil birimin kendi satırlarını saklaması) PY kaydını bekliyor. Rapordaki G-9 "sapma yok" ifadesi yalnız FE uç/alan sözleşmesi içindir.
- P-5, P-6, P-8, P-9 ve P-10 frontend dışında; P-9 kararı PY/UI-UX'te.

Doğrulama:
- Prettier temiz.
- ESLint 0 hata; kalan uyarılar `extensions.ts` ve `rich-text-editor.tsx`'te önceden var olan `any`'ler (yeni kodda yok).
- tsc'de yalnız bilinen `index.spec.tsx` hatası.
- Hedefli: `ai-card-editor-table` 20/20, `ai-text-to-html` 10/10. Paydaş ve editör testleri (`sholder-section-editor`, `sholder-sections`, `answer-editor`, `answer-editor-quill`, `share-holder-report-versions`, `ai-card-block-preparing`) 186/186.
- esg tam tur 84/85 suite, 1723/1723 test geçti; düşen yalnız bilinen `index.spec.tsx`.

QA ek adımları:
1. AI ESG/TSRS'de Sustable AI ile metin üretin. Metin paragraflarla akmalı; üretim sırasında editöre yazılamamalı. Kaydedin, yenileyin: metin hâlâ paragraflı olmalı. Word'de paragraflar ayrı görünmeli (birleştirme dahil).
2. Bir kartın metnini tamamen silip kaydedin: hata olmamalı (`ERR106` yok), yenileyince kart boş gelmeli.
3. Görselli, renkli, başlıklı, girintili eski bir kartı açın, bir kelime değiştirip kaydedin: biçimler ve görsel durmalı, Word'de de görünmeli. Bir görsel yapıştırın: kalmalı.
4. Paydaş portalı Rapor Bölümleri'nde görsel yapıştırın: bugünkü gibi atılmalı.
5. İç paydaş rapor detayında "Güncel içerik" ve gönderim kipi notlarını okuyun: metinler "birimin son kaydettiği cevaplar" demeli; kopyada eksik soru notu görünmeli.

## QA düzeltmeleri (Faz 2: H-2, G-5)
- **H-2:** Sürüm seçiliyken bilgi kutusundaki "Güncel içeriğe dön / Back to current content" düğmesi ve hata kutusundaki düğmeler `whiteSpace: nowrap`, `flexShrink: 0` aldı. Yazı TR, EN ve dar ekranda tek satırda kalır. Dosyalar: `report-detail/version-strip.tsx`, `report-detail-tabs.tsx`. Test: `share-holder-report-versions.spec.tsx` (hesaplanan stil).
- **G-5:** Tablo ekleme kutusuna sınırı aşan değer (11 sütun ya da 51 satır) yazılınca değer artık sessizce kırpılmıyor:
  - Alan hata durumuna geçer.
  - "Ekle" tablo eklemez ve düzenlemedeki sınır uyarısını verir ("Tablo en fazla 10 sütun ve 50 satır olabilir; değişiklik uygulanmadı.").
  - Kutu açık kalır; değer düzeltilince tablo eklenir.
  - Değişiklik ortak mindash araç çubuğunda (`toolbar.tsx`, `rich-text-editor.tsx` uyarıyı iletir). Bu yüzden soru cevabı editörü, paydaş bölüm editörü ve EFR kartı aynı davranır.
  - Testler: `answer-editor.spec.tsx` (sütun, satır, düzeltince ekleme; eski "99×30 → 50×10 kırpma" beklentisi kaldırıldı), `sholder-section-editor.spec.tsx`.
- **Doğrulama:**
  - prettier temiz; eslint 0 hata (önceden var olan `any` uyarıları).
  - tsc'de yalnız bilinen `index.spec.tsx` hatası.
  - esg tam tur 84/85 suite, 1726/1726 test geçti; düşen yalnız bilinen `index.spec.tsx`.

## Geri bildirim turu (2026-11-27, Linear yorumu: Kübra Durapli)

**Madde 2-3 — birleştirmede taslak tablosu:**
- `ai-consolidate.ts`: `ConsolidationSource.tables` (taslağın üst düzey, dolu tablolarının HTML'i;
  `htmlTables`), `selectedTables(sources, selected)` (kaynak sırası, tekrarsız).
- `ai-card-block.tsx` `runConsolidate`: akış metni `aiTextToHtml(text) + tablolar` olarak yazılır; tablolar
  AI'dan geçmez, aynen eklenir.

**Madde 6 — gönderim penceresi:**
- `send-form-dialog-base.tsx`: "Kısmen doldurulmuş zorunlu sorular" grubu üst (engelleyen) bölmeye taşındı;
  gönderimi engeller. Alt bölmede opsiyoneller ve kaydedilmemişler kalır.
- `send-utils.ts` `hasAnyAnswer`: görünür içerik arar (`hasVisibleContent`); boş değerli satır cevap değildir.
  Test ortamındaki 101-1 (cevapsız ama "kısmen" listesinde) bu nedenle görünüyordu.
- Backend ERR096 değişmedi: engel ön yüzde.

**Testler:** `sholder-send-form.spec.tsx` (F-2 yeniden yazıldı, 101-1 senaryosu eklendi), `ai-consolidate.spec.ts`
(+2), `ai-card-block-preparing.spec.tsx` (+1), `ai-consolidate-dialog.spec.tsx` (tip). esg: 1723/1723
(`specs/index.spec.tsx` önceden de kırık). `tsc` ve lint temiz.

**İnceleme düzeltmeleri (R-1, R-3, R-6, R-8, R-10):** `ConsolidationSource.html` (tablolar render'da değil
birleştirme anında `consolidationTables` ile ayrıştırılır, `DOMParser` korumalı); seçilenlerin hepsi yalnız
tabloysa istek atılmaz, tablolar doğrudan yazılır; tekrar anahtarı etiket arası boşluğa duyarsız; TSRS
`isAnswered` seçmeli soruda seçim varsa cevaplı; pencere yorumu güncellendi. esg 1725/1725, `tsc`/lint temiz.

## Geri bildirim turu 2 (2026-11-27): zorunlu soruda kısmi kayıt

**Karar:** Paydaş portalında (ESG + TSRS, iç ve dış paydaş) kayıt hiçbir zorunluluk nedeniyle engellenmez;
zorunluluk yalnız gönderim penceresinde uygulanır. Örnek: GRI 305-1 "b"de yalnız CO2 ve CH4 dolu iken
"Kaydet" artık istek atar (önceden N2O satırında "Zorunlu soruda bu satır doldurulmalıdır." çıkıyordu).

**Yapılanlar:**
- `answer-rows.ts`: `areRowsRequired`, `ROW_REQUIRED_ERROR`, `requiredRowRules`, `invalidAnswersMessageKey`
  silindi; dosya başına "kayıtta zorunluluk denetlenmez" notu eklendi.
- `default-question.tsx`, `multiple-question.tsx`, `unit-value-field.tsx`: satır kuralı (`rules`) kaldırıldı.
  Ölü kalan satır hatası mantığı da silindi: başlığın kırmızılaşması ve kayıtta hatalı satırı açan `useEffect`.
- `conditional-answer-fields.tsx`: `mandatory` prop'u ve ana sorunun "required" kuralı kaldırıldı. Bu prop'u
  yalnız iki paydaş diyaloğu kullanıyordu. Zorunlu koşullu soru Evet/Hayır seçilmeden de kaydedilir.
  "Evet"te açıklama zorunluluğu kalır: bu soru zorunluluğu değil, Evet cevabının tutarlılık kuralı.
  Şirket ekranında da aynı davranır.
- `sholder-gri-dialog/index.tsx`, `sholder-tsrs/dialog/index.tsx`: `mandatory` geçişi kaldırıldı. Kalan tek
  doğrulama hatası "Evet + boş açıklama"; bu durumda uyarı sabit `gri.answerRow.formInvalid` anahtarıyla çıkar.
- i18n (TR + EN, `shared/esg/gri.ts`): `answerRow.mandatoryError` silindi. `formInvalid` metni
  "İşaretli alanlar düzeltilmeden kaydedilemez." / "Fix the highlighted fields before saving." oldu; eski
  metin "Zorunlu alanlar …" artık yanıltıcıydı.
- `platform/esg/CLAUDE.md`: paydaş satır kuralı notu güncellendi.
- Değişmeyenler: soru listesi durum renkleri/ikonları ve yüzdeler, gönderim penceresi (`send-utils.ts`,
  `send-form-dialog-base.tsx`). Seçmeli ve özel sorularda zaten kayıt kuralı yoktu.

**Değişen dosyalar (`platform/esg/`):**
- `src/components/shareholder-questions/{answer-rows.ts,default-question.tsx,multiple-question.tsx,unit-value-field.tsx}`
- `src/components/conditional-question/conditional-answer-fields.tsx`
- `src/views/sholder/sholder-gri-dialog/index.tsx`, `src/views/sholder-tsrs/dialog/index.tsx`
- `src/app/locales/{tr,en}/shared/esg/gri.ts`
- `specs/sholder-answer-rows.spec.tsx`, `specs/answer-editor.spec.tsx`, `CLAUDE.md`

**Testler (`sholder-answer-rows.spec.tsx`, GRI ve TSRS diyaloğunda ayrı ayrı koşar):**
- Yeni: zorunlu çok satırlı (MULTIPLE) soruda yalnız bir satır dolu iken kaydet isteği atılır; boş satır `""`
  ile gider, uyarı çıkmaz.
- Yeni: zorunlu soru tamamen boş da kaydedilir.
- Yeni: zorunlu koşullu soru Evet/Hayır seçilmeden kaydedilir (`conditionAnswer: null`). `RHFRadioGroup` taklidi
  artık kuralı kaydediyor; kural olsaydı test düşerdi.
- Yeniden yazıldı: "soru değiştirirken yarım zorunlu soru" artık uyarısız kaydedilip geçer.
- Locale: `formInvalid` dört dosyada da var, `mandatoryError` hiçbirinde yok.
- Kaldırıldı: eski kural ve uyarı anahtarı birim testleri.
- `answer-editor.spec.tsx`: silinen anahtarın yerine örnek ileti olarak `gri.conditional.explanationRequired`.

**Doğrulama:**
- esg tam jest turu: 84/85 suite, 1738/1738 test geçti; düşen yalnız bilinen `specs/index.spec.tsx`.
- `tsc --noEmit` (esg): yalnız bilinen `specs/index.spec.tsx` hatası.
- eslint değişen dosyalarda 0 hata; 3 uyarı önceden vardı (`exhaustive-deps`). prettier temiz.

**Açık noktalar:**
- Backend gevşemesi başka ajanda. ERR095 (satır zorunluluğu) ve ERR359 (koşullu ana soru) gelirse ön yüz yine
  gösterir. Eşlemeler duruyor: `conditionErrorFrom`, `portal.tables.errors.mandatory`. Backend bu kodları
  kaldırırsa bu eşlemeler ölü kalır; o zaman temizlenmeli.
- Paydaş tablosundan soru girişi (`sholder/tables`) ön yüzde zaten zorunluluk denetlemiyordu; yalnız sunucu
  hatasını eşliyor.

### Direktör eki (2026-11-27)
- Backend artık ERR095 ve ERR359 üretmediği için eşlemeleri silindi: `conditional-utils.ts` (ERR359),
  `sholder/tables/table-utils.ts` (ERR095), i18n `gri.conditional.mainAnswerRequired`,
  `portal.tables.errors.mandatory` (TR/EN); `sholder-tables.spec.tsx` anahtar listesi güncellendi.
- `send-utils.ts` `hasAnyAnswer` yorumu yeni backend davranışına göre güncellendi (R2-9).
- esg jest 1738/1738 (yalnız bilinen `specs/index.spec.tsx`), tsc temiz, lint'te yalnız eski uyarılar.
