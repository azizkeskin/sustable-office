# 01 — Analiz: IS-202612041519 bekleyen-onay-govde-ve-tur

Yazan: Direktör (hızlı yol) · Sürüm: onaylı (rev. 2, B-1 kararı 2026-12-04)

## Amaç
Onaylı veri girişi akışında (pending emission) iki önceden var olan hatayı kapatmak: (G-2) gövdesiz tekil onay
isteğinin 500 vermesi, (G-3) onaya gönderilen aylık/yıllık kaydın aynı yılın farklı türdeki bekleyen kaydını
bildirimsiz reddetmesi.

## Mevcut durum
- **G-2:** `PendingEmissionController` `POST /pending-emission/{id}/approve` gövdesini
  `@RequestBody(required = false)` alır; doküman (`docs/PENDING_EMISSION_APPROVAL_API.md` "Request Body (isteğe
  bağlı)") gövdesiz isteği `{}` ile eşdeğer sayar. `PendingEmissionApprovalService.approvePending` ise
  `approveRequest.getApprovalReason()`'ı iki kez null kontrolsüz çağırır → NPE → 500. `doApprove` gövde null'a
  zaten dayanıklıdır.
- **G-3:** `savePending` her dönem için `PendingCompanyEmissionRepository.findDuplicates` ile bulduğu bekleyen
  kayıtları `REJECTED` + `isDeleted = true` yapar. Sorgunun ay koşulu `:month = '0' OR p.month = '0' OR p.month =
  :month` olduğu için aylık gönderim aynı yılın bekleyen **yıllık** kaydını, yıllık gönderim aynı yılın tüm bekleyen
  **aylık** kayıtlarını kapatır. Sorguda kullanıcı filtresi yok: eski kaydı başka kullanıcı girmiş olabilir. Kapatılan
  kayda gerekçe yazılmaz, bildirim gitmez; `REJECTED` olduğu için performans raporunda ret sayılır ve gönderenin
  geçmişinde (`list/my`) "reddedildi" görünür.
