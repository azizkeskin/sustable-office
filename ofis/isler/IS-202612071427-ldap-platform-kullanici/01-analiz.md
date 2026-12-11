# 01 — Analiz: IS-202612071427 ldap-platform-kullanici

Yazan: İş Analisti · Sürüm: onaylı (2026-12-07)

Kod tabanı: `vakifbank` tabanlı worktree'ler (`sustable-backend/.claude/worktrees/is-202612071427`,
`sustable-frontend/.claude/worktrees/is-202612071427`). Aşağıdaki yollar `src/main/java/io/sustable/api/`
(backend) ve `platform/` (frontend) altına göredir.

## Amaç
Vakıfbank'ta platforma erişim bugün tek bir AD grubunun (`gB472473KUL`) doğrudan üyeliğine bağlı. Grup üyesi
olan herkes girişte Yönetici yapılıyor. İç içe gruptan (`gB472473YON`) gelenler ve başka gruplardaki kişiler
giremiyor. Banka "platform üzerinden kullanıcı tanımlama" yöntemini seçti: erişimin kaynağı AD grubu değil,
platformdaki kullanıcı kaydı olacak. Yönetici, platforma erişecek personeli kurum dizininden seçip ekler ve
rolünü atar. Personel kurumsal kullanıcı adı ve parolasıyla girer. Rol değişikliği, pasife alma ve silme
platformdan yapılır. AD hesabı kapatılan personel zaten parola doğrulamasından geçemez. İşin sonunda bankanın
kaldırabileceği LDAP ortam değişkenlerinin listesi verilir.

## Mevcut durum

### Giriş (LDAP) — koddan doğrulandı
- Sağlayıcı sırası önce LDAP, sonra DB (`authentication/configuration/WebSecurityConfiguration.java:85-101`).
  LDAP sağlayıcısına özel bir `DefaultLdapAuthoritiesPopulator` verilir (`:93`, bean `:188-200`). Bu
  populator yalnız `groupSearchBase` alır, SUBTREE arar ve filtresi hep varsayılan `(member={0})`'dir.
  DSL'e verilen `groupSearchFilter` ve `rolePrefix` özel populator kullanıldığı için **yok sayılır**.
- `AuthService.enrichUserDetails` (`authentication/service/AuthService.java:166-196`):
  - Kayıtlı kullanıcının grup yetkisi varsa `LdapUserService.checkRoles` çalışır. Bu çağrı rolleri
    **{ROLE_ADMIN}** yapar ve kullanıcıyı etkinleştirir (`LdapUserService.java:66-77`). Kullanıcı tipine
    bakılmaz; paydaş (ESG_COMPANY/TSRS_COMPANY) kullanıcısı da grup üyesiyse ROLE_ADMIN olur.
    Yönetici platformda başka bir rol verse bile sonraki girişte rol ROLE_ADMIN'e döner. Pasife alınmış
    kullanıcı da yeniden aktif edilir.
  - Kayıtlı kullanıcının grup yetkisi yoksa ve tipi paydaş değilse yine `checkRoles` çalışır: **rolleri
    boşaltılır, `is_enabled=false` yapılır, kayda yazılır** ve giriş `BadCredentialsException` ile reddedilir.
    Paydaş tipleri gruptan bağımsız girer.
  - Kayıtsız kullanıcı (`USER_NOT_FOUND`) için iki durum var. Grup yetkisi varsa
    `LdapUserService.createNewUserForLdap` hesabı ROLE_ADMIN ile **otomatik açar** (`LdapUserService.java:39-64`).
    Bu sırada şirket `ldap.configuration.company-id` olur, ad/e-posta/unvan `LdapService.getUserInfo` ile
    `user-info-base-dn` altından okunur. Grup yetkisi yoksa giriş reddedilir.
- LDAP yolunda girişte `is_enabled` kontrolü **yoktur**. `enrichUserDetails` → `loadUserByUsername(.., LDAP)`
  → `getLoginDto` zinciri token üretir. Pasif kullanıcı (ör. pasif paydaş) token alır ama her istekte
  `AuthTokenFilter` `USER_NOT_ENABLE` ile reddedilir (`authentication/jwt/AuthTokenFilter.java:69`). DB
  yolunda ise Spring'in hazır kontrolü `DisabledException` verir.
- Sonuç: bugün aktif olan her LDAP şirket kullanıcısının rolü fiilen ROLE_ADMIN'dir, çünkü her girişte
  ROLE_ADMIN'e çekilir.

### `GROUPSEARCHBASE` boş olursa bugün ne olur (soru 3) — doğrulandı
- `DefaultLdapAuthoritiesPopulator` (spring-security-ldap 7.1.2 kaynağı, satır 164-174 ve 224-233):
  - `null` verilirse grup araması yapılmaz ve yetki boş kalır.
  - `""` verilirse arama "context source base"ten, yani `BASEDN`'den yapılır. Vakıfbank'ta `BASEDN` boştur;
    tüm DN'ler tam yazılıyor (2026-10 kurulum notu).
- Ortam değişkeni **tanımlı ve boş** (`""`) ise: değer `""` bağlanır ve populator dizin kökünden
  `(member={0})` arar. AD'nin bu aramaya verdiği yanıta göre iki sonuç olabilir:
  - Kişinin herhangi bir gruptaki doğrudan üyeliği bulunursa kayıtlı herkes ROLE_ADMIN olur, kayıtsız herkes
    ROLE_ADMIN olarak otomatik açılır.
  - Hiç sonuç dönmezse aşağıdaki "yetki yok" davranışı çalışır.

  İki sonuç da kabul edilemez. Hangisinin olacağı gerçek AD'de denenmedi.
