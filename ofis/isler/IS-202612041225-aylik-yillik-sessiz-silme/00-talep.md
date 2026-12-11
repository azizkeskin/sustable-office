# 00 — Talep: IS-202612041225 aylik-yillik-sessiz-silme

- **Kaynak:** sohbet (IS-202612032133 QA gözlemi O-1'den doğan iş)
- **Açılış tarihi:** 2026-12-04
- **Dal adı:** `feature/IS-202612041225-aylik-yillik-sessiz-silme` (yerel `develmaster`'dan)
- **Worktree kodu:** `is-202612041225`

## Ham talep
> Do this task here: “Aylık kayıt aynı yılın yıllık kaydını sessizce siliyor”

Bağlam (Direktör'ün önerdiği iş kartı): IS-202612032133'te QA, bir tesis için aylık Excel yüklenince aynı tesis ve
yılın ekrandan girilmiş yıllık kaydının listeden kaybolduğunu gördü (O-1). Kod İnceleyici kaynağı
`CompanyEmissionRepository.listExistEmission` + `EmissionCalculateOrchestrator.saveCorporateEmission` soft-delete
zinciri olarak belirledi; develmaster'da da var.

## Triyaj kararı
- **İş türü:** hata
- **Yol:** hızlı yol (Direktör kısa analiz yazar; İş Birimi ve UI/UX atlanır). Backend + frontend birlikte
  değiştiği için API sözleşmesi Proje Yöneticisi'ne sabitletilir.
- **Gerekçe:** Mevcut değiştirme (replace) davranışı kasıtlı (çift sayımı önler) ama kullanıcıya bildirilmiyor.
  Hesap kuralı değişmiyor; yalnız bildirim ekleniyor.
- **Kullanıcı kararı (2026-12-04):** "Silsin, sonra bildirsin" — davranış aynı kalır; kayıt yanıtı silinen
  (değiştirilen) kayıtları döner, ekran bilgi mesajı gösterir.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — `saveCorporateEmission` ve üç kayıt yolunun yanıtı
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: carbon) — kayıt sonrası bilgi mesajı
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı

## Kapsam dışı
- Değiştirme kuralının kendisi (aylık ↔ yıllık çakışmada eski kaydın silinmesi) — aynı kalır.
- Onaylı veri girişindeki `ERR147` (kayıt zaten var) davranışı — aynı kalır.
- Su ayak izi gibi diğer modüllerdeki benzer değiştirme akışları.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol: 5 IK, 8 KK |
| İş Birimi incelemesi | gerekmiyor | Hesap kuralı değişmiyor |
| ◆ Onay 1 | tamam | 2026-12-04 "Onayla" |
| Tasarım | gerekmiyor | Mevcut bilgi mesajı deseni |
| Görev dağılımı | tamam | G-1 BE, G-2 FE; KK-9 (bulk-approve) eklendi |
| Geliştirme | tamam | BE: 16 test, tam tur 2754/0; FE: jest 6/6, lint/tip temiz |
| Test | tamam | 9/9 KK geçti (KK-1…4, 7, 8 canlı; KK-5, 6, 9 entegrasyon testi/kod) |
| İnceleme | tamam | Onaylandı: kritik/önemli 0, küçük 6 (B-1…B-6); merge: yalnız docs/README.md çakışır; ayrı iş adayları G-1…G-4 |
| ◆ Onay 2 | tamam | 2026-12-04 "Hepsini düzelt" + "Commit et" (push yok); B-1…B-6 düzeltildi; fable incelemesi: engel yok |
| Kapanış | tamam | BE 15c10d3a, FE 9060bd7a9; push/merge yok; ayrı iş adayları G-1…G-4 |
