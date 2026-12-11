# 07 — Kod İncelemesi: TECH-514 TSRS ölçüm metriği sınırı

Yazan: Kod İnceleyici · İncelenen: `sustable-backend` ve `sustable-frontend`, dal `feature/TECH-514-tsrs-metrik-siniri`,
worktree `.claude/worktrees/tech-514`, `develmaster`'a göre commit edilmemiş çalışma ağacı (BE 11 dosya, FE 7 dosya)

## Bulgular

Kritik ya da önemli bulgu yok. Aşağıdakiler küçük bulgu ve önerilerdir; yollar ilgili deponun köküne göredir.

| # | Önem | Dosya:satır | Bulgu (senaryo) | Öneri |
|---|---|---|---|---|
| B-1 | küçük | BE `service/tsrs/ai/TsrsAssessmentAiOrchestrator.java:433-438`; `service/tsrs/ai/TsrsRiskAiOrchestrator.java:500,582` | "En fazla 20" cümlesi yalnız eski `TsrsRisk` akışının istemine (`GET /tsrs/risk/ai/generate-risk`) yazıldı; frontend bu ucu çağırmıyor (`useListAiTsrsRiskQuery` hiçbir ekranda kullanılmıyor). Ekranın kullandığı akışın (`/tsrs/assessments/ai/generate`) isteminde metrik sayısına dair hiçbir yönerge yok; DB'deki talimat metninde (`V9__Tsrs_Ai_Report_Language.sql`) de yok. Senaryo: AI 20'den fazla metrik dönerse `convertMetrics` sessizce 20'de keser; KK-4 karşılanır ama IK-3'teki "N'e kadar önerebilir" bilgisi modele hiç gitmez. | Canlı akışın şema bölümüne ("metrics" örneğinin altına) `METRIC_ENTRY_MAX` ile "en fazla N metrik" satırı eklensin. İş planı madde 2 yanlış dosyayı hedeflemiş; Proje Yöneticisi/İş Analisti bilgilendirilsin. |
| B-2 | küçük | BE `.claude/rules/esg-tsrs.md:180` | Kural dosyası hâlâ "TSRS değerlendirme: en fazla 5 metrik (`METRIC_ENTRY_MAX`)" diyor. `AGENTS.md` davranış değişince ilgili kural dosyasının aynı değişiklikte güncellenmesini istiyor; sonraki ajanlar yanlış sınırı okur. | Satır 20'ye çekilsin. |
| B-3 | küçük | BE `src/test/.../TsrsRiskAssessmentControllerTest.java:289-301` | KK-2 (yeniden açılınca girildiği sırayla) testle sınanmıyor. `yirmi_metrik_kabul_edilir` sırayı POST yanıtında doğruluyor; o yanıt bellekteki listeden üretilir, `@OrderBy` devreye girmez. `@OrderBy` kaldırılsa da test geçer. | Kayıttan sonra `GET /company/{id}/{assessmentId}` ile ilk ve son metriğin adı/`entryOrder`'ı doğrulansın; daha sağlamı için `JdbcTemplate` ile `entry_order` değerleri ters çevrilip GET sırası kontrol edilsin. |
| B-4 | küçük | BE `service/tsrs/ai/TsrsAssessmentAiOrchestrator.java:696-712` | `convertMetrics`'in 20'de kırpması ve boş ad atlanınca `entryOrder`'ın ardışık kalması için test yok (KK-4'ün backend yarısı). | AI istemcisi taklit edilen mevcut bir test varsa 25 metrikli yanıtla 20'ye kırpma senaryosu eklensin; yoksa metot paket görünür yapılıp birim testi yazılsın. |
| B-5 | küçük | BE `src/test/.../TsrsRiskAssessmentControllerTest.java:59-60` | `/** Değerlendirme oluşturur ve id'sini döner. */` Javadoc'u yeni eklenen `metrikler(int)` yardımcı metodunun üstünde kaldı; asıl sahibi `degerlendirmeOlustur` açıklamasız. | Yorum `degerlendirmeOlustur`'un üstüne taşınsın, `metrikler` için kendi açıklaması yazılsın. |
| B-6 | öneri | FE `platform/esg/src/views/tsrs/risk-and-opportunity/components/assessment-form-fields.tsx:565-573` | Adı boş, değeri dolu satır uyarısız atılır. Senaryo: kullanıcı "Metrik Ekle" ile satır açar, yalnız 2025/2026 değerlerini yazar, kaydeder; satır kaybolur. Davranış eskiden de böyleydi (`filter(m => m?.metric)`), dinamik listeyle daha görünür hale geldi. Backend `@NotBlank metricName` ile uyumlu: boş adlı satır hiç gönderilmiyor, yalnız boşluk içeren ad da artık süzülüyor (eskiden 400 alırdı). | Değer girilmiş ama adı boş satırda alan hatası gösterilmesi (İş Analisti kararıyla) değerlendirilsin; bu işin kapsamında zorunlu değil. |
| B-7 | öneri | BE `docs/TSRS_RISK_ASSESSMENT_API.md:308-312` | Hata örneği `"En fazla 20 ölçüm metriği girilebilir."` olarak güncellendi; gerçek yanıt `errors[0].errorCode = ERR301` ve sayı içermeyen "Bu TSRS değerlendirmesinde metrik sınırı aşıldı." mesajıdır (`exception_tr.properties:286`). Yanlışlık bu işten önce de vardı. | Örnek gerçek yanıt gövdesiyle değiştirilsin (`api-dokumani` skill'i). |
| B-8 | öneri | FE `platform/esg/src/views/tsrs/risk-and-opportunity/ai/components/update-assessment-ai-dialog.tsx:139-145` | Taslak metriklerde `id` hâlâ sıra numarasına göre eşleniyor (`original.metricEntries?.[i]?.id ?? 0`); artık ortadan satır silinebildiği için eşleme kayar. Bugün etkisi yok: taslakların id'si yok, kayıtta id gönderilmiyor. | `id` alanı taslakta sabit `0` yazılsın ya da tipten çıkarılsın; ileride id'ye güvenen kod yazılırsa hata kaynağı olur. |

## Doğrulananlar (hata bulunmadı)

- **Güncellemede eşleme / veri kaybı:** `TsrsRiskAssessmentService.update` (541-584) metrikleri id ile eşlemiyor;
  `getMetricEntries().clear()` + `saveAndFlush` + `buildMetricEntries` ile tamamını yeniden yazıyor, `entryOrder` dizideki
  sıradan (`i + 1`) üretiliyor. FE id göndermiyor. Sil / ekle / araya boş satır bırak senaryolarında yanlış satır
  güncellemesi ya da kayıp oluşmaz. Eski hata (güncellemede 6. ve sonraki metriğin düşmesi) `buildMetricFormRows` ile kapandı.
- **`useFieldArray`:** `key={field.id}`, alan adları `metrics.${i}.*`; form satır tipinde `id` alanı yok (RHF anahtarıyla
  çakışmaz). Oluşturmada `defaultValues` ve `reset({ metrics: [boş satır] })`, güncellemede ve AI diyaloğunda
  `reset(buildDefaultValues(...))` dizi veriyor; RHF 7.53.1'de `reset` dizi aboneliğiyle listeyi yeniler, diyalog
  içeriği kapanışta söküldüğü için yeniden açılışta değerler formdan okunur. Ekle/sil butonları `type="button"` (MUI varsayılanı),
  formu göndermez; pasif buton `Tooltip` için `span` ile sarılı.
- **Sınır:** FE `METRIC_MAX = 20` tek sabit, 20 satırda "Metrik Ekle" pasif; tek satırda silme pasif. BE `validateMetricLimit`
  create ve update'te; toplu kayıt (`saveBulk`) her öğe için `save` çağırdığından sınır orada da geçerli.
- **Yıl sütunları:** başlık sırası metrik | yıl-1 | yıl; alanlar `previousValue` → `previousMetricValue`, `value` → `metricValue`;
  okuma yönü de aynı. `"0"` değeri korunur (`String(0)` → `"0"` → `Number("0")`).
- **AI diyaloğu:** yerel `MetricListSection`/`DynamicField` kopyası ve `.slice(0, 5)` kalktı, ortak bileşen kullanılıyor;
  `assessment-ai-dialog.tsx:77` kesmiyor. Listeleme satırları (`assessment-table-row`, `assessment-ai-table-row`) sınırsız döngü.
- **i18n:** `tsrs.risk.assessment.{addMetric,removeMetric,metricCount}` tr ve en dosyalarında var; başka dil klasörü yok.
- **`@OrderBy("entryOrder ASC")`:** alan adı entity ile eşleşiyor (`entry_order NOT NULL`). `findAllWithMetricsByIds`
  (`SELECT DISTINCT … LEFT JOIN FETCH a.metricEntries`) ile uyumlu: sıralama sütunu seçim listesinde olduğundan PostgreSQL
  `DISTINCT` kuralı bozulmuyor; `getById` ve liste testleri bu sorguyu çalıştırıp geçiyor. Koleksiyonda ikinci seviye önbellek
  (`@Cache`) yok. Dönem kopyalama ve Word (DTO üzerinden) aynı sırayı alır.
- **`.formatted()`:** yalnız text block'a uygulanıyor (DB'den gelen `report.getInstruction()` biçimlendirmeye girmiyor);
  iki blokta `%d` dışında `%` karakteri yok.