- Ortam değişkeni **hiç tanımlı değil** ise "boş" olmaz: `application-default.properties:112`'deki varsayılan
  `ldap.configuration.group-search-base=CN=gB472473KUL,OU=Diger,OU=GM,OU=Vakifbank` devreye girer. Bu değerde
  DC kısmı yoktur ve `BASEDN` boştur; AD bu durumda `000020D6 DIR_ERROR` verir (aynı hata 2026-10'da
  `USERINFOBASEDN` için görüldü). Bu yüzden LDAP girişleri büyük olasılıkla hataya düşer.
- Grup yetkisi boş döndüğünde (null taban ya da sonuçsuz arama) **evet, kayıtlı COMPANY kullanıcıları pasife
  alınır ve rolleri silinir** (`AuthService.java:180-185` → `LdapUserService.java:72-76`). Giriş
  `BadCredentialsException` ile reddedilir. Her deneme `invalid_login_attempt`'e yazılır; 15 dakikada 10
  denemeden sonra kullanıcı adı geçici olarak kilitlenir (`AuthService.java:213-219`). Paydaşlar girer.
- Sonuç: Ortam değişkenini boşaltmak ya da kaldırmak tek başına çözüm değildir. Kod değişikliği şarttır.

### Şirket kullanıcısı yönetimi bugün (soru 1)
- **Ekran:** `platform/foundation`, yol `/[lang]/settings/users` (`foundation/src/app/[lang]/settings/users/page.tsx`).
  COMPANY tipli ve ROLE_ADMIN olan kullanıcı `views/company-settings/users/index.tsx`'i görür. ORGANIZATION
  tipli yönetici `views/organization-settings/users`'ı görür.
- **Backend uçları** (`controller/user/UserController.java`, `REST_USER_CONTROLLER` = `/v1/user`): hepsinde
  `hasAnyRole('ROLE_ADMIN_COMPANY','ROLE_ADMIN_ORGANIZATION')` ve `hasAccessCompany(companyId,true)` var.
  Yetki adı `<rol>_<kullanıcı tipi>` biçimindedir (`UserDetailsImpl.java:55-61`).

  | İşlem | Uç | Davranış (`service/organization/user/UserOrchestrator.java`) | FE |
  |---|---|---|---|
  | Listele | `GET /user/list` | Şirketin ESG_COMPANY dışındaki kullanıcıları; TSRS_COMPANY paydaşları da listede (`UserRepository.java:70-94`) | var |
  | E-posta ile davet | `POST /user/create-user` | Kullanıcı adı = e-posta, **giriş tipi DB**, `status=false`, rastgele parola maille gider (`:163-187`, `UserMapperDecorator.java:222-241`) | LDAP açıkken **gizli** (`index.tsx:137`) |
  | Rol değiştir | `PUT /user/update-role` | Tek rol; kendi rolü değişmez (`:202-214`) | var (4 rol: `edit-user-roles-dialog.tsx`) |
  | Pasife al / aktif et | `PUT /user/status` | `is_enabled` değişir; pasifte tüm oturumlar düşer (`:146-161`) | **FE'de hiç yok** (çağıran yok) |
  | Sil | `DELETE /user/delete` | Soft delete + `is_enabled=false` (`:116-144`) | LDAP açıkken **gizli**; yönetici rolündekilerde pasif |
  | Parola sıfırla | `PUT /user/reset-password` | `status=false`, yeni parola maili; **LDAP tipine bakmaz** (`:189-200`) | LDAP açıkken gizli |
  | Tesis yetkisi | `PUT /user/company/update-facility` | | var (yönetici rolündekilerde pasif) |

- **LDAP tipli kullanıcı bu ekranlardan eklenemez.** Davet ucu her zaman DB tipli kullanıcı açar. LDAP
  kurulumunda düğme gizli olduğu için bugün tek yol girişte otomatik kayıttır. `UserDto`'da giriş tipi
  alanı yoktur.
- Parola sıfırlama LDAP kullanıcısına uygulanırsa `status=false` olur. Kullanıcı bu durumda "bilgileri güncelle"
  ekranına düşer (`UserStatusCheckerFilter`). Bu ekran eski parolayı ister (`UserOrchestrator.enrichUserInfo`)
  ve LDAP kullanıcısı bu parolayı bilmez, yani kullanıcı takılır. Ekranda düğme gizli; uç ise korumasız. Aynı
  kontrol `PasswordResetService.java:65` ve `AdminUserService.java:154`'te var (`ERR236`).

### Dizinden seçim bugün (soru 2): `ShareHolderLdapService`
- Uçlar: `GET /share-holder/ldap/departments` ve `GET /share-holder/ldap/users?department=`
  (`controller/shareholder/ShareHolderLdapController.java`). Yetki `hasAccessCompany` ve `USER_ROLES`.
  ESG/TSRS iç paydaş ekranları kullanır. FE tarafında bileşen `platform/esg/src/components/share-holder/ldap-personnel-picker.tsx`
  (316 satır) yalnız esg uygulamasındadır.
- Dizin tarafı `LdapDirectoryService`'te. Seçilebilir personel `directory-search-filter` ile belirlenir:
  varsayılan olarak CN'i VT/VB ile başlayan kişi hesapları; **AD'de devre dışı hesaplar elenir**. Taban
  `directory-search-base`, o boşsa `user-search-base`'tir. Kullanıcı adı özniteliği `user-info-search-filter`
  (`sAMAccountName`) değeridir ve girişteki kanonik adla aynıdır. Liste 15 dakika önbellekte tutulur. Kayıtta
  kullanılan `findByUsernames` önbelleğe bakmaz.
