# 04 — Görev Dağılımı: IS-202612071427 ldap-platform-kullanici

Yazan: Proje Yöneticisi · Dayanak: `01-analiz.md` (onaylı, 2026-12-07; AS kararları bağlayıcı), `03-tasarim.md`
(ekran ayrıntısı, metinler, i18n anahtarları ve durumlar için tek kaynak odur), `04a-plan-incelemesi.md` (Direktör
kararlarıyla). Bu dosya sözleşmeyi ve görevleri sabitler.

Sürüm 2 (2026-12-07). 04a incelemesiyle değişen maddeler **[04a]**, ertelenen maddeler **[ERTELENDİ]** ile
işaretlidir. Ayrıntı en alttaki "Değişiklik kaydı"nda.

Kod okuması `vakifbank` tabanlı worktree'lerden yapıldı. Yollar backend'de `src/main/java/io/sustable/api/`,
frontend'de `platform/` altına göredir.

## Dal
`feature/IS-202612071427-ldap-platform-kullanici`. İki depoda da yerel **`vakifbank`** dalından açıldı (müşteri dalı;
"süren geliştirmenin dalı" istisnası, `00-talep.md`). Worktree'ler:
`sustable-backend/.claude/worktrees/is-202612071427`, `sustable-frontend/.claude/worktrees/is-202612071427`.
develmaster ve diğer müşteri dallarına taşınmaz.

## Bağlayıcı teknik kararlar
- **K-1 (AS-1) Grup modu tamamen kalkar.** `DefaultLdapAuthoritiesPopulator` bean'i silinir. LDAP sağlayıcısına
  açıkça `org.springframework.security.ldap.authentication.NullLdapAuthoritiesPopulator` verilir.
  `.groupSearchBase`, `.groupSearchFilter` ve `.rolePrefix` DSL çağrıları silinir.
  **Dikkat:** Populator verilmezse `LdapAuthenticationProviderConfigurer` varsayılan `groupSearchBase=""` ile kendi
  `DefaultLdapAuthoritiesPopulator`'ını kurar ve dizin kökünden arar. Bu arama, `NamingException`'ın yakalandığı
  bölgenin dışında kalır; AD hata verirse giriş 500 döner (04a). Bu yüzden `NullLdapAuthoritiesPopulator` zorunludur.
  `LdapDirectoryService`'teki populator bağımlılığı ve `findAdminGroupMembers` da aynı derlemede silinir.
- **K-2 `LdapConfigProperties`'ten çıkan alanlar:** `groupSearchBase`, `groupSearchFilter`, `rolePrefix`,
  `companyId`. Bankada bu ortam değişkenleri tanımlı kalsa da `@ConfigurationProperties` bilinmeyen alanı yok sayar;
  açılış bozulmaz (KK-34). `userInfoBaseDn` **kalır**, çünkü `LdapService.getUserInfo`, ESG/TSRS
  `*ShareHolderCompanyService.createPlatformUser` içindeki eski e-posta yolunda hâlâ kullanılıyor (R-3).
- **K-3 Otomatik kayıt ve girişte rol/aktiflik yazımı kalkar.** `authentication/service/LdapUserService` sınıfı
  silinir (`createNewUserForLdap`, `checkRoles`). Giriş `users` tablosuna yalnız bugünkü `token_version` ve denetim
  kayıtlarını yazar.
- **K-4 [04a] Taşıma yapılmaz; `ShareHolderLdapService` yerinde kalır.** Değişiklikler:
  - `createUser(entry, company, userType, roleType)` eklenir. Mevcut 3 parametreli `createUser(entry, company,
    userType)` korunur ve `ROLE_DATA_ENTRY` ile yeni metoda delege eder. Böylece ESG/TSRS
    `*ShareHolderCompanyOrchestrator` sınıflarına **dokunulmaz**.
  - `resolveNewUsers` ve `listUsers` içindeki grup kontrolü (`adminLowerUsernames`) silinir.
  - Şirket kullanıcısı akışı (Y-1…Y-3) aynı servisi çağırır.
  - `ShareHolderLdapController` değişmez.
  - Ortak servise taşıma ve yeniden adlandırma sonraki iştir.
- **K-5 `adminUser` alanı kaldırılır** (`LdapDirectoryUserDto`). `ERR475` (`SHARE_HOLDER_LDAP_ADMIN_USER`)
  kullanımı, sabiti ve iki mesajı silinir; numara yeniden kullanılmaz. Eski FE bundan etkilenmez: alan `undefined`
  gelir ve kişi seçilebilir görünür.
- **K-6 Yeni hata kodu gerekmez.** Mevcut kodlar yeterli: ERR470/471/472, ERR236, ERR014/044/600, ERR048/061.
  İleride gerekirse LDAP bloğunda sıradaki boş numara **ERR477**'dir (vakifbank ve develmaster'da boş; ERR477–479
  kontrol edildi).
- **K-7 Veri migration'ı yok** (AS-2, AS-3, AS-9). Geçiş için yalnız salt okunur kontrol sorguları yazılır (G-6).
- **K-8 (UX-1) `UserDto`'ya `loginType` eklenmez.** LDAP girişli kullanıcı yalnız LDAP açık kurulumda olur.
  Şifre Sıfırlama'yı build bayrağıyla gizlemek yeter; backend ayrıca ERR236 ile korur (D-2).
- **K-9 `LdapPersonnelPicker` foundation'a kopyalanır** (ortak lib'e taşınmaz). Ayrıntı G-7 altında.
- **K-10 [04a] LDAP kullanıcısında "beni hatırla" sunucuda kapatılır.** `loginType == LDAP` ise
  `rememberMe=false` zorlanır; refresh token kısa ömürlü kalır. AD'de kapatılan hesap en çok normal refresh süresi
  boyunca oturum tutar (AS-4, 04a Önemli 1).
