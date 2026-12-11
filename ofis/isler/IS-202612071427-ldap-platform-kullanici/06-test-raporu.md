# 06 — Test Raporu: IS-202612071427 ldap-platform-kullanici

Yazan: QA Developer · Tur: 1 · Tarih: 2026-12-07

## Ortam
- **Backend:** `sustable-backend/.claude/worktrees/is-202612071427`, dal `feature/IS-202612071427-ldap-platform-kullanici`,
  taban commit `298f6199` (yerel `vakifbank`) + commit edilmemiş iş değişiklikleri (`05-gelistirme-backend.md` listesi).
- **Frontend:** `sustable-frontend/.claude/worktrees/is-202612071427`, aynı dal, taban commit `ba06ee615` (yerel `vakifbank`)
  + commit edilmemiş iş değişiklikleri (`05-gelistirme-frontend.md` listesi).
- **Backend doğrulama:** Entegrasyon testleri (Testcontainers PostgreSQL + gömülü UnboundID dizini, `AbstractIntegrationTest`).
  Fikstür kullanıcıları: `tsrs-fixture-company-a@test.local` (Company A, ROLE_ADMIN, şirket 9000001), dizin kişileri
  `vb0005…vb0008` (`ldap-ad-group.ldif`), `vb1001…vb1010`, `vt2001`, `ext001` (`ldap-directory.ldif`), `VB0001`/`ÇAĞLA`
  (`ldap-users.ldif`).
- **Tarayıcı:** Denenmedi. LDAP açık yerel bir backend ortamı yok: `dev` profili LDAP kapalı. `efr-test-ortami` Samba AD
  kurulumu ayakta değil; ayrıca bu kurulum ECR imajlarını çalıştırır, worktree kodunu değil. 389'da çalışan `openldap`
  konteyneri başka bir işe ait; içeriği ve yönetici bilgileri bilinmiyor, kullanılmadı. Görev talimatı gereği tarayıcı
  testi zorlanmadı. Bu yüzden ekran KK'leri **"kodla doğrulandı / tarayıcıda denenmedi"** olarak ayrıldı. Port 8080 boştu;
  hiçbir konteyner ya da süreç durdurulmadı.

## Çalıştırılan doğrulamalar
| # | Komut (worktree'de) | Sonuç | Kanıt |
|---|---|---|---|
| T-1 | `rm -rf target/test-classes && mvn -o test -Dtest='UserLdapIntegrationTest,LdapPlatformLoginIntegrationTest,LdapLoginUsernameCaseIntegrationTest,ShareHolderLdapIntegrationTest,ShareHolderLdapDisabledIntegrationTest,ExceptionConstantsConsistency*'` | **72/72, BUILD SUCCESS** (ULI 23, LPL 21, LUC 3, SHL 16, SHD 7, ECC 2) | `qa/be-hedef-testler.txt` |
| T-2 | `rm -rf target/test-classes && mvn -o test` (tam tur, ön planda) | **2898 test, 0 hata, 0 başarısız, 0 atlanan, BUILD SUCCESS**; 536 `Running` satırı (271 test dosyası + `@Nested` sınıflar) | `qa/be-tam-tur.txt` |
| T-3 | `npx jest -c platform/esg/jest.config.ts platform/esg/specs/share-holder-ldap.spec.tsx` | **10/10 geçti** | aşağıda KK-30 |
| T-4 | `npx tsc -p platform/foundation/tsconfig.json --noEmit` | Yalnız önceden var olan `specs/index.spec.tsx(4,18) TS2307` hatası; iş kaynaklı yeni hata yok | — |

Not: Tam turda `LoginAuditLogServiceTest` sırasında 3 adet `login_audit_log_user_id_fkey` uyarısı loglanıyor. Bu, servisin
denetim yazma hatasını yutup uyardığı test senaryosuna aittir; test geçiyor ve bu işle ilgili değil.

