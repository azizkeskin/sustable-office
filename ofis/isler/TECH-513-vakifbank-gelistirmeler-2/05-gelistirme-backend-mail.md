# 05 — Geliştirme Raporu (backend-mail): TECH-513 vakifbank-gelistirmeler-2

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend-mail.md`

- **Depo / worktree:** `sustable-backend` · `/mnt/dev/dev/git/custom/sustable/app/sustable/sustable-backend/.claude/worktrees/tech-513-mail`
- **Dal:** `feature/TECH-513-vakifbank-mail` (taban: yerel `vakifbank`; yalnız `vakifbank`'a birleşir). Commit yok.
- **Görevler:** G-6 (madde 4, 7, 8a)

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-13 | Üç yetkili şablonunda "Değerli Müdürümüz," → "Değerli Yöneticimiz,". "Müdürlüğümüz" ve "Sürdürülebilir Bankacılık Müdürlüğü" (kurum adı) değişmedi. Testlerdeki 3 assert `assertHitap` ile "Değerli Yöneticimiz," var / "Müdürümüz" yok olarak güncellendi. | `templates/share-holder-authorised.html`, `share-holder-authorised-reminder.html`, `share-holder-authorised-completed.html`, `SendEmailServiceShareHolderTest` |
| KK-11 | `sendEmailWithHtmlTemplate`'in iki overload'una (tekli alıcı ve BCC) `boolean highPriority` eklendi; eski 4 parametreli imzalar `false` ile aynen duruyor (diğer çağıranlar değişmedi). `true` iken `markHighPriority`: `MimeMessageHelper.setPriority(1)` (`X-Priority: 1`), `Importance: High`, `X-MSMail-Priority: High`. `true` geçiren yalnız iki nokta: `sendInternalShareHolderEmail` (ESG/TSRS davet + hatırlatma; birim ve yetkili şablonları buradan seçiliyor) ve `sendShareHolderAuthorisedCompleted`. Böylece TSRS ikizleri de kapsanıyor. Dış paydaş, şifre sıfırlama, submitted/withdrawn, GHG vb. değişmedi. | `service/organization/user/SendEmailService.java` |
| KK-12 | Yeni `ShareHolderMailProperties` (`@ConfigurationProperties(prefix = "sustable.mail.share-holder")`, `GeoIpProperties` deseni): `contacts` tek metin (`Ad Soyad <e-posta>; …`), varsayılan boş; bağlamada bir kez `Contact{name,email}` listesine ayrıştırılır (bkz. İnceleme düzeltmeleri B-4). `activeContacts()` tanım sırasıyla geçerli kişileri döner, boş ad `null`. Aynı iki noktada Thymeleaf context'ine `contacts` veriliyor. Ortak parça `share-holder-contacts.html` (`th:fragment="contacts"`, liste boşsa hiç basılmaz): her kişi için "**Ad Soyad** – e-posta" (`mailto:` bağlantısı), satır içi stil, görsel yok. Birim davet/hatırlatma ve yetkili davet/hatırlatma şablonlarında parça mevcut iletişim cümlesinin hemen altına `th:replace` ile kondu. Tamamlanma şablonunda iletişim cümlesi yoktu: liste doluyken "Her türlü soru ve destek ihtiyacınızda Sürdürülebilir Bankacılık Müdürlüğü ekibimizle iletişime geçebilirsiniz." cümlesi + liste imzadan önce görünür; liste boşken şablon bugünkü gibi. | `ShareHolderMailProperties.java` (yeni), `templates/share-holder-contacts.html` (yeni), 5 şablon, `SendEmailService.java` |

### Vakıfbank değerleri nereye kondu
İnceleme sonrası güncel hâli aşağıda; ilk sürümdeki `extraEnv` ve indeksli liste B-4/B-5 ile değişti.
- `helm/sustable-backend/values.yaml` → ayrı anahtar `shareHolderMailContacts` (tek metin, üç kişi: Elif Güner, Hatice
  Kübra Tekatlı, Kaan Efe Kara; `@vakifbank.com.tr`). `templates/deployment.yaml` bunu container env'ine
  `SUSTABLE_MAIL_SHAREHOLDER_CONTACTS` olarak yazar; boşsa değişken hiç eklenmez. `extraEnv` yeniden `[]` oldu.
- `vakifbank-release.yml` yalnız `.env.[]` ve `image` alanlarını değiştirdiği için anahtar teslim dosyasına
  (`values-<env>.yaml`) gerçek değeriyle gider.
- `application-default.properties`: `sustable.mail.share-holder.contacts=${SUSTABLE_MAIL_SHAREHOLDER_CONTACTS:}`
  (varsayılan boş) ve biçim açıklaması (ASCII yorum). Gizli bilgi yok.
- Türkçe karakterli değerler: `eclipse-temurin:17-jdk` imajı `LANG/LC_ALL=en_US.UTF-8` tanımlı; JVM env'i UTF-8 okur.

## Doğrulama
- Derleme: `mvn -o -q -DskipTests compile` → hatasız.
- `mvn -o test -Dtest='SendEmailService*,ShareHolderMailPropertiesTest'` → ilk turda 29, inceleme düzeltmesinden sonra **38 test, 0 hata** (BUILD SUCCESS). Yeni testler:
  - Yüksek öncelik (KK-11): 9 iç paydaş maili (birim davet ESG token / TSRS BCC, birim hatırlatma ESG / TSRS, yetkili davet ESG / TSRS, yetkili hatırlatma ESG / TSRS, tamamlanma): `X-Priority=1`, `Importance=High`, `X-MSMail-Priority=High`. Dış paydaş daveti, dış paydaş hatırlatması, şifre sıfırlama, GHG bildirimi: üç başlık da yok.
  - İletişim listesi (KK-12): liste doluyken 9 mailin hepsinde ad, `href="mailto:..."` ve e-posta görünür, sıra korunur, liste iletişim cümlesinden sonra gelir, tamamlanmada iletişim cümlesi eklenir. Liste boşken `mailto:` yok, tamamlanmada ek cümle ve `<a ` yok. Boş e-postalı kişi atlanır, boş adlıda yalnız e-posta yazılır. Dış paydaş/diğer mailler listeyi almaz.
  - Hitap (KK-13): yetkili davet, hatırlatma, tamamlanma testlerinde "Değerli Yöneticimiz," var, "Müdürümüz" yok.
  - `ShareHolderMailPropertiesTest`: bkz. İnceleme düzeltmeleri.
- Etkilenen diğer birim testleri: `mvn -o test -Dtest='ShareHolderAuthorisedPersonMailServiceTest,GhgSourceNotificationOrchestratorTest'` → 18 test, 0 hata.
- Entegrasyon testleri `SendEmailService`'i `@MockBean` ile kullanıyor; public imzalar değişmedi. Tam tur çalıştırılmadı.

## Sözleşmeden sapma
Yok (Faz 1'de API değişikliği yok).

## Açık noktalar
- Tamamlanma mailine eklenen iletişim cümlesi (B-12a; Direktör: kullanıcı onayına gidecek, şimdilik kalıyor) ("Her türlü soru ve destek ihtiyacınızda Sürdürülebilir Bankacılık Müdürlüğü ekibimizle iletişime geçebilirsiniz.") bankanın onayladığı metinde yoktu; liste doluyken görünür. Banka onayı alınmalı.
- Şablon başlık yorumlarında "birim müdürü" ifadesi (yalnız HTML yorumu, maile basılmaz) bırakıldı. Ancak HTML yorumları üretilen mail gövdesinde de yer alıyor (mevcut davranış).
- Kapsam dışı bırakılanlar: `ldap-share-holder-user-invite.html` (LDAP ile açılan birim kullanıcısının platform daveti) öncelik ve iletişim listesi almadı. Görev tanımındaki 5 tür kapsandı; istenirse aynı iki satırla eklenebilir.
- Plandan sapma notunun devamı: property sınıfı ve öncelik altyapısı yalnız bu dalda. Genel dala (`develmaster`) taşınması ayrı iş.
- Outlook'ta gerçek görünüm (önem işareti, liste düzeni) yerel SMTP / `efr-test-ortami` ile QA'da kontrol edilmeli.

## İnceleme düzeltmeleri (07-inceleme.md)
| No | Düzeltme | Dosyalar |
|---|---|---|
| B-4 | İndeksli liste bağlaması (`contacts[i].name/email`) kaldırıldı. Kişi silinince kalan indeks boşluğu açılışta `UnboundConfigurationPropertiesException` veriyordu. Yeni biçim tek metin: `SUSTABLE_MAIL_SHAREHOLDER_CONTACTS="Ad Soyad <e-posta>; Ad Soyad <e-posta>"`. Ayraç `;` ya da satır sonu, adsız `e-posta` da geçerli. `setContacts(String)` bağlamada bir kez ayrıştırır. Boş girdi atlanır. Bozuk girdi (açılı ayraç eksik/fazla, boşluklu, alan adında nokta yok, `?`/tırnak içeren adres) sıra numarasıyla WARN loglanıp atlanır; uygulama her durumda açılır. **Neden liste biçimi tutulmadı:** liste tutulursa aynı açılış hatası yolu açık kalır, iki biçim de belgelenmek zorunda kalırdı. Tek kaynak daha basit. Eski indeksli değişkenler artık yok sayılıyor ve hata vermiyor (test var). | `ShareHolderMailProperties.java`, `application-default.properties` |
| B-4 (helm) | `extraEnv`'deki 6 değişken kaldırıldı; tek değişken ayrı bir chart anahtarından (`shareHolderMailContacts`) üretiliyor. | `helm/sustable-backend/values.yaml`, `templates/deployment.yaml` |
| B-5 | Ayrı anahtar sayesinde önceki sürümün values dosyasındaki `extraEnv: []` listeyi ezmiyor. Anahtar values dosyasında yoksa chart varsayılanı geçerli: `helm template -f` ile eski biçimli dosya denendi, değişken çıktıda var. Teslim notu `helm/sustable-backend/README.md` §8'e eklendi: biçim, kişi ekleme/çıkarma, boş/bozuk girdi davranışı, **yükseltme notu** (ek adım gerekmez; değiştirmek için anahtarı kendi values dosyasına ekleyin ya da `--set-string`) ve kurulum sonrası doğrulama komutu. | `helm/sustable-backend/README.md` |

Testler (TDD; önce yazıldı):
- `ShareHolderMailPropertiesTest` (12 test):
  - Varsayılan boş.
  - Tek env değişkeni sırayla bağlanır (`SystemEnvironmentPropertySource`).
  - Eski indeksli ve boşluklu değişkenler (0 ve 2) bağlamayı düşürmez.
  - Boş girdiler boş liste verir: `null`, `""`, `"   "`, `";"`, `" ; ;\n"`, `"\n\n"`.
  - Boşluk kırpma, satır sonu ayracı ve adsız e-posta.
  - Bozuk girdiler (8 tür) atlanır, geçerliler sırayla kalır.
  - Dönen liste değiştirilemez.
- `SendEmailServiceShareHolderTest` iletişim testleri yeni metin biçimine geçirildi.

Doğrulama:
- `mvn -o -q -DskipTests compile` hatasız.
- `mvn -o test -Dtest='SendEmailService*,ShareHolderMailPropertiesTest'` → 38 test, 0 hata. Bozuk girdi testlerinde WARN satırları logda görülüyor.
- `helm lint helm/sustable-backend` → 0 hata.
- `helm template` sonuçları:
  - Varsayılanla değişken üretiliyor.
  - Eski biçimli values dosyasıyla (`extraEnv: []`) değişken yine üretiliyor.
  - `--set-string shareHolderMailContacts=""` ile değişken üretilmiyor.

Açık noktalar:
- `efr-test-ortami` yerel docker-compose kopyası depoda değil. Orada denenecekse `SUSTABLE_MAIL_SHAREHOLDER_CONTACTS` compose env'ine elle eklenmeli.
- B-12b'ye göre banka çalışanlarının ad ve e-postaları depoya ve GitHub Release varlığına giriyor. Bu görev tanımının gereği; Direktör/kullanıcı teyidi bekliyor.

---

# Faz 2 — G-12 (madde 5): hesapsız yetkiliye kişisel token, tamamlanma mailine buton

- **Worktree / dal:** aynı (`.claude/worktrees/tech-513-mail`, `feature/TECH-513-vakifbank-mail`, Faz 1 `da1224ee` üstü). Commit yok.
- **Kullanıcı kararları uygulandı:** tamamlanma giriş cümlesi Seçenek A; davet cümlesi "…erişebilir, biriminiz adına
  girilen verileri izleyebilir ve gerektiğinde düzenleyebilirsiniz:" (tasarım §C tam metni); yetkili token'ı birim
  token kullanıcısıyla aynı yetkide (ek kod yok, aynı `resolveToken` yolu).

## KK-14 kanıtı
| KK-14 parçası | Nasıl karşılandı | Test |
|---|---|---|
| Hesapsız yetkili davet, hatırlatma ve tamamlanmada kişisel token linkli buton alır | `{Esg,Tsrs}AuthorisedPersonAccess.resolve(rapor)`: platform kullanıcısı → `/auth/login`; personel token kullanıcısı → onun linki; değilse bayraklı kayıt (varsa tekrar kullanılır, yoksa `name = AUTHORISED_PERSON`, `email = EMAIL`, yeni `accessKey`, `authorisedPerson = true`). Davet/hatırlatmada `hideFormLink` yalnız `EMAIL` boşken true. Tamamlanmada `sendCompletedAfterCommit(..., Supplier<ShareHolderFormAccess>)` erişimi işlem içinde çözer (yalnız mail gidecekse; dış paydaşta kayıt açılmaz) | `{Esg,Tsrs}ShareHolderAuthorisedPersonTokenTest.uc_mailde_ayni_link` (davet = hatırlatma = tamamlanma token'ı, tek bayraklı kayıt, adı yetkili adı); `EsgAuthorisedPersonAccessTest` (6); `EsgShareHolderCompanyOrchestratorTest` yetkili grubu |
| Yetkili bu linkle formu açıp değişiklik kaydeder (S-3: kaydet, gönder, geri çek) | Bayraklı satır aynı tabloda, aynı token biçimi → aynı public yollar; `submittedBy`/`withdrawnBy` yetkili adı | `kaydet_gonder_geri_cek` (ESG + TSRS: `company-info`, `/save`, `/send`, `/withdraw`, `completed`/`withdrawCount`) |
| Başka birimin formuna bu linkle erişilemez | Mevcut `resolveToken` raporun paydaş şirketi + şirketi ile token satırını eşler; değişiklik yok | `baska_birim_acilamaz` (başka birimin rapor id'si + yetkilinin anahtarı → `company-info` ve `/send` `ESG001`; kendi raporu açık) |
| Mail metni ve butonu | `share-holder-authorised-completed.html`: teşekkür paragrafından sonra, iletişim bloğu ve imzadan önce `th:if="${formUrl}"` bloğu: Seçenek A cümlesi + davetle aynı buton (metin ve stil). Başlık yorumuna `formUrl`. Davet cümlesi güncellendi; hatırlatma metni değişmedi | `SendEmailServiceShareHolderTest`: `completedWithEsgToken` (href, cümle, buton metni/stili, sıra: teşekkür < cümle < buton < imza), `completedWithTsrsTokenAndLogin`, `completedWithoutLink` (blok yok), `invite` (yeni cümle) |

## Veri modeli ve migration
- `db/migration/vakifbank/V54_0_2__yetkili_token_kullanicisi.sql`: `esg_internal_share_holder_user` ve
  `tsrs_internal_share_holder_user` → `ADD COLUMN IF NOT EXISTS authorised_person BOOLEAN NOT NULL DEFAULT FALSE`.
  Mevcut satırlar personel kalır. Entity'lere `authorisedPerson` (`AUTHORISED_PERSON`, `nullable = false`).
  Test profili (`common` + `vakifbank` + `testdata`, `ddl-auto=validate`) şemayı doğruladı.

## Bayraklı kaydın yaşam döngüsü (PY risk notları)
- **Personel sayılmaz:** `activeTokenUsers` (personel mailleri, "kullanıcı yok" `ERR341`/`ERR342`, `resolveRecipient`
  alıcı listesi) bayraklıları dışlar; `listByShareHolderCompany` (şirket `GET …/company/users`) ve `existsByEmail`
  (personel ekleme tekilliği) `…AndAuthorisedPersonFalse` sorgularına geçti. Testler: `personel_sayilmaz` (liste tek
  personel; personel silinince paylaşım `ERR341`/`ERR342`), birim testleri `bayrakli_kayit_personel_sayilmaz`,
  `bayrakli_kayit_varken_mailler`.
- **İptal (soft-delete):** `updateShareHolder` → `revokeAuthorisedTokensExcept(id, yeniEMAIL)` (farklı e-postalılar; EMAIL
  boşsa hepsi; büyük/küçük harf duyarsız). Aynı e-postayla personel eklenince (`createShareHolderUser` TOKEN ve PLATFORM,
  LDAP `addLdapUsers`) `revokeAuthorisedToken`. Paydaş silme mevcut `softDeleteByShareHolderCompany` ile kapsanıyor.
  Testler: `yetkili_degisince_link_gecersiz` (eski link `ESG001`, bayraklı kayıt kalmaz), `ayni_eposta_korunur` (yalnız
  harf büyüklüğü değişirse link çalışır), `personel_olarak_eklenince` (eski link `ESG001`, sonraki hatırlatmada personel
  linki çalışır), `EsgInternalShareHolderUserServiceTest` (5 yeni).
- `saveLdapShareHolder` yeni paydaş açtığı için iptal edecek kayıt yok; yetkili orada zaten platform kullanıcısı.

## Değişen dosyalar
- Yeni: `service/shareholder/ShareHolderFormAccess.java` (bağlantı türü + URL; ESG/TSRS token yolları buraya taşındı),
  `service/esg/shareholder/EsgAuthorisedPersonAccess.java`, `service/tsrs/shareholder/TsrsAuthorisedPersonAccess.java`,
  `resources/db/migration/vakifbank/V54_0_2__yetkili_token_kullanicisi.sql`.
- Değişen: `model/{esg,tsrs}/shareholder/*InternalShareHolderUser.java`, `repository/{esg,tsrs}/shareholder/*InternalShareHolderUserRepository.java`,
  `service/{esg,tsrs}/shareholder/*InternalShareHolderUserService.java`, `*ShareHolderCompanyOrchestrator.java` (ESG+TSRS),
  `*ShareHolderPublicOrchestrator.java` (ESG+TSRS; `finalized` içinde yalnız `sendCompletedAfterCommit` çağrısına tek
  argüman eklendi, `withdraw`'a dokunulmadı — G-11 ile çakışma riski en az), `service/organization/user/SendEmailService.java`
  (`sendShareHolderAuthorisedCompleted(email, period, ShareHolderFormAccess)`; davet `formUrl`'i aynı yardımcıdan),
  `service/shareholder/ShareHolderAuthorisedPersonMailService.java`, `templates/share-holder-authorised{,-completed}.html`,
  `docs/architecture/security.md` (paydaş linkleri bölümüne bayraklı kayıt notu).
- Testler: yeni `controller/{esg,tsrs}/shareholder/*ShareHolderAuthorisedPersonTokenTest.java` (7+7),
  `service/esg/shareholder/EsgAuthorisedPersonAccessTest.java` (6); güncellenen `SendEmailServiceShareHolderTest`,
  `ShareHolderAuthorisedPersonMailServiceTest`, `EsgShareHolderCompanyOrchestratorTest`, `EsgShareHolderPublicOrchestratorTest`,
  `EsgInternalShareHolderUserServiceTest`, `TsrsShareHolderPublicControllerTest` (tamamlanma mailinde TSRS token linki),
  `TsrsShareHolderCompanyControllerTest.hatirlatma` (eski "bağlantısız mail" beklentisi KK-14'e göre "kişisel link" oldu).

## Doğrulama
- `mvn -o -q -DskipTests compile` → hatasız. `mvn -o -q spotless:apply` uygulandı.
- `mvn -o test -Dtest='SendEmailService*,ShareHolderAuthorisedPersonMailServiceTest,EsgAuthorisedPersonAccessTest,EsgShareHolderCompanyOrchestratorTest*,EsgShareHolderPublicOrchestratorTest*,EsgInternalShareHolderUserServiceTest'` → 123 test, 0 hata.
- `mvn -o test -Dtest='EsgShareHolderAuthorisedPersonTokenTest*'` → 7/7; TSRS ikizi + `TsrsShareHolderPublicControllerTest*`, `TsrsShareHolderCompanyControllerTest*`, `EsgShareHolderCompanyControllerTest*`, `EsgShareHolderPublicControllerTest*`, `ShareHolderLdapIntegrationTest*` → 135 test, `hatirlatma` düzeltmesinden sonra yeniden koşuldu (tam turda).
- Tam tur: `mvn -o test` → **2765 test, 0 hata, 0 atlanan, BUILD SUCCESS** (spotless sonrası).

## Güvenlik notu
- Token biçimi ve doğrulaması değişmedi (`raporId__accessKey__userId`, `resolveToken` raporun paydaş şirketi + şirketi ile
  token satırını eşler); bayraklı satır yalnız kendi paydaş şirketinin raporlarını açar. Testle gösterildi (ESG + TSRS).
- Yetki S-3 gereği personel token'ıyla aynı: kaydet, gönder, geri çek; şirket tarafı uçlara erişim yok (JWT'siz public yollar).
- Bayraklı satır yalnız iç paydaş + dolu `EMAIL` + mail gerçekten gidecekken açılır (dış paydaşta ya da tek alıcılı birimde açılmaz).
- Bilinçli sınır (PY riski): ayrı "iptal" düğmesi yok; iptal yalnız `EMAIL` değişince, aynı kişi personel olarak eklenince ya da paydaş silinince.
- `yetki-denetcisi` bu ajan tarafından çalıştırılamadı (alt ajan alt ajan çağıramaz); commit öncesi Direktör çalıştırmalı (PY: zorunlu).

## Sözleşmeden sapma
Yok. Rapor dosyası, Direktör talimatıyla `05-gelistirme-backend-mail-faz2.md` yerine bu dosyanın "Faz 2" bölümüne yazıldı.

## Açık noktalar
- `yetki-denetcisi` (token üretimi, kapsamı, iptali) — Direktör.
- Davet cümlesi ve tamamlanma giriş cümlesi kullanıcı kararıyla kondu; banka onayı (S-4) ayrıca alınacaksa metinler tek satırda değişir.
- Yetkili adı (`AUTHORISED_PERSON`) boşsa bayraklı kaydın adı da boş kalır; "Gönderen" alanı e-postayla düşer (`ShareHolderReportWithdrawnEvent.person`).
- Dallar arası birleştirme: `finalized`'daki tek satırlık değişiklik G-11'in develmaster değişiklikleriyle `vakifbank`'ta birleşirken elle çözülebilir (PY riskler §).
- Yerel SMTP / Outlook görünümü QA'da kontrol edilmeli (tamamlanma mailindeki yeni buton).

## Yetki denetimi düzeltmeleri (Faz 2, G-12)
| No | Düzeltme | Dosyalar / test |
|---|---|---|
| 1 | **Eşzamanlı oluşturma:** `V54_0_2`'ye (origin'de yok, aynı dosya) kısmi unique index `ux_{esg,tsrs}_internal_sh_user_authorised` → `(share_holder_company_id, lower(email)) WHERE authorised_person AND is_deleted = false`. Kayıt açma `INSERT … ON CONFLICT DO NOTHING` (native, `insertAuthorisedPersonIfAbsent`) + yeniden okuma. **Neden `DataIntegrityViolationException` yakalanmadı:** PostgreSQL'de hatalı INSERT transaction'ı iptal eder (sonraki okuma `current transaction is aborted`), Spring de repository çağrısı üzerinden dış transaction'ı rollback-only işaretler; yakala-yeniden-oku ancak savepoint ile yapılabilirdi, o da Hibernate oturumunu bozar. `ON CONFLICT` aynı sonucu hatasız verir: ikinci istek diğerinin commit'ini bekler, hiçbir şey yazmaz, mevcut kaydı okur. Audit alanları `AuditorAware` ile dolduruluyor. | `V54_0_2__yetkili_token_kullanicisi.sql`, `*InternalShareHolderUserRepository`, `*InternalShareHolderUserService.authorisedTokenUser`; `EsgInternalShareHolderUserServiceTest` (`bayrakli_kayit_acilir`, `eszamanli_istek_diger_kaydi_okur`), `{Esg,Tsrs}ShareHolderAuthorisedPersonTokenTest.tek_canli_bayrakli_kayit` (insert çakışmada 0 döner; silinmiş bayraklı ve personel satırı index'e takılmaz; doğrudan ikinci canlı bayraklı kayıt `DuplicateKeyException`) |
| 2 | **Geçersiz yetkili e-postası:** DTO'ya `@Email` eklenmedi. `{Esg,Tsrs}AuthorisedPersonAccess`, token kaydı açılacakken adres `ShareHolderNotificationRecipients.isValidEmail` (aynı biçim kuralı, yeni public statik yardımcı; `authorisedContact` da onu kullanıyor) değilse kayıt açmaz, `none()` döner (mailde bağlantı yok) ve `WARN "Paydaş {id}: yetkili e-postası geçersiz…"` loglar (adres loglanmaz). Adres birimin personel token kullanıcısıyla eşleşiyorsa onun linki kullanılır. | `EsgAuthorisedPersonAccessTest.invalidEmail`, `invalidEmailButPersonnel` |
| 3 | **Personel olarak eklenince:** davranış `docs/architecture/security.md`'ye yazıldı. Eski link hemen ölür. Yeni kişisel link yalnız açık paylaşılmış rapor varsa hemen gider, yoksa bir sonraki paylaşım ya da hatırlatmaya kadar link yok. Platform personeli şifre davetini alır. Index ve geçersiz e-posta kuralı da aynı nota eklendi. | `docs/architecture/security.md` |
| 4 | **`flyway.locations` doğrulandı, düzeltme gerekmedi:** Banka imajı `Dockerfile` ile `-Dspring.profiles.active=default` çalışıyor. `application-default.properties:123` → `classpath:db/migration/common,classpath:db/migration/vakifbank`, `out-of-order=true`. Helm `values.yaml`/`deployment.yaml` ve `vakifbank-release.yml` `SPRING_PROFILES_ACTIVE` ya da `SPRING_FLYWAY_*` ezmiyor; release akışı aynı `Dockerfile`'ı derliyor. `dev` profili ve test profili de `vakifbank` klasörünü yüklüyor. | — |
| 5 | **Paydaş tipi değişimi:** INTERNAL→EXTERNAL yolu yok. `{Esg,Tsrs}ShareHolderCompanyUpdateDto` tip alanı taşımıyor. Eşleyiciler tipi yalnız `toEntityFromSaveDto`'da (yeni kayıt) yazıyor. Ana kodda entity'ye `setShareHolderType` çağrısı yok, migration'larda da tip güncellemesi yok. Ek iptal gerekmedi. Not: güncelleme eşleyicisi `nullValuePropertyMappingStrategy = IGNORE`; boş `email` gönderilirse e-posta değişmez, iptal de bu yüzden etkili e-postayla (`entity.getEmail()`) yapılıyor. | — |

Doğrulama: `mvn -o -q -DskipTests compile` temiz, `spotless:apply` uygulandı. Hedefli birim testleri ve `{Esg,Tsrs}ShareHolderAuthorisedPersonTokenTest` (8+8) geçti. Paydaşla ilgili bütün testler (`EsgShareHolder*`, `TsrsShareHolder*`, `ShareHolder*`, `*Paydas*`, `SendEmailService*`, yeni testler): **1006 test, 0 hata, BUILD SUCCESS**. Bu turda tam tur tekrar koşulmadı; önceki tam tur 2765/0'dı.
