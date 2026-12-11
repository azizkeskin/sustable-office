# 06 — Test Raporu: IS-202612041519 bekleyen-onay-govde-ve-tur

Yazan: QA Developer · Tur: 1

## Ortam
- Backend: dal `feature/IS-202612041519-bekleyen-onay-govde-ve-tur`, worktree `is-202612041519` (commit yok, çalışma kopyası değişiklikleri).
- Kapsam: yalnız backend entegrasyon testleri (ekran yok; Direktör kararı, `00-talep.md`). Uygulama ayağa kaldırılmadı, tarayıcı kullanılmadı.
- Kullanıcı ve rol: testteki `@WithSustableUser` ROLE_ADMIN / COMPANY; yetki testinde başka şirketin kullanıcısı.
- Şirket / dönem: test verisi (8_877_xxx id aralığı), 2024 dönemi.
- Koşu: `mvn -o test -Dtest=PendingEmissionApprovalIntegrationTest` → 9 test, 0 hata, 0 başarısızlık, BUILD SUCCESS (1 dk 34 sn). Tam tur Direktör'de koştu (2747 test, 0 hata); burada tekrarlanmadı.

## Sonuçlar
Test kodu okunarak değerlendirildi: doğrulamalar durum kodunun ötesinde veritabanı satırlarına (status, is_deleted, reject_reason, `company_emission` ayları) bakıyor.

| KK | Adımlar (test) | Beklenen | Gerçekleşen / doğrulama kalitesi | Sonuç | Kanıt |
|---|---|---|---|---|---|
| KK-1 | `approveWithoutBody`: 2024-01 gönder, gövdesiz onay | 200, success=true, APPROVED, ana tabloya yazılır, reason boş | 200 + `success=true`; DB: status APPROVED, `reject_reason` null, `company_emission` ayları = ["01"]. Güçlü | geçti | test yeşil |
| KK-2 | `approveWithBody`: approvalReason + arg0=2500 | Gerekçe kayda, override ana tabloya | `reject_reason`="Fatura kontrol edildi", `company_emission.arg0`=2500, APPROVED. Güçlü | geçti | test yeşil |
| KK-3 | `monthlyDoesNotCloseYearly`: yıllık, sonra 2024-03 | Yıllık PENDING/silinmemiş, yeni aylık PENDING | Satırlar `0:PENDING:false`, `03:PENDING:false` (sıralı, tam liste). Güçlü | geçti | test yeşil |
| KK-4 | `yearlyDoesNotCloseMonthly`: 01+02, sonra yıllık | Aylıklar PENDING/silinmemiş, yeni yıllık PENDING | `01/02/0` hepsi `PENDING:false`. Güçlü | geçti | test yeşil |
| KK-5 | `sameMonthResubmitCancelsOld` + `sameYearlyResubmitCancelsOld` | Eski CANCELLED + is_deleted, yeni PENDING; liste ve ret sayısında görünmez | Eski satır CANCELLED/true, farklı id'li yeni PENDING, komşu ay (02) PENDING; `listMyPendingEmission` yalnız {şubat, yeni ocak}; performans raporu `rejectedCount=0`, `pendingCount=2`, `totalCount=2`. Yıllık varyantta liste/rapor kontrolü yok (H-2) | geçti | test yeşil |
| KK-6 | `bulkApproveYearlyThenMonthly`, `sequentialApproveMonthlyThenYearly` | bulk 200, 500 yok; ana tabloda yalnız son tür | Bulk: yanıtta `successCount:2`, iki kayıt APPROVED, ana tablo ["03"]. Ardışık: ["03"] sonra ["0"]. HTTP durum kodu bulk'ta açıkça doğrulanmıyor (H-1), 500 olsaydı gövde `successCount:2` içermeyeceğinden dolaylı yakalanır | geçti | test yeşil |
| Yetki (IK) | `otherCompanyCannotApprove` | Başka şirketle 403; kendi şirketiyle kayıt bulunamaz (ERR250) | 403, ERR250 (`PENDING_EMISSION_NOT_FOUND`), kayıt PENDING, ana tablo boş. Güçlü | geçti | test yeşil |

Sonuç: KK-1…KK-6 geçti (6/6), kalan 0, test edilemeyen 0.

