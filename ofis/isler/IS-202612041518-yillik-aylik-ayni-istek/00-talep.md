# 00 — Talep: IS-202612041518 yillik-aylik-ayni-istek

- **Kaynak:** sohbet (üst oturum; IS-202612041225 kod incelemesi `07-inceleme.md` G-1 ve G-4)
- **Açılış tarihi:** 2026-12-04
- **Dal adı:** `feature/IS-202612041518-yillik-aylik-ayni-istek` — IS-202612041225 commit'leri henüz
  `develmaster`'da olmadığından o işin dalından (`feature/IS-202612041225-aylik-yillik-sessiz-silme`, 15c10d3a) açıldı
- **Worktree kodu:** `is-202612041518`

## Ham talep
> Ofis akışıyla (hata, hızlı yol) iki önceden var olan hatayı düzelt.
> 1) G-1: Aynı istekte aynı tesis/kaynak/yıl için hem yıllık hem aylık kayıt gelirse (Excel
> `/emission-calculator/ghg-source/import`, çok dönemli `calculate/save`)
> `EmissionCalculateOrchestrator.deleteCorporateEmissionForReplace` içinde `emissionGroup` null olduğu için
> NPE/500 oluyor. Beklenen: anlamlı bir iş hatası (yeni ERR kodu; seçmeden önce tüm yerel dallarda boşluğu
> kontrol et) ya da kuralı İş Analisti'yle netleştir.
> 2) G-4: `month` "03" ile "3" gibi farklı biçimlerde gelirse `CompanyEmissionRepository.listExistEmission`
> eşleşmeyip çift kayıt oluşabilir; ayı kayıtta tek biçime normalize et, mevcut veriye dokunmadan.
> 3) Not: `ReplacedEmissionCollector` aynı istekte kaydedilenleri (`savedIds`) listelemiyor; zincirde (eski
> yıllık A → aynı istekte A' → aylık A'yı siler) A bildirimsiz kalabilir. G-1 düzeltmesi bu zinciri
> engelliyorsa test ile göster.
> Bitti sayılır: entegrasyon testleri (her iki hata için kırmızı→yeşil), tam `mvn -o test` temiz, inceleme ve
> kullanıcı onayıyla commit.

## Triyaj kararı
- **İş türü:** hata
- **Yol:** hızlı yol (Direktör kısa analiz yazar; İş Birimi, UI/UX, PY atlanır)
- **Gerekçe:** Önceden var olan iki hata, tek depo (backend). Hesap kuralı değişmiyor; yalnız geçersiz istek
  500 yerine iş hatasıyla reddediliyor ve ay biçimi kayıtta tekleşiyor. FE mevcut hata mesajı desenini
  (`errors[0].errorCode` → çeviri) kullanır; FE değişikliği yok.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — `saveCorporateEmission`, mapper, Excel import, `listExistEmission`, ERR580
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [ ] Frontend (`sustable-frontend`) — değişiklik yok (FE ayı zaten iki haneli gönderiyor)
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı

## Kapsam dışı
- G-2 (gövdesiz onay NPE) ve G-3 (bekleyen kayıtta sessiz REJECTED) — ayrı iş.
- Mevcut veride tek haneli ayların düzeltilmesi (migration yok; sorgu iki biçimi de eşler).
- Bekleyen kayıt (`savePending`, `findDuplicates`, `isExistEmission`) tarafındaki ay biçimi.
- Su ayak izi ve diğer modüllerdeki benzer akışlar.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol: 4 IK, 6 KK |
| İş Birimi incelemesi | gerekmiyor | Hesap kuralı değişmiyor |
| ◆ Onay 1 | tamam | Beklenen davranış üst oturumun görev tanımında (yeni ERR koduyla iş hatası); kullanıcı Onay 2'de görür |
| Tasarım | gerekmiyor | Ekran yok |
| Görev dağılımı | gerekmiyor | Tek depo, hızlı yol |
| Geliştirme | tamam | Kırmızı 7/8 düştü (NPE, DateTimeParse) → yeşil; ERR580 yeni, ERR142 yeniden kullanım |
| Test | tamam | Yalnız backend testleri (ekran yok): yeni 9 + 17 test; tam tur `mvn -o test` 2783/0; inceleme düzeltmesi sonrası 2801/0 |
| İnceleme | tamam | fable (high): önemli 1 (B-1, düzeltildi), küçük 9 (B-2…B-5, B-7 düzeltildi; B-6 açık) |
| ◆ Onay 2 | tamam | 2026-12-04 "Commit et" (push yok) |
| Kapanış | tamam | BE 8d2d1f26 (taban 15c10d3a); push/merge yok; açık: B-6 (ERR580 mesajında tesis yok), üretimde tek haneli ay kontrolü |
