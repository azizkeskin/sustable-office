# 00 — Talep: TECH-514 TSRS Hatalar-2 (ölçüm metriği sınırı)

- **Kaynak:** Linear `TECH-514` (Urgent, etiketler: platform, Improvement; proje: ESG)
- **Açılış tarihi:** 2026-11-30
- **Dal adı:** `feature/TECH-514-tsrs-metrik-siniri` (backend ve frontend)

## Ham talep
1. Risk ve fırsatlar bölümünde ölçüm metriği sadece 5 tane eklenebiliyor. Sayısını artırabilir miyiz?

## Triyaj kararı
- **İş türü:** küçük iş (iyileştirme)
- **Yol:** hızlı yol
- **Gerekçe:** Veri modeli sınırsız; sınır yalnız FE sabiti, BE doğrulaması ve AI istemi metninde.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`)
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: esg)
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı (Word döngüsü zaten sınırsız)

## Kapsam dışı
- Metrik değerlerinin birim/format değişikliği.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol; KK listesi 01-analiz.md |
| İş Birimi incelemesi | gerekmiyor | |
| ◆ Onay 1 | tamam | 2026-11-30 kullanıcı onayı, N = 20 |
| Tasarım | gerekmiyor | Ekle/sil satırı mevcut desenle |
| Görev dağılımı | gerekmiyor | |
| Geliştirme | tamam | BE + FE, worktree TECH-514 |
| Test | tamam | 06-test-raporu.md; AI üretimi ve Word indirme denenmedi |
| İnceleme | tamam | 07-inceleme.md; bulgular işlendi |
| ◆ Onay 2 | tamam | 2026-11-30: BE ab0df633 → test (e607aa6b), FE c7de2aff6 → develop (ed5f3985e), dallar push edildi; 2026-12-02 yerel develmaster merge: BE ac04aab6, FE 1e1bb1636 (push edilmedi) |
| Kapanış | bekliyor | |

## Test ortamı merge notu (2026-11-30)
- Backend `test` merge'ünde iş dalları develmaster'daki `fff58220 fix(core): istemci hataları 400 (ERR600–ERR604)` commit'ini de taşıdı (kullanıcı onayıyla).
  Çakışmalar: `exception*.properties`, `AGENTS.md` iki taraf birleştirildi; `RestExceptionHandler` develmaster sürümü alındı, test'te kaldırılmış eski PCAF import işleyicisi çıkarıldı.
- `ExceptionConstantsConsistencyTest.codesAreUnique` test dalında zaten kırık: ERR361–ERR373 hem `ESG_TABLE_*` hem `UNCERTAINTY_*` sabitlerine bağlı (bu işten bağımsız). Diğer 407 ilgili test geçti; deploy hattı `-DskipTests`.
- `V54_3__tsrs_title_prompt_v2` test DB'de sıra dışı uygulanacak (`out-of-order=true`).