Kısaltmalar: `LPL` = `authentication/service/LdapPlatformLoginIntegrationTest` (yapılandırma (a): grup property'leri dolu),
`LUC` = `LdapLoginUsernameCaseIntegrationTest` (yapılandırma (c): tanımsız), `ULI` = `controller/user/UserLdapIntegrationTest`,
`SHL` = `controller/shareholder/ShareHolderLdapIntegrationTest`, `SHD` = `ShareHolderLdapDisabledIntegrationTest`
(`ULI` ve `SHL` ortak taban `AbstractLdapDirectoryIntegrationTest`, yapılandırma (c)).

Her test metodu okundu ve assert'lerin KK metnini gerçekten doğruladığı kontrol edildi. Boş geçen ya da yanlış assert
bulunmadı.

## Sonuçlar
| KK | Adımlar (test / kod) | Beklenen | Gerçekleşen | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | BE: `LPL.activeUserOutsideAnyGroupLogsIn`, `LUC.secondLoginWithDifferentCaseReusesSameUser`. Ekran: giriş formu değişmedi | 200, rol `ROLE_USER_COMPANY`, kayıtta ROLE_USER + `is_enabled=true` | 200, `roles=[ROLE_USER_COMPANY]` (tek rol), `assertUnchanged` rol/aktiflik/şirket/`login_type` aynı | **geçti** (BE) · Ekran: tarayıcıda denenmedi | T-1, T-2 |
| KK-2 | BE: `LPL.activeUserOutsideAnyGroupLogsIn` (`vb0007`, LDIF'te hiçbir grupta yok); `LPL.providerUsesNullAuthoritiesPopulator` | Grup dışı aktif kullanıcı girer | 200; sağlayıcının populator'ı `NullLdapAuthoritiesPopulator`, `DefaultLdapAuthoritiesPopulator` bean'i yok | **geçti** | T-1 |
| KK-3 | BE: `LPL.groupMemberKeepsPlatformRole` (`vb0005`, `CN=Sustable` grubunun üyesi) | Rol ROLE_DATA_ENTRY kalır | Yanıt `ROLE_DATA_ENTRY_COMPANY`; kayıtta rol değişmedi | **geçti** | T-1 |
| KK-4 | BE: `LPL.unregisteredPersonIsRejected` (grup üyesi ve grup dışı, parametreli), `LUC.unregisteredPersonIsRejectedWithoutGroupProperties`. Ekran: tarayıcıda denenmedi | 401, satır yok, `LOGIN_FAILURE`/`USER_NOT_FOUND` | 401 `UNAUTHORIZED`; `users`'ta satır 0; denetim spy'ı `LOGIN_FAILURE` + `USER_NOT_FOUND` (kullanıcı null); `invalid_login_attempt` 1 | **geçti** (BE) · Ekran: tarayıcıda denenmedi | T-1 |
| KK-5 | BE: `LPL.deletedUserIsRejected`; ayrıca `ULI.deletedUserCannotLogIn` | Red, yeni kayıt yok | 401; yalnız silinmiş satır kalıyor, aktif satır yok; `USER_NOT_FOUND` | **geçti** | T-1 |
| KK-6 | BE: `LPL.disabledCompanyUserIsRejected`. Ekran: tarayıcıda denenmedi | Red, token yok, `USER_DISABLED`, rol/aktiflik değişmez | 401, `token` yok, refresh token 0, `USER_DISABLED`, deneme sayılmıyor, kayıt değişmedi | **geçti** (BE) · Ekran: tarayıcıda denenmedi | T-1 |
| KK-7 | BE: `LPL.disabledShareholderIsRejected` (ESG_COMPANY, TSRS_COMPANY) | Red, token yok | 401, `token` yok, refresh token 0, `USER_DISABLED` | **geçti** | T-1 |
| KK-8 | BE: `LPL.activeShareholderLogsIn` (2 tip × grup üyesi/değil) | Giriş başarılı, rol ROLE_DATA_ENTRY kalır | 4 senaryoda 200; rol değişmedi | **geçti** | T-1 |
| KK-9 | BE: `LPL.wrongPasswordIsRejected` | Yanlış parola ve devre dışı AD hesabı reddedilir, kayıt değişmez | Yanlış parola: 401, kayıt değişmedi, deneme 1. **Devre dışı AD hesabı denenmedi:** UnboundID `userAccountControl` kuralını tanımıyor; Samba AD ortamı yok | **kısmen geçti** (yanlış parola) · devre dışı hesap: **test edilemedi** (ortam) | T-1 |
| KK-10 | BE: `LPL.rolelessUserIsRejected` | Red | 401; denetimde yeni `NO_ROLE`; deneme sayılıyor; kayıt değişmedi | **geçti** | T-1 |
| KK-11 | (a) LPL'nin tamamı (grup property'leri dolu, 21 test); (c) LUC + ULI/SHL ortak tabanı (giriş, pasif, silinmiş, rolsüz senaryoları); hiçbir red senaryosunda `is_enabled`/rol değişmiyor (`assertUnchanged`) | Üç yapılandırmada aynı sonuç, kimse pasife alınmaz | (a) ve (c) aynı sonucu veriyor. Grup property'leri artık hiçbir alana bağlanmıyor (`LdapConfigProperties`'te alan yok; populator koşulsuz `Null…`) | **geçti** (a, c) · (b) `""`: **ertelendi** (AN-1) | T-1 |
| KK-12 | BE: `LPL.dbProviderStillWorksAndLdapUserCannotUseDbPassword` | DB kullanıcısı DB parolasıyla girer; LDAP kullanıcısı DB parolasıyla giremez | DB kullanıcısı 200; LDAP kullanıcısı DB hash'indeki parolayla 401, dizin parolasıyla 200 | **geçti** | T-1 |
| KK-13 | BE: `LPL.rejectionsAreIndistinguishable` | Aynı durum kodu ve gövde | Kayıtsız / pasif / yanlış parola: üçü de 401, `errors` boyutu, `errorCode=UNAUTHORIZED` ve `errorMessage` aynı | **geçti** | T-1 |
| KK-14 | BE: `ULI.companyAdminListsDirectory`, `listWithoutCompanyIdIsRejected`. Ekran (kod): `index.tsx` LDAP açıkken "Dizinden Kullanıcı Ekle"; `add-directory-users-dialog.tsx` → `ldap-personnel-picker.tsx` (`isBlocked = existingUser`, kayıtlı satır pasif + "Platformda kullanıcısı var" metni) | Müdürlük ve personel listesi; hesabı olan "kayıtlı" ve seçilemez | BE: 4 müdürlük, sayılar ve Türkçe sıra doğru; personel alanları dolu; `existingUser` doğru; `adminUser` alanı yok; `companyId` yoksa ERR602. Ekran: kod tasarımla uyumlu | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-15 | BE: `ULI.addCreatesCompanyUsersWithSelectedRole`. Ekran (kod): tek "Yetki" seçimi; gövde `{companyId, usernames, roleType}`, kişi bilgisi gönderilmiyor; başarıda liste sorgusu yenileniyor; LDAP açıkken listede `username` satırı | İki kayıt, tüm alanlar dizinden ve yöneticinin şirketinden; listede Aktif + Denetçi | `VB1001`, ` vb1002 `, `vb1001` isteğiyle 2 kayıt açıldı (tekrar ve harf farkı tek kişi). Kullanıcı adı kanonik (`vb1001`), ad/e-posta/unvan dizinden, `LDAP`/`COMPANY`, org + şirket A, `user_company` = A, rol yalnız ROLE_AUDITOR, `is_enabled=true`, `user_status=true`. `/user/list`'te `enabled=true`, rol AUDITOR. Commit öncesi mail gitmiyor | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-16 | BE: `ULI.addedUserCanLogIn` | Eklenen kişi girer, "bilgileri güncelle"ye düşmez | 200, token dolu, `ROLE_USER_COMPANY`; `user_status=true` | **geçti** (BE) · Ekran: tarayıcıda denenmedi | T-1 |
| KK-17 | BE: `ULI.invitesAreSentAfterCommitAndMailFailureKeepsUsers` (ilk mail hata fırlatıyor, transaction commit ediliyor) | Commit sonrası kişi başı mail; mail hatası kaydı geri almaz | Commit'ten önce 0 çağrı; sonra 2 çağrı (doğru e-postalar, şirket adı, parola `null`); ilk mail hata verse de 2 kayıt kalıyor | **geçti** | T-1 |
| KK-18 | BE: `ULI.unknownOrFilteredUsernameIsRejected` (`ext001` filtre dışı, `yok999` dizinde yok) | ERR471, mesajda adlar, kimse eklenmez | 400 `ERR471`, mesajda `ext001, yok999`; `vb1001` de eklenmedi. **Devre dışı AD hesabı denenmedi:** taban sınıf, gömülü sunucu bit kuralını tanımadığı için filtrenin koşulsuz biçimini kullanıyor | **kısmen geçti** · devre dışı hesap: **test edilemedi** (ortam) | T-1 |
| KK-19 | BE: `ULI.existingAccountIsRejected` (paydaş tipi `VB1002` kaydı, istek `vb1002`), `SHL.groupMemberIsAddedAsShareHolder` (TSRS adımı) | ERR472, mesajda ad ve kullanıcı adı, kimse eklenmez | 400 `ERR472`, mesajda `Çağlar Demir (vb1002)`; `vb1001` eklenmedi | **geçti** (harf farkı) · aksan varyantı: **ertelendi** (AN-2) | T-1 |
| KK-20 | BE: `ULI.deletedUserCanBeAddedAgain` | Yeni kayıt açılır, kişi girer | Yeni id ile kayıt, ROLE_DATA_ENTRY; giriş 200 | **geçti** | T-1 |
| KK-21 | BE: `ULI.invalidRequestsAreRejected`. Ekran (kod): yup şeması müdürlük, en az bir personel ve yetkiyi zorunlu kılıyor; hatada istek gitmiyor | Doğrulama hatası, kayıt yok | Boş liste `ERR600` (alan `usernames`), rol yok `ERR044`, şirket yok `ERR014`, 501 kişi `ERR600`; kayıt açılmadı | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-22 | BE: `ULI.nonAdminCompanyUserIsForbidden` (USER/AUDITOR/DATA_ENTRY), `companyAdminCannotUseOtherCompany`, `organizationAdminScope`; D-5: `companyAdminCannotManageOrganizationUsers`, `organizationAdminManagesOrganizationUsers`. Kod: `UserController` `@PreAuthorize` ifadeleri sözleşmeyle birebir | 403 | Üç uçta 3 rol için 403; başka şirket için 403; org yöneticisi kendi şirketi 200 / başka org 403; `companyId` boşken şirket yöneticisi 403, org yöneticisi 200 | **geçti** | T-1 |
| KK-23 | BE: `SHD.directoryEndpointsReturnNotEnabled` (Y-1, Y-2 dahil), `SHD.addCompanyUserReturnsNotEnabled`. Ekran (kod): `index.tsx` `NEXT_PUBLIC_AUTH_LDAP_ACTIVE=false` iken yalnız "Davet Et" + `InviteUserDialog` | ERR470; ekranda yalnız davet | Üç uç 400 `ERR470`. Ekran: kod doğru dalda | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-24 | BE: `ULI.deactivatedUserLosesSessionsAndCannotLogIn`. Ekran (kod): menüde LDAP açık + `COMPANY` satırda `enabled`'a göre Pasife Al / Aktif Et → `confirm-user-status-dialog.tsx` → `PUT /user/status` | Pasifte oturum düşer, refresh reddedilir, giriş red; aktifte giriş | `is_enabled=false`, refresh token 0, refresh 4xx, giriş 401; aktif edince giriş 200 | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-25 | BE: `ULI.deletedUserCannotLogIn`. Ekran (kod): LDAP açıkken `COMPANY` satırda "Sil" görünür; yönetici rolünde ve kendi satırında pasif | Sil görünür, yöneticide pasif; silinen giremez | Silme 200, refresh token 0, giriş 401, kayıt açılmadı | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-26 | BE: `ULI.adminCannotChangeOwnAccount`. Ekran (kod): `isSelf` (`useGetMe` id/kullanıcı adı) ile Yetki Güncelleme, Pasife Al ve Sil pasif | Bugünkü hata kodları | Durum `ERR048`, silme `ERR048`, rol `ERR061` | **geçti** | T-1 |
| KK-27 | BE: `LPL.roleChangedByAdminSurvivesLogin` (`PUT /user/update-role` ile ADMIN → USER) | Girişte rol Kullanıcı kalır | Giriş 200, `ROLE_USER_COMPANY`, kayıt ROLE_USER | **geçti** | T-1 |
| KK-28 | BE: `ULI.ldapUserPasswordCannotBeReset`, `dbUserPasswordIsResetAsBefore`. Ekran (kod): `showResetPassword = !LDAP_ACTIVE` | ERR236, `status` ve parola değişmez; ekranda yok | LDAP: 400 `ERR236`, `user_status=true`, hash değişmedi, mail yok. DB kullanıcısı: bugünkü gibi sıfırlanıyor | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-29 | BE: `ULI.rolelessUserIsListedAndCanBeRestored`. Ekran (kod): `roleTypes` boşsa `Label warning` "Yetki yok"; rol diyaloğu boş başlar ve seçim zorunlu (`coreweb` `RHFSelect` hata anahtarını çeviriyor); Aktif Et diyaloğunda rolsüz uyarısı | Listede boş rol, ekran hata vermez; rol + aktif sonrası giriş | `/user/list` 200, `roles` boş, `enabled=false`; giriş 401; rol + aktif sonrası 200 `ROLE_USER_COMPANY` | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-30 | BE: `SHL.groupMemberIsAddedAsShareHolder` (`vb1003` grup üyesi). Ekran: esg spec `disables only existing platform users and their select-all share` | ERR475 yok, kişi eklenir, seçilebilir görünür | BE: liste `existingUser=false`, `adminUser` yok; ESG kaydı 200, kişi `ESG_COMPANY` olarak açıldı. Spec: grup üyesi `zeynep.a` seçilebilir, "tümünü seç" 3 kişi seçiyor, `adminUser` metni yok. `platform/esg` ve `platform/foundation` altında `adminUser` atfı kalmadı | **geçti** (BE + spec) · Ekran: tarayıcıda denenmedi | T-1, T-3 |
| KK-31 | BE: `SHL.groupMemberIsAddedAsShareHolder` (TSRS adımı), `SHL.existingUsernameIsRejected` | ERR472 sürer | 400 `ERR472`, mesajda `Ali Kaya (vb1003)` / `Çağlar Demir (vb1002)`, kayıt açılmadı | **geçti** | T-1 |
| KK-32 | BE: `LPL.formerGroupAdminKeepsAdminRole` | Giriş başarılı, rol ROLE_ADMIN kalır | 200 `ROLE_ADMIN_COMPANY`, kayıt değişmedi | **geçti** | T-1 |
| KK-33 | BE: `LPL.formerlyRemovedUserNeedsAdminToReturn` (onarım SQL ile), `ULI.rolelessUserIsListedAndCanBeRestored` (onarım yönetici uçlarıyla) | Red; yönetici rol + aktif edince giriş | İlk giriş 401, kayıt değişmedi; `update-role` + `status` sonrası 200 | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi | T-1 |
| KK-34 | BE: LUC ve ortak taban (grup, `user-info-base-dn`, `company-id` yok) context'i açılıyor; KK-1 (LUC), KK-4 (LUC), KK-15 (ULI) geçiyor. LPL'de silinen alanlara bağlanan property'ler verilse de context açılıyor | Açılış + KK-1/4/15 | Hepsi geçti. `LdapConfigProperties`'te `groupSearchBase`, `groupSearchFilter`, `rolePrefix`, `companyId` yok | **geçti** | T-1 |
| KK-35 | Belge: `docs/LDAP_USER_API.md` "Yapılandırma" tablosu. QA taraması: `grep -rhoE "ldapConfigProperties\.(get\|is)[A-Za-z]+" src/main/java` | Kalan/kaldırılan listesi, gerekçe, kod taramasıyla doğrulanmış | Tablo tarama sonucuyla tutarlı: grup ve `companyId` getter'ı yok; `getUserInfoBaseDn` yalnız `LdapService.getUserInfo`'da (R-3 kararı kapanışta). `application-{default,dev}.properties` ve helm `values.yaml`'da grup/`COMPANYID` kalıntısı yok | **geçti** (girdi) · bankaya iletim kapanışta Direktör'de | kod taraması |