- `resolveNewUsers` üç kontrol yapar; herhangi biri tutarsa hiçbir kişi eklenmez:
  - Kişi dizinde yok → `ERR471`.
  - Platformda silinmemiş hesabı var → `ERR472`.
  - **Yetki grubu üyesi** → `ERR475`. Bu kontrol `findAdminGroupMembers` ile her kişi için girişteki
    populator'ı çalıştırır. Gerekçesi şudur: grup üyesi girişte ROLE_ADMIN alır, paydaş hesabıyla giremez.
- `createUser` LDAP tipli kullanıcı açar. Rol sabit ROLE_DATA_ENTRY, kullanıcı tipi parametreyle gelir,
  `status=true`, parola rastgele ve kullanılmaz.
- `sendInvitesAfterCommit` commit sonrası `ldap-share-holder-user-invite.html` ile davet maili gönderir. Mail
  hatası kaydı geri almaz. Şablon metni geneldir ("<şirket> sizi Sustable'a katılmaya davet etti", kullanıcı
  adı, giriş bağlantısı) ve şirket kullanıcısı için de uygundur.
- **Yeni modelde yeniden kullanım:** müdürlük/personel listesi, `findByUsernames` ile dizinden yeniden okuma,
  "dizinde yok" ve "hesabı var" kontrolleri ile davet maili olduğu gibi kullanılabilir. `createUser` için
  rol ve kullanıcı tipi seçilebilir olmalıdır (şirket kullanıcısında COMPANY + seçilen rol).
  **"Yetki grubu üyesi" kontrolü yeni modelde anlamsızdır.** Gruptan rol türetilmeyeceği için bu kontrol
  hem paydaş akışından hem yeni akıştan kalkar (IK-17). Liste yanıtındaki `adminUser` işareti hep `false`
  olur ya da kaldırılır; bu karar Proje Yöneticisinindir. Böylece girişte ve listede kişi başına yapılan grup
  sorgusu da ortadan kalkar.

### Ortam değişkeni bağlama (soru 5) — kanıtlı
- `LdapConfigProperties` `@ConfigurationProperties(prefix = "ldap.configuration")` JavaBean'idir
  (`authentication/configuration/LdapConfigProperties.java`).
- Spring Boot 4.1.2 kaynağına göre bağlama şöyle çalışır:
  - `JavaBeanBinder:359` alan adını `DataObjectPropertyName.toDashedForm` ile `user-info-base-dn` biçimine
    çevirir.
  - `SystemEnvironmentPropertyMapper.map` bu adı sırasıyla dört ortam adına çevirir: (1) kanonik
    `LDAP_CONFIGURATION_USERINFOBASEDN` (tireler atılır), (2) eski biçim `LDAP_CONFIGURATION_USER_INFO_BASE_DN`
    (tire `_` olur), sonra bunların küçük harflileri (`ConfigurationPropertyName.java:555-557`).
  - `SpringConfigurationPropertySource.getConfigurationProperty` ilk bulunan değeri döndürür (`:77-85`).
  - **Sonuç:** alt çizgili adlar bağlanır. İki biçim birlikte tanımlıysa **kanonik (alt çizgisiz) ad kazanır**.
    Ortam değişkenleri `application-default.properties`'i ezer.
- Bunun bankadaki sonuçları:
  - `LDAP_CONFIGURATION_USER_SEARCH_BASE` → `userSearchBase`'e bağlanır (eski biçim). Ekranda kanonik
    `USERSEARCHBASE` görünmüyor, ama üst satırlar kesik.
  - `LDAP_CONFIGURATION_USER_INFO_BASE_DN` (`OU=Personel,OU=EBIS,OU=Vakifbank`, "2 Aralık'ta eklendi")
    **bugün hiç okunmuyor**, çünkü aynı alana bağlanan `LDAP_CONFIGURATION_USERINFOBASEDN` da tanımlı ve önce
    o okunuyor. Bu değer okunsaydı da DC kısmı olmadığı için hata verirdi.
  - `LDAP_CONFIGURATION_GROUPSEARCHFILTER` bağlanır ama bugün de etkisizdir (bkz. Giriş).
- `${...}` yer tutucusu **yok**. `src/main/resources/application-*.properties|yml` ve `helm/` içinde `${LDAP…}`
  ya da `${ldap…}` bulunmadı. Profil: `Dockerfile:20` → `spring.profiles.active=default`. Vakıfbank'a özel
  profil dosyası yok. `application-default.properties:110-113`'te düz değerler var: `management.health.ldap.enabled=false`,
  `groupSearchFilter=(member={0})`, `group-search-base=CN=gB472473KUL,OU=Diger,OU=GM,OU=Vakifbank`,
  `company-mail-domain=@vakifbank.com.tr`.
- Helm: `values.yaml:93-102` `env:` altında LDAP anahtarları boş durur. `templates/secret.yaml` bunları
  Secret'a yazar, `deployment.yaml:29` `envFrom` ile konteynere verir. Bağlama yine yukarıdaki relaxed
  binding'dir.

