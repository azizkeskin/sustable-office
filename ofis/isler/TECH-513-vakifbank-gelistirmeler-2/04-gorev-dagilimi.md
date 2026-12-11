# 04 — Görev dağılımı: TECH-513 vakifbank-gelistirmeler-2 (Faz 1)

Yazan: IT Direktörü (Proje Yöneticisi yerine; Faz 1 kapsamı) · Tarih: 2026-11-26
Onay kapısı 1: kullanıcı 2026-11-26 "Onayla, başla" — Faz 0 + Faz 1. Faz 2 (3, 5, 8b, 11) bu dağılımda yok.

## Worktree ve dallar
| Kod | Depo | Worktree | Dal | Taban |
|---|---|---|---|---|
| BE | sustable-backend | `.claude/worktrees/tech-513` | `feature/TECH-513-vakifbank-gelistirmeler-2` | `develmaster` |
| BE-MAIL | sustable-backend | `.claude/worktrees/tech-513-mail` | `feature/TECH-513-vakifbank-mail` | `vakifbank` |
| AI | sustable-ai | `.claude/worktrees/tech-513` | `feature/TECH-513-vakifbank-gelistirmeler-2` | `master` |
| FE | sustable-frontend | `.claude/worktrees/tech-513` | `feature/TECH-513-vakifbank-gelistirmeler-2` | `develmaster` |

Plandan sapma (Direktör kararı): 7 ve 8'in altyapısı (property sınıfı, öncelik başlığı) da BE-MAIL dalına alındı;
şablonlar ve çağıranlar yalnız `vakifbank`'ta olduğu için iki dala bölmek sıralama bağımlılığı yaratırdı.
Genel dala taşınması ayrı bir iş olarak not edilir.

## Görevler
| Görev | Sahip | Madde | KK | Bağımlılık |
|---|---|---|---|---|
| G-1 | BE | 9 — girdi verisinin metne eksiksiz aktarımı | KK-1, KK-2 | — |
| G-2 | BE | 1 — istem küçültme (referans içerikler) ve uzun çıktı talimatı | KK-3, KK-4 | G-1 ile aynı dosyalar: aynı geliştirici, sırayla |
| G-3 | BE | 2 — taslak birleştirmede tekrar ayıklama | KK-5 | — |
| G-4 | AI | 1 — Vakıfbank LLM çıktı sınırı varsayılanı, parça logu | KK-4 | — |
| G-5 | FE | 6 — gönderim öncesi eksik/kaydedilmemiş pop-up'ı; 1 — ilk parçaya kadar "hazırlanıyor" | KK-9, KK-10 | — |
| G-6 | BE-MAIL | 4, 7, 8a — yetkili hitabı, iletişim listesi, yüksek öncelik | KK-11, KK-12, KK-13 | — |

### G-1 (9)
- `EsgEfrPromptBuilder` kuyruk talimatı ve DB istemi (`ESG_EFR_PROMPT`, yeni Flyway migration ile UPDATE): tamamı büyük
  harf kelime yasağına istisna — girdi verisinde geçen ad, kurum/proje/ürün adları ve kısaltmalar yazıldığı gibi korunur.
- Tablo kuralı: değerler tek tek sayılmasa da metin hücrelerindeki ad ve terimler korunur.
- DB istemindeki "referans içeriklerle aynı verileri tekrar etmemeli" maddesi: olgular bu bölümün konusuysa yine yazılır.
- `EsgAiOrchestrator` (ve TSRS ikizi `TsrsAiOrchestrator`): seçenekli sorularda seçenekle girilen serbest metin
  (`answerDetail.getAnswer()`) isteme eklenir. `findFirst` ile tek `EsgAnswer` alınmasının nedenini incele; meşru çoklu
  cevap varsa hepsi alınır, yoksa dokunulmaz ve gerekçe rapora yazılır.
