# 05 — Geliştirme Raporu (ai): TECH-513 vakifbank-gelistirmeler-2

Yazan: ai-developer · Dosya adı: `05-gelistirme-ai.md`

- **Depo / worktree:** `sustable-ai` · `/mnt/dev/dev/git/custom/sustable/app/sustable/sustable-ai/.claude/worktrees/tech-513`
- **Dal:** `feature/TECH-513-vakifbank-gelistirmeler-2` (taban `master` 2f52790; sonra `vakifbank`'a birleşecek). Commit yok.
- **Görevler:** G-4 (madde 1, yalnız banka / on-prem LLM)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-4 (ön koşul) | **Direktör kararıyla (400 riski) `VAKIFBANK_LLM_MAX_TOKENS` varsayılanı `0`**: `max_tokens` gönderilmez, bugünkü davranış korunur. Java alanı varsayılanı (`DEFAULT_MAX_TOKENS = 0`) ve `application.properties` (`${VAKIFBANK_LLM_MAX_TOKENS:0}`) aynı; bir test ikisini eşit tutar. Önerilen değer `RECOMMENDED_MAX_TOKENS = 16384`; README'de "bankanın `max_model_len` değeri öğrenilince önerilen değer" olarak belgelendi. Env ile verilen pozitif değer uygulanır, `0`/negatif gönderilmez. Etkin değer açılış log'unda (`maxTokens=sunucu varsayılanı|<n> streamUsage=…`). | `config/VakifbankLlmProperties.java`, `config/VakifbankLlmConfig.java`, `src/main/resources/application.properties` |
| KK-4 (ön koşul) | Akış parçası başına log INFO → DEBUG. Akış sonundaki INFO log artık parça sayısı ve karakteri de yazıyor. | `service/AiContentService.java` (`streamToEmitter`) |
| KK-4 (ön koşul) | Yanıt çıktı sınırına takılırsa (`finishReason` = `length` / `MAX_TOKENS`) WARN: `LLM yanıtı çıktı token sınırında kesildi`. Bu log akışta ve JSON uçlarında yazılır, üç sağlayıcıda da çalışır. Böylece sınır açıldığında bir metni sessizce kesemez. | `service/AiContentService.java` (`outputLimitReason`, `warnIfOutputLimited`) |
| KK-4 | Bankadan ölçüm belgelendi. `VAKIFBANK_LLM_STREAM_USAGE`'ın gerçek davranışı, QA gözlemi üzerine düzeltildi (aşağıda "QA gözlemi: stream_options"). Belgede okunacak metrikler (`sustable_ai_llm_requests_seconds`, `_stream_first_token_seconds`, `_tokens{type=input|output}`, `_prompt_size_chars`), TTFT / üretim hızı yorumu, PromQL ve Prometheus'suz `curl` örneği de var. | `README.md` (VakıfBank LLM → "Çıktı sınırı", "Bankada süre ve token ölçümü"), `helm/sustable-ai/README.md` (isteğe bağlı env tablosu) |

### Önerilen 16384 değerinin gerekçesi (varsayılan 0; banka `max_model_len` öğrenilince env ile verilir)
- **En uzun hedef:** backend `AiContenSize.LONG` = 1000–4000 kelime. EFR ve TSRS bu aralığı kullanıyor (`ReportAiContentSize`, tip `EFR`/`TSRS`). `EsgEfrPromptBuilder` kuyruğu bilgi bütünlüğü için aralığın en çok %20 aşılmasına izin veriyor. Böylece üst sınır **4800 kelime** oluyor. Çıktı düz metin (HTML yok), etiket yükü yok.
- **Türkçe token oranı:** yeni çok dilli tokenizer'larda (Gemma, Llama 3, Qwen) kelime başına ~1,8–2,5 token, eski/küçük sözlüklerde ~3 token. 4800 × 3 = **~14.400 token** ediyor; 16384 bunun üstünde %14 pay bırakıyor. Sınır ancak kelime başına 3,4 tokenin üstünde kesmeye başlar.
- **Diğer akışlar:**
  - TSRS rapor metni aynı LONG aralığıyla çalışıyor, sığıyor.
  - TSRS JSON uçları (risk, senaryo, değerlendirme; ör. "ölçüm metrikleri en fazla 5") liste boyutunda ve birkaç bin tokenda kalıyor.
  - Taslak birleştirmede (G-3) hedef, kaynağın en çok %80'i. Kaynak ~6000 kelimeyi geçmedikçe (hedef ≤ 4800 kelime) sığar.
- **Ne kazandırır:** normal uzunluktaki bir yanıtı hızlandırmaz. Tekrar döngüsüne giren ya da durmayan on-prem model yanıtını sınırlar; bu tür bir yanıt bugün 10 dk zaman aşımına kadar sürebiliyor. Asıl hız kazancı istem küçültmeden (G-2) ve modelden gelir.

## Doğrulama
- Derleme: `./mvnw -o -q -DskipTests compile` → hatasız.
- Testler: `./mvnw -o test 2>&1 | grep -E "ERROR|FAIL|Tests run|BUILD"` → `Tests run: 44, Failures: 0, Errors: 0`, `BUILD SUCCESS`.
  - Yeni, `VakifbankLlmConfigTest`:
    - `maxTokensVerilmezseSinirGonderilmez`: varsayılan 0, `getMaxTokens()` = null.
    - `onerilenMaxTokensOrtamdanVerilirseUygulanir`: env 16384 → 16384.
    - `maxTokensSifirsaGovdeyeYazilmaz`: açıkça 0 → null.
    - `applicationPropertiesVarsayilaniSinifVarsayilaniylaAyni`.
  - Yeni, `AiContentServiceMetricsTest`:
    - `ciktiSinirinaTakilanYanitTaninir`: `LENGTH`/`length`/`MAX_TOKENS` tanınır, `STOP` tanınmaz.
    - `sinirdaKesilenAkisYineBasariliOlarakKaydedilir`.
- `vakifbank` dalına birleşme: değişiklikler `git stash create` ile geçici bir commit'e alındı (ref yok) ve `git merge-tree <merge-base> vakifbank <geçici>` çalıştırıldı (git 2.34). Varsayılan 0 düzeltmesinden sonra yeniden çalıştırıldı; çakışma işareti 0.
  - `application.properties` iki dalda da değişiyor ama üç yollu birleşme temiz. Yeni satırlar 46–49'da; `vakifbank`'ın iki farkı (satır 7 `context-path=/ai`, satır 54 `trust-all` varsayılanı) bunlara bitişik değil.
  - Diğer dosyalarda `vakifbank` farkı yok.
- Gerçek LLM çağrısıyla deneme yapılmadı (rol kuralı). Bankada sınırın davranışı ölçümle görülecek.

## Sözleşmeden sapma
Yok. API/uç değişmedi. Kapsamın küçük bir genişletmesi var: sınıra takılan yanıt için WARN logu. Sınır açıldığında metnin sessizce kesilmediğini görmek için eklendi; davranış değiştirmez. Direktör kararı: varsayılan `0` (sınır gönderilmez); 16384 yalnız önerilen değer.

## Açık noktalar
- **Sınırı açmak için bankadan `max_model_len` öğrenilmeli:** vLLM/TGI, `istem + max_tokens` model bağlamını aşarsa isteği **400** ile reddeder. Bu yüzden varsayılan `0`, bugünkü davranış aynen sürüyor.
  - Örnek: 32K bağlamlı bir modelde 16384 verilirse 16K tokenı aşan istem reddedilir. Bugünkü EFR istemi (~60 bin karakter referans) bu sınıra yakın olabilir; G-2 istemi küçültecek.
  - Pencere yeterliyse `VAKIFBANK_LLM_MAX_TOKENS=16384` env ile verilir; yeniden derleme gerekmez.
- **Kesilme durumları (sınır açılırsa):** şirket kelime aralığını 4800 kelimenin üstüne çıkardıysa (`ReportAiContentSizeSaveRequest`'te üst sınır doğrulaması yok) ya da banka modeli düşünen (reasoning) bir modelse (düşünme tokenları `max_tokens`'a sayılır) sınır metni kesebilir. Bu durumlar WARN logundan izlenir ve değer artırılır.
- **Token metrikleri:** `VAKIFBANK_LLM_STREAM_USAGE` açmak gerekmiyor (bkz. "QA gözlemi: stream_options"). `include_usage=true` zaten her akışta gidiyor. Bankada `sustable_ai_llm_tokens` yoksa sebep ucun `usage` döndürmemesidir; banka LLM sunucusu tarafında incelenir.

## QA gözlemi: stream_options (06-test-raporu, G-1)
- **Gözlem doğru, kodla doğrulandı.** `VAKIFBANK_LLM_STREAM_USAGE=false` iken de akışlı isteğe `stream_options.include_usage=true` gidiyor. Bu, bu işten önceki davranış; davranışı değiştirmedim.
- **Neden:** `VakifbankLlmConfig` yalnız `streamUsage=true` iken `options.streamUsage(true)` çağırıyor; `false` iken `streamOptions` boş kalıyor. Spring AI 2.0.2 `OpenAiChatModel` (`spring-ai-openai-2.0.2-sources.jar`, `OpenAiChatModel.java:898-922`), akışta `streamOptions == null` ise `ChatCompletionStreamOptions.builder().includeUsage(true)` yazıyor ("Include usage by default for streaming").
- **Sonuç:** ayar bugün isteği değiştirmiyor. Açıkça `false` verilse bile `stream_options` alanı yine giderdi (`include_usage:false` ile). Banka ucu alanı zaten kabul ediyor, yoksa akış çalışmazdı.
- **Düzeltilen anlatım:**
  - `README.md`: env tablosu ve "Bankada süre ve token ölçümü" bölümü.
  - `helm/sustable-ai/README.md`: isteğe bağlı env tablosu.
  - `application.properties` yorumu ve `VakifbankLlmProperties.streamUsage` Javadoc'u. Yalnız yorum değişti, değer aynı.
- **Doğrulama:** derleme temiz. `./mvnw -o test`: 44 test, 0 hata. `vakifbank` dalına karşı `merge-tree` yeniden çalıştı, çakışma yok.
- **Öneri (ayrı iş):** ayar ya kaldırılmalı ya da `false` iken `streamOptions(StreamOptions.builder().includeUsage(false).build())` verilip gerçekten kapatılmalı. Davranış değişikliği olduğu için yapmadım.
- `operation="generate_content"` etiketi EFR ile TSRS rapor metnini ayırmaz. EFR'ye özgü süre için backend'deki `sustable_ai_client_requests_seconds{flow="EFR"}` kullanılır (README'de belirtildi).
- JSON uçlarındaki (`Gelen içerik : …`) tam yanıt INFO logları kapsam dışı bırakıldı; çağrı başına tek satır.
- Spotless hook'u sustable-ai'de çalışmıyor (eklenti yok); biçim elle depo stiline uyduruldu.