### Özet
- **Geçti:** 33 KK. KK-11 ve KK-19'un ertelenen varyantları (AN-1, AN-2) hariç.
- **Kısmen geçti, kalan kısım test edilemedi (ortam):** 2 KK. KK-9 ve KK-18'in "devre dışı AD hesabı" varyantı.
- **Kaldı:** 0.
- **Ekran kısımları:** KK-1, 4, 6, 14, 15, 16, 21, 23, 24, 25, 26, 28, 29, 30, 33'ün ekran kısmı **yalnız kod okumasıyla
  doğrulandı; tarayıcıda denenmedi**. KK-30 için ayrıca esg spec testi var. foundation Jest testleri **ertelendi** (AN-3).

## Hatalar
Bu turda H-n kaydı yok. Ürün kodunda KK'ye aykırı davranış bulunmadı.

Gözlemler (hata değil, bilgi):
- **G-1:** Y-3'ün sözleşmedeki 3. adımı (kişi başı `OperationHistory` `user.add` kaydı) kodda var
  (`UserOrchestrator.createLdapUsers`), ama testte assert edilmiyor. Bu bir KK maddesi değil. İstenirse `ULI`'ye eklenebilir
  (backend-developer).
- **G-2:** `LPL.formerlyRemovedUserNeedsAdminToReturn` onarımı doğrudan SQL ile yapıyor. KK-33'ün "yönetici rol atayıp
  aktif eder" kısmını uçlar üzerinden `ULI.rolelessUserIsListedAndCanBeRestored` karşılıyor. Kapsam eksiği yok.
