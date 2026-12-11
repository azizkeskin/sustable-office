# 01 — Analiz: TECH-513 vakifbank-gelistirmeler-2

Yazan: IT Direktörü (ön analiz) · Sürüm: onaylı (kullanıcı, 2026-11-26: "Onayla, başla")

Kısaltmalar: BE = `sustable-backend/src/main/java/io/sustable/api/`, AI = `sustable-ai/src/main/java/com/sustable/ai/`,
FE = `sustable-frontend/platform/esg/src/`. Satır numaraları 2026-11-26 durumundadır.

## Amaç
Vakıfbank'ın ikinci geri bildirim turunu (10 madde) kapatmak: EFR metin üretiminin hızı ve doğruluğu, taslak
birleştirmenin tekrar ayıklaması, paydaş portalında bölüm metnine tablo ve gönderim öncesi eksik uyarısı,
birimlere ve yetkililere giden e-postaların metni/önceliği/iletişim bilgisi, birimlerin orijinal verisine erişim.

## Dal stratejisi (önemli)
- Genel kod akışı: iş dalı (`develmaster` tabanlı) → `develmaster` → `prod` → `vakifbank` (TECH-509 bu yoldan gitti).
- **Paydaş e-postalarının Vakıfbank metinleri yalnız `vakifbank` dalında** (51b39131, 2026-10-30, LDAP iç paydaş
  akışı): `share-holder-internal*.html`, `share-holder-authorised*.html`, `ShareHolderAuthorisedPersonMailService`,
  `ShareHolderLdapService`. develmaster'da bu şablonlar ve "Müdürümüz" yok.