- **Direktör kararları (03-tasarim açık soruları):**
  - UX-2: Listede görünen TSRS paydaş satırlarının menüsü bugünkü gibi kalır (kapsam dışı; bkz. G-7, 04a Önemli 3).
  - UX-3: Veri Giriş Sorumlusu tesis notu eklenmez.
  - UX-4: Pasife Al ve Aktif Et yalnız LDAP açıkken görünür (IK-18).

## API sözleşmesi

Ortak kurallar:
- Gövdeler `RestResponse` ile sarılır. Tekil yanıt `body.content`'te, liste yanıtı `body.content[]`'te gelir. Hata
  `errors[0].errorCode`'dadır.
- FE yolları `/api/v1` önekini taşımaz (ör. `/user/ldap/departments`).
- Yeni uçlar `UserController`'dadır (`RestPath.REST_USER_CONTROLLER` = `/v1/user`); iş mantığı
  `UserOrchestrator`'dadır.
- **Yetki ifadesi mevcut `/user` uçlarının desenidir.** Tek fark: `companyId` zorunlu olduğu için
  `hasAccessCompany`'nin `nullable` almayan sürümü kullanılır. `(companyId, true)` sürümü `null` geldiğinde `true`
  döner.

### Y-1 `GET /api/v1/user/ldap/departments?companyId={Long}` — yeni
- **Yetki:** `@PreAuthorize("hasAnyRole('ROLE_ADMIN_COMPANY','ROLE_ADMIN_ORGANIZATION') && @authenticationMethodService.hasAccessCompany(#companyId)")`
- **İstek:** `companyId` (Long, zorunlu `@RequestParam`). Yalnız yetki kontrolünde kullanılır; dizin şirketten
  bağımsızdır.
- **Yanıt:** `body.content[]` = `LdapDepartmentDto { name: string, userCount: number }`, Türkçe alfabe sırasıyla.
  Veri `ShareHolderLdapService.listDepartments()`'tan gelir **[04a]**.
- **Hata kodları:** `ERR470` (LDAP kapalı), 403 (yetkisiz rol ya da başka şirket), `ERR602` (`companyId` eksik).
- **KK:** KK-14, KK-22, KK-23

### Y-2 `GET /api/v1/user/ldap/users?companyId={Long}&department={String}` — yeni
- **Yetki:** Y-1 ile aynı.
- **İstek:** `companyId` (Long, zorunlu), `department` (String, zorunlu, birebir eşleşme).
- **Yanıt:** `body.content[]` = `LdapDirectoryUserDto`, ada göre Türkçe sıralı:
  `{ username, firstName, lastName, fullName, email, department, title: string, existingUser: boolean }`.
  - `existingUser=true`: kişinin platformda herhangi bir tipte silinmemiş hesabı vardır (büyük/küçük harf duyarsız)
    ve seçilemez. Aksan farkı **[ERTELENDİ]** (R-5).
  - Liste 15 dakika önbellekte durur; `existingUser` ise her istekte DB'den hesaplanır.
  - **`adminUser` alanı yoktur** (K-5).
  - Veri `ShareHolderLdapService.listUsers(department)`'tan gelir **[04a]**.
- **Hata kodları:** Y-1 ile aynı.
- **KK:** KK-14, KK-22, KK-23

### Y-3 `POST /api/v1/user/ldap/add` — yeni (dizinden şirket kullanıcısı ekleme)
- **Yetki:** `@PreAuthorize("hasAnyRole('ROLE_ADMIN_COMPANY','ROLE_ADMIN_ORGANIZATION') && @authenticationMethodService.hasAccessCompany(#request.companyId)")`
- **İstek (`dto/user/UserLdapAddDto`, `@Valid`):**
  | Alan | Tür | Doğrulama |
  |---|---|---|
  | `companyId` | Long | `@NotNull(message = COMPANY_ID_NOT_NULL)` → ERR014 |
  | `usernames` | `List<String>` | `@NotEmpty @Size(max = 500) List<@NotBlank String>` → ERR600 (`REQUEST_VALIDATION_FAILED`, alan `usernames`) **[04a: `@Size`]** |
  | `roleType` | `RoleType` (`ROLE_ADMIN`, `ROLE_USER`, `ROLE_AUDITOR`, `ROLE_DATA_ENTRY`) | `@NotNull(message = USER_ROLE_NOT_NULL)` → ERR044; geçersiz enum → ERR603/604 |

  Gövdedeki başka alanlar yok sayılır. FE middleware'i `organizationId` ekler; bu, `UpdateUserRoleDto`'daki
  durumla aynıdır. Organizasyon her zaman `company.getOrganization()`'dan alınır.
