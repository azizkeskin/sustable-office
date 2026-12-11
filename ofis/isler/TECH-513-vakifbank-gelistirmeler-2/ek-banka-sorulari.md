# TECH-513 — Vakıfbank'a iletilecek sorular ve ölçüm talebi (taslak)

Kullanıcı onayı olmadan gönderilmez; Linear'a ya da e-postaya kullanıcı aktarır.

## Sorular
1. **Madde 8 — "renkli görünüm":** Birimlere giden davet ve hatırlatma e-postaları şu an sarı başlık bandı ve koyu
   butonla renkli tasarlanmış durumda. Sizde bu e-postalar renksiz mi görünüyor? Görünüyorsa hangi e-posta
   istemcisinde (Outlook masaüstü/web, sürüm) ve bir ekran görüntüsü paylaşabilir misiniz? Farklı bir tasarım
   isteniyorsa örnek bir görsel rica ederiz.
2. **Madde 10:** Listede 9'dan sonra 11 geliyor. 10. madde atlandı mı, yoksa iletilmeyen bir talep mi var?

## Ölçüm talebi (madde 1 — metin yazdırma süresi)
Kurulumunuzdaki dil modeli yanıt süresini ayırt edebilmek için:
1. (Ayar gerekmez: token sayıları, model sunucusu `usage` döndürüyorsa metriklere zaten yazılıyor.)
2. Yavaş bulunan bir bölümde "Sustable AI" ile metin üretin, üretim başlangıç ve bitiş saatini not edin.
3. Aşağıdaki Prometheus metriklerinin o zaman aralığındaki değerlerini paylaşın (sustable-ai `<context-path>/actuator/prometheus` (helm'de `/ai/actuator/prometheus`),
   backend `/api/actuator/prometheus`; HTTP Basic, `ACTUATOR_USERNAME`/`ACTUATOR_PASSWORD`):
   - `sustable_ai_llm_stream_first_token_seconds` (ilk parça süresi)
   - `sustable_ai_llm_requests_seconds` (toplam süre)
   - `sustable_ai_llm_tokens` (`type=input|output`)
   - `sustable_ai_llm_prompt_size_chars`
   - backend: `sustable_ai_client_requests_seconds{flow="EFR"}`
4. Kullanılan model adı, bağlam penceresi (`max_model_len`) ve sunucunun eş zamanlı istek kapasitesi (kuyruk var mı).
