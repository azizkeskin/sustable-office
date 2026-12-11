# 05 — Geliştirme Raporu (backend): TECH-513 vakifbank-gelistirmeler-2

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend` · `sustable-backend/.claude/worktrees/tech-513`
- **Dal:** `feature/TECH-513-vakifbank-gelistirmeler-2` (yerel `develmaster` tabanlı; commit yok)
- **Görevler:** G-1 (madde 9), G-2 (madde 1), G-3 (madde 2)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1 (IK-1) | Kod kuyruğundaki büyük harf yasağı istisnalı hâle geldi: verideki kurum/proje/ürün/sistem/program adları ve kısaltmalar (tamamı büyük harfliler dahil) "yazıldığı gibi, harfi harfine" korunur, açılımıyla değiştirilmez, küçük harfe çevrilmez; yasak yalnız vurgu için. Tablo kuralına "tablo hücrelerindeki ad ve terimler metinde korunur" eklendi. Yeni kural: `<referans_icerikler>` yalnız çelişki/ifade tekrarını önler, verideki olgular referansta geçse de bu bölümde yazılır. Aynı maddeler DB isteminde (V54_1) de güncellendi. Çıktı denetimi: `AiPromptTerms` istem cevaplarındaki büyük harfli adları çıkarır, `AiOutputValidator` çıktıda harfi harfine geçmeyenler için `TERM_MISSING` verir; `AiContentStreamClient` WARN'a yalnız adedi (`eksikTerimAdedi`), değerleri DEBUG'a yazar. EFR akışı (`flow=EFR`) beklenen terimleri meta ile taşır. Prompt `VERSION` `efr-2026-11-19` → `efr-2026-11-26`. KK-1'in "üretilen metinde ERTA geçer" kısmı gerçek LLM ister; birim testleri istemde ERTA'nın kaldığını, kuyruğun korumayı istediğini ve çıktıda yoksa `TERM_MISSING` loglandığını doğrular. | `EsgEfrPromptBuilder`, `AiPromptTerms` (yeni), `AiOutputValidator`, `AiOutputReport`, `AiStreamMeta`, `AiContentStreamClient`, `EsgEfrReportService`, `V54_1__esg_efr_prompt_terim_ve_sadelestirme.sql` |
| KK-2 (IK-2) | Seçmeli soruda seçim artık `AiPromptHtmlText.toPromptChoice` ile yazılır: seçenek adı + seçenekle girilmiş serbest metin ("Diğer (ERTA)"). Metin boşsa, yer tutucuysa ya da seçeneğin herhangi bir dildeki adıyla aynıysa yalnız seçenek adı yazılır (tekrar yok). ESG (`EsgAiOrchestrator`), TSRS konu istemi (`TsrsAiOrchestrator`) ve TSRS rapor istemi (`TsrsReportService`). Bkz. "Açık noktalar": ESG platformunda seçmeli soruya serbest metin girişi ve kaydı yok. | `AiPromptHtmlText`, `EsgAiOrchestrator`, `TsrsAiOrchestrator`, `TsrsReportService` |
| KK-3 (IK-3) | `EsgEfrReferences.forSection` (yeni): dönemin diğer bölümleri (hedef, taslak ve boş olanlar hariç) `AiPromptHtmlText.toPlainText` ile düz metne çevrilir, bölüm başına 600 / toplam 6.000 karakter bütçeyle, kelime sınırında kesilir; hedefle aynı ana başlığın bölümleri önce, sonra rapor ağacı sırası. Kurucu içerikte artık kesme yapmaz (eski `REFERENCE_CONTENT_MAX_CHARS = 1500` kaldırıldı). Referans metindeki `</…` etiket kapatıcıları etkisizleştirilir. | `EsgEfrReferences` (yeni), `EsgEfrPromptBuilder`, `EsgEfrReportService` |
| KK-4 (IK-3, yerel kısım) | Aynı fikstürle (40 bölüm, bölüm başına ~2.500 karakter Quill HTML'i) istem boyutu ölçüldü (aşağıda). DB isteminde zorunlu "Stratejik kapanış" paragrafı kaldırıldı (verilerde dayanak varsa hedef/taahhütle bitebilir), "derinlikli, kapsamlı ve ayrıntılı" yerine "bilgi yoğun, açık ve somut, dolgusuz" cümle; kelime aralığı kuralı değişmedi. Prometheus süre ölçümü (`flow="EFR"`) bankadan/ortamdan alınacak. | `V54_1__…sql` |
| KK-5 (IK-4) | Birleştirme istemi: "Bu bir özet değildir / tekrar etmeyen bilgi kısaltılmaz" kuralı kaldırıldı; yerine "aynı olguyu, yaklaşımı ya da genel ifadeyi anlatan cümleler farklı sözcüklerle yazılmış olsa bile tek cümlede birleştirilir; yalnız bir metinde geçen olgu, ad ve sayı atlanmaz" ve "hedef uzunluğu aşmaz". Kullanıcı mesajına "Hedef uzunluk: en çok N kelime (birleştirilecek metinlerin toplamı M kelime)" satırı eklendi: N = kaynak kelimesinin %80'i; hedef maddenin `contentSize`'ı (şirket bazlı aralık dahil) varsa o aralık, üst sınır yine %80'i aşmaz. Aynı değerler `AiStreamMeta` min/max olarak gider (`TOO_SHORT`/`TOO_LONG` logu). Diğer EFR bölümleri G-2 bütçesiyle `<referans_icerikler>` olarak eklendi ve "orada yazılanı tekrar etme, referans bilgisini ekleme" kuralı geldi. Örtüşme (`AiTextOverlap` > 0,5) WARN logunda kaldı; akış sonrası yeniden deneme yok (Faz 2). `VERSION` `efr-consolidate-2026-11-18` → `efr-consolidate-2026-11-26`. | `EsgEfrConsolidatePromptBuilder`, `EsgEfrConsolidatePromptContext`, `EsgEfrConsolidateService` |

### İstem boyutu (önce / sonra, aynı fikstür)
Fikstür `EfrReferansFikstur`: 40 bölüm, her biri 4 paragraf `<p class="ql-align-justify"><span style="…">` ile
~2.500 karakter HTML. Aynı tek soru-cevap bloğu.

| Ölçü | Önce (develmaster) | Sonra | Fark |
|---|---|---|---|
| Kullanıcı mesajı | 61.602 karakter | 6.559 karakter | −%89 |
| `<referans_icerikler>` bloğu | 61.372 karakter (40 bölüm × 1.500, ham HTML) | 6.329 karakter (10 bölüm, düz metin) | −%90 |
| Sistem kuyruğu (TR, başlıksız) | ~1.680 | 2.130 karakter | ~+450 (yeni ad/referans kuralları) |

Kaba token karşılığı (Türkçe ~4 karakter/token): referans bloğu ~15 bin → ~1,6 bin token. Gerçek süre etkisi
model ve çıktı uzunluğuna bağlı; bankada TTFT ve toplam süre `sustable_ai_client_requests_seconds{flow="EFR"}` ile
önce/sonra karşılaştırılmalı (KK-4).

### Bütçe değerleri ve gerekçeleri
- **Bölüm başına 600 karakter (~80–90 kelime):** Referansın işi çelişkiyi ve ifade tekrarını önlemek; bunun için
  bölümün konusunu ve ilk paragrafını görmek yeterli. 1.500 karakterlik eski sınır HTML ile çoğu bölümde ~1.000
  karakter metne denk geliyordu ve 40 bölümde istemin %99'unu oluşturuyordu.
- **Toplam 6.000 karakter (~1.500 token, en çok ~10 bölüm):** İstemi veri bloğunun birkaç katıyla sınırlı tutar;
  üretim süresine en büyük katkı girdi boyutundaysa (on-prem modelde ön doldurma) belirgin düşüş sağlar.
- **Aynı ana başlık önce:** Tekrar ve çelişki riski en çok komşu bölümlerde; bütçe dolunca uzak başlıklar düşer.
- **150 karakterden kısa kalan son parça eklenmez:** yarım cümle modele bilgi vermez.
- Değerler `EsgEfrReferences.SECTION_MAX_CHARS` / `TOTAL_MAX_CHARS` sabitlerinde; bankadaki ölçümden sonra ayarlanabilir.

### `findFirst` kararı (dokunulmadı)
`EsgAiOrchestrator.enrichEsgQuestion`/`enrichCustomEsgQuestion` ve TSRS ikizi soru başına ilk `EsgAnswer`/`TsrsAnswer`'ı
alıyor. Cevap modeli (şirket, dönem, soru) başına tek başlıktır: kayıt yolu `findByCompanyIdAndPeriodAndEsgQuestion_Id`
(`Optional` döner; ikinci kayıt olsa Spring Data hata verirdi) ile mevcut başlığı bulup günceller, yoksa yenisini açar.
Üretim çağrıları tek dönemle sorgular (`getEsgAnswersByPeriodAndEsgCategory(period, …)`). Aynı soru için birden çok
cevap satırı (çok detaylı soru, bağlı özel satırlar) başlığın `details` listesindedir ve zaten hepsi okunuyor. Meşru
çoklu başlık olmadığı için `findFirst` doğru; değiştirilmedi.

### "ERTA" kök neden değerlendirmesi
- En olası neden kuyruk + DB istemindeki "yerleşik kısaltmalar dışında tamamı büyük harf kelime kullanılmaz" kuralı:
  model "ERTA"yı yasak bir büyük harf kelime sayıp atlıyor ya da değiştiriyordu. Kural tersine çevrildi (verideki ad korunur).
- Seçmeli soru serbest metni: ESG'de bu yol veri taşımıyor (bkz. açık noktalar); koruyucu olarak eklendi, TSRS'de etkili.
- Referans bölümlerle "aynı verileri tekrar etmemeli" maddesi ikincil neden olabilir; yumuşatıldı.

## Doğrulama
- Derleme: `mvn -o -q spotless:apply`, `mvn -o -q clean compile -DskipTests` → hatasız.
- TDD: testler önce yazıldı, `mvn -o -q test-compile` kırmızı (eksik semboller) görüldü, sonra kod.
- Hedefli set: `mvn -o test -Dtest='EsgEfrReferencesTest,EsgEfrPromptBuilderTest,AiPromptTermsTest,AiOutputValidatorTest,AiContentStreamClientTest,EsgEfrConsolidatePromptBuilderTest,EsgEfrConsolidateServiceTest,EsgEfrIstemTest,EsgRaporYerlesikOzelSatirTest*,TsrsAiIstemYerlesikOzelSatirTest,AiPromptHtmlTextTest,AiTextOverlapTest,TsrsRaporIstemTest,AiClientMetricsTest'` → 118 test, 0 hata.
- Migration: `mvn -o test -Dtest='V54_1EsgEfrPromptMigrationTest'` (Testcontainers PostgreSQL, Flyway baştan) → 2 test geçti; TR ve EN metinde dört maddenin yenisi var, eskisi yok, dokunulmayan maddeler duruyor.
- Tam tur: `mvn -o -q clean compile` sonrası `mvn -o test` (ön plan) → 513 sınıf, 2.677 test, 0 başarısız, 0 hata, BUILD SUCCESS.
- Yeni/değişen testler (KK eşlemesi):
  - KK-1: `EsgEfrPromptBuilderTest.kuyrukVeridekiAdVeKisaltmalariKorur`, `EsgEfrIstemTest.buyukHarfliAdIstemdeKalirVeBeklenenTerimOlur`, `AiPromptTermsTest` (3), `AiOutputValidatorTest.girdiTerimiCiktidaYoksaTermMissing`, `AiContentStreamClientTest.beklenenTerimCiktidaYoksaUyar`, `V54_1EsgEfrPromptMigrationTest` (2)
  - KK-2: `EsgRaporYerlesikOzelSatirTest$Istem.secenekSerbestMetniIstemeGirer` (ESG), `TsrsAiIstemYerlesikOzelSatirTest.secenekSerbestMetniIstemeGirer` (TSRS)
  - KK-3: `EsgEfrReferencesTest` (5; 40 bölümde HTML yok, bölüm ve toplam bütçe aşılmaz, sıra, taslak/kendisi atlanır, etiket kapatılamaz), `EsgEfrPromptBuilderTest.referansIcerikAynenYazilir`
  - KK-5: `EsgEfrConsolidatePromptBuilderTest` (3 yeni + kuyruk testi güncellendi), `EsgEfrConsolidateServiceTest` (2 yeni; varsayılan senaryoda `maxWords` artık null değil, %80)
- Yetki testi: yeni ya da değişen uç yok; mevcut uçların yetki/IDOR davranışı değişmedi (birleştirme kaynakları hâlâ hedefin çocuklarından, referanslar aynı şirket/dönem sorgusundan).
- Gerçek LLM çağrısı yapılmadı.

## Sözleşmeden sapma
Yok. Uç, DTO ve hata kodu değişmedi. `AiStreamMeta`/`AiOutputReport` kayıtlarına bileşen eklendi; eski kurucular korundu.

## Açık noktalar
- **ESG seçmeli soruda serbest metin yok:** ESG veri girişi seçmeli soruyu yalnız seçenek listesiyle (FE `RHFAutocomplete`)
  alır; BE `EsgOrchestrator.enrichChoiceType` cevap metnini hiç kaydetmez, paydaş yazıcısı da seçmelide metin yazmaz.
  Yani ESG'de "Diğer" seçeneğine yazılan bir metin bugün DB'ye girmiyor; KK-2'nin ESG kısmı koruyucu (veri gelirse girer).
  Bankanın "ERTA" vakası büyük olasılıkla metin cevaptaydı ve büyük harf kuralıyla düştü. "Diğer" için metin girişi
  istenirse FE + BE özelliği olarak ayrı ele alınmalı (İş Analisti).
- **Migration numarası V54_1 (inceleme B-6 ile düzeltildi):** Flyway `out-of-order=true` ve
  `ignore-migration-patterns=*:missing` bütün dallarda açık (`application-default`/`-dev` properties, 2026-11-12'den
  beri). V54_1 her ortamda uygulanır; PCAF (V55–V70) önce çıksa da reddedilmez. Alt sürüm yalnız PCAF'ın ayırdığı
  numaralarla çakışmamak için seçildi. Önceki "prod'da kapalı, yeniden numaralanmalı" notu yanlıştı.
- **DB istemi hedefli `replace()`:** Admin tarafında V21_51 metni değiştirilmiş bir ortamda eşleşmeyen madde değişmez
  (müşteri düzenlemesi ezilmez); bu durumda migration sonundaki `DO` bloğu `RAISE NOTICE` ile loga yazar (B-11). Kritik kurallar (ad koruma, referans kuralı) kod kuyruğunda olduğundan etki sınırlı.
  Bankada `select instruction from esg_ai_report_language where language_type='ESG_EFR_PROMPT'` ile kontrol önerilir.
- **"Giriş ve bağlam" maddesi** (makro/küresel bağlam paragrafı) DB isteminde duruyor; çıktıyı uzatan diğer büyük
  etken bu. Kapsam dışı bırakıldı; KK-4 ölçümü sonrası değerlendirilebilir.
- TSRS'nin kendi `tsrs_ai_report_language` `ESG_EFR_PROMPT` kaydına dokunulmadı (TSRS'ye özel istek yok); TSRS yalnız ortak
  kod kuyruğundan etkilenir (ad koruma kuralı TSRS konu ve rapor istemlerine de girer).
- QA için: yerelde bir EFR bölümünde cevaba "ERTA" yazıp üretim; logda `TERM_MISSING` yoksa ve metinde ERTA varsa KK-1
  geçer. Birleştirmede logdaki `AI birleştirme kaynak örtüşmesi oran=` ve `AI çıktı kelime=` değerleri KK-5'in ölçüsü.
- Commit yapılmadı; dokümanlar güncellendi: `docs/ESG_EFR_CONSOLIDATE_API.md`, `AGENTS.md` (esg satırı), `.claude/rules/esg-tsrs.md`.

## İnceleme düzeltmeleri (07-inceleme.md, Backend + AI)

| # | Yapılan | Dosyalar |
|---|---|---|
| B-1 | Birleştirme hedefi: üst sınır = min(bölüm üst sınırı, kaynak×0,8), alt sınır = üst sınırın %60'ı; bölümün **alt** sınırı artık hiç kullanılmıyor (hedefi yükseltmez). Üst sınır 10 kelimenin altındaysa alt sınır yok (yalnız "en çok N"). Böylece aralık her zaman min < max (UZUN bölüm + 2×600 kelime: eskiden "960-960", şimdi "576-960"). Kuyruğa açık öncelik sırası: (1) tekrar eden bilgi bir kez, (2) taslaklardaki olgu/ad/sayı korunur, (3) hedef uzunluk; olgular hedefi aşmayı gerektiriyorsa olgular korunur. Sınır testleri: çok kısa kaynak (min null), bölüm kaynaktan büyük (576–960), küçük (KISA: 240–400), bölüm yok (96–160), `targetMinWords` için min < max taraması. | `EsgEfrConsolidatePromptBuilder` (`targetMinWords`, `TARGET_MIN_RATIO`, öncelik maddesi), `EsgEfrConsolidateService` (`sectionMaxWords`), testler |
| B-2 | "Her cümle verideki bir bilgiyi aktarmalıdır" kaldırıldı. Yeni: "Dolgu cümleleri ve genel geçer ifadeler yerine bilgi yoğun, açık ve somut cümleler kur; bağlam cümleleri kısa tutulur" (EN: "…; keep context sentences brief"). "Giriş ve bağlam" maddesi korunuyor ve artık çelişmiyor. Migration testi yeni metni, "Giriş ve bağlam"/"Opening and context" maddesinin durduğunu ve eski cümlenin olmadığını doğruluyor. | `V54_1…sql`, `V54_1EsgEfrPromptMigrationTest` |
| B-3 | Ad koruma kuralı kapsamla yazıldı. Üretimde "`<analiz_edilecek_veri>` içinde geçen … adlar korunur; yalnızca `<referans_icerikler>` içinde geçen adlar bu kuralın kapsamında değildir ve metne taşınmaz". Birleştirmede ayrı sabit: "`<birlestirilecek_metinler>` içinde geçen …; yalnızca referansta geçen adlar bu metne taşınmaz". Ortak kısım yalnız `TAIL_*_CAPS`. Birleştirme referans maddesi: referans bilgisi eklenmez, oradaki genel ifade/bağlam/yaklaşım yinelenmez; **taslaklardaki olgu, ad ve sayılar referansta geçse de korunur**. DB isteminde (V54_1) büyük harf maddesi "soru-cevap setlerinde geçen adlar" olarak daraltıldı. IK-4 ile uyumu İş Analisti teyit etmeli (aşağıda). | `EsgEfrPromptBuilder`, `EsgEfrConsolidatePromptBuilder`, `V54_1…sql`, testler |
| B-6 | Migration yorumu düzeltildi ("out-of-order her ortamda açık; alt sürüm yalnız V55–V70 ile çakışmamak için"). `docs/architecture/migrations.md` güncellendi. Rapordaki risk notu düzeltildi (yukarıda). | `V54_1…sql`, `docs/architecture/migrations.md` |
| B-7 | `TERM_MISSING` gürültüsü azaltıldı. Beklenmeyenler: Roma rakamı (`III`), kimyasal formül/birim (`CO2`, `CH4`), sayıdan sonra gelen ≤4 harflik birim (`5 TL`, `13.028 TON`; yıldan sonra gelen ad, ör. "2025 ERTA", beklenir), cevap kelimeleri (EVET/HAYIR/YOK/VAR/YES/NO/NONE), yerleşik kısaltmalar (GRI/ÇSY/ESG/IFRS/TSRS). Tamamı büyük harfle yazılmış cümle satırı atlanıyor (en az 6 büyük harfli parça ve harfli parçaların %60'ı). "ISO-14001" ile "ISO 14001" eşdeğer sayılıyor. | `AiPromptTerms`, `AiPromptTermsTest` |
| B-8 | Tablo kuralı sınırlandı: "tablo değerleri ve adları tek tek sayılmaz…; metinde anılan tablo hücresi adları ve terimleri hücrede yazıldığı gibi korunur" (EN eşdeğeri). | `EsgEfrPromptBuilder` |
| B-9 | Not netleştirildi (aşağıda). `TsrsReportService` yolu için test eklendi: kayıtlı etiket seçenek adıyla aynıysa (büyük/küçük harf duyarsız) tekrar yazılmaz, serbest metin "Diğer (ERTA)" olarak girer. | `TsrsRaporYerlesikOzelSatirTest` |
| B-10 | (a) HTML yalnız bütçe dolana kadar düz metne çevriliyor; adaylar ham içerikle sıralanıyor. (b) Üretim kurucusu da bölüm adını etkisizleştiriyor (`"` → `'`, `</` → `<\/`). | `EsgEfrReferences`, `EsgEfrPromptBuilder` |
| B-11 | Migration sonuna `DO` bloğu eklendi: kaldırılan ifadelerden biri hâlâ duruyorsa `RAISE NOTICE` yazıyor (migration'ı düşürmez). | `V54_1…sql` |

**Yapılmayanlar ve gerekçeleri:**
- B-4, B-5, B-12: BE-MAIL dalı (G-6), bu görevin kapsamı dışında. B-13: sustable-ai (G-4).
- B-7'deki "yalnız `TERM_MISSING` varsa INFO" önerisi uygulanmadı. Gürültü kaynakları yukarıdaki dışlamalarla azaldı.
  Kalan sinyal WARN'da kalırsa kök neden (ad kaybı) görünür kalır.
- B-3'teki "aynı adın hem taslakta hem referansta geçtiği" yerel LLM denemesi yapılmadı (gerçek LLM çağrısı yok). QA'ya not.
- B-9'daki "seçmeli sorularda etiketten farklı `answer` sayımı" bir DB sorgusu. Yerel/ön üretim veritabanına bağlanmadım
  (rol kuralı). Önerilen sorgu:
  `select count(*) from tsrs_answer_detail d join tsrs_question_detail qd on qd.id = d.question_detail_id join tsrs_question q on q.id = qd.question_id where q.question_type in ('SINGLE_CHOICE','MULTIPLE_CHOICE') and coalesce(d.is_deleted,false) = false and nullif(trim(d.answer),'') is not null;`
  (ESG eşdeğeri `esg_answer_detail`/`esg_question_detail`/`esg_question`; ESG'de metin kolonu `answers`). Sonuç 0 değilse etiketlerle elle karşılaştırılmalı.

**"Diğer (ERTA)" notu (B-9, netleştirme):**
- **ESG:** platform kaydı seçmeli soruda cevap metnini yazmaz (`EsgOrchestrator.enrichChoiceType`); paydaş yazıcısı da yazmaz.
  Bu yolda bugün veri yok. Değişiklik koruyucudur: ileride metin gelirse isteme girer.
- **TSRS:** `enrichMultipleType` FE'nin gönderdiği `value`'yu kaydeder. Seçmelide bu değer seçeneğin o anki etiketidir. Kayıtlı
  etiket, seçeneğin herhangi bir dildeki güncel adıyla (büyük/küçük harf duyarsız) aynıysa yalnız seçenek adı yazılır.
  Etiket sonradan referans veri migration'ıyla değiştiyse istemde "Yeni etiket (Eski etiket)" görünür. Bu bilinen sınırdır;
  model için zararsız bir ek bilgidir. Bankanın ERTA vakası bu yoldan gelmiş olamaz.
- "Diğer" için gerçek serbest metin girişi ayrı bir FE + BE özelliğidir. KK-2'nin "veri gelirse girer" niteliği
  `01-analiz.md`'ye İş Analisti tarafından not edilmeli.

**İş Analisti teyidi gereken nokta (B-3):** Birleştirmede "taslaktaki olgu, referansta geçse de korunur" önceliği seçildi.
IK-4'teki "diğer EFR bölümlerinde yazılmış bilgiyi tekrar etmez" ifadesi bununla birlikte "genel ifade ve bağlamı tekrar
etmez, olguları korur" olarak okunmalı.

**Doğrulama (düzeltme turu):**
- `mvn -o -q spotless:apply`, `mvn -o -q clean compile -DskipTests` → hatasız.
- `mvn -o test -Dtest='EsgEfrReferencesTest,EsgEfrPromptBuilderTest,AiPromptTermsTest,AiOutputValidatorTest,AiContentStreamClientTest,EsgEfrConsolidatePromptBuilderTest,EsgEfrConsolidateServiceTest,EsgEfrIstemTest,EsgRaporYerlesikOzelSatirTest*,TsrsAiIstemYerlesikOzelSatirTest,TsrsRaporYerlesikOzelSatirTest,AiPromptHtmlTextTest,AiTextOverlapTest,TsrsRaporIstemTest,AiClientMetricsTest,V54_1EsgEfrPromptMigrationTest'` → 135 test, 0 hata. Migration testi Testcontainers üzerinde düzenlenmiş V54_1 ile koştu; `DO` bloğu sorunsuz.
- Tam tur bu turda yeniden koşulmadı. Değişiklikler yalnız bu sınıflara ve testlerine dokunuyor; ilk turda tam tur 2.677/0 idi.


---

# Faz 2 — G-7 (madde 3) ve G-11 (madde 11)

Yazan: Backend Developer · Tarih: 2026-11-26 · Worktree: `sustable-backend/.claude/worktrees/tech-513` ·
Dal: `feature/TECH-513-vakifbank-gelistirmeler-2` (Faz 1 commit'i `7e325fa7` üstüne, commit yok).

## G-7 — Bölüm tablo sınırı ve boşluk kuralı (KK-6, KK-7)

- **Ortak ölçüm:** `AnswerHtml`'deki tablo sayımı `service/shared/HtmlTableLimits`'e çıkarıldı (kendi `tr`'leri,
  `colspan` toplamı, iç içe tablo ayrı). `AnswerHtml.MAX_ROWS/MAX_COLUMNS` artık bu sınıfın sabitleri (50 × 10);
  `AnswerHtml.normalize` davranışı aynı (`AnswerHtmlTest` 7/7).
- **ERR570** `SHARE_HOLDER_SECTION_TABLE_TOO_LARGE` (`{0}`=50, `{1}`=10; TR `\uXXXX`, `hata_kodlari.py kontrol` TAMAM).
  `ShareHolderSectionHtml.assertTableLimits` temiz HTML'i ölçer; ESG/TSRS `saveContent` önce sınırı (ERR570), sonra
  uzunluğu (ERR421) denetler (KK-7).
- **Boşluk kuralı:** `clean()` tablo içeren metni hücreler boş olsa da yapısıyla döndürür; `isEmpty()` artık
  "görünür metin ya da https görsel yok" kuralıdır. Dolu hücreli tablo içeriktir (tamamlanabilir), boş tablo boştur
  (`ERR420`). `saveContent`: boş tablo saklanır, durum `IN_PROGRESS`, `inputAt = null`. `prefill`: boş, uzun ya da tablo
  sınırını aşan şirket metni ön doldurulmaz (`null`). `ShareHolderSectionPrefillMigration` testi değişmeden geçti.
- **Aktarma ve Word (KK-6):** Tablolu paydaş metni `transferSection` ile şirket metnine aynen yazılıyor (ESG + TSRS
  entegrasyon testi). `HtmlToWordConverter` temizlenmiş bölüm tablosunu Word tablosu basıyor (birim testi). Kod
  değişikliği gerekmedi. Word çıktısının uçtan uca kontrolü QA'da.
- Doküman: §3'e tablo sınırı ve boş tablo kuralı, hata tablosuna `ERR570`.

## G-11 — Gönderim kopyası (KK-15, KK-16)

- **Migration** `common/V54_2__paydas_gonderim_kopyasi.sql` (sözleşmedeki gibi): `{esg,tsrs}_share_holder_submission`
  (JSONB `content`, `content_version`, `UNIQUE(share_holder_id, version_no) WHERE is_deleted=false`),
  `{esg,tsrs}_share_holder_submission_table` (JSONB `render`, `share_holder_table_id` FK'sız), `submission_untracked`
  kolonu + `completed OR withdraw_count > 0 OR complete_date IS NOT NULL` işaretlemesi. İdempotent (testte yeniden
  çalıştırıldı).
- **Yazma:** `{Esg,Tsrs}ShareHolderPublicOrchestrator.finalized` içinde `setCompleteDate(now)` ile `saveEntity` arasına tek
  satır `…SubmissionService.record(report, submittedBy, now)`; `withdraw` içinde `setWithdrawDate(now)` yanına tek satır
  `…SubmissionService.withdraw(report, withdrawnBy, now)`. Gövdeler yeniden düzenlenmedi (G-12 çakışması için; ek olarak
  yalnız bir `@Autowired` satırı). Kopya gönderimle aynı transaction'da; yazılamazsa gönderim geri alınır.
- **İçerik:** sorular `questionTransferService.getQuestions`, bölümler `sectionService.getSections`, tablolar
  `tableService.getTables` + her tablo için `render(report, id, false)`; aktarma alanları, `guidance`, `rows[].passive`
  atılır (`ShareHolderSubmissionContent` record'ları). `versionNo` = max + 1; `shareHolderType` gönderim anındaki tür.
- **Değişmezlik (KK-16):** Kopya kolonları `updatable = false` (geri çekme yalnız `withdrawn_at/by`'yi JPQL ile yazar);
  yazma/silme ucu yok. Testte entity üzerinden `content`/`versionNo` değiştirme denemesi DB'ye yansımıyor.
- **Okuma uçları** (sözleşme §1–§3, ESG `…/esg/share-holder`, TSRS `…/tsrs/share-holder/data`):
  `GET {id}/versions`, `GET {id}/versions/{versionId}`, `GET {id}/versions/{versionId}/table/{shareHolderTableId}/render`;
  `hasAccessCompany(#companyId) && READ_ROLES`, `@Transactional(readOnly = true)`. Liste projeksiyonla (içerik okunmaz).
  `current = report.completed && en yeni && withdrawnAt == null` (`ShareHolderSubmissionRules`).
- **IDOR:** Rapor `findByIdAndCompanyId` (ERR088/ERR501); sürüm `findByIdAndShareHolderId(versionId, report.id)`; render
  önce sürümün rapora aitliği, sonra `(submissionId, shareHolderTableId)` ile aranır; yoksa **ERR571**
  `SHARE_HOLDER_SUBMISSION_NOT_FOUND`.
- **Şirket silme:** `CompanyDeleteOrchestrator` ESG ve TSRS kopyalarını ve render'larını soft-delete eder.
- Doküman: değişiklik notu, yeni §23 (üç uç, alanlar, kurallar, hata kodları, UI notu, ölçüm), hata tablosuna `ERR571`;
  `docs/README.md` ve `AGENTS.md` domain haritası (esg + tsrs satırları) güncellendi.

### İç paydaş (INTERNAL) okuma yolu kararı

**Seçilen yol: paydaşın kendi satırları (`getQuestions`), aynalanan şirket cevabı değil.**

Doğrulanan davranış: İç paydaş kaydı hem birimin satırına (`*ShareHolderAnswerDetail`) hem şirketin cevabına
(`EsgAnswer`/`TsrsAnswer`) yazılıyor (`*ShareHolderBuiltinRows.write` → `mirrorToCompanyAnswers`). Form şirket cevabını
gösteriyor (`*ShareHolderPublicOrchestrator.getQuestions`, `internal` dalı). Şirketin sonradan yaptığı değişiklik birimin
satırına yalnız birim formu yeniden kaydederse geçiyor. `getQuestions` (şirket tarafı Sorular sekmesi) birimin satırlarını
okuyor.

Gerekçe:
1. KK-15'in amacı birimin **gönderdiği** değer. Birimin satırı, birimin kendi girip kaydettiği son değerdir. Şirket cevabı
   ise şirket kullanıcılarının da yazabildiği ortak kayıttır.
2. Ayırt edici durum: birim kaydeder (12), şirket gönderimden **önce** cevabı düzeltir (50), birim formu yenilemeden
   gönderir. Birim 12 görmüş ve göndermiştir. Form yolu kopyaya 50 yazardı; seçilen yol 12 saklar. Bu durum
   `ic_paydas_birimin_degeri` testinde (ESG + TSRS) sabitlendi; gönderimden sonraki değişiklik (99) de kopyayı etkilemiyor.
3. Kopya, "Güncel içerik"teki Sorular sekmesiyle aynı okuma yolunu ve DTO'yu kullanıyor. Gönderimden hemen sonra kopya
   ile güncel görünüm aynı; FE'de iki farklı anlam yok.

Sınır (Direktör/PY bilgisine): Birimin hiç kaydetmediği, formda yalnız şirketin önceden girdiği cevapla görünen soru
kopyada yer almaz (`getQuestions`'ın `inputAt`/snapshot süzgeci). TECH-509 kuralı gereği iç paydaşın zorunlu soru
sayacı şirket cevabını da saydığından, zorunlu bir soru birim dokunmadan şirket cevabıyla "cevaplı" sayılıp gönderilebilir
ve kopyada görünmez. Bu soruyu birim göndermiş sayılırsa (PY metnindeki "formda görünen cevap" yorumu), bu sorular için
şirket cevabından ek satır yazmak gerekir. Bu, sözleşme metnindeki "iç paydaşta değerler, gönderim anında formda görünen
cevaptır" cümlesinden bir yorum farkıdır. DTO biçimi değişmez, FE etkilenmez. Karar Direktör/PY'de; değişiklik yalnız
`*ShareHolderSubmissionService.record` içinde olur.

### Ölçüm — gönderim süresi

`EsgShareHolderSubmissionTimingTest` (`@Tag("performance")`; 25 tablo × 10 satır × 3 yıl, paydaş değerleri dolu,
yerel Testcontainers, 1 ısınma + 5 tur):

| Ölçüm | Turlar (ms) | Medyan |
|---|---|---|
| `/send` (kopya dahil) | 361, 364, 370, 404, 424 | **370 ms** |
| `record` (kopya: içerik + 25 render) | 304, 311, 319, 330, 361 | **319 ms** |
| Kopyasız gönderim (≈ fark) | — | **≈ 50 ms** |

Kopya gönderimi ≈ 7 kat uzatıyor; tablo başına ≈ 13 ms. 100 tabloluk bir raporda ≈ 1,3 s beklenir. Gönderim tek
istek, kullanıcı etkisi kabul edilebilir. Her gönderimde `INFO` log yazılıyor (`… paydaş gönderim kopyası: rapor= sürüm=
soru= bölüm= tablo= süre= ms`), bankada da ölçülebilir.

## Testler

| Sınıf | Kapsam | Sonuç |
|---|---|---|
| `ShareHolderSectionHtmlTest` | boş tablo taslağı, dolu tablo içerik, 50×10 sınır, 51 satır, 11 sütun, colspan, iç içe tablo, prefill | 50/50 |
| `{Esg,Tsrs}ShareHolderSectionControllerTest` `bolum_tablosu` | ERR570 (11 sütun, 51 satır, sınır > uzunluk), boş tablo `IN_PROGRESS` + `inputAt` null + ERR420, 50×10 dolu tablo tamamlanır | geçti |
| `{Esg,Tsrs}ShareHolderCompanyContentControllerTest` `tablolu_bolum_aktarilir` | tablo aktarmada şirket metninde aynen | geçti |
| `HtmlToWordConverterTest` `writesShareHolderSectionTable` | temiz bölüm tablosu → Word tablosu | geçti |
| `EsgShareHolderSubmissionIntegrationTest` / `TsrsShareHolderSubmissionIntegrationTest` (8 + 8) | gönder → içerik ve render (güncel render'la birebir); değişmezlik; INTERNAL birimin değeri; gönder → geri çek → gönder (iki sürüm, `withdrawn`, `current`); yeniden paylaşım; reddedilen gönderimde kopya yok; `untrackedSubmission` + migration yeniden çalıştırma; 403 / ERR088–ERR501 / ERR571 (başka raporun sürümü, sürümde olmayan tablo, olmayan sürüm); denetçi okur; yazma ucu yok; şirket silme | 16/16 |
| `EsgShareHolderSubmissionTimingTest` (`performance`, varsayılan turda dışarıda) | ölçüm | geçti |

Komutlar:
- `mvn -o -q -DskipTests compile` → hatasız; `mvn -o -q spotless:apply` uygulandı.
- G-7 hedefli: `mvn -o test -Dtest='ShareHolderSectionHtmlTest*,AnswerHtml*Test*,HtmlToWordConverterTest*,EsgShareHolderSectionControllerTest*,TsrsShareHolderSectionControllerTest*,EsgShareHolderCompanyContentControllerTest*,TsrsShareHolderCompanyContentControllerTest*,ShareHolderSectionPrefillMigrationIntegrationTest*'` → 208/0 (aktarma testine `flushAndClear` eklendikten sonra).
- G-11 hedefli: `mvn -o test -Dtest='EsgShareHolderSubmissionIntegrationTest*'` → 8/0; `…Tsrs…` → 8/0.
- Ölçüm: `mvn -o test -Dtest='EsgShareHolderSubmissionTimingTest*' -Dsurefire.excludedGroups=` → 1/0.
- Tam tur (ilk): `mvn -o test` → 2.710 test, 4 hata. Nedeni: `EsgShareHolderPublicOrchestratorTest` ve
  `EsgShareHolderPublicCompanyOrchestratorTest` (Mockito) yeni `esgShareHolderSubmissionService` alanının mock'unu
  tanımıyordu. İki sınıfa mock eklendi, `tamamlanir` testine `record(report, …, completeDate)` doğrulaması kondu
  (31/0).
- Tam tur (son): `mvn -o test` → **2.710 test, 0 hata, BUILD SUCCESS**.

## Değişen dosyalar (Faz 2)

Yeni: `service/shared/HtmlTableLimits`, `service/shareholder/submission/{ShareHolderSubmissionContent,ShareHolderSubmissionRules,ShareHolderSubmissionHeader}`,
`dto/shareholder/submission/{ShareHolderSubmissionListDto,ShareHolderSubmissionVersionDto,ShareHolderSubmissionContentDto}`,
`model/{esg,tsrs}/shareholder/*ShareHolderSubmission{,Table}`, `repository/{esg,tsrs}/shareholder/*ShareHolderSubmission{,Table}Repository`,
`service/{esg,tsrs}/shareholder/*ShareHolderSubmissionService`, `db/migration/common/V54_2__paydas_gonderim_kopyasi.sql`,
testler `{Esg,Tsrs}ShareHolderSubmissionIntegrationTest`, `EsgShareHolderSubmissionTimingTest`.

Değişen: `ExceptionConstants`, `exception{,_tr}.properties` (ERR570, ERR571), `AnswerHtml`, `ShareHolderSectionHtml`,
`{Esg,Tsrs}ShareHolderSectionService` (`saveContent`), `{Esg,Tsrs}ShareHolderPublicOrchestrator` (+1 alan, +2 satır),
`{Esg,Tsrs}ShareHolderContentOrchestrator`, `{Esg,Tsrs}ShareHolderDataController`, `{Esg,Tsrs}ShareHolder` (`submissionUntracked`,
`insertable/updatable = false`), `CompanyDeleteOrchestrator`, `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md`, `docs/README.md`,
`AGENTS.md`; testler `ShareHolderSectionHtmlTest`, `{Esg,Tsrs}ShareHolderSectionControllerTest`,
`{Esg,Tsrs}ShareHolderCompanyContentControllerTest`, `HtmlToWordConverterTest`,
`EsgShareHolderPublic{,Company}OrchestratorTest` (kopya servisi mock'u).

## Sözleşmeden sapma

Uç yolları, yetki, DTO alanları, hata kodları ve migration numarası sözleşmedeki gibi. İç paydaş okuma yolu sözleşme
cümlesinden sapmaydı (inceleme P-4); Direktör kabul etti, `01-analiz.md`'ye işlendi ve `04-gorev-dagilimi.md`
değişiklik kaydına not düşüldü.

## Açık noktalar

- **İç paydaş okuma yolu** (yukarıda): birimin hiç kaydetmediği, şirket cevabıyla görünen sorular kopyada yok.
- **TSRS paydaş raporları şirket silmede silinmiyor** (mevcut durum): `CompanyDeleteOrchestrator` `TsrsShareHolderService.deleteByCompanyId`'yi
  çağırmıyor. Yeni TSRS kopyaları silmede soft-delete ediliyor, ama raporun kendisi kalıyor. Kapsam dışı bırakıldı.
- **Saklama politikası yok:** Geri çek–gönder döngüleri kopya satırlarını artırır (KK'de yok, §Riskler).
- **Çift gönderim yarışı:** Aynı rapora eşzamanlı iki `/send` gelirse benzersiz indeks ikincisini 500 ile reddeder
  (gönderim geri alınır). Kullanıcıya özel hata kodu yok.
- **Yerelleştirme:** Kopyadaki başlıklar gönderim isteğinin dilinde donar (TR kullanıcı gönderdiyse EN görünümde de TR).
- `yetki-denetcisi` Direktör tarafından çalıştırılacak (üç yeni uç × 2).
- Birleştirme riski (G-12): `finalized`/`withdraw`'da yalnız tek satırlık çağrılar ve bir `@Autowired` alanı eklendi.

## İnceleme düzeltmeleri (Faz 2)

Dayanak: `07-inceleme.md` "Faz 2" (P-5, P-6, P-8, P-9) ve Direktör mesajı (2026-11-26).

- **P-5 — eşzamanlı `/send` 500 vermiyor (ESG + TSRS):** `finalized` ve `withdraw` metotlarının ilk satırı olarak tek
  çağrı eklendi: `…SubmissionService.lockForSubmit(report)` / `lockForWithdraw(report)`. Gövdeler yeniden düzenlenmedi.
  Kilit `select id from {esg,tsrs}_share_holder where id = ? for update` ile alınır, ardından entity veritabanından
  tazelenir (`refresh`). İkinci gönderim ilkinin commit'ini bekler, raporu tamamlanmış görür ve mevcut `ESG003`
  (`ESG_PUBLIC_ALREADY_COMPLETED`) ile döner. Eşzamanlı ikinci geri çekme, tazelenmiş durumla `ERR517` alır.
  - Not: `entityManager.refresh(entity, PESSIMISTIC_WRITE)` Hibernate 7.4'te bu entity'de (EAGER `shareHolderCompany`)
    `NullPointerException` (`EntityHolder.getEntityInitializer()`) verdi. Bu yüzden kilit yerel sorguyla alınıyor,
    `refresh` kilitsiz yapılıyor. Sonuç aynı: kilit commit'e kadar tutulur, `refresh` kilitten sonraki commit'lenmiş
    durumu okur.
  - Test: `eszamanli_gonderim_ve_geri_cekme` (ESG + TSRS). Eski (bayat) entity ile, DB'de başka bir isteğin
    commit'ini taklit eden güncellemeden sonra `finalized` → `ESG003` ve kopya yazılmıyor; `withdraw` → `ERR517`.
    Kilitsiz kodda bu test geçmez (bayat entity `completed = false` görür). Gerçek iki iş parçacıklı test, commit'li
    veri bırakıp diğer sınıfları bozacağı için yazılmadı.
- **P-8 — boş tablolu opsiyonel bölüm gönderimde `COMPLETED` olmuyor:** `{Esg,Tsrs}ShareHolderSectionService.completeInProgress`
  görünür içeriği olmayan (`ShareHolderSectionHtml.isEmpty`) bölümleri atlıyor, bunlar `IN_PROGRESS` kalıyor. Bu, metni
  boşaltılmış bölümün eski davranışını da düzeltiyor: önceden o da `COMPLETED` oluyordu. Test:
  `{Esg,Tsrs}ShareHolderSendRuleControllerTest.gonderimde_devam_eden_bolum_tamamlanir` genişletildi (boş tablolu
  opsiyonel "Su" bölümü gönderimden sonra `IN_PROGRESS`). Doküman §13'e "Gönderimde durumlar" ve "Eşzamanlı istek"
  notları eklendi.
- **P-6 — bilinen sınır (düzeltme yok):** Tablo render ucu, sürümün rapora aitliğini `findByIdAndShareHolderId` ile
  denetlerken sürümün bütün `CONTENT` JSONB'sini (sorular + bölümler) yükleyip ayrıştırır; her kart açılışında
  tekrarlanır. Soru cevaplarındaki gömülü (base64) görseller `AnswerHtml` uzunluk sınırına girmez, kopyaya olduğu gibi
  yazılır ve her yeniden gönderimde yeni sürümle çoğalır. Saklama ya da temizleme politikası yok. Gerekirse aitlik için
  `existsByIdAndShareHolderId` kullanılabilir ve gönderim log satırına kopya boyutu eklenebilir.
- **P-9 — bilinen sınır (düzeltme yok):** Kopyada `inputAt` yok. Paydaşın hiç dokunmadığı, şirket metniyle ön
  doldurulmuş bölüm (`NOT_STARTED`) kopyada paydaşın gönderdiği metin gibi görünür. `status` alanı (`NOT_STARTED`) bu
  ayrımı taşır; FE ve UI/UX gösterimi PY kararıdır.
- **P-4:** Kod değişmedi; karar kabul edildi, `04-gorev-dagilimi.md` değişiklik kaydına tek satır eklendi.

Değişen dosyalar (bu tur): `{Esg,Tsrs}ShareHolderSubmissionService` (`lockForSubmit`, `lockForWithdraw`),
`{Esg,Tsrs}ShareHolderPublicOrchestrator` (+2 satır), `{Esg,Tsrs}ShareHolderSectionService` (`completeInProgress`),
`docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md` (§13); testler `{Esg,Tsrs}ShareHolderSubmissionIntegrationTest`,
`{Esg,Tsrs}ShareHolderSendRuleControllerTest`.

Doğrulama:
- `mvn -o -q spotless:apply`, `mvn -o -q -DskipTests compile` → hatasız.
- Hedefli: `mvn -o test -Dtest='Esg/Tsrs ShareHolderSubmissionIntegrationTest*, …SendRuleControllerTest*, …WithdrawControllerTest*, …Public*Test*, …SectionControllerTest*, …CompanyContentControllerTest*'` → 292/0.
- Tam tur: `mvn -o test` → **2.712 test, 0 hata, BUILD SUCCESS** (2 yeni test).


## Geri bildirim turu (2026-11-27, Linear yorumu: Kübra Durapli)

Test ortamında (test.sustable.com) görülen madde 2-3 hatası: taslağa eklenen tablo, taslaklar birleştirilince
sonuçta yoktu.

- **Kök neden:** `EsgEfrConsolidateService` taslak HTML'ini `AiPromptHtmlText.toPlainText` ile düz metne
  çeviriyordu; tablo "a | b" satırlarına dönüşüp model tarafından düzyazıya katılıyordu. Model tablo üretmez.
- **Düzeltme:**
  - `AiPromptHtmlText.splitTables(html)` → `TableSplit(text, tables)`: üst düzey, görünür içerikli tablolar
    metinden ayrılır (iç içe tablo dıştakiyle gelir; Jsoup `prettyPrint(false)`).
  - `EsgEfrConsolidatePromptContext.Source` üçüncü alan `tables` (iki argümanlı kurucu korunur), `hasTables()`.
  - `EsgEfrConsolidatePromptBuilder`: tablolar `<metin>` içinde `<tablo>` bloğu olarak yalnız bilgi verir;
    hedef uzunluk yalnız metin kelimesinden hesaplanır; tablo varsa sistem istemine "tablolar altına ayrıca ve
    aynen eklenecek, yeniden yazma/tablo üretme" kuralı eklenir (TR/EN); `</tablo` kaçışı; `VERSION`
    `efr-consolidate-2026-11-27`.
  - Servis: yalnız tablodan oluşan taslak artık ERR522 (boş) sayılmaz.
  - Tablonun kendisi ön yüzde çıktının altına eklenir (`05-gelistirme-frontend.md`).
- **Testler:** `AiPromptHtmlTextTest` (+2), `EsgEfrConsolidatePromptBuilderTest` (+2, sürüm güncellendi),
  `EsgEfrConsolidateServiceTest` (+1) — 48/0.
- Madde 6 için backend değişmedi (ERR096 kuralı aynı; kısmi zorunlu engeli ön yüzde).
- **İnceleme düzeltmeleri (R-1, R-2, R-4):** tüm seçilen taslaklar yalnız tabloysa AI çağrılmaz (`Flux.empty()`);
  tablo kuralına "sayı/olgu/ad koruma kuralları `<tablo>` içeriğine uygulanmaz" istisnası; API dokümanı.
  Testler 50/0.
- **QA H-3:** tablo kuralı sistem isteminde önceki cümleye yapışıyordu (kuyruk satır sonuyla bitmiyor);
  kuraldan önce satır sonu eklendi, test güncellendi (50/0).

## Geri bildirim turu 2 (2026-11-27): zorunlu soruda kısmi kayıt

Kullanıcı kararı: paydaş soru formunda zorunlu sorunun alt satırlarından yalnız bazıları doldurulup
kaydedilebilmeli (ör. GRI 305-1 "b": yalnız CO2 ve CH4). Gönderim kuralı (`ERR096`) değişmedi.

### Yapılanlar

- **Kayıtta zorunluluk kalktı (ESG + TSRS, token ve şirket portalı):** `*ShareHolderBuiltinRows.validateMandatory`,
  `EsgFinarAnswerWriter.validateMandatory` ve yazıcılardaki satır başı boş değer kontrolleri silindi. `enforceMandatory`
  parametresi yalnız ölü dal kalacağı için kaldırıldı: `EsgFinarAnswerWriter.write(saveDto, detail)`,
  `TsrsCustomCategoryAnswerWriter.write(shareHolder, saveDto, detail)`, `*ShareHolderBuiltinRows.write(saveDto, detail[, clearedCustomIds])`.
  Koşullu göstergede koşul cevabı verilmeden de kayıt geçer (`ERR359` kayıtta üretilmez); bu durumda eskiden olduğu
  gibi "cevapsız" dalı çalışır: açıklama ve alt cevap tutulmaz. `ERR360` (Evet + boş açıklama) korunur.
- **Boş satır riski ve kararım:** kontrol kalkınca zorunlu soruda boş değerli satırlar kaydedilebilecekti. ESG
  `DETAIL_ANSWERED` herhangi bir paydaş cevap satırını, TSRS `a.answer is not null` satırını (`""` dahil) cevap sayıyor;
  yani tüm satırları boş gönderilen zorunlu soru gönderimde cevaplanmış sayılıp `ERR096`'yı atlatırdı. En dar düzeltme:
  yazıcılar **değeri boş satırı paydaş cevabına yazmıyor** (boşluk ölçütü eski zorunluluk kontrolüyle aynı:
  `StringUtils.isBlank(AnswerHtml.normalize(value))`); seçmeli sorunun seçenek satırı (değer taşımaz) her zaman yazılır.
  - Tablo yolu zaten aynı davranıyordu (`ShareHolderTableAnswers.merge` boş değeri satırdan çıkarır).
  - İç paydaş aynası (`mirrorToCompanyAnswers`) ve `clearedCustomIds` etkilenmedi: ayna istekteki satırların
    tamamını (boşlar dahil) eskisi gibi alır; filtre yalnız paydaş cevap entity'sine uygulanır.
  - `ShareHolderAnswerSnapshot` (`input_at`), ilerleme sayaçları ve aktarma (`ShareHolderAnswerTransfer`) boş satırı
    zaten yok sayıyordu; davranışları değişmez.
  - Yan etki: boş değerle yalnız birim seçilmiş satırın birimi saklanmaz (formda değer girilince yeniden seçilir).
    Zorunlu olmayan sorularda da boş satır artık yazılmıyor (tekdüzelik için; görünür etkisi yok).
- **Kullanılmayan sabitler:** `ExceptionConstants.ESG_SHARE_HOLDER_MANDATORY` (`ERR095`) ve
  `ESG_CONDITION_ANSWER_REQUIRED` (`ERR359`) artık kodda kullanılmıyor; numara yeniden kullanılmasın diye sabitler
  ve `exception*.properties` girdileri bırakıldı.
- **Dokümanlar (2026-11-27 notu):** `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md` (üst not, §11.1 zorunlu soru,
  hata tablosu notu, §13 boş satır), `docs/ESG_TSRS_CUSTOM_QUESTION_API.md` (paydaş zorunlu soru maddesi),
  `docs/ESG_CONDITIONAL_QUESTION_UI_API.md` (üst not, kayıt tablosu, kontrol listesi). Depo kuralı
  `.claude/rules/esg-tsrs.md` iki satırda güncellendi.

### Değişen dosyalar (worktree `sustable-backend/.claude/worktrees/tech-513`)

- `src/main/java/io/sustable/api/service/esg/shareholder/{EsgFinarAnswerWriter,EsgShareHolderBuiltinRows,EsgShareHolderPublicOrchestrator,EsgShareHolderPublicCompanyOrchestrator,EsgShareHolderTableAnswerService}.java`
- `src/main/java/io/sustable/api/service/tsrs/shareholder/{TsrsCustomCategoryAnswerWriter,TsrsShareHolderBuiltinRows,TsrsShareHolderPublicOrchestrator,TsrsShareHolderTableAnswerService}.java`
- Testler: `EsgFinarAnswerWriterTest`, `EsgShareHolderPublicControllerTest`, `EsgFinarConditionalQuestionIntegrationTest`,
  `TsrsConditionalQuestionIntegrationTest`, `EsgPaydasYerlesikOzelSatirControllerTest`, `TsrsPaydasYerlesikOzelSatirControllerTest`,
  `EsgShareHolderTableControllerTest`, `TsrsShareHolderTableControllerTest` (yalnız test adı).
  Yeni/değişen senaryolar: ESG ve TSRS `zorunlu_soruda_kismi_kayit` (yerleşik soru: yalnız boş satırlar kaydedilir ama
  yazılmaz, soru eksik kalır; yalnız yerleşik satırla kısmi kayıt geçer ve soru cevaplı sayılır), Finar/TSRS özel
  gösterge kısmi kayıt, boş cevaplı zorunlu soru kaydedilir + `/send` `ERR096`, koşul cevabısız kayıt + `/send` `ERR096`,
  iç paydaş aynasının boş satır dahil isteği alması.
- Doküman: `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md`, `docs/ESG_TSRS_CUSTOM_QUESTION_API.md`,
  `docs/ESG_CONDITIONAL_QUESTION_UI_API.md`, `.claude/rules/esg-tsrs.md`.

### Doğrulama

- `mvn -o -q -DskipTests compile` temiz; `mvn -o -q spotless:check` temiz.
- Değişen 8 test sınıfı: 191 test, 0 hata (ilk turda `TsrsConditionalQuestionIntegrationTest.aciklama_ile_kaydedilir`
  boş alt cevabın yazılmasını bekliyordu; yeni kurala göre güncellendi).
- `mvn -o test -Dtest='*ShareHolder*,*Paydas*,*Finar*,*Conditional*'`: 989 test, 0 hata, BUILD SUCCESS.

### Açık noktalar

- **TSRS seçmeli zorunlu soru (önceden var, değiştirmedim):** TSRS `DETAIL_ANSWERED` paydaş satırında
  `a.answer is not null` arıyor; TSRS seçmeli soruda paydaş seçenek satırı değer taşımadığı (`answer = null`) için dış
  paydaşın seçim yaptığı zorunlu seçmeli soru gönderimde eksik sayılıyor gibi görünüyor. ESG'de bu koşul yok. Bu işin
  kapsamı dışında; ayrıca doğrulanmalı.
- `<p></p>` gibi görünür içeriği olmayan zengin metin değeri boş sayılmaz (eski zorunluluk kontrolüyle aynı ölçüt);
  FE boş editörü böyle gönderiyorsa satır yazılır ve gönderimde cevap sayılır.
- Commit atılmadı.

### Direktör eki (Fable incelemesi sonrası, 2026-11-27)
- Boşluk ölçütü `AnswerHtml.isEmpty` oldu (yeni): null, görünmez karakter ve yalnız işaretleme (`<p></p>`) boş;
  görünür metin ya da kaynaklı görsel dolu. Bilinen HTML etiketleri çıkarıldıktan sonra `<` kalan değer
  (`<LOD`, `< 5`) düz metindir, boş sayılmaz (R2-1: Jsoup bunları etiket sanıp atıyordu → sessiz silme).
  Dört yazıcı ve koşul açıklaması (ERR360, R2-5) bu ölçütü kullanır. Yukarıdaki "`<p></p>` boş sayılmaz"
  açık noktası bununla kapandı.
- `AnswerHtmlTest` (+2 test). Paydaş turu `AnswerHtmlTest,*ShareHolder*,*Paydas*,*Finar*,*Conditional*`: 998/0.
