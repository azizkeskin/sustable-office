# 06 — Test Raporu: TECH-513 vakifbank-gelistirmeler-2

Yazan: QA Developer · Tur: 1 ve 2 · Tarih: 2026-11-26 · Kapsam: Faz 1 (KK-1, 2, 3, 4 yerel, 5, 9, 10, 11, 12, 13)

> **Güncel durum için dosyanın sonundaki "Tur 2" bölümüne bakın.** Tur 1'de tarayıcıda test edilemeyen KK-9, KK-10,
> F-1, F-2 ve AI kartı göstergesi Tur 2'de kullanıcı girişiyle uçtan uca test edildi ve geçti.

## Özet (Tur 1)
- **Geçti (kanıtlı):** KK-2, KK-3, KK-4 (yerel kısım), KK-11, KK-12, KK-13
- **Kısmen geçti:** KK-1 (istem, kural ve `TERM_MISSING` denetimi doğrulandı; "üretilen metinde ERTA geçer" gerçek LLM ister), KK-5 (istem hedefi ve kurallar doğrulandı; %80 ve örtüşme sonucu gerçek LLM ister)
- **Tarayıcıda test edilemedi (ortam engeli):** KK-9, KK-10, F-1 ("denetleniyor"), AI kartı "Metin hazırlanıyor…" göstergesi. Yerel uygulamada oturum yok ve test kimliği verilmedi; paydaş token linki de yalnız giriş ya da veritabanı sorgusuyla bulunabiliyor (QA kuralları gereği sorgulanmadı). Bu KK'ler için yalnız birim testi kanıtı var (334/334 geçti).
- **Ürün hatası (H):** Faz 1 kapsamında yok. Bir gözlem var (G-1, sustable-ai; bu işten önce de vardı).

