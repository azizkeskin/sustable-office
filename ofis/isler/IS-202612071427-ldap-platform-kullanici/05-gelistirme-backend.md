# 05 — Geliştirme Raporu (backend): IS-202612071427 LDAP platform kullanıcısı

Yazan: backend-developer · Dosya adı: `05-gelistirme-backend.md`

- **Depo / worktree:** `sustable-backend` · `sustable-backend/.claude/worktrees/is-202612071427`
- **Dal:** `feature/IS-202612071427-ldap-platform-kullanici` (taban yerel `vakifbank`; commit yok)
- **Görevler:** G-1, G-2, G-3, G-4, G-5, G-6 (`04-gorev-dagilimi.md` sürüm 2; [04a] maddeleri yapıldı, [ERTELENDİ] maddeleri yapılmadı)

Kısaltmalar: `LPL` = `authentication/service/LdapPlatformLoginIntegrationTest` (yapılandırma (a): grup tabanı
dolu), `LUC` = `authentication/service/LdapLoginUsernameCaseIntegrationTest` (yapılandırma (c): grup,
`user-info-base-dn` ve `company-id` yok), `ULI` = `controller/user/UserLdapIntegrationTest`, `SHL` =
`controller/shareholder/ShareHolderLdapIntegrationTest`, `SHD` = `ShareHolderLdapDisabledIntegrationTest`.
`ULI` ve `SHL` ortak taban `support/AbstractLdapDirectoryIntegrationTest`'i (yapılandırma (c)) kullanır.

## Yapılanlar

| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-1 | Giriş, parola dizinde doğrulandıktan sonra platform kaydına dayanır; rol kayıttan gelir (`LPL.activeUserOutsideAnyGroupLogsIn`, `LUC`) | `AuthService.enrichUserDetails` |
| KK-2 | Grup araması yok: `NullLdapAuthoritiesPopulator`; grup dışındaki aktif kullanıcı girer (`LPL.providerUsesNullAuthoritiesPopulator`, `activeUserOutsideAnyGroupLogsIn`) | `WebSecurityConfiguration` |
| KK-3 | Rol kayıttan okunur, girişte yazılmaz (`LPL.groupMemberKeepsPlatformRole`) | `AuthService` |
| KK-4 | Kayıt yoksa `BadCredentialsException`; satır açılmaz, `USER_NOT_FOUND` (`LPL.unregisteredPersonIsRejected`, `LUC.unregisteredPersonIsRejectedWithoutGroupProperties`) | `AuthService`; `LdapUserService` silindi |
| KK-5 | Silinen kayıt `@SQLRestriction` ile görünmez → kayıtsız gibi red, yeni kayıt yok (`LPL.deletedUserIsRejected`) | `AuthService` |
| KK-6 | Pasif → `DisabledException`, `USER_DISABLED`, token yok, deneme sayılmaz (`LPL.disabledCompanyUserIsRejected`) | `AuthService` |
| KK-7 | Pasif ESG/TSRS paydaşı aynı yoldan reddedilir (`LPL.disabledShareholderIsRejected`, parametreli) | `AuthService` |
| KK-8 | Aktif paydaş grup üyeliğinden bağımsız girer, rol değişmez (`LPL.activeShareholderLogsIn`) | `AuthService` |
| KK-9 | Yanlış parola reddi, kayıt değişmez (`LPL.wrongPasswordIsRejected`). Devre dışı AD hesabı gömülü sunucuda denenemez → açık nokta | — |
| KK-10 | Rolsüz → `NoRoleException` (iç sınıf, `BadCredentialsException` alt tipi), denetimde yeni `NO_ROLE`, deneme sayılır (`LPL.rolelessUserIsRejected`) | `AuthService`, `LoginFailureReason` |
| KK-11 | (a) grup tabanı dolu: `LPL` (21 test); (c) tanımsız: `LUC` + `ULI`/`SHL` ortak tabanı. (b) `""` ve aksan varyantı ertelendi → açık nokta | test yapılandırmaları |
| KK-12 | DB sağlayıcısı değişmedi; LDAP kullanıcısı DB'deki rastgele parolayla giremez (`LPL.dbProviderStillWorksAndLdapUserCannotUseDbPassword`) | — |
| KK-13 | Tüm retler 401 `UNAUTHORIZED` aynı gövde; `UsernameNotFoundException` da `BadCredentialsException`'a çevrilir (`LPL.rejectionsAreIndistinguishable`) | `AuthService.rejectUnexpectedLookupFailure` |
| KK-14 | Y-1 `GET /v1/user/ldap/departments`, Y-2 `GET /v1/user/ldap/users` (`ULI.companyAdminListsDirectory`, `listWithoutCompanyIdIsRejected`) | `UserController`, `UserOrchestrator` |
| KK-15 | Y-3 `POST /v1/user/ldap/add`: dizinden yeniden okuma, COMPANY/LDAP, şirket+organizasyon, tek rol, `enabled=status=true`, kişi başı `user.add` (`ULI.addCreatesCompanyUsersWithSelectedRole`) | `UserLdapAddDto` (yeni), `UserOrchestrator.createLdapUsers`, `ShareHolderLdapService.createUser(…, RoleType)` |
| KK-16 | Eklenen kişi girer, "bilgileri güncelle"ye yönlenmez (`status=true`) (`ULI.addedUserCanLogIn`) | `ShareHolderLdapService` |
| KK-17 | Davet commit sonrası; mail hatası kaydı geri almaz (`ULI.invitesAreSentAfterCommitAndMailFailureKeepsUsers`) | `UserOrchestrator` (`sendInvitesAfterCommit`) |
| KK-18 | Dizinde/filtrede olmayan ad → `ERR471`, kimse eklenmez (`ULI.unknownOrFilteredUsernameIsRejected`) | `ShareHolderLdapService.resolveNewUsers` (mevcut) |
| KK-19 | Hesabı olan (harf farkı dahil) → `ERR472` (`ULI.existingAccountIsRejected`) | aynı |
| KK-20 | Silinmiş kullanıcının kişisi yeniden eklenir ve girer (`ULI.deletedUserCanBeAddedAgain`) | — |
| KK-21 | Boş liste/rol yok/geçersiz rol/companyId yok → `ERR600`/`ERR044`/`ERR603-604`/`ERR014` (`ULI.invalidRequestsAreRejected`) | `UserLdapAddDto` |
| KK-22 | Yönetici olmayan rol 403; başka şirketin `companyId`'si 403; organizasyon yöneticisi kapsamı (`ULI.nonAdminCompanyUserIsForbidden`, `companyAdminCannotUseOtherCompany`, `organizationAdminScope`) | `UserController` `@PreAuthorize` |
| KK-23 | LDAP kapalıyken üç uç `ERR470` (`SHD`, 3 yeni senaryo). Ekran kısmı frontend'de | `ShareHolderLdapService` (dizin servisi yoksa `ERR470`; Y-1…Y-3 bu servisi kullanır) |
| KK-24 | Pasife alma oturumları düşürür, giriş reddedilir (`ULI.deactivatedUserLosesSessionsAndCannotLogIn`) | mevcut `/user/status` |
| KK-25 | Silme oturumları düşürür ve giriş reddedilir; `revokeAllSessions` soft-delete'ten **önce** çağrılıyor (`ULI.deletedUserCannotLogIn`) | `UserOrchestrator.deleteUser` |
| KK-26 | Kendi hesabı: `ERR048`/`ERR061` korunur (`ULI.adminCannotChangeOwnAccount`) | — |
| KK-27 | Yöneticinin değiştirdiği rol girişte korunur (`LPL.roleChangedByAdminSurvivesLogin`) | `AuthService` |
| KK-28 | LDAP kullanıcısında parola sıfırlama `ERR236`, `status`/parola değişmez; DB kullanıcısı bugünkü gibi (`ULI.ldapUserPasswordCannotBeReset`, `dbUserPasswordIsResetAsBefore`) | `UserOrchestrator.resetPasswordShareHolderUser` |
| KK-29 | Rolsüz kullanıcı listelenir; rol + aktif sonrası girer (`ULI.rolelessUserIsListedAndCanBeRestored`). Ekran kısmı frontend'de | — |
| KK-30 | Grup kontrolü ve `ERR475` kaldırıldı; `adminUser` alanı yanıttan çıktı (`SHL.groupMemberIsAddedAsShareHolder`) | `ShareHolderLdapService`, `LdapDirectoryUserDto`, `LdapDirectoryService`, `ExceptionConstants`, `exception*.properties` |
| KK-31 | Hesabı olan kişi paydaş eklemede `ERR472` almaya devam eder (aynı test, TSRS adımı) | — |
| KK-32 | Eski grup yöneticisi aktifse ROLE_ADMIN ile girer (`LPL.formerGroupAdminKeepsAdminRole`) | — |
| KK-33 | Pasif+rolsüz kalmış kullanıcı reddedilir; yönetici rol + aktif edince girer (`LPL.formerlyRemovedUserNeedsAdminToReturn`) | — |
| KK-34 | `LdapConfigProperties`'ten `groupSearchBase`, `groupSearchFilter`, `rolePrefix`, `companyId` silindi; (c) yapılandırmasıyla KK-1/KK-4 (`LUC`) ve KK-15 (`ULI`) geçer | `LdapConfigProperties`, `WebSecurityConfiguration`, `application-{default,dev}.properties`, `helm/sustable-backend/{values.yaml,README.md}` |
| KK-35 | `docs/LDAP_USER_API.md` "Yapılandırma" tablosu (kalır/kaldırılır, `grep` ile doğrulandı) ve "Dağıtım ve geçiş notu" (ilk yönetici kontrolü, değişken sırası, `USERINFOBASEDN` çifti, üç gruplu döküm sorgusu) | `docs/LDAP_USER_API.md` |

