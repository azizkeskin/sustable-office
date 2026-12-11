# 06 — Test Raporu: IS-202612032133 kategori3-tasima-parametreleri

Yazan: QA Developer · Tur: 1

## Ortam
- Dal: `feature/IS-202612032133-kategori3-tasima-parametreleri` (backend ve frontend worktree'leri, commit yok).
- Port 8080 boştu; yerel `sustable` (5432) ve `kesla-db-1` (5433) konteynerleri ayakta. Uygulama BAŞLATILMADI.
- **Ortam engeli (tarayıcı/API uçtan uca):** Lokal ortamın belgelenmiş bir seed test hesabı yok (AGENTS.md, skill,
  lessons içinde yok). `dev` profili `sustable_prod` (üretim kopyası) kullanıyor; oradaki gerçek kullanıcılarla
  giriş yapmak ve parola girmek yasak. Ayrıca açılışta bekleyen Flyway/veri migration'ı (V54_4, 482 kopya) bu
  kopya DB'ye uygulanırdı. Bu yüzden UI ve canlı API testleri yapılamadı. Giriş için test kimliği (ya da yalnız bu iş
  için kullanılacak boş DB) gerekiyor.
- Yapılabilen: backend entegrasyon testleri (Testcontainers) ve kod okuma.

## Sonuçlar (Tur 1)
Çalıştırılan: `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*,EmissionGhgSourceImportServiceDescription*'`
(backend worktree) → 44 test, 0 hata, BUILD SUCCESS (Csv 3, Migration IT 8, Excel IT 16, satır kuralları 13, açıklama 4).

Sonuç sütunu: "geçti (test)" = backend entegrasyon testiyle doğrulandı, ekranda doğrulanmadı; "test edilemedi" = UI/canlı
ortam gerekli.

| KK | Sonuç | Kanıt / not |
|---|---|---|
| KK-2, KK-37, KK-38, KK-5 | geçti (test) | `Kategori3GirisKopyaMigrationIntegrationTest` (8) + `Kategori3GirisKopyaCsvTest` (3): sayılar, WTT bağı, yeniden çalıştırmada çoğalmama |
| KK-3, KK-4, KK-9, KK-36 | geçti (test) | Migration IT: 2,1987 / 0,5204; 8,0396 / 2,0980; 2024 dönemi en son sabit |
| KK-6, KK-35, KK-22, KK-31 | geçti (test) | `Kategori3GirisExcelIntegrationTest.verificationExcel`, `copiesSitNextToExistingUnits`. Doğrulama Excel'i birimi yalnız İngilizce bağlamda görüldü; TR oturumda `ton x km` dosyayı açıp görmedim |
| KK-7, KK-8, KK-28, KK-29, KK-30 (BE yanıtı) | geçti (test) | `step4ResponseCarriesGuide`, `shuttleStep4Response`; ekran/tooltip/bilgi notu test edilemedi |
| KK-10, KK-11 | geçti (test) | `freightTemplateLayout`, `shuttleTemplateAndImport`; indirilen dosya elle açılmadı |
| KK-12, KK-13, KK-14, KK-25, KK-26, KK-27, KK-34 | geçti (test) | `freightImportSumsRowProducts`, `shuttleTemplateAndImport` (34.650), `bulkPreviewAndSave`, `EmissionExcelConsumptionRowsTest`; test Excel'leri el ile üretilmedi, uygulama koşmadı |
| KK-16, KK-17, KK-18 | geçti (test) | `negativeValueRejected`, `partialRowRejectsWholeFile` (ERR572), `lockedYearRejected`. Ekran kısmı test edilemedi |
| KK-19, KK-21 | geçti (test, kısmen) | `pendingListCarriesArgumentCodesAndRowCount`, `adminRecalculationWithTwoArguments`; ekran test edilemedi |
| KK-23 | geçti (test) | `iso14064Word` |
| KK-32, KK-33 | geçti (test) | `deviationUsesActivityAmount`, `deviationNormalizesAnnualToMonthlyOnProduct` |
| KK-1, KK-15 | test edilemedi | Yalnız UI (liste/boş alan uyarısı). FE kodu yalnız tip/lint ile doğrulanmış |
| KK-20 | **kaldı** | Bkz. H-1 (kod okuma) |