#### Ortam değişkenleri: kullanım ve iş sonrası durum (kapanış listesinin dayanağı)
| Değişken (ekrandaki) | Bağlandığı alan | Kodda kullanan | Bugünkü etkisi | İş sonrası öneri |
|---|---|---|---|---|
| `LDAP_CONFIGURATION_URL` (kesik) | `url` | `contextSource` | bağlantı | **kalır** |
| `LDAP_CONFIGURATION_BASEDN` (kesik; notlara göre boş) | `baseDn` | `contextSource` | taban | **kalır** |
| `…USERDN` | `userDn` | `contextSource` | servis hesabı bind'i | **kalır** |
| `LDAP_CONFIGURATION_PASSWORD` | `password` | `contextSource` | servis hesabı bind'i | **kalır** |
| `LDAP_CONFIGURATION_USER_SEARCH_BASE` | `userSearchBase` (eski biçim) | giriş araması; dizin listesi tabanı | var | **kalır** |
| `LDAP_CONFIGURATION_USERSEARCHFILTER` | `userSearchFilter` | giriş araması | var | **kalır** |
| `LDAP_CONFIGURATION_USERINFOSEARCHFILTER` | `userInfoSearchFilter` | kanonik ad eşleme, dizin listesi | var (varsayılan `uid`!) | **kalır**: kaldırılırsa `uid`'e düşer, giriş ve dizin bozulur |
| `LDAP_CONFIGURATION_ENABLED` | `enabled` | tüm LDAP bean'leri | var | **kalır** |
| `LDAP_CONFIGURATION_POOLED` | `pooled` | `contextSource` | var | **kalır** |
| `LDAP_CONFIGURATION_GROUPSEARCHBASE` | `groupSearchBase` | populator, paydaş yönetici kontrolü | grup kapısı | **kaldırılır** (AS-1 kabulüyle; koddaki varsayılan da kalkmalı) |
| `LDAP_CONFIGURATION_GROUPSEARCHFILTER` | `groupSearchFilter` | yalnız DSL (yok sayılıyor) | **zaten etkisiz** | **kaldırılır** |
| `LDAP_CONFIGURATION_USERINFOBASEDN` | `userInfoBaseDn` | yalnız `LdapService.getUserInfo` ← otomatik kayıt | otomatik kayıtta kişi bilgisi | **kaldırılır** (otomatik kayıt kalkınca kullanan kalmaz) |
| `LDAP_CONFIGURATION_USER_INFO_BASE_DN` | `userInfoBaseDn` (eski biçim) | — | **zaten etkisiz** (kanonik ad önce okunuyor) | **kaldırılır** |
| `LDAP_CONFIGURATION_COMPANYID` | `companyId` | yalnız `LdapUserService.createNewUserForLdap` | otomatik kayıtta şirket | **kaldırılır** (şirket, ekleyen yöneticinin şirketidir) |

Kesin liste geliştirme bittikten sonra kodda kalan `getX()` çağrılarına göre kapanışta doğrulanır. Ekranın
kesik üst satırlarında başka anahtarlar olabilir (ör. `DIRECTORY_*`, `SSL*`); bunlar bankadan tam listeyle
teyit edilmelidir.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| Şirket Yöneticisi (COMPANY + ROLE_ADMIN → `ROLE_ADMIN_COMPANY`) | Dizinden kullanıcı ekler; rol değiştirir; pasife alır/aktif eder; siler; tesis yetkisi verir | Yalnız kendi şirketi (`hasAccessCompany(companyId,true)`); kendi hesabında rol/durum/silme yapamaz |
| Organizasyon Yöneticisi (`ROLE_ADMIN_ORGANIZATION`) | Backend'de şirket yöneticisiyle aynı yetki (mevcut `/user` uçları gibi) | Ekran kapsamı AS-6 |
| Kullanıcı / Denetçi / Veri Giriş Sorumlusu (COMPANY) | Kullanıcı yönetimi yok | Uçlar 403 döner; ekran `AccessLevelRoles ROLE_ADMIN` ile kapalı |
| İç paydaş (ESG_COMPANY / TSRS_COMPANY, LDAP) | Paydaş ekranı | Giriş kuralı şirket kullanıcısıyla aynı (kayıtlı + aktif); rolü girişte değişmez |
| ROOT (sustable-admin) | Değişmez | Bu iş kapsamı dışında |

Veri kilidi (`@CheckDataLock`) ve hesaplama bu işte etkilenmez.

## İş kuralları
Giriş
- **IK-1:** LDAP açık kurulumda platforma erişimin tek kaynağı platformdaki kullanıcı kaydıdır; AD grup üyeliği girişte hiçbir şekilde değerlendirilmez.
- **IK-2:** Kurumsal kullanıcı adı ve parolası dizinde doğrulanamayan (yanlış parola, devre dışı ya da silinmiş AD hesabı) kişi giriş yapamaz.
- **IK-3:** Dizinde doğrulanan ama platformda silinmemiş kaydı olmayan kişi giriş yapamaz; girişte kullanıcı kaydı otomatik açılmaz.
- **IK-4:** Platformda pasif (`is_enabled=false`) olan kullanıcı, tipi ne olursa olsun (şirket ya da paydaş) LDAP ile giriş yapamaz ve kendisine token verilmez.
- **IK-5:** Rolü olmayan kullanıcı giriş yapamaz.
- **IK-6:** Giriş, kullanıcının rolünü, aktifliğini, şirketini ve diğer kayıt alanlarını değiştirmez.
- **IK-7:** Reddedilen girişlerin kullanıcıya dönen hata yanıtı tek tiptir (kayıtsız, pasif ve yanlış parola ayırt edilmez); ayrım yalnız giriş denetim kaydında tutulur.
- **IK-8:** Grup ayarlarının (`group-search-base`, `group-search-filter`) dolu, boş ya da tanımsız olması giriş davranışını değiştirmez (AS-1 önerisine bağlı).