- **Davranış (tek transaction; ya hepsi eklenir ya hiçbiri; IK-11…IK-16):**
  1. `ShareHolderLdapService.resolveNewUsers(usernames)`:
     - Adlar kırpılır; tekrarlar ve harf farkıyla gelen aynı ad tek kişi sayılır.
     - Dizin önbelleğe bakılmadan, seçilebilir personel filtresi içinde okunur.
     - Dizinde olmayan ad varsa ERR471, platformda hesabı olan varsa ERR472 döner.
     - Grup kontrolü yoktur.
  2. Her kişi için `createUser(entry, company, UserType.COMPANY, roleType)` çağrılır. Kayıt şöyle açılır:
     - kullanıcı adı, ad, e-posta ve unvan dizinden alınır;
     - `loginType=LDAP`, `userType=COMPANY`;
     - şirket ve organizasyon yöneticinin şirketinden gelir; `userCompanies = {company}`;
     - `roles = {roleType}`, `enabled=true`, `status=true`;
     - parola rastgele BCrypt'tir; `twoFactAuthType=NONE`.
  3. Her eklenen kişi için `OperationHistory` `user.add` kaydı yazılır (parametre: ekleyen yönetici).
  4. `sendInvitesAfterCommit(users, company.getCompanyName())` ile `ldap-share-holder-user-invite.html` şablonu
     commit sonrasında gönderilir. Mail hatası kaydı geri almaz. **[07 B-2]** Gönderim **asenkron** yapılır; yanıt
     mail gönderimini beklemez. İstek/yanıt sözleşmesi değişmez. Paydaş akışı aynı metodu kullandığı için o da
     asenkron olur.
- **Yanıt:** `body.content` = `BooleanDto { success: true }`.
- **Hata kodları:** ERR470; ERR471 (`{0}` = adlar); ERR472 (`{0}` = "Ad Soyad (kullanıcıadı)" listesi); ERR014;
  ERR044; ERR600; ERR603/604; 403.
- **KK:** KK-15, KK-16, KK-17, KK-18, KK-19, KK-20, KK-21, KK-22, KK-23

### D-1 `POST /api/v1/auth/login` ve `POST /api/v1/auth/re-send` — davranış değişikliği (LDAP sağlayıcısı)
Sözleşme değişmez: istek, yanıt ve 401 gövdesi aynıdır. `AuthService.enrichUserDetails`'in LDAP dalı aşağıdaki
kurala göre yeniden yazılır (IK-1…IK-8).

**[04a]** Kontroller `userDetailsService.loadUserByUsername` çağrılmadan **önce**, `findUserByUsernameForAuth` ile
okunan kayıt üzerinde açıkça yapılır. `loadUserByUsername`'in fırlatabileceği `UsernameNotFoundException` de
`authenticateUser`/`resendToken`'da yakalanır, denetim kaydına yazılır ve `BadCredentialsException` olarak yeniden
fırlatılır. Hiçbir red denetimsiz kalmaz.

