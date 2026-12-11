# 04a — Plan incelemesi (Fable, effort high) · 2026-12-07

Geliştirme öncesi bağımsız inceleme. Hüküm: **düzeltmeyle uygulanabilir.** Kısaltmalar: `J` = backend `src/main/java/io/sustable/api`.

## Doğrulananlar
- K-1 (populator kaldırma) doğru: DSL'e populator verilmezse `LdapAuthenticationProviderConfigurer` `groupSearchBase=""` ile
  `DefaultLdapAuthoritiesPopulator` kurar (spring-security-config 7.1.2 :69, :147); arama `doAuthentication`'ın
  `NamingException` yakalamasının dışında olduğundan AD kökten aramada hata verirse giriş 500 olur. DSL'e açıkça
  `NullLdapAuthoritiesPopulator` verilmeli.
- Sağlayıcı zinciri kapalı: `UserDetailsServiceImpl:33-44` loginType uyuşmazsa reddeder; tüm `AuthenticationException` 401
  (`RestExceptionHandler:249-281`); pasif kullanıcının refresh'i reddedilir (`TokenRefreshService:111-115`);
  `LdapDirectoryService:93-99` `EqualsFilter` ile kodlar (enjeksiyon yok).

## Önemli (geliştirmeden önce görevlere)
1. **Beni hatırla sunucuda kısıtlı değil** (`AuthService:113,118,313`, `LoginRequest:19`): AD'de kapatılan hesap 90 gün
   refresh edebilir. LDAP tipli kullanıcıda `rememberMe=false` zorlanmalı (G-1).
2. **Şirket yöneticisi organizasyon kullanıcılarını yönetebiliyor** (`UserController:79-105,150-152`, `UserService:68-74`):
   `companyId` boşsa şirketsiz kullanıcı bulunur. `companyId == null` için `ROLE_ADMIN_ORGANIZATION` şartı + test (G-5).
3. **Paydaş satırlarında yeni işlemler** (`user-action-custom-popover.tsx:76-99`, `UserOrchestrator:146-161`): Sil,
   Pasife Al, Aktif Et yalnız `userType === "COMPANY"` satırlarda (G-7).
4. **D-1 denetimsiz kaçış** (`AuthService:119-126`, `UserDetailsServiceImpl:76-79`): loginType/enabled/rol kontrolleri
   `loadUserByUsername`'den önce açıkça yapılmalı; `UsernameNotFoundException` da yakalanıp denetim kaydına yazılmalı (G-1).

## Kapanış / dağıtım notuna
5. **İlk yönetici:** otomatik kayıt kalkınca şirkette aktif ROLE_ADMIN LDAP kullanıcısı yoksa kimse ekleyemez; ROOT LDAP
   kullanıcı açamıyor. Dağıtımdan önce kontrol sorgusu; boşsa ROOT ile DB girişli geçici şirket yöneticisi.
6. **Ortam değişkeni sırası:** yeni sürüm doğrulandıktan sonra kaldırılmalı; eski sürüme dönmeden önce geri konmalı
   (aksi hâlde eski sürüm herkesi pasife alır: `AuthService:180-185`, `LdapUserService:72-76`).
7. **`USERINFOBASEDN` çifti:** alt çizgisiz ad önce okunur; yalnız `…USERINFOBASEDN` kaldırılırsa DC'siz
   `…USER_INFO_BASE_DN` okunmaya başlar. İkisi birlikte kaldırılmalı ya da ikisi de kalmalı. `USER_SEARCH_BASE` kalır.

## Küçük
8. Populator'ın `NullLdapAuthoritiesPopulator` olduğu testle doğrulansın (G-1).
9. KK-12 testi bilinen bir BCrypt parolasıyla kurulmalı.
10. KK-22: organizasyon yöneticisinin 200 ve başka organizasyonda 403 senaryosu.
11. `UpdateUserStatusDto.status` `@NotNull` değil → null'da NPE (G-5).
12. `deleteUser` oturumları iptal etmiyor; `revokeAllSessions` eklenmesi temiz olur.
13. Y-3 `usernames` için `@Size(max=…)`.
14. KK-13 karşılaştırması durum kodu + `errors[0].errorCode` ile yapılmalı.

## Ertelenebilir (süre baskısı)
- K-4 taşıma yerine `ShareHolderLdapService` yerinde kalır, `createUser`'a `roleType` eklenir, grup kontrolü silinir;
  ESG/TSRS orchestrator'larına dokunulmaz; yeniden adlandırma sonraki iş.
- Y-1/Y-2 yeni listeleme uçları yerine mevcut `/share-holder/ldap/departments|users` kullanılabilir (maliyet küçük, kalabilir).
- KK-11 (b) üç yapılandırma testi, aksan eşleşmesi düzeltmesi, dördüncü LDAP context'i (ortak taban sınıf),
  KK-17 commit'li mail testi, `docs/LDAP_USER_API.md` tamamı, foundation Jest testleri.