Ek (sözleşme [04a] maddeleri):
- **D-5:** `/user/delete`, `/user/status`, `/user/update-role`'a `&& (#request.companyId != null || hasRole('ROLE_ADMIN_ORGANIZATION'))`
  eklendi (`ULI.companyAdminCannotManageOrganizationUsers`, `organizationAdminManagesOrganizationUsers`).
- **D-4:** `UpdateUserStatusDto.status` `@NotNull` (`ULI.statusIsRequired`).
- **D-1:** LDAP kullanıcısında `rememberMe` sunucuda yok sayılır (`LPL.rememberMeIsIgnoredForLdapUsers`).
- **G-6 dokümantasyon:** `docs/LDAP_USER_API.md` (yeni), `docs/README.md` indeksi, `docs/architecture/security.md`
  LDAP paragrafı, `AGENTS.md` domain haritası `user` satırı.

Değişen dosyalar (worktree altında, `src/main/java/io/sustable/api/` kısaltıldı):
- Ana kod: `authentication/configuration/{WebSecurityConfiguration,LdapConfigProperties}.java`,
  `authentication/service/{AuthService,LdapDirectoryService}.java`, `authentication/service/LdapUserService.java` (silindi),
  `controller/user/UserController.java`, `core/exception/ExceptionConstants.java`,
  `dto/shareholder/ldap/LdapDirectoryUserDto.java`, `dto/user/UpdateUserStatusDto.java`, `dto/user/UserLdapAddDto.java` (yeni),
  `model/log/LoginFailureReason.java`, `service/organization/user/UserOrchestrator.java`,
  `service/shareholder/ShareHolderLdapService.java`.
- Kaynaklar: `messages/exception.properties`, `messages/exception_tr.properties` (yalnız `ERR475` satırı silindi; kaçışlar
  korunuyor, ASCII denetimi temiz), `application-default.properties`, `application-dev.properties`.
- Helm: `helm/sustable-backend/values.yaml`, `helm/sustable-backend/README.md`.
- Testler: `support/AbstractLdapDirectoryIntegrationTest.java` (yeni), `controller/user/UserLdapIntegrationTest.java` (yeni, 23),
  `authentication/service/LdapPlatformLoginIntegrationTest.java` (yeni, 21), `LdapGroupAuthorityIntegrationTest.java` (silindi),
  `LdapLoginUsernameCaseIntegrationTest.java`, `ShareHolderLdapIntegrationTest.java`, `ShareHolderLdapDisabledIntegrationTest.java`,
  `src/test/resources/ldap/{ldap-directory,ldap-users,ldap-ad-group}.ldif`.
- Doküman: `docs/LDAP_USER_API.md` (yeni), `docs/README.md`, `docs/architecture/security.md`, `AGENTS.md`.

## Doğrulama

- Derleme / lint: `mvn -o -q spotless:apply` (yalnız iş dosyaları); `mvn -o -q clean compile -DskipTests` → çıkış 0.
- Testler:
  - `rm -rf target/test-classes && mvn -o test -Dtest='UserLdapIntegrationTest,LdapPlatformLoginIntegrationTest,LdapLoginUsernameCaseIntegrationTest,ShareHolderLdapIntegrationTest,ShareHolderLdapDisabledIntegrationTest,ExceptionConstantsConsistency*'`
    → **72/72, BUILD SUCCESS** (ULI 23, LPL 21, LUC 3, SHL 16, SHD 7, ExceptionConstantsConsistency 2).
  - Komşu sınıflar (önceki tur): ExceptionConstantsConsistency, TrustedEdgeLoginLockout, SecurityDispatch,
    LoginAttemptLimit, AuthRequestLogging, DbLoginUsernameCase, ESG/TSRS paydaş testleri, AuthControllerLoginAudit,
    UserAdminController, TokenRefresh*, AuthController* → **230/230, BUILD SUCCESS**.
  - Tam tur koşulmadı (görev gereği zorunlu değil).