- **Kalan "5" izleri:** FE `views/tsrs` ve `services/tsrs` altında, BE tsrs paketlerinde başka sabit sınır bulunmadı
  (B-2 hariç). `sustable-admin` ve `sustable-ai` etkilenmiyor.

Çalıştırılanlar: BE `mvn -o test -Dtest=TsrsRiskAssessmentControllerTest` → 26 test, 0 hata. FE
`npx tsc --noEmit -p platform/esg/tsconfig.json` → yalnız önceden var olan `specs/index.spec.tsx` hatası.

Doğrulanmayan: FE tarayıcıda denenmedi (geliştirici de denemedi); `useFieldArray` davranışı kod okumasıyla değerlendirildi.
QA'nın özellikle şu adımları denemesi gerekir: 6+ metrikli kaydı aç → ortadan satır sil → kaydet → yeniden aç;
oluştur diyaloğunu kapatıp yeniden aç (tek boş satır); AI taslağında satır ekle/sil → toplu kaydet.

Kapsam dışı gözlem: `TsrsRiskAssessmentService.saveBulk` (1042) `@Transactional` değil ve `save`'i sınıf içinden
çağırıyor; bir öğe hata alırsa öncekiler kayıtlı kalır. Bu işten önce de böyleydi; `convertMetrics` kırpması ERR301 kaynaklı
yarım kaydı önlüyor.

## Yetki denetimi (backend)

`yetki-denetcisi` çalıştırılmadı (alt ajan başka alt ajan çağıramaz). Diff'te endpoint, `@PreAuthorize`, id ile kayıt
yükleme ya da şirket kapsamı değişikliği yok; controller'da yalnız Javadoc değişti. Yetki açısından yeni risk görülmedi.

## Sonuç

onaylandı — düzeltme zorunlu değil. Commit öncesi B-1 ve B-2'nin, mümkünse B-3'ün işlenmesi önerilir.

## Direktör düzeltmeleri (2026-11-30)
- **B-1:** Ekranın kullandığı `TsrsAssessmentAiOrchestrator` istemine "metrics dizisinde en fazla `METRIC_ENTRY_MAX` metrik" cümlesi eklendi.
- **B-2:** `.claude/rules/esg-tsrs.md` "en fazla 20 metrik" olarak güncellendi.
- **B-5:** Test yardımcı metodunun Javadoc'u düzeltildi.
- **B-3, B-4:** Ek sıralama (GET sonrası) ve `convertMetrics` kırpma testleri yazılmadı; açık not.
- Doğrulama: derleme temiz; `TsrsRiskAssessmentControllerTest` 26/26.
