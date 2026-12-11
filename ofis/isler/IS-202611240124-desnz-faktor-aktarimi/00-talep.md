# 00 — Talep: IS-202611240124 desnz-faktor-aktarimi

- **Kaynak:** sohbet
- **Açılış tarihi:** 2026-11-24
- **Dal adı:** `feature/IS-202611240124-desnz-faktor-aktarimi`
- **Worktree (backend):** `sustable-backend/.claude/worktrees/is-202611240124` (yerel `develmaster` `0eeebf7a`'dan)

## Ham talep
> Sistemdeki emisyon faktörlerini webservis (api) aracılığı ile alabileceğim yayınlayan bir kuruluş var mı ?
> Varsa nasıl alınabilir araştırmasını yap. Eğer yok ise bu verileri otomatik alabileceğimiz yöntemleri araştır.

Araştırma sonucunda önerilen ilk adım: "DESNZ flat file içe aktarma hattı". Kullanıcı:
> Develmaster'dan ayrı bir dal alıp analize başla.

### Araştırmadan aktarılan bağlam (Direktör özeti)
- DESNZ (eski DEFRA/BEIS) "Greenhouse gas reporting: conversion factors <yıl>" setini her yıl Haziran'da GOV.UK'te
  yayınlar: full set (Excel), **flat file** (otomatik işleme için tasarlanmış), metodoloji ve "major changes" raporu.
  Lisans Open Government Licence. 2026 seti 11.06.2026'da yayınlandı.
  Sayfa: https://www.gov.uk/government/publications/greenhouse-gas-reporting-conversion-factors-2026
  Ek dosya URL'leri GOV.UK Content API ile programatik bulunabilir:
  `https://www.gov.uk/api/content/government/publications/greenhouse-gas-reporting-conversion-factors-<yıl>`
- DESNZ'nin resmi bir faktör API'si yok.
- Sistemde DEFRA 2022–2025 ve WTT-DEFRA atıflı ≈4000 `emission_constant` kaydı var; 2026 seti eksik görünüyor.
  Bugün faktörler Flyway SQL / CSV destekli Java veri migration'ı (`CsvBackedDataMigration`, `data_init_history`) ile
  güncelleniyor. Dışarıdan otomatik çekme yok. `/admin/emission-factor` yalnız GET (liste/dışa aktarma).
  Faktör dönemi `emission_constant.start_period/end_period`. Admin talepli yeniden hesaplama var
  (`/emission-recalculation`, `EmissionRecalculationJob`).
- Önerilen mimari (tartışmaya açık): kaynak bağdaştırıcısı → staging + fark → admin önizleme/onay →
  `emission_constant` yeni dönem → isteğe bağlı yeniden hesaplama. Asıl zorluk DESNZ satırı ↔ `emission_step4` eşlemesi.
- Tam araştırma raporu kullanıcıya sohbette dosya olarak iletildi (`emisyon-faktoru-api-arastirmasi.md`); geçici
  kopyası silindi, yukarıdaki özet bu iş için yeterlidir.

## Triyaj kararı
- **İş türü:** özellik
- **Yol:** tam akış
- **Gerekçe:** Yeni davranış (dış kaynaktan faktör içe aktarma, onay akışı), emisyon faktörü ve hesaplama etkisi var,
  backend + admin paneli birlikte etkileniyor. Emisyon faktörü değiştiği için İş Birimi dahil.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`)
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [ ] Frontend (`sustable-frontend`)
- [x] Admin paneli (`sustable-admin`) — önizleme/onay ekranı (ROOT)
- [ ] Excel / PDF / Word çıktısı (eşleme dışa aktarımı gerekebilir; analiz karar verir)

## Kapsam dışı
- DESNZ dışındaki kaynaklar (ETKB, EPA, ADEME, Ember, Climatiq, ecoinvent) — ayrı işler; ancak tasarım
  ikinci bir kaynağın eklenmesini engellememeli.
- Şirkete özel (CUSTOM) faktörler.
- Bu aşamada kod yazılmaz: yalnız analiz ve onay kapısı 1.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | İş Birimi sonrası: 69 IK, 67 KK |
| İş Birimi incelemesi | tamam | 9 D (hepsi işlendi), 9 Ö; S-11 görüşü eklendi |
| ◆ Onay 1 | gerekmiyor | İş onay kapısında kullanıcı tarafından iptal edildi (2026-11-24: "İşi iptal et.") |
| Tasarım | gerekmiyor | iptal |
| Görev dağılımı | gerekmiyor | iptal |
| Geliştirme | gerekmiyor | iptal |
| Test | gerekmiyor | iptal |
| İnceleme | gerekmiyor | iptal |
| ◆ Onay 2 | gerekmiyor | iptal |
| Kapanış | tamam | İptal edildi; analiz ve İş Birimi dosyaları kayıt için kaldı. Kod yazılmadı, commit yok. |

## İptal
- **Tarih:** 2026-11-24 · **Kullanıcının sözü:** "İşi iptal et."
- Onay kapısı 1'de, analiz onaylanmadan iptal edildi. `01-analiz.md` "İş Birimi sonrası" sürümünde kaldı (onaylı değil).
- Backend dalı `feature/IS-202611240124-desnz-faktor-aktarimi` ve worktree'si
  `sustable-backend/.claude/worktrees/is-202611240124` (commit'siz, develmaster `0eeebf7a` ile aynı) kullanıcının
  onayıyla silindi (2026-11-24: "Evet, sil").