| Durum (LDAP bind başarılı) | Sonuç | Fırlatılan | Denetim `failure_reason` | `invalid_login_attempt` |
|---|---|---|---|---|
| Kayıt yok (silinmiş dahil) | red, kayıt açılmaz | `BadCredentialsException` | `USER_NOT_FOUND` | yazılır |
| Kayıt var, `loginType != LDAP` | red | `BadCredentialsException` | `BAD_CREDENTIALS` | yazılır |
| Kayıt var, `enabled=false` (her tip) | red, token yok | `DisabledException` | `USER_DISABLED` | yazılmaz (bugünkü davranış) |
| Kayıt var, aktif, rol yok | red | `BadCredentialsException` alt sınıfı (`LoginLockedException` deseni) | **yeni** `NO_ROLE` | yazılır |
| `loadUserByUsername` beklenmedik hata verir | red | `BadCredentialsException` **[04a]** | `BAD_CREDENTIALS` | yazılır |
| Kayıt var, aktif, rolü var | giriş; rol, aktiflik ve şirket **değişmez**; **`rememberMe=false` zorlanır [04a, K-10]** | — | `LOGIN_SUCCESS` | — |
| Bind başarısız (yanlış parola, AD'de kapalı hesap) | red | (Spring) | `BAD_CREDENTIALS` / `USER_NOT_FOUND` | yazılır |

- Bütün redler aynı yanıtı döner: **401, `errors[0].errorCode=UNAUTHORIZED`** (KK-13). `failure_reason`
  VARCHAR(64) olduğu için `NO_ROLE` migration gerektirmez.
- Grup üyeliği hiç okunmaz (K-1). DB sağlayıcısı değişmez (KK-12). `/v1/auth/refresh` değişmez.
- **KK:** KK-1…KK-13, KK-16, KK-24 (giriş kısmı), KK-27, KK-32, KK-33, KK-34

### D-2 `PUT /api/v1/user/reset-password?companyId=&userId=` — davranış değişikliği
- `UserOrchestrator.resetPasswordShareHolderUser` kaydı yükledikten hemen sonra `loginType == LDAP` mı diye bakar.
  Öyleyse **ERR236** döner; `status` ve parola değişmez, mail gitmez.
- Çağıran: foundation `useResetUserMutation`. LDAP açıkken ekranda bu işlem zaten gizlidir.
- **KK:** KK-28

### D-3 `GET /api/v1/share-holder/ldap/users` — yanıt değişikliği
- Yanıttan `adminUser` alanı çıkar. Uç, yetkisi ve `departments` ucu değişmez.
- ESG/TSRS `…/ldap/save` ve `…/ldap/user/add` artık ERR475 dönmez. ERR471, ERR472, ERR473, ERR474 ve ERR476 sürer.
- Çağıran yalnız `platform/esg`'dir.
- **KK:** KK-30, KK-31

### D-4 Mevcut yönetim uçları
Foundation ekranı bu uçları LDAP açıkken de kullanacak.

| Uç | Ekrandaki kullanım | Hata | KK |
|---|---|---|---|
| `PUT /user/status` `{ username, companyId, status: boolean }` | LDAP açıkken Pasife Al / Aktif Et. Pasife alınınca `revokeAllSessions` çalışır | kendi hesabı → ERR048; **`status` null → ERR600 [04a]** | KK-24, KK-26, KK-29, KK-33 |
| `DELETE /user/delete` `{ username, companyId }` | LDAP açıkken Sil görünür; yönetici rolündeki satırda pasif (yalnız FE kısıtı) | kendi hesabı → ERR048 | KK-25, KK-26 |
| `PUT /user/update-role` `{ username, roleType, companyId }` | Bugünkü gibi | kendi hesabı → ERR061 | KK-26, KK-27, KK-29 |
| `POST /user/create-user` | LDAP açıkken ekranda gizli; uç açık kalır (AS-8) | — | KK-23 |

### D-5 [04a, 07 B-3] `PUT /user/status`, `DELETE /user/delete`, `PUT /user/update-role`, `POST /user/create-user` — yetki sıkılaştırması
- **Sorun:** `companyId` boş gelince `hasAccessCompany(…, true)` geçer ve servis organizasyondaki şirketsiz
  kullanıcıyı bulur (`UserService.findByUsernameAndOrganizationIdAndCompanyId`). Yani şirket yöneticisi organizasyon
  kullanıcılarını yönetebilir (04a Önemli 2).
- **Yeni ifade** (dört uçta da mevcut ifadenin sonuna eklenir):
  `&& (#request.companyId != null || hasRole('ROLE_ADMIN_ORGANIZATION'))`.
  - `companyId` boşsa yalnız organizasyon yöneticisi geçer; şirket yöneticisi 403 alır.
  - `companyId` doluysa davranış değişmez.
- **[07 B-3] `create-user` genişlemesi:** `UserMapperDecorator.toUserFromUserCreateDto`, `companyId` boşken
  `userType=ORGANIZATION` atar. Bu yüzden aynı ifade iki durumu birlikte kapatır: `companyId`'siz istek ve
  ORGANIZATION tipli kullanıcı oluşturma. İkisinde de yalnız `ROLE_ADMIN_ORGANIZATION` geçer. Şirket yöneticisi artık
  organizasyon yöneticisi hesabı açamaz. Yanıt sözleşmesi değişmez.
- **Etki:**
  - foundation şirket ekranı `companyId`'yi her zaman middleware ile gönderir; etkilenmez.
  - foundation organizasyon ekranının kullanıcısı organizasyon yöneticisidir; etkilenmez.
  - sustable-admin `/admin/**` kullanır; etkilenmez.
- **KK:** KK-22'nin genişlemesi. Testi G-5'te.

## Görevler
Süreler kabadır. Kritik yol "Paralel çalışma" bölümündedir.

| # | Ajan | Depo | Görev | Bağımlılık | KK |
|---|---|---|---|---|---|
| G-1 | backend-developer | sustable-backend | **Giriş kuralı ve grup modunun kaldırılması** (~2 sa). (1) `WebSecurityConfiguration`: K-1. (2) `LdapDirectoryService`: populator bağımlılığı ve `findAdminGroupMembers` silinir. (3) `LdapConfigProperties`: K-2. (4) `LdapUserService` silinir (K-3). (5) `AuthService`: D-1 tablosu; `NO_ROLE` ayrımı; **zorunlu [04a]**: kontroller `loadUserByUsername`'den önce yapılır, `UsernameNotFoundException` denetime yazılır (04a Önemli 4). **zorunlu [04a]**: K-10, LDAP'ta `rememberMe=false` (04a Önemli 1). (6) `LoginFailureReason.NO_ROLE`. (7) Yapılandırma temizliği: `application-default.properties:111-112` ile `application-dev.properties:91,96` satırları silinir; `helm/sustable-backend/values.yaml` içinden `LDAP_CONFIGURATION_COMPANYID` ve `LDAP_CONFIGURATION_GROUPSEARCHFILTER` silinir; `helm/.../README.md:74` güncellenir. Testler test tablosundaki G-1 satırlarındadır; **[04a]** Küçük 8, 9 ve 14 ile `rememberMe` testi dahil. | (2), G-2 ile aynı derlemede biter | KK-1…KK-13, KK-24 (giriş), KK-27, KK-32, KK-33, KK-34 |
| G-2 | backend-developer | sustable-backend | **[04a, küçüldü] `ShareHolderLdapService` güncellemesi** (~30 dk). K-4 ve K-5. 4 parametreli `createUser`; grup kontrolü ve `adminUser` silinir; ERR475 sabiti ve mesajları silinir. ESG/TSRS orchestrator'larına ve `ShareHolderLdapController`'a dokunulmaz. **[ERTELENDİ]** `findExistingLowerUsernames` aksan eşleşmesi (R-5). | G-1 ile aynı derleme | KK-14 (BE `existingUser`), KK-30, KK-31 |
| G-3 | backend-developer | sustable-backend | **Yeni uçlar Y-1, Y-2, Y-3** (~1,5 sa). `UserController`, `UserOrchestrator.createLdapUsers`, `dto/user/UserLdapAddDto` (**[04a]** `@Size(max = 500)`, Küçük 13). Yetki ifadeleri sözleşmedekiyle birebir aynıdır. Testler: G-3 satırları; **[04a]** Küçük 10 dahil. | G-2 | KK-14, KK-15, KK-16, KK-17, KK-18, KK-19, KK-20, KK-21, KK-22, KK-23 (BE) |
| G-4 | backend-developer | sustable-backend | **D-2: parola sıfırlama koruması** (~20 dk). | — | KK-28 (BE) |
| G-5 | backend-developer | sustable-backend | **Yönetim uçları** (~1 sa). **Zorunlu [04a]:** D-5 yetki sıkılaştırması ve testi (04a Önemli 2). **Zorunlu [07 B-3]:** D-5 `POST /user/create-user`'a genişletilir. Test: şirket yöneticisi `companyId`'siz istekte 403, organizasyon yöneticisi 200 alır. **[04a]** `UpdateUserStatusDto.status`'a `@NotNull` eklenir; null → ERR600 (Küçük 11). **İsteğe bağlı [04a]:** `deleteUser(User)` sonunda `tokenRefreshService.revokeAllSessions(user)` (Küçük 12). LDAP regresyon testleri: `/user/status`, `/delete`, `/update-role`. | G-1 | KK-22 (D-5), KK-24, KK-25 (BE), KK-26, KK-29 (BE) |
| G-6 | backend-developer | sustable-backend | **Doküman ve kapanış girdisi** (~30 dk). **[04a] Kısa** `docs/LDAP_USER_API.md`: Y-1…Y-3 için istek/yanıt ve hata tablosu; D-1…D-5 için birer paragraf; "Yapılandırma" tablosu (alan, ortam değişkeni, kalır/kaldırılır, `grep` ile doğrulanmış; KK-35 dayanağı); "Dağıtım ve geçiş notu" (aşağıda). Ayrıca `docs/README.md` indeksi, `docs/architecture/security.md`'nin LDAP paragrafı ve `AGENTS.md` domain haritasının `user` satırı güncellenir. | G-1…G-5 | KK-35 (girdi) |
| G-7 | frontend-developer | sustable-frontend | **foundation şirket kullanıcıları ekranı**, `03-tasarim.md` Ekran 1–3'e birebir uyar (~3 sa). **Servisler** (`src/services/settings/user/`): `query/ldap-departments.ts`, `query/ldap-users.ts` (Y-1/Y-2), `mutation/ldap-add.ts` (Y-3; başarıda `["corporate","user","list"]` geçersizlenir), `mutation/update-status.ts`. **Görünüm** (`src/views/company-settings/users/`): yeni `add-directory-users-dialog.tsx`, `confirm-user-status-dialog.tsx`, `ldap-personnel-picker.tsx` (K-9). Değişen dosyalar: `index.tsx`, `user-action-custom-popover.tsx`, `edit-user-roles-dialog.tsx`, `confirm-delete-user-dialog.tsx`. Hepsi tasarımdaki tablolara göre yapılır. **Zorunlu [04a] (04a Önemli 3, UX-2 ile uyumlu):** Sil, Pasife Al ve Aktif Et yalnız `userType === "COMPANY"` satırlarda görünür. Paydaş (`TSRS_COMPANY`) satırlarının menüsü bugünkü gibi kalır. Metinler `foundation/src/app/locales/{tr,en}/settings/users.ts`'e eklenir. Organizasyon ekranına dokunulmaz (AS-6). **[ERTELENDİ]** foundation Jest testleri. | Sözleşme, `03-tasarim.md`, G-8 | KK-14, KK-15, KK-21, KK-23, KK-24, KK-25, KK-26, KK-28, KK-29, KK-33 (Ekran) |
| G-8 | frontend-developer | sustable-frontend | **esg paydaş seçicisi**, `03-tasarim.md` Ekran 4 (~30 dk). `ILdapUser.adminUser` kaldırılır. `isBlocked = existingUser` olur ve `adminUser` dalı silinir. 4 locale dosyasındaki `manage.ldap.adminUser` anahtarı silinir. Mevcut `specs/share-holder-ldap.spec.tsx` güncellenir. | D-3 | KK-30, KK-31 (Ekran) |

**K-9 ayrıntısı (`LdapPersonnelPicker`): kopya.**
- **Neden:** Ortak yere taşımak, esg'deki iki diyaloğu ve spec'lerini değiştirmeyi gerektirir. Bu da bankanın
  testine girmeyen ekranlarda regresyon riski demektir.
- **Kopya:** `foundation/.../users/ldap-personnel-picker.tsx`, G-8'den sonraki hâlinden (`adminUser`'sız) alınır.
- **Arayüz:** Tasarımın önerdiği biçim şimdiden kullanılır. Veri ve yükleniyor bayrakları prop olarak gelir.
  Metinler `i18nPrefix="users.ldap"` ile okunur. `filterLdapUsers` da kopyalanır.