## Hatalar
Hiçbir KK'yi kıran hata yok. Aşağıdakiler test zayıflığı bulgularıdır (düşük önem, KK'yi geçersiz kılmaz):
- **H-1:** KK-6 `bulkApproveYearlyThenMonthly` `andExpect(status().isOk())` içermiyor; 200 yalnızca yanıt gövdesinde `"successCount":2` aranarak dolaylı doğrulanıyor. KK metni "200 döner (500 yok)" diyor, açık durum kodu kontrolü eklenmeli · KK-6 · ilgili ajan: backend-developer · `mockMvc.perform(post(BASE + "/bulk-approve")...)` çağrısına `.andExpect(status().isOk())`.
- **H-2:** KK-5 liste ve ret sayısı kontrolü yalnız aylık senaryoda var; `sameYearlyResubmitCancelsOld` yıllık yeniden gönderimde eski kaydın `list/my` ve `rejectedCount` dışında kaldığını doğrulamıyor · KK-5 · ilgili ajan: backend-developer · aynı liste/performans assert'lerini yıllık teste ekle.
- **H-3 (bilgi):** Analiz "eski kaydı başka kullanıcı girmiş olabilir" diyor (sorguda kullanıcı filtresi yok) ama test eski ve yeni kaydı aynı kullanıcıyla oluşturuyor. Farklı kullanıcının kaydının da CANCELLED olduğu doğrulanmıyor. Ek olarak `list/my` uç noktası HTTP üzerinden değil servis metoduyla çağrılıyor (rol kontrolü atlanıyor), tek bir istekte birden çok dönemin yeniden gönderimi de test edilmiyor · KK-5 / IK-2 · ilgili ajan: backend-developer · isteğe bağlı iyileştirme.

## Kapsam dışı kalanlar
- Ekran ve tarayıcı testi: bu işte ekran yok (Direktör kararı).
- Gövdesiz onayda veri kilidi ve ERR238 (zaten işlenmiş) için ayrı test yok; analiz "eskisi gibi çalışmalı" diyor, kod değişmediğinden kapsam dışı bırakıldı.
- Ay metni biçim farkı ("03"/"3", G-4) analizde kapsam dışı.
- Tam test turu tekrarlanmadı (Direktör: 2747 test, 0 hata, BUILD SUCCESS).

---

## Tur 2 (analiz rev. 2: KK-3/KK-4 değişti, KK-6 kalktı, KK-7 eklendi, KK-5 yıllık senaryo)

Koşu: `mvn -o test -Dtest=PendingEmissionApprovalIntegrationTest` → 9 test, 0 hata, 0 başarısızlık, BUILD SUCCESS (1 dk 33 sn). Tam tur Direktör'de temiz (2747/0). Yalnız ilgili KK'ler ve H-1…H-3 kapanışı değerlendirildi; yetki testinin ikinci isteğine `isBadRequest` eklendi, diğer eski testler değişmedi.

### Güncel KK tablosu (tur 1 tablosunun yerine geçer)
| KK | Test | Doğrulama (okunarak) | Sonuç |
|---|---|---|---|
| KK-1 | `approveWithoutBody`, `approveWithoutBodyTwice` (yeni) | 200 + success, APPROVED, reject_reason null, ana tablo ["01"]; ikinci gövdesiz onay 400 + ERR250, kayıt APPROVED, ana tablo değişmez | geçti |
| KK-2 | `approveWithBody` | değişmedi | geçti |
| KK-3 (rev. 2) | `monthlyCancelsYearly` | Yıllık sonra aylık: tam liste `0:CANCELLED:true`, `03:PENDING:false` | geçti |
| KK-4 (rev. 2) | `yearlyCancelsMonthly` | 01+02 sonra yıllık: `01:CANCELLED:true`, `02:CANCELLED:true`, `0:PENDING:false` | geçti |
| KK-5 | `sameMonthResubmitCancelsOld`, `sameYearlyResubmitCancelsOld` | Eski CANCELLED + is_deleted, yeni farklı id PENDING; ortak `assertListedAndNotRejected`: liste yalnız beklenen id'ler, performans raporu `rejectedCount=0`, `pendingCount=totalCount=beklenen`. Yıllık senaryoda da var | geçti |
| KK-6 | kaldırıldı (analiz rev. 2) | Testler silinmiş; karışık tür artık KK-3/KK-4 ile güvenceye alınıyor | kapsam dışı |
| KK-7 (yeni) | `multiPeriodResubmitCancelsOnlyItsMonths` | 01,02,03 gönderilir; eski 01'in `user_id`'si başka kullanıcıya çevrilir; 01,02 yeniden gönderilir. Eski 01 (başka kullanıcının) ve eski 02 CANCELLED/true, 03 PENDING/false, tam satır listesi sıralı doğrulanıyor | geçti |
| Yetki | `otherCompanyCannotApprove` | 403; kendi şirketiyle 400 + ERR250; kayıt PENDING, ana tablo boş | geçti |

Sonuç: KK-1…KK-5 ve KK-7 geçti; kalan 0.

### H-1…H-3 kapanışı
- **H-1: kapandı.** Konusu olan KK-6 bulk testi kaldırıldı; yetki testine ve `approveWithoutBodyTwice`'a açık durum kodu doğrulaması eklendi.
- **H-2: kapandı.** `sameYearlyResubmitCancelsOld` ortak yardımcıyla liste ve `rejectedCount` kontrolünü yapıyor.
- **H-3: büyük ölçüde kapandı.** Başka kullanıcının kaydı ve tek istekte çok dönem KK-7 ile test ediliyor. Kalan bilgi notu: `list/my` HTTP üzerinden değil servis metoduyla çağrılıyor (rol kontrolü atlanıyor); engelleyici değil.

### Yeni hata
Yok.