- EFR (1, 2, 9) ve paydaş formu (3, 6, 11) kodu iki dalda aynı → genel iş dalında yapılır.
- Öneri: iki dal.
  - `feature/TECH-513-vakifbank-gelistirmeler-2` ← yerel `develmaster` (BE, FE, sustable-ai `master`): 1, 2, 3, 6, 9, 11
    ve genel e-posta altyapısı (8'in öncelik başlığı, 7'nin property'si).
  - `feature/TECH-513-vakifbank-mail` ← yerel `vakifbank` (yalnız BE): 4, 5, 7 ve 8'in şablon kısımları. Yalnız
    `vakifbank`'a birleşir. (Dal kuralındaki "süren geliştirmenin dalından açılabilir" istisnası; kullanıcı onayı gerekir.)

## Mevcut durum ve kök nedenler

### 1 — Metin yazdırma birkaç dakika sürüyor
- Akış: FE `views/ai/shared/ai-card-block.tsx:144-166` → `GET /esg/efr/generate` (SSE) → BE
  `EsgEfrReportController:300` → `EsgEfrReportService.generateContent:669-753` → `AiContentStreamClient` →
  sustable-ai `AiContentService.stream:136-148`. Bölüm başına tek LLM çağrısı, akış (streaming) uçtan uca var.
- Süreyi büyütenler:
  - İsteme dönemin **tüm** taslak olmayan EFR bölümleri `<referans_icerikler>` olarak gidiyor; her biri 1500 karaktere
    kırpılıyor ama **ham HTML** (`EsgEfrReportService:686-692`, `EsgEfrPromptBuilder:16,86-101`). 40 bölümde ~60 bin karakter.
  - DB istemi uzun çıktı istiyor ("derinlikli, kapsamlı ve ayrıntılı", "stratejik kapanış": `V21_51__esg_efr_prompt_v2.sql:16,21`).
  - Çıktı sınırı (`maxTokens`) yok; Gemini'de thinking bütçesi tanımsız (dinamik düşünme açık).
  - sustable-ai her akış parçasını INFO loglıyor (`AiContentService:283`).
- Ekran görüntüsü SaaS'tan (Gemini 2.5 Flash). Bankada model on-prem (`ai.provider=vakifbank`, `VakifbankLlmConfig`);
  orada süre büyük ölçüde modelin kendisi. Prometheus metrikleri hazır (`docs/AI_METRICS.md`): TTFT ve toplam süre
  karşılaştırılarak darboğaz ayrılabilir; bankada `VAKIFBANK_LLM_STREAM_USAGE=false` olduğu için token metriği yok.

### 2 — Taslak birleştirme metni az değiştiriyor
- `EsgEfrConsolidateService` + `EsgEfrConsolidatePromptBuilder:19-27,78`. İstem kâğıt üzerinde yeniden yazma ve tekrar
  ayıklama istiyor; ama "tekrar etmeyen bilgi kısaltılmaz ve atlanmaz", "olgular korunur", "çelişen iki değer de
  korunur" kuralları ve **hedef uzunluk olmaması** modeli kaynak cümleleri korumaya itiyor.
- `AiTextOverlap` örtüşmeyi ölçüyor (5-gram, eşik 0.5) ama yalnız WARN logu; yeniden deneme yok.
- Diğer EFR bölümleri birleştirmeye referans olarak gitmiyor → bölümler arası tekrar hiç denetlenmiyor.
- Cevap (bankaya): Evet, taslaklar arası parafraz tekrarı ve diğer bölümlerle tekrar riski var.

### 3 — Rapor Bölümleri editörüne tablo
- GRI Ek Sorular editörü TipTap (`components/answer-editor/answer-editor.tsx:102`, şema `answer-schema.ts:15-44`,
  10×50 sınır, `answerTable` ortam bayrağı). Bölüm editörü eski Quill 1 (`views/sholder/sections/section-row.tsx:180`);
  Quill 1'de tablo yok.
- BE hazır: `ShareHolderSectionHtml` (jsoup `relaxed`) `<table>`, `colspan`, `rowspan`'e izin veriyor; aktarma HTML'i
  aynen `EsgAiEfrContent`'e yazıyor; Word yolu (`HtmlToWordConverter:370,480-542`) tabloyu gerçek Word tablosu basıyor.
- Eksikler: bölümde tablo boyut sınırı yok (cevaplardaki ERR524 gibi); hücreleri dolu ama metinsiz bir bölüm
  `hasVisibleContent` ile "boş" sayılabilir; şirketin EFR kart editörü de Quill → aktarılan tablo şirket tarafında
  düzenlenince düşebilir (doğrulanmalı).

### 4 — "Müdürümüz" → "Yöneticimiz"
- Yalnız `vakifbank` dalı, 3 şablon, "Değerli Müdürümüz,": `share-holder-authorised.html`,
  `share-holder-authorised-reminder.html`, `share-holder-authorised-completed.html`. Test:
  `SendEmailServiceShareHolderTest` (3 assert). "Sürdürülebilir Bankacılık Müdürlüğü" imzası kurum adıdır, değişmez.

### 5 — Yetkili e-postasına sisteme erişim butonu
- Yetkili = iç paydaş kaydındaki `EMAIL` + `AUTHORISED_PERSON` (`EsgShareHolderCompany`/`TsrsShareHolderCompany`).
- Buton kuralı `authorisedPersonMail` (ESG orch. ~:475-505, TSRS ~:467): yetkili token kullanıcısıysa kişisel token
  linki, platform kullanıcısıysa `/auth/login`, **ikisi de değilse `hideFormLink=true` → buton yok**. Tamamlanma
  mailinde (`share-holder-authorised-completed.html`) hiç buton yok.
- LDAP akışında yetkili, seçilen personelden biri ve platform kullanıcısı açılıyor → buton görünmeli. Elle açılan iç
  paydaşta yetkili serbest e-posta ise buton çıkmıyor; şikâyet büyük olasılıkla bu.

### 6 — Gönderim öncesi eksik/kaydedilmemiş uyarısı
- FE `views/sholder/send/send-form-dialog-base.tsx` yalnız **zorunlu** tamamlanmamış bölüm/tabloları başlıklarıyla
  listeliyor (`send-utils.ts` `incompleteMandatory*`, `mandatory &&` süzgeci). Sorular diyalogda yok.
- "Zorunlu sorularda çıkan uyarı" aslında BE hatası: `/send` → `finalized` → ERR096 (`MandatoryItemsMissing`, en çok
  10 ad), FE'de snackbar.
- Kaydedilmemiş değişiklik yalnız boolean `contentDirty` (`views/sholder/index.tsx:57`); başlık listesi panellerde
  yerel (`sections-panel.tsx:94-103`, `tables-panel.tsx:69-95`), diyalog bakmıyor.
- Opsiyonel eksik BE'de engellemiyor; BE değişikliği gerekmiyor.

### 7 — Birim e-postalarına iletişim bilgileri
- Bugün yapılandırma noktası yok; şablonlarda düz metin "Sürdürülebilir Bankacılık Müdürlüğü ekibimizle iletişime
  geçebilirsiniz" (`share-holder-internal.html:41`, reminder benzeri).

### 8 — Birim e-postaları "Yüksek Öncelikli" ve renkli
- `X-Priority`/`Importance` başlığı hiçbir yerde yok. Gönderim `SendEmailService` içinde 4 ayrı `createMimeMessage`;
  birim davet/hatırlatma `sendInternalShareHolderEmail` → `sendEmailWithHtmlTemplate` (tekli ve BCC'li iki overload).
  Aynı metot yetkili mailini de gönderiyor.
- Şablonlar **zaten renkli** (sarı bant `#FFBD17`, koyu buton, gri zemin, satır içi stil, görselsiz). "Renkli görünüm"
  talebi yeni tasarım mı, yoksa bankanın Outlook'unda stillerin düşmesi mi belirsiz.

### 9 — AI girdileri metne eksik aktarıyor ("ERTA")
Kök neden adayları (olasılık sırasıyla):
1. **Büyük harf yasağı:** kuyruk talimatı `EsgEfrPromptBuilder:31` ve DB istemi `V21_51…sql:28`: "GRI, ÇSY, IFRS,
   TSRS gibi yerleşik kısaltmalar büyük harfle yazılabilir; bunun dışında tamamı büyük harf kelime kullanılmaz."
   "ERTA" gibi büyük harfli özel adlar atlanıyor ya da değiştiriliyor.
2. **Seçenekli sorularda serbest metin düşüyor:** yalnız seçeneğin açıklaması giriyor, `answerDetail.getAnswer()`
   okunmuyor (`EsgAiOrchestrator:357-388`; TSRS ikizi `TsrsAiOrchestrator:~310`).
3. Soru başına yalnız ilk `EsgAnswer` (`findFirst`, `EsgAiOrchestrator:348-352,498-503`).
4. Tablo kuralı (`EsgEfrPromptBuilder:25`): tablo değerleri tek tek yazılmıyor.
5. Referans bölümlerle "aynı verileri tekrar etmemeli" (`V21_51…sql:15`) ve kelime aralığı özetlemeye itiyor.
- `AiOutputValidator` terim denetimi yapmıyor; `NUMBER_MISSING` yalnız log. İstem içeriği loglanmadığı için ERTA
  vakası doğrudan doğrulanamıyor → yerelde ilgili cevap tipiyle yeniden üretilecek.

### 11 — Birimlerin orijinal verisine erişim (bilgi talebi)
- **Dış paydaş:** Evet. Paydaş cevapları ayrı tablolarda; aktarma kopyalar, şirket düzenlemesi paydaş kaydını
  değiştirmez. Paydaşlar → rapor detayı (Sorular / Rapor Bölümleri / Tablolar) salt okunur gösterir
  (`EsgShareHolderDataController:167/182/197/254`). Gösterilen, son gönderimin hâli; "ilk gönderim" değil.
- **İç paydaş (Vakıfbank birimleri):** Soru cevaplarında **hayır**. Kayıt anında şirketin `EsgAnswer`'ına aynalanıyor
  (`EsgShareHolderBuiltinRows:261-265`, `EsgFinarAnswerWriter:153-165`), form şirket cevabını okuyup gösteriyor;
  birim tekrar kaydederse şirket düzeltmesi birimin satırına yazılıyor. Bölüm ve tablo hücreleri ayrı tutuluyor
  (orijinal var, son hâl). Gönderim anında kopya/sürüm/denetim kaydı yok; geri çekmede kayıt yerinde güncelleniyor.

## İş kuralları (taslak)
- **IK-1:** EFR metin üretimi isteminde girdi verisinde geçen ad, kısaltma ve terimler (büyük harfli olanlar dahil)
  metinde aynen korunur.
- **IK-2:** Seçenekli soruda seçenekle birlikte girilen serbest metin de isteme girer (ESG ve TSRS).
- **IK-3:** EFR referans içerikleri isteme düz metin olarak ve toplam bir karakter bütçesi içinde gider.
- **IK-4:** Taslak birleştirme, toplam kaynak uzunluğundan belirgin biçimde kısa, tekrarsız tek metin üretir; diğer
  EFR bölümlerinde yazılmış genel ifadeleri tekrar etmez; taslaklardaki olgular referanslarda geçse de korunur
  (öncelik: tekrar ayıklama → olgu koruma → uzunluk; Direktör kararı, inceleme B-1/B-3).
- **IK-5:** Paydaş portalında bölüm metni editörü, GRI Ek Sorular'daki sınırlarla (10 sütun × 50 satır) basit tablo
  destekler; tablo şirkete aktarılır ve Word'de tablo olarak basılır.
- **IK-6:** Rapor gönderiminde eksik zorunlu ve opsiyonel kalemler ile kaydedilmemiş değişiklikler, istek backend'e
  gitmeden frontend'de bir pop-up'ta başlıklarıyla gösterilir. Zorunlu eksik varken gönderim yapılmaz; yalnız
  opsiyonel/kaydedilmemiş varsa kullanıcı "Yine de gönder" diyebilir. Backend kuralları değişmez.
  Engelleyen "zorunlu eksik" backend'in ERR096 kuralıyla aynıdır (hiç cevabı olmayan zorunlu soru + zorunlu
  bölüm/tablo kuralı); kısmen doldurulmuş zorunlu sorular uyarı olarak listelenir (Direktör kararı, inceleme F-2).
- **IK-7:** Birimlere ve yetkililere giden davet, hatırlatma ve tamamlanma e-postaları yüksek öncelikli gönderilir ve
  yapılandırılabilir (property/env) iletişim listesini içerir.
- **IK-8:** Yetkili e-postalarında hitap "Değerli Yöneticimiz,"dir ve her yetkili e-postasında sisteme erişim butonu
  bulunur; yetkili sistem kullanıcısı değilse buton kişisel token linkidir ve birimin formunda düzenleme sağlar.
- **IK-9:** Paydaşın her gönderimi değiştirilemez bir kopya olarak saklanır; şirket, Paydaşlar ekranından gönderilen
  sürümleri (ilk gönderim dahil) görebilir. ESG ve TSRS.

## Kabul kriterleri (taslak)
- **KK-1:** Bir sorunun cevabında "ERTA" geçtiğinde, o bölüm için üretilen metinde "ERTA" aynen geçer. (IK-1)
- **KK-2:** "Diğer" seçeneğine "ERTA" yazılmış seçenekli bir soruda üretilen istemde "ERTA" bulunur (birim testi; ESG ve TSRS). (IK-2)
- **KK-3:** 40 bölümlü bir dönemde metin üretim isteminin referans kısmı ham HTML içermez ve belirlenen bütçeyi aşmaz
  (birim testi). (IK-3)
- **KK-4:** Aynı ortamda ve aynı bölümde üretim süresi (Prometheus `sustable_ai_client_requests_seconds{flow="EFR"}`)
  değişiklik öncesine göre ölçülerek raporlanır; hedef sayı ölçümden sonra konur. (IK-3)
- **KK-5:** Ortak cümleler içeren iki taslak birleştirildiğinde, sonuç toplam kaynak kelimesinin en çok %80'idir ve
  örtüşme oranı (`AiTextOverlap`) 0,5'in altındadır; aşılırsa WARN logu yazılır (akış sonrası yeniden deneme FE desteği ister, Faz 2). (IK-4)
- **KK-6:** Paydaş portalında Rapor Bölümleri editöründe tablo düğmesi vardır (bayrak açıkken); eklenen tablo kaydedilir,
  sayfa yenilenince durur, şirkete aktarılınca EFR bölümünde ve Word çıktısında tablo olarak görünür. (IK-5)
- **KK-7:** Sınırı aşan tablo (11 sütun ya da 51 satır) BE'de reddedilir; yalnız tablo içeren bölüm boş sayılmaz. (IK-5)
- **KK-8:** Tablosuz eski (Quill) bölüm içerikleri yeni editörde kayıpsız açılır ve kaydedilir. (IK-5)
- **KK-9:** "Rapor Gönderin"e basıldığında eksik zorunlu sorular, bölümler ve tablolar pop-up'ta başlıklarıyla
  listelenir, Gönder kapalıdır ve `/send` isteği atılmaz. (IK-6)
- **KK-10:** Zorunlu eksik yokken eksik opsiyonel sorular/bölümler/tablolar ve kaydedilmemiş bölüm/tablolar pop-up'ta
  başlıklarıyla listelenir; "Yine de gönder" ile gönderim yapılır. Eksik yoksa pop-up mevcut onay penceresidir. (IK-6)
- **KK-11:** Birim ve yetkili davet, hatırlatma ve tamamlanma e-postaları `X-Priority: 1`, `Importance: High`
  başlıklarıyla gider; diğer e-postalar (şifre sıfırlama vb.) değişmez. (IK-7)
- **KK-12:** Aynı e-postalarda yapılandırılan kişilerin adı ve e-postası (mailto) görünür; liste boşsa blok gizlenir.
  (IK-7)
- **KK-13:** Üç yetkili şablonunda "Değerli Yöneticimiz," yazar; "Müdürümüz" geçmez. (IK-8)
- **KK-14:** Yetkili platform kullanıcısı olmasa da davet, hatırlatma ve tamamlanma e-postalarında kişisel token
  linkli erişim butonu bulunur; yetkili bu linkle birimin formunu açıp değişiklik kaydedebilir. Başka birimin
  formuna bu linkle erişilemez. (IK-8)
- **KK-15:** Birim gönderdikten sonra şirket cevabı değiştirdiğinde Paydaşlar → rapor detayında birimin gönderdiği
  orijinal değer görünür; geri çekip yeniden gönderdiğinde iki gönderim ayrı sürüm olarak listelenir. (IK-9)
- **KK-16:** Bölüm, tablo ve soru cevapları gönderim kopyasında yer alır; kopya sonradan değiştirilemez ve yalnız o
  şirketin yetkili kullanıcıları erişir. (IK-9)

## Veri etkisi
- 1, 2, 9: istem değişikliği → yeni Flyway migration (`ESG_EFR_PROMPT` / `ESG_EFR_CONSOLIDATE` UPDATE) + kod kuyruğu;
  prompt `VERSION` artışı. Şema değişikliği yok.
- 3: şema yok; eski Quill HTML'i yüklemede dönüştürülür (`quillToTiptap`).
- 7: yeni `sustable.mail.share-holder.contacts[i].{name,email}` property'si (env ile, `vakifbank` profilinde değerler).
- 5: yetkili için iç paydaş token kaydı (mevcut tablo, yeni satır); şema değişikliği beklenmiyor (doğrulanacak).
- 11: yeni tablo (gönderim kopyası, JSON; paydaş, gönderim sırası, tarih) → migration; ESG ve TSRS.

## Uç durumlar ve hatalar
- Bankada LLM on-prem: Gemini'ye özgü ayarlar (thinking bütçesi) bankayı hızlandırmaz.
- Yetkili hesapsızken butonun nereye gideceği (token mı LDAP girişi mi) güvenlik kararıdır; token linki birimin
  formunda düzenleme yetkisi verir.
- Bölüm editörü değişimi, şirketin tablolu ön doldurma metnini (`prefill`) Quill'de silebilir; TipTap'e geçişle çözülür.
- Outlook "renkli" gösterim: `border-radius` vb. desteklenmez; tablo tabanlı arka plan renkleri korunur.

## Plan

### Faz 0 — Ölçüm ve yeniden üretim (yarım gün)
1. Yerelde ERTA vakasını yeniden üret: farklı soru tipleriyle (metin, seçenekli "Diğer", tablo) istemi logla, hangi
   adımda düştüğünü kesinleştir. (KK-1, KK-2)
2. Bankadan `flow="EFR"` TTFT/toplam süre ve `VAKIFBANK_LLM_STREAM_USAGE=true` ile girdi/çıktı token sayılarını iste
   (ya da `efr-test-ortami` ile banka imajında istem boyutunu ölç). Darboğaz: istem mi, çıktı mı, model mi. (KK-4)

### Faz 1 — Hızlı ve düşük riskli (genel dal + vakifbank mail dalı)
| # | İş | Depo / dal | KK |
|---|---|---|---|
| 9 | Büyük harf kuralına "verideki ad ve kısaltmalar aynen korunur" istisnası (kod kuyruğu + migration); seçenekli soruda serbest metni isteme ekle (ESG+TSRS); `findFirst` yerine tüm cevaplar; tablo kuralına "metin hücreleri korunur"; `AiOutputValidator`'a `TERM_MISSING` (log) | BE genel | KK-1, KK-2 |
| 1 | Referansları düz metne çevir, toplam bütçe koy (ya da yalnız aynı ana başlığın bölümleri); DB istemindeki "kapsamlı/stratejik kapanış" sadeleştir; sustable-ai'de Vakıfbank LLM için `maxTokens` varsayılanı ve parça logunu DEBUG; FE'de ilk parçaya kadar "hazırlanıyor" durumu. Gemini ayarları kapsam dışı | BE genel, AI `master`→`vakifbank`, FE | KK-3, KK-4 |
| 2 | Birleştirme istemine hedef uzunluk, "aynı olgu tek cümle" kuralı, diğer bölümleri referans olarak ekle; örtüşme > 0,5'te bir kez sert istemle yeniden dene | BE genel | KK-5 |
| 8a | `sendEmailWithHtmlTemplate`'e öncelik parametresi; `X-Priority: 1`, `Importance: High`, `X-MSMail-Priority: High`; birim + yetkili davet/hatırlatma/tamamlanma çağrıları `true` geçirir | BE genel (altyapı) + vakifbank (çağrılar) | KK-11 |
| 7 | `@ConfigurationProperties("sustable.mail.share-holder")` iletişim listesi; birim ve yetkili şablonlarında `th:each` (iç paydaş 2 + yetkili 3 şablon); değerler `vakifbank` ortam yapılandırmasında | BE genel (property) + vakifbank (şablon, değerler) | KK-12 |
| 4 | Üç şablonda "Değerli Yöneticimiz,"; testleri güncelle | BE vakifbank | KK-13 |
| 6 | Yalnız FE: "Rapor Gönderin"de sorular + bölümler + tablolar için zorunlu/opsiyonel eksikler ve kaydedilmemiş kalemler tek pop-up'ta başlıklarıyla; zorunlu eksikte Gönder kapalı, aksi hâlde "Yine de gönder"; `onDirtyChange` boolean yerine başlık listesi; BE değişmez | FE genel | KK-9, KK-10 |

### Faz 2 — Karar gerektiren / büyük
| # | İş | Depo / dal | KK |
|---|---|---|---|
| 3 | Bölüm editörünü Quill → TipTap (`RichTextEditor`, `answerToolbar` + bayrak); `onEdit` kaynak mantığı, `section-utils` güncellemesi, `quillToTiptap`; BE'de bölüm tablo sınırı ve "tablo görünür içeriktir" kuralı; Word'de doğrulama. Aktarılan tablonun şirket EFR kart editöründe (Quill) korunup korunmadığı test edilir; düşüyorsa o editör de TipTap'e taşınır | FE + BE genel | KK-6, KK-7, KK-8 |
| 5 | Hesapsız yetkiliye kişisel token linki: yetkili için iç paydaş token kaydı (`EsgInternalShareHolderUser` ve TSRS ikizi) ve link; tamamlanma mailine de buton; `yetki-denetcisi` ile token kapsamı denetimi | BE vakifbank | KK-14 |
| 8b | "Renkli görünüm" — bankadan örnek alınınca şablon tasarımı (UI/UX) | BE vakifbank | — |
| 11 | Bankaya bilgi yanıtı (yukarıdaki sonuç) + `finalized`'da her gönderimin değiştirilemez kopyası (yeni tablo, JSON; sorular, bölümler, tablolar; ESG+TSRS); yeni salt okunur uçlar; rapor detayında sürüm seçici ("İlk gönderim" etiketi) | BE + FE genel | KK-15, KK-16 |

### Doğrulama
- BE: birim testleri (istem kurucu, `EsgAiOrchestrator` serbest metin, `SendEmailService` başlıkları/iletişim listesi,
  `ShareHolderSectionHtml` tablo sınırı), `mvn -o test -Dtest=...`; tam tur.
- AI kalitesi: yerelde Vakıfbank benzeri veriyle önce/sonra metin karşılaştırması (ERTA, birleştirme oranı).
- FE: `lokal-e2e` ile paydaş portalı (tablo, gönder diyaloğu), e-postalar yerel SMTP'de (başlıklar, Outlook görünümü
  için `efr-test-ortami`).