- **Görünüm:** Görünüm ve davranış esg ile aynıdır.
- **Sonrası:** Core'a taşıma ayrı iştir.

Giriş ekranında değişiklik yok. KK-1, KK-4, KK-6, KK-16'nın ekran kısmını QA mevcut formla doğrular.

### Backend test görevleri (KK → test sınıfı)
**[04a] Ortak taban sınıf:** Yeni `support/AbstractLdapDirectoryIntegrationTest` (`AbstractIntegrationTest`'ten
türer) aşağıdakileri **bir kez** tanımlar:
- `ldap-directory.ldif`'li statik UnboundID sunucusu,
- `@TestPropertySource`,
- `@DynamicPropertySource`,
- `SpringBeanContext` geri yükleme ve temizlik.

`ShareHolderLdapIntegrationTest` ve yeni `UserLdapIntegrationTest` bundan türer ve **aynı Spring context'i
paylaşır**; dördüncü LDAP context'i açılmaz. Taban sınıfın property'lerinde `group-search-base`,
`group-search-filter`, `user-info-base-dn` ve `companyId` **yoktur**. Bu, KK-34'ün (c) yapılandırmasıdır;
paydaş testleri bu property'lere artık bağlı değildir. LDIF'te en az iki kişiye `userPassword` eklenir (KK-16
girişi için).