Dizinden şirket kullanıcısı ekleme
- **IK-9:** LDAP açık kurulumda Şirket Yöneticisi, şirket kullanıcısını yalnız kurum dizininden seçerek ekler.
- **IK-10:** Seçilebilir kişiler, iç paydaş seçimindeki dizin kuralıyla aynıdır: seçilebilir personel filtresi geçerlidir, AD'de devre dışı hesaplar listede yer almaz.
- **IK-11:** Eklenen kişinin kullanıcı adı, adı, e-postası ve unvanı kayıt anında dizinden okunur; istemciden gelen kişi bilgisi kullanılmaz.
- **IK-12:** Platformda silinmemiş hesabı (herhangi bir tipte, harf ve Türkçe aksan farkı dahil) bulunan kişi yeniden eklenemez.
- **IK-13:** Bir eklemedeki kişilerden biri eklenemiyorsa hiçbiri eklenmez ve hata mesajı sorunlu kişilerin adlarını içerir.
- **IK-14:** Eklenen kullanıcı yöneticinin şirketine bağlı, LDAP girişli bir şirket kullanıcısıdır; aktif başlar ve "bilgileri güncelle" adımına düşmez.
- **IK-15:** Eklemede yöneticinin seçtiği rol (Yönetici, Kullanıcı, Veri Giriş Sorumlusu, Denetçi) atanır (AS-5).
- **IK-16:** Eklenen her kişiye kayıt kesinleştikten sonra davet maili gider; mail hatası kaydı geri almaz.

Yönetim
- **IK-17:** İç paydaş eklerken "AD yetki grubu üyesi" engeli kalkar; "platformda hesabı var" engeli sürer.
- **IK-18:** LDAP açık kurulumda yönetici, şirket kullanıcısını pasife alabilir ve yeniden aktif edebilir.
- **IK-19:** LDAP açık kurulumda yönetici, şirket kullanıcısını silebilir; yönetici rolündeki kullanıcıyı silme kısıtı bugünkü gibi sürer.
- **IK-20:** LDAP girişli kullanıcının parolası platformda sıfırlanamaz.
- **IK-21:** Yönetici kendi hesabının rolünü, aktifliğini ve kaydını değiştiremez (bugünkü kural).
- **IK-22:** LDAP açık kurulumda e-posta ile davet (DB girişli kullanıcı) ekranda sunulmaz (bugünkü gibi; AS-8).

Geçiş
- **IK-23:** Geçişte mevcut kullanıcı kayıtlarında (rol, aktiflik) toplu değişiklik yapılmaz (AS-2, AS-3).

## Kabul kriterleri
Her KK test edilebilir olmalı: "<koşul> olduğunda <beklenen sonuç>". "BE" backend entegrasyon testi
(UnboundID dizini, `AbstractIntegrationTest`), "Ekran" foundation `/settings/users` ya da giriş ekranıdır.

Giriş
- **KK-1:** Platformda aktif, rolü Kullanıcı (ROLE_USER) olan LDAP şirket kullanıcısı doğru kurumsal parolayla girdiğinde giriş başarılı olur, yanıttaki rol `ROLE_USER_COMPANY` olur, kayıtta rol ROLE_USER ve `is_enabled=true` kalır. (BE + Ekran) (IK-1, IK-6)
- **KK-2:** Kullanıcı AD'de `gB472473KUL` dahil hiçbir yetki grubunun üyesi değilse ama platformda aktifse giriş başarılı olur. (BE) (IK-1)
- **KK-3:** `gB472473KUL` üyesi olan ve platformda rolü Veri Giriş Sorumlusu olan kullanıcı girdiğinde rolü ROLE_DATA_ENTRY kalır, ROLE_ADMIN'e çekilmez. (BE) (IK-1, IK-6)
- **KK-4:** Dizinde parolası doğru ama platformda kaydı olmayan kişi girdiğinde (grup üyesi olsa da olmasa da) giriş reddedilir, `users` tablosuna satır eklenmez ve denetim kaydına `LOGIN_FAILURE` / `USER_NOT_FOUND` yazılır. (BE + Ekran) (IK-3, IK-7)
- **KK-5:** Platformdaki kaydı silinmiş (`is_deleted=true`) kişi doğru parolayla girdiğinde giriş reddedilir ve yeni kayıt açılmaz. (BE) (IK-3)
- **KK-6:** Platformda pasif LDAP şirket kullanıcısı doğru parolayla girdiğinde giriş reddedilir, token üretilmez, denetim kaydına `USER_DISABLED` yazılır, kaydın rolleri ve `is_enabled` değeri değişmez. (BE + Ekran) (IK-4, IK-6, IK-7)
- **KK-7:** Pasif iç paydaş (ESG_COMPANY ya da TSRS_COMPANY, LDAP) doğru parolayla girdiğinde giriş reddedilir ve token üretilmez. (BE) (IK-4)
- **KK-8:** Aktif iç paydaş, grup üyesi olsa da olmasa da girdiğinde giriş başarılı olur ve rolü (ROLE_DATA_ENTRY) değişmez. (BE) (IK-1, IK-6)
- **KK-9:** Parola yanlışsa ya da AD hesabı devre dışıysa giriş reddedilir ve platform kaydı değişmez. (BE: yanlış parola; Ekran/test ortamı: devre dışı hesap) (IK-2, IK-6)
- **KK-10:** Platformda aktif ama rolü olmayan kullanıcı doğru parolayla girdiğinde giriş reddedilir. (BE) (IK-5)
- **KK-11:** Grup tabanı (a) dolu, (b) `""` ya da (c) hiç tanımsız olduğunda KK-1…KK-10 aynı sonucu verir ve kayıtlı hiçbir kullanıcı girişte pasife alınmaz. (BE, üç yapılandırma) (IK-8)
- **KK-12:** LDAP açıkken DB girişli kullanıcı (ör. ROOT) DB parolasıyla bugünkü gibi girer; LDAP girişli kullanıcı DB'deki rastgele parolayla giremez. (BE, regresyon) (IK-1)
- **KK-13:** Kayıtsız kişinin reddi, pasif kullanıcının reddi ve yanlış parolanın reddi istemciye aynı HTTP durumu ve aynı hata gövdesiyle döner. (BE) (IK-7)