- Commit öncesi Fable (high) review ve backend'de `yetki-denetcisi` (5 ve 11).

## Kararlar (kullanıcı, 2026-11-26)
- **Dal:** iki dal. Genel kalemler `feature/TECH-513-vakifbank-gelistirmeler-2` ← yerel `develmaster` (sustable-ai'de
  `master`); e-posta şablonları `feature/TECH-513-vakifbank-mail` ← yerel `vakifbank`, yalnız `vakifbank`'a birleşir.
- **1:** Yalnız banka (on-prem LLM). Gemini'ye özgü ayarlar (thinking bütçesi, model değişimi) kapsam dışı; istem
  küçültme, çıktı sınırı (`VAKIFBANK_LLM_MAX_TOKENS`) ve bankadan ölçüm (`VAKIFBANK_LLM_STREAM_USAGE=true`,
  `flow="EFR"` süreleri) üzerine yoğunlaşılır.
- **3:** Önce aktarılan tablonun şirket EFR kart editöründe (Quill) korunup korunmadığı doğrulanır; düşüyorsa o
  editör de TipTap'e taşınır.
- **5:** Hesapsız yetkiliye kişisel token linki: yetkili için iç paydaş token kaydı açılır, buton birimin formunu
  açar ve yetkili orada düzenleyebilir.