| Test sınıfı | Değişiklik | Yapılandırma | KK | Görev |
|---|---|---|---|---|
| `authentication/service/LdapGroupAuthorityIntegrationTest` → **`LdapPlatformLoginIntegrationTest`** (`ldap-ad-group.ldif`) | Eski 6 senaryo silinir. Yeni senaryolar: KK-1/2 (aktif ROLE_USER grup dışı → 200, kayıt değişmez); KK-3; KK-4 (kayıtsız → 401, satır yok, `USER_NOT_FOUND`); KK-5; KK-6 (pasif → `USER_DISABLED`, değişiklik yok); KK-7/8 (paydaş, parametrik); KK-9; KK-10 (`NO_ROLE`); KK-27; KK-32; KK-33. **[04a]** KK-12'nin DB kullanıcısı bilinen bir BCrypt parolasıyla fikstürden kurulur (Küçük 9). **[04a]** KK-13 durum kodu ve `errors[0].errorCode` ile karşılaştırılır (Küçük 14). **[04a]** Sağlayıcının populator'ının `NullLdapAuthoritiesPopulator` olduğu doğrulanır (Küçük 8). **[04a]** LDAP kullanıcısı `rememberMe=true` ile girse de refresh token süresi kısa ömürlü süreyle aynıdır (K-10). **[07 B-4]** D-1'in testsiz üç satırına test eklenir: (a) dizin parolasıyla giren ama platform kaydı DB girişli olan ad → 401, `BAD_CREDENTIALS`, kayıt değişmez; (b) `loadUserByUsername` beklenmedik hata verir → 401, `BAD_CREDENTIALS`; (c) `/auth/re-send` LDAP yolu aynı kurala uyar. | **(a) dolu:** grup property'leri bilerek verilir | KK-1…KK-10, KK-11a, KK-12, KK-13, KK-27, KK-32, KK-33 | G-1 |
| `authentication/service/LdapLoginUsernameCaseIntegrationTest` (`ldap-users.ldif`) | İki senaryo, fikstürle eklenen kayda göre çevrilir: `VB0001`/`vb0001` aynı kayda düşer; `ÇAĞLA`/`CAGLA`/`cagla`/`çağla` aynı kayda düşer. Ek senaryo: kayıtsız kişi → 401, satır yok. | **(c) tanımsız:** grup, `user-info-base-dn` ve `companyId` property'leri silinir | KK-1, KK-4, KK-11c, KK-34 | G-1 |
| `controller/shareholder/ShareHolderLdapIntegrationTest` (taban sınıfa geçer) | `adminGroupMemberIsMarked` silinir; `adminUser` assert'leri `doesNotExist()` olur. `adminGroupMemberIsRejected`, `groupMemberIsAddedAsShareHolder` olur. `existingUsernameIsRejected` korunur. | (c), ortak context | KK-30, KK-31 | G-2 |
| `controller/shareholder/ShareHolderLdapDisabledIntegrationTest` | ERR470 listesine `/v1/user/ldap/departments`, `/v1/user/ldap/users` ve `POST /v1/user/ldap/add` eklenir. | LDAP kapalı | KK-23 (BE) | G-3 |
| **Yeni** `controller/user/UserLdapIntegrationTest` (taban sınıf) | KK-14 (Y-1/Y-2 200, `existingUser`). KK-15 (iki kişi ROLE_AUDITOR ile; alanların tamamı doğrulanır). KK-16 (eklenen kişi girer, `status=true`). KK-17 (commit sonrası mail; hata kaydı geri almaz; `SendEmailService` mock). KK-18 (ERR471, kayıt yok). KK-19 (ERR472, harf farkı; aksan **[ERTELENDİ]**). KK-20. KK-21 (ERR600, ERR044). KK-22 (ROLE_USER/AUDITOR/DATA_ENTRY → 403; başka şirket → 403). **[04a]** KK-22 ek: organizasyon yöneticisi kendi organizasyonundaki şirket için 200, başka organizasyonun şirketi için 403 (Küçük 10). | (c), ortak context | KK-14…KK-22, KK-34 | G-3 |
| Aynı sınıf | KK-24 (pasife al → refresh reddedilir, giriş 401; aktif et → 200). KK-25. KK-26 (ERR048/ERR061). KK-29 (`roles=[]` ile liste 200). **[04a, 07 B-3]** D-5: şirket yöneticisi `companyId` boş gönderirse status, delete, update-role ve create-user 403; organizasyon yöneticisi 200. **[04a]** `status` null → ERR600. | (c), ortak context | KK-22 (D-5), KK-24, KK-25, KK-26, KK-29 | G-5 |
| Aynı sınıf | KK-28: LDAP kullanıcısı → ERR236; `status` ve parola hash'i değişmez. DB kullanıcısı için davranış bugünkü gibi. | (c) | KK-28 | G-4 |

## Paralel çalışma
Sözleşme sabittir. Backend ve frontend **hemen ve paralel** başlar.

```
BE (tek ajan, tek worktree):  [G-1 + G-2] ─ G-3 ─ G-4 ─ G-5 ─ G-6 ──► QA (06)
FE (tek ajan, tek worktree):  G-8 (30 dk) ─ G-7 (~3 sa) ─────────────► QA (06)
```

