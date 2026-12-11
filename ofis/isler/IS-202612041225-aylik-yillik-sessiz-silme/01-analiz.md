# 01 — Analiz: IS-202612041225 aylik-yillik-sessiz-silme

Yazan: IT Direktörü (hızlı yol) · Sürüm: onaylı (2026-12-04, kullanıcı: "Onayla")

## Amaç
Bir GHG kaynağı ve tesis için aynı yıla aylık kayıt girildiğinde o yılın yıllık kaydı (ya da yıllık kayıt
girildiğinde o yılın aylık kayıtları) çift sayımı önlemek için siliniyor, ama kullanıcıya hiçbir şey
söylenmiyor; kayıt listeden "kayboluyor". Davranış korunacak, kullanıcı neyin değiştirildiğini kayıt anında
görecek.

## Mevcut durum
- `EmissionCalculateOrchestrator.saveCorporateEmission` her yeni kayıt için
  `CompanyEmissionRepository.listExistEmission(ghgSource, facility, step4, period, month)` ile çakışanları bulur
  ve `deleteCorporateEmissionForReplace` ile soft-delete eder. Sorgu: aynı ay, ya da yıllık kayıt (`month = '0'`),
  ya da yeni kayıt yıllıksa o yılın tüm aylık kayıtları.
- Çağıran kayıt yolları:
  1. `POST …/emission-calculator/calculate/save` → `calculateAndSave` (ekran ve toplu Excel önizlemesinin kaydı);
     yanıt `CompanyEmissionRespDto`.
  2. `POST …/emission-calculator/ghg-source/import` → `EmissionGhgSourceImportService.ghgSourceImportFile`;
     bugün veri dönmüyor (`void`).
  3. `POST …/pending-emission/{id}/approve` → `PendingEmissionApprovalService.doApprove`; yanıt `BooleanDto`.
  (`CompanyEmissionExcelOrchestrator` `isSave=false` ile çağırır; silme yapmaz.)
- Onaylı veri girişinde (`savePending`) aynı çakışma `isExistEmission` ile `ERR147` hatası verir; bu iş onu
  değiştirmez.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| Şirket yöneticisi / kullanıcısı | Ekrandan, Excel'den kayıt; onay | Yetki değişmez |
| Veri girişçisi | Kayıt (onay açıksa bekleyen kayıt) | Yetki değişmez |

## İş kuralları
- **IK-1:** Değiştirme kuralı aynen kalır (aylık ↔ yıllık çakışmada eski kayıt soft-delete edilir).
- **IK-2:** Kayıt yanıtı, bu kayıt yüzünden **farklı türde** (aylık yerine yıllık ya da tersi) silinen kayıtları
  listeler: kayıt id'si, yıl, ay (`0` = yıllık), tesis, GHG kaynağı, silinen kaydın toplam emisyonu.
  Aynı ayın/aynı yıllık kaydın yeniden girilmesi (güncelleme) listelenmez.
- **IK-3:** WTT bağlı kayıtlar ayrıca listelenmez; yalnız ana kayıt.
- **IK-4:** Üç kayıt yolu (calculate/save, ghg-source/import, approve) aynı listeyi döner; import'ta tüm
  satırların sildikleri birleştirilir (aynı kayıt bir kez).
- **IK-5:** Ekran, liste boş değilse kayıt başarılı mesajına ek olarak bir bilgi mesajı gösterir:
  hangi yılın yıllık kaydının (ya da hangi ayların) değiştirildiği. Liste boşsa ek mesaj yoktur.

## Kabul kriterleri
- **KK-1:** Bir kaynak/tesis için 2025 yıllık kaydı varken ekrandan 2025-03 aylık kaydı kaydedildiğinde yıllık kayıt
  bugünkü gibi silinir; `calculate/save` yanıtında silinen yıllık kayıt (id, yıl 2025, ay 0, toplam emisyon) yer
  alır ve ekranda bilgi mesajı görünür. (IK-1, IK-2, IK-5)
- **KK-2:** 2025-01 ve 2025-02 aylık kayıtları varken 2025 yıllık kaydı kaydedildiğinde iki aylık kayıt silinir ve
  yanıtta ikisi de listelenir; ekran mesajı iki ayı belirtir. (IK-2, IK-5)
- **KK-3:** 2025-03 kaydı varken 2025-03 yeniden kaydedildiğinde eski kayıt bugünkü gibi değiştirilir; yanıtta
  silinen listesi boştur ve ek bilgi mesajı çıkmaz. (IK-2)
- **KK-4:** Yıllık kaydı olan bir kaynak/tesis için aylık satırlar içeren Excel `/ghg-source/import` ile
  yüklendiğinde yanıt silinen yıllık kaydı bir kez listeler; ekran bilgi mesajı gösterir. (IK-4, IK-5)
- **KK-5:** Toplu Excel önizlemesinden kayıt (calculate/save yolu) KK-1 ile aynı bildirimi verir. (IK-4)
- **KK-6:** Bekleyen aylık kayıt onaylandığında (onay anında aynı yılın yıllık kaydı oluşmuşsa) yanıt silinen kaydı
  listeler ve onay ekranı bilgi mesajı gösterir. (IK-4, IK-5)
- **KK-9:** Toplu onayda (`/pending-emission/bulk-approve`) onaylanan kayıtların farklı türde sildiği kayıtlar
  yanıtta tek listede (id ile tekilleştirilmiş) döner ve onay ekranı bilgi mesajı gösterir. (IK-4, IK-5)
  _Onay sonrası eklendi (2026-12-04, Direktör): PY'nin S-1'i; kullanıcının "Silsin, sonra bildirsin" kararının
  tüm kayıt yollarına uygulanması._
- **KK-7:** WTT'li bir kaynakta KK-1 senaryosunda yanıtta yalnız ana kayıt listelenir. (IK-3)
- **KK-8:** Mevcut FE çağrıları yeni alanı tanımasa da kırılmaz (geriye uyumlu yanıt). (IK-4)

## Veri etkisi
- Yeni / değişen tablo ve alanlar: yok. Yalnız yanıt DTO'larına alan eklenir (`/ghg-source/import` ve `approve`
  yanıt biçimi Proje Yöneticisi sözleşmesine göre).
- Migration ya da veri düzeltmesi gerekiyor mu: hayır.
- Hesaplama etkisi: yok.

## Uç durumlar ve hatalar
- Silinen kayıt başka bir kullanıcının girdiği kayıt olabilir; yine listelenir (şirket kapsamı aynı).
- Veri kilidi açık dönemde kayıt zaten reddedilir; değişiklik yok.
- Toplu Excel önizlemesinde (kayıt öncesi) uyarı bu işin kapsamında değil.

## İş planı
1. PY: yanıt alanlarını ve `/ghg-source/import`, `approve` yanıt biçimini sabitler (geriye uyumlu).
2. BE: `saveCorporateEmission` silinenleri toplar; üç yol yanıta koyar; entegrasyon testleri.
3. FE (carbon): üç ekranda bilgi mesajı (tr/en).
4. QA, inceleme, onay kapısı 2.

## Açık sorular
- yok (kural kullanıcı kararıyla belirlendi: "Silsin, sonra bildirsin").