- Tarama: `grep -rhoE "ldapConfigProperties\.(get|is)[A-Za-z]+" src/main/java` → grup ve `companyId` getter'ı yok;
  `getUserInfoBaseDn` yalnız `LdapService.getUserInfo`'da kullanılıyor (ESG/TSRS eski e-posta ile iç paydaş yolu).

## Sözleşmeden sapma

Yok.

## Açık noktalar

- **KK-11(b)** (grup tabanı `""`) ve aksanlı kullanıcı adı varyantı otomatik testte yok (sözleşmede [ERTELENDİ]).
  Grup araması koşulsuz kapalı (`NullLdapAuthoritiesPopulator`, `LPL.providerUsesNullAuthoritiesPopulator`), bu yüzden
  (b)'nin farklı davranması beklenmez.
- **KK-9 devre dışı AD hesabı:** UnboundID AD'nin `userAccountControl` bit kuralını tanımıyor. QA bunu Samba AD'de
  (`efr-test-ortami` skill'i) denemeli.
- **R-3 / `USERINFOBASEDN`:** Kalacak mı, kaldırılacak mı, kapanışta karar verilecek. `LDAP_CONFIGURATION_USERINFOBASEDN` ile
  `…_USER_INFO_BASE_DN` birlikte kalmalı ya da birlikte kaldırılmalı (`docs/LDAP_USER_API.md`).
- **İlk yönetici:** Dağıtımdan önce şirket 144'te aktif bir LDAP ROLE_ADMIN COMPANY kullanıcısı olmalı. Kontrol ve
  döküm sorguları `docs/LDAP_USER_API.md` "Dağıtım ve geçiş notu"nda, salt okunur.
- **Oturum iptali:** `deleteUser`'da `revokeAllSessions` silme işleminden önceye alındı. Böylece silinen kaydın refresh
  token'ı `@SQLRestriction` yüzünden kalmıyor. Değişiklik admin dahil `deleteUser`'ı kullanan tüm silme yollarını etkiler.
  Kod İnceleyici bunu bilerek değerlendirmeli.
- **Test artığı:** `ULI` commit eden testlerde kullanıcıları `deleteCommittedUsers` ile FK tablolarıyla birlikte siler.
  Yalnız testi koşan yöneticiye (USER_A) bağlı "user.add" `operation_history` satırları test DB'sinde kalabilir. Bunun
  etkisi yok.
- **Frontend:** `NEXT_PUBLIC_AUTH_REMEMBER_ME_ACTIVE` Vakıfbank build'inde ayrıca doğrulanmalı. `adminUser` alanı
  yanıttan çıktığı için FE'de bu alana bağlı kod kalmamalı.

## İnceleme düzeltmeleri (07-inceleme.md, sözleşme sürüm 3)

| Bulgu | Yapılan | Dosyalar | Test |
|---|---|---|---|
| B-3 (G-5, D-5) | `POST /user/create-user` ifadesine `ORGANIZATION_USER_GUARD` eklendi: `companyId` boşken (ORGANIZATION tipli kullanıcı) yalnız organizasyon yöneticisi geçer. | `controller/user/UserController.java` | `ULI.companyAdminCannotManageOrganizationUsers` (şirket yöneticisi `companyId`'siz → 403, kayıt ve mail yok), `ULI.organizationAdminManagesOrganizationUsers` (organizasyon yöneticisi → 200, `user_type=ORGANIZATION`) |
| B-2 (Y-3 adım 4) | `ShareHolderLdapService.sendInvitesAfterCommit` artık `LdapUsersInvitedEvent` yayınlıyor (entity değil, kullanıcı adı + e-posta). Yeni `LdapUserInviteNotifier` `@Async` + `@TransactionalEventListener(AFTER_COMMIT, fallbackExecution = true)` ile gönderiyor; Spring'in varsayılan görev yürütücüsü kullanılıyor (`@EnableAsync` mevcut; projede başka `@Async` yok, bildirim sınıfları `ShareHolder{Submit,Withdraw}Notifier` deseni). Elle `TransactionSynchronization` kaydı kaldırıldı. Paydaş akışı (ESG/TSRS) aynı metodu kullandığı için o da asenkron. Yanıt sözleşmesi değişmedi. | `service/shareholder/{ShareHolderLdapService,LdapUserInviteNotifier (yeni),LdapUsersInvitedEvent (yeni)}.java` | `ULI.invitesAreSentAfterCommitAndMailFailureKeepsUsers` (commit öncesi mail yok; commit sonrası `timeout` ile 2 mail; mail test iş parçacığında **gönderilmiyor**; ilk mail hatası kayıtları geri almıyor), `SHL` paydaş davet testi `timeout` ile güncellendi |
| B-4 (G-1, D-1) | Üç regresyon testi eklendi; kod değişmedi. | `LdapPlatformLoginIntegrationTest` (+`@MockitoSpyBean UserDetailsServiceImpl`) | `directoryLoginToDbAccountIsRejected` (a: dizin parolası + DB girişli kayıt → 401 `UNAUTHORIZED`, `BAD_CREDENTIALS`, deneme 1, kayıt ve parola aynı), `unexpectedLookupFailureIsRejected` (b: `loadUserByUsername(…, LDAP)` hata → 401, `BAD_CREDENTIALS`, deneme 1), `resendFollowsPlatformRecordRules` (c: `/auth/re-send` kayıtsız → 401 `USER_NOT_FOUND`, pasif → 401 `USER_DISABLED`, aktif → 200, kayıt açılmaz) |
| B-5 (G-6) | `docs/LDAP_USER_API.md` "Dağıtım ve geçiş notu" madde 6: eski `remember_me` LDAP refresh token kontrol sorgusu, salt okunur; sonuç 0'dan büyükse onayla silme notu. Aynı dokümanda D-5 başlığı/D-4 tablosu `create-user` ile, Y-3 adım 5 asenkron gönderimle güncellendi; `AGENTS.md` `user` satırına `LdapUserInviteNotifier` eklendi. | `docs/LDAP_USER_API.md`, `AGENTS.md` | — |

Doğrulama:
- `mvn -o -q spotless:apply`; `mvn -o -q clean compile -DskipTests` → çıkış 0.
- `rm -rf target/test-classes && mvn -o test -Dtest='UserLdapIntegrationTest,LdapPlatformLoginIntegrationTest,LdapLoginUsernameCaseIntegrationTest,ShareHolderLdapIntegrationTest,ShareHolderLdapDisabledIntegrationTest,AuthControllerLoginAuditTest,UserAdminController*,TokenRefreshRotationIntegrationTest,TsrsShareHolderCompanyControllerTest,EsgShareHolderCompanyControllerTest,EsgShareHolderCompanyOrchestratorTest,TsrsShareHolderCompanyOrchestratorTest,ExceptionConstantsConsistency*'`
  → **248/248, BUILD SUCCESS** (LPL 24, ULI 23, SHL 16, SHD 7, LUC 3, TokenRefreshRotation 15, UserAdminController 20,
  AuthControllerLoginAudit 11, ESG/TSRS paydaş controller ve orchestrator testleri).

Sözleşme sapması: yok.

Açık noktalar (ek):
- Asenkron gönderim Spring Boot'un varsayılan `applicationTaskExecutor`'ını kullanır (havuz ayarı yok, kuyruk sınırsız).
  Toplu eklemede mailler sırayla tek görevde gider. SMTP zaman aşımı hâlâ tanımsız. QA'nın 100+ kişilik süre ölçümü
  (B-2) artık yalnız BCrypt maliyetini ölçer.
- Uygulama mail kuyruğu kalıcı değil: commit ile gönderim arasında uygulama kapanırsa davet gitmez. Kayıt kalır,
  kullanıcı yine girebilir; davet yalnız bilgilendirmedir.
- `@Size(max = 500)` sınırı değişmedi (B-2'nin "sınır" seçeneği sözleşmeye girmedi).

- **R-3 / KK-35 kararı (Direktör):** `docs/LDAP_USER_API.md` güncellendi. Yapılandırma tablosu ve dağıtım notu madde 3'e göre `LDAP_CONFIGURATION_USERINFOBASEDN` kalır, DC'siz `LDAP_CONFIGURATION_USER_INFO_BASE_DN` kaldırılır. `USERINFOBASEDN` ileride kaldırılırsa `USER_INFO_BASE_DN`'in de tanımlı olmaması gerektiği uyarısı korundu. Yalnız doküman değişti.
