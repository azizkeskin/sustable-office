# 07 — Kod İncelemesi: IS-202612041519 bekleyen-onay-govde-ve-tur

Yazan: Kod İnceleyici · İncelenen: `sustable-backend`, dal `feature/IS-202612041519-bekleyen-onay-govde-ve-tur`,
worktree `is-202612041519`; commit yok → `git diff develmaster` (3 dosya, +68/−27) + izlenmeyen
`PendingEmissionApprovalIntegrationTest.java` (402 satır). `mvn` koşulmadı (talimat); bulgular kod okumasına ve
geçici dizindeki `git merge-file` denemesine dayanır.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | `PendingEmissionApprovalService.java:548-558` (`bulkApprovePending`) + `EmissionCalculateOrchestrator.java:161-172` (`listExistEmission` → `deleteCorporateEmissionForReplace`); kök neden `PendingCompanyEmissionRepository.java:41` | IK-2 ile aylık ve yıllık bekleyen kayıtlar artık birlikte bekliyor; onayda sonuç **onay sırasına** bağlı ve kayıp sessiz. `develmaster`'da bu iki tür aynı anahtar için hiç birlikte bekleyemediğinden onay akışı tür değiştirme yoluna giremiyordu; yol bu işle açıldı. Senaryo 1 (kod okumasıyla doğrulandı, test koşulmadı): `bulk-approve ids=[2024-03, 2024, 2024-01, 2024-02]` → 03 yazılır, yıllık 03'ü siler, 01 yıllığı siler, 02 yazılır. Yanıt `successCount=4`, dört bekleyen kayıt `APPROVED`, ana tabloda yalnız 01 ve 02 kalır; **onaylanmış Mart verisi yok**, yıl toplamı eksik. Aynı sonuç ardışık tekil onaylarda da çıkar. Senaryo 2 (olası; FE'nin id sırasına bağlı): veri girişçisi önce yıllık, sonra düzeltme olarak 12 aylık gönderir; `/list` `createDate desc` sıralı olduğundan "tümünü seç → onayla" `[12…01, yıllık]` sırasıyla giderse 12 aylık yazılıp en sonda **eski yıllık** hepsini siler. Eski davranışta yıllık gönderimde kapanırdı ve aylıklar kalırdı. KK-6 yalnız iki kayıtlı (1 yıllık + 1 aylık) durumu tarif ediyor; karışık sıralı çok aylı durum ne analizde ne testte var. | Karar İş Analisti/kullanıcıda (KK-6 kapsamı): (a) `bulk-approve` aynı tesis/kaynak/step4/yıl için hem yıllık hem aylık id içeriyorsa o anahtarı işlemesin (`failedIds` ya da hata kodu) — onaylayan türü bilerek seçsin; ya da (b) bir tür onaylandığında aynı anahtarın diğer türdeki bekleyenleri `CANCELLED` yapılsın; en azından (c) dokümana ve FE'ye açık uyarı + karışık sıra testi. Seçilen kurala göre KK eklenmeli. İlgili: is-analisti → backend-developer. |
| B-2 | önemli | `PendingEmissionApprovalService.java:443-450` (`approvePending`); `docs/PENDING_EMISSION_APPROVAL_API.md:~288` | `feature/IS-202612041225-…` ve `feature/IS-202612041518-…` (1518, 1225'in üstüne kurulu; ortak iki dosya iki dalda birebir aynı) ile birleştirme **çakışıyor** (ayrıntı aşağıda). İki risk: (1) Diğer dalların `approvePending`'i hâlâ `approveRequest.getApprovalReason()` çağırıyor; çakışma onların lehine çözülürse G-2 NPE'si geri gelir (`approveWithoutBody` testi yakalar). (2) Anlamsal: 1225'in `ReplacedEmissionCollector`'ı "aynı istekte oluşturulup aynı istekte silinen" kaydı `replacedEmissions`'a almıyor (`savedIds`). Bu işin açtığı karışık tür toplu onayında (KK-6: `[yıllık, aylık]`) silinen yıllık tam bu tanıma giriyor → yanıt `successCount=2, replacedEmissions=[]`; 1225'in "silinen kayıt bildirilir" vaadi B-1 senaryolarında boş kalır. | Birleştirme sırası: 1225 → 1518 → bu dal. Çözüm: `String approvalReason = approveRequest != null ? … : null;` korunur, `doApprove(id, companyId, approveRequest, approvalReason, replacedCollector)` çağrılır, dönüş `EmissionSaveResultDto`; dokümanda `success` + `replacedEmissions` örneği (karşı taraf) alınır. Birleştirme sonrası bu dalın 9 testi + 1225/1518 testleri birlikte koşulmalı. (2) için B-1 kararıyla birlikte ele alınmalı: toplu onayda `savedIds` dışlaması ya kaldırılır ya da B-1(a)/(b) ile senaryo ortadan kalkar. İlgili: backend-developer (birleştirmeyi yapan). |
| B-3 | küçük | `PendingEmissionApprovalIntegrationTest.java:308-316`, `:225-229` | Test boşlukları (QA H-1…H-3 ile örtüşür): KK-6 toplu onay testi `status().isOk()` doğrulamıyor; yetki testinin ikinci isteğinde HTTP durumu doğrulanmıyor; analizdeki "gövdesiz onayda veri kilidi ve zaten işlenmiş kontrolü eskisi gibi" uç durumu için test yok; aynı istekte çok dönemli yeniden gönderim (`[01, 02]` → `[01, 02]`) ve başka kullanıcının kaydının kapanması test edilmiyor; `list/my` HTTP yerine servis üzerinden çağrılıyor (ROLE_ADMIN_COMPANY `DATA_ENTRY_ROLES` içinde, HTTP ile de çağrılabilirdi). | `andExpect(status().isOk())` / `isBadRequest()` eklenmeli; B-1 kararı sonrası karışık sıra testi zorunlu, diğerleri isteğe bağlı. İlgili: backend-developer. |
| B-4 | küçük | `docs/PENDING_EMISSION_APPROVAL_API.md:329`, `:465-466` | Düzeltme yarım: onay yanıtı `success` yapıldı ama ret yanıtı örneği hâlâ `"value": true` (`rejectPending` de `BooleanDto` döner → `success`). "Genel hata yanıtı" örneği hâlâ `"code": "ERR237"` / `"message"`; gerçek alanlar `errorCode` / `errorMessage` (`RestResponseError`), kod `ERR250`. | Üç satır düzeltilsin. İlgili: backend-developer. |
| B-5 | küçük | `docs/PENDING_EMISSION_APPROVAL_API.md:299`, `:454`; `PendingEmissionApprovalService.java:837-847` | `ERR251` pratikte dönmez: işlenen her kayıt (`APPROVED`/`REJECTED`/`CANCELLED`) `isDeleted=true` yapılıyor, `findByIdAndCompanyId` `isDeleted=false` istiyor → ikinci onay/ret `ERR250` alır. Doküman satırı "Zaten işlenmiş → ERR251" FE'yi yanıltır (önceden var olan davranış; bu işte satır yeniden yazıldı). | Dokümanda "işlenmiş kayıt da `ERR250` döner; `ERR251` şu an erişilemez" notu ya da ayrı işte `findAndValidatePending`'in silinmiş kaydı da yükleyip `ERR251` vermesi. İlgili: backend-developer. |
| B-6 | küçük | `docs/PENDING_EMISSION_APPROVAL_API.md:512-513` | "Aynı yıl için onaylı kayıt varsa (hangi tür olursa olsun) `ERR147`" ifadesi koddan geniş: `isExistEmission` yalnız aynı dönemin ya da **farklı türün** onaylı kaydında engeller; onaylı `2024-04` varken `2024-03` gönderimi serbesttir. | "Aynı dönemin ya da farklı türün (aylık ↔ yıllık) onaylı kaydı varsa" diye düzeltilsin. İlgili: backend-developer. |
| B-7 | küçük | `docs/architecture/calculation.md:71-72`; `PendingCompanyEmission.java:70-71` | Mimari doküman hâlâ "aynı dönemin eski bekleyenleri soft-delete + REJECTED" diyor; entity javadoc'u `month` için "'0' gelen kayıt ay bazlı kayıtları da siler; tersi de geçerlidir" diyor. İkisi de yeni kuralla çelişiyor (`AGENTS.md`: davranış değişikliği aynı değişiklikte ilgili dokümana işlenir). | İki yer güncellensin (`CANCELLED`, yalnız aynı dönem). 1225/1518 de `calculation.md`'ye satır ekliyor; birleştirmede dikkat. İlgili: backend-developer. |

### İstenen kontrollerin sonucu
- **`findDuplicates` (`p.month = :month`):** Aynı istekte çok dönem → her öğe yalnız kendi ayını kapatır; aynı dönem
  istekte iki kez gelirse ikincisi ilkini kapatır (JPQL öncesi otomatik flush). Yıllık ↔ yıllık `'0' = '0'` ile eşleşir.
  Sorgu `idx_pce_dedup` (… period, month, status) indeksine birebir oturuyor; eski `OR` koşuluna göre daha seçici.
  Ay biçimi: `"2024-3"` → `"3"`, `"03"` ile eşleşmez (G-4, kapsam dışı; eski sorguda da aylık ↔ aylık böyleydi, gerileme
  yok). 1518 birleşince `calculateAndSave` dönemi normalize ettiğinden yeni kayıtlar iki haneli olur; eski tek haneli
  bekleyen satırlar kapanmaz.
- **NPE/500 (G-1 benzeri):** Onay yolunda tetiklenmiyor. `doApprove` her çağrıda tek dönem kaydeder;
  `createCorporateEmissionTotal(Wtt)` grubu (WTT dahil) bellekteki yönetilen entity'ye atadığından aynı transaction'daki
  sonraki `deleteCorporateEmissionForReplace` `emissionGroup`'u dolu bulur. G-1 yalnız tek `saveCorporateEmission`
  çağrısında iki tür birlikteyken oluşur (1518'in konusu).
- **`CANCELLED` okuma yolları:** `/list` (`buildSpec`: `status = PENDING` + `isDeleted = false`) dışarıda; `/list/my`
  (`PendingCompanyEmissionDao` liste ve sayım: `status <> 'CANCELLED'`, `status=CANCELLED` parametresiyle bile boş);
  `performance-report` ve `/my` (`countByStatus` gruplar, servis yalnız APPROVED/REJECTED/PENDING okur → toplamda da
  yok); `findPendingArgumentHistory` dört sorgu (`status = 'PENDING'` + `is_deleted = false`); `downloadDocument` ve
  onay/ret (`findByIdAndCompanyId`, `isDeleted = false` → `ERR250`). Sızıntı yok. Tabloda `status` için CHECK kısıtı yok.
- **Doküman ↔ kod:** `success` alanı (`BooleanDto.success`), `ERR250`/`ERR251` sabitleri, yeniden gönderim tablosunun
  dört satırı, `CANCELLED` açıklaması, onay gövdesi alanları (`description`, `period`, `approvalReason`) koda uygun.
  Sapmalar: B-4, B-5, B-6.
- **KK karşılığı:** KK-1…KK-6 kodda ve testte karşılanıyor; testler durum kodunun ötesinde DB satırlarını doğruluyor,
  eski kodda 8/9'unun kırıldığı geliştirici raporunda belirtilmiş. KK dışı davranış eklenmemiş, kapsam dışı
  biçimlendirme yok. Migration yok, gerekmiyor.

### Birleştirme denemesi (`git merge-file -p`, geçici dizin; worktree'lere dokunulmadı)
Taban üç dalda da `5d647b78`. Ortak dosyalar: `PendingEmissionApprovalService.java`,
`docs/PENDING_EMISSION_APPROVAL_API.md` (`PendingCompanyEmissionRepository` ve test dosyası diğer dallarda yok; test id
aralıkları çakışmıyor: 8_877 / 8_879 / 8_881).
- **Java: 1 çakışma** — `approvePending` gövdesi (bizde null güvenli gerekçe, onlarda `ReplacedEmissionCollector`).
  `savePending`, javadoc ve `bulkApprovePending` değişiklikleri temiz birleşiyor.
- **Doküman: 1 çakışma** — onay yanıtı örneği (`"success": true` ↔ `success` + `replacedEmissions`). Baştaki iki
  "Değişiklik" notu temiz birleşiyor (arada boş satırla iki ayrı alıntı bloğu oluyor; birleştirilebilir).
- Birleşim sonrası test dosyası derlenir görünüyor (`savePending`, `populateRequest`, `calculateEmission` imzaları
  aynı; `EmissionSaveResultDto extends BooleanDto` → `$.body.content.success` geçerli); koşularak doğrulanmalı.

### Kapsam dışı gözlem (olası, önceden var)
- Değiştirme yolunda `emission_compare.current_emission` çift sayılıyor olabilir: `saveCorporateEmission`
  `updateEmissionCompare(companyId)` ile toplamı yeniden hesaplar (yeni kayıt dahil), ardından `doApprove` →
  `updateEmissionCompare(pending, …)` aynı emisyonu `saveEmissionCompare` ile bir kez daha ekler (doğrudan
  `calculateAndSave` yolunda da aynı). Bu işle onay akışında değiştirme yolu daha sık çalışacak. Doğrulama: KK-6
  testinde onay sonrası `emission_compare.current_emission` = ana tablodaki canlı kayıtların toplamı mı?

## Yetki denetimi (backend)
`yetki-denetcisi` kontrol listesi elle uygulandı; **bulgu yok**.
- Yeni/değişen uç yok. `approve`, `bulk-approve`, `reject`, `bulk-reject`, `performance-report`, belge indirme:
  `hasAccessCompany(#companyId)` + `USER_ROLES` (denetçi ve veri girişçisi yazma ucuna giremez); `list/my`,
  `performance-report/my`: + `checkCompanyAndFacility` + `DATA_ENTRY_ROLES`.
- IDOR: `id` her yolda `findByIdAndCompanyId(id, companyId)` ile yükleniyor; `findDuplicates` şirket + tesis + kaynak
  kapsamlı. Kullanıcı filtresi yok (IK-3 gereği bilinçli): kapatabilen kişi `calculateAndSave`'deki `hasAccessFacility`
  ve `validateGhgSourceAccess`'ten geçmiş olmalı. Test: başka şirket → 403; kendi şirketiyle başkasının kaydı → `ERR250`.
- Veri kilidi: `@CheckDataLock` yok ama `doApprove` `dataLockService.validateNotLocked(CARBON)` çağırıyor; gövdesiz
  yolda da aynı satırlardan geçer. Önceden var: dönem sayıya çevrilemezse kontrol yalnız `log.warn` ile atlanıyor.
- Soft-delete: `PendingCompanyEmission`'da `@SQLRestriction` yok (bilinen durum); değişen sorgu `isDeleted = false`
  filtreli, kapatma `isDeleted = true` + `CANCELLED` ile yapılıyor.

## Tur 2 — yeniden inceleme (analiz rev. 2, "Eski kurala dön")

İncelenen: aynı worktree, commit yok → `git diff develmaster` (5 dosya, +98/−30) + izlenmeyen test dosyası (9 test).
Kapsam: B-1…B-7 ve rev. 2 değişiklikleri. `mvn` koşulmadı (Direktör tam turu koşuyor); geliştirici raporuna göre
sınıfın 9 testi yeşil.

### Tur 1 bulgularının durumu
| # | Durum | Doğrulama |
|---|---|---|
| B-1 | kapandı | `findDuplicates` sorgusu `develmaster` ile birebir aynı (`:month = '0' OR p.month = '0' OR p.month = :month`); diff'te yalnız javadoc var. Yeni gönderim farklı türdeki bekleyeni yine kapatıyor, bu yüzden aynı anahtar için aylık + yıllık birlikte bekleyemiyor ve karışık tür onayı normal akışta oluşamıyor. Bu işin tek davranış farkı: kapanan kayıt `REJECTED` yerine `CANCELLED`. Testler: `monthlyCancelsYearly` (`0:CANCELLED:true`, `03:PENDING:false`), `yearlyCancelsMonthly`. KK-6 testleri kaldırılmış (KK kalktı). |
| B-2 | açık, kodla çözülmez — not yeterli | Aşağıda. |
| B-3 | kapandı | Yetki testinin ikinci isteğine `status().isBadRequest()` eklendi; `approveWithoutBodyTwice` (ikinci gövdesiz onay 400 + `ERR250`, kayıt `APPROVED`, ana tablo değişmez); KK-7 `multiPeriodResubmitCancelsOnlyItsMonths` (çok dönem + başka kullanıcının kaydı, tam satır listesi doğrulanıyor); yıllık senaryoda liste/performans kontrolü (`assertListedAndNotRejected`). Kalan, isteğe bağlı: gövdesiz onayda veri kilidi testi yok (kod yolu değişmedi); `list/my` hâlâ servis üzerinden çağrılıyor. |
| B-4 | kapandı | Ret yanıtı örneği `success`; genel hata örneği `errorCode`/`errorMessage` + `ERR250` (`RestResponseError` alanlarıyla uyumlu). |
| B-5 | kapandı | Onay hata tablosu ve hata kodları tablosu "işlenmiş kayıt `ERR250` alır, `ERR251` şu an dönmez" diyor; `approveWithoutBodyTwice` bu davranışı sınıyor. |
| B-6 | kapandı | `ERR147` notu "aynı dönemin ya da farklı türün onaylı kaydı" + örnek; `isExistEmission` ile uyumlu. |
| B-7 | kapandı | `docs/architecture/calculation.md` onay maddesi ve `PendingCompanyEmission.month` javadoc'u yeni kuralı anlatıyor. |

### Rev. 2 kontrolü
- **KK karşılığı:** KK-1 (`approveWithoutBody`, `approveWithoutBodyTwice`), KK-2 (`approveWithBody`), KK-3
  (`monthlyCancelsYearly`), KK-4 (`yearlyCancelsMonthly`), KK-5 (aylık + yıllık, liste ve ret sayısı), KK-7
  (`multiPeriodResubmitCancelsOnlyItsMonths`) kodda ve testte karşılanıyor. Testler DB satırlarını (status,
  is_deleted, sıra) doğruluyor; boş doğrulama yok. KK dışı davranış ve kapsam dışı biçimlendirme yok.
- **Doküman:** "Değişiklik" notu, genel akış maddesi, onaydaki tür notu ve yeniden gönderim tablosunun beş satırı
  koda uygun. `/list/all` → `GET /list/my` düzeltmesi, `period` zorunluluğu, `status` filtresi ve yetki satırı
  (`DATA_ENTRY_ROLES` + `checkCompanyAndFacility`) controller ile birebir.
- **`CANCELLED` okuma yolları ve yetki:** Tur 1 sonucu geçerli (sorgular ve uçlar değişmedi); yetki bulgusu yok.

### Yeni bulgu (Tur 2)
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| T2-1 | küçük | `docs/PENDING_EMISSION_APPROVAL_API.md` durum tablosu (`CANCELLED` satırı) | Açıklama yalnız "aynı dönem yeniden gönderildiği için" diyor; rev. 2'de farklı tür (aylık ↔ yıllık) gönderimi de `CANCELLED` yapıyor. Aynı dosyanın başındaki "Yetki: tüm endpoint'ler `ROLE_ADMIN` veya `ROLE_USER`" satırı da `list/my` bölümüyle (veri girişçisi) çelişiyor (önceden var). | "Yerine yenisi (aynı dönem ya da farklı tür) gönderildiği için" yazılsın; isteğe bağlı, birleştirmeyi durdurmaz. İlgili: backend-developer. |

### B-2 — birleştirme notunun değerlendirmesi
`05-gelistirme-backend.md` "B-2 — birleştirme notu" **yeterli**: sıra (1225 → 1518 → bu dal), çözüm (null güvenli
`approvalReason` korunur; `doApprove(…, approvalReason, replacedCollector)` ve `EmissionSaveResultDto` alınır; dokümanda
`success` + `replacedEmissions` örneği alınır), körlemesine çözümde G-2'nin geri geleceği ve bunu yakalayan iki test,
birleştirme sonrası birlikte test koşusu yazılı. Tur 2 dosyalarıyla deneme yinelendi (`git merge-file -p`, geçici dizin):
- `PendingEmissionApprovalService.java`: 1 çakışma (`approvePending` gövdesi), Tur 1 ile aynı.
- `docs/PENDING_EMISSION_APPROVAL_API.md`: 1 çakışma (onay yanıtı örneği), Tur 1 ile aynı.
- `docs/architecture/calculation.md`: 1518 ile çakışma yok (not "satırlar korunmalı" diyor; elle iş gerekmiyor).
- B-2 (2) (toplu onayda `savedIds` dışlaması) rev. 2 ile bu dal yüzünden ortaya çıkmıyor; notun bu tespiti doğru.
Eksik tek şey yer: not yalnız iş dosyasında. Direktör, Onay kapısı 2'de birleştirmeyi yapana bu notu iletmeli
(1225/1518 iş klasörlerine ya da commit mesajına bir satır atıf yeterli).

### Kapsam dışı gözlemler (önceden var, bu işle değişmedi)
- "Aylık + yıllık birlikte beklemez" kuralı yalnız `savePending` sırasıyla sağlanıyor; DB kısıtı ya da kilit yok.
  Aynı anahtara eşzamanlı iki gönderim ikisini de `PENDING` bırakabilir (olası; `develmaster`'da da böyle).
- Aynı istekte `[2024, 2024-03]` gelirse yıllık kayıt oluşup aynı istekte aylık tarafından `CANCELLED` yapılır;
  1518 birleşince `calculateAndSave` bunu `ERR580` ile baştan reddeder.
- Tur 1'deki `emission_compare` çift sayım gözlemi geçerliliğini koruyor (doğrulanmadı).

## Sonuç
**onaylandı** (Tur 2) — kritik 0, önemli 0 açık kod bulgusu; küçük 1 (T2-1, isteğe bağlı). KK-1…KK-5 ve KK-7
karşılanıyor, yetki denetimi temiz. Koşullar: Direktör'ün tam `mvn -o test` turu temiz çıkmalı; B-2 birleştirme notu
Onay kapısı 2'de uygulanmalı (1225 → 1518 → bu dal, birleştirme sonrası üç işin testleri birlikte).

Tur 1 sonucu (kayıt için): düzeltme gerekli — kritik 0, önemli 2 (B-1, B-2), küçük 5.
