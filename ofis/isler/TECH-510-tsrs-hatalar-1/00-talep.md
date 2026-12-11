# 00 — Talep: TECH-510 TSRS Hatalar-1

- **Kaynak:** Linear `TECH-510` (Urgent, etiket: platform)
- **Açılış tarihi:** 2026-11-30
- **Dal adı:** `feature/TECH-510-tsrs-hatalar-1` (backend ve frontend)

## Ham talep
1. Metin yazdırma bölümünde başlıklandırma kullanımı seçili olmasına rağmen metin yazdırırken başlık eklemiyor.
2. Değer Zinciri ve Vade Tanımı tablosunu rapor bölümü ile eşlediğimizde ön izleme kısmı çalışmıyor.
3. Bölüm adı uzadıkça numara küçülüyor.

## Triyaj kararı
- **İş türü:** hata (3 madde)
- **Yol:** hızlı yol
- **Gerekçe:** Üç madde de kök nedeni koddan doğrulanmış hata; iş kuralı değişmiyor, yeni ekran yok.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — madde 1 ve 2
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: esg) — madde 3
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı (Word zaten doğru; dokunulmaz)

## Kapsam dışı
- Kullanılmayan `/tsrs/ai/company/title/save` + `TsrsAiOrchestrator` yolunun temizlenmesi.
- Word'deki değer zinciri/vade tablolarının ızgara (v2) yazıcısına taşınması.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol; KK listesi 01-analiz.md |
| İş Birimi incelemesi | gerekmiyor | Hata düzeltmesi |
| ◆ Onay 1 | tamam | 2026-11-30 kullanıcı onayı |
| Tasarım | gerekmiyor | |
| Görev dağılımı | gerekmiyor | BE ve FE bağımsız |
| Geliştirme | tamam | BE + FE, worktree TECH-510 |
| Test | tamam | 06-test-raporu.md; AI üretimi ekranda geçti, Word indirme denenmedi |
| İnceleme | tamam | 07-inceleme.md; bulgular işlendi |
| ◆ Onay 2 | tamam | 2026-11-30: BE 9082bb6c → test (e607aa6b), FE 326dccbcc → develop (ed5f3985e), dallar push edildi; 2026-12-02 yerel develmaster merge: BE 44113345, FE 079147192 (push edilmedi) |
| Kapanış | bekliyor | |

## Test ortamı merge notu (2026-11-30)
- Backend `test` merge'ünde iş dalları develmaster'daki `fff58220 fix(core): istemci hataları 400 (ERR600–ERR604)` commit'ini de taşıdı (kullanıcı onayıyla).
  Çakışmalar: `exception*.properties`, `AGENTS.md` iki taraf birleştirildi; `RestExceptionHandler` develmaster sürümü alındı, test'te kaldırılmış eski PCAF import işleyicisi çıkarıldı.
- `ExceptionConstantsConsistencyTest.codesAreUnique` test dalında zaten kırık: ERR361–ERR373 hem `ESG_TABLE_*` hem `UNCERTAINTY_*` sabitlerine bağlı (bu işten bağımsız). Diğer 407 ilgili test geçti; deploy hattı `-DskipTests`.
- `V54_3__tsrs_title_prompt_v2` test DB'de sıra dışı uygulanacak (`out-of-order=true`).