- **G-3:** EN `settings/users.ts`'te `title` anahtarı yok, TR'de var. Bu fark iş öncesinden kalma; iş kapsamındaki yeni
  anahtarların TR/EN kümesi birebir aynı.

## Kapsam dışı kalanlar
- **Ertelendi (`04-gorev-dagilimi.md` sürüm 2):**
  - KK-11(b), grup tabanı `""` (AN-1).
  - KK-19'un aksan varyantı (AN-2).
  - foundation Jest testleri (AN-3).
  - Ortaklaştırma (AN-4).
- **Test edilemedi (ortam):**
  - KK-9 ve KK-18'in devre dışı AD hesabı varyantı: gömülü UnboundID `userAccountControl` bit kuralını tanımıyor. Samba AD'li
    yerel kurulum (`efr-test-ortami`) ayakta değil ve worktree kodunu değil, ECR imajlarını çalıştırıyor. Bankanın test
    ortamında ya da worktree imajıyla kurulan Samba AD'de denenmeli.
- **Tarayıcı testi yapılmadı:** LDAP açık yerel backend ortamı yok (`dev` profili LDAP kapalı). Ekran KK'leri kod ve spec ile
  doğrulandı. İki dil kontrolü (TR/EN) yalnız metin dosyalarında anahtar karşılaştırmasıyla yapıldı. Uçtan uca ekran testi
  için LDAP açık bir ortam (Samba AD + worktree backend'i + `NEXT_PUBLIC_AUTH_LDAP_ACTIVE=true` foundation build'i)
  gerekir.