- `AiOutputValidator`: `TERM_MISSING` (girdide geçen tamamı büyük harf/özel ad token'ları çıktıda yoksa), `NUMBER_MISSING`
  gibi yalnız WARN logu.
- Prompt `VERSION` artışı.

### G-2 (1)
- `<referans_icerikler>` ham HTML yerine düz metin (`AiPromptHtmlText`), bölüm başına ve toplam karakter bütçesiyle;
  aynı ana başlığın bölümleri öncelikli. Bütçe değerlerini gerekçesiyle rapora yaz.
- DB isteminde "derinlikli, kapsamlı ve ayrıntılı" ve zorunlu "stratejik kapanış" ifadeleri sadeleştirilir (dolgu yok,
  bilgi yoğun); kelime aralığı kuralı korunur.
- Önce/sonra istem boyutunu (karakter) aynı fikstürle ölç ve rapora yaz (KK-3; KK-4'ün yerel kısmı).

### G-3 (2)
- `EsgEfrConsolidatePromptBuilder`: hedef uzunluk (toplam kaynak kelimesinin en çok %80'i; bölümün `contentSize`'ı
  varsa o), "aynı olguyu anlatan cümleler tek cümlede birleştirilir" kuralı; diğer EFR bölümleri düz metin referans
  olarak (G-2'nin bütçesiyle) eklenip "bu bölümlerde yazılanı tekrar etme" talimatı; `VERSION` artışı.
- KK-5 notu: çıktı akışla (SSE) kullanıcıya gittiği için akış sonrası yeniden deneme bu fazda yapılmaz; örtüşme oranı
  WARN logunda kalır. Yeniden deneme FE desteği ister, Faz 2'ye not.

### G-4 (1, sustable-ai)
- `VakifbankLlmConfig`: `maxTokens` için makul varsayılan (`VAKIFBANK_LLM_MAX_TOKENS`), EFR'nin en uzun bölüm hedefini
  kesmeyecek şekilde; değeri gerekçelendir.
- `AiContentService` akış parçası logu INFO → DEBUG.
- `VAKIFBANK_LLM_STREAM_USAGE` açıklamasını belgele (bankadan ölçüm için).

### G-5 (6 ve 1, frontend esg)
- "Rapor Gönderin": sorular + bölümler + tablolar için zorunlu ve opsiyonel eksikler ile kaydedilmemiş bölüm/tablolar tek
  pop-up'ta başlıklarıyla (sorularda kategori başlığı + soru adı). Zorunlu eksik varken Gönder kapalı ve `/send`
  çağrılmaz; yalnız opsiyonel/kaydedilmemiş varsa "Yine de gönder". Eksik yoksa mevcut onay penceresi. BE değişmez.
- EFR metin üretiminde ilk akış parçası gelene kadar "hazırlanıyor" durumu.

### G-6 (4, 7, 8a — vakifbank dalı)
- 4: `share-holder-authorised*.html` (3 şablon) "Değerli Müdürümüz," → "Değerli Yöneticimiz,"; testler.
- 7: `@ConfigurationProperties(prefix = "sustable.mail.share-holder")` `contacts[i].name/email`; varsayılan boş,
  env ile beslenir. İç paydaş davet/hatırlatma (2) ve yetkili davet/hatırlatma/tamamlanma (3) şablonlarında liste
  (mailto); boşsa blok gizli. Vakıfbank değerleri, dalın dağıtım yapılandırmasında (helm values / env örneği) tanımlanır:
  Elif Güner – Elif.GUNER@vakifbank.com.tr; Hatice Kübra Tekatlı – HaticeKubra.TEKATLI@vakifbank.com.tr;
  Kaan Efe Kara – KaanEfe.KARA@vakifbank.com.tr.
- 8a: aynı beş e-posta türü `X-Priority: 1`, `Importance: High`, `X-MSMail-Priority: High` ile gider; diğer e-postalar değişmez.

## API sözleşmesi
Faz 1'de yeni ya da değişen uç yok. G-5 mevcut public paydaş uçlarını (`questions`, `sections`, `tables`, `send`) kullanır.

---

# Faz 2 — Madde 3, 5, 11

Yazan: Proje Yöneticisi · Tarih: 2026-11-26 · Dayanak: `01-analiz.md` (IK-5, IK-8, IK-9; KK-6, 7, 8, 14, 15, 16;
§Kararlar), `03-tasarim.md` (A, B, C), Faz 1 raporları (`05-*`), `07-inceleme.md`.
Kullanıcı: "Faz 2'ye başla" (2026-11-26). Madde 8b banka cevabını beklediği için yok.

## Direktör kararları (03-tasarim açık soruları)
- **S-1:** Rapor detayında varsayılan "Güncel içerik"; sürümler seçiciden açılır.
- **S-2:** "Değişti" / "Şirket cevabı farklı" çipi kapsam dışı. `differsFromCurrent` alanı yok.
- **S-3:** Yetkilinin kişisel token'ı, birim token kullanıcısıyla aynı yetkidedir: kaydet, gönder, geri çek. Ek kısıt
  yok. Tamamlanma mailinin giriş cümlesi kullanıcıya soruluyor. Buton ve `formUrl` her durumda üretilir.
- **S-5 (PY kararı):** Sürüm içeriği tek istekte gelir: sorular, bölümler ve tablo üst bilgileri. Tablo render'ı
  ayrı uçtan, kart açılınca istenir (bugünkü tembel render ile aynı). Gerekçe: render'lar raporun en büyük parçası.
  Bir raporda onlarca tablo olabilir, her biri 50×10 hücre ve dönem sütunları taşır. Tek istekte birkaç MB eder.
  Kapanan kartlar için boşuna taşınır.

## Worktree ve dallar (Faz 1'in üstüne, yeni commit'ler)
| Kod | Depo | Worktree | Dal | Taban |
|---|---|---|---|---|
| BE | sustable-backend | `.claude/worktrees/tech-513` | `feature/TECH-513-vakifbank-gelistirmeler-2` | Faz 1 commit'i `7e325fa7` |
| BE-MAIL | sustable-backend | `.claude/worktrees/tech-513-mail` | `feature/TECH-513-vakifbank-mail` | Faz 1 commit'i `da1224ee` (`vakifbank` tabanlı) |
| FE | sustable-frontend | `.claude/worktrees/tech-513` | `feature/TECH-513-vakifbank-gelistirmeler-2` | Faz 1 commit'i `a19c30438` |

sustable-ai ve admin paneli Faz 2'de değişmez.

## Görevler
| Görev | Ajan | Kod | Madde | KK | Bağımlılık | Sıra |
|---|---|---|---|---|---|---|
| G-7 | backend-developer | BE | 3 — bölüm tablo sınırı, boş tablo taslağı, "dolu tablo içeriktir" kuralı | KK-6, KK-7 | — | 1 (BE'de önce) |
| G-8 | frontend-developer | FE | 3 — portal bölüm editörü Quill → TipTap | KK-6, KK-7, KK-8 | Hata kodu sözleşmesi (aşağıda, sabit) | 1 |
| G-9 | frontend-developer | FE | 11 — rapor detayında sürüm şeridi ve kopya kipi (ESG + TSRS) | KK-15, KK-16 | §API sözleşmesi (sabit); uçtan uca deneme G-11'den sonra | 2 |
| G-10 | frontend-developer | FE | 3 — şirket EFR kart editörünün (Quill) aktarılan tabloyu koruyup korumadığının doğrulanması | KK-6 | G-7 (yerel BE) | 1 (FE'de önce; kapsamı belirler) |
| G-11 | backend-developer | BE | 11 — gönderim kopyası: tablolar, yazma, geri çekme, okuma uçları (ESG + TSRS) | KK-15, KK-16 | G-7 (aynı dosyalar: `ExceptionConstants`, `exception*.properties`, API dokümanı) | 2 |
| G-12 | backend-developer | BE-MAIL | 5 — hesapsız yetkiliye kişisel token, tamamlanma mailine buton | KK-14 | — | 1 (paralel) |
| G-13 (koşullu) | frontend-developer | FE | 3 — EFR kart editörünün TipTap'e taşınması | KK-6 | G-10 "tablo düşüyor" derse; önce UI/UX tasarımı ve kullanıcı onayı | — |

### Paralel çalışma
- **Hemen, paralel:** BE (G-7 → G-11, tek backend-developer, sırayla) · BE-MAIL (G-12, ayrı backend-developer) ·
  FE (G-10 → G-8 → G-9).
- Sözleşme sabit olduğu için G-9, G-11'i beklemeden başlar. Gerçek uçla deneme ve QA, G-11 bittikten sonra yapılır.
- **Aynı dosyaya iki geliştirici dokunmaz:**
  - G-7 ve G-11 aynı dosyalara dokunur: `ExceptionConstants`, `exception{,_tr}.properties`,
    `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md`. Bu yüzden aynı ajan sırayla yapar.
  - G-12 ayrı dalda ve ayrı worktree'de.
  - FE'de G-8 ve G-9'un dosya kümeleri ayrıktır (aşağıda). Direktör isterse iki FE ajanını aynı worktree'de paralel
    çalıştırabilir. Önerilen yol yine de tek ajanın sırayla yapmasıdır, çünkü worktree ve git indeksi ortak.
- **Raporlar:** Faz 1 raporları korunur. Faz 2 raporları `05-gelistirme-backend-faz2.md`,
  `05-gelistirme-backend-mail-faz2.md` ve `05-gelistirme-frontend-faz2.md` dosyalarına yazılır.

---

### G-7 — Bölüm tablo sınırı ve boşluk kuralı (BE, madde 3)
Dosyalar:
- `service/shareholder/section/ShareHolderSectionHtml.java` (ortak)
- `service/{esg,tsrs}/shareholder/{Esg,Tsrs}ShareHolderSectionService.java` (`saveContent`)
- `ExceptionConstants`, `exception.properties`, `exception_tr.properties`
- `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md` (bölüm kaydının hata tablosu)
- Testler

1. **Tablo sınırı:** Kayıtta temiz HTML'deki her `table` en fazla 50 satır ve 10 sütun olabilir. Ölçüm
   `AnswerHtml.normalize` ile aynıdır: tablonun kendi `tr`'leri sayılır, `colspan` sütuna eklenir, iç içe tablo
   ayrıca ölçülür. Sayım kodu kopyalanmaz. `AnswerHtml`'deki sayım, ortak bir yardımcıya (ör. `HtmlTableLimits`)
   çıkarılır ve iki sınıf onu kullanır. Sınır sabitleri `AnswerHtml.MAX_ROWS` / `MAX_COLUMNS` ile aynıdır.
   Aşılırsa yeni kod döner:
   - **`ERR570` `SHARE_HOLDER_SECTION_TABLE_TOO_LARGE`**, parametreler `{0}` = 50 (satır), `{1}` = 10 (sütun).
   - TR: "Rapor bölümündeki bir tablo en fazla {0} satır ve {1} sütun olabilir." (`\uXXXX` kaçışlı)
   - EN: "A table in a report section can have at most {0} rows and {1} columns."
   - ERR570 bütün dallarda boş: develmaster, pcaf, tpao ve diğer dallarda ERR569'a kadar kullanılmış.
   - Sıra: önce sınır (`ERR570`), sonra uzunluk (`ERR421`).
2. **"Dolu hücreli tablo içeriktir":** Bugünkü `hasVisibleContent` hücre yazısını (`wholeText`) zaten sayıyor. Bu
   kural testle sabitlenir:
   - Yalnız dolu hücreli tablo içeren bölüm `isEmpty = false` olur ve tamamlanabilir (`ERR420` dönmez).
   - Hücreleri boş tablo `isEmpty = true` olur ve `ERR420` döner.
3. **Boş tablo taslak olarak saklanır (tasarım B, "Kaydet engellenmez"):** Bugün `clean()` görünür metni olmayan
   HTML için `null` döndüğünden, boş tablo kaydedilince içerik siliniyor. Kural şöyle değişir:
   - `clean()` içinde `table` varsa yapı korunur ve HTML döner.
   - `isEmpty()` artık `clean() == null` değil, görünür içerik kuralıdır: görünür metin ya da http(s) görsel.
   - `saveContent`: boş tablo içeren içerik saklanır, durum `IN_PROGRESS` olur, `inputAt = null` kalır (aktarılacak
     bir şey yok).
   - `prefill`: Tablo sınırını aşan şirket metni ön doldurulmaz ve `null` döner. Bu, `MAX_LENGTH` kuralının
     eşidir. Bölüm ön doldurma migration'ı (`ShareHolderSectionPrefillMigration`) etkilenmez, çünkü yalnız
     `isEmpty` kullanır. Bunu testle doğrula.
4. **Aktarma ve Word:** Aktarma HTML'i aynen `EsgAiEfrContent`'e ve TSRS karşılığına yazar. Bunu bir testle
   sabitle: tablo, aktarmadan sonra şirket içeriğinde `<table>` olarak durmalı.
   - `HtmlToWordConverter`'ın bölüm tablosunu Word tablosu bastığını bir birim testiyle doğrula. Kod değişikliği
     beklenmiyor.
   - Word çıktısını uçtan uca QA doğrular (KK-6).
5. **Dokümantasyon:** `ESG_TSRS_SHARE_HOLDER_CONTENT_API.md`'de bölüm kaydı (`PUT …/section/{id}`) hata tablosuna
   `ERR570` eklenir, boş tablo davranışı yazılır.

### G-8 — Portal bölüm editörü TipTap (FE, madde 3)
Uygulama `platform/esg`. Tasarım `03-tasarim.md` §B'dir; ayrıntı orada, burada yalnız sınırlar var.

Dosya kümesi:
- `components/answer-editor/`: yeni RHF'siz kardeş `AnswerRichTextEditor` (`value` / `onChange`) ve `index.ts`
  export'u. `AnswerEditor` ayarları değişmez, ortak kaynaktan beslenir.
- `views/sholder/sections/section-row.tsx`, `sections-panel.tsx`, varsa `section-utils.ts`.
  - Faz 1'in `onUnsavedChange` sözleşmesi korunur.
  - `sectionErrorMessage`'e `ERR570` → `portal.sections.errors.tableLimit` eklenir.
- `app/locales/{tr,en}/sholder/portal/index.ts`: `portal.sections.*` altında `emptyTableHint`, `emptyHint`,
  `emptyHintText`, `errors.empty`, `errors.tableLimit`.
- Testler: `specs/sholder-sections.spec.tsx` ve gerekirse editör spec'i.

Kurallar:
- **Bayrak:** `answerTable` (`useFeatures`). Analizdeki varsayım geçerli: GRI Ek Sorular ile aynı bayrak.
- **Taslak (KK-8):** Yalnız kullanıcı düzenlemesi taslak sayılır. `quillToTiptap` dönüşümü ve normalleştirme
  taslak sayılmaz: Kaydet pasif kalır, kaydedilmemiş listesinde görünmez.
- **Boşluk kuralı FE'de de G-7 ile aynıdır:** dolu hücreli tablo içerik, boş tablo boş.
- ESG ve TSRS portalı (token ve şirket portalı) aynı bileşeni kullanır. İkisi de testte denenir.

### G-9 — Sürüm şeridi ve kopya kipi (FE, madde 11)
Tasarım `03-tasarim.md` §A'dır. Sözleşme aşağıdaki §API sözleşmesidir.

Dosya kümesi:
- `services/share-holder-content/`: yeni `versions.ts` (liste, içerik ve tablo render sorguları; kök
  `sholderReportBase`), `types.ts` ve `paths.ts` eklemeleri.
- `components/share-holder/report-detail/`:
  - Yeni `version-strip.tsx` ve menüsü.
  - `report-detail-tabs.tsx`: `?version=` parametresi, sekme birleşimi.
  - `questions-content.tsx`, `sections-content.tsx`, `tables-content.tsx`, `content-heading.tsx`: kopya kipi.
- `app/locales/{tr,en}/esg/template.ts`: `template.report.versions.*` ve
  `template.report.content.internalAnswersWithVersions`.
- Testler: yeni `specs/share-holder-report-versions.spec.tsx`.

Kurallar:
- **"Geçerli" çipi sunucudaki `current` alanından çizilir.** Tasarımdaki türetme kuralının ("en yeni ve geri
  çekilmemiş") sunucu karşılığıdır. Ek olarak, rapor yeniden paylaşılıp tamamlanmamış hâle döndüyse `current`
  false olur (aşağıda).
- **"İlk gönderim" çipi:** `versionNo == 1 && !untrackedSubmission`.
- **Hatalar:**
  - `ERR571` ya da sayı olmayan `?version` gelirse sessizce "Güncel içerik"e düşülür ve parametre silinir.
  - 403 gelirse `forbidden` metni gösterilir.
- **İç paydaş:** Tür, içerikteki `shareHolderType`'tan okunur. Gönderim varsa `internalAnswersWithVersions` metni
  kullanılır.
- Sürüm listesi isteği sekmelerin `ready` koşulunu beklemez.

### G-10 — EFR kart editöründe aktarılan tablo (FE doğrulama, madde 3; Kararlar §3)
- **Neden:** Şirketin EFR kartı `@sustable/mindash/editor` `Editor`'ünü kullanıyor (react-quill 2 / Quill 1).
  Quill 1'de tablo modülü yok. Kodu okuyarak beklenen sonuç: tablo, açılışta satırlara düzleşir.
- **Adımlar:** Yerelde (`lokal-e2e`), G-7 dalı ile:
  1. Paydaş bölümüne tablo girilir ve şirkete aktarılır.
  2. ESG ve TSRS'de AI EFR kartı açılır. Görünüm kontrol edilir.
  3. Hiç dokunmadan sayfa yenilenir. Kaydetme olmadan içerik değişiyor mu, bakılır (`onChange` `source`).
  4. Bir kelime değiştirilip kaydedilir. `GET` içeriğinde `<table>` duruyor mu, bakılır.
  5. Word çıktısı alınır.
- **Çıktı:** `05-gelistirme-frontend-faz2.md` içinde "korunuyor / görünümde düşüyor / kayıtta düşüyor" sonucu ve
  kanıt.
- **Koşullu iş:** Kayıtta düşüyorsa G-13 açılır. G-13 için önce UI/UX tasarımı gerekir (`03-tasarim.md` §B "EFR
  kart editörü": araç çubuğu farklı) ve Direktör/kullanıcı onayı gerekir. Bu dağılımda G-13'ün API etkisi yoktur.
- **Ara önlem (kod yok):** Düşüyorsa QA ve kullanıcıya bilgi verilir. Tablo, aktarılmış hâliyle Word'e basılır;
  kartta düzenlenip kaydedilirse kaybolur.

### G-11 — Gönderim kopyası (BE, madde 11)
Ayrıntı §API sözleşmesi ve §Veri modelindedir.

Yeni sınıflar (öneri):
- Ortak, `service/shareholder/submission/`:
  - Kopya içeriği record'ları ve DTO'lar.
  - `ShareHolderSubmissionRules`: `current` ve sürüm numarası kuralı.
- Domain ikizleri:
  - `service/esg/shareholder/EsgShareHolderSubmissionService`
  - `service/tsrs/shareholder/TsrsShareHolderSubmissionService`
  - Entity'ler: `model/{esg,tsrs}/shareholder/*Submission{,Table}`
  - Repository'ler

Değişen dosyalar:
- `{Esg,Tsrs}ShareHolderPublicOrchestrator`:
  - `finalized(report, submittedBy)`: kopya yazılır.
  - `withdraw(report, withdrawnBy)`: açık sürüm kapatılır.
  - Bu iki metot token ve platform (şirket portalı) yollarının ortak noktasıdır. Başka yere yazılmaz.
- `{Esg,Tsrs}ShareHolderContentOrchestrator`: okuma metotları.
- `{Esg,Tsrs}ShareHolderDataController`: 3'er uç.
- `{Esg,Tsrs}ShareHolder` entity'si: yeni `submissionUntracked` alanı.
- Migration, `ExceptionConstants` (`ERR571`), `exception*.properties`.
- `docs/ESG_TSRS_SHARE_HOLDER_CONTENT_API.md` yeni §23.
- `AGENTS.md` domain haritasında esg ve tsrs satırları.
- `CompanyDeleteOrchestrator` ya da ilgili `deleteByCompanyId`: yeni tablolar şirket silmede soft-delete edilir.
  Mevcut desene bak.

Kopyanın yazılması (`finalized`):
- **An:** Zorunluluk denetimleri ve `completeInProgress` çağrılarından sonra, `setCompleted(true)` /
  `setCompleteDate(now)` ile aynı işlemde (transaction). Kopya yazılamazsa gönderim de geri alınır (KK-16
  bütünlüğü).
  - Çağrı, `esgShareHolder.setCompleteDate(now);` ile `esgShareHolderService.saveEntity(...)` arasına tek satır
    olarak konur: `submissionService.record(report, submittedBy, now)`.
  - Neden bu yer: `vakifbank` dalında `saveEntity`'den hemen sonra `bankMail` satırları var. Bu yer, birleştirme
    çakışmasını en aza indirir.
- **İçerik:** Kopya, şirket tarafının bugünkü salt okunur okumalarıyla üretilir. Ayrı bir okuma mantığı yazılmaz.
  - **Sorular:** `questionTransferService.getQuestions(report)`. Aktarma alanları atılır: `transferState`,
    `transferredAt`, `inputAt`, `invalidReason`, `rows[].passive`.
    - **İç paydaşta doğrula:** Değerler, gönderim anında birimin formunda görünen cevap, yani şirket cevabı
      olmalıdır (KK-15).
    - `getQuestions` INTERNAL için şirket cevabını göstermiyorsa ya da `inputAt` / `snapshot` süzgeci formda
      görünen cevaplı soruları düşürüyorsa, INTERNAL kopyası formun okuma yolundan alınır
      (`EsgFinarPublicDtoAssembler` INTERNAL varyantı, `EsgShareHolderBuiltinRows`).
    - Seçilen yol rapora gerekçesiyle yazılır.
  - **Bölümler:** `sectionService.getSections(report)`. `guidance`, `transferState`, `transferredAt` ve `inputAt`
    atılır. `status` metin olarak saklanır (`NOT_STARTED|IN_PROGRESS|COMPLETED`; ESG ve TSRS enum adları aynı).
  - **Tablolar:**
    - Üst bilgi `tableService.getTables(report)`'tan alınır; `guidance` ve aktarma alanları atılır.
    - Raporun **her** tablosu için `tableService.render(report, id, false)` çağrılır. Bu, şirket görünümü
      render'ıdır ve bugünkü `…/table/{id}/render` ile aynıdır.
    - Render çıktısı ayrı satıra yazılır (`*_SUBMISSION_TABLE`).
- **Üst bilgi:**
  - `versionNo` = raporun en büyük `versionNo`'su + 1. İlk kopya 1'dir; kopyasız eski gönderimler sayılmaz.
  - `submittedAt` = `now`, yani `completeDate` ile aynı an.
  - `submittedBy` = `finalized`'a gelen metin (gönderim mailindeki "gönderen").
  - `shareHolderType` = gönderim anındaki tür.
  - `companyId` = raporun şirketi.
- **Değişmezlik (KK-16):**
  - `CONTENT` ve `RENDER` kolonları entity'de `updatable = false`.
  - Kopya ile ilgili yazma ya da silme ucu yok.
  - Sonradan değişebilen tek alanlar `WITHDRAWN_AT` ve `WITHDRAWN_BY`.
  - Testle sabitle: kopya yazıldıktan sonra paydaş cevabı, bölüm, tablo ya da şirket cevabı değişse de içerik ve
    render aynı kalır.

Geri çekme (`withdraw`):
- Raporun `withdrawnAt IS NULL` olan en yeni kopyası, `withdrawnAt = now` ve `withdrawnBy` ile kapatılır.
- Çağrı `esgShareHolder.setWithdrawDate(now);` satırının yanına tek satır olarak konur.
- Kopya yoksa (kopyasız eski gönderimin geri çekilmesi) hiçbir şey yapılmaz.

Yeniden paylaşım:
- `shareReports`, tamamlanmış raporu `completed = false` yapar. Bu yolda kopyaya **dokunulmaz** (`shareReports`
  değişmez).
- Sonuç: Sürüm "geri çekildi" görünmez. `current` = false olur, çünkü rapor artık tamamlanmamış.

`current` kuralı:
- `current = report.completed && kopya en yeni versionNo && withdrawnAt == null`.

`untrackedSubmission` kuralı:
- Migration anında kopyası olmayan bir gönderimi olmuş raporlar işaretlenir. Bayrak yalnız migration'da yazılır,
  kod onu bir daha değiştirmez.
- İşaretleme ölçütü: `completed = true OR withdraw_count > 0 OR complete_date IS NOT NULL`. Geri çekme
  `complete_date`'i sildiği için `withdraw_count` da gerekir.
- Bu tahmin değil, kesin bilgidir: bu özellikten sonraki her gönderimin kopyası olur. Sayı karşılaştırmaya gerek
  kalmaz.
- Yanıttaki `untrackedSubmission` = `{ESG,TSRS}_SHARE_HOLDER.SUBMISSION_UNTRACKED`.

Doğrulama:
- `mvn -o test -Dtest=…` (birim + `AbstractIntegrationTest` MockMvc). En az şu senaryolar:
  - Gönder → içerik (KK-15).
  - INTERNAL: birim kaydeder, gönderir; şirket cevabı değiştirir; kopyada birimin değeri görünür (KK-15).
  - Gönder → geri çek → gönder: iki sürüm, ilki `withdrawn` (KK-15).
  - Başka şirketin `companyId` / `shareHolderId` / `versionId` kombinasyonları → `ERR088` / `ERR501` / `ERR571`
    ya da 403 (KK-16).
  - `ROLE_AUDITOR_COMPANY` okur.
  - Değişmezlik.
- Ölçüm: 20+ tablolu bir raporda `finalized` süresi önce ve sonra ölçülür ve rapora yazılır.
- Bittiğinde `yetki-denetcisi` çalıştırılır (yeni uçlar, IDOR).

### G-12 — Hesapsız yetkiliye kişisel token (BE-MAIL, madde 5)
Bugünkü durum, kodu okuyarak:
- Yetkili = paydaş şirketinin `EMAIL`'i (`AUTHORISED_PERSON` adı).
- `authorisedPersonMail` yalnız yetkili birim token kullanıcısıysa ya da platform kullanıcısıysa link verir.
  Değilse `hideFormLink = true` olur.
- Tamamlanma maili (`sendShareHolderAuthorisedCompleted(email, period)`) hiç link taşımıyor.
- Token, `SecureUtil.encryptShareHolderKey(reportId, accessKey, userId)` ile kurulur. `resolveToken` raporun
  paydaş şirketi ve şirketi ile token satırının eşleşmesini denetler. Bu yüzden link yalnız o birimin raporunu
  açar (KK-14 "başka birim").

**Şema değişikliği gerekiyor.** Analiz "beklenmiyor" diyordu; incelemede gerektiği görüldü. Bayraksız sıradan bir
token satırı açılırsa:
1. Yetkili değiştiğinde eski satır sıradan personel gibi kalır, eski yetkilinin linki çalışmaya devam eder
   (güvenlik).
2. Satır personel listesinde görünür.
3. "Birimde kullanıcı var mı" denetimi (`ESG_SHARE_HOLDER_USER_NOT_FOUND`) ve `resolveRecipient`'ın "başka alıcı
   var mı" kararı bozulur.

Kurallar (ESG ve TSRS ikizleri):
1. **Migration (yalnız bu dal):** `db/migration/vakifbank/V54_0_2__yetkili_token_kullanicisi.sql`.
   - `esg_internal_share_holder_user` ve `tsrs_internal_share_holder_user` tablolarına
     `authorised_person BOOLEAN NOT NULL DEFAULT FALSE` eklenir.
   - `vakifbank` klasörü bu dalın `default`, `dev` ve `test` profillerinde Flyway konumunda.
   - `V54_0_2` hiçbir dalda yok (`V54_0_1`'den sonra, `V54_1`'den önce; out-of-order açık).
   - Entity'ye `authorisedPerson` alanı eklenir.
2. **Yetkili erişimini çözme:** Ortak bir yardımcı yazılır, ör. `{Esg,Tsrs}AuthorisedPersonAccess.resolve(report)`.
   Hem şirket orkestratörü (davet, hatırlatma) hem public orkestratör (tamamlanma) bunu kullanır. Sıra:
   1. Yetkili e-postası aktif bir platform kullanıcısına aitse `/auth/login` (bugünkü gibi).
   2. Bayraksız (personel) bir token kullanıcısına aitse o satırın token'ı (bugünkü gibi).
   3. Değilse bayraklı satır kullanılır. Aynı paydaş şirketinde, aynı e-postalı (büyük-küçük harf duyarsız),
      silinmemiş bayraklı satır varsa **tekrar kullanılır**. Davet, hatırlatma ve tamamlanmada link aynı kalır.
      Yoksa yeni satır açılır: `name = AUTHORISED_PERSON`, `email = EMAIL`, yeni `accessKey`, `companyId`,
      `authorisedPerson = true`.
   4. Paydaş şirketinin `EMAIL`'i boşsa link yok (bugünkü `isNotifiable`).
3. **Bayraklı satır personel sayılmaz:**
   - `activeTokenUsers` (personel mailleri ve "kullanıcı yok" denetimi), `resolveRecipient`'a giden alıcı listesi
     ve şirket tarafı kullanıcı listesi (`getShareHolderUsers`) bayraklı satırları dışlar.
   - `existsByEmail` (personel ekleme) de bayraklı satırları dışlar.
4. **Yetkili değişince ya da yetki kalkınca eski token geçersiz olur (soft-delete):**
   - Paydaş şirketinin `EMAIL`'i değişince (`updateShareHolder`, LDAP kaydı `saveLdapShareHolder`), e-postası yeni
     `EMAIL`'den farklı bayraklı satırlar `is_deleted = true` olur. Yeni satır bir sonraki mailde açılır.
   - Aynı e-postayla personel token kullanıcısı ya da platform kullanıcısı eklenince bayraklı satır soft-delete
     edilir; yetkili bundan sonra kendi personel erişimini kullanır.
   - Paydaş silme mevcut `softDeleteByShareHolderCompany` ile kapsanır. Pasif paydaşta yazma zaten
     `validateActive` ile kapalı.
5. **Yetki (S-3):** Bayraklı token, birim token kullanıcısıyla aynı yollardan geçer: kaydet, gönder, geri çek.
   `submittedBy` / `withdrawnBy` yetkilinin adıyla yazılır; madde 11'in "Gönderen" alanında görünür. Ek kod yok.
6. **Mailler:**
   - **Davet ve hatırlatma:** `hideFormLink` artık yalnız `EMAIL` boşken true olur. `formUrl` her durumda dolu
     olur, şablonlar değişmez.
   - **Tamamlanma:** `sendCompletedAfterCommit` ve `sendShareHolderAuthorisedCompleted` imzalarına erişim bilgisi
     eklenir (`accessToken` ve `tokenPath`, ya da hazır `formUrl`). `formUrl` aynı kuralla üretilir:
     `uiUrl + tokenPath + "?accessToken=…"` ya da `uiUrl + "/auth/login"`. ESG ve TSRS token yolları ayrıdır.
   - `share-holder-authorised-completed.html`: teşekkür paragrafından sonra, iletişim bloğu ve imzadan önce
     `th:if="${formUrl}"` bloğu konur: giriş cümlesi + davetle aynı buton (`03-tasarim.md` §C).
   - **Giriş cümlesi kullanıcıya soruluyor.** Karar gelene kadar Seçenek A ("…son teslim tarihine kadar raporu geri
     çekerek düzenleyebilirsiniz:") konur, çünkü S-3 ile uyumludur. Metin Direktör'ün ileteceği karara göre
     değişir.
   - Şablon başlık yorumundaki "Değişkenler" satırına `formUrl` eklenir.
   - Davet cümlesine "ve gerektiğinde düzenleyebilirsiniz" eki (S-4) banka onayı gelmeden **eklenmez**.
7. **Testler:**
   - `SendEmailServiceShareHolderTest`: tamamlanma mailinde buton ve URL; `formUrl` yokken blok yok.
   - Orkestratör testleri:
     - Hesapsız yetkili, davet, hatırlatma ve tamamlanmada aynı token'lı linki alır.
     - Yetkili değişince eski token `ESG001` döner.
     - Bayraklı satır personel listesinde ve "kullanıcı yok" denetiminde sayılmaz.
     - Yetkili token'ıyla kaydet, gönder ve geri çek çalışır.
     - Başka birimin raporu bu token'la açılmaz (`ESG001`).
8. **`yetki-denetcisi` zorunlu:** Token üretimi, kapsamı ve iptali, commit öncesi denetlenir.

---

## API sözleşmesi (Faz 2)

Kökler:
- ESG: `RestPath.REST_V1_PATH + "/esg/share-holder"` (`EsgShareHolderDataController`)
- TSRS: `RestPath.REST_V1_PATH + "/tsrs/share-holder/data"` (`TsrsShareHolderDataController`)

FE yolları `/api/v1` önekini taşımaz (`sholderReportBase`). `{shareHolderId}` paydaş raporunun id'sidir (FE'de
`periodId` / `reportId`).

Ortak kurallar (üç uç):
- **Yöntem:** `GET`, salt okunur, `@Transactional(readOnly = true)`.
- **Yetki:**
  `@PreAuthorize("@authenticationMethodService.hasAccessCompany(#companyId) && " + SustableConstants.READ_ROLES)`.
  Bu, bugünkü `…/sections`, `…/tables`, `…/questions` okuma uçlarıyla aynıdır. Denetçi rolleri dahildir.
- **Kapsam ve IDOR:**
  - Rapor `{Esg,Tsrs}ShareHolderService.findByIdAndCompanyId(shareHolderId, companyId)` ile bulunur. Yoksa ya da
    başka şirketinse `ERR088` (ESG) / `ERR501` (TSRS), bugünkü gibi.
  - Sürüm `findByIdAndShareHolderId(versionId, report.getId())` ile, tablo render'ı
    `(submissionId, shareHolderTableId)` ile aranır. Yoksa `ERR571`.
- **`companyId`** sorgu parametresidir (FE ara katmanı ekler).
- **Değişmezlik:** Kopya için `POST`, `PUT` ya da `DELETE` ucu **yoktur** (KK-16).
- Zaman alanları `Instant` (ISO-8601, `Z`), mevcut DTO'larla aynı.

### 1. `GET {kök}/{shareHolderId}/versions?companyId=` — sürüm listesi (KK-15)
Yanıt `RestResponse.body`, `withBodyDto`, `ShareHolderSubmissionListDto`:
```json
{
  "untrackedSubmission": false,
  "versions": [
    { "id": 41, "versionNo": 2, "submittedAt": "2026-11-26T11:32:00Z",
      "submittedBy": "Ayşe Yılmaz (ayse.yilmaz@ornek.com)", "withdrawn": false, "withdrawnAt": null,
      "current": true },
    { "id": 37, "versionNo": 1, "submittedAt": "2026-11-20T06:10:00Z",
      "submittedBy": "Ayşe Yılmaz (ayse.yilmaz@ornek.com)", "withdrawn": true,
      "withdrawnAt": "2026-11-22T08:05:00Z", "current": false }
  ]
}
```

| Alan | Tür | Not |
|---|---|---|
| `untrackedSubmission` | boolean | Raporun bu özellikten önce kopyasız en az bir gönderimi var (§G-11 kuralı) |
| `versions[]` | dizi | `versionNo` azalan. Hiç kopya yoksa `[]` |
| `id` | long | Sürüm (kopya) id'si; içerik ve render uçlarında `{versionId}` |
| `versionNo` | int | Raporda 1'den artar; geri çekme numarayı silmez |
| `submittedAt` | Instant | Gönderim anı (`completeDate` ile aynı) |
| `submittedBy` | string \| null | Gönderim mailindeki "gönderen" metni |
| `withdrawn` | boolean | `withdrawnAt != null` |
| `withdrawnAt` | Instant \| null | Bu gönderimi kapatan geri çekmenin anı |
| `current` | boolean | `report.completed && en yeni && !withdrawn`. FE "Geçerli" çipini buradan çizer |

Sorgu `CONTENT` kolonunu okumaz (projeksiyon).

### 2. `GET {kök}/{shareHolderId}/versions/{versionId}?companyId=` — sürüm içeriği (KK-15, KK-16)
Yanıt `ShareHolderSubmissionContentDto`: liste öğesinin bütün alanları, artı şunlar.
```json
{
  "id": 41, "versionNo": 2, "submittedAt": "…", "submittedBy": "…", "withdrawn": false,
  "withdrawnAt": null, "current": true,
  "shareHolderType": "INTERNAL",
  "questions": [
    { "detailId": 901, "source": "STANDARD", "questionId": 1203, "title": "Doğrudan emisyonlar",
      "path": ["GRI 305", "305-1"], "mandatory": true, "conditional": false, "conditionAnswer": null,
      "conditionExplanation": null, "conditionExplanationHtml": null,
      "rows": [ { "rowId": 5512, "source": "STANDARD", "label": "Kapsam 1", "value": "1250",
                  "answerHtml": null, "unitName": "tCO2e", "selection": false } ] }
  ],
  "sections": [
    { "id": 77, "reportSectionId": 3101, "number": "6.1", "orderNo": 1, "title": "Metin",
      "sectionPath": "6 > 6.1", "mandatory": true, "content": "<p>…</p><table>…</table>",
      "status": "COMPLETED" }
  ],
  "tables": [
    { "id": 55, "tableId": 812, "identifier": "T-12", "title": "Çalışan sayısı", "orderNo": 1,
      "groupId": 4, "groupName": "Sosyal", "groupOrderNo": 2, "mandatory": false,
      "completed": true, "hasValues": true }
  ]
}
```
- `shareHolderType`: `INTERNAL` | `EXTERNAL`, gönderim anındaki tür.
- `questions[]`: Bugünkü `GET …/questions` satırıyla aynı ad ve anlamdadır (`ShareHolderQuestionAnswerDto` /
  `ShareHolderAnswerRowDto`).
  - **Yok:** `transferState`, `transferredAt`, `inputAt`, `invalidReason`, `rows[].passive`.
  - Sıra, gönderim anındaki rapor sırasıdır.
  - İç paydaşta değerler, gönderim anında formda görünen cevaptır (§G-11).
- `sections[]`: Bugünkü `SholderSection` alanları.
  - **Yok:** `guidance`, `transferState`, `transferredAt`, `inputAt`.
  - `content`: temiz HTML, tablo dahil.
  - `status`: metin (`NOT_STARTED` | `IN_PROGRESS` | `COMPLETED`).
  - Başlık, numara ve yol gönderim anındaki hâliyle donmuştur.
- `tables[]`: Bugünkü `ShareHolderTableDto` alanları; render bu yanıtta **yok** (uç 3).
  - **Yok:** `guidance`, `transferState`, `transferredAt`, `inputAt`.
- Boş türler `[]` döner, `null` dönmez.
- Görünen sekmeleri FE, bugünkü kurala ve bu dizilerin dolu olmasına göre birleştirir (tasarım §A).

### 3. `GET {kök}/{shareHolderId}/versions/{versionId}/table/{shareHolderTableId}/render?companyId=` — kopyadaki tablo render'ı (KK-15, KK-16)
- `{shareHolderTableId}`: Sürüm içeriğindeki `tables[].id`, yani gönderim anındaki paydaş tablo satırının id'si.
  Tablo sonradan silinmiş olsa da çalışır.
- **Yanıt:** `TableGridDto`. Bugünkü `GET …/table/{id}/render` (şirket tarafı, `render(report, id, false)`) ile
  aynı biçimdedir: `headerRows`, `columns`, `rows`, hücre `display`, `cell.question.blockedReason`, `cell.inputs`.
  Gönderim anında saklanan JSON aynen döner. Şablon sonradan değişse de aynı çizilir; ayrıca hesap yapılmaz.

### Hata kodları (Faz 2)
| Kod | Sabit | Ne zaman | FE |
|---|---|---|---|
| `ERR088` / `ERR501` | `ESG_SHARE_HOLDER_NOT_FOUND` / `TSRS_SHARE_HOLDER_NOT_FOUND` (mevcut) | Rapor yok ya da başka şirketin | Bugünkü kapsam hatası |
| `ERR571` (yeni) | `SHARE_HOLDER_SUBMISSION_NOT_FOUND` | Sürüm yok, silinmiş ya da bu rapora ait değil; tablo bu sürümde yok | Sessizce "Güncel içerik", `?version` silinir |
| 403 | — | `hasAccessCompany` ya da rol tutmuyor | `versions.forbidden` |
| `ERR570` (yeni, G-7) | `SHARE_HOLDER_SECTION_TABLE_TOO_LARGE` | Bölüm kaydında (`PUT …/section/{id}`, token ve şirket portalı, ESG + TSRS) tablo > 50 satır ya da > 10 sütun | `portal.sections.errors.tableLimit` |

`ERR571` metinleri:
- TR: "Gönderim kopyası bulunamadı." (`\uXXXX` kaçışlı)
- EN: "The submitted version could not be found."

`ERR570` / `ERR571` bütün yerel ve uzak dallarda boş (en yüksek kullanılan: pcaf dalında `ERR569`).

### Değişen mevcut uçlar
- Faz 2'de imza değişen uç yok.
- Bölüm kaydı (`PUT …/section/{id}`) yeni bir hata kodu (`ERR570`) döndürebilir ve boş tablolu içeriği artık
  siler yerine saklar. Bunu çağıran tek istemci `platform/esg` paydaş portalıdır (`views/sholder/sections`), o da
  G-8'de güncellenir.
- Admin paneli ve diğer `platform/*` uygulamaları bu uçları çağırmaz.

## Veri modeli ve migration (Faz 2)

### G-11 — `common/V54_2__paydas_gonderim_kopyasi.sql` (develmaster dalı)
- **Numara:**
  - V55–V70 PCAF'a, V71–V74 TPAO dalına ayrılmış.
  - `V54_1` bu dalda var.
  - `V54_2`, 70 yerel ve uzak dalın hiçbirinde yok. Out-of-order bütün ortamlarda açık
    (`docs/architecture/migrations.md`).
- **`esg_share_holder_submission` ve `tsrs_share_holder_submission`** (aynı yapı):
  - `id BIGSERIAL PRIMARY KEY`
  - `share_holder_id BIGINT NOT NULL REFERENCES {esg,tsrs}_share_holder(id)`
  - `company_id BIGINT NOT NULL`
  - `version_no INTEGER NOT NULL`
  - `submitted_at TIMESTAMP NOT NULL`
  - `submitted_by VARCHAR(512)`
  - `share_holder_type VARCHAR(20) NOT NULL`
  - `withdrawn_at TIMESTAMP`
  - `withdrawn_by VARCHAR(512)`
  - `content_version INTEGER NOT NULL DEFAULT 1`: JSON biçim sürümü, ileride biçim değişirse okuyucu ayırır.
  - `content JSONB NOT NULL`: `{questions, sections, tables}`, üst bilgi hariç.
  - Audit alanları `BaseGenericEntity` (`create_date`, `create_user`, `modify_date`, `modify_user`,
    `is_deleted DEFAULT false`); entity `BaseEntity`'den türer ve kendi `@Where(clause = "IS_DELETED = false")`'ını
    taşır.
  - İndeksler:
    - `UNIQUE (share_holder_id, version_no) WHERE is_deleted = false`: çift gönderim yarışına karşı.
    - `(share_holder_id) WHERE is_deleted = false`.
- **`esg_share_holder_submission_table` ve `tsrs_share_holder_submission_table`:**
  - `id BIGSERIAL PRIMARY KEY`
  - `submission_id BIGINT NOT NULL REFERENCES …_submission(id)`
  - `share_holder_table_id BIGINT NOT NULL`: FK yok, satır sonradan silinebilir.
  - `render JSONB NOT NULL` (`TableGridDto`)
  - Audit alanları.
  - `UNIQUE (submission_id, share_holder_table_id) WHERE is_deleted = false`.
- **`esg_share_holder` ve `tsrs_share_holder`:**
  - `ADD COLUMN IF NOT EXISTS submission_untracked BOOLEAN NOT NULL DEFAULT FALSE`.
  - `UPDATE … SET submission_untracked = true WHERE completed = true OR withdraw_count > 0 OR complete_date IS NOT
    NULL`.
  - TSRS tablosunda aynı kolonların varlığını doğrula (V50 ikisine de eklemiş).
- **JSON eşlemesi:** Mevcut desen kullanılır: `@Type(JsonType.class)` + `columnDefinition = "jsonb"`
  (`TsrsQuestionDetail`). Kolonlar `updatable = false`.
- **Mevcut veriye etki:** Yalnız yeni kolon ve işaretleme. Yeniden hesaplama yok. Eski gönderimlerin kopyası
  üretilmez (geriye dönük veri yok).
- Test profili (`db/migration/common` + `db/testdata`, `ddl-auto=validate`) yeni entity'leri doğrular.

### G-12 — `vakifbank/V54_0_2__yetkili_token_kullanicisi.sql` (vakifbank-mail dalı)
- `esg_internal_share_holder_user` ve `tsrs_internal_share_holder_user` tablolarına
  `ADD COLUMN IF NOT EXISTS authorised_person BOOLEAN NOT NULL DEFAULT FALSE`.
- Mevcut satırlar personel olarak kalır.

## Riskler (Faz 2)
- **Dallar arası birleştirme:**
  - G-11 `finalized` / `withdraw` (develmaster) ile G-12 `finalized` (vakifbank: `bankMail`,
    `sendCompletedAfterCommit` imzası) aynı metotlara dokunur. Kod develmaster → prod → vakifbank yoluyla
    birleşirken çakışma olabilir.
  - Önlem: Kopya çağrıları tek satır ve yukarıda tarif edilen yerlerde. Kapanıştan önce Direktör deneme
    birleştirmesi yapar: `git merge-tree` ile genel dalı `feature/TECH-513-vakifbank-mail` üstüne birleştirir.
- **Gönderim süresi:** `finalized` artık raporun bütün tablolarını render ediyor. Çok tablolu raporda gönderim
  uzayabilir (G-11 ölçümü). Kopya ve gönderim bilerek aynı transaction'da tutuluyor (bütünlük).
- **Veri boyutu:** Gönderim başına JSONB, sınırlı bölüm metni (≤200.000 karakter/bölüm) ve tablo render'ları
  içerir. Geri çek–gönder döngüleri satır sayısını artırır. Saklama ya da temizleme politikası yok (KK'de yok).
- **İç paydaş soru kopyası:** `getQuestions`'ın INTERNAL davranışı doğrulanmadan KK-15 kanıtlanamaz (§G-11).
- **Güvenlik (G-12):** Bayraklı token'ın iptali yalnız yetkili e-postası değişince, aynı kişi personel olarak
  eklenince ya da paydaş silinince yapılır. Şirket UI'sinde bayraklı satır listelenmez, ayrı "iptal" düğmesi yok.
  Bu bilinçli bir sınırdır; gerekirse ayrı iş açılır. `yetki-denetcisi` G-11 ve G-12'de zorunlu.
- **Quill EFR kartı (G-10):** Tablo kayıtta düşüyorsa G-13 tasarım ve onay ister. Bu, Faz 2 süresini uzatabilir.
- **Eski bölüm içerikleri (KK-8):** `quillToTiptap` dönüşümünün yüklemede taslak sayılmaması FE testinde sabitlenmeli.
  Aksi hâlde her eski bölüm "kaydedilmemiş" görünür ve Faz 1'in uyarısı yanlış tetiklenir.

## Açık sorular (Faz 2)
- [ ] Tamamlanma mailinin giriş cümlesi (Seçenek A/B). Kullanıcıya soruluyor; geçici olarak A — Direktör
- [ ] S-4: Davet cümlesine "ve gerektiğinde düzenleyebilirsiniz" eki — banka (onaysız eklenmez)
- [ ] G-10 sonucu "kayıtta düşüyor" ise G-13 (EFR kart editörü TipTap) için UI/UX tasarımı ve kullanıcı onayı — Direktör

## KK → görev kontrolü (Faz 2)
| KK | Görev(ler) | Kanıt |
|---|---|---|
| KK-6 | G-8 (tablo düğmesi, kayıt, yenileme), G-7 (BE kabul, aktarma, Word birim testi), G-10 (şirket EFR kartında tablo) | FE spec + BE test + QA tarayıcı ve Word |
| KK-7 | G-7 (`ERR570`, boşluk kuralı), G-8 (editör sınırı, `emptyTableHint`, `errors.tableLimit`) | BE test (11 sütun / 51 satır), FE spec |
| KK-8 | G-8 (`quillToTiptap`, yüklemede taslak değil) | FE spec + QA |
| KK-14 | G-12 (bayraklı token, üç mailde `formUrl`, kapsam) | BE test + `yetki-denetcisi` + QA yerel SMTP |
| KK-15 | G-11 (kopya, geri çekme, `versionNo`, INTERNAL), G-9 (şerit, çipler, kopya kipi) | BE entegrasyon testi + FE spec + QA |
| KK-16 | G-11 (yazma ucu yok, `updatable = false`, kapsam ve IDOR), G-9 (kopya kipinde yazma/aktarma yok, 403) | BE test + `yetki-denetcisi` + FE spec |

Sahipsiz KK yok. Faz 1 KK'leri (KK-1–KK-5, KK-9–KK-13) Faz 1 bölümündedir. KK-5'in "akış sonrası yeniden deneme"
notu Faz 2 kapsamına alınmadı (01-analiz Faz 2 tablosunda yok). Gerekirse ayrı iş açılır.

## Değişiklik kaydı
- 2026-11-26 — Faz 2 bölümü eklendi (Proje Yöneticisi): G-7…G-13, 3 + 3 yeni okuma ucu (ESG/TSRS), `ERR570`, `ERR571`,
  migration `V54_2` (common) ve `V54_0_2` (vakifbank). Faz 1 bölümü değişmedi.
- 2026-11-26 — §API sözleşmesi (Faz 2) §2 ve §G-11 (Direktör kararı, inceleme P-4): iç paydaş kopyasında sorular,
  formda görünen şirket cevabı değil, **birimin kendi kaydettiği satırlardır** (`getQuestions`); birimin hiç kaydetmediği soru kopyada yoktur.
