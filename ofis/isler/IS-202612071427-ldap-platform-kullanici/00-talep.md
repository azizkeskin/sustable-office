# 00 — Talep: IS-202612071427 ldap-platform-kullanici

- **Kaynak:** sohbet
- **Açılış tarihi:** 2026-12-07
- **Dal adı:** `feature/IS-202612071427-ldap-platform-kullanici`
- **Taban dalı:** iki depoda da yerel `vakifbank` (müşteri dalı; CLAUDE.md'deki "süren geliştirmenin dalı" istisnası).
  Worktree'ler: `sustable-backend/.claude/worktrees/is-202612071427`, `sustable-frontend/.claude/worktrees/is-202612071427`.

## Ham talep
> 2. adımı seçiyorlar. Buna göre vakifbank dallarında bununla ilgili geliştirmeyi yap. Ekteki resimde de vakifbank
> için girilmiş ldap parametreleri var. Bunlardan kaldırılması gerekenleri de işin sonunda ver.

"2. adım", Vakıfbank'a gönderilen maildeki şu yöntemdir:

> **2. Platform üzerinden kullanıcı tanımlama (uygulamada geliştirme gerektirir)**
> Bu yöntemde erişim AD grup üyeliğine bağlı olmaksızın platform üzerinden yönetilir. Yönetici (Admin) yetkisine
> sahip kullanıcılar, platforma erişecek personeli kurum dizininden seçerek tanımlar. Tanımlanan personel, kurumsal
> kullanıcı adı ve parolasıyla platforma giriş yapar.
> - Yeni personelin yetkilendirilmesi ile görev veya birim değişikliklerinde yetkinin güncellenmesi ya da
>   kaldırılması, platformdaki Yönetici kullanıcılar tarafından yapılır.
> - Kullanıcı rolleri (Yönetici, Kullanıcı, Veri Giriş Sorumlusu, Denetçi) ihtiyaca göre platform üzerinden atanabilir.
> - Kurumdan ayrılan personelin AD hesabı kapatıldığında platforma girişi de otomatik olarak engellenir.

Ekteki ekran görüntüsündeki Vakıfbank prod LDAP ortam değişkenleri (üst satırlar kesik; görülenler):

| Değişken | Değer |
|---|---|
| (bağlantı hesabı, USERDN) | `CN=sh11053,OU=ServisHesaplari,DC=vakifbank,DC=intra` |
| `LDAP_CONFIGURATION_PASSWORD` | (gizli) |
| `LDAP_CONFIGURATION_USER_SEARCH_BASE` | `OU=Vakifbank,DC=vakifbank,DC=intra` |
| `LDAP_CONFIGURATION_USERSEARCHFILTER` | `(sAMAccountName=…` (kesik; büyük olasılıkla `{0})`) |
| `LDAP_CONFIGURATION_GROUPSEARCHBASE` | `CN=gB472473KUL,OU=Diger,OU=GM,OU=Vakifbank,DC=vakifbank,DC=intra` |
| `LDAP_CONFIGURATION_GROUPSEARCHFILTER` | `(member={0})` |
| `LDAP_CONFIGURATION_USERINFOBASEDN` | `OU=Vakifbank,DC=vakifbank,DC=intra` |
| `LDAP_CONFIGURATION_USER_INFO_BASE_DN` | `OU=Personel,OU=EBIS,OU=Vakifbank` ("2 Aralık'ta test'ten eşitlemek için eklendi") |
| `LDAP_CONFIGURATION_USERINFOSEARCHFILTER` | `sAMAccountName` |
| `LDAP_CONFIGURATION_COMPANYID` | `144` |
| `LDAP_CONFIGURATION_ENABLED` | `true` |
| `LDAP_CONFIGURATION_POOLED` | `false` |

## Bağlam (bu oturumda doğrulanan mevcut davranış, `vakifbank-prod-v0.0.18` = `vakifbank` dalı)
- Giriş: LDAP bind başarılıysa `DefaultLdapAuthoritiesPopulator` `GROUPSEARCHBASE` (grubun kendi DN'i) altında SUBTREE,
  `(member={0})` ile arar (`GROUPSEARCHFILTER` populator'a iletilmez; yalnız doğrudan üyeler).
- `AuthService.enrichUserDetails`: grup bulunursa kayıtsız kullanıcı `LdapUserService.createNewUserForLdap` ile
  ROLE_ADMIN olarak açılır; kayıtlıysa `checkRoles` rollerini {ROLE_ADMIN} yapıp etkinleştirir. Grup yoksa
  COMPANY tipindeki kullanıcı pasife alınır ve giremez; ESG_COMPANY/TSRS_COMPANY (paydaş) tipleri gruptan bağımsız girer.
- Dizinden personel seçimi bugün yalnız iç paydaş akışında var: `service/shareholder/ShareHolderLdapService`
  (müdürlük/personel listesi, `resolveNewUsers`, `createUser`, davet maili).
- Sorun: gB472473KUL'a iç içe (gB472473YON üzerinden) üye olanlar ve başka gruplardaki kişiler giremiyor.
  Banka grup yerine platformdan yönetimi seçti.

## Triyaj kararı
- **İş türü:** özellik
- **Yol:** tam akış
- **Gerekçe:** Giriş/yetkilendirme iş kuralı değişiyor (erişimin kaynağı AD grubundan platform kaydına geçiyor),
  backend ve frontend birlikte etkileniyor, güvenlik açısından hassas.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — giriş kuralı, dizinden şirket kullanıcısı ekleme uçları
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, şirket kullanıcı yönetimi ekranı; uygulama analizde belirlenecek)
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı

## Kapsam dışı
- develmaster ve diğer müşteri dalları (yalnız `vakifbank` dalları).
- Grup filtresinin iç içe üyelik için düzeltilmesi (3. yol); banka seçmedi.
- Bankadaki ortam değişkenlerinin değiştirilmesi (banka yapar; iş sonunda kaldırılacak parametre listesi verilir).

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | 23 IK, 35 KK |
| İş Birimi incelemesi | gerekmiyor | Standart/hesap/rapor içeriği yok; yalnız erişim yönetimi |
| ◆ Onay 1 | tamam | 2026-12-07 kullanıcı: "Onayla"; grup modu "Tamamen kaldır", mevcut roller "Dokunma", rol seçimi "Tek rol, herkese" |
| Tasarım | tamam | UX-2 kapsam dışı, UX-3 hayır, UX-4 yalnız LDAP açıkken (Direktör) |
| Görev dağılımı | tamam | G-1…G-8; UX-1: loginType eklenmez |
| Geliştirme | tamam | BE G-1…G-6 (LDAP testleri 72/72), FE G-7…G-8 (tsc/lint temiz); sapma yok |
| Test | tamam | 33 geçti, 2 kısmen (KK-9, KK-18 devre dışı AD hesabı: Samba AD gerekli), H-n yok; BE tam tur 2898/0; ekran yalnız kodla doğrulandı |
| İnceleme | tamam | 1. tur: 0 kritik, 3 önemli, 5 küçük; 2. tur: B-1…B-5 kapandı (Fable) |
| ◆ Onay 2 | tamam | 2026-12-07 kullanıcı: "Commit et" (push yok). BE bd8d8ff8, FE 08625df9d |
| Kapanış | tamam | Kaldırılacak env: GROUPSEARCHBASE, GROUPSEARCHFILTER, COMPANYID, USER_INFO_BASE_DN. 2026-12-07: Samba AD e2e (06 Tur 3) geçti; davet mailine kurumsal şifre cümlesi (BE 9971dc43); yerel `vakifbank` dallarına merge edildi (BE 85f74287, FE c4183d5ef), push edilmedi |
