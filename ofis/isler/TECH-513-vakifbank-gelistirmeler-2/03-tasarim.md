# 03 — Tasarım: TECH-513 vakifbank-gelistirmeler-2 (Faz 2)

Yazan: UI/UX · Dayanak: `01-analiz.md` (onaylı; IK-5, IK-8, IK-9; KK-6, 7, 8, 14, 15, 16; §Kararlar)
Kapsam: Faz 2 — madde 11 (gönderilen sürüm görünümü), madde 3 (paydaş portalı bölüm editörü), madde 5 (yetkili
e-postası erişim butonu). Madde 8b (renkli görünüm) banka cevabını beklediği için bu dosyada yok.

Kısaltmalar: FE = `sustable-frontend/platform/esg/src/`, MAIL = `sustable-backend` `feature/TECH-513-vakifbank-mail`
dalı `src/main/resources/templates/`. Rapor detayı metinleri `esg` ad alanında `template.report.*`
(`app/locales/{tr,en}/esg/template.ts`), portal metinleri `sholder` ad alanında `portal.*`
(`app/locales/{tr,en}/sholder/portal/index.ts`).

---

## A. Madde 11 — Gönderilen sürüm görünümü (KK-15, KK-16)

### Ekran akışı
1. Şirket kullanıcısı ESG → Paydaşlar → paydaş → rapor (`/esg/sholders/{id}/report/{reportId}`) ya da TSRS →
   Paydaşlar → dönem (`views/tsrs-share-holder/period`) açar. İki sayfa da aynı bileşeni kullanır:
   `components/share-holder/report-detail/report-detail-tabs.tsx` (`ShareHolderReportDetail`). Tasarım bir kez
   yapılır, ESG ve TSRS'de aynen geçerlidir.
2. Paydaş adı başlığının (`QuestionSelectionHeader`) hemen altında, sekmelerin üstünde yeni **sürüm şeridi** yer alır.
   Varsayılan seçim **"Güncel içerik"**: ekran bugünkü gibi çalışır (seçim panelleri, aktarma düğmeleri, rozetler).
3. Kullanıcı şeritteki seçiciden bir gönderimi seçer (ör. "Gönderim 2"). Bütün sekmeler o gönderimin kopyasını
   **salt okunur** gösterir. Sekme değiştirmek seçimi korur. Seçim adres çubuğuna `?version=<id>` olarak yazılır;
   sekme parametresiyle (`TAB_PARAM`) birlikte durur, yenilemede kalır.
4. "Güncel içeriğe dön" düğmesi ya da seçicideki "Güncel içerik" öğesi ekranı bugünkü hâline döndürür.