- **Backend:** G-1 ve G-2 tek derlemede biter (populator bean'i), ~2,5 sa. G-3 FE entegrasyonu için öncelikli
  gelir. Toplam ~5,5 sa.
- **Frontend:** G-8, sonra G-7. Sözleşmeye göre yazılır; backend beklenmez.
- **Kritik yol:** [G-1+G-2] → G-3 (~4 sa), ardından QA. Uçtan uca test için `efr-test-ortami` skill'indeki
  Samba AD'li yerel kurulum kullanılır. Devre dışı AD hesabı (KK-9) ve gerçek AD (KK-11) yalnız orada ya da bankanın
  test ortamında doğrulanır.
- **İnceleme:** G-1, G-3 ve G-5 diff'i `kod-inceleyici` ve `yetki-denetcisi`'ne gider.

## Dağıtım ve geçiş notu [04a] (G-6 dokümana yazar; Direktör kapanışta bankaya iletir)
1. **İlk yönetici (04a-5):** Otomatik kayıt kalkınca, şirkette aktif bir ROLE_ADMIN LDAP kullanıcısı yoksa kimse
   kullanıcı ekleyemez; ROOT da LDAP kullanıcısı açamaz.
   - Dağıtımdan önce salt okunur kontrol sorgusu çalıştırılır: şirket 144'te aktif, silinmemiş, ROLE_ADMIN,
     COMPANY tipli LDAP kullanıcısı var mı?
   - Sonuç boşsa ROOT, `sustable-admin` ile DB girişli geçici bir şirket yöneticisi açar. Yönetici dizinden ilk
     kişileri ekledikten sonra bu hesap pasife alınır.
2. **Ortam değişkeni sırası (04a-6):**
   - Değişkenler yeni sürüm bankada doğrulandıktan **sonra** kaldırılır.
   - Eski sürüme dönülecekse önce geri konur. Aksi hâlde eski kod, grup bulamayan herkesi pasife alır
     (`AuthService:180-185`, `LdapUserService:72-76`).
3. **`USERINFOBASEDN` çifti (04a-7):** Alt çizgisiz kanonik ad önce okunur.
   - Yalnız `LDAP_CONFIGURATION_USERINFOBASEDN` kaldırılırsa DC kısmı olmayan
     `LDAP_CONFIGURATION_USER_INFO_BASE_DN` okunmaya başlar. **İkisi birlikte kaldırılır ya da ikisi birlikte
     kalır.**
   - Kalıp kalmamasına R-3 karar verir. `LDAP_CONFIGURATION_USER_SEARCH_BASE` kalır.
4. **Geçiş dökümü (AS-2/3/9):** LDAP kullanıcılarının rol ve aktiflik dökümü üç grupta çıkarılır: aktif ROLE_ADMIN
   COMPANY; pasif ve rolsüz; ROLE_ADMIN paydaş. Sorgu salt okunurdur ve G-6 tarafından yazılır.
5. **Beni hatırla:** K-10 sunucu tarafında kapatıldı. Vakıfbank FE build'inde `NEXT_PUBLIC_AUTH_REMEMBER_ME_ACTIVE`
   ayrıca doğrulanır (R-7).
6. **[07 B-5] Eski uzun ömürlü refresh token'lar:** K-10 yalnız yeni girişlere uygulanır. Dağıtımdan önce salt
   okunur kontrol çalıştırılır:
   `select count(*) from auth_refresh_token t join users u on u.id = t.user_id where u.login_type = 'LDAP' and t.remember_me`.
   Sonuç 0'dan büyükse bu satırlar onayla silinir; ilgili kullanıcılar yeniden giriş yapar. G-6 bu maddeyi dağıtım
   notuna yazar.

## KK → görev kontrol tablosu
| KK | Sahip | KK | Sahip | KK | Sahip |
|---|---|---|---|---|---|
| KK-1 | G-1 (+QA ekran) | KK-13 | G-1 | KK-25 | G-5, G-7 |
| KK-2 | G-1 | KK-14 | G-3 (BE), G-2 (`existingUser`), G-7 (Ekran) | KK-26 | G-5, G-7 |
| KK-3 | G-1 | KK-15 | G-3, G-7 | KK-27 | G-1 |
| KK-4 | G-1 (+QA ekran) | KK-16 | G-3 (+QA ekran) | KK-28 | G-4, G-7 |
| KK-5 | G-1 | KK-17 | G-3 | KK-29 | G-5, G-7 |
| KK-6 | G-1 (+QA ekran) | KK-18 | G-3 | KK-30 | G-2, G-8 |
| KK-7 | G-1 | KK-19 | G-3 (aksan varyantı **[ERTELENDİ]**) | KK-31 | G-2, G-8 |
| KK-8 | G-1 | KK-20 | G-3 | KK-32 | G-1 |
| KK-9 | G-1 (+QA: devre dışı AD hesabı) | KK-21 | G-3, G-7 | KK-33 | G-1, G-7 |
| KK-10 | G-1 | KK-22 | G-3, G-5 (D-5) | KK-34 | G-1, G-3 |
| KK-11 | G-1 (a, c); (b) **[ERTELENDİ]** | KK-23 | G-3, G-7 | KK-35 | G-6 (girdi) → Direktör kapanışı |
| KK-12 | G-1 | KK-24 | G-1 (giriş), G-5, G-7 | | |

Sahipsiz KK yok. Kısmen ertelenen KK'ler: KK-11(b) ve KK-19'un aksan varyantı (açık noktalar).

## Açık noktalar (Direktör kararıyla ertelendi) [04a]
- **AN-1 KK-11(b):** Grup tabanının `""` olduğu yapılandırma test edilmedi. (a) ve (c) test edildi. Grup property'si
  artık hiçbir alana bağlanmadığı için (K-2) (b)'nin farklı davranması beklenmez. Bankanın test ortamında
  gözlemlenebilir.
- **AN-2 Aksan eşleşmesi (R-5):** `UserRepository.findExistingLowerUsernames` aksanı yok saymıyor. Aksan farkıyla
  gelen ad, ERR472 yerine unique index (`ux_users_username_active_unaccent`) hatasıyla reddedilir. Kayıt açılmaz,
  ama mesaj genel kalır. Ayrı işte düzeltilir.
- **AN-3 foundation Jest testleri:** Yazılmadı; ekran doğrulamasını QA yapar. esg spec'i G-8'de güncellenir.
- **AN-4 Ortaklaştırma (K-4):** `ShareHolderLdapService`'in ortak servise taşınması, yeniden adlandırılması ve
  `LdapPersonnelPicker`'ın core'a alınması sonraki iştir.
- **AN-5 [07 B-3] `GET/POST /user/list`'in `companyId`'siz kullanımı:** `companyId` boşken şirket yöneticisi
  organizasyon kullanıcılarını listeleyebiliyor. Bu iş kapsamı dışında; ayrı işte D-5 deseniyle kapatılır.
- **AN-6 [07 B-6] sustable-admin `NO_ROLE` çevirisi:** Admin panelinin giriş kayıtları sekmesinde yeni neden ham
  anahtar olarak (`logs.failureReasons.NO_ROLE`) görünür. Ayrı küçük işte iki locale'e ve `LoginFailureReason`
  tipine eklenir.
- **AN-7 [07 B-8] `isSelf` kısıtı:** Kendi satırında Yetki Güncelleme'nin pasif olması LDAP kapalı build'lerde de
  geçerli oldu. KK-26 ile uyumlu bir davranış değişikliğidir; işlem gerekmez, sürüm notunda belirtilir.

## Riskler
- **R-1 Kökten grup araması (kritik):** K-1 unutulursa her girişte AD'ye kökten arama gider ve hata hâlinde 500
  döner. G-1 testi (Küçük 8) bunu yakalar.
- **R-2 Geçişte toplu yönetici:** Aktif her LDAP şirket kullanıcısı ROLE_ADMIN kalır (AS-2, KK-32). Dağıtım notu
  madde 4'teki döküm bankaya verilir. ROLE_ADMIN'e çekilmiş paydaş çıkarsa ayrı onayla düzeltilir.
- **R-3 `USERINFOBASEDN`:** Analiz tablosu "kaldırılır" diyor. Ancak `LdapService.getUserInfo`, ESG/TSRS eski
  e-posta ile iç paydaş PLATFORM yolunda kullanılıyor. Bu yola LDAP açıkken ekrandan ulaşılmıyor; yalnız API ile
  ulaşılabiliyor. Kaldırılırsa yalnız o yol `USER_NOT_FOUND` döner. Karar kapanışta verilir; dağıtım notu madde
  3'teki "ikisi birlikte" kuralı geçerlidir.
- **R-4 Yetki (IDOR):** Yeni uçlar `hasAccessCompany`'nin nullable olmayan sürümünü kullanır. Mevcut uçlardaki açık
  D-5 ile kapatılır.
- **R-5 Aksan:** AN-2.
- **R-6 Paydaş parola sıfırlama (bilgi):** ESG/TSRS paydaş reset uçları LDAP paydaşında `status=false` yapıp LDAP
  daveti gönderiyor. KK-28 kapsamı dışında kalır; bu işte dokunulmaz.
- **R-7 Açık oturum (AS-4):** K-10 ile azaltıldı. Normal refresh süresi (en çok 12 saat) kabul edildi.
- **R-8 Test süresi:** Ortak taban sınıf sayesinde yeni LDAP context'i açılmaz.

## Değişiklik kaydı
- **2026-12-07 sürüm 2.** Neden: `04a-plan-incelemesi.md` ve Direktör kararları.
  - Değişen kararlar ve sözleşme maddeleri:
    - K-4: taşıma yapılmaz; `ShareHolderLdapService` yerinde kalır, `createUser`'a `roleType` eklenir.
    - Yeni K-10: LDAP'ta `rememberMe=false`.
    - Y-1/Y-2: veri kaynağı `ShareHolderLdapService`.
    - Y-3: `usernames` için `@Size(max = 500)`.
    - D-1: kontrol sırası değişti, `UsernameNotFoundException` denetime yazılıyor, `rememberMe` satırı eklendi.
    - D-4: `status` null → ERR600.
    - Yeni D-5: `companyId` boşsa yalnız organizasyon yöneticisi geçer.
  - Etkilenen görevler:
    - G-1: Önemli 1 ve 4; Küçük 8, 9, 14.
    - G-2: küçüldü; aksan düzeltmesi ertelendi.
    - G-3: Küçük 10 ve 13.
    - G-5: Önemli 2, Küçük 11; Küçük 12 isteğe bağlı.
    - G-6: kısa doküman ve dağıtım notu (04a madde 5, 6, 7).
    - G-7: Önemli 3; Jest testleri ertelendi.
  - Testler:
    - Ortak taban sınıf `AbstractLdapDirectoryIntegrationTest` eklendi.
    - KK-11(b) ertelendi.
    - KK-19'un aksan varyantı ertelendi.
- **2026-12-07 sürüm 3.** Neden: `07-inceleme.md` ve Direktör kararları.
  - Sözleşme:
    - D-5 `POST /user/create-user`'ı da kapsar (B-3). `companyId` boşken ya da ORGANIZATION tipli kullanıcı
      oluşturulurken yalnız `ROLE_ADMIN_ORGANIZATION` geçer.
    - Y-3 adım 4: Davet maili commit sonrasında asenkron gönderilir; yanıt sözleşmesi değişmez (B-2).
  - Görevler:
    - G-5: create-user koruması ve testi.
    - G-1: B-4 testleri (`loginType` uyuşmazlığı, beklenmedik arama hatası, re-send).
    - G-6: B-5 refresh token kontrol sorgusu dağıtım notuna girer.
  - Açık noktalar: AN-5 (`/user/list`), AN-6 (B-6), AN-7 (B-8).
