# 03 — Tasarım: IS-202612071427 ldap-platform-kullanici

Yazan: UI/UX · Dayanak: `01-analiz.md` (onaylı 2026-12-07; AS-1 grup modu tamamen kalkar, AS-2 mevcut rollere
dokunulmaz, AS-5 tek rol seçilir ve seçilen herkese uygulanır, AS-6 yalnız şirket ekranı)

Kod okuması: `sustable-frontend/.claude/worktrees/is-202612071427` (vakifbank tabanlı). Aşağıdaki yollar
`platform/` altına göredir. "LDAP açık" ifadesi build zamanındaki `NEXT_PUBLIC_AUTH_LDAP_ACTIVE === "true"`
bayrağı demektir. Bu bayrak bugün de `views/company-settings/users/index.tsx:66` ve
`user-action-custom-popover.tsx:29`'da okunuyor; yeni bir bayrak eklenmez.

Excel, PDF ya da Word çıktısı yoktur.

## Ekran akışı

1. Şirket Yöneticisi foundation'da `/settings/users` sayfasını açar (`AccessLevelGuard COMPANY` +
   `AccessLevelRoles ROLE_ADMIN`; bugünkü koruma).
2. LDAP açıksa sağ üstte **"Dizinden Kullanıcı Ekle"** düğmesi görünür; "Davet Et" görünmez. LDAP kapalıysa
   bugünkü "Davet Et" düğmesi görünür (KK-23).
3. Yönetici düğmeye basınca **Dizinden Kullanıcı Ekle** diyaloğu açılır. Önce müdürlüğü seçer, sonra
   personeli işaretler (arama ve tümünü seç var), en sonda tek bir **Yetki** seçer ve **Ekle**'ye basar
   (KK-14, KK-15, KK-21).
   - Başarılı olursa diyalog kapanır, başarı bildirimi çıkar, liste yenilenir ve eklenenler "Aktif" ile seçilen
     yetkide görünür (KK-15).
   - Hata olursa (dizinde yok, hesabı var) sunucu mesajı bildirim olarak çıkar. Diyalog açık kalır ve seçim
     korunur (KK-18, KK-19).
4. Listedeki satırın ⋮ menüsünden yönetici şu işlemleri yapar: **Pasife Al** / **Aktif Et** (onay
   diyaloğuyla), **Yetki Güncelleme**, tesis **Düzenle** ve **Sil**. LDAP açıkken **Şifre Sıfırlama** görünmez
   (KK-24, KK-25, KK-27, KK-28, KK-29).
5. Eklenen personel giriş ekranında kurumsal kullanıcı adı ve parolasıyla girer. Giriş ekranında değişiklik
   yoktur (aşağıda "Giriş ekranı").

Organizasyon kullanıcıları ekranı (`views/organization-settings/users`) bu işte değişmez (AS-6).

## Ekranlar

### 1. Şirket kullanıcıları listesi — uygulama: `platform/foundation`, yol: `/settings/users`
Dosya: `foundation/src/views/company-settings/users/index.tsx` ve `user-action-custom-popover.tsx`.
Düzen bugünküyle aynıdır: `Container` → başlık satırı → `CardBlock disableContentMode` içinde `TableBlock`
(arama araç çubuğu, sayfalama, `style={{ dashed: true }}`).

- **Kullanılan mevcut bileşenler:** `TableBlock`, `useTable`, `CardBlock`, `Label`, `Iconify`,
  `CustomPopover` + `useParamPopover`, `ConfirmDialog`, `ConfirmDeleteDialog` (`@sustable/mindash`);
  `useDisclosure`, `useParamDisclosure` (`@sustable/hooks`).
- **Başlık satırı:**

  | Öğe | Görünürlük | Davranış | KK |
  |---|---|---|---|
  | Başlık "Kullanıcılar" (`navigation.general.users`) | her zaman | değişmez | — |
  | Düğme **Dizinden Kullanıcı Ekle** | yalnız LDAP açık | `Button color="inherit" variant="contained"` ("Davet Et" ile aynı stil ve yer); Ekran 2'yi açar | KK-14, KK-23 |
  | Düğme **Davet Et** | yalnız LDAP kapalı | bugünkü gibi | KK-23 |