- **6:** "Rapor Gönderin"e basıldığında eksikler **frontend'de** yakalanır ve pop-up'ta başlıklarıyla gösterilir;
  backend aynen kalır (zorunlu eksikte ERR096 yine döner).
- **7:** İletişim listesi property/env (`sustable.mail.share-holder.contacts`).
- **7 ve 8 kapsamı:** iletişim listesi ve yüksek öncelik **birimler + yetkililer** (davet, hatırlatma, tamamlanma).
- **11:** Bankaya bilgi verilir **ve** her gönderimde değiştirilemez kopya saklanır; Paydaşlar → rapor detayında
  gönderilen sürüm görünür (ESG + TSRS, yeni tablo).

## Kararlar — Faz 2 (2026-11-26)
- Kullanıcı: "Faz 2'ye başla" (3, 5, 11; 8b bankayı bekliyor).
- Direktör (03-tasarim açık soruları): S-1 rapor detayında varsayılan "Güncel içerik", sürümler seçiciden; S-2 "değişti"
  çipi kapsam dışı; S-3 yetkilinin token'ı birim token kullanıcısıyla aynı yetkide (kaydet, gönder, geri çek); S-5 PY.
- Kullanıcı: tamamlanma mailinde buton üstü cümle Seçenek A ("…son teslim tarihine kadar raporu geri çekerek
  düzenleyebilirsiniz:"); davet mailindeki cümle "…izleyebilir ve gerektiğinde düzenleyebilirsiniz:" olarak güncellenir.
- G-10 sonucu: şirket EFR kart editörü (Quill) aktarılan tabloyu düşürüyor (dokunmadan kaydetmede bile). Kullanıcının "Önce
  doğrula, gerekirse taşı" kararı gereği G-13 (EFR kart editörü → TipTap) başlatıldı; ayrı UI/UX turu yok, G-8 ayarları.
- İç paydaş gönderim kopyası (Direktör kabulü): kopya birimin kendi kaydettiği satırlardır (aynalanan şirket cevabı
  değil); birimin hiç kaydetmediği, formda yalnız şirket cevabıyla görünen sorular kopyada yer almaz. KK-15'in amacı
  (birimin gönderdiği orijinal değer) buna uygundur.
- PY sapması (kabul): madde 5 şema değişikliği ister (`authorised_person` bayrağı, `vakifbank/V54_0_2`); "Veri etkisi"
  maddesi buna göre geçersiz.

## Açık sorular
- [ ] 8: "Renkli görünüm" ne demek (şablonlar zaten renkli) — örnek/ekran görüntüsü, hangi e-posta istemcisi? — banka
- [ ] 10. madde issue'da yok; atlandı mı? — Kübra Durapli
- [ ] 3: `answerTable` ortam bayrağı bölüm editöründe de aynı bayrakla mı açılsın? (varsayım: evet) — kullanıcı
- [ ] 6: Pop-up'ta zorunlu eksik varken "Gönder" kapalı mı kalsın (varsayım: evet, BE zaten reddediyor), yalnız
      opsiyonel/kaydedilmemiş varken "Yine de gönder" mi? Sorularda soru adı mı kategori adı mı? (varsayım: kategori
      başlığı + soru adı) — kullanıcı
- [ ] 11: Rapor detayında hangi sürüm varsayılan görünsün: ilk gönderim mi son gönderim mi? (varsayım: sürüm seçici,
      varsayılan son gönderim, "ilk gönderim" etiketiyle) — kullanıcı/UI-UX