---

# Tur 2 — inceleme düzeltmeleri sonrası (2026-12-07)

Kapsam: `07-inceleme.md` düzeltmeleri.
- **Backend:**
  - B-2: davet maili artık `LdapUsersInvitedEvent` → `LdapUserInviteNotifier` ile gönderiliyor (`@Async`,
    `@TransactionalEventListener(AFTER_COMMIT, fallbackExecution = true)`). Paydaş akışı da aynı yoldan geçiyor.
  - B-3: `POST /user/create-user` ifadesine `ORGANIZATION_USER_GUARD` eklendi.
  - B-4: `LPL`'ye üç yeni giriş testi eklendi.
- **Frontend:** B-1, `edit-user-roles-dialog.tsx` mindash `RHFSelect`'e geçti; mesaj `t("users.roleRequired")` ile
  çevrilmiş veriliyor.

Kod değiştirilmedi; ortam Tur 1 ile aynı. Tarayıcı testi yine yapılmadı.

## Çalıştırılan doğrulamalar
| # | Komut (worktree'de) | Sonuç | Kanıt |
|---|---|---|---|
| T2-1 | `rm -rf target/test-classes && mvn -o test` (tam tur, ön planda) | **2901 test (Tur 1: 2898, +3 B-4), 0 hata, 0 başarısız, BUILD SUCCESS**; 536 `Running` satırı (Tur 1 ile aynı). LPL 24, ULI 23, SHL 16, SHD 7, LUC 3 | `qa/be-tam-tur-2.txt` |
| T2-2 | `npx tsc -p platform/foundation/tsconfig.json --noEmit` | Yalnız önceden var olan `specs/index.spec.tsx(4,18) TS2307`; yeni hata yok | — |
| T2-3 | `npx jest -c platform/esg/jest.config.ts platform/esg/specs/share-holder-ldap.spec.tsx` | **10/10 geçti** | — |