- Bilgi: Onaylı kayıt tarafında `savePending` → `companyEmissionRepository.isExistEmission` aynı dönemin ya da farklı
  türün (aylık ↔ yıllık) onaylı kaydı varsa gönderimi `ERR147` ile engeller. Onay sırasında
  `saveCorporateEmission(calculate, true)` farklı türdeki onaylı kaydı değiştirir (IS-202612041225 bu silmeyi
  yanıtta bildiriyor; o dal henüz `develmaster`'da değil).
- `PendingEmissionStatus.CANCELLED` tanımlı ama hiçbir yerde yazılmıyor; `PendingCompanyEmissionDao` performans
  raporu ve geçmiş listesi sorgularında `status <> 'CANCELLED'` ile zaten dışarıda tutuyor.

## Kullanıcılar ve roller
| Rol | Ne yapabilir | Yetki notu |
|---|---|---|
| Veri girişi (`DATA_ENTRY_ROLES`) | Onaya kayıt gönderir (`calculate/save` → `savePending`) | Değişmiyor |
| Onaylayan (`USER_ROLES`) | Tekil/toplu onay ve ret | Değişmiyor |

## İş kuralları
- **IK-1:** Tekil onayda gövde isteğe bağlıdır; gövdesiz istek boş gövdeyle (`{}`) aynı işlenir (gerekçe yok,
  override yok).
- **IK-2 (kullanıcı kararı 2026-12-04, rev. 2):** Değiştirme kuralı korunur: aynı tesis/kaynak/step4/yıl için yeni
  gönderim, aynı dönemin **ve** farklı türün (aylık ↔ yıllık) bekleyen kayıtlarını kapatır. Aynı anahtar için aylık ve
  yıllık bekleyen kayıt birlikte bulunmaz. Kullanıcıya ayrı bildirim yapılmaz.
  - Rev. 1'deki "farklı türe dokunma" kararı geri alındı: inceleme B-1, birlikte bekleyen aylık + yıllık kayıtların
    toplu onayda sıraya bağlı olarak sessizce silindiğini gösterdi (ör. `[2024-03, 2024, 2024-01, 2024-02]` → yalnız
    01 ve 02 kalır). Kullanıcı kararı: "Eski kurala dön".
- **IK-3 (kullanıcı kararı 2026-12-04):** Yerine yenisi gönderildiği için kapanan bekleyen kayıt `CANCELLED` +
  `isDeleted = true` olur (`REJECTED` değil). Ret istatistiğine ve geçmiş listesine girmez.
- ~~IK-4~~ (rev. 2'de kaldırıldı: aylık + yıllık bekleyen kayıt birlikte bulunamaz.)

## Kabul kriterleri
- **KK-1:** Gövdesiz `POST /pending-emission/{id}/approve?companyId=…` isteği 200 döner (`body.success = true`);
  kayıt `APPROVED` olur, ana tabloya (`company_emission`) yazılır, `reason` boş kalır. (IK-1)
- **KK-2:** Gövdeli tekil onay (`approvalReason` ve `arg0` dolu) eskisi gibi çalışır: gerekçe kayda yazılır, override
  uygulanır. (IK-1, regresyon)
- **KK-3 (rev. 2):** Aynı tesis/kaynak/step4/yıl için onay bekleyen **yıllık** kayıt varken **aylık** kayıt
  gönderildiğinde yıllık kayıt `CANCELLED` + `isDeleted = true` olur; yeni aylık kayıt `PENDING` oluşur. (IK-2, IK-3)
- **KK-4 (rev. 2):** Onay bekleyen **aylık** kayıtlar varken aynı yıl için **yıllık** kayıt gönderildiğinde tüm aylık
  kayıtlar `CANCELLED` + `isDeleted = true` olur; yeni yıllık kayıt `PENDING` oluşur. (IK-2, IK-3)
- **KK-5:** Aynı dönem (aynı ay ya da yıllık) yeniden gönderildiğinde eski bekleyen kayıt `CANCELLED` +
  `isDeleted = true` olur, yenisi `PENDING` oluşur; kapanan kayıt `GET /list/my` ve performans raporunun ret
  sayısında görünmez (aylık ve yıllık senaryoda). (IK-3)
- ~~KK-6~~ (rev. 2'de kaldırıldı: karışık tür toplu onayı artık oluşamaz; KK-3/KK-4 bunu güvenceye alır.)
- **KK-7 (rev. 2):** Tek gönderimde birden çok dönem (ör. `01`, `02`) yeniden gönderildiğinde her dönemin eski
  bekleyen kaydı `CANCELLED` olur, diğer ayların bekleyen kayıtlarına dokunulmaz; eski kaydı başka kullanıcı girmişse
  de aynı sonuç oluşur. (IK-2, IK-3)

## Veri etkisi
- Yeni / değişen tablo ve alanlar: yok. Yalnız kapatma durumu (`REJECTED` → `CANCELLED`) değişir; `findDuplicates`
  koşulu `develmaster`'daki hâliyle kalır.
- Migration ya da veri düzeltmesi gerekiyor mu: Hayır. Geçmişte bu yolla `REJECTED` yapılmış kayıtlar gerçek
  retlerden ayırt edilemiyor (gerekçe boş olması tek ipucu); dokunulmaz.
- Hesaplama etkisi: Yok.

## Uç durumlar ve hatalar
- Gövdesiz onayda veri kilidi, zaten işlenmiş kayıt (`ERR250`; `ERR251` pratikte erişilemez, inceleme B-5) ve şirket
  kapsamı kontrolleri eskisi gibi çalışmalı.
- Ay metni biçim farkı ("03" / "3") kapsam dışı (G-4).

## İş planı
1. Backend: `approvePending` null güvenli; `findDuplicates` eski koşul; kapatma durumu `CANCELLED`.
2. Entegrasyon testleri KK-1…KK-5, KK-7.
3. `docs/PENDING_EMISSION_APPROVAL_API.md`, `docs/architecture/calculation.md`, entity javadoc'u.

## Açık sorular
- [x] G-3 kuralı — kime: kullanıcı → rev. 1 "Farklı türe dokunma", rev. 2 "Eski kurala dön" (2026-12-04, B-1)
- [x] Yerine geçen kaydın durumu — kime: kullanıcı → "CANCELLED yap" (2026-12-04)
