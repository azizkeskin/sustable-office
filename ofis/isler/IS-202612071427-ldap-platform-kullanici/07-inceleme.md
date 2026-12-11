# 07 — Kod İncelemesi: IS-202612071427 ldap-platform-kullanici

Yazan: Kod İnceleyici · İncelenen: `sustable-backend` ve `sustable-frontend`, dal
`feature/IS-202612071427-ldap-platform-kullanici`, taban yerel `vakifbank` (`298f6199`); değişiklikler commit
edilmemiş (`git diff` + `git status`). İnceleme yalnız kod okumasıyla yapıldı; Maven/nx çalıştırılmadı (QA paralel
koşuyor), `06-test-raporu.md` henüz yok.

Kısaltmalar: `BE` = `sustable-backend/.claude/worktrees/is-202612071427/src/main/java/io/sustable/api`,
`FE` = `sustable-frontend/.claude/worktrees/is-202612071427/platform`.

## Bulgular
| # | Önem | Dosya:satır | Bulgu | Öneri |
|---|---|---|---|---|
| B-1 | önemli | `FE/foundation/src/views/company-settings/users/edit-user-roles-dialog.tsx:36-40` | Doğrulama mesajı çeviri anahtarı olarak veriliyor (`"users.roleRequired"`), ama mindash `RHFSelect` hata metnini çevirmeden basıyor (`libs/mindash/src/components/hook-form/rhf-select.tsx:64`). Senaryo (KK-29/KK-33): rolsüz kullanıcıda "Yetki Güncelleme" açılır, seçim yapmadan Kaydet'e basılır → alanın altında ham `users.roleRequired` metni görünür. Aynı işte `add-directory-users-dialog.tsx:64-67` bunu `t(...)` ile doğru yapıyor. | Şemayı bileşen içinde `useMemo` ile kurup mesajı `t("users.roleRequired")` olarak ver (ekleme diyaloğundaki desen). İlgili: frontend-developer. |
| B-2 | önemli (olası) | `BE/dto/user/UserLdapAddDto.java:25`, `BE/service/shareholder/ShareHolderLdapService.java:169,182-212`, `FE/foundation/.../ldap-personnel-picker.tsx` ("Tümünü seç") | Toplu ekleme istek iş parçacığında kişi başına bir BCrypt (`passwordEncoder.encode`, güç 10) ve commit sonrasında **eşzamanlı** kişi başına bir SMTP gönderimi yapıyor (`SendEmailService` `@Async` değil; `application-default.properties`'te SMTP zaman aşımı tanımlı değil). Sınır 500. Senaryo: ilk gün yönetici bir müdürlükte "Tümünü seç" ile 150–300 kişi ekler → istek dakikaya yaklaşır ya da SMTP yavaşsa aşar; ağ geçidi zaman aşımında ekran hata gösterir ama kayıtlar commit edilmiştir, yeniden deneme `ERR472` döner. 500'den büyük müdürlükte (test dizininde 1100 kişilik örnek var) "Tümünü seç" → genel `ERR600`; FE'de sınır/ileti yok. Mekanizma paydaş akışından miras, ama bu iş onu toplu kullanıma açıyor. Süre ölçülmedi; **doğrulama:** QA 100+ kişiyle ekleme süresini ölçsün. | En ucuz: `@Size(max)` değerini küçült (ör. 100) ve FE'de seçim sayısı sınırı + anlaşılır ileti ekle. Daha doğru: davet gönderimini istek dışına al (async/kuyruk) ve LDAP kullanıcısı için kullanılmayan parolada BCrypt'i tek seferlik yap. Sınır değişikliği sözleşme maddesi (Y-3) → Proje Yöneticisi. İlgili: backend-developer, frontend-developer. |
| B-3 | önemli (mevcut açık, bu diff getirmedi; kapsam kararı Direktör'de) | `BE/controller/user/UserController.java:59-66`, `BE/authentication/mapper/UserMapperDecorator.java:222-241` | D-5 `status`/`delete`/`update-role` için "`companyId` boşsa yalnız organizasyon yöneticisi" kuralını getirdi; aynı sınıftaki `POST /user/create-user` dışarıda kaldı. Senaryo: şirket yöneticisi `{"email":"x@y","role":"ROLE_ADMIN","organizationId":<kendi org>}` gönderir (`companyId` yok) → `hasAccessCompany(null,true)` geçer, mapper `userType=ORGANIZATION` + `ROLE_ADMIN` kullanıcı açar, parola verilen e-postaya gider → şirket yöneticisi organizasyon yöneticisi hesabı edinir (DB girişli; LDAP açıkken de uç açık, AS-8). Aynı desenle `GET/POST /user/list` (`:258-289`) `companyId` boşken şirket yöneticisine organizasyon kullanıcılarını listeler. | `create-user` ifadesine aynı korumayı ekle: `&& (#request.companyId != null \|\| hasRole('ROLE_ADMIN_ORGANIZATION'))` + test (şirket yöneticisi `companyId`'siz → 403). Sözleşmeye D-5 genişlemesi olarak girmeli (Proje Yöneticisi). Bu işe alınmazsa ayrı iş açılmalı. İlgili: backend-developer. |
| B-4 | küçük | `BE/authentication/service/AuthService.java:205-207`, `:134-141`, `:270-291` | D-1 tablosunun üç satırı testsiz: (a) LDAP bind başarılı ama platform kaydı `loginType != LDAP` (ör. DB girişli hesapla aynı adı taşıyan dizin hesabı) → `BAD_CREDENTIALS`; (b) `loadUserByUsername` beklenmedik hata → `rejectUnexpectedLookupFailure`; (c) `/auth/re-send` LDAP yolu. Kod doğru ve (a) iki katmanla korunuyor (`UserDetailsServiceImpl:42-44` de reddeder); eksik olan regresyon testi. | `LdapPlatformLoginIntegrationTest`'e (a) için bir senaryo: dizinde parolası olan adla DB girişli kayıt → dizin parolasıyla 401, denetimde `BAD_CREDENTIALS`, kayıt değişmez. İlgili: backend-developer. |
| B-5 | küçük | `BE/authentication/service/TokenRefreshService.java:134-139` (değişmedi), `AuthService.java:336` | K-10 yalnız yeni girişleri kısaltıyor. Dağıtımdan önce `rememberMe=true` ile alınmış LDAP refresh token'ı varsa zincir 90 günlük bitişini korur; AD'de kapatılan hesap o token'la yenilemeye devam eder. FE Docker varsayılanı `NEXT_PUBLIC_AUTH_REMEMBER_ME_ACTIVE=false` olduğu için büyük olasılıkla kayıt yok; doğrulanmadı. | Dağıtım notuna salt okunur kontrol: `select count(*) from auth_refresh_token t join users u on u.id=t.user_id where u.login_type='LDAP' and t.remember_me`. Sonuç > 0 ise bu satırlar onayla silinir (kullanıcı yeniden giriş yapar). İlgili: backend-developer (doküman), Direktör (kapanış). |
| B-6 | küçük | `sustable-admin/src/app/locales/{tr,en}/logs.ts:52-62`, `src/services/admin-log/types/index.ts:18-27` | Yeni `NO_ROLE` nedeni admin panelindeki giriş kayıtları sekmesinde çevirisiz kalır (`logs.failureReasons.NO_ROLE` ham anahtar; `login-logs-tab.tsx:333`). Depo bu işin kapsamında değil. | Ayrı küçük iş: iki locale'e ve `LoginFailureReason` tipine `NO_ROLE` ekle. İlgili: frontend-developer. |
| B-7 | küçük (bilgi; geliştiricinin sorusu) | `BE/service/organization/user/UserOrchestrator.java:136-142` | `deleteUser(User)` başına alınan `revokeAllSessions` üç çağıranı etkiler: `/user/delete`, `/admin/{company,organization}/user` silme (`UserAdminOrchestrator:79-85`), ROOT `/admin/user/{id}` silme (`AdminUserService:136-142`). Üçü de `@Transactional`, kullanıcıyı canlı yüklüyor, `User`'da `@Version` yok; ek etki yalnız refresh token'ların silinmesi ve `token_version+1`. Regresyon görmedim; değişiklik doğru. Kapsamadığı yollar (bu işten önce de böyleydi): şirket/organizasyon silmedeki toplu `update` (`UserRepository:156-165`) ve paydaş kullanıcı silmeleri (`Esg/TsrsShareHolderCompanyOrchestrator:736-763`, `*InternalShareHolderUserService:124`) oturum iptal etmez. Silinen kullanıcı `AuthTokenFilter`'da yüklenemediği için erişemez; refresh'in token üretmediği **doğrulanmalı** (silinmiş kullanıcıya bağlı token'la `/auth/refresh`). | Bu işte değişiklik gerekmez. İstenirse ayrı işte paydaş silme yollarına da `revokeAllSessions` eklenir. |
| B-8 | küçük | `FE/foundation/.../user-action-custom-popover.tsx:59-63,100,138` | `isSelf` kısıtı LDAP kapalı build'lerde de geçerli oldu (kendi satırında Yetki Güncelleme pasif). KK-26 ile uyumlu, backend zaten reddediyor; yalnız davranış değişikliği olarak not. `me` yüklenene kadar kısıt uygulanmaz (backend korur). | Değişiklik gerekmez. |

## KK ve sözleşme karşılığı
- **Giriş (KK-1…KK-13, D-1):** `AuthService.enrichUserDetails:193-216` sırasıyla kayıt yok → `loginType != LDAP` → pasif → rolsüz
  kontrollerini `loadUserByUsername`'den önce yapıyor; `UsernameNotFoundException` iki uçta da yakalanıp denetime
  yazılıyor (`:121-123`, `:286-288`). Kayıtsız/silinmiş kullanıcı için kayıt açan ya da rol/aktiflik yazan kod kalmadı
  (`LdapUserService` silindi). Sağlayıcı zinciri: LDAP bind başarısızsa DB sağlayıcısı `UserDetailsServiceImpl:42-44` ile
  LDAP tipli kaydı reddediyor; bind başarılıysa DB tipli kayıt `:205` ile reddediliyor. Deneme sayacı ve denetim nedeni
  sözleşme tablosuyla birebir (pasifte sayaç yazılmıyor, `NO_ROLE` yazılıyor). `failure_reason` VARCHAR(64), kısıt yok.
- **Grup modu (K-1, K-2, KK-34):** `NullLdapAuthoritiesPopulator` açıkça veriliyor; populator bean'i, `findAdminGroupMembers`,
  `adminUser`, `ERR475` (sabit + iki mesaj), dört config alanı, properties/helm satırları silinmiş. Ana kodda kalıntı yok
  (`grep`: yalnız açıklama satırları). `exception_tr.properties`'te yalnız bir satır silinmiş, kaçışlar bozulmamış.
- **Y-1…Y-3, D-2, D-4, D-5:** yol, yetki ifadesi, DTO alanları ve hata kodları sözleşmeyle aynı. FE istekleri
  (`/user/ldap/departments|users|add`, `/user/status`) aynı alan adlarını kullanıyor; `companyId` middleware ile geliyor.
- **04a maddeleri:** Önemli 1 (K-10, `:336` + test), 2 (D-5 + iki test), 3 (FE `isCompanyUser`), 4 (kontrol sırası + denetim)
  işlenmiş. Küçük 8, 9, 10, 11, 12, 13, 14 işlenmiş. 5–7 `docs/LDAP_USER_API.md` "Dağıtım ve geçiş notu"nda.
- **FE:** Pasife Al/Aktif Et yalnız LDAP açık + `userType === "COMPANY"`; LDAP açıkken Sil yalnız COMPANY satırında ve yönetici
  rolünde/kendi satırında pasif; kendi satırında Yetki Güncelleme ve Pasife Al pasif. tr/en anahtarları simetrik; esg'de
  `adminUser` dört locale'den ve tipten silinmiş, kalan tek atıf spec'teki "yok" doğrulaması. Seçici kopyası esg sürümüyle
  aynı (fark yalnız prop'lar). `DialogBlock` kapanışta formu sıfırlıyor.
- **Testler:** `LdapPlatformLoginIntegrationTest` ve `UserLdapIntegrationTest` gerçek LDAP bind ile davranışı ve DB durumunu
  doğruluyor; boş assert görmedim. Açık kalanlar sözleşmede ertelenmiş: KK-11(b), KK-19 aksan varyantı, KK-9 devre dışı AD
  hesabı (yalnız Samba AD), foundation Jest testleri (ekran KK'leri QA'ya bağlı).
- **Kapsam dışı değişiklik:** yok. Migration yok (K-7).

## Yetki denetimi (backend)
`yetki-denetcisi` kontrol listesi elle uygulandı (alt ajan çağrılamadı).

| # | Ciddiyet | Yer | Senaryo | Öneri |
|---|---|---|---|---|
| Y-a | Yüksek (mevcut, diff dışı) | `UserController.java:59-66` | B-3: şirket yöneticisi `companyId`'siz `create-user` ile organizasyon yöneticisi açar. | B-3'teki koruma. |
| Y-b | Düşük (mevcut, diff dışı) | `UserController.java:258-289` | Şirket yöneticisi `companyId`'siz `/user/list` ile organizasyon kullanıcılarını listeler. | Aynı koruma; ayrı iş. |

Temiz bulunanlar:
- `GET /user/ldap/departments`, `GET /user/ldap/users`: `ROLE_ADMIN_COMPANY`/`ROLE_ADMIN_ORGANIZATION` + `hasAccessCompany(#companyId)`
  (null → false). Paydaş tipli yönetici (`ROLE_ADMIN_ESG_COMPANY` vb.) geçemez. Dizin verisi şirketten bağımsız; id ile
  yüklenen entity yok.
- `POST /user/ldap/add`: `hasAccessCompany(#request.companyId)`; şirket `companyId` ile, organizasyon şirketten alınıyor;
  istemciden kişi bilgisi ya da organizasyon id'si okunmuyor. `RoleType` yalnız dört değer; ROOT benzeri rol atanamaz.
  Kullanıcı adları dizinde `EqualsFilter` ile, seçilebilir personel filtresi içinde yeniden okunuyor.
- `PUT /user/status`, `DELETE /user/delete`, `PUT /user/update-role`: D-5 koruması üçünde de var; `companyId` doluyken
  kullanıcı `username + organizationId + company.id` ile, boşken `organizationId + company IS NULL` ile yükleniyor (IDOR yok).
- `PUT /user/reset-password`: `companyId` zorunlu parametre; kullanıcı `findByIdAndCompany_Id` ile şirket kapsamında; LDAP
  kontrolü kayıttan hemen sonra.
- `@CheckDataLock`: bu uçlar carbon/water/pcaf yazma ucu değil, gerekmez. Soft-delete: yeni entity yok; silme `isDeleted`
  ile; silinmiş kayıt girişte `@SQLRestriction` ile görünmüyor (KK-5 testi).

## Sonuç
düzeltme gerekli

- Birleştirmeden önce: **B-1** (kesin, küçük düzeltme). **B-2** için QA ölçümü; süre kabul edilemezse sınır/ileti düzeltmesi.
- Direktör kararı: **B-3** bu işe mi alınacak, ayrı iş mi (bu diff'in getirdiği bir açık değil, D-5'in kapsamadığı uç).
- Kritik bulgu yok. Giriş akışında kayıtsız/pasif/silinmiş/rolsüz, tip ve `loginType`, DB↔LDAP zinciri ve `rememberMe`
  açısından boşluk bulmadım.