## Etkilenen KK'lerin yeniden okunması
| KK / madde | Test metodu | Okuma sonucu | Sonuç |
|---|---|---|---|
| KK-17 (B-2) | `ULI.invitesAreSentAfterCommitAndMailFailureKeepsUsers` | Commit'ten önce 0 çağrı. Commit sonrası `timeout(10 s).times(2)` ile 2 mail geliyor. Mail iş parçacığı test iş parçacığından farklı (asenkron kanıtı). E-postalar, şirket adı ve `password=null` doğru. İlk mail hata fırlatsa da 2 kayıt kalıyor (tam turda beklenen tek `Ldap user invite mail failed` logu). Gönderilen DTO alanları eski senkron gönderimle birebir aynı. KK-15'teki "commit öncesi mail yok" assert'i de geçerli. | **geçti** |
| Paydaş davet akışı (B-2) | `SHL.esgSaveCreatesInternalShareHolderAndInvitesAfterCommit` | Commit öncesi `never()`, commit sonrası `timeout(10 s).times(2)`. E-posta, kullanıcı adı, şirket adı ve `password=null` doğrulanıyor. ESG/TSRS paydaş controller/orchestrator testleri tam turda geçti. | **geçti** |
| KK-22 / D-5 (B-3) | `ULI.companyAdminCannotManageOrganizationUsers`, `organizationAdminManagesOrganizationUsers` | Şirket yöneticisi `companyId`'siz `create-user` (kendi `organizationId`'siyle, `ROLE_ADMIN`) → 403. Kullanıcı açılmıyor, mail yok. 403'ün kaynağı yeni koruma; `hasAccessOrganization` değil, çünkü fikstür USER_A org 9000001 = istekteki org. Organizasyon yöneticisi aynı istekle 200 alıyor, `user_type=ORGANIZATION`. Diğer KK-22 testleri (rol 403, başka şirket 403, org kapsamı) değişmedi. | **geçti** |
| KK-26 | `ULI.adminCannotChangeOwnAccount` | Değişmedi; ERR048/ERR048/ERR061 assert'leri yerinde | **geçti** |
| KK-29 (+ B-1 ekranı) | `ULI.rolelessUserIsListedAndCanBeRestored`; ekran `edit-user-roles-dialog.tsx` | BE testi değişmedi ve geçiyor. Ekran (kod): şema `useMemo` ile kuruluyor; `oneOf`/`required` mesajı çevrilmiş metin; mindash `RHFSelect` bunu olduğu gibi gösteriyor. Boş başlangıç ve açılışta `reset` korunuyor. Not: Tur 1'de diyalog coreweb `RHFSelect` kullanıyordu ve bu sürüm anahtarı zaten çeviriyordu; ham anahtar büyük olasılıkla görünmüyordu. Yeni hâl de doğru. | **geçti** (BE) · Ekran: kodla doğrulandı / tarayıcıda denenmedi |
| KK-4 / KK-13 | `LPL.unregisteredPersonIsRejected`, `rejectionsAreIndistinguishable` | Değişmedi; 401 `UNAUTHORIZED`, satır yok, `USER_NOT_FOUND`, gövde eşitliği assert'leri yerinde. `UserDetailsServiceImpl` spy'ı yalnız B-4 (b) testinde stub'lanıyor; diğer testleri etkilemiyor. | **geçti** |
| D-1 (B-4 a) | `LPL.directoryLoginToDbAccountIsRejected` | Dizin parolası doğru, kayıt DB girişli → 401 `UNAUTHORIZED`, `BAD_CREDENTIALS`, deneme 1. `login_type`, `is_enabled`, parola hash'i değişmiyor; satır sayısı 1. | **geçti** |
| D-1 (B-4 b) | `LPL.unexpectedLookupFailureIsRejected` | `loadUserByUsername(…, LDAP)` hata verince 401 `UNAUTHORIZED`, `BAD_CREDENTIALS`, deneme 1, kayıt değişmiyor | **geçti** |
| D-1 (B-4 c) | `LPL.resendFollowsPlatformRecordRules` | `/auth/re-send`: kayıtsız 401 `USER_NOT_FOUND`, pasif 401 `USER_DISABLED` (aynı `errorCode`), aktif 200; kayıt açılmıyor, pasif kayıt değişmiyor | **geçti** |