## Ortam
- **Backend:** `sustable-backend/.claude/worktrees/tech-513`, dal `feature/TECH-513-vakifbank-gelistirmeler-2` (taban 743dfff0, commit'siz çalışma kopyası). Dev profili, `localhost:5432/sustable_prod`.
  Dış servislere istek gitmemesi için komut satırından yönlendirildi:
  - posta: yerel SMTP yakalayıcı `127.0.0.1:1025`
  - AI: `--ai.base.url=http://localhost:8282/api`
  - CORS: `localhost:4202`, `localhost:4204` eklendi
- **Migration:** backend açılışında **V54_1 yerel `sustable_prod`'a uygulandı** ("Successfully applied 1 migration"). `RAISE NOTICE` satırı görülmedi, yani hedefli `replace()` maddeleri yerel metinde eşleşti.
- **E-posta dalı:** `sustable-backend/.claude/worktrees/tech-513-mail`, dal `feature/TECH-513-vakifbank-mail` (taban 08495e94, commit'siz).
  - Uygulama ayağa kaldırılmadı, çünkü `vakifbank` dalının migration'ları yerel DB'ye girerdi.
  - Bunun yerine gerçek `SendEmailService`, gerçek Thymeleaf şablonları ve gerçek `JavaMailSenderImpl` jshell'den çağrıldı. Mesajlar yerel SMTP yakalayıcısına gönderildi, ürün kodu değişmedi.
- **AI:** `sustable-ai/.claude/worktrees/tech-513`, `vakifbank` profili (`ai.provider=vakifbank`). LLM olarak QA'nın yazdığı OpenAI uyumlu sahte uç kullanıldı (`127.0.0.1:18999`): ilk parçadan önce 4 sn bekler, sonra sabit metni akıtır. Gerçek LLM ya da anahtar kullanılmadı.
- **Frontend:** `sustable-frontend/.claude/worktrees/tech-513` (foundation 4204 + esg 4202). Worktree'de `.env` olmadığı için ana kopyanın `platform/esg/.env` değerleri ortam değişkeni olarak verildi; dosya kopyalanmadı.
- **Kullanıcı ve rol:** yok. Giriş için test kimliği verilmedi; tarayıcı profillerinde de oturum yok.
- **Şirket / dönem:** yok (bkz. ortam engeli).
- Bütün süreçler test sonunda durduruldu; worktree'lerin `git status` sayıları testten önceki ve sonraki hâlde aynı (33 / 14 / 8 / 26).

## Sonuçlar
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | (a) BE hedefli test seti (135 test). (b) Bağımsız deneme: jshell ile `EsgEfrPromptBuilder.user/system`'e "Banka ve iştiraki ERTA raporlama kapsamına dahildir." cevabı verildi; `AiPromptTerms` ile çıktı denetimi yapıldı. | Üretilen metinde "ERTA" aynen geçer. | (a) 135/135 geçti. (b) Kullanıcı isteminde `ERTA` var. Beklenen terimler `[ERTA]`. Çıktıda ERTA yoksa `missingTerms` → `[ERTA]` (`TERM_MISSING`), varsa `[]`. Kuyrukta yeni kural var: "<analiz_edilecek_veri> içinde geçen … kısaltmalar (tamamı büyük harfle yazılmış olanlar dahil) yazıldığı gibi, harfi harfine korunur". Prompt `VERSION` = `efr-2026-11-26`. Metinde ERTA'nın gerçekten geçmesi model davranışıdır; gerçek LLM olmadan doğrulanamadı. | kısmen geçti (istem/denetim geçti; LLM çıktısı test edilemedi) | `qa-ekran/KK-1-3-5-istem-olcumu.txt`; `EsgEfrPromptBuilderTest.kuyrukVeridekiAdVeKisaltmalariKorur`, `EsgEfrIstemTest`, `AiPromptTermsTest`, `AiOutputValidatorTest`, `AiContentStreamClientTest`, `V54_1EsgEfrPromptMigrationTest` (Testcontainers, 2 test) |
| KK-2 | BE testleri: ESG `EsgRaporYerlesikOzelSatirTest$Istem.secenekSerbestMetniIstemeGirer`, TSRS `TsrsAiIstemYerlesikOzelSatirTest`, `TsrsRaporYerlesikOzelSatirTest`. | "Diğer"e "ERTA" yazılmış seçmeli soruda istemde ERTA bulunur (ESG + TSRS). | Geçti: istemde "Diğer (ERTA)". Not: geliştirici raporundaki tespit geçerli. ESG platformu seçmeli soruda serbest metni bugün kaydetmiyor, yani ESG kısmı koruyucu. | geçti (birim testi; KK metni de birim testi istiyor) | `mvn -o test -Dtest=…` → 135 test, 0 hata, BUILD SUCCESS |
| KK-3 | jshell: 40 bölümlü dönem, her biri ~3.300 karakter Quill HTML'i (`<p class="ql-align-justify"><span style=…>`; toplam 132.400 karakter ham HTML). `EsgEfrReferences.forSection` + `EsgEfrPromptBuilder.user` çağrıldı. | Referans kısmı ham HTML içermez ve bütçeyi aşmaz (bölüm 600, toplam 6.000). | 10 referans, içerik toplamı 5.980 karakter, en uzun bölüm 598 karakter. Etiketlerle birlikte `<referans_icerikler>` bloğu 6.312 karakter. Blokta `<p`, `<span`, `style=`, `</p>` yok. Kullanıcı mesajı toplam 6.638 karakter, sistem istemi 2.282. | geçti | `qa-ekran/KK-1-3-5-istem-olcumu.txt`; `EsgEfrReferencesTest` (5) |
| KK-4 (yerel) | İstem boyutu ölçümü (KK-3 fikstürü). AI tarafında: sahte LLM ile `POST /api/google-gemini/generate-ai-content` akışı; günlük seviyesi ve `max_tokens` denetimi. | Süre ölçümü raporlanır; Prometheus `flow="EFR"` ölçümü bankada yapılır. | Yerel istem 6.638 karakter (geliştiricinin "önce" ölçümü 61.602, aynı düzen; −%89). AI: açılış logu `maxTokens=sunucu varsayılanı streamUsage=false`. Akış parçaları INFO'da yazılmıyor; akış sonunda tek INFO satırı: "Akış tamamlandı (7 parça, 180 karakter)". LLM'e giden gövdede `max_tokens` yok (varsayılan 0 kararı). Banka süre ölçümü bu ortamda yapılamaz. | geçti (yerel kısım) | `qa-ekran/KK-1-3-5-istem-olcumu.txt`, `qa-ekran/G-4-llm-istek-govdesi-ozet.txt`; sustable-ai `VakifbankLlmConfigTest`, `AiContentServiceMetricsTest` |
| KK-5 | jshell: ortak cümleli iki taslak (33 kelime). `targetMaxWords`/`targetMinWords` ve `EsgEfrConsolidatePromptBuilder.user/tail` çağrıldı. B-1 sınır durumu: UZUN bölüm + 2×600 kelime. | Sonuç ≤ toplam kaynak kelimesinin %80'i; örtüşme < 0,5 (aşılırsa WARN). | İstemde "Hedef uzunluk: 15-26 kelime (birleştirilecek metinlerin toplamı 33 kelime)" (26/33 = %78,8 ≤ %80). UZUN bölümde aralık 576–960; eski "960-960" hatası yok. Kuyrukta tekrar ayıklama ve öncelik sırası var: (1) tekrar → (2) olgu koruma → (3) uzunluk. Kuyrukta "aynı olguyu … tek cümlede birleştirilir" kuralı var. `<referans_icerikler>` istemde var. Modelin hedefe uyması ve örtüşme oranı gerçek LLM ister. | kısmen geçti (istem geçti; çıktı oranı test edilemedi) | `qa-ekran/KK-1-3-5-istem-olcumu.txt`; `EsgEfrConsolidatePromptBuilderTest` (10), `EsgEfrConsolidateServiceTest` (17), `AiTextOverlapTest` (3) |
| KK-9 | Tarayıcı: paydaş portalında zorunlu eksikle "Rapor Gönderin". | Pop-up başlıklarla listeler, Gönder kapalı, `/send` yok. | **Tarayıcıda yapılamadı** (giriş yok, token bulunamadı). Portal rotası worktree'den derlenip açılıyor: geçersiz token ile "Report Not Found" ekranı, `GET …/public/get?token=…` → 400 (beklenen). Birim testleri: `sholder-send-form.spec.tsx` (ESG/TSRS × token/şirket; zorunlu soru listesi, Gönder kapalı, `send` çağrılmıyor) geçti. | test edilemedi (tarayıcı); birim testi geçti | `qa-ekran/ortam-portal-gecersiz-token.png`; `npx jest …` → 5 suite, 334 test geçti |
| KK-10 | Tarayıcı: yalnız opsiyonel eksik + kaydedilmemiş bölüm → "Yine de gönder". F-2: kısmi zorunlu soru uyarı grubunda. | Uyarı listesi, "Yine de gönder" ile gönderim. | **Tarayıcıda yapılamadı.** Birim testleri geçti: opsiyonel/kaydedilmemiş liste; "Yine de gönder" → `send` çağrılır; "Kısmen doldurulmuş zorunlu sorular" engellemez; `hasAnyAnswer` backend kuralı; `sholder-sections`/`sholder-tables` kaydedilmemiş başlık bildirimi. | test edilemedi (tarayıcı); birim testi geçti | aynı jest koşusu |
| F-1 (KK-9) | Veri yüklenirken Gönder kapalı, "denetleniyor". | Gönder kapalı, `/send` yok. | Tarayıcıda yapılamadı. Birim testi geçti (rapor yüklenirken ya da hata verirken Gönder kapalı, `send` çağrılmıyor). | test edilemedi (tarayıcı) | `sholder-send-form.spec.tsx` |
| Madde 1 FE | AI kartında "Sustable AI" → ilk parçaya kadar "Metin hazırlanıyor…"; hata yolunda takılmaz. | Gösterge ilk metinle ya da hatayla kalkar. | Tarayıcıda yapılamadı (şirket girişi gerekli). Ortam bunun için hazırlandı: sahte LLM ilk parçayı 4 sn geciktiriyor; sustable-ai uçtan uca akışı doğrulandı (ilk parça 4,55 sn'de, sonra 0,5 sn arayla; sonda emitter kapanıyor). Birim testi `ai-card-block-preparing.spec.tsx` geçti: gösterge görünür, boş parçada kalır, ilk metinle kalkar, metinsiz biten akışta kalkar, birleştirmede "Taslaklar birleştiriliyor…". | test edilemedi (tarayıcı); birim testi ve AI akışı geçti | jest koşusu; sustable-ai günlüğü "Akış tamamlandı (7 parça, 180 karakter)" |
| KK-11 | jshell'den gerçek `SendEmailService` (e-posta dalı) → yerel SMTP; `.eml` başlıkları Python `email` ile çözüldü. | Birim ve yetkili davet/hatırlatma/tamamlanma `X-Priority: 1`, `Importance: High`; diğerleri değişmez. | Birim daveti, birim hatırlatması, yetkili daveti, yetkili hatırlatması, yetkili tamamlanma (liste dolu ve boş): hepsinde `X-Priority=1`, `Importance=High`, `X-MSMail-Priority=High`. Dış paydaş daveti ve şifre sıfırlamada üç başlık da yok. | geçti | `qa-ekran/eposta/001,003,004,005,006,009,010.eml` (yüksek öncelikli), `007.eml` (dış paydaş), `008.eml` (şifre sıfırlama); `SendEmailService*` + `ShareHolderMailPropertiesTest` + diğer → 56 test, 0 hata |
| KK-12 | Aynı gönderim; `contacts="QA Kisi Bir <qa.bir@ornek.test>; QA Kişi İki <qa.iki@ornek.test>"` (kurgusal test kişileri), sonra boş liste. | Ad ve `mailto` görünür; liste boşsa blok gizli. | Liste doluyken beş türde 2 `href="mailto:"`, "**Ad** – e-posta" satırları; Türkçe karakterler doğru. Tamamlanmada iletişim cümlesi + liste imzadan önce. Liste boşken `mailto` 0, tamamlanmada ek cümle yok. Dış paydaş ve şifre sıfırlamada liste yok. | geçti | `qa-ekran/KK-11-12-13-yetkili-davet-eposta.png`, `KK-12-13-yetkili-tamamlanma-eposta.png`, `KK-12-birim-davet-eposta.png`, `KK-12-birim-davet-liste-bos-eposta.png` |
| KK-13 | Aynı gönderim; gövdede hitap araması. | Üç yetkili şablonunda "Değerli Yöneticimiz,"; "Müdürümüz" yok. | Yetkili daveti, yetkili hatırlatması ve yetkili tamamlanmada "Değerli Yöneticimiz," var. "Müdürümüz" ne görünür metinde ne de HTML yorumlarında geçiyor. "Müdürlüğümüz" ve "Sürdürülebilir Bankacılık Müdürlüğü" (kurum adı) duruyor. | geçti | `qa-ekran/KK-11-12-13-yetkili-davet-eposta.png`, `004/005/006.eml` |

### Çalıştırılan testler
- BE genel (`tech-513`), 135 test, 0 hata, BUILD SUCCESS:
  ```
  mvn -o test -Dtest='EsgEfrReferencesTest,EsgEfrPromptBuilderTest,AiPromptTermsTest,AiOutputValidatorTest,AiContentStreamClientTest,EsgEfrConsolidatePromptBuilderTest,EsgEfrConsolidateServiceTest,EsgEfrIstemTest,EsgRaporYerlesikOzelSatirTest*,TsrsAiIstemYerlesikOzelSatirTest,TsrsRaporYerlesikOzelSatirTest,AiPromptHtmlTextTest,AiTextOverlapTest,TsrsRaporIstemTest,AiClientMetricsTest,V54_1EsgEfrPromptMigrationTest'
  ```
  Migration testi Testcontainers PostgreSQL üzerinde koştu.
- BE e-posta (`tech-513-mail`), 56 test, 0 hata, BUILD SUCCESS:
  ```
  mvn -o test -Dtest='SendEmailService*,ShareHolderMailPropertiesTest,ShareHolderAuthorisedPersonMailServiceTest,GhgSourceNotificationOrchestratorTest'
  ```
- FE (`tech-513`), 5 suite, 334 test geçti:
  ```
  npx jest -c platform/esg/jest.config.ts specs/{sholder-send-form,ai-card-block-preparing,sholder-sections,sholder-tables,sholder-portal-header}.spec.tsx
  ```
- Tam tur koşulmadı (BE ilk turda 2.677/0, FE 1.614/1.614; geliştirici raporları).

## Hatalar
Faz 1 KK'lerinde ürün hatası bulunmadı.

**Gözlem G-1 (bu işten önce de vardı; ilgili ajan: ai-developer; Direktör kararı gerekir).**
- Ne görüldü: `VAKIFBANK_LLM_STREAM_USAGE=false` iken (açılış logu `streamUsage=false`) sustable-ai'nin LLM'e gönderdiği akış isteğinde yine de `"stream_options": {"include_usage": true}` var.
- Kanıt: sahte LLM'in yakaladığı gövde, `qa-ekran/G-4-llm-istek-govdesi-ozet.txt`. Gövdenin geri kalanı `model`, `messages`, `temperature`, `top_p`, `stream`; `max_tokens` yok.
- Neden yeni değil: `VakifbankLlmConfig`'teki `if (props.isStreamUsage()) options.streamUsage(true)` koşulu bu işte değişmedi. Alan muhtemelen Spring AI'ın akış varsayılanından ya da başka bir seçenek birleşiminden geliyor.
- Etkisi:
  - README ve helm README'de "uç `stream_options`'ı tanımıyorsa 400 → `false`" deniyor; `false` bu alanı kapatmıyor.
  - Bankada akış bugün çalıştığına göre banka ucu alanı kabul ediyor olmalı.
  - Bu durumda token metrikleri (`_tokens{type=…}`) bankada zaten dolu olabilir; KK-4 ölçümü için önce Prometheus'ta kontrol edilmeli.
  - Belge ya da kod düzeltmesi ai-developer'a.
- Yeniden üretme: `AI_PROVIDER=vakifbank VAKIFBANK_LLM_BASE_URL=<istek kaydeden uç> VAKIFBANK_LLM_API_KEY=x ./mvnw spring-boot:run -Dspring-boot.run.profiles=vakifbank`, sonra `POST /api/google-gemini/generate-ai-content`; giden gövdeye bakılır.

## Kapsam dışı kalanlar
- **Ortam engeli: KK-9, KK-10, F-1 ve AI kartı göstergesi tarayıcıda test edilemedi.** Bunlar için gerekenler:
  1. Yerel ROLE_ADMIN (şirket) test kimliği. Kullanıcı `http://localhost:4204/auth/login` formunu kendisi doldurabilir ya da sohbette bu yerel uygulama için test kimliği verebilir. QA parola yazmaz.
  2. Bir ESG paydaş raporunun token linki (dış ve iç paydaş). Şirket girişiyle Paydaşlar ekranından bulunur ya da oluşturulur. Yerel `sustable_prod` üretim kopyası olduğu için QA doğrudan sorgulamadı.

  Ortam tekrar kurulabilir durumda; yöntem bu raporun "Ortam" bölümünde. Tur 2'de aynı sahte LLM ile:
  - "Sustable AI" ve "Taslakları birleştir" göstergesi
  - hata yolu: sahte uçta `FAIL` dosyası → 500
  - BE→AI istem kaydı: istemde ERTA ve düz metin referans, gerçek veriyle
- **KK-1 ve KK-5'in model çıktısı kısmı** gerçek LLM ister. Metinde ERTA'nın geçmesi, birleştirmenin kaynak kelimesinin %80'inin altında kalması ve örtüşmenin 0,5'in altında olması yerel sahte LLM ile ölçülemez. Yerel Gemini (`gcp-credentials.json`) bilinçli olarak kullanılmadı: üretim kopyası veri dışarı gönderilirdi. Banka ortamında ya da kullanıcı onayıyla bir ölçüm turu önerilir.
- **KK-4'ün banka ölçümü** (Prometheus `sustable_ai_client_requests_seconds{flow="EFR"}`) yerelde yapılamaz.
- **Outlook'ta görünüm** (önem işareti, liste düzeni) denenmedi; yalnız ham MIME başlıkları ve tarayıcıda HTML görünümü kontrol edildi.
- **EN dil kontrolü:** yalnız portalın "Report Not Found" ekranı EN göründü. Gönder diyaloğunun EN metinleri tarayıcıda görülmedi; i18n anahtar eşitliğini kod inceleyici doğrulamıştı.
- **IDOR / yetki:** Faz 1'de yeni ya da değişen uç yok; yetki testi yapılmadı.

---

# Tur 2 — Tarayıcıda uçtan uca (2026-11-26)

## Özet (Tur 2)
- **Tarayıcıda geçti:** KK-9, KK-10, F-1 (yüklenirken kilit), F-2 (kısmen doldurulmuş zorunlu soru uyarı grubunda), AI kartında "Metin hazırlanıyor…" göstergesi ve hata yolu. TR ve EN metinler doğru.
- **Uçtan uca istemle desteklendi:** KK-1 ve KK-3. Gerçek akışta (FE → BE → sustable-ai → sahte LLM) giden istemde ad koruma kuralı var; referans bloğunda HTML yok.
- **Test edilmedi:** "Taslakları birleştir" uçtan uca. Kullanıcının şirket raporunda iki taslak alt başlık oluşturup kaydetmeyi gerektiriyordu; kullanıcı verisini değiştirmemek için yapılmadı (bkz. Kapsam dışı).
- **Hatalar:** yalnız küçük bir FE metin tutarsızlığı (H-1). Ayrıca iki gözlem var (G-2, G-3).

## Ortam (Tur 2)
- Servisler Tur 1'deki gibi kuruldu, işin worktree'lerinden çalıştırıldı:
  - BE: dev profili; posta yerel SMTP yakalayıcıya, AI yerel sustable-ai'ye yönlendirildi.
  - sustable-ai: `vakifbank` profili, sahte LLM ile (ilk parçadan önce 4 sn bekler).
  - FE: foundation 4204 ve esg 4202.
  - Dışarı istek ya da e-posta gitmedi.
- **Kullanıcı ve rol:** Kullanıcı yerel hesabıyla built-in browser'da giriş yaptı. QA parola görmedi ve yazmadı.
  - Şirket: "Sustable Şirketi" (id 138), ESG dönemi 2027 (raporun en son dönemi).
- **Tarayıcılar:**
  - Şirket tarafı ve ilk portal turu: built-in browser (kullanıcının oturumu).
  - Yükleme gecikmesi, TR ekran ve F-2 adımları: Playwright, yalnız token'lı public portal.
  - F-1 için istekleri geciktirmek gerekiyordu; bunu yalnız Playwright'ın ağ yönlendirmesi yapabiliyor.
- Test sonunda bütün süreçler durduruldu. Worktree'lerin `git status` sayıları değişmedi (33 / 14 / 8 / 26).

### Test için oluşturulan kayıtlar (yerel `sustable_prod`, şirket 138)
| Kayıt | Değer | Son durum |
|---|---|---|
| Paydaş şablonu | "QA TECH-513 Sablon" (id 80). Sorular: GRI 301'in 5 sorusu; 1.1 ve 301-1 zorunlu (301-1 ikinci raporda zorunlu yapıldı). Bölüm: "Giriş > Deneme" zorunlu. Tablolar: "Malzemeler" opsiyonel, "Deneme 1" zorunlu | duruyor |
| Dış paydaş 1 | "QA Dis Paydas TECH-513" (shareHolderCompanyId 44). Yetkili `qa-dis-paydas@ornek.test`, token kullanıcısı `qa-token@ornek.test` | 2027 raporu "QA TECH-513 Dis Rapor" (periodId 71): gönderildi, sonra geri çekildi → "Devam ediyor / Geri çekildi (1)" |
| Dış paydaş 2 | "QA Dis Paydas 2 TECH-513" (shareHolderCompanyId 45). Yetkili `qa-dis-paydas2@ornek.test`, token kullanıcısı `qa-token2@ornek.test` | 2027 raporu "QA TECH-513 Dis Rapor 2" (periodId 72): gönderildi |
| Paydaş cevapları | Rapor 1: 1.1 metin cevabı; "Deneme" bölüm metni; "Deneme 1" tamamlandı işareti. Rapor 2: 1.1 metin cevabı; 301-1'in yalnız "kapsam 1" satırı (150 ton, tablodan); bölüm metni; "Deneme 1" tamamlandı işareti | paydaş tablolarında; şirkete aktarılmadı |

- Şirketin EFR içeriği değişmedi. "Deneme" bölümünde AI'ın ürettiği sahte metin kaydedilmedi; ağda EFR kaydetme isteği yok, bölüm "Not Started" kaldı.
- Rapor yapısı da değişmedi: içindekiler düzenleme modu açılıp kapatıldı, yeni bölüm girdisi iptal edildi.
- E-postaların hepsi yerel yakalayıcıya düştü, alıcılar `*@ornek.test`:
  - iki davet
  - gönderildi ve geri çekildi bildirimleri (yetkili adresine)
- Temizlik önerisi: test paydaşları ve şablon şirket ekranından silinebilir (Paydaş Yönetimi ve Şablonlar). QA silmedi.

## Sonuçlar (Tur 2)
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-9 | Dış paydaş 1 portalı (EN), hiçbir şey doldurulmadan "Submit Report". Diyalogda "1.1 Deneme"ye tıklandı. Ayrıca rapor geri çekildikten sonra TR dilinde aynı diyalog açıldı. | Zorunlu eksikler başlıklarıyla listelenir, Gönder kapalı, `/send` yok. | EN: "Incomplete mandatory questions (1)" ("1. Topic management disclosures — 1.1 …"), "…report sections (1)" ("1.1 Deneme"), "…tables (1)" ("Deneme 1"). Opsiyoneller ayrı bilgi kutusunda. `Send` için `disabled=true`; tıklama denemesinden sonra ağda `/send` isteği yok. Başlığa tıklayınca diyalog kapandı ve Rapor Bölümleri sekmesi açıldı (`&tab=sections`). TR: "Zorunlu öğeler tamamlanmadan rapor gönderilemez.", "Tamamlanmamış zorunlu rapor bölümleri (1)", düğmeler "Vazgeç" / "Gönder" (kapalı). | geçti | `qa-ekran/KK-9-zorunlu-eksik-gonder-kapali-en.jpg`, `qa-ekran/KK-9-zorunlu-eksik-tr.png` |
| KK-10 | Rapor 1'de zorunlular tamamlandı (1.1 cevabı, bölüm metni + tamamlandı, "Deneme 1" tamamlandı). Önce "Malzemeler" tablosunda bir hücre kaydedilmeden değiştirildi ve diyalog açıldı. Sonra sekme değiştirilmek istendi ve "Leave without saving" seçildi. Ardından bölüme kaydedilmemiş ek yazıldı, diyalog açıldı ve "Send anyway" basıldı. | Opsiyonel eksikler ve kaydedilmemiş bölüm/tablolar başlıklarıyla listelenir; "Yine de gönder" ile gönderim yapılır. | Tablo adımında: "Incomplete optional questions (4)", "Incomplete optional tables (1) Malzemeler", "Unsaved tables (1) Malzemeler"; düğme "Send anyway" açık. Sekme koruması "Unsaved changes" penceresini gösterdi. Bölüm adımında: "Unsaved report sections (1) 1.1 Deneme". "Send anyway" → `GET /api/v1/esg/share-holder/public/send` **200**, "Your report has been submitted" ekranı geldi. | geçti | `qa-ekran/KK-10-opsiyonel-ve-kaydedilmemis-tablo-en.jpg`, `KK-10-sekme-korumasi-kaydedilmemis.jpg`, `KK-10-kaydedilmemis-bolum-yine-de-gonder-en.jpg`, `KK-10-gonderim-basarili.jpg` |
| F-2 (KK-10) | Dış paydaş 2 (301-1 zorunlu, iki satırlı). Soru formunda yalnız bir satır doldurulup kaydedilmek istendi. Ardından "Malzemeler" tablosunda yalnız 301-1'in "kapsam 1" satırı (150 ton) kaydedildi. Diğer zorunlular tamamlandı, sonra "Rapor Gönderin" → "Yine de gönder". | Kısmen doldurulmuş zorunlu soru engellemez; ayrı uyarı grubunda listelenir; backend kabul eder. | Soru formu zorunlu satırı kendisi zorluyor: "Zorunlu soruda bu satır doldurulmalıdır.", kayıt isteği yok. Kısmi giriş yalnız tablodan mümkün: `PUT …/public/table/15/answers` 200. Diyalogda engelleyen kutu yok; bilgi kutusunda "Kısmen doldurulmuş zorunlu sorular (1)" (301-1), opsiyonel sorular (3) ve tablo (1) var. "Yine de gönder" açık. Gönderim → `/public/send` **200** `{"success":true}`; ERR096 yok. | geçti | `qa-ekran/F-2-soru-formu-zorunlu-satir-dogrulamasi.png`, `F-2-tablodan-kismi-giris.png`, `F-2-kismi-zorunlu-uyari-grubu-tr.png`, `F-2-yine-de-gonder-kabul.png` |
| F-1 (KK-9) | Playwright ile `public/sections` ve `public/tables` istekleri 15 sn geciktirildi, sayfa açılıp "Submit Report" basıldı. Rapor sorgusu (`public/get`) da 20 sn geciktirilerek denendi. | Veri yüklenirken "denetleniyor" görünür, Gönder kapalı, `/send` yok. | "Checking questions, sections and tables…" satırı göründü. Düğme kapalı (`disabled=true`); zorla tıklamadan sonra `/send` sayısı 0. `public/get` gecikirken sayfanın üst kısmı ve "Submit Report" hiç çizilmiyor, yani rapor verisi yokken diyalog açılamıyor. Bu yüzden F-1'in "rapor sorgusu hatası" kolu arayüzden ulaşılamıyor; birim testiyle kanıtlı. | geçti (bkz. H-1) | `qa-ekran/F-1-yuklenirken-denetleniyor.png` |
| Madde 1 FE (AI kartı) | Şirket tarafı `/esg/com/138/ai/efr`, "Giriş > Deneme" kartında "Sustable AI" (sahte LLM ilk parçayı 4 sn geciktiriyor). Ardından sahte LLM hata moduna (500) alınıp tekrar basıldı. | İlk parçaya kadar "Metin hazırlanıyor…"; ilk metinle kalkar; hata yolunda takılmaz. | 1. sn'de `[data-testid=ai-preparing]` var: "Preparing the text… This may take a few minutes." (EN arayüz). 6. sn'de gösterge yok, metin akmış. Hata yolu: sustable-ai 4 kez denedi (Spring AI retry), BE `/esg/efr/generate` 400 döndü; gösterge kalktı ve önceki metin geri geldi. Metin kaydedilmedi. | geçti | `qa-ekran/AI-1-metin-hazirlaniyor-gostergesi.jpg`, `AI-2-ilk-parca-sonrasi-gosterge-kalkti.jpg`, `AI-3-hata-yolunda-gosterge-kalkti-eski-metin.jpg` |
| KK-1 / KK-3 (uçtan uca istem) | Yukarıdaki üretimde sahte LLM'e giden gövde incelendi. | Ad koruma kuralı istemde; referans kısmı düz metin. | `promptVersion=efr-2026-11-26`. Sistem kuyruğunda (EN) "Names of organisations, … acronyms … (including those written entirely in capitals) are kept exactly as written, letter for letter" ve "<referans_icerikler> only serves to avoid contradiction…" var. DB isteminde V54_1 maddeleri var: kapanış paragrafı zorunlu değil, "information-dense… instead of filler". Referans bloğu `(none)`, çünkü dönemde başka bölüm yok; HTML yok. Gövdede `max_tokens` yok. ERTA'lı bir cevap bu yolda denenmedi: şirket verisini değiştirmek gerekirdi. ERTA kanıtı Tur 1'deki jshell ölçümü. | geçti (istem düzeyi) | `qa-ekran/AI-4-uctan-uca-istem-ozeti.txt` |

## Hatalar (Tur 2)
**H-1 · küçük · KK-9 / F-1 · frontend-developer**
- Ne oluyor: bölüm ve tablo listeleri yüklenirken diyalog yalnız zorunlu soruları biliyor. Zorunlu soru eksik değilse:
  - düğme etiketi "Send anyway" / "Yine de gönder" oluyor (kapalı);
  - bilgi kutusu "These items do not block sending… or send the report anyway" diyor.
- Oysa yüklenecek zorunlu bölüm/tablo listesi gönderimi engelleyecek. Örnekte rapor geri çekildiği için zorunlu bölüm ve tablo yeniden "eksik" olmuştu.
- Düğme kapalı olduğu için işlev güvenli; yalnız metin yanıltıcı.
- Öneri: `rule.isLoading` ya da soru verisi yokken düğme etiketi "Gönder" kalsın, bilgi kutusunun "yine de gönderebilirsiniz" cümlesi gizlensin.
- Yeniden üretme: zorunlu sorusu tamamlanmış, zorunlu bölümü eksik bir raporda `public/sections` isteğini geciktirip "Rapor Gönderin"e basın.
- Kanıt: `qa-ekran/F-1-yuklenirken-denetleniyor.png`

## Gözlemler (Tur 2; KK dışı, Direktör kararı)
**G-2 · backend-developer: Akademik üslup talimatı uzun çıktı istiyor (madde 1).**
- Şirket 138'in raporunda "Academic Language" üslubu seçili. Sistem istemine giden üslup talimatında hâlâ "feature detailed and comprehensive explanations rather than short and direct expressions" var.
- Bu metin V2 referans verisindeki üslup kaydından geliyor (`V2__reference_data.sql`; TR akademik kaydında da muhtemelen karşılığı var).
- V54_1 yalnız `ESG_EFR_PROMPT` metnini sadeleştirdi. Banka Akademik üslubu kullanıyorsa model yine uzun çıktıya itiliyor ve madde 1'in hız kazancı sınırlı kalabilir.
- Bankanın seçtiği üslup kontrol edilmeli; gerekiyorsa bu satır da sadeleştirilmeli.

**G-3 · sustable-ai (Tur 1 G-1'in teyidi):**
- Uçtan uca akışta da `streamUsage=false` iken `stream_options.include_usage=true` gönderiliyor.
- LLM hata (500) verdiğinde sustable-ai isteği 4 kez deniyor (Spring AI retry). On-prem modelde uzun istemlerle bu, hata durumunda toplam süreyi katlayabilir. Bilgi amaçlı.

**Bilgi:** Gönderim ya da geri çekme sonrası portal sorguları (`public/get`, `sections`, `tables`) konsolda 400 ile düşüyor. Ekran doğru ("Raporunuz gönderildi"); bu işten önce de vardı, KK etkisi yok.

## Kapsam dışı (Tur 2)
- **"Taslakları birleştir" uçtan uca test edilmedi.**
  - Gerekenler: şirket 138'in EFR yapısında iki taslak alt başlık oluşturmak, metinlerini kaydetmek, sonra silmek. Bu, kullanıcının rapor yapısını değiştirirdi.
  - Elimizdeki kanıt:
    - BE istem hedefi ve kuralları (Tur 1 jshell: "Hedef uzunluk: 15-26 kelime (… 33 kelime)")
    - aynı `useAiContentStream` hook'unu kullanan "Taslaklar birleştiriliyor…" birim testi (`ai-card-block-preparing.spec.tsx`)
  - İstenirse test için ayrı bir dönem ya da şirket üzerinde yapılabilir.
- **KK-1 / KK-5 model çıktısı:** sahte LLM ile ölçülemez (Tur 1'deki gibi).
- **İç paydaş (INTERNAL) portalı test edilmedi.** Bu şirkette iç paydaş raporları tamamlanmış ya da süresi geçmiş durumda; yenisi kullanıcı verisini değiştirirdi. Diyalog ESG/TSRS ve token/şirket için ortak bileşen; iç paydaş yolu birim testlerinde kapsanıyor.

---

# Faz 2 — Tarayıcıda uçtan uca (2026-11-26)

Kapsam: KK-6, KK-7, KK-8 (G-7, G-8), G-13 (şirket EFR kartı), KK-15, KK-16 (G-9, G-11), KK-14 (G-12), yan etki kontrolü.
Kanıtlar: `qa-ekran/faz2/`.

## Özet (Faz 2)
- **Geçti:** KK-6, KK-7, KK-8, KK-15, KK-16, G-13 (ESG), yan etki kontrolü.
- **Test kanıtıyla geçti:** KK-14 (e-posta dalı entegrasyon testleri 71/0). Tarayıcıda denenmedi; gerekçe aşağıda.
- **Test edilmedi:** G-13'ün TSRS kartı. Şirket 138'in TSRS raporunda (2024) bölüm yok; içerik oluşturmak kullanıcı verisini değiştirirdi. Kart bileşeni ESG ile ortak (`ai-card-block.tsx`).
- **Hata:** 1 küçük FE görsel hatası (H-2). Ayrıca 3 gözlem var (G-4, G-5, G-6).
- **Backend testleri:** genel dal hedefli 259/0, e-posta dalı hedefli 71/0.

## Ortam (Faz 2)
- Servisler işin worktree'lerinden, Faz 1 Tur 2'deki gibi çalıştırıldı. Dışarı istek ya da e-posta gitmedi.
  - **BE:** `sustable-backend/.claude/worktrees/tech-513`, dev profili.
    - Posta: yerel SMTP yakalayıcı `127.0.0.1:1025`.
    - AI: yerel sustable-ai (`localhost:8282`).
    - CORS: 4202, 4204 ve yan etki testi için 4201 eklendi.
    - Bayrak: `sustable.features.answer-table=true`.
    - **Migration:** açılışta **V54_2 yerel `sustable_prod`'a uygulandı** ("Migrating schema … to version 54.2 - paydas gonderim kopyasi").
  - **sustable-ai:** `vakifbank` profili ve sahte LLM (`127.0.0.1:18999`).
    - Sahte LLM ilk parçadan önce 3 sn bekler, sonra boş satırla ayrılmış üç paragraflık düz metni akıtır (P-1 denemesi için).
    - API anahtarı alanına sahte değer verildi; profil boş anahtarı kabul etmiyor.
  - **FE:** esg 4202 + foundation 4204. Yan etki testi için carbon 4201 de kısa süre açıldı. Ana kopyanın `.env` değerleri ortam değişkeni olarak verildi.
- **Kullanıcı ve şirket:** Kullanıcının built-in browser'daki mevcut oturumu kullanıldı. QA parola görmedi ve yazmadı.
  - Şirket: "Sustable Şirketi" (138), ESG dönemi 2027.
  - Paydaş portalı, davet maillerindeki token linkiyle açıldı.
- **Test verisi:** Şirket tarafı test kayıtları uygulamanın kendi uçlarıyla oluşturuldu. Bunun için kullanıcı oturumunun yetki başlığı sayfa içinde kullanıldı; başlık okunmadı ve yazılmadı.
  - Paydaş içerikleri token'lı public uçlarla yazıldı.
  - DB'ye doğrudan yazılmadı.
- **Kapanış:** Bütün süreçler durduruldu, 8080/8282/4201/4202/4204/3000/1025/18999 boş.
  - Worktree `git status` sayıları testten önce ve sonra aynı: BE 46, BE-mail 30.
  - FE'de yalnız git'in yok saydığı `platform/carbon/next-env.d.ts` yeniden üretildi.

## Sonuçlar (Faz 2)
| KK | Adımlar | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-8 | Rapor 71'in "Deneme" bölümüne Quill biçimli eski içerik kaydedildi: kalın, italik, altı çizili, üstü çizili, `<p><br></p>`, ortalı paragraf, `ol` ve `ul`. Ardından portal yenilendi. | Eski içerik yeni editörde kayıpsız açılır; Kaydet pasif kalır; kaydedilmemiş sayılmaz. | Bütün biçimler göründü, Kaydet pasif kaldı, sekme değiştirince onay çıkmadı. Tablo eklenip kaydedilince eski biçimler HTML'de korundu (`style="text-align: center"`, `<ol><li><p>`, `<strong>`, `<s>`). | geçti | `KK-8-eski-icerik-kayipsiz-kaydet-pasif.jpg` |
| KK-6 (portal) | Araç çubuğunda "Tablo ekle" ile 3×3 tablo eklendi, hücreler dolduruldu, Kaydet'e basıldı, sayfa yenilendi. | Tablo düğmesi var; tablo kaydedilir ve yenilemede durur. | Araç çubuğu: B/I/U/S, iki liste, Tablo. `PUT …/public/section/5` 200 döndü; yenilemede tablo duruyor ve Kaydet pasif. | geçti | `KK-6-tablo-kaydedildi-yenilemede-duruyor.jpg` |
| KK-7 | (a) UI: tablo diyaloğunda sütun 11 girildi; 10 sütunlu tabloda "sütun ekle" denendi; 50 satırlı tabloda "satır ekle" denendi. (b) API ile 2×11, 51×2, 50×10 tablo gönderildi. (c) Yalnız boş tablo içeren bölüm kaydedildi. (d) Gönder pop-up'ı açıldı. | 11 sütun ya da 51 satır BE'de reddedilir (ERR570). Yalnız tablolu bölüm boş sayılmaz. Boş tablo taslaktır. | (a) 11 yazılınca 10 sütun eklendi. 10 sütunda "Insert column left/right", 50 satırda "Insert row above/below" pasif. (b) 2×11 ve 51×2 → `400 ERR570` "Rapor bölümündeki bir tablo en fazla 50 satır ve 10 sütun olabilir."; 50×10 → 200; reddedilen kayıtta önceki içerik korundu. (c) Boş tablo saklandı: `IN_PROGRESS`, `inputAt=null`, `NO_INPUT`. `complete` → `ERR420`. Editörde "The table cells are empty…" ipucu çıktı, "Mark as completed" pasif. (d) Bu bölüm pop-up'ta "Eksik zorunlu rapor bölümleri" altında listelendi ve Gönder kapalıydı. Dolu tablolu bölüm tamamlanıp yalnız opsiyonel eksik kalınca "Send anyway" ile gönderildi. | geçti | `KK-7-10-sutunda-sutun-ekleme-kapali.jpg`, `KK-7-50-satirda-satir-ekleme-kapali.jpg`, `KK-7-yalniz-bos-tablo-taslak-tamamlandi-kapali.jpg`, `KK-7-F1-popup-bos-tablolu-zorunlu-bolum-eksik.jpg` |
| KK-6 (şirket + Word) | Rapor 71 gönderildi (kopya sürüm 1). Şirket tarafında Rapor Bölümleri'nde "Transfer to report" ile aktarıldı. AI ESG → Giriş → Deneme kartı açıldı, bir kelime eklenip kaydedildi, sayfa yenilendi. Word indirildi. | Aktarılan tablo EFR bölümünde ve Word'de tablo olarak görünür. | `POST …/71/section/5/transfer` 200 döndü. Kart tabloyu tablo olarak açtı; kırmızı çerçeve yoktu ve kaydet simgesi siyahtı. Düzenleme sonrası kayıtta `<table>…` tam duruyor, yenilemede de duruyor. Word'de 3×3 `<w:tbl>` var (Kapsam/Değer/Birim); ortalama `<w:jc center>`, numaralı liste `<w:numPr>`, kalın `<w:b>` korunmuş. | geçti | `KK-6-G-13-efr-kartinda-aktarilan-tablo-kirli-degil.jpg`, `KK-6-word-ciktisi-ozet.txt` |
| G-13 (ESG) | Aynı kartta dört deneme yapıldı: (1) Sustable AI (sahte LLM, 3 paragraf) → Kaydet → Word. (2) Metni tamamen silip kaydetme. (3) QA'nın kaydettiği görselli, renkli, başlıklı, girintili Quill biçimli içerik açılıp bir kelime eklenerek kaydedildi → Word. (4) Test bölümünde iki taslak alt başlıkla "Consolidate drafts" → Kaydet → Word. | Tablo korunur ve kart dokunmadan kirlenmez. AI metni `<p>` paragraflarıyla yazılır, "Metin hazırlanıyor…" görünür. Boş kayıt hata vermez. Görsel ve renk kaybolmaz. | (1) Akışta "Preparing the text…" göründü ve editör kilitliydi (P-7). Sonuç üç ayrı `<p>`, kart kirli. Kayıt aynı üç `<p>`; Word'de üç ayrı paragraf, `<w:br/>` yok (P-1 giderildi). (2) Kayıt 200 döndü, `ERR106` yok; saklanan değer `<p></p>` (P-2 giderildi). (3) Açılışta başlık, ortalama, kırmızı yazı, sarı arka plan, girinti ve görsel göründü; kart kirli değildi. Kayıtta `<h2>`, `color`, `background-color`, `ql-indent-1` ve `<img src="data:…">` korundu. Word'de büyük punto başlık, `w:color E60000`, `w:shd FFFF00`, `w:ind 720` ve `w:drawing` var (P-3). (4) "Consolidating the drafts…" göründü; sonuç paragraflı yazıldı, kaydedildi; Word'de üç paragraf, taslaklar Word'e girmedi. BE logunda `AI birleştirme kaynak örtüşmesi oran=0.00`. | geçti | `G-13-AI-metin-hazirlaniyor-editor-kilitli.jpg`, `G-13-AI-metni-paragrafli-kart-kirli.jpg`, `G-13-gorselli-renkli-baslikli-eski-icerik-kirli-degil.jpg`, `G-13-taslaklar-birlestiriliyor-gostergesi.jpg`, `G-13-efr-karti-kanit.txt` |
| G-13 (TSRS) | — | — | Şirket 138'in TSRS AI raporunda bölüm yok (2024); içerik oluşturmak kullanıcı verisini değiştirirdi. | test edilmedi | — |
| KK-15 | Yeni iç paydaş "QA Ic Paydas TECH-513" (token kullanıcısı) oluşturuldu, şablon 80 ile 2027 raporu (73) paylaşıldı. Birim davet mailindeki linkle formu açtı, 1.1'e "…v1…" yazdı, 301-1'i (150/40 ton) ve tablolu bölümü (Enerji 100) doldurup gönderdi. Ardından birim geri çekti, 1.1'i "…v2…" ve bölümü (Enerji 200) değiştirip yeniden gönderdi. Şirket tarafında rapor detayı açıldı. | Gönderilen orijinal değer görünür. Geri çekip yeniden gönderince iki sürüm listelenir; "İlk gönderim" ve "Geri çekildi" çipleri görünür. | Menüde "Submitted versions (2)" var: "Submission 2 · Current" ve "Submission 1 · First submission · Withdrawn · 26 Nov 2026 19:53". Gönderim 1 seçilince adres `?version=2` (kopya id'si) oldu; 1.1'de "…v1…" göründü. Bilgi kutusunda geri çekme satırı, iç paydaş notu ve P-4'ün "birimin hiç kaydetmediği sorular kopyada yok" notu var. "Güncel içerik" v2'yi ve iç paydaş metnini ("…the answers the unit last saved are shown here…") gösteriyor. Yenilemede seçim kalıyor. `?version=abc` ve başka raporun sürümü (`?version=1`) sessizce Güncel içeriğe düşüyor, parametre siliniyor. Karışık durum (rapor 71: eski kopyasız gönderim + yeni kopya): "İlk gönderim" çipi yok, "Submissions made before this feature have no saved copy." satırı var. Eski rapor 72 (kopyasız): seçici kapalı, "This report was submitted before submission copies were introduced…" kutusu var. | geçti (not: aşağıda) | `KK-15-iki-surum-ilk-gonderim-geri-cekildi-gecerli.jpg`, `KK-15-16-surum1-kopya-salt-okunur-v1-degeri.jpg`, `KK-15-surum-menusu-karisik-eski-gonderim.jpg`, `KK-15-eski-rapor-kopyasiz-secici-kapali.jpg` |
| KK-16 | Gönderim 1'de Sorular, Bölümler ve Tablolar sekmeleri açıldı; tablo kartı açıldı. Uçlar doğrudan çağrıldı. | Bölüm, tablo ve soru cevapları kopyada yer alır. Kopya değiştirilemez ve yalnız o şirketin yetkili kullanıcıları erişir. | Sekmelerde aktarma düğmesi, seçim paneli ve rozet yok (DOM'da "Transfer" içeren düğme 0). Bölüm kopyası v1 metni ve tablosu (Enerji 100). Tablo kartı `GET …/73/versions/2/table/18/render` 200 ile kopyadan çizildi. Negatif denemeler: başka raporun sürümü `…/73/versions/1` → `400 ERR571`; aynısı render için → `ERR571`; sürümde olmayan tablo → `ERR571`; başka `companyId` → `400 ERR088`; `PUT`/`POST`/`DELETE …/versions/2` → 400 (yazma ucu yok). Sürüm listesi: rapor 73 `untrackedSubmission=false`, rapor 71 `true` (V54_2 işaretlemesi doğru). | geçti | `KK-16-surum1-bolum-tablolu-v1.jpg`, `KK-16-surum1-tablo-karti-kopya-render.jpg` |
| KK-14 | E-posta dalında entegrasyon/birim testleri koşuldu: `EsgShareHolderAuthorisedPersonTokenTest`, `TsrsShareHolderAuthorisedPersonTokenTest` (8+8: `uc_mailde_ayni_link`, `kaydet_gonder_geri_cek`, `baska_birim_acilamaz`, `yetkili_degisince_link_gecersiz`, `personel_olarak_eklenince`, `tek_canli_bayrakli_kayit` …), `EsgAuthorisedPersonAccessTest` (8), `SendEmailServiceShareHolderTest`, `ShareHolderAuthorisedPersonMailServiceTest`, `EsgInternalShareHolderUserServiceTest` (13). | Hesapsız yetkiliye üç mailde kişisel token linki gider; yetkili formu açıp kaydeder, gönderir, geri çeker; başka birimin formu açılmaz. | `mvn -o test -Dtest=…` → **71 test, 0 hata, BUILD SUCCESS**. Tarayıcıda denenmedi: e-posta dalı `vakifbank` tabanlı ve bu dalın migration'ları (`V54_0_2` dahil) yerel `sustable_prod`'a girerdi (dev profili `db/migration/vakifbank` klasörünü yüklüyor). Faz 1'deki gerekçeyle aynı. | geçti (test kanıtıyla) | `qa-ekran/faz2/BE-testleri-ozet.txt` |
| Yan etki (renk özelliği açık editör) | `color` özelliği açık tek TipTap editör carbon'daki Su Ayak İzi ISO 14046 rapor içeriği kartı (`JoditEditableEditorCard`, varsayılan özellikler). GRI cevap editörü (`ANSWER_SCHEMA`) `color: false`. Kart 503'e ("Raporlama Periyodu", 2025) sarı arka planlı ve kırmızı yazılı içerik kaydedildi, kart açıldı, bir kelime eklenip UI'dan kaydedildi. | Arka plan renkli içerik yüklenip kaydedilince sorun olmaz. | Editörde sarı arka plan ve kırmızı yazı göründü. Kayıt 200 döndü; saklanan HTML'de `background-color: rgb(255, 255, 0)` ve `color` korunmuş; hata yok. **Kartın orijinal metni testten sonra geri yazıldı ve birebir eşleştiği doğrulandı.** | geçti | `yan-etki-carbon-su-iso-editor-arka-plan-rengi.jpg` |

**KK-15 notu (iç paydaş, şirket cevabı değişikliği):** "Şirket cevabını değiştir" adımı tarayıcıda yapılmadı.
- Neden: şirketin Veri Yönetimi cevabını değiştirmek GRI ayarlar ekranından yıl/standart seçmeyi gerektiriyordu (kullanıcı ayarı).
- Yerine kullanılan kanıt:
  - Tarayıcıda birimin değerini geri çekme + yeniden gönderme ile değiştirdik; kopyanın orijinal değeri (v1) koruduğu gösterildi.
  - Şirket değişikliğinin kopyayı etkilemediği BE testinde var (`ic_paydas_birimin_degeri`, 99 → kopya 12; aşağıdaki 259/0 turunda).
- Direktör kararıyla (P-4) "Güncel içerik" de birimin satırlarını gösteriyor. Bu yüzden şirketin değişikliği iki görünümde de görünmez; ekran metinleri bunu doğru anlatıyor.

## Backend testleri (Faz 2)
- **Genel dal** (`tech-513`, uygulama durdurulduktan sonra):
  - Sınıflar: `ShareHolderSectionHtmlTest`, `HtmlToWordConverterTest`, `{Esg,Tsrs}ShareHolderSectionControllerTest`, `{Esg,Tsrs}ShareHolderCompanyContentControllerTest`, `{Esg,Tsrs}ShareHolderSubmissionIntegrationTest`, `{Esg,Tsrs}ShareHolderSendRuleControllerTest`.
  - Sonuç: **259 test, 0 hata, BUILD SUCCESS**.
- **E-posta dalı** (`tech-513-mail`): **71 test, 0 hata** (KK-14 satırı).

## Hatalar (Faz 2)
**H-2 · küçük (görsel) · KK-15/16 · frontend-developer**
- Ne oluyor: Sürüm seçiliyken bilgi kutusundaki "Back to current content" düğmesinin yazısı iki satıra bölünüyor ve düğmeye sığmıyor. Ölçüm: yükseklik 30 px, içerik 37 px, `white-space: normal`, genişlik 136 px. Üst satır kutunun üstüne taşıyor.
- Nerede: EN, 1440 px genişlik. Her sekmede aynı (Sorular / Bölümler / Tablolar).
- Öneri: `whiteSpace: "nowrap"` ya da `flexShrink: 0`.
- Kanıt: `KK-15-16-surum1-kopya-salt-okunur-v1-degeri.jpg`, `KK-16-surum1-bolum-tablolu-v1.jpg` (sağ üst düğme).

## Gözlemler (Faz 2; KK dışı, Direktör kararı)
**G-4 · bilinen açık nokta · backend:** Kopyadaki soru başlıkları gönderim isteğinin dilinde donuyor. Token'lı gönderim TR yapıldığı için EN ekranda kopya soruları TR görünüyor ("1.1 Raporlama kuruluşu…"); "Güncel içerik" ise EN. Geliştirici raporunda "Yerelleştirme" açık noktası olarak yazılı.

**G-5 · küçük UX · frontend-developer:** Tablo ekleme diyaloğunda sütun alanına 11 yazılınca uyarı vermeden 10 sütunlu tablo ekleniyor. "At most 10" yardım metni var, ama değer sessizce kırpılıyor. Satır için de muhtemelen aynı.

**G-6 · bilgi · backend:** İç paydaş raporunda bölüm şirket EFR metniyle ön dolduruldu. Ön doldurmada `class` atılıyor (`ql-indent-1` kaybı) ve `data:` görselin `src`'si düşüyor (`<p><img></p>` kalıyor). Belgelenmiş temizlik kuralı (`ShareHolderSectionHtml`), bu işten önce de vardı. Şirkette görselli/girintili EFR metni olan bankada ön doldurmada görsel boş `<img>` olarak görünebilir.

**Bilgi:** `POST /esg/efr/item/save` QA'nın `orderNo`'suz isteğinde 500 `ERR000` döndü (not-null, SQLState 23502). UI her zaman `orderNo` gönderiyor; bu işle ilgisiz, önceden var olan uç.

## Faz 2'de oluşturulan / değiştirilen test kayıtları (yerel `sustable_prod`, şirket 138)
| Kayıt | Değer | Son durum |
|---|---|---|
| Dış paydaş raporu 71 ("QA TECH-513 Dis Rapor", Faz 1 Tur 2'den) | "Deneme" bölümüne QA içeriği + 3×3 tablo yazıldı; bölüm ve "Deneme 1" tablosu tamamlandı; **gönderildi** (kopya sürüm 1, id 1) | Tamamlandı (COMPLETED) |
| İç paydaş "QA Ic Paydas TECH-513" (shareHolderCompanyId 46) | Yetkili `qa-ic-yetkili@ornek.test` ("QA Ic Yetkili"), token kullanıcısı `qa-ic-token@ornek.test` | duruyor |
| İç paydaş raporu 73 ("QA TECH-513 Ic Rapor", şablon 80, 2027) | Gönderildi (kopya id 2) → geri çekildi → yeniden gönderildi (kopya id 3) | Tamamlandı, 2 sürüm |
| Şirket ESG cevabı (2027) | İç paydaş kaydı şirkete aynalandı: GRI 1.1 metin cevabı ("…v2…") ve 301-1 (150/40 ton) | şirket 138, dönem 2027 |
| EFR 2027 "Giriş > Deneme" (griCode 856) | Aktarılan tablo; sonra AI metni, boş metin ve son olarak QA'nın görselli/renkli test içeriği yazıldı | Son içerik QA test içeriği ("QA Başlık … Son satır QA. Duzenlendi.") |
| EFR 2027 yeni bölüm "QA Birlestirme TECH-513" (kategori 869) | Alt başlıklar "Taslak A" (870; birleştirilmiş metin), "Taslak B" ×2 (871, 872; UI gecikmesiyle iki kez oluştu, boş). "Taslak A" altında taslak alt başlıklar "Alt taslak 1/2" (873, 874; draft=true) | duruyor |
| Su Ayak İzi ISO 14046 kart 503 (2025) | Geçici renkli içerik | **Orijinal metne geri yazıldı** (birebir doğrulandı) |
| E-postalar (yerel yakalayıcı, `*@ornek.test`) | dış paydaş gönderildi bildirimi, iç paydaş daveti (token), yetkiliye gönderildi/geri çekildi/gönderildi bildirimleri | — |

Temizlik önerisi:
- EFR 2027'deki "QA Birlestirme TECH-513" bölümü İçindekiler'den silinebilir.
- "Deneme" kartı istenirse boşaltılabilir.
- İç paydaş 46 ve raporları Paydaş Yönetimi'nden silinebilir.
- QA silme yapmadı.

## Geri bildirim turu (2026-11-27)

### Özet
- **Geçti:**
  - Madde 2-3: taslak birleştirmede tablo korunuyor.
    - Aynı tablo bir kez ekleniyor; farklı tablolar kaynak sırasıyla ekleniyor; kayıt ve yenilemeden sonra tablo duruyor.
    - Yalnız tablolu taslaklarda AI çağrılmıyor.
    - Tablosuz birleştirmede istem değişmemiş.
  - Madde 6 (a, b): gönderim penceresi.
  - Yan etki kontrolü.
- **Hata:** 1 küçük istem biçim hatası (H-3).
- **Gözlem:** 3 (G-7, G-8, G-9).
- **Test edilemedi:** TSRS portalı ve TSRS seçmeli soru kuralı (c). Şirket 138'de TSRS paydaş raporu yok.

### Ortam
- **Servisler:** Faz 2 kurgusuyla aynı, worktree'lerden çalıştırıldı.
  - BE (`tech-513`, commit'siz değişikliklerle; Direktör son kodla yeniden başlattı): dev profili.
    - CORS: `my.sustable.com`, 4202, 4204.
    - Posta: yerel yakalayıcı `127.0.0.1:1025`.
    - AI adresi: `localhost:8282/api`.
    - Bayrak: `answer-table=true`.
    - Migration uygulanmadı ("up to date").
  - sustable-ai: `vakifbank` profili.
  - Sahte LLM `127.0.0.1:18999`: 2 sn bekler, üç paragraf düz metin akıtır ve her istek gövdesini dosyaya yazar. API anahtarı sahte.
  - FE: esg 4202, foundation 4204, static 3000.
  - Dışarı istek ya da gerçek e-posta gitmedi.
- **Oturum:** kullanıcının `localhost:4204` origin'inde açtığı oturum (contact@sustable.com). QA parola görmedi.
  - Şirket tarafı veri uçları oturumun yetki başlığıyla sayfa içinden çağrıldı; başlık okunmadı.
  - Paydaş portalına, şirket tarafından `PUT …/company/remind` ile gönderilen ve yerel yakalayıcıya düşen hatırlatma mailindeki token linkiyle girildi.
- **Şirket ve dönem:** "Sustable Şirketi" (138), ESG 2027. Raporun dili EN olduğu için istem EN geldi.
- DB'ye doğrudan yazılmadı.
- **Servisler kapanışta açık bırakıldı** (Direktör talimatı). PID'ler scratchpad'deki `*.pid` dosyalarında.

### Sonuçlar
| # | Adımlar | Beklenen | Görülen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| 1a | "QA Birlestirme TECH-513 > Taslak A" altında "Alt taslak 1" (873) ve "Alt taslak 2" (874) taslaklarının ikisine de aynı 3×3 tabloyu (Kapsam/Deger/Birim; Elektrik QA 4321 MWh, Dogalgaz QA 8765 m3) UI'dan ekleyip kaydettim. "Consolidate drafts" ile ikisi seçildi, üzerine yazma onayı verildi. Sonra kart kaydedildi ve sayfa yenilendi. | Birleşik metnin altında tablo aynen ve bir kez yer alır; yenilemede durur. İstemde `<tablo>` blokları ve tablo kuralı bulunur. Tablo kelimeleri hedef uzunluğa sayılmaz. | Editörde üç `<p>` paragraf ve altında **tek** tablo vardı; tablo HTML'i kaynakla birebir aynıydı (`<table style="min-width: 75px;">…`). Kayıt 200 döndü; yenilemeden sonra `category-answers` yanıtında Taslak A = 3 `<p>` + 1 `<table>`. İstek 1'de her `<metin>` içinde bir `<tablo>` bloğu var (`Kapsam \| Deger \| Birim` satırları). Sistem isteminin sonunda tablo kuralı ve "The rules on keeping numbers, facts and names do not apply to <tablo> content…" cümlesi var (madde b). Kullanıcı isteminde "the texts to be consolidated total 22 words" yazıyor: 11+11 kelime yalnız düz metin; tablo kelimeleri sayılmamış. | geçti (istem biçimi için H-3) | `qa-ekran/geri-bildirim/M2-3-alt-taslak-2-ayni-tablo.jpg`, `M2-3-birlesik-metin-altinda-tek-tablo.png`, `M2-3-llm-istek-govdesi-ozet.txt` (istek-001) |
| 1b | Alt taslak 2'deki tabloda 4321 → 9999 yapıldı (farklı tablo). Yeniden birleştirildi. | İki farklı tablo kaynak sırasıyla, tekrarsız eklenir. | Metnin altında iki tablo var: önce taslak 1'in tablosu (4321), sonra taslak 2'nin tablosu (9999). İstek 2'de iki ayrı `<tablo>` bloğu doğru değerlerle var. | geçti | `M2-3-farkli-iki-tablo-kaynak-sirasiyla.jpg`, `M2-3-llm-istek-govdesi-ozet.txt` (istek-002) |
| 1c (madde a) | İki taslağın metin paragrafı silindi; yalnız tablolar bırakılıp kaydedildi. Birleştirildi. Ayrıca BE ucu `GET /esg/efr/consolidate?…&sourceIds=873,874` doğrudan çağrıldı. | FE AI isteği atmaz, tabloları doğrudan yazar. BE de AI'yı çağırmaz. | Editörde yalnız iki tablo var (`[TABLO][TABLO]`). Ağda yeni `/consolidate` isteği yok ve sahte LLM'e istek gelmedi (istek sayısı 2'de kaldı). Doğrudan BE çağrısı 27 ms'de 200 döndü, gövde boş; LLM'e istek gitmedi. Sonuç kaydedildi (200). | geçti | `M2-3-a-yalniz-tablolu-taslaklar-ai-istegi-yok.jpg`, `M2-3-llm-istek-govdesi-ozet.txt` |
| 1d | İki taslağın içeriği tablosuz düz metinle değiştirildi (Ctrl+A ile tablo dahil) ve kaydedildi. Birleştirildi. | Davranış değişmemiş; tablo kuralı ve `<tablo>` yok. | İstek 3'te sistem isteminde tablo kuralı **yok**; sistem istemi eskisi gibi büyük harf kuralıyla bitiyor. Kullanıcı isteminde `<tablo>` yok; "total 22 words". Sonuç üç `<p>`, tablo yok; kaydedildi. | geçti | `M2-3-llm-istek-govdesi-ozet.txt` (istek-003) |
| 2a (madde 6a) | Paydaş raporu 72 ("QA Dis Paydas 2", şablon 80; 1.1 ve 301-1 zorunlu) portalda geri çekildi. 301-1'in iki alt sorusundan yalnız "i. non-renewable" doluydu. "Submit Report" açıldı. | Kısmi zorunlu soru sarı bölmede kendi başlığıyla görünür ve gönderimi engeller; opsiyoneller mavi bölmededir; Gönder kapalıdır. | Sarı bölmede "Partially answered mandatory questions (1) – Disclosure 301-1…", ardından eksik zorunlu bölüm ve tablo listeleniyor. Mavi bölmede "Incomplete optional questions (3)" ve "Incomplete optional tables". "Send" pasif; "Send anyway" düğmesi yok (DOM'da "anyway" yok). | geçti | `M6-a-kismi-zorunlu-sari-bolmede-gonder-kapali.jpg` |
| 2b (madde 6b) | (1) 1.1'in metni UI'da silinip kaydedilmeye çalışıldı. (2) UI engellediği için aynı satır, portalın kendi `POST …/public/save` ucuyla `value="<p></p>"` olarak kaydedildi; gövde UI'ın gönderdiği gövdenin kopyasıydı. Sonra portal yenilendi ve pencere açıldı. | Değeri boş satırı olan zorunlu soru "kısmen" değil "tamamlanmamış" sayılır. | (1) UI "This row must be filled in for a mandatory question." diyerek kaydetmiyor. (2) Uç 200 döndü (G-7). Listede 1.1 "0%" ve kırmızı. Pencerede 1.1 "**Incomplete** mandatory questions (1)" altında, 301-1 ayrı başlıkta "Partially answered mandatory questions (1)" altında; Send pasif. | geçti | `M6-b-ui-bos-zorunlu-satir-kaydedilemiyor.jpg`, `M6-b-bos-satirli-1-1-listede-yuzde-0.jpg`, `M6-b-bos-satirli-zorunlu-tamamlanmamis-kismi-ayri-baslik.jpg` |
| 2c | 1.1 UI'dan yeniden yazıldı. 301-1 "ii. renewable" alt sorusuna 40 ton girildi. Pencere açıldı. Ardından bölüm ve "Deneme 1" tablosu tamamlandı olarak işaretlendi (geri çekme işaretleri kaldırmıştı) ve pencere yeniden açıldı. | Kısmi ve tamamlanmamış sorular tamamlanınca sarı bölmeden çıkar; zorunlular bitince gönderilebilir. | İlk açılışta sarı bölmede yalnız bölüm ve tablo kaldı, soru grupları yoktu. Bölüm ve tablo tamamlanınca sarı bölme kalktı; yalnız mavi opsiyonel bölme ve etkin "Send anyway" düğmesi göründü. Rapor yeniden gönderildi ("successfully submitted"). | geçti | `M6-sorular-tamamlaninca-sari-bolmeden-cikti.jpg`, `M6-zorunlular-tamam-yalniz-opsiyonel-yine-de-gonder.jpg` |
| 2d | TSRS portalı ve madde c (TSRS seçmeli soru) | Aynı pencere; seçim yapılmış seçmeli soru tamamlanmış sayılır. | Şirket 138'de 2024–2027 TSRS paydaş raporu yok (`/tsrs/share-holder/company/report-list` boş). Şablon, paydaş ve rapor kurmak kapsamı aşardı. TSRS penceresi aynı `SendFormDialogBase`'i kullanıyor (`sholder-tsrs/banner/send-form-dialog.tsx`). | test edilemedi | — |
| 3 | Giriş > Deneme kartında "Sustable AI" çalıştırıldı (kaydedilmedi, sayfadan çıkıldı). Tablosuz birleştirme için 1d satırına bakınız. | Normal üretim bozulmamış. | "Preparing the text…" göründü; sonuç üç ayrı `<p>`, tablo yok. İstek 4'te tablo kuralı ve `<tablo>` yok. (Not: "Taslak A" kartında Sustable AI, bağlı soru olmadığı için beklendiği gibi "No usable answer…" uyarısı veriyor.) | geçti | `M3-yan-etki-sustable-ai-uretimi-paragrafli.png` |
| FE testleri | `jest -c platform/esg/jest.config.ts` ile değişen 5 spec: `sholder-send-form`, `ai-consolidate`, `ai-consolidate-dialog`, `ai-card-block-preparing`, `sholder-answer-rows` | — | 5 suite, **189 test geçti**, 0 hata. BE testleri koşulmadı: uygulama aynı worktree'nin `target`'ından çalışıyordu ve servisler açık kalacaktı. | geçti | — |

### Hatalar
**H-3 · küçük (istem biçimi) · madde 2-3 · backend-developer**
- **Ne oluyor:** Tablo kuralı sistem istemine satır sonu olmadan ekleniyor. Önceki kuralla aynı satıra yapışıyor: `…no all-caps words are used for emphasis.- The rows inside <tablo> are tables…`.
- **Neden:** `EsgEfrConsolidatePromptBuilder.system()`, `tail()` çıktısının hemen arkasına `TABLES_EN`/`TABLES_TR` ekliyor. `tail()` ise `\n` ile bitmeyen `EsgEfrPromptBuilder.TAIL_EN_CAPS` / `TAIL_TR_CAPS` ile bitiyor. TR'de de aynı: `…büyük harf kelime kullanılmaz.- <tablo> içindeki…`.
- **Etki:** Kural metni modele gidiyor, ama madde listesi bozuluyor ve kural önceki maddenin devamı gibi okunabiliyor.
- **Öneri:** Tablo kuralından önce `\n` eklenmeli (ör. `sb.append('\n').append(TABLES_…)`) ve birim testine kuralın kendi satırında başladığını doğrulayan bir kontrol eklenmeli.
- **Kanıt:** `M2-3-llm-istek-govdesi-ozet.txt` ("Kuraldan önceki 60 karakter" satırı).

### Gözlemler (Direktör kararı)
**G-7 · bilgi · backend (önceden var):** Public `POST /esg/share-holder/public/save`, zorunlu sorunun satırını `<p></p>` değeriyle kabul ediyor (200). Boş satırı UI engelliyor, BE engellemiyor. BE ERR096 da boş satırı cevap sayıyor. Bu yüzden kısmi ya da boş satırlı zorunlu soruyla gönderimi yalnız ön yüz engelliyor; geliştirici yorumunda da böyle yazılı. Test ortamındaki 101-1 durumu (boş değerli satır) bu yoldan ya da eski bir istemciden oluşmuş olabilir. Doğrudan API çağrısıyla gönderim denenmedi.

**G-8 · bilgi · frontend/backend:** Yalnız görsel içeren (metinsiz) bir tabloyu ön yüz (`htmlTables`) çıktının altına ekliyor. BE (`splitTables`) ise bu tabloyu isteme koymuyor ve hedef uzunluk hesabına almıyor. Sonuçta tablo korunuyor, model yalnız görmüyor. Kodu okuyarak buldum, tarayıcıda denemedim.

**G-9 · küçük UX · frontend (önceden var olabilir):** Kart editöründe "Insert table" düğmesi, başka bir kartın tablo açılır penceresi açıldıktan sonra ilk tıklamada açılmadı; ikinci tıklamada açıldı. Bir kez görüldü, kesin değil.

### Test edilemeyenler
- TSRS paydaş portalının gönderim penceresi ve madde c (TSRS seçmeli soru). Şirket 138'de TSRS paydaş raporu yok. Kural FE'de `sholder-tsrs/table/utils.ts` içinde `isAnswered`'da; FE spec'leri geçti.
- TR istem metni canlı akışta görülmedi, çünkü raporun dili EN. TR kural cümlesinin varlığını ve H-3'ün TR'de de olduğunu koddan doğruladım.
- Doğrudan API çağrısıyla kısmi zorunlu soruyla gönderim (BE'nin kabul edip etmediği) denenmedi; G-7'ye bakınız.

### Bu turda değişen test kayıtları (yerel `sustable_prod`, şirket 138)
| Kayıt | Değişiklik | Son durum |
|---|---|---|
| EFR 2027 "Alt taslak 1" (873), "Alt taslak 2" (874) | Tablo eklendi, sonra metin silindi, sonra tablosuz düz metinle değiştirildi | Tablosuz ASCII metin ("Banka 2027 yilinda ERTA programini…") |
| EFR 2027 "Taslak A" (870) | Birleştirme sonuçları kaydedildi (tek tablolu, yalnız tablolu, tablosuz) | Son içerik: tablosuz sahte birleşik metin (3 `<p>`) |
| EFR 2027 "Giriş > Deneme" (856) | AI üretildi, **kaydedilmedi** | Değişmedi |
| Dış paydaş raporu 72 | Hatırlatma gönderildi (reminderCount +1), geri çekildi, 1.1 geçici olarak `<p></p>` yapıldı ve UI'dan geri yazıldı, 301-1 "ii." alt sorusuna 40 ton girildi, bölüm ve "Deneme 1" tamamlandı, yeniden gönderildi (yeni gönderim kopyası) | Tamamlandı (COMPLETED) |
| E-postalar (yerel yakalayıcı) | `qa-token2@ornek.test` hatırlatma; `qa-dis-paydas2@ornek.test` geri çekildi ve gönderildi bildirimleri | — |