Dizinden ekleme
- **KK-14:** Şirket Yöneticisi `/settings/users` ekranında "Dizinden kullanıcı ekle" ile müdürlük listesini ve seçtiği müdürlüğün personelini görür; platformda hesabı olan kişi "kayıtlı" işaretli görünür ve seçilemez. (Ekran) (IK-9, IK-10, IK-12)
- **KK-15:** Yönetici iki kişi seçip Denetçi rolüyle kaydettiğinde iki kayıt açılır. Kayıtların değerleri: kullanıcı tipi COMPANY; giriş tipi LDAP; şirket ve organizasyon yöneticininki; `userCompanies` = o şirket; rol ROLE_AUDITOR; `is_enabled=true`; `status=true`; kullanıcı adı dizindeki kanonik `sAMAccountName`; ad, e-posta ve unvan dizindeki değerler. Kişiler listede "Aktif" ve "Denetçi" olarak görünür. (BE + Ekran) (IK-11, IK-14, IK-15)
- **KK-16:** KK-15'te eklenen kişi kurumsal parolasıyla girdiğinde giriş başarılı olur ve "bilgileri güncelle" ekranına yönlenmez. (BE + Ekran) (IK-14, IK-1)
- **KK-17:** KK-15'teki ekleme commit edildikten sonra her kişiye davet maili gönderilir. Mail gönderimi hata verirse kayıtlar yine kalır. (BE) (IK-16)
- **KK-18:** İstekte dizinde olmayan ya da seçilebilir personel filtresi dışında kalan (devre dışı AD hesabı dahil) bir ad bulunduğunda hiçbir kişi eklenmez ve hata mesajında o adlar yer alır (`ERR471` benzeri). (BE) (IK-10, IK-13)
- **KK-19:** İstekte platformda hesabı olan bir kişi bulunduğunda (şirket ya da paydaş tipi, harf farkıyla yazılmış ad dahil) hiçbir kişi eklenmez ve hata mesajında kişinin adı ve kullanıcı adı yer alır (`ERR472` benzeri). (BE) (IK-12, IK-13)
- **KK-20:** Daha önce silinmiş bir kullanıcının kişisi dizinden yeniden eklendiğinde yeni kayıt açılır ve kişi girebilir. (BE) (IK-12, IK-19)
- **KK-21:** Seçim boşken ya da rol seçilmeden kaydedildiğinde doğrulama hatası döner ve kayıt açılmaz. (BE + Ekran) (IK-15)
- **KK-22:** Kullanıcı, Denetçi ya da Veri Giriş Sorumlusu rolündeki şirket kullanıcısı dizinden ekleme ve dizin listeleme uçlarını çağırdığında 403 döner. Yönetici başka şirketin `companyId`'siyle çağırdığında da 403 döner. (BE) (IK-9)
- **KK-23:** LDAP kapalı kurulumda dizinden ekleme ucu `ERR470` döner. Ekranda "Dizinden kullanıcı ekle" görünmez, e-posta ile davet görünür (`NEXT_PUBLIC_AUTH_LDAP_ACTIVE=false`). (BE + Ekran) (IK-9, IK-22)

Yönetim
- **KK-24:** LDAP açıkken yönetici listede bir kullanıcıyı pasife aldığında `is_enabled=false` olur, kullanıcının açık oturumları düşer (refresh reddedilir) ve sonraki girişi reddedilir. Aktif ettiğinde kullanıcı yeniden girebilir. (BE + Ekran) (IK-18, IK-4)
- **KK-25:** LDAP açıkken yönetici listede "Sil" işlemini görür; yönetici rolündeki kullanıcıda işlem pasiftir. Silinen kullanıcı giriş yapamaz (KK-5). (Ekran + BE) (IK-19)
- **KK-26:** Yönetici kendi hesabını pasife almaya, silmeye ya da rolünü değiştirmeye çalıştığında işlem bugünkü hata koduyla reddedilir. (BE) (IK-21)
- **KK-27:** Yönetici LDAP kullanıcısının rolünü Kullanıcı yaptıktan sonra kullanıcı giriş yaptığında rol Kullanıcı kalır. (BE) (IK-6)
- **KK-28:** LDAP girişli kullanıcı için parola sıfırlama ucu çağrıldığında `ERR236` döner, kullanıcının `status` ve parola değeri değişmez. Ekranda işlem görünmez. (BE + Ekran) (IK-20)
- **KK-29:** Rolü olmayan kullanıcı listede rol sütunu boş ya da "Rol yok" olarak görünür ve ekran hata vermez. Yönetici rol atayıp aktif edince kullanıcı girebilir. (Ekran + BE) (IK-5, IK-18)

İç paydaş
- **KK-30:** İç paydaş eklerken `gB472473KUL` üyesi olan kişi seçildiğinde `ERR475` dönmez ve kişi paydaş kullanıcısı olarak eklenir. Personel listesinde bu kişi seçilebilir görünür. (BE + Ekran esg) (IK-17)
- **KK-31:** İç paydaş eklerken platformda hesabı olan kişi seçildiğinde `ERR472` dönmeye devam eder. (BE, regresyon) (IK-17, IK-12)

Geçiş
- **KK-32:** Yeni sürümden önce grup yoluyla ROLE_ADMIN almış ve aktif olan kullanıcı, yeni sürümde (gruptan çıkarılmış olsa bile) girdiğinde giriş başarılı olur ve rolü ROLE_ADMIN kalır. (BE: kayıt fikstürle hazırlanır) (IK-23, IK-1)
- **KK-33:** Yeni sürümden önce gruptan çıktığı için pasif ve rolsüz kalmış kullanıcı yeni sürümde girdiğinde reddedilir. Yönetici rol atayıp aktif edince giriş yapabilir. (BE) (IK-23, IK-4, IK-5)