## Tur 2 özeti
- Tur 1 sonuçları geçerli. Etkilenen KK'lerin (KK-4, 13, 17, 22, 26, 29) ve paydaş davet akışının hepsi **geçti**. Yeni H-n yok.
- **G-4 (gözlem, düşük):** `SHL.esgSaveCreatesInternalShareHolderAndInvitesAfterCommit` sonundaki "rollback sonrası davet
  yok" `never()` kontrolü artık asenkron gönderimle yarışabilir: geç gelen bir çağrıyı kaçırabilir. Davet yalnız
  `AFTER_COMMIT`'te yayınlandığı ve test transaction'ı geri alındığı için gerçek risk yok. İstenirse `after(…).never()`
  ile sağlamlaştırılabilir (backend-developer).
- **B-2 süre ölçümü (100+ kişi):** Tarayıcı ve LDAP açık ortam olmadığı için ölçülmedi. Gönderim artık istek dışında
  çalışıyor; istekte kalan maliyet kişi başı BCrypt ve `@Size(max = 500)` sınırı. **Test edilemedi** (ortam).

# Tur 3 — Samba AD ile uçtan uca deneme (2026-12-07, Direktör)

## Ortam
- Samba AD DC (Docker, `VAKIFBANK.INTRA`, `127.0.0.1:1389`); OU yapısı bankadaki gibi (`OU=Personel,OU=EBIS,OU=Vakifbank`),
  servis hesabı ayrı OU'da. Kişiler VB0001–VB0006, VT0007; `physicalDeliveryOfficeName` müdürlük adı; VB0005 AD'de
  devre dışı; `gB472473KUL` grubunda yalnız VB0002.
