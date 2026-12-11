# 01 — Analiz: IS-202612041518 yillik-aylik-ayni-istek

Yazan: IT Direktörü (hızlı yol) · Sürüm: onaylı

## Amaç
Tek bir kayıt isteğinde aynı tesis/kaynak/yıl için hem yıllık hem aylık dönem gelince sistem 500 veriyor;
kullanıcı nedenini anlamıyor. Ayrıca aynı ay farklı biçimde ("3" / "03") gelirse eski kayıt değiştirilmeyip çift
kayıt oluşabiliyor. İkisi de önceden var olan hatalar (IS-202612041225 incelemesi G-1, G-4).

## Mevcut durum
`EmissionCalculateOrchestrator.saveCorporateEmission` istekteki her dönem için `listExistEmission` ile mevcut
kayıtları bulup `CompanyEmissionOrchestrator.deleteCorporateEmissionForReplace` ile siler, sonra yeni kaydı
yazar; grup (`CompanyEmissionGroup`) döngü bittikten sonra atanır. Aynı istekte yıllık ve aylık dönem birlikte
varsa ikinci dönemin sorgusu ilk dönemin **aynı istekte yeni yazılmış, grubu olmayan** kaydını bulur →
`emissionGroup` null → NPE → 500 (aynı dönem iki kez geldiğinde de aynı). Excel import'ta gruplar tesis + yıl
bazında olduğu için dosyada `2024` ve `2024-03` satırları birlikte bu hataya düşer.
Ay, mapper'da (`CompanyEmissionMapperDecorator.toEntity`) dönem metninden olduğu gibi alınır; sorgu metin
eşitliğiyle karşılaştırır. FE ayı iki haneli gönderir; Excel hücresi `2024-3` olabilir. Kırmızı test turunda
görüldü: `2024-3` bugün çift kayda ulaşmadan faktör seçiminde (`EmissionStep4.getEmissionConstant` →
`PeriodUtil.getLocalDateFromString`, `yyyy-MM`) `DateTimeParseException` ile `ERR000` döner; yani G-4 bugün
"çift kayıt" değil "kaydedilemiyor" olarak görünür. Tek haneli ay veriye yalnız başka yollardan (eski veri,
migration) girmiş olabilir. Yerel `sustable`,
`sustable_test`, `tanap` veritabanlarında tüm aylar iki haneli (`01`–`12`), yıllık `0`.

## Kullanıcılar ve roller
Değişmiyor (kayıt ve import uçlarının mevcut yetkileri).

## İş kuralları
- **IK-1:** Bir kayıt isteğinde (çok dönemli `calculate/save`; Excel import'ta tesis + yıl grubu) aynı yıl için
  hem yıllık hem aylık dönem bulunamaz. İstek, hiçbir kayıt silinmeden ve yazılmadan **ERR580** ile reddedilir
  (mesaj yılı içerir).
- **IK-2:** Bir kayıt isteğinde aynı dönem (ay biçimi normalize edildikten sonra) birden fazla kez bulunamaz;
  mevcut **ERR142** (`DUPLICATE_PERIOD`, su ayak izinde aynı anlamda kullanılıyor) ile reddedilir. Excel'de aynı
  tesis + aynı dönem satırları bugünkü gibi toplanır; `2024-3` ile `2024-03` aynı dönem sayılır.
- **IK-3:** Ay kayıtta tek biçimde saklanır: aylık `01`–`12`, yıllık `0`. Tanınmayan değer olduğu gibi kalır.
- **IK-4:** Mevcut veri değiştirilmez. Değiştirme (replace) sorgusu, eski veride kalmış olabilecek tek haneli
  ayı da (`3`) aynı ay sayar ve siler.

## Kabul kriterleri
- **KK-1:** `calculate/save` isteğinde `2024` ve `2024-03` birlikte gönderildiğinde yanıt 400 ve
  `errors[0].errorCode = ERR580`; hiçbir kayıt yazılmaz. (IK-1)
- **KK-2:** Excel import dosyasında aynı tesis için `2024` ve `2024-03` satırları olduğunda yanıt 400 ve
  `ERR580`. (IK-1)
- **KK-3:** Aynı tesis/kaynak/yıl için eski yıllık kayıt A varken KK-1 isteği gönderildiğinde A silinmez
  (zincir: A → A' → aylık A'yı siler oluşamaz). (IK-1)
- **KK-4:** `calculate/save` isteğinde `2024-03` ve `2024-3` birlikte gönderildiğinde yanıt 400 ve `ERR142`. (IK-2)
- **KK-5:** `2024-03` kaydı varken Excel'den ya da `calculate/save` ile `2024-3` gönderildiğinde istek başarılı
  olur, eski kayıt silinir, yeni kayıt ay `03` ile yazılır; o ay için tek aktif kayıt kalır. (IK-3)
- **KK-6:** Veride tek haneli ay (`3`) ile kayıt varken `2024-03` kaydedildiğinde eski kayıt silinir; tek aktif
  kayıt kalır ve mevcut başka hiçbir satır güncellenmez. (IK-4)

## Veri etkisi
- Yeni / değişen tablo ve alanlar: yok.
- Migration ya da veri düzeltmesi: yok.
- Hesaplama etkisi: yok (yalnız geçersiz istek reddi ve ay biçimi).

## Uç durumlar ve hatalar
- Tek dönemli istekler (ekran tek ay, onay akışı) etkilenmez.
- Yalnız aylık (12 ay) ya da yalnız yıllık istekler bugünkü gibi çalışır.
- Onaylı veri girişi (`savePending`) dönem başına ayrı kayıt açtığı için bu kuralın dışında.

## İş planı
1. ERR580 sabiti + EN/TR mesaj.
2. `saveCorporateEmission` başında dönem doğrulaması (IK-1, IK-2).
3. Dönem normalizasyonu: hesaplamadan önce `populateRequest` (ekran, önizleme, import), Excel okumada
   (aynı dönem satırlarının toplanması) ve mapper'da kayıt ayı (IK-3).
4. `listExistEmission` iki biçimi eşler (IK-4).
5. Entegrasyon testleri KK-1…KK-6 (önce kırmızı).

## Açık sorular
- [ ] Üretim veritabanında tek haneli ay var mı? (`sustable_prod`'a sorgu bu oturumda engelli.) Varsa ayrı bir
  veri düzeltmesi düşünülebilir; bu iş sorguyu iki biçime dayanıklı yaptığı için engel değil. — kime: kullanıcı