Yapılandırma
- **KK-34:** `group-search-base`, `group-search-filter`, `user-info-base-dn` ve `company-id` tanımsızken uygulama açılır ve KK-1, KK-4, KK-15 geçer. (BE: bu özellikler verilmeden ayağa kalkan test context'i) (IK-8)
- **KK-35:** Kapanışta bankaya kaldırılacak ve kalacak LDAP ortam değişkenlerinin listesi, gerekçesi ve "kaldırılırsa ne olur" notuyla verilir. Liste, koddaki son kullanım taramasıyla doğrulanmış olur. (Belge) (IK-8)

## Veri etkisi
- **Yeni / değişen tablo ve alanlar:** Yeni tablo gerekmez. Dizinden eklenen kişi `users` (+ rol ve şirket
  ilişkisi) tablosunda `login_type=LDAP`, `user_type=COMPANY` olarak açılır. Giriş artık `users`'a yazmaz
  (otomatik kayıt, rol ve aktiflik güncellemesi kalkar). Yalnız `token_version` ve denetim kayıtları
  bugünkü gibi yazılır.
- **Migration ya da veri düzeltmesi gerekiyor mu:** Öneri hayır (IK-23). Mevcut durum şöyle:
  - Aktif her LDAP şirket kullanıcısı bugün ROLE_ADMIN'dir.
  - Gruptan çıkarılmış olanlar pasif ve rolsüzdür.
  - Grup üyesi olmuş paydaş kullanıcıları ROLE_ADMIN'e çekilmiş olabilir.

  Geçiş öncesi bu üç grubu gösteren bir kontrol sorgusu çalıştırılıp sonucu bankaya verilmelidir
  (AS-2, AS-3, AS-9).
- **Hesaplama etkisi:** Yok.

## Uç durumlar ve hatalar
- **AD kapalı/erişilemez:** LDAP sağlayıcısı `InternalAuthenticationServiceException` verir ve zincir durur.
  DB kullanıcıları da giremez (2026-10 test notu). Bugünkü davranıştır, bu işte değişmez.
- **AD'de hesabı kapatılan personelin açık oturumu:** Refresh token dizini yeniden sorgulamaz. Oturum, beni
  hatırla kapalıysa en çok 12 saat (`absolute-max=720`), açıksa 90 gün sürer
  (`remember-me.expiration=129600`; FE'de `NEXT_PUBLIC_AUTH_REMEMBER_ME_ACTIVE`'e bağlı). Bkz. AS-4.
- **Kayıtsız kişinin doğru parolayla denemeleri** başarısız deneme sayılır; 15 dakikada 10 denemede kullanıcı
  adı kilitlenir. Bugünkü sayaç davranışı korunur.
- **Aynı kişiye iki hesap:** kullanıcı adı eşleşmesi küçük harf ve aksansız yapılır
  (`ux_users_username_active_unaccent`). Harf ya da aksan farkıyla ikinci hesap açılamaz (KK-19).
- **Paydaş hesabı olan kişi şirket kullanıcısı yapılmak istenirse** "hesabı var" hatası alır (AS-7). Paydaştan
  çıkarılan kullanıcı silinmez, pasife alınır. Bu yüzden bu kişi yine eklenemez.
- **Dizin listesi önbelleği (15 dk):** Yeni eklenen kişi aynı süre içinde listede "kayıtlı" işaretiyle
  görünür. Bunun nedeni, kayıtlı bilgisinin her istekte veritabanından hesaplanmasıdır (`existingLowerUsernames`).
  AD'de yeni açılan bir hesap ise listede en geç 15 dakika sonra görünür.
- **DATA_ENTRY rolüyle eklenen kullanıcının tesis yetkisi boştur.** Yönetici "Düzenle" ile tesis atar
  (bugünkü davranış). Diğer rollere girişte şirketin tüm tesisleri verilir (`UserDetailsServiceImpl`).
- **Organizasyon tipli LDAP kullanıcısı** bu işte oluşturulmaz.
- **TSRS_COMPANY paydaşları** şirket kullanıcı listesinde de görünüyor (sorgu yalnız ESG_COMPANY'yi dışlıyor).
  Bugünkü davranış; bu işte değişmez, UI/UX'in bilmesi gerekir.

## İş planı
1. **Backend – giriş (IK-1…IK-8):** Gruptan rol türetme, otomatik kayıt ve girişte rol/aktiflik yazma kaldırılır.
   Kayıtlı + aktif + rollü kontrolü eklenir. Pasif ve rolsüz red durumları denetim kaydına ayrılır.
   `group-search-base` varsayılanı ve grup araması devreden çıkar (AS-1).
2. **Backend – dizinden şirket kullanıcısı ekleme (IK-9…IK-16):** `ShareHolderLdapService`'in dizin okuma,
   kontrol ve davet parçaları ortak kullanılır. Yönetici yetkili uçlar eklenir; sözleşmeyi Proje Yöneticisi
   belirler.
3. **Backend – paydaş akışı (IK-17):** "Yetki grubu üyesi" kontrolü ve kişi başına grup sorgusu kaldırılır.
4. **Backend – parola sıfırlama koruması (IK-20).**
5. **Backend testleri:** `LdapGroupAuthorityIntegrationTest` ve `LdapLoginUsernameCaseIntegrationTest`
   otomatik kayda ve gruptan ROLE_ADMIN'e dayanıyor; yeni kurala göre yeniden yazılır. `ShareHolderLdapIntegrationTest`'teki
   ERR475 senaryosu güncellenir. KK-1…KK-34 için BE testleri eklenir.
6. **UI/UX – `03-tasarim.md`:** foundation şirket kullanıcıları ekranı için tasarım yapılır: "Dizinden
   kullanıcı ekle" diyaloğu (müdürlük → personel → rol), Pasife al/Aktif et, LDAP'ta Sil, rolsüz kullanıcı
   gösterimi, listede kullanıcı adı. Personel seçici bugün esg uygulamasında; ortak kullanım yeri
   (libs ya da kopya) Proje Yöneticisi/Frontend kararıdır.
7. **Frontend – `platform/foundation`:** tasarıma göre geliştirilir. esg paydaş seçicisinde yönetici işareti
   kalkar (KK-30).
8. **Geçiş notu:** Canlıya almadan önce LDAP kullanıcılarının rol ve aktiflik dökümü çıkarılır ve bankaya
   verilir (AS-2, AS-3, AS-9).
9. **Kapanış:** KK-35 ortam değişkeni listesi verilir. Mevcut tablo dayanaktır; kesin liste kod taramasıyla
   doğrulanır.

## Açık sorular

> 2026-12-07 kullanıcı kararı (onay kapısı 1): AS-1 grup modu tamamen kaldırılır; AS-2 mevcut rollere dokunulmaz;
> AS-5 tek rol, seçilen herkese; diğer AS'lerde (AS-3, AS-4, AS-6, AS-7, AS-8, AS-9) analist önerileri kabul edildi.
- [x] **AS-1 Grup modu yapılandırmayla korunsun mu?** Seçenekler: `GROUPSEARCHBASE` doluysa eski davranış,
  boşsa yeni davranış; ya da grup modu tamamen kalksın. — kime: Kullanıcı / Direktör.
  **Öneri: tamamen kaldırılsın.** Gerekçeler:
  - Banka grup bağımsız yöntemi seçti.
  - Bugünkü kodda "boş" değer "grup yok" anlamına gelmiyor: `""` dizin kökünden arar; tanımsız değer
    `application-default.properties`'teki grup DN'ine düşer.
  - İki mod test yüzeyini ikiye katlar.
  - Grup modunda platformda atanan roller girişte ezilir; bu, platformdan yönetim ilkesiyle çelişir.

  İleride grup gerekirse "boşluk"a bağlı örtük bir geçiş değil, açık bir mod anahtarı kullanılmalıdır.
- [x] **AS-2 Bugün aktif her LDAP şirket kullanıcısı Yönetici.** Geçişte otomatik rol düşürme yapılsın mı? —
  kime: Kullanıcı (banka). **Öneri: hayır.** Kimse kilitlenmesin; geçiş notunda döküm verilsin, bankanın
  Yöneticileri ilk gün rolleri düzeltsin. Banka hangi kişilerin Yönetici kalacağını önceden verirse tek
  seferlik bir veri düzeltmesi de yapılabilir.
- [x] **AS-3 Gruptan çıktığı için pasif ve rolsüz kalmış kullanıcılar** pasif mi kalsın, yoksa aktif edilip
  bir rol mü atansın? — kime: Kullanıcı (banka). **Öneri: pasif kalsınlar.** Gruptan çıkarılmaları bilinçli
  bir karardı; gerekirse yönetici rol atayıp aktif eder (KK-33).
- [x] **AS-4 AD'de kapatılan hesabın açık oturumu** refresh süresince sürer (12 saat; beni hatırla açıksa
  90 gün). Bu iş kapsamında ele alınsın mı? — kime: Direktör. **Öneri:** Vakıfbank FE build'inde
  `NEXT_PUBLIC_AUTH_REMEMBER_ME_ACTIVE`'in kapalı olduğu doğrulansın. 12 saatlik pencere bugünkü
  davranıştır, kabul edilsin. Refresh'te dizin hesabını kontrol etmek ayrı iş olsun.
- [x] **AS-5 Eklemede rol seçimi:** tek rol seçilip işaretlenen herkese mi uygulansın, yoksa kişi başına mı?
  — kime: UI/UX / Kullanıcı. **Öneri:** tek rol; sonra kişi bazında "Rol düzenle" ile değiştirilsin.
- [x] **AS-6 Organizasyon ekranında** (ORGANIZATION yöneticisi) da dizinden ekleme olsun mu? — kime:
  Kullanıcı. **Öneri:** hayır, yalnız şirket ekranında olsun. Backend yetkisi mevcut `/user` uçlarıyla aynı
  kalsın (organizasyon yöneticisi de çağırabilsin).
- [x] **AS-7 Paydaş hesabı olan kişi şirket kullanıcısı yapılmak istenirse** ne olsun? — kime: Kullanıcı.
  **Öneri:** "hesabı var" hatası verilsin. Bir kişinin tek hesabı vardır; dönüşüm gerekiyorsa ROOT/destek
  üzerinden ayrı ele alınsın.
- [x] **AS-8 LDAP açıkken e-posta ile davet** (DB girişli kullanıcı) backend'de de kapatılsın mı? — kime:
  Direktör. **Öneri:** hayır. Ekranda gizli kalsın (bugünkü gibi); servis/acil durum hesabı için uç açık
  kalsın.
- [x] **AS-9 Grup üyesi olduğu için ROLE_ADMIN'e çekilmiş paydaş kullanıcıları** olabilir. Bunun nedeni,
  `checkRoles`'ün paydaş tipine bakmamasıdır. Geçişte bu kullanıcılar ROLE_DATA_ENTRY'ye döndürülsün mü? —
  kime: Direktör. **Öneri:** geçiş öncesi sorguyla kontrol edilsin. Kayıt varsa tek seferlik veri düzeltmesi
  yapılsın; yoksa iş gerekmez.
