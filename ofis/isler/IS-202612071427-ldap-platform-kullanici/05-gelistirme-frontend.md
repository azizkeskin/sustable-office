# 05 — Geliştirme Raporu (frontend): IS-202612071427 ldap-platform-kullanici

Yazan: frontend-developer · Dosya adı: `05-gelistirme-frontend.md`

- **Depo / worktree:** `sustable-frontend/.claude/worktrees/is-202612071427` (`node_modules` → ana kopyaya sembolik bağ)
- **Dal:** `feature/IS-202612071427-ldap-platform-kullanici` (taban: yerel `vakifbank`); commit yok
- **Görevler:** G-8 (esg paydaş seçicisi), G-7 (foundation şirket kullanıcıları ekranı)
- **Dokunulan uygulamalar:** `platform/esg`, `platform/foundation`. Organizasyon kullanıcıları ekranına dokunulmadı (AS-6).

## Yapılanlar
| KK | Nasıl karşılandı | Dosyalar |
|---|---|---|
| KK-30, KK-31 | esg seçicisinde `isBlocked = existingUser`; `adminUser` dalı ve metni kalktı. Grup üyesi kişi normal satır olarak seçilebilir; platformda hesabı olan "Platformda kullanıcısı var" ile seçilemez. `ILdapUser.adminUser` tipi silindi (K-5). | `esg/src/components/share-holder/ldap-personnel-picker.tsx`, `esg/src/services/share-holder-ldap/types/index.ts`, 4 locale (`{tr,en}/esg/sholder.ts`, `{tr,en}/esg/tsrs/tsrs-share-holder.ts`), `esg/specs/share-holder-ldap.spec.tsx` |
| KK-14 | LDAP açıkken başlıkta "Dizinden Kullanıcı Ekle" düğmesi; diyalog müdürlük → personel (arama, tümünü seç, sayaç, kayıtlı satır soluk ve pasif). Picker esg'den kopyalandı (K-9); veri, yükleniyor bayrakları ve `i18nPrefix="users.ldap"` prop ile gelir. Uçlar Y-1 `GET /user/ldap/departments`, Y-2 `GET /user/ldap/users` (`companyId` middleware ile). | `foundation/.../users/add-directory-users-dialog.tsx`, `ldap-personnel-picker.tsx`, `services/settings/user/query/ldap-{departments,users}.ts`, `types/ldap.type.ts`, `index.tsx` |
| KK-15 | Tek "Yetki" seçimi (varsayılan boş, sıra `USER_ROLES_OPTIONS`), yardım ve bilgi metni. Y-3 `POST /user/ldap/add` gövdesi `{ companyId, usernames, roleType }`; kişi bilgisi gönderilmez. Başarıda bildirim, diyalog kapanır, `["corporate","user","list"]` ve dizin personel sorgusu yenilenir. Listede LDAP açıkken 3. satırda `username`. | `mutation/ldap-add.ts`, `add-directory-users-dialog.tsx`, `index.tsx` |
| KK-18, KK-19 | Hata bildirimi `errorMutationMiddleware` ile sunucu `errorMessage`'ı (yoksa `users.addFromDirectoryError`); diyalog açık kalır, seçim ve yetki korunur. Dizin uçları hata verirse sunucu mesajı snackbar olarak çıkar (yedek `users.ldap.loadError`). | `add-directory-users-dialog.tsx` |
| KK-21 | Müdürlük, en az bir personel ve yetki zorunlu (yup); hatada istek gitmez. | `add-directory-users-dialog.tsx` |
| KK-23 | LDAP kapalıysa yalnız "Davet Et" ve davet diyaloğu; LDAP açıksa yalnız dizinden ekleme (`NEXT_PUBLIC_AUTH_LDAP_ACTIVE`). | `index.tsx` |
| KK-24, KK-33 | ⋮ menüsünde LDAP açıkken `enabled`'a göre "Pasife Al" ya da "Aktif Et"; onay diyaloğu (adı kalın, `name` yoksa `username`) → `PUT /user/status { username, companyId, status }`. Başarı/hata bildirimi, liste yenilenir, diyalog kapanır. | `confirm-user-status-dialog.tsx`, `mutation/update-status.ts`, `user-action-custom-popover.tsx` |
| KK-25 | "Sil" LDAP açıkken de görünür; yönetici rolündeki satırda pasif. Onay metni `email`, boşsa `username`. | `user-action-custom-popover.tsx`, `confirm-delete-user-dialog.tsx` |
| KK-26 | Oturumdaki kullanıcının satırında (`useGetMe`; `id` ya da büyük/küçük harf duyarsız `username` eşleşmesi) Yetki Güncelleme, Pasife Al ve Sil pasif. | `user-action-custom-popover.tsx` |
| KK-28 | Şifre Sıfırlama yalnız LDAP kapalıyken (bugünkü gibi). | `user-action-custom-popover.tsx` |
| KK-29 | `roleTypes` boşsa Yetki sütununda `Label warning` "Yetki yok" (önceki `t(undefined)` hatası giderildi). Yetki diyaloğu rolsüz kullanıcıda boş başlar, seçim zorunlu (`users.roleRequired`); açılışta `reset` ile o satırın rolü yüklenir. Aktif Et diyaloğunda rolsüz kullanıcı için uyarı `Alert`. | `index.tsx`, `edit-user-roles-dialog.tsx`, `confirm-user-status-dialog.tsx` |
| [04a] Önemli 3 | Pasife Al / Aktif Et yalnız `userType === "COMPANY"` satırlarda. Sil: LDAP kapalıyken bugünkü gibi her satırda; LDAP açıkken yalnız COMPANY satırlarda. Böylece paydaş (`TSRS_COMPANY`) satırlarının menüsü bugünküyle aynı kalır. | `user-action-custom-popover.tsx` |