- Backend worktree'den `dev` profiliyle, bankadaki env biçimiyle (`BASEDN` boş, tam DN'ler; grup ve şirket anahtarları
  yok). DB `ldap_e2e` (`vakifbank` DB'sinin kopyası, şirket 144). Frontend foundation 4204 + esg 4202,
  `NEXT_PUBLIC_AUTH_LDAP_ACTIVE=true`.
- Ekranlar yerleşik tarayıcıda VB0001 (Ayşe Yönetici, ROLE_ADMIN) ile denendi; giriş ve bazı uç senaryoları API'den.

## Sonuçlar
| KK | Senaryo | Gözlem | Sonuç |
|---|---|---|---|
| KK-1 | Kayıtlı aktif LDAP kullanıcısı girer | VB0001 → 200, `ROLE_ADMIN_COMPANY`; `vb0001` (küçük harf) de 200 | **geçti** |
| KK-4 / KK-13 | Kayıtsız kişi, grup üyesi olsa da giremez; red ayırt edilemez | VB0002 (`gB472473KUL` üyesi) ve VB0003 (grupsuz) → 401 `ERR002`, satır açılmadı, denetim `USER_NOT_FOUND`; pasif ve yanlış parola da aynı 401 `ERR002` | **geçti** |
| KK-6 / KK-33 | Pasif ve rolsüz kullanıcı giremez | VB0006 → 401, denetim `USER_DISABLED`, kayıt değişmedi | **geçti** |
| KK-9 | Yanlış parola ve AD'de devre dışı hesap reddedilir, kayıt değişmez | Yanlış parola 401 `BAD_CREDENTIALS`; VB0005 (kayıtlı ve aktif, AD'de devre dışı) 401, kayıt değişmedi. Tur 1'de kalan varyant doğrulandı | **geçti** |
| G-1 | LDAP kullanıcısında beni hatırla kapalı | `rememberMe=true` gönderildi, `remember_me=f` saklandı | **geçti** |
| KK-14 | Dizinden Ekle: müdürlük ve kişi listesi | "Add from Directory"; BT 2 kişi (devre dışı VB0005 listede yok), Sürdürülebilirlik 4 kişi; "Select all" ara durumu doğru | **geçti** |
| KK-15 | Seçilen kişiler tek rolle eklenir | VB0003 + VB0004 Expert (ROLE_USER) ile eklendi (KK'deki Denetçi yerine Expert seçildi; rol ayrıca KK-20'de Denetçi ile denendi); DB'de COMPANY / LDAP / aktif / şirket 144, ad ve e-posta dizinden; bildirim gösterildi | **geçti** |
| KK-16 | Eklenen kişi girer | VB0003 → 200. "Bilgileri güncelle" yönlendirmesi tarayıcıda denenmedi | **geçti** (API) |
| KK-17 | Davet maili commit sonrası, istek dışında | Ekleme isteği hemen döndü; gönderim async denendi ve `mail.invalid`'de kaldı (beklenen), kayıtlar kaldı | **geçti** |
| KK-18 | Devre dışı AD hesabı eklenemez | Listede yok; `POST /user/ldap/add` `["VB0005"]` → 400 `ERR471`. Tur 1'de kalan varyant doğrulandı | **geçti** |
| KK-19 | Hesabı olan kişi eklenemez (harf farkıyla) | Ekranda Ayşe "Already has a platform account" ile seçilemiyor; `["VT0007","vb0004"]` → 400 `ERR472`, VT0007 de eklenmedi | **geçti** |
| KK-20 | Silinen kişi dizinden yeniden eklenir | Silinen VB0003 listede `existingUser=false`; ROLE_AUDITOR ile eklendi (yeni satır), giriş 200 `ROLE_AUDITOR_COMPANY` | **geçti** (API) |
| KK-21 | Rolsüz kayıt engellenir | Dizinden Ekle'de ve rol diyaloğunda rolsüz kaydetme "Role is required" (çevrilmiş metin) | **geçti** |
| KK-24 | Pasife alınan kişinin oturumu düşer, aktif edilince girer | VB0004 Deactivate → onay → Inactive; eski refresh `ERR086`, giriş 401. Activate → Active, giriş 200 | **geçti** |
| KK-25 / KK-5 | Sil görünür; silinen kişi giremez, yeni kayıt açılmaz | Menüde Delete var; VB0003 `DELETE /user/delete` 200 → giriş 401, eski satır `is_deleted=t`, yeni satır açılmadı. Silme onay diyaloğu tarayıcıda denenmedi | **geçti** (API) |
| KK-25 (ekran) | Silme onay penceresi | VB0004 Delete → "Delete User" penceresi e-posta adresini yazdırıyor; kullanıcı adı yazılınca düğme pasif kaldı, e-posta yazılınca açıldı; silindi, listeden kalktı; giriş 401, satır `is_deleted=t` | **geçti** |
| KK-20 (ekran) | Silinen kişi ekrandan yeniden eklenir | Dizinden Ekle'de silinen VB0004 seçilebilir, VB0003 "Already has a platform account"; Auditor ile eklendi, listede Auditor / Active; yeni satır, giriş 200 `ROLE_AUDITOR_COMPANY` | **geçti** |
| KK-30 | Grup üyesi iç paydaş olarak eklenir | esg Paydaş Yönetimi → Add Shareholder → Internal: seçicide yalnız VB0002 (`gB472473KUL` üyesi) seçilebilir, hesabı olanlar kilitli; kaydedildi, `ERR475` yok; satır `ESG_COMPANY` / LDAP / aktif / `ROLE_DATA_ENTRY`; giriş 200 `ROLE_DATA_ENTRY_ESG_COMPANY` | **geçti** |
| KK-26 | Kendi hesabında işlem yok | Ayşe'nin satırında dört işlem pasif | **geçti** |
| KK-28 (ekran) | LDAP satırında şifre sıfırlama yok | Menü: Edit, Authorization Update, Deactivate, Delete | **geçti** |
| KK-29 | Rolsüz kişi listede görünür; rol verilip aktif edilir | VB0006 "No Role / Inactive"; diyalog boş başladı (B-1 tarayıcıda doğrulandı); Data Entry Officer + Activate → giriş 200 `ROLE_DATA_ENTRY_COMPANY` | **geçti** |
| KK-34 | Grup ve şirket anahtarları tanımsızken uygulama açılır | Bankadaki biçimde, bu anahtarlar olmadan açıldı; giriş ve dizin listesi çalıştı | **geçti** |

## Gözlem
- **Tekil oturum (mevcut davranış, bu iş değiştirmedi):** Her girişte `token_version` artıyor (`AuthService:311`); aynı
  kullanıcı başka yerden girince açık oturum `Token version mismatch` ile düşüyor. Deneme sırasında API betiği VB0001 ile
  girince tarayıcıdaki oturum kapandı.

## Denenmeyenler
- Eklenen kişinin ilk girişte "bilgileri güncelle" ekranına yönlendirilmesi (KK-16) tarayıcıda denenmedi; giriş API'den
  200. TSRS paydaş ekranı denenmedi (esg ile aynı seçici bileşeni).

## Önceden var olan konsol hataları (bu dal dokunmuyor)
- esg paydaş yönetimi: `MISSING_MESSAGE: Internal Stakeholders / External Stakeholders` (locale `en`) ve akordiyon başlığında
  iç içe `<button>` (hydration uyarısı). Kaynak dosyalar (`views/sholders/home/manage-view`, mindash `TabBlock`) bu dalda
  değişmedi.

## Tur 3 özeti
- Tur 1'de "kısmen geçti" kalan KK-9 ve KK-18'in devre dışı AD hesabı varyantı gerçek AD davranışıyla **geçti**.
- Yeni hata yok. Bankadaki env biçimiyle (grup ve şirket anahtarları olmadan) giriş, dizin listeleme, ekleme, silme ve
  yeniden ekleme ekranda çalışıyor; KK-30 (grup üyesi iç paydaş) geçti.