- **Tablo sütunları** (sıra bugünküyle aynı: Ad · Telefon · Yetki · Durum · ⋮):

  | Sütun | İçerik | Değişiklik | KK |
  |---|---|---|---|
  | Ad | 1. satır `name` (yoksa "-"); 2. satır `email` (ikincil renk) | LDAP açıkken 3. satır olarak `username` (`caption`, ikincil renk) eklenir. LDAP kullanıcısında kullanıcı adı e-postadan farklıdır (`sAMAccountName`) ve yönetici kişiyi bununla tanır. | KK-15 |
  | Telefon | `phone` ya da "-" | değişmez | — |
  | Yetki | `roleTypes[0]` çevirisi (Yönetici / Kullanıcı / Denetçi / Veri Giriş Sorumlusu) | `roleTypes` boşsa `Label variant="soft" color="warning"` içinde **"Yetki yok"** gösterilir. Bugünkü kod `t(undefined)` çağırır; bu durum düzeltilir ve ekran hata vermez. | KK-29, KK-33 |
  | Durum | `Label variant="soft"`: Aktif (`primary`), Beklemede (`warning`), Pasif (`error`) | Değişmez. Pasife alınan kullanıcı "Pasif" görünür (`enabled=false` → `PASSIVE`). | KK-15, KK-24 |
  | ⋮ | `eva:more-vertical-fill` → satır menüsü | menü içeriği aşağıda | — |

  Not: KK-29'daki "Rol yok" ifadesinin ekrandaki karşılığı "Yetki yok"tur. Ekran rol için "Yetki" sözcüğünü
  kullanıyor: core `role` anahtarı "Yetki", menüde "Yetki Güncelleme". QA bu metni arar.

- **Satır menüsü** (`CustomPopover`, `arrow="right-top"`, genişlik 200; sıra yukarıdan aşağıya):

  | Öğe (ikon) | Görünürlük | Pasif (disabled) olduğu durum | Davranış | KK |
  |---|---|---|---|---|
  | Düzenle (`solar:pen-bold`) | her zaman | Yönetici rolündeki satır (bugünkü) | Tesis yetkisi diyaloğu (değişmez) | — |
  | Yetki Güncelleme (`solar:shield-user-broken`) | her zaman | Yöneticinin kendi satırı | `EditUserRolesDialog` (aşağıdaki değişiklikle) | KK-26, KK-27, KK-29 |
  | — kesikli ayraç — | | | | |
  | **Pasife Al** (`solar:lock-bold`) | LDAP açık ve kullanıcı aktif (`enabled=true`) | Yöneticinin kendi satırı | Ekran 3 onay diyaloğu → `PUT /user/status` (pasif) | KK-24, KK-26 |
  | **Aktif Et** (`solar:check-circle-bold`) | LDAP açık ve kullanıcı pasif (`enabled=false`) | — | Ekran 3 onay diyaloğu → `PUT /user/status` (aktif) | KK-24, KK-29, KK-33 |
  | Şifre Sıfırlama (`material-symbols:lock-reset-rounded`) | yalnız LDAP kapalı (bugünkü gibi) | — | değişmez | KK-28 |
  | — kesikli ayraç — | | | | |
  | **Sil** (`solar:trash-bin-trash-bold`, kırmızı) | **her zaman** (bugün LDAP açıkken gizli; artık görünür) | Yönetici rolündeki satır (bugünkü) ve yöneticinin kendi satırı | `ConfirmDeleteUserDialog` (aşağıdaki değişiklikle) | KK-25, KK-26 |

  - "Yöneticinin kendi satırı": satırdaki kullanıcının oturumdaki kullanıcı olduğu satır. Frontend bunu mevcut
    oturum bağlamından eşler. Backend reddi zaten var (KK-26); menüde pasif göstermek kullanıcının hata
    bildirimine düşmesini önler.
  - Pasife Al ve Aktif Et aynı anda görünmez. Hangisinin görüneceğini `enabled` alanı belirler; `status`
    alanına bakılmaz.