Metinler: `foundation/src/app/locales/{tr,en}/settings/users.ts` (tasarımdaki tüm `users.*` anahtarları).

## Doğrulama
- **Tip denetimi:** `npx tsc -p platform/foundation/tsconfig.json --noEmit` ve `npx tsc -p platform/esg/tsconfig.json --noEmit` → yalnız önceden var olan `specs/index.spec.tsx(4,18) TS2307 '../src/app/page'` hatası (değişiklikler geri alınarak da aynı hata görüldü). Yeni hata yok.
- **Lint:** `npx eslint --fix <değişen dosyalar>` → 0 hata (tek uyarı `index.tsx:80` `react-hooks/exhaustive-deps`, önceden var). `npx nx run-many -t lint -p foundation esg --skip-nx-cache` → "Successfully ran target lint for 2 projects" (foundation 28, esg 89 uyarı; 0 hata). nx lint'in `--fix`'i ilgisiz 10 esg dosyasını değiştirdi; kapsam dışı olduğu için geri alındı.
- **Prettier:** önce `eslint --fix`, sonra `prettier --write`; `npx prettier --check <değişen 24 dosya>` → "All matched files use Prettier code style!".
- **Test:** `npx jest -c platform/esg/jest.config.ts platform/esg/specs/share-holder-ldap.spec.tsx` → 10/10 geçti. Senaryo "disables only existing platform users…" olarak güncellendi: grup üyesi (`zeynep.a`) seçilebilir, "tümünü seç" 3 kişi seçer, `adminUser` metni yok.
- foundation Jest testleri yazılmadı ([ERTELENDİ], AN-3). Backend paralel geliştirildiği için tarayıcıda uçtan uca deneme yapılmadı.

## Sözleşmeden sapma
Yok. Uç yolları, gövdeler ve yanıt alanları `04-gorev-dagilimi.md` sürüm 2'deki Y-1, Y-2, Y-3 ve D-4 ile birebir aynıdır. `ILdapUser` foundation tipinde `title` var, `adminUser` yok.

Tasarıma küçük ekler (sözleşme dışı, yalnız metin):
- `users.ldap.loading` ("Yükleniyor..." / "Loading..."). Tasarım core'daki `loading` anahtarını varsaymıştı, ama core'da bu anahtar yok. foundation'da kök anahtar "settings.loading" olarak görünürdü.
- `users.ldap.loadError` ("Dizin bilgileri alınamadı." / "Could not load directory data."): dizin sorgusu hatasında sunucu mesajı yoksa kullanılan yedek metin.
- `edit-user-roles-dialog.tsx`'teki sabit "Yetki" etiketi `t("role")` ile değiştirildi (aynı metin).

## Açık noktalar
- **QA ekran yolları:** foundation `/settings/users` (port 4204). LDAP davranışı için build'de `NEXT_PUBLIC_AUTH_LDAP_ACTIVE=true`, KK-23 için `false`. Paydaş seçicisi: esg (`/esg`) GRI ve TSRS iç paydaş diyalogları (`sholders`, `tsrs/share-holders`). "Paydaş Ekle" ve "Kullanıcı Ekle" iç paydaş için kullanılır.
- Kendi satırı tespiti `GET /auth/me`'nin `id`/`username` alanına dayanır. Backend kendi hesabını zaten reddeder (ERR048/ERR061).
- "Sil" LDAP açıkken de yalnız yönetici rolündeki satırda pasiftir (bugünkü FE kısıtı); backend'de bu kısıt yok (D-4).
- `LdapPersonnelPicker` iki uygulamada kopya (K-9); core'a taşıma AN-4 ile sonraki iş.

## B-1 düzeltmesi (07-inceleme)
- **Bulgu üzerine not:** `edit-user-roles-dialog.tsx`, mindash'in değil `@sustable/coreweb`'in `RHFSelect`'ini kullanıyordu.
  O sürüm hata metnini `t(error.message)` ile çeviriyor (`libs/coreweb/src/components/hook-form/rhf-select.tsx:42,72-75`).
  Bu yüzden ham `users.roleRequired` ekranda büyük olasılıkla görünmüyordu. İnceleme notundaki öneri (şemaya çevrilmiş
  metin vermek) coreweb sürümüyle uygulansaydı metin iki kez çevrilecek ve bozulacaktı.
- **Yapılan:** Diyalog, yeni ekleme diyaloğuyla aynı desene geçirildi. `RHFSelect` artık `@sustable/mindash`'ten geliyor
  (`libs/CLAUDE.md`: yeni kodda coreweb kullanılmaz). Şema bileşen içinde `useMemo` ile kuruluyor. Mesaj
  `t("users.roleRequired")` olarak çevrilmiş veriliyor (`oneOf` ve `required` için). Rol listesi `USER_ROLES_OPTIONS`'tan
  geliyor. `add-directory-users-dialog.tsx` zaten bu desendeydi: yetki mesajı çevrilmiş, müdürlük/personel anahtarlarını
  picker kendisi çeviriyor. Bu dosyada değişiklik gerekmedi.
- **Dosya:** `foundation/src/views/company-settings/users/edit-user-roles-dialog.tsx`
- **Doğrulama:** `npx tsc -p platform/foundation/tsconfig.json --noEmit` → yalnız önceden var olan `specs/index.spec.tsx`
  TS2307. `npx eslint --fix` → 0 sorun. `npx prettier --check` (iki diyalog) → temiz.