Özet: 36 KK'den 1'i kaldı (KK-20), 2'si yalnız UI olduğu için test edilemedi (KK-1, KK-15), kalan 34'ü backend
testiyle geçti ancak UI kısımları (ekran, tooltip, çipler, indirilen dosyaların elle incelenmesi, EN/TR kontrolü)
hiçbir KK için tarayıcıda doğrulanmadı. KK-24 kaldırıldı (37 KK, 36 aktif).

## Hatalar
- **H-1 (KK-20):** Veri girişçisi, kendisine atanmamış kaynak için toplu Excel yüklediğinde reddedilmiyor. · ilgili ajan:
  backend-developer · Yeniden üretme (kod okuma, çalıştırılamadı): `POST /emission-calculator/calculate/bulk-excel`
  (`EmissionCalculatorController` ~146) → `BulkEmissionCalculateService.calculateFromExcel` yalnızca
  `emissionGhgSourceService.findById(ghgSourceId, companyId)` çağırıyor; `validateGhgSourceAccess` yalnız
  `EmissionCalculateOrchestrator.calculateAndSave` içinde (satır 351). Beklenen (KK-20): "kaydetmek ya da toplu Excel
  yüklemek istediğinde erişim reddi". Gerçekleşen: önizleme atanmamış kaynakta da hesap döndürür, ret ancak kayıt
  adımında olur. Geliştirici raporu da bunu "bugünkü davranış" diye not etmiş; KK'yi karşılamak için ya
  `calculateFromExcel` başına `validateGhgSourceAccess` eklenmeli ya da KK-20 İş Analisti ile yalnız kayıt adımıyla
  sınırlandırılmalı. Canlı doğrulama gerekir.

## Kapsam dışı kalanlar
- Tarayıcı senaryolarının tamamı ve EN/TR ekran kontrolü: giriş kimliği yok (yukarıdaki ortam engeli).
- Test Excel'lerinin scratchpad'de üretilip uygulamada yüklenmesi, indirilen şablon/doğrulama Excel'i/Word'ün elle
  açılması, ekran görüntüleri (`qa/` boş).
- IDOR, rol bazlı (AUDITOR vb.) canlı API denemeleri.
- Tam backend testi koşulmadı (geliştirici 2778 test, 0 hata bildirdi).

---

# Tur 2 (canlı ortam)

Yazan: QA Developer · Tarih: 2026-12-04