- **Değişen alt diyaloglar:**
  - `edit-user-roles-dialog.tsx` (KK-29): Rolsüz kullanıcıda seçim bugün `"ROLE_USER"` ile önceden dolu geliyor.
    Bundan sonra boş gelir ve yetki seçimi zorunlu olur (hata metni `users.roleRequired`). Böylece yönetici
    rolsüz kullanıcıya farkında olmadan "Kullanıcı" atamaz. Rolü olan kullanıcıda davranış değişmez.
  - `confirm-delete-user-dialog.tsx` (KK-25): Onay için yazılacak metin `email`'dir. LDAP kullanıcısının
    dizinde e-postası boş olabilir. E-posta boşsa onay metni olarak `username` kullanılır; aynı değer mesajdaki
    `{email}` yerine de gösterilir. Metin anahtarı değişmez.

- **Durumlar:**
  - **Yükleniyor:** `TableBlock isLoading` (bugünkü iskelet).
  - **Boş:** `TableBlock`'un "veri yok" görünümü (bugünkü). Arama sonucu boşsa da aynı görünüm çıkar.
  - **Hata:** Liste sorgusu hatasında bugünkü davranış sürer. Durum ya da silme mutasyonu hata verirse sunucu
    mesajı bildirim olarak gösterilir (`errorMutationMiddleware`, sunucu `errorMessage`'ını gösterir). Yedek
    metinler: `users.statusError`, `users.deleteError`.
  - **Yetkisiz:** Yönetici olmayan şirket kullanıcısı sayfayı göremez (`AccessLevelRoles roles={ROLE_ADMIN}
    isThrowing`; bugünkü). Bu yüzden düğme ve menü ona hiç görünmez (KK-22'nin ekran yüzü).
  - **Salt okunur / kilitli dönem:** Uygulanmaz; veri kilidi bu ekranı etkilemez (analiz: "Veri kilidi bu işte
    etkilenmez").

- **Bilinmesi gereken (bugünkü davranış, değişmez):** `TSRS_COMPANY` iç paydaş kullanıcıları da bu listede
  görünür (analiz, "Uç durumlar"). Menü onlara da aynı öğeleri gösterir. Bkz. Açık soru UX-2.

### 2. Dizinden Kullanıcı Ekle diyaloğu — uygulama: `platform/foundation`, yol: `/settings/users` (diyalog)
Önerilen yeni dosya: `foundation/src/views/company-settings/users/add-directory-users-dialog.tsx`. Örnek alınacak
ekran: `esg/src/components/share-holder/add-user-dialog.tsx` → `LdapAddUserDialog` (aynı iskelet: `DialogBlock` +
RHF formu + `LdapPersonnelPicker` + İptal/Kaydet).

- **Kullanılan mevcut bileşenler:** `DialogBlock` (`fullWidth`, `maxWidth="sm"`, `form={{ methods, onSubmit }}`),
  `RHFSelect` (`@sustable/mindash`; `edit-user-roles-dialog`'daki `@sustable/coreweb` sürümü değil),
  `DialogContentText`, `LoadingButton` ve **`LdapPersonnelPicker`** (esg'den; yeniden kullanım koşulları
  aşağıda).
- **Alanlar** (yukarıdan aşağıya):

  | Alan | Tür | Zorunlu | Doğrulama | KK |
  |---|---|---|---|---|
  | Müdürlük | `Autocomplete` (picker içinde). Seçenek satırında sağda "{count} kişi" | Evet | Boşsa "Müdürlük seçimi zorunludur". Müdürlük değişince kişi seçimi temizlenir. | KK-14, KK-21 |
  | Personel ara | `TextField size="small"` (müdürlük seçilince görünür) | Hayır | Ad, kullanıcı adı ve e-postada istemci tarafı arama | KK-14 |
  | Tümünü seç | `Checkbox` (belirsiz durum destekli) + sağda "{count} kişi seçildi" | — | Yalnız aramada görünen ve seçilebilen kişilere uygulanır | KK-14 |
  | Personel listesi | Satır başına `Checkbox` + ad (1. satır) + "kullanıcı adı · e-posta" (2. satır, `caption`). En çok 320 px yükseklik, kaydırılır. | En az 1 kişi | Seçim boşsa "En az bir personel seçmelisiniz" | KK-14, KK-21 |
  | ↳ Kayıtlı kişi | Satır soluk (`opacity 0.6`), checkbox pasif, 2. satırda "Platformda kullanıcısı var" | — | Seçilemez | KK-14, KK-19 |
  | Yetki | `RHFSelect`, etiket "Yetki"; seçenek sırası `USER_ROLES_OPTIONS` ile aynı: Yönetici, Kullanıcı, Denetçi, Veri Giriş Sorumlusu. **Varsayılan boş.** | Evet | Boşsa "Yetki seçimi zorunludur". Yardım metni: "Seçilen yetki, seçtiğiniz tüm kişilere atanır." | KK-15, KK-21 |
  | Bilgi metni | `DialogContentText` | — | "Eklenen kişiler kurumsal kullanıcı adı ve parolasıyla giriş yapar. Her kişiye davet e-postası gönderilir." | KK-16, KK-17 |

  Eylemler (`DialogActions`): **Vazgeç** (`variant="outlined" color="inherit"`) ve **Ekle** (`LoadingButton
  variant="contained"`; gönderim sürerken yükleniyor). Diyalog kapanınca form sıfırlanır (müdürlük, seçim,
  yetki).

  Gönderilen veri yalnız kullanıcı adları, yetki ve şirket kimliğidir. Ad, e-posta gibi kişi bilgisi
  gönderilmez (IK-11). Uç ve gövde biçimini Proje Yöneticisi `04-gorev-dagilimi.md`'de belirler.

- **Durumlar:**
  - **Yükleniyor:** Müdürlükler yüklenirken Autocomplete'in `loading` göstergesi çıkar. Personel yüklenirken
    listede "Yükleniyor..." (`loading`) yazar. Gönderim sürerken Ekle düğmesi yükleniyor durumundadır.
  - **Boş:** Müdürlükte kişi yoksa ya da arama sonuç vermezse "Personel bulunamadı" yazar. Seçilebilir kişi
    kalmamışsa "Tümünü seç" pasif olur.
  - **Hata (gönderim):** Sunucu mesajı bildirim olarak çıkar. Bu mesaj ERR471 ya da ERR472 benzeri olup kişi
    adlarını içerir (KK-18, KK-19). Diyalog açık kalır, seçim ve yetki korunur. Sunucu mesajı yoksa yedek metin
    `users.addFromDirectoryError` kullanılır.
  - **Hata (dizin okunamadı):** Dizin uçları hata verirse sunucu mesajı bildirim olarak çıkar, liste boş kalır
    ve "Personel bulunamadı" görünür. Frontend, sorgu hatasının bildirim olarak çıktığını doğrular.
  - **Başarılı:** Bildirim "Kullanıcılar eklendi. Davet e-postaları gönderiliyor.", diyalog kapanır, liste
    sorgusu yenilenir (`["corporate","user","list"]`) (KK-15).
  - **Yetkisiz:** Diyalog yalnız yönetici sayfasından açılır. Uç 403 dönerse sunucu mesajı bildirim olarak
    çıkar (KK-22).
  - **LDAP kapalı:** Diyalog ve düğme hiç yoktur (KK-23).

### 3. Kullanıcı durumu onay diyaloğu — uygulama: `platform/foundation` (satır menüsünden)
Önerilen yeni dosya: `foundation/src/views/company-settings/users/confirm-user-status-dialog.tsx`. Tek bileşen
iki kip taşır: pasife al ve aktif et.

- **Kullanılan mevcut bileşenler:** `ConfirmDialog` (`@sustable/mindash`; `open`/`onClose` disclosure'dan,
  `action` olarak `LoadingButton`), `boldChunk` (adı kalın göstermek için; `confirm-delete-user-dialog`
  deseni). `ConfirmUpdateDialog` kullanılmaz, çünkü onay düğmesinin metni "Gönder" olarak sabittir.
- **İçerik:**

  | Kip | Başlık | Gövde | Onay düğmesi | KK |
  |---|---|---|---|---|
  | Pasife al | "Kullanıcıyı Pasife Al" | "**{name}** pasife alınacak. Açık oturumları kapanır ve platforma giriş yapamaz. Daha sonra yeniden aktif edebilirsiniz." | "Pasife Al" (`color="warning"`, contained) | KK-24 |
  | Aktif et | "Kullanıcıyı Aktif Et" | "**{name}** aktif edilecek ve kurumsal parolasıyla platforma giriş yapabilecek." | "Aktif Et" (`color="primary"`, contained) | KK-24, KK-33 |
  | Aktif et + rolsüz | (aynı) | Gövdenin altına `Alert severity="warning"`: "Bu kullanıcının yetkisi yok. Giriş yapabilmesi için önce 'Yetki Güncelleme' ile yetki atayın." Aktif etme engellenmez. | (aynı) | KK-29 |

  `{name}` boşsa `username` gösterilir. Vazgeç düğmesi `ConfirmDialog`'un kendi düğmesidir.
- **Durumlar:** Gönderim sürerken onay düğmesi yükleniyor durumundadır. Başarılı olursa bildirim çıkar,
  diyalog kapanır ve liste yenilenir; Durum sütunu Pasif ya da Aktif olur. Hata olursa sunucu mesajı bildirim
  olarak çıkar (kendi hesabını pasife alma gibi; KK-26) ve diyalog kapanır.

### 4. esg iç paydaş personel seçicisi — uygulama: `platform/esg` (GRI ve TSRS iç paydaş diyalogları)
Dosya: `esg/src/components/share-holder/ldap-personnel-picker.tsx`. Kullananlar: `add-user-dialog.tsx`
(`LdapAddUserDialog`) ve `create-share-holder-dialog.tsx`.

| Öğe | Bugün | Yeni | KK |
|---|---|---|---|
| Seçilemezlik kuralı (`isBlocked`) | `existingUser \|\| adminUser` | yalnız `existingUser` | KK-30, KK-31 |
| Satırın 2. satırı | `adminUser` → "Yönetici grubunda, paydaş olarak eklenemez"; `existingUser` → "Platformda kullanıcısı var"; diğer → "kullanıcı adı · e-posta" | `adminUser` dalı kalkar; `existingUser` → "Platformda kullanıcısı var"; diğer → "kullanıcı adı · e-posta" | KK-30, KK-31 |
| i18n | `…manage.ldap.adminUser` (tr/en; `esg/sholder.ts` ve `esg/tsrs/tsrs-share-holder.ts`) | 4 dosyadan da silinir | KK-30 |
| Tip | `ILdapUser.adminUser` (`services/share-holder-ldap/types`) | Alan, Proje Yöneticisinin yanıt kararına göre kaldırılır. Alan kalsa da (hep `false`) ekran ona bakmaz. | KK-30 |

Paydaş diyaloglarının başka bir öğesi değişmez. Önceden "Yönetici grubunda" görünen kişi artık normal bir satır
olarak seçilebilir. Platformda hesabı varsa yine "Platformda kullanıcısı var" görünür ve seçilemez.

### 5. Giriş ekranı — uygulama: `platform/foundation`, yol: `/auth/login` — **değişiklik yok**
`core/src/auth/config.ts` MFA dışındaki her giriş hatasını `badCredentials`'a çevirir. Ekran tek bir
`Alert severity="error"` ile "Geçersiz kullanıcı adı veya şifre" (`login.badCredentialsError`) gösterir.
Kayıtsız (KK-4), pasif (KK-6), rolsüz (KK-10), yanlış parola ya da devre dışı AD hesabı (KK-9) durumlarının
hepsi aynı metni gösterir (KK-13). "Şifremi unuttum" bağlantısı LDAP açıkken bugün de gizlidir. Başarılı
girişte (KK-1, KK-16) yönlendirme bugünkü gibidir. Dizinden eklenen kullanıcı `status=true` ile açıldığı için
`/auth/enrich`'e düşmez; bunun için ekranda iş yoktur.

## Bileşen yeniden kullanımı: `LdapPersonnelPicker`

**Yeniden kullanılabilir, ama olduğu gibi import edilemez.** Görsel kısım (müdürlük Autocomplete'i, arama,
tümünü seç, sayaç, kişi listesi, kayıtlı satır görünümü) foundation diyaloğunun ihtiyacını tam karşılıyor. Yeni
bir seçici tasarlanmaz. Ortak kullanım için iki bağ çözülmelidir:

1. **Veri kaynağı:** Picker, `useLdapDepartments` ve `useLdapUsers` ile `/share-holder/ldap/*` uçlarına sabit
   bağlı. Foundation, Proje Yöneticisinin belirleyeceği yönetici yetkili dizin uçlarını kullanacak; KK-22 dizin
   listesinde Kullanıcı, Denetçi ve Veri Giriş rolleri için 403 istiyor, paydaş uçları ise `USER_ROLES`'a açık.
   Öneri: picker, müdürlük ve personel verisini (veri + yükleniyor bayrağı) prop olarak alsın. Sorgu hook'larını
   her uygulama kendi servisinden versin.
2. **Metinler:** Bugün `ns` alıp `${ns}.manage.ldap.*` anahtarlarını okuyor. Öneri: prop `i18nPrefix` olsun.
   esg `${ns}.manage.ldap`, foundation `users.ldap` geçsin. Böylece esg'deki metinler yerinde kalır.

Ortak yer (`platform/core/src/components/` ya da `libs/mindash`) ya da kopya kararı analizde Proje Yöneticisi
ve Frontend'e bırakıldı. UI açısından tek şart, iki uygulamada görünüm ve davranışın aynı kalmasıdır. Arama
için `@sustable/utilities` içindeki `matchesSearchText` (Türkçe İ/ı duyarlı) bugünkü `toLocaleLowerCase("tr")`
yerine kullanılabilir; bu bir öneridir, zorunlu değildir.

## Metinler (tr / en) ve i18n anahtarları

Foundation: `foundation/src/app/locales/{tr,en}/settings/users.ts` → `users.*`. Ortak anahtarlar
(`role`="Yetki", `cancel`, `add`, `loading`, `active`, `inactive`, `delete`) core'dan gelir; bunlar yeniden
tanımlanmaz.

| Anahtar | tr | en | KK |
|---|---|---|---|
| `users.addFromDirectory` | Dizinden Kullanıcı Ekle | Add from Directory | KK-14, KK-23 |
| `users.addFromDirectoryDialog.title` | Dizinden Kullanıcı Ekle | Add Users from Directory | KK-14 |
| `users.addFromDirectoryDialog.roleHelper` | Seçilen yetki, seçtiğiniz tüm kişilere atanır. | The selected role is assigned to everyone you select. | KK-15 |
| `users.addFromDirectoryDialog.message` | Eklenen kişiler kurumsal kullanıcı adı ve parolasıyla giriş yapar. Her kişiye davet e-postası gönderilir. | Added people sign in with their corporate username and password. An invitation email is sent to each person. | KK-16, KK-17 |
| `users.addFromDirectorySuccess` | Kullanıcılar eklendi. Davet e-postaları gönderiliyor. | Users have been added. Invitation emails are being sent. | KK-15 |
| `users.addFromDirectoryError` | Kullanıcılar eklenirken bir hata oluştu. | An error occurred while adding the users. | KK-18, KK-19 |
| `users.roleRequired` | Yetki seçimi zorunludur | Role is required | KK-21, KK-29 |
| `users.ldap.department` | Müdürlük | Department | KK-14 |
| `users.ldap.departmentRequired` | Müdürlük seçimi zorunludur | Department is required | KK-21 |
| `users.ldap.departmentUserCount` | {count} kişi | {count} people | KK-14 |
| `users.ldap.search` | Personel ara | Search personnel | KK-14 |
| `users.ldap.selectAll` | Tümünü seç | Select all | KK-14 |
| `users.ldap.selectedCount` | {count} kişi seçildi | {count} selected | KK-14 |
| `users.ldap.usersRequired` | En az bir personel seçmelisiniz | Select at least one person | KK-21 |
| `users.ldap.existingUser` | Platformda kullanıcısı var | Already has a platform account | KK-14 |
| `users.ldap.noUsers` | Personel bulunamadı | No personnel found | KK-14 |
| `users.noRole` | Yetki yok | No role | KK-29 |
| `users.deactivate` | Pasife Al | Deactivate | KK-24 |
| `users.activate` | Aktif Et | Activate | KK-24 |
| `users.statusDialog.deactivateTitle` | Kullanıcıyı Pasife Al | Deactivate User | KK-24 |
| `users.statusDialog.deactivateMessage` | <Typography>{name}</Typography> pasife alınacak. Açık oturumları kapanır ve platforma giriş yapamaz. Daha sonra yeniden aktif edebilirsiniz. | <Typography>{name}</Typography> will be deactivated. Their open sessions will end and they will no longer be able to sign in. You can activate them again later. | KK-24 |
| `users.statusDialog.activateTitle` | Kullanıcıyı Aktif Et | Activate User | KK-24 |
| `users.statusDialog.activateMessage` | <Typography>{name}</Typography> aktif edilecek ve kurumsal parolasıyla platforma giriş yapabilecek. | <Typography>{name}</Typography> will be activated and will be able to sign in with their corporate password. | KK-24 |
| `users.statusDialog.noRoleWarning` | Bu kullanıcının yetkisi yok. Giriş yapabilmesi için önce "Yetki Güncelleme" ile yetki atayın. | This user has no role. Assign one with "Authorization Update" so they can sign in. | KK-29 |
| `users.statusSuccess` | Kullanıcı durumu güncellendi. | User status has been updated. | KK-24 |
| `users.statusError` | Kullanıcı durumu güncellenirken bir hata oluştu. | An error occurred while updating the user status. | KK-24 |

esg'de silinecek anahtarlar: `esg.sholder.manage.ldap.adminUser` ve TSRS karşılığı (`tsrs-share-holder.ts`),
tr ve en (KK-30). `users.ldap.*` metinleri esg'deki `manage.ldap.*` metinleriyle birebir aynıdır. Picker ortak
bir yere taşınır ve metinler de oraya alınırsa iki uygulama tek anahtar kümesini kullanabilir; bu
Frontend'in kararıdır.

İngilizce metinler esg'deki karşılıklarıyla aynıdır ("Department" vb.); tutarlılık önceliklidir.

## Excel / PDF / Word çıktısı
Yok.

## Maket (ASCII)

Liste (LDAP açık):
```
Kullanıcılar                                            [ Dizinden Kullanıcı Ekle ]
┌──────────────────────────────────────────────────────────────────────────────┐
│ [🔍 Ara                ]                                                     │
│ Ad                          Telefon    Yetki              Durum        ⋮     │
│ Ayşe Yılmaz                 -          Denetçi            (Aktif)      ⋮     │
│ ayse.yilmaz@vakifbank...                                                     │
│ VT12345                                                                      │
│ Mehmet Kaya                 -          (Yetki yok)        (Pasif)      ⋮     │
│ mehmet.kaya@vakifbank...                                                     │
│ VT67890                                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
⋮ menüsü (aktif kullanıcı)        ⋮ menüsü (pasif kullanıcı)
┌──────────────────────┐          ┌──────────────────────┐
│ ✎ Düzenle            │          │ ✎ Düzenle            │
│ ⛨ Yetki Güncelleme   │          │ ⛨ Yetki Güncelleme   │
│ - - - - - - - - - -  │          │ - - - - - - - - - -  │
│ 🔒 Pasife Al          │          │ ✓ Aktif Et           │
│ - - - - - - - - - -  │          │ - - - - - - - - - -  │
│ 🗑 Sil               │          │ 🗑 Sil               │
└──────────────────────┘          └──────────────────────┘
```

Dizinden Kullanıcı Ekle (maxWidth sm):
```
Dizinden Kullanıcı Ekle
┌ Müdürlük ───────────────────────────────── ▾ ┐
│ Bilgi Teknolojileri Müdürlüğü                │
└──────────────────────────────────────────────┘
[ Personel ara                                  ]
☐ Tümünü seç                         2 kişi seçildi
───────────────────────────────────────────────
☑ Ayşe Yılmaz
  VT12345 · ayse.yilmaz@vakifbank.com.tr
☑ Ali Demir
  VT23456 · ali.demir@vakifbank.com.tr
☐ Mehmet Kaya                              (soluk)
  Platformda kullanıcısı var
┌ Yetki ──────────────────────────────────── ▾ ┐
│                                              │
└──────────────────────────────────────────────┘
  Seçilen yetki, seçtiğiniz tüm kişilere atanır.
Eklenen kişiler kurumsal kullanıcı adı ve parolasıyla
giriş yapar. Her kişiye davet e-postası gönderilir.
                                      [ Vazgeç ] [ Ekle ]
```

## KK eşleme özeti (ekran yüzü olanlar)
| KK | Ekran öğesi |
|---|---|
| KK-1, KK-16 | Giriş ekranı değişmez; enrich'e yönlenme yok (Ekran 5) |
| KK-4, KK-6, KK-9, KK-10, KK-13 | Giriş ekranı tek hata metni (Ekran 5) |
| KK-14 | "Dizinden Kullanıcı Ekle" düğmesi; müdürlük, personel ve kayıtlı satır (Ekran 1, 2) |
| KK-15 | Yetki seçimi; listede Aktif, yetki ve kullanıcı adı (Ekran 1, 2) |
| KK-17 | Diyalogdaki bilgi metni ve başarı bildirimi (Ekran 2) |
| KK-18, KK-19 | Sunucu mesajı bildirimi; diyalog açık kalır (Ekran 2) |
| KK-21 | Müdürlük, personel ve yetki zorunluluğu (Ekran 2) |
| KK-22 | Sayfa yönetici koruması; 403 bildirimi (Ekran 1, 2) |
| KK-23 | Düğme görünürlüğü LDAP bayrağına bağlı (Ekran 1) |
| KK-24 | Pasife Al / Aktif Et, onay diyaloğu, Durum etiketi (Ekran 1, 3) |
| KK-25 | Sil LDAP'ta görünür; yönetici satırında pasif; onay metni yedeği (Ekran 1) |
| KK-26 | Kendi satırında Yetki Güncelleme / Pasife Al / Sil pasif (Ekran 1) |
| KK-27 | Yetki Güncelleme diyaloğu (değişmez) (Ekran 1) |
| KK-28 | Şifre Sıfırlama LDAP açıkken gizli (Ekran 1) |
| KK-29 | "Yetki yok" etiketi; rol diyaloğu boş başlar; aktif etmede uyarı (Ekran 1, 3) |
| KK-30, KK-31 | esg seçicisinde yönetici grubu işareti ve engeli kalkar; kayıtlı engeli sürer (Ekran 4) |
| KK-33 | Pasif ve rolsüz kullanıcı için Yetki Güncelleme + Aktif Et yolu (Ekran 1, 3) |

## Açık sorular
- **UX-1 (Proje Yöneticisi):** Liste yanıtında (`IListUsersResponse` / `UserDto`) giriş tipi alanı yok. Şifre
  Sıfırlama'yı gizlemek bugün yalnız build bayrağıyla yapılıyor (KK-28). Bu yeterlidir, çünkü LDAP kullanıcısı
  yalnız LDAP açık kurulumda var. Yanıta `loginType` eklenirse öğe ek olarak `loginType === "LDAP"` satırlarda da
  gizlenebilir. Zorunlu değildir; karar Proje Yöneticisinindir.
- **UX-2 (Direktör / İş Analisti):** Listede görünen `TSRS_COMPANY` iç paydaş satırlarında Pasife Al, Aktif Et ve
  Sil de görünecek. Backend `/user/status` ve `/user/delete` bunlara da uygulanır. Paydaş yönetimi esg'de
  yapıldığı için bu satırlarda yönetim menüsü kısıtlansın mı? Tasarım bugünkü davranışı (aynı menü) korur;
  KK'de bir hüküm yok.
- **UX-3 (İş Analisti):** Veri Giriş Sorumlusu yetkisiyle eklenen kullanıcının tesis yetkisi boş başlar (analiz,
  "Uç durumlar"). Yetki alanının yardım metnine "Veri Giriş Sorumlusu'na tesis yetkisini 'Düzenle' ile verin"
  notu eklensin mi? KK'si olmadığı için tasarıma konmadı.
- **UX-4 (Direktör):** Pasife Al ve Aktif Et yalnız LDAP açıkken gösteriliyor (IK-18, KK-24). Uç DB kurulumunda
  da çalışıyor. LDAP kapalı kurulumda da gösterilmesi istenirse yalnız görünürlük koşulu kalkar.