**Varsayılan neden "Güncel içerik"?** Analizdeki varsayım "son gönderim"di. Ancak aktarma akışı (Rapora aktar,
Veri Yönetimi'ne aktar, Tümünü aktar, sekme rozetleri) yalnız güncel içerikte çalışır. Varsayılanı sürüme çevirmek
dış paydaşların günlük aktarma işini her açılışta bir tık uzatır. Bankanın ihtiyacı (orijinali görmek) şeritte
her zaman görünen seçiciyle tek tıktır. Şerit, gönderim varsa son gönderimi de yazar (aşağıda). Kullanıcı aksini
isterse yalnız varsayılan değişir, tasarımın geri kalanı aynı kalır (Açık soru S-1).

### Sürüm şeridi — uygulama: `platform/esg`, yollar: `/esg/sholders/[id]/report/[reportId]`, `/esg/tsrs/share-holders/…/period/…`
- **Kullanılan mevcut bileşenler:**
  - Seçici: MUI `Button` (`variant="outlined"`, `size="small"`, sonda `eva:arrow-ios-downward-fill`) + `CustomPopover` /
    `usePopover` (`@sustable/mindash`) içinde MUI `MenuItem`. Örnek desen: `components/share-holder/share-holder-manage-page.tsx`
    (şirket/kullanıcı menüleri).
  - Etiketler: MUI `Chip size="small" variant="soft"` (`TransferStateChip` ile aynı görünüm).
  - Tarih: `fDateTime` (`@sustable/utilities`), `TransferStateChip`'teki gibi.
  - Bilgi kutuları: MUI `Alert` (`ReadOnlyNotice` ve `internal-answers-info` ile aynı görünüm).
  - Yeni bileşen: yalnız sürüm şeridi ve menüsü (`report-detail/` altında). Kit dışı yeni genel bileşen yok.
- **Yerleşim:**
  - Tek satır, `px: { xs: 2, md: 4 }`, sekmelerle aynı yatay boşluk; `QuestionSelectionHeader`'ın altında, `Tabs`'ın üstünde.
  - Solda: "Görüntülenen içerik:" etiketi (`body2`, `#6b7280`) + seçici düğme.
  - Sağda: bilgi metni (`caption`). Gönderim varsa "Son gönderim: {date} · {sender}", yoksa boş durum metni.
  - Dar ekranda (`xs`) iki satır olur: üstte etiket ve seçici, altta bilgi metni.
- **Seçici düğmenin metni:**
  - Güncel seçiliyken: "Güncel içerik".
  - Sürüm seçiliyken: "Gönderim {no} · {date}".
- **Menü öğeleri** (yukarıdan aşağı):
  1. **Güncel içerik**, iki satır. İkinci satır (`caption`): "Paydaşın son kaydettiği hâl; aktarma buradan yapılır."
     İç paydaşta: "İç paydaşta sorular şirketinizin güncel cevaplarını gösterir." Seçiliyken solda onay simgesi
     (`eva:checkmark-fill`).
  2. `Divider` ve alt başlık: "Gönderilen sürümler ({count})". Öğe yazısı değil, `ListSubheader`.
  3. Her gönderim için bir öğe. Sıra **en yeniden en eskiye**.
     - 1. satır: "Gönderim {no}" ve etiketler.
     - 2. satır (`caption`): "{date} · {sender}".
     - Etiketler:
       - "İlk gönderim" (`color="info"`): yalnız `versionNo = 1` ve kopyası olmayan eski gönderim yoksa (`untrackedSubmission = false`).
       - "Geri çekildi · {date}" (`color="warning"`): gönderim sonradan geri çekildiyse.
       - "Geçerli" (`color="success"`): en yeni gönderim geri çekilmemişse. Bu, raporun şu anki gönderilmiş hâlidir.
  4. `untrackedSubmission = true` ise listenin sonunda tıklanamaz bir bilgi satırı (`caption`, `disabled`):
     "Bu özellikten önceki gönderimlerin kopyası yok."
- **Sürüm seçiliyken sekmelerdeki değişiklikler:**
  | Öğe | Güncel içerik (bugünkü) | Sürüm seçili |
  |---|---|---|
  | Seçim panelleri (Soru Seçimi ağacı, `SectionSelection`, `TableSelection`) | var | **gizli** (yalnız paydaş içeriği gösterilir) |
  | Sekme rozetleri (bekleyen aktarma sayısı) | var | gizli |
  | `ReadOnlyNotice` ("Paydaş raporu gönderdi…") | rapor tamamlandıysa | gizli (yerine sürüm bilgi kutusu) |
  | Sürüm bilgi kutusu (aşağıda) | yok | her sekmenin içerik alanının en üstünde |
  | Aktarma çipi, "Rapora/Tabloya/Veri Yönetimi'ne aktar", "Tümünü aktar", aktarma bilgi satırı (`transfer-info`) | var | gizli |
  | "Aktarılamaz" nedeni (`invalidReason`), "Pasif, aktarılmaz" çipi, "silinen bölüm" alt yazısı | var | gizli (aktarma bilgisidir) |
  | Zorunlu/Opsiyonel çipi | var | var (gönderim anındaki değer) |
  | Bölüm durumu çipi, tablo durumu çipi | var | var (gönderim anındaki değer, ör. "Tamamlandı") |
  | Bölüm metni (`SafeHtml`), soru satırları (`AnswerLine`), tablo ızgarası (`GridTable` + `SholderGridCell` işaretleri) | var | var (kopyadan) |
  | Kart aç/kapa (bölüm ve tablo) | var | var; tablolar kopyada hazır gelir, ayrıca render isteği yok |
  - Görünen sekmeler: bugünkü kural (`reportTabs`) ile seçili sürümde öğesi olan türlerin birleşimi. Sıra sabittir
    (Soru, Rapor Bölümü, Tablo). Geri çekmeden sonra rapor seçimi değişmiş olsa da eski sürümün sekmesi görünür.
  - Sekme adları değişmez (`template.view.tabs.*`).
  - İçerik bileşenleri (`SholderQuestionsContent`, `SholderSectionsContent`, `SholderTablesContent`) aynen kullanılır.
    Bunlara "kopya" kipi eklenir: yukarıdaki tabloda "gizli" olan öğeler çizilmez. Ayrı bir görünüm kopyalanmaz.
- **Sürüm bilgi kutusu** (`Alert severity="info"`, her sekmede içerik başlığının üstünde):
  - Başlık: "Gönderim {no} · {date}"
  - Metin: "Gönderen: {sender}. Bu, paydaşın gönderdiği içeriğin değiştirilemez kopyasıdır; aktarma yapılamaz."
  - Geri çekilen gönderimde ek satır: "Bu gönderim {date} tarihinde geri çekildi."
  - İç paydaşta Sorular sekmesinde ek satır: "Cevaplar birimin gönderdiği anki hâlidir; sonradan şirketinizde
    yapılan değişiklikler bu kopyayı etkilemez." (KK-15'in asıl karşılığı)
  - Sağda eylem: `Button size="small"` "Güncel içeriğe dön".
- **Güncel içerikte iç paydaş notu (KK-15):** Mevcut `internal-answers-info` kutusunun metni genişler, çünkü iç
  paydaşta "Paydaş Cevapları" başlığı altında aslında şirketin güncel cevabı görünür.
  - Gönderim varsa: "İç paydaş cevapları şirketinize doğrudan yazılır; burada şirketinizin güncel cevapları görünür.
    Birimin gönderdiği cevaplar için yukarıdan bir gönderim seçin."
  - Gönderim yoksa: bugünkü metin aynen kalır.
- **İçerik başlıkları (`ContentHeading`) kopya kipinde:**
  | Sekme | Başlık | Alt başlık |
  |---|---|---|
  | Sorular | "Paydaş Cevapları" | "{no}. gönderimdeki soru cevapları (değiştirilemez kopya)." |
  | Bölümler | "Paydaş İçeriği" | "{no}. gönderimdeki rapor bölümü metinleri (değiştirilemez kopya)." |
  | Tablolar | "Paydaş İçeriği" | "{no}. gönderimdeki tablo değerleri (değiştirilemez kopya)." |

### Alanlar (sürüm öğesi)
| Alan | Tür | Zorunlu | Doğrulama / gösterim | KK |
|---|---|---|---|---|
| Gönderim no (`versionNo`) | tam sayı, 1'den artan | evet | "Gönderim {no}" | KK-15 |
| Gönderim zamanı (`submittedAt`) | ISO tarih-saat | evet | `fDateTime` | KK-15 |
| Gönderen (`submittedBy`) | metin (ad ve/veya e-posta) | hayır | yoksa "—" | KK-15 |
| Geri çekildi (`withdrawn`, `withdrawnAt`) | mantıksal + ISO | evet / hayır | "Geri çekildi · {date}" çipi | KK-15 |
| İlk gönderim | türetilir (`versionNo = 1` ve `untrackedSubmission = false`) | — | "İlk gönderim" çipi | KK-15 |
| Geçerli | türetilir (en yeni ve geri çekilmemiş) | — | "Geçerli" çipi | KK-15 |
| Soru cevapları, bölüm metinleri, tablo değerleri | kopya | — | salt okunur | KK-15, KK-16 |

### Durumlar
- **Yükleniyor (sürüm listesi):** Seçici düğme `disabled`, metin "Güncel içerik", yanında `CircularProgress size={14}`.
  Sekmeler ve güncel içerik **beklemez** (bugünkü `ready` koşuluna sürüm listesi eklenmez).
- **Yükleniyor (sürüm içeriği):** Sekme içerik alanında bugünkü merkez çark (`CircularProgress`, `#059669`). Seçim
  panelleri zaten gizlidir.
- **Boş — hiç gönderim yok, eski gönderim de yok:** Seçici `disabled` ("Güncel içerik"). Sağdaki bilgi metni:
  "Paydaş henüz rapor göndermedi. Gönderilen sürümler burada listelenir."
- **Boş — yalnız kopyası olmayan eski gönderim var** (bu özellikten önce gönderilmiş rapor): Seçici `disabled`.
  Şeridin altında `Alert severity="info"`: "Bu rapor, gönderim kopyası özelliğinden önce gönderildi; o gönderimin
  kopyası yok. Görünen içerik paydaşın son kaydettiği hâldir." İç paydaşta ek cümle: "Sorularda şirketinizin güncel
  cevapları görünür."
- **Eski gönderim + yeni kopyalar karışık:** Menü normal çalışır. "İlk gönderim" çipi hiçbir öğede çıkmaz. Listenin
  sonunda "Bu özellikten önceki gönderimlerin kopyası yok." satırı görünür.
- **Hata (sürüm listesi):** Seçici `disabled`. Bilgi metni yerine `color="error.main"`: "Gönderilen sürümler
  yüklenemedi." ve `Button size="small"` "Tekrar dene". Güncel içerik etkilenmez.
- **Hata (sürüm içeriği):** İçerik alanında `Alert severity="error"`: "Bu gönderimin içeriği yüklenemedi." +
  "Tekrar dene" + "Güncel içeriğe dön".
- **Geçersiz `?version=`** (silinmiş, başka rapora ait ya da sayı değil): Sessizce "Güncel içerik"e düşülür ve
  parametre adresten silinir. Ayrıca uyarı gösterilmez.
- **Yetkisiz:**
  - Sayfanın rolleri bugünkü gibidir (`ROLE_AUDITOR` ve üstü görür).
  - Sürüm uçlarının yetkisi mevcut paydaş içeriği okuma uçlarıyla aynıdır (KK-16).
  - Sunucu 403 ya da kapsam hatası dönerse içerik alanında `Alert severity="error"`: "Bu gönderimi görüntüleme
    yetkiniz yok."
- **Salt okunur:** Kopya her rolde ve her durumda salt okunurdur. Denetçi (`ROLE_AUDITOR`) sürüm seçebilir. Kilitli
  dönem sürüm görünümünü etkilemez, çünkü sürüm görünümünde yazma işlemi yoktur.

### "Değişti" işareti — kapsam dışı (öneri)
Güncel içerik ile gönderilen sürüm arasında öğe ya da hücre düzeyinde fark işareti **bu fazda önerilmez**. Gerekçeler:
- **"Güncel"in anlamı öğe türüne göre değişiyor.**
  - İç paydaş sorusunda güncel değer, şirketin cevabıdır.
  - Bölüm ve tabloda güncel değer, paydaşın kendi satırıdır. Şirket o satırı değiştiremez.
  - Bankanın asıl sorusu ("biz değiştirdik, orijinal neydi") bölüm ve tabloda şirket verisiyle karşılaştırma ister:
    EFR bölüm metni, şirket tablo hücreleri, Veri Yönetimi cevabı. Bu, üç ayrı karşılaştırma motoru demektir.
- **KK'de karşılığı yok.** KK-15 orijinalin görünmesini istiyor ve sürüm seçici bunu karşılıyor.
- **Bugün karşılaştırma iki tıkla yapılabiliyor:** seçicide "Güncel içerik" ile "Gönderim n" arasında geçmek yeterli,
  sekme ve kart açıklığı korunur.

İstenirse en düşük maliyetli genişletme şudur: yalnız **Sorular** sekmesinde, kopya kipindeki soru kartına
"Şirket cevabı farklı" çipi (`color="warning"`). Sunucu soru başına `differsFromCurrent` hesaplar; FE yalnız çipi
çizer. Bunun için önce İş Analisti'nin KK eklemesi gerekir (Açık soru S-2). KK eklenmezse bu çip yapılmaz.

### Metinler (tr / en) — anahtar kökü `template.report.versions`
| Anahtar | tr | en |
|---|---|---|
| `label` | Görüntülenen içerik: | Showing: |
| `current` | Güncel içerik | Current content |
| `currentHint` | Paydaşın son kaydettiği hâl; aktarma buradan yapılır. | The stakeholder's latest saved content; transfers are made from here. |
| `currentHintInternal` | İç paydaşta sorular şirketinizin güncel cevaplarını gösterir. | For internal stakeholders, questions show your company's current answers. |
| `listTitle` | Gönderilen sürümler ({count}) | Submitted versions ({count}) |
| `version` | Gönderim {no} | Submission {no} |
| `versionWithDate` | Gönderim {no} · {date} | Submission {no} · {date} |
| `meta` | {date} · {sender} | {date} · {sender} |
| `unknownSender` | — | — |
| `first` | İlk gönderim | First submission |
| `active` | Geçerli | Current |
| `withdrawn` | Geri çekildi · {date} | Withdrawn · {date} |
| `lastSubmitted` | Son gönderim: {date} · {sender} | Last submitted: {date} · {sender} |
| `none` | Paydaş henüz rapor göndermedi. Gönderilen sürümler burada listelenir. | The stakeholder has not submitted the report yet. Submitted versions will be listed here. |
| `untrackedItem` | Bu özellikten önceki gönderimlerin kopyası yok. | Submissions made before this feature have no saved copy. |
| `untrackedOnly` | Bu rapor, gönderim kopyası özelliğinden önce gönderildi; o gönderimin kopyası yok. Görünen içerik paydaşın son kaydettiği hâldir. | This report was submitted before submission copies were introduced, so that submission has no saved copy. The content shown is the stakeholder's latest saved content. |
| `untrackedOnlyInternal` | Sorularda şirketinizin güncel cevapları görünür. | Questions show your company's current answers. |
| `snapshotTitle` | Gönderim {no} · {date} | Submission {no} · {date} |
| `snapshotInfo` | Gönderen: {sender}. Bu, paydaşın gönderdiği içeriğin değiştirilemez kopyasıdır; aktarma yapılamaz. | Submitted by: {sender}. This is an unchangeable copy of the content the stakeholder submitted; it cannot be transferred. |
| `snapshotWithdrawn` | Bu gönderim {date} tarihinde geri çekildi. | This submission was withdrawn on {date}. |
| `snapshotInternal` | Cevaplar birimin gönderdiği anki hâlidir; sonradan şirketinizde yapılan değişiklikler bu kopyayı etkilemez. | Answers are shown as the unit submitted them; later changes in your company do not affect this copy. |
| `backToCurrent` | Güncel içeriğe dön | Back to current content |
| `answersSubtitle` | {no}. gönderimdeki soru cevapları (değiştirilemez kopya). | Answers in submission {no} (unchangeable copy). |
| `sectionsSubtitle` | {no}. gönderimdeki rapor bölümü metinleri (değiştirilemez kopya). | Report section texts in submission {no} (unchangeable copy). |
| `tablesSubtitle` | {no}. gönderimdeki tablo değerleri (değiştirilemez kopya). | Table values in submission {no} (unchangeable copy). |
| `listError` | Gönderilen sürümler yüklenemedi. | Submitted versions could not be loaded. |
| `contentError` | Bu gönderimin içeriği yüklenemedi. | The content of this submission could not be loaded. |
| `forbidden` | Bu gönderimi görüntüleme yetkiniz yok. | You are not authorized to view this submission. |
| `retry` | Tekrar dene | Try again |

Mevcut anahtarda değişiklik:

| Anahtar | tr | en |
|---|---|---|
| `template.report.content.internalAnswersWithVersions` (yeni; gönderim varsa `internalAnswers` yerine) | İç paydaş cevapları şirketinize doğrudan yazılır; burada şirketinizin güncel cevapları görünür. Birimin gönderdiği cevaplar için yukarıdan bir gönderim seçin. | Internal stakeholder answers are written directly to your company; your company's current answers are shown here. Select a submission above to see the answers the unit submitted. |

Türkçe ek: alt başlıklar "{no}. gönderimdeki …" kalıbıyla yazılır; böylece ek her sayıda doğru okunur.

### API'den beklenen veri (Proje Yöneticisi sözleşmeyi buna göre yazar)
Yollar ve adlar PY'nindir. Aşağıdakiler FE'nin ihtiyaç duyduğu alanlardır. ESG ve TSRS aynı biçimdedir. Şirket
tarafı uçlarıdır ve `companyId` ara katmanla eklenir.

1. **Sürüm listesi** — paydaş raporu (`shareHolderId` = `periodId`) için:
   ```
   {
     "untrackedSubmission": false,      // rapor bu özellikten önce en az bir kez gönderilmiş ve kopyası yok
     "versions": [                      // en yeniden en eskiye
       { "id": 41, "versionNo": 2, "submittedAt": "2026-11-26T14:32:00",
         "submittedBy": "Ayşe Yılmaz (ayse.yilmaz@…)", "withdrawn": false, "withdrawnAt": null },
       { "id": 37, "versionNo": 1, "submittedAt": "2026-11-20T09:10:00",
         "submittedBy": "…", "withdrawn": true, "withdrawnAt": "2026-11-22T11:05:00" }
     ]
   }
   ```
   - `versionNo` rapor içinde 1'den artar; geri çekme numarayı silmez.
   - `submittedBy`, gönderim mailindeki `submittedBy` ile aynı kaynaktan gelir (ad ve/veya e-posta; yoksa `null`).
   - `withdrawnAt`: bu gönderimi sonlandıran geri çekmenin zamanı.
   - `untrackedSubmission`: sunucu karar verir. Olası kural: rapor şu an tamamlanmış ya da `withdrawCount > 0`, ama
     kopya sayısı gönderim sayısından az. Kuralı PY yazar.
2. **Sürüm içeriği** — tek istekte üç tür; liste öğesindeki üst alanlar da tekrar edilir:
   ```
   {
     "id", "versionNo", "submittedAt", "submittedBy", "withdrawn", "withdrawnAt",
     "shareHolderType": "INTERNAL" | "EXTERNAL",          // gönderim anındaki tür
     "questions": [ SholderQuestionAnswer'ın aktarma dışı alanları ],
     "sections":  [ SholderSection ],
     "tables":    [ SholderTable + "render": TableGridRender ]
   }
   ```
   - **`questions`:** bugünkü `GET …/questions` satırıyla aynı ad ve anlamda.
     - Alanlar: `detailId`, `source`, `questionId`, `title`, `path[]`, `mandatory`, `conditional`,
       `conditionAnswer`, `conditionExplanation`, `conditionExplanationHtml`, `rows[]`.
     - `rows[]` alanları: `rowId`, `source`, `label`, `value`, `answerHtml`, `unitName`, `selection`.
     - Çıkarılanlar: `transferState`, `transferredAt`, `inputAt`, `invalidReason`, `rows[].passive`.
     - **İç paydaşta** değerler, gönderim anında birimin formunda görünen cevaplardır, yani o anki şirket cevabıdır
       (KK-15).
     - Sıra: gönderim anındaki rapor sırası.
   - **`sections`:** bugünkü `SholderSection` alanları: `id`, `reportSectionId`, `number`, `orderNo`, `title`,
     `sectionPath`, `mandatory`, `content` (temizlenmiş HTML, tablo dahil), `status`. `guidance` gerekmez. Başlık,
     numara ve yol gönderim anındaki hâlleriyle donar.
   - **`tables`:** bugünkü `SholderTable` alanları (`id`, `tableId`, `identifier`, `title`, `orderNo`, `groupId`,
     `groupName`, `groupOrderNo`, `mandatory`, `completed`, `hasValues`) ve tablonun gönderim anındaki **şirket
     görünümü render'ı**. Render, bugünkü `GET …/table/{id}/render` (şirket tarafı) yanıtıyla aynı `TableGridRender`
     biçimindedir: başlık satırları, sütunlar, satırlar, `display` metinleri. Ayrıca `cell.question.blockedReason`
     (`READ_ONLY`) ve `cell.inputs` taşınır, çünkü FE "paydaş cevabı / formül" işaretlerini bunlardan çizer. Sonradan
     şablon değişse de kopya aynı çizilir.
   - Boyut kaygısı olursa tablolar için ayrı uç (`…/versions/{id}/table/{tableId}`) kabul edilebilir. FE kart
     açılınca ister (bugünkü tembel render gibi). Karar PY'nindir.
3. **Hatalar:**
   - Sürüm bu rapora ait değil ya da yok: tek bir hata kodu. FE bunu "geçersiz sürüm" sayar ve Güncel'e düşer.
   - Yetkisiz: 403 (`forbidden` metni).
   - Başka şirketin raporu: mevcut kapsam hatası.
4. **Değişmezlik (KK-16):** Kopyayı yazan ya da silen şirket tarafı uç yoktur. FE yalnız okur.

### Maket (ASCII)
```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ ← Geri                                                                    [paylaş]      │
│ 🏢 Kurumsal İletişim Müdürlüğü                                                           │
│ Görüntülenen içerik: [ Gönderim 2 · 26.11.2026 14:32  ▾ ]       Son gönderim: 26.11.2026 │
│                                                                   14:32 · Ayşe Yılmaz    │
│ ─ Soru Seçimi ─┬─ Rapor Bölümü Seçimi ─┬─ Tablo Gönderimi ─────────────────────────────── │
│ ┌ ℹ Gönderim 2 · 26.11.2026 14:32                          [Güncel içeriğe dön] ┐        │
│ │ Gönderen: Ayşe Yılmaz. Bu, paydaşın gönderdiği içeriğin değiştirilemez         │        │
│ │ kopyasıdır; aktarma yapılamaz.                                                 │        │
│ │ Cevaplar birimin gönderdiği anki hâlidir; sonradan …                           │        │
│ └────────────────────────────────────────────────────────────────────────────────┘        │
│ Paydaş Cevapları                                                                          │
│ 2. gönderimdeki soru cevapları (değiştirilemez kopya).                                    │
│ ┌ GRI 305-1 Doğrudan emisyonlar                                       [Zorunlu] ┐        │
│ │ Kapsam 1 ............................................. 1.250 tCO2e           │        │
│ └───────────────────────────────────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────────────────────────────────┘

Menü:
┌──────────────────────────────────────────────┐
│   Güncel içerik                              │
│   Paydaşın son kaydettiği hâl; aktarma …     │
│ ──────────────────────────────────────────── │
│ GÖNDERİLEN SÜRÜMLER (2)                      │
│ ✓ Gönderim 2  [Geçerli]                      │
│   26.11.2026 14:32 · Ayşe Yılmaz             │
│   Gönderim 1  [İlk gönderim] [Geri çekildi · │
│   22.11.2026 11:05]                          │
│   20.11.2026 09:10 · Ayşe Yılmaz             │
└──────────────────────────────────────────────┘
```

---

## B. Madde 3 — Paydaş portalı Rapor Bölümleri editörü (KK-6, KK-7, KK-8)

### Ekran akışı
Paydaş (token linki ya da şirket portalı, ESG ve TSRS) → Rapor Bölümleri sekmesi → bölümü açar → metni yazar,
isterse tablo ekler → **Kaydet** → **Tamamlandı olarak işaretle**. Akış bugünküyle aynıdır; yalnız editör değişir.
Ortak dosyalar: `views/sholder/sections/{sections-panel,section-row}.tsx`. `views/sholder` ve `views/sholder-tsrs`
ikisi de bunları kullanır.

### Bölüm satırı — uygulama: `platform/esg`, yollar: `/esg/sholder/gri…`, `/esg/sholder/tsrs…` (public ve şirket portalı)
- **Kullanılan mevcut bileşenler:** `RichTextEditor` (`@sustable/mindash/editor`, RHF'siz sürüm; bölüm satırı bugün
  de RHF kullanmıyor). Ayarlar `components/answer-editor/` ile **aynıdır** ve oradan alınır, yeni bir ayar tanımlanmaz:
  - `features={ANSWER_SCHEMA}`, `toolbar={answerToolbar(answerTable)}`. `answerTable` ortam bayrağıdır (`useFeatures`).
    Bayrak kapalıyken tablo düğmesi yoktur.
  - `tableLimits={ANSWER_TABLE_LIMITS}` (10 sütun × 50 satır), `normalizePastedTables`, `transformContent={quillToTiptap}`,
    `emptyWhenBlank`.
  - `onTableLimitExceeded` ve `onPasteNormalized` uyarıları (snackbar `warning`), `AnswerEditor` ile aynı metinlerle
    (core `richTextEditor.table.limitExceeded`, `richTextEditor.paste.*`).
  - Tablonun yatay kaydırma stili (`tableScrollSx`) aynen.
  - Pratik yol: `AnswerEditor`'ün içindeki ayar ve uyarı mantığı RHF'siz bir kardeş bileşen olarak (ör.
    `AnswerRichTextEditor`, `value`/`onChange`) aynı klasöre alınır. İki editör aynı kaynaktan beslenir.
- **Görünüm:**
  - Araç çubuğu: B / I / U / S, madde ve numaralı liste, bayrak açıkken **Tablo ekle** (GRI Ek Sorular editöründeki ikon).
  - Tablo ekleme diyaloğu ve tablo işlemleri menüsü mindash'in kendi diyaloğudur ("Satır / Sütun, En fazla {max}").
  - Editör yüksekliği `AnswerEditor` varsayılanıdır.
- **Davranış (Quill'den farklar):**
  | Konu | Kural | KK |
  |---|---|---|
  | Taslak (kirli) | Yalnız kullanıcının düzenlemesi taslak sayılır. Yüklemede `quillToTiptap` dönüşümü ve editörün normalleştirmesi taslak **sayılmaz**: eski bir bölüm açıldığında "Kaydet" pasif kalır, Faz 1'deki "Kaydedilmemiş rapor bölümleri" listesinde ve sekme değiştirme onayında görünmez. (Bugünkü `source === "user"` kuralının karşılığı.) | KK-8 |
  | Eski içerik | Tablosuz Quill HTML'i (`ql-align-*`, `ql-indent-*`, listeler, kalın/italik) görünür kayıp olmadan açılır. Kullanıcı düzenleyip kaydederse TipTap HTML'i olarak kaydedilir. | KK-8 |
  | Tablo sınırı | Editör 10×50'yi aşan düzenlemeyi uygulamaz ve snackbar gösterir. Yapıştırılan büyük tablo kırpılır ve snackbar gösterilir. | KK-7 |
  | Boşluk kuralı | Bugünkü `isEmptyHtml`: görünür yazı karakteri ya da http(s) görsel yoksa boş. **Dolu hücreli tablo içeriktir** (hücre yazısı görünür metindir). Hücreleri tamamen boş tablo boş sayılır. | KK-7 |
  | Salt okunur | Rapor tamamlandı ya da süresi doldu: editör `disabled`, tablo görünür, araç çubuğu pasif. Bugünkü `readOnly` metinleri aynen. | KK-6 |
  | Görsel | Şema görseli taşır ama düğme yok. Yapıştırılan görseller normalleştirmede çıkarılır ("Yapıştırılan görseller eklenmedi."). Bugünkü `droppedImage` uyarısı, kayıtta düşecek `data:` görseli kalırsa yine görünür. | — |
- **Boş tablo uyarısı:** Ayrı bir uyarı kutusu eklenmez. "Tamamlandı" kutusunun yanındaki mevcut ipucu (`emptyHint`)
  içerik bağlamına göre değişir. Bölüm boşsa ve içinde tablo varsa (`containsTable`) `emptyTableHint` gösterilir.
  Diğer durumlarda bugünkü `emptyHint` kalır. Kaydet engellenmez: boş tablo taslak olarak kaydedilebilir.
- **Sunucu hataları:** `sectionErrorMessage` eşlemesine bölüm tablo sınırı kodu eklenir (kodu PY/BE belirler; cevaplardaki
  `ERR524` metni "cevaptaki" dediği için ayrı kod ya da ayrı metin önerilir). 200.000 karakter sınırı bugünkü `ERR421`
  ile aynı kalır. Hata bugünkü gibi snackbar'da gösterilir ve taslak korunur.

### Alanlar
| Alan | Tür | Zorunlu | Doğrulama | KK |
|---|---|---|---|---|
| Bölüm metni | zengin metin (HTML; paragraf, liste, B/I/U/S, hizalama korunur, tablo) | Zorunlu bölümde tamamlamak için dolu olmalı | Tablo ≤ 10 sütun × 50 satır (FE + BE). Temiz HTML ≤ 200.000 karakter (BE, `ERR421`). Boşluk kuralı `isEmptyHtml`. | KK-6, KK-7, KK-8 |
| Tamamlandı işareti | onay kutusu | — | Boş bölümde pasif (`ERR420` ile aynı kural) | KK-7 |

### Durumlar
- **Boş (bölüm yok):** Bugünkü `portal.sections.empty`.
- **Yükleniyor:** Bugünkü panel çarkı. Editör ilk açılışta mindash yükleme durumunu gösterir.
- **Hata:** Bugünkü `loadError` ve `errors.*` metinleri, ayrıca yeni `errors.tableLimit`.
- **Yetkisiz / süresi dolmuş / tamamlanmış:** Bugünkü `readOnly.completed` / `readOnly.expired` ve `ESG002`/`ESG003`
  eşlemesi.
- **Bayrak kapalı:** Tablo düğmesi yok. Kayıtlı tablolu içerik (ör. şirketin tablolu ön doldurma metni) yine
  gösterilir ve korunur. Kullanıcı tabloya yazabilir ama yeni tablo ekleyemez. Bu, `AnswerEditor` davranışıdır.

### Metinler (tr / en) — `sholder` ad alanı, `portal.sections.*`
| Anahtar | tr | en |
|---|---|---|
| `emptyTableHint` (yeni) | Tablonun hücreleri boş. Tamamlandı olarak işaretlemek için tabloyu doldurun ya da metin yazın. | The table cells are empty. Fill in the table or write some text before marking the section as completed. |
| `emptyHint` (değişir) | Tamamlandı olarak işaretlemek için önce metin yazın ya da tablo ekleyin. | Write some text or add a table before marking the section as completed. |
| `errors.empty` (değişir) | Boş bölüm tamamlandı olarak işaretlenemez. Önce metin yazın ya da tabloyu doldurup kaydedin. | An empty section cannot be marked as completed. Write some text or fill in the table, then save. |
| `errors.tableLimit` (yeni) | Bölümdeki bir tablo en fazla 10 sütun ve 50 satır olabilir. Tabloyu küçültüp yeniden kaydedin. | A table in the section can have at most 10 columns and 50 rows. Make the table smaller and save again. |

- **Bayrak kapalıyken metin:** `emptyHint` bayrak kapalıyken "ya da tablo ekleyin" dememeli. FE bayrağa göre bugünkü
  metni (`emptyHintText`) seçer. Bu metin bugünkü `emptyHint`'in değerini korur:

  | Anahtar | tr | en |
  |---|---|---|
  | `emptyHintText` | Tamamlandı olarak işaretlemek için önce metin yazın. | Write some text before marking the section as completed. |
- **BE hata metni** (öneri; `exception*.properties`'e BE ekler, kod PY'nin): tr "Rapor bölümündeki bir tablo en fazla
  {0} satır ve {1} sütun olabilir." / en "A table in a report section can have at most {0} rows and {1} columns."
- **Editör metinleri** core'dadır (`richTextEditor.table.*`, `richTextEditor.paste.*`) ve değişmez.

### Word / şirket tarafı
- **Word:** Bölüm içeriğinin Word çıktısı yeni bir düzen gerektirmez. Aktarılan tablo `HtmlToWordConverter`'ın mevcut
  tablo yolundan basılır (analiz §3); doğrulamayı QA yapar (KK-6).
- **Şirket tarafı:** Rapor detayında (`SafeHtml`) tablo zaten çizilir.
- **EFR kart editörü:** Şirketin EFR kart editörü (Quill) tabloyu korumazsa onun TipTap'e taşınması ayrı tasarım
  ister (araç çubuğu farklıdır). Bu dosyanın kapsamında değildir (Kararlar §3, önce doğrulama).

---

## C. Madde 5 — Yetkili e-postasındaki erişim butonu (KK-14)

Üreten taraf: backend, MAIL dalı. Buton stili mevcut şablonlardakiyle aynıdır:
`<td style="background-color:#212B36;border-radius:6px">` içinde beyaz, kalın, 14px Arial bağlantı,
`padding:12px 22px`, üstte 8px ve altta 22px boşluk. Banka metnine müdahale en az düzeydedir.

### Davet (`share-holder-authorised.html`) ve hatırlatma (`share-holder-authorised-reminder.html`)
- **Buton metni:** değişmez. "VakıfBank {period} Entegre Faaliyet Raporu – Veri Toplama Formu" (banka metni).
- **Yeri:** değişmez. Butonun `th:if="${formUrl}"` koşulu da aynı kalır. Değişen şey sunucu tarafıdır: hesapsız
  yetkiliye de kişisel token linki üretildiği için `formUrl` artık her zaman doludur (KK-14). Böylece buton her
  yetkili e-postasında görünür.
- **Tek kelimelik metin önerisi (banka onayına):** Davetteki giriş cümlesi bugün "…verileri izleyebilirsiniz:"
  diyor. Bankanın talebi "gerekli değişiklikleri yapabilmeleri" olduğu için öneri şudur: "İlgili ekip üyelerinizin
  yönlendirildiği veri giriş ekranına dilerseniz siz de aşağıdaki bağlantı üzerinden erişebilir, biriminiz adına
  girilen verileri izleyebilir **ve gerektiğinde düzenleyebilirsiniz**:". Hatırlatma metni ("…incelemeniz için ilgili
  bağlantı…") değişmez. Banka onaylamazsa cümle aynen kalır; buton yine çalışır.

### Tamamlanma (`share-holder-authorised-completed.html`) — yeni buton
- **Yeri:**
  - Teşekkür paragrafından ("…iş birliğiniz için teşekkür ederiz.") sonra, iletişim bloğundan
    (`th:block th:if="${not #lists.isEmpty(contacts)}"`) ve imzadan önce.
  - Butonun üstünde tek bir giriş cümlesi bulunur.
  - Bütün blok `th:if="${formUrl}"` içindedir: link üretilemezse cümle ve buton çıkmaz (davetteki desen).
- **Giriş cümlesi (yeni, banka onayına):**
  - **Seçenek A — önerilen, yetkili geri çekebiliyorsa:** "Biriminiz adına iletilen verilere aşağıdaki bağlantı
    üzerinden erişebilirsiniz. Değişiklik gerekmesi hâlinde, son teslim tarihine kadar raporu geri çekerek
    düzenleyebilirsiniz:"
  - **Seçenek B — yetkili geri çekemiyorsa:** "Biriminiz adına iletilen verilere aşağıdaki bağlantı üzerinden
    erişebilirsiniz:"
  - Hangisinin kullanılacağı Açık soru S-3'e bağlıdır: tamamlanmış raporda token linki yalnız "Raporunuz gönderildi"
    sayfasını ve (süre dolmadıysa) "Raporu geri çek" düğmesini açar. İçerik bu sayfada okunamaz. Platform
    kullanıcısı yetkili `/auth/login` üzerinden şirket portalına gider; orada tamamlanmış rapor okunur.
- **Buton metni:** Davetle aynı. "VakıfBank {period} Entegre Faaliyet Raporu – Veri Toplama Formu". Ayrı bir metin
  icat edilmez; yetkili üç e-postada aynı düğmeyi görür.
- **Şablon değişkeni:** `formUrl` (davetteki gibi). Başlık yorumundaki "Değişkenler" satırına eklenir.

### Formda "yetkili olarak girdiniz" ibaresi — önerilmez
Gerekçeler:
1. **Tutarlılık.** LDAP akışında yetkili zaten platform kullanıcısıdır ve şirket portalında bu ibare olmadan çalışır.
   Yalnız token yolunda ibare göstermek iki girişi farklılaştırır. İki yolda da göstermek için sunucunun "bu
   oturum/token yetkiliye ait" bilgisini döndürmesi gerekir. Bunun KK'si yoktur.
2. **Bağlamı e-posta kuruyor.** Davet metni yetkiliye zaten "biriminiz adına girilen veriler" diyor. Form birimin
   ortak formudur ve yetkiliye özel bir davranışı yoktur (KK-14: aynı form, aynı kurallar).
3. **İz madde 11'de.** Kimin gönderdiği sürüm listesindeki "Gönderen" alanında görünür. Yetkili göndermişse adı
   orada yazar.

Risk: yetkili, "Formu Gönder"in bütün birim adına gönderdiğini fark etmeyebilir. Faz 1'in gönderim onay penceresi
bunu zaten soruyor. Kullanıcı yine de isterse hazır metin şudur:
- Yer: portal başlığının altında `Alert severity="info"`.
- tr: "Bu formu biriminizin yetkili kişisi olarak görüntülüyorsunuz. Yaptığınız değişiklikler birimin formuna
  kaydedilir."
- en: "You are viewing this form as your unit's authorised person. Your changes are saved to the unit's form."
- Gerektirdiği sunucu alanı: `company-info`'ya `authorisedPerson: boolean`. KK eklenmeden yapılmaz.

---

## Excel / PDF / Word çıktısı
- Yeni çıktı yok.
- Madde 3'te bölümdeki tablo mevcut Word yolundan (`HtmlToWordConverter`) basılır; düzen değişmez (KK-6, QA doğrular).
- Madde 11'de sürümün dışa aktarımı (Word/PDF) kapsam dışıdır; KK'de yok.

## KK eşlemesi
| KK | Karşılayan tasarım öğesi |
|---|---|
| KK-6 | B: bayrakla tablo düğmesi, `ANSWER_*` ayarları, salt okunur durum, Word yolu |
| KK-7 | B: 10×50 editör sınırı + `errors.tableLimit`, "dolu hücreli tablo içeriktir" boşluk kuralı, `emptyTableHint` |
| KK-8 | B: `quillToTiptap` ile açılış, yüklemede taslak sayılmaması (Kaydet pasif, kaydedilmemiş listesinde yok) |
| KK-14 | C: üç yetkili e-postasında `formUrl` her zaman dolu → buton; tamamlanma şablonuna buton bloğu |
| KK-15 | A: sürüm şeridi, "İlk gönderim" / "Geri çekildi" / "Geçerli" çipleri, kopya kipi, iç paydaş notları, eski gönderim boş durumu |
| KK-16 | A: kopya kipinde hiçbir yazma/aktarma denetimi yok, yetkisiz durumu, API §4 (yazma ucu yok) |

## Açık sorular
- [ ] **S-1 (kullanıcı):** Rapor detayında varsayılan görünüm "Güncel içerik" mi olsun (öneri; aktarma akışı bozulmaz),
      yoksa analiz varsayımındaki gibi "son gönderim" mi? Yalnız varsayılan değişir.
- [ ] **S-2 (İş Analisti):** Sorular sekmesinde kopyadaki cevabın şirket cevabından farklı olduğunu gösteren çip
      ("Şirket cevabı farklı") istenirse KK eklenmeli. Öneri: bu fazda yok.
- [ ] **S-3 (kullanıcı/banka + yetki-denetcisi):** Yetkilinin kişisel token linki, birimin gönderdiği raporu **geri
      çekebilir** mi? Tamamlanma e-postasındaki cümle (Seçenek A/B) buna bağlı. IK-8 düzenlemeye izin veriyor; tamamlanmış
      raporda düzenleme yalnız geri çekmeyle mümkün.
- [ ] **S-4 (banka):** Davet cümlesine "ve gerektiğinde düzenleyebilirsiniz" eki ile tamamlanma e-postasına eklenen
      giriş cümlesinin onayı. B-12a'daki iletişim cümlesiyle birlikte sorulabilir.
- [ ] **S-5 (PY):** Sürüm içeriği tek istek mi, tablolar ayrı uçtan mı (boyut)? FE iki yola da uyar.