## Ortam (Tur 2)
- Backend: `sustable-backend/.claude/worktrees/is-202612032133`, `dev` profili, yerel Docker `sustable` DB (kullanıcı kararı: "mevcut yerel DB"). Frontend: FE worktree'sinden `run.sh carbon` (carbon 4201, foundation 4204).
- Giriş: kullanıcı Playwright penceresinde kendisi yaptı (ORGANIZATION kullanıcısı, `ROLE_ADMIN`). Ben kimlik girmedim.
- Şirket: "Sustable Şirketi" (id 138), dönem 2025 (ve 2024). Arayüz dili çoğunlukla EN; bir ekran TR'de de kontrol edildi.
- Migration: açılışta `defra_2025_kategori3_giris_kopyalari: 482 kopya step4 eklendi`, `data_init_history` 1 satır. Backend sonradan bir kez yeniden başlatıldı; sayılar değişmedi (KK-37).
- FE worktree'sinde gitignore'lu `platform/*/.env` dosyaları yoktu (carbon "Invalid rewrite found" ile açılmıyordu); ana kopyadan kopyalandı (git'e girmez).
- Ortam notu: `mvn -o test`i çalışan backend'in worktree'sinde koşmak `target/classes`ı bozup `ClassNotFoundException` ile 500 verdirdi. Bu yüzden testler worktree'nin kopyasında koşuldu.

## Sonuçlar (Tur 2)
Canlı = tarayıcı/API ile çalışan uygulamada denendi. IT = yalnız backend entegrasyon testi (canlı denenemedi).

| KK | Sonuç | Kanıt |
|---|---|---|
| KK-1 | geçti (canlı) | HGV (all diesel) > Rigid (>3.5-7.5 t) > 100% Laden: birim listesi "km", "tonne x km", "tonne x km (tonne and km entered separately)". |
| KK-2 | geçti (canlı + test) | DB: TON_X_KM_SPLIT 480, PASSENGER_X_KM_SHUTTLE 2; WTT hedefleri UPSTREAM 120, DOWNSTREAM 120, EMPLOYEE_COMMUTING 1; CSV eşitliği `Kategori3GirisKopyaCsvTest`/Migration IT. |
| KK-3 | geçti (canlı, uyarlanmış) | Van yerine HGV rigid 100% laden: 10 t x 250 km -> 2.500 tkm, CO2E 0,6067 = 2.500 x 0,24268 / 1000 (CSV satırıyla aynı), WTT 0,144375 (2.500 x 0,05775). `qa/KK-3-adim2-sonuc.png`. |
| KK-4 | geçti (IT) | 3.2 canlı denenmedi; `Kategori3GirisKopyaMigrationIntegrationTest`. |
| KK-5 | geçti (IT, kısmen canlı) | 2025 ve 2024 kayıtları aynı (tek) sabitle hesaplandı (canlı, KK-36). 2026 dönemi canlı denenmedi. |
| KK-6 | geçti (IT) | Mevcut faktörlerle canlı kayıt denenmedi. |
| KK-7 | geçti (canlı) | 3.3 DEFRA > Bus altında "Average Local Bus" ve "Bus (Employee shuttle) — passenger-km" birlikte. |
| KK-8 | geçti (canlı) | Servis kaynağında 4 sütun: Number of Shifts, Trip (km), Shuttle Riders per Shift, Working Days. `qa/KK-8-29-servis-4-alan.png`. |
| KK-9 | geçti (canlı) | 3 x 40 x 30 x 22 = 79.200 yolcu-km; CO2 8,039592 (79.200 x 0,10151/1000), WTT 2,098008. `qa/KK-9-servis-sonuc.png`. |
| KK-10 | geçti (canlı) | Şablon (API yanıtı açıldı): F=Dönem, G=tonne, H=km, I=Açıklama; servis için dört alan sütunu kodda/IT'de. |
| KK-11 | geçti (canlı) | Servis Excel'i (4 alan + açıklama) içe aktarıldı, alanlar ve açıklama doğru okundu. Şablonu, şablon düzenini birebir taklit eden dosyayla yükledim (tarayıcıda indirme yakalanamadı). |
| KK-12 | geçti (canlı) | Bursa 2025-03: 10x100 + 20x50 -> kayıt arg0=2000, arg1=1, emisyon 0,48536 (= 2000 x 0,24268/1000). |
| KK-13 | geçti (canlı) | İstanbul 2025-03 servis: 26.400 + 8.250 -> arg0=34650, emisyon 3,5173 (= 34650 x 0,10151/1000). |
| KK-14, KK-19 | geçti (IT) | Veri girişçisi hesabı olmadığı için canlı denenmedi (kullanıcı/hesap oluşturmadım). |
| KK-15 | geçti (canlı, 3.1) | Boş "tonne" -> `"tonne" cannot be empty (2025).`; boş "km" -> `"km" cannot be empty (2025).`; yeni satır alanları boş açılır. `qa/KK-15-*.png`. Servisin dört alanı için ekran uyarısı canlı denenmedi (Excel'de servis alanı boşluğu denendi, KK-17). |
| KK-16 | geçti (canlı, Excel) | km=-1 -> "Emission value cannot be negative." (ERR064); ekranda "-" girilemiyor (hücreye -5 yazılınca 250 sonucu etkilenmedi). |
| KK-17 | geçti (canlı) | Boş km: "The "km" value in row 3 cannot be empty." (hiçbir satır kaydedilmedi). Servis: "Shuttle Riders per Shift" row 3. Tamamen boş satır hatasız atlandı, diğer satır kaydedildi. `qa/KK-17-bos-km-red.png`. |
| KK-18 | geçti (IT) | Canlı veri kilidi üretim kopyasındaki gerçek şirkette etki yaratacağı için denenmedi. |
| KK-20 | geçti (IT) | H-1 düzeltmesi: `BulkEmissionCalculateService` artık `validateDataEntryGhgSourceAccess` çağırıyor; `bulkPreviewRejectsUnassignedSource`/`bulkPreviewAllowsAssignedSource` dahil `Kategori3GirisExcelIntegrationTest` 18 test geçti. Atanmamış veri girişçisiyle canlı deneme yapılamadı (hesap yok). |
| KK-21 | geçti (canlı) | Admin > Emission Records > Update: kayıt tonne/km iki sütunla; 500 x 4 -> "Calculate" önizlemesi 0,48536 (2000 tkm ile aynı). Kaydı kaydetmedim. `qa/KK-21-*.png`. |
| KK-22, KK-31 | geçti (canlı) | `/company-emission/export` doğrulama Excel'i: 3.1 satırlarında faaliyet 70/2000/1000, birim "tonne x km"; 3.3: 34650, birim "passenger x km", kaynak "…Business travel – land > Bus > Average local bus (passenger-km, UK average occupancy)"; WTT "DEFRA 2024 (passenger-km, UK average occupancy)". Dil EN. |
| KK-23 | geçti (IT) | Word raporu canlı üretilmedi. |
| KK-25, KK-26, KK-27 | geçti (IT) | Canlı kaynak oluşturulmadı. |
| KK-28 | geçti (canlı) | Ekranda bilgi notu ve tonne/km ⓘ tooltip sütunları, şablon başlık notları (E1, G1, H1, I1) tanımları içeriyor. TR ekranı: metinler Türkçe, anahtar sızıntısı yok. `qa/KK-28-tr-ekran.png`. |
| KK-29 | geçti (canlı) | Servis ekranı notu: vardiya/yolcu/gün formülü, ağırlıklı ortalama, ayrı kaynak, "Excel'de vardiya başına satır", ortalama doluluk varsayımı. Excel başlık notları servis için canlı denenmedi. |
| KK-30 | geçti (canlı) | Kaynak tanımında kopya seçilince bilgi notu (3.1 ve servis); kayıt engellenmedi. `qa/KK-30-bilgi-notu-*.png`. |
| KK-32 | geçti (canlı API) | Eşik %20; haziran 10x100 kayıtlı; temmuz 20x50 -> faaliyet 1000, sapma %0, `hasDeviation=false`; 30x50 -> %50, `true`. |
| KK-33 | geçti (canlı API) | 2024 yıllık 12.000 tkm kayıtlıyken 2025-01 1.000 tkm -> sapma %0, uyarı yok; 2.000 -> %100 uyarı. |
| KK-34 | geçti (canlı) | Kayıt açıklaması "Güzergâh A, Güzergâh B". |
| KK-35 | geçti (IT) | Canlı denenmedi. |
| KK-36 | geçti (canlı) | 2024 dönemi 10x250 hatasız kaydedildi; emisyon 0,6067 (2025 ile aynı sabit). |
| KK-37 | geçti (canlı) | Yeniden başlatma sonrası 480 + 2, `data_init_history` tek satır. |
| KK-38 | geçti (canlı SQL) | Kopyaların 241'i WTT kopyasına bağlı; "TON_X_KM/KM/PASSENGER_X_KM" kaynaklı hiçbir birim kopyaya bağlanmamış (0). |

**Özet:** 37 KK; kaldı 0; canlı doğrulanan 25 (KK-1, 2, 3, 7-13, 15-17, 21, 22, 28-34, 36-38), yalnız IT ile doğrulanan 12 (KK-4, 5, 6, 14, 18, 19, 20, 23, 25, 26, 27, 35). IT'lerin canlı karşılığı için veri girişçisi hesabı, kilitli dönem ve ISO Word denemesi gerekir. 3.2 kopyası canlı denenmedi.

## Hatalar (Tur 2)
- **H-1 (KK-20):** Tur 1'deki bulgu, backend düzeltmesiyle kapandı (yalnız IT kanıtı).
- Yeni H-n yok.

## Gözlemler (hata sayılmadı, ilgili ajan teyit etmeli)
- **O-1 (backend, düşük güven):** Aynı tesis ve yıl için ekrandan kaydedilen yıllık kayıt, sonradan aynı yıla Excel ile aylık kayıt yüklenince listeden kayboldu (Bursa 2025 yıllık 10x250 ve İstanbul 2025 servis yıllık; aylık Mart/Mayıs yüklendikten sonra yıllık kayıtlar `admin/list`te yok). Bu işin kapsamı dışında, eski davranış olabilir; teyit gerekir.
- **O-2 (frontend, düşük):** GHG kaynağı oluşturmada tesis seçilmeden Kaydet, "You are not authorised to perform this operation" gösteriyor (sunucu 400). Yanıltıcı mesaj; bu işle ilgisi yok.
- **O-3 (test altyapısı):** Tam test turu (worktree kopyasında) 2766 testte 90 başarısız, 264 hata verdi. Hepsi login/`SecureUtil` kaynaklı: `JwtUtilsTest` başta çalışınca `SecureUtil` sınıf başlatması çöküyor ve sonraki login testleri 400 alıyor (sınıf sırası etkisi). `LoginAttemptLimitIntegrationTest` tek başına 6/6 geçti. Bu işin dosyalarıyla ilgisi yok; geliştiricinin worktree'deki tam turu 2778/0 hata idi. Aynı kopyada `Kategori3Giris*` ve `EmissionExcelConsumptionRows*` 42 test, 0 hata. Tam tur worktree'de, backend kapalıyken yeniden koşulursa netleşir.

## Oluşturulan test verisi (şirket 138 "Sustable Şirketi", yerel DB)
- Kaynak grupları: 1423 "QA-K3-Yukari-Tasima", 1424 "QA-K3-Calisan-Servis".
- GHG kaynakları: 2995 "QA-K3-1 Dorsesiz Kopya" (3.1 kopya, tesisler Bursa+İstanbul, sapma eşiği %20), 2996 "QA-K3-2 Servis" (3.3, İstanbul).
- Emisyon kayıtları: 2995 Bursa 2025-03 (id 28519, güncellenmedi) ve 2025-05 (28517); 2995 İstanbul 2025-06, 2024 yıllık (120x100, ilk 10x250 kaydı üzerine yazıldı), 2023 yıllık (120x100, yanlışlıkla oluştu); 2996 İstanbul 2025-03 (28523). Ekrandan kaydedilen iki yıllık 2025 kaydı aylık yükleme sonrası silinmiş görünüyor (O-1).
- Mevcut kayıtlara dokunulmadı.
- Excel test dosyaları: `/tmp/claude-1000/s/111223023371/scratchpad/xl/` (k12, k13, k16_neg, k17_bos_km, k17_bos_satir, k17_servis_bos).

## Süreçler (kapatılmadı)
Backend (8080), FE foundation 4204 / carbon 4201 / static 3000 çalışıyor; test kopyası `/tmp/claude-1000/s/111223023371/scratchpad/testcopy`.

---

# Tur 3 (inceleme düzeltmeleri sonrası)

Yazan: QA Developer · Tarih: 2026-12-04 · `01-analiz.md` 39 KK (yeni KK-39, KK-40; KK-14, KK-17 değişti).

## Ortam (Tur 3)
- Backend worktree'den `dev` profiliyle yeniden başlatıldı (8080 sağlıklı). Migration yeniden çalışmadı: `data_init_history` 1 satır, kopya step4 sayısı 482. Frontend (carbon 4201, foundation 4204) çalışıyordu; kullanıcının tarayıcı oturumu açıktı. Şirket 138.
- Worktree'de mvn koşulmadı; testler worktree'nin güncellenmiş kopyasında koşuldu (`/tmp/claude-1000/s/111223023371/scratchpad/testcopy`).

## Sonuçlar (Tur 3)
| KK | Sonuç | Kanıt |
|---|---|---|
| KK-17 + B-1 (`/ghg-source/import`) | geçti (canlı) | "100 km" ve "1.250,5" içeren dosyalar "km value in row 2 is incorrect" (ERR118, satır 2 + alan adı) ile reddedildi, kayıt oluşmadı. |
| KK-17 + B-1 (`/calculate/bulk-excel`) | geçti (IT) | `bulkPreviewRejectsNonNumericCell`, `importRejectsNonNumericCellInSingleArgumentSource`, `importRejectsNonNumericCellInCopy`, `EmissionExcelConsumptionRowsTest` B-1 testleri. Veri girişçisi hesabı olmadığından canlı denenmedi. |
| KK-14 + KK-39 (içe aktarma) | geçti (canlı) | 2022 yıllık: kopyalı 3.1 Bursa 10x100 + 20x50 -> tek kayıt arg0=2000, emisyon 0,48536; servis İstanbul (1x40x30x250 + 1x25x15x250) -> tek kayıt arg0=393750, emisyon 39,9695625 (= 393750 x 0,10151/1000). |
| KK-14 + KK-39 (bulk-excel önizleme) | geçti (IT) | `bulkPreviewMergesAnnualRows`, `bulkPreviewAndSave`. Canlı denenmedi (veri girişçisi yok). |
| KK-19 + B-3 | geçti (IT) | `pendingListCarriesArgumentCodesAndRowCount`, `approveShuttleWithAndWithoutOverride`, `approveFreightCopyWithCorrectedDistance`, `approveMergedExcelRecordKeepsArguments` geçti. Onay diyaloğu (FE) canlı denenmedi: veri girişçisi + onay akışı yok. |
| KK-32/33 + B-4 | geçti (canlı) | Eşik %20, İstanbul temmuz 2025: 20x50 (1000 tkm, haziranla aynı, %0) -> "Activity amount" çipi teal `rgb(0,120,103)`; 30x50 (1500, %50) -> turuncu `rgb(183,110,0)`. Kaydedilmedi. `qa/KK-32-B4-chip-sapma-yok.png`, `qa/KK-32-B4-chip-sapma-var.png`. |
| KK-40 (şirket kapsamı) | geçti (canlı API) | Oturum şirketi 138 adına başka şirketin kaynağıyla `/calculate` ve `/calculate/save`: kaynak 1400 (şirket 121, aynı organizasyon) ve 992 (şirket 60, başka organizasyon) için dördü de 400 ERR066, sonuç dönmedi. SQL: `company_emission` sayıları aynı (1400: 4, 992: 4); 138 adına bu kaynaklarla kayıt yok. Kendi şirketinin kaynağıyla hesap ve kayıt Tur 2'de çalıştı. |
| KK-40 (atanmamış veri girişçisi) | geçti (IT) | `bulkPreviewRejectsUnassignedSource`, `bulkPreviewAllowsAssignedSource`, `otherCompanySourceIsRejected`. |

Koşulan test: `mvn -o test -Dtest='Kategori3Giris*,EmissionExcelConsumptionRows*'` (kopya) -> 54 test (Csv 3, Migration IT 8, Excel IT 26, satır kuralları 17), 0 hata, BUILD SUCCESS.

**Özet:** Etkilenen KK'lerde kaldı 0, yeni H-n yok. Canlı doğrulanan: KK-17 (import yolu), KK-14/39 (import yolu), KK-32/33 (B-4), KK-40 (şirket kapsamı). Yalnız IT ile doğrulanan: bulk-excel yolları, KK-19/B-3, KK-40 atanmamış veri girişçisi. O-1 ve O-2 (Tur 2) hâlâ teyit bekliyor.

## Oluşturulan test verisi (Tur 3, şirket 138)
- 2995 / Bursa: 2022 yıllık, arg0=2000, arg1=1 ("y1, y2").
- 2996 / İstanbul: 2022 yıllık, arg0=393750, diğer alanlar 1 ("v1, v2").
- Başarısız yüklemelerle (B-1) ve KK-40 çağrılarıyla kayıt oluşmadı. Başka şirketlerin kayıtlarına dokunulmadı.
- Excel dosyaları: `/tmp/claude-1000/s/111223023371/scratchpad/xl/` (b1_text, b1_comma, k39_freight, k39_shuttle).

## Süreçler (kapatılmadı)
Backend 8080, carbon 4201, foundation 4204 ve static 3000 çalışıyor; test kopyası yukarıdaki yolda.
