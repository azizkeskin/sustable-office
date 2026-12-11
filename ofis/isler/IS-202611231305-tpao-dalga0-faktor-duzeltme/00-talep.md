# 00 — Talep: IS-202611231305 tpao-dalga0-faktor-duzeltme

- **Kaynak:** sohbet — şemsiye iş `IS-202611231152-tpao-geri-bildirim`'in Dalga 0'ı
- **Açılış tarihi:** 2026-11-23
- **Dal adı:** `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme`

## Ham talep
Kullanıcı (2026-11-23, şemsiye işin onay kapısı 1'inde): "Onayla, Dalga 0'ı aç".
Kapsam şemsiye işin onaylı analizindeki "Dalga 0 — Faktör düzeltmeleri, hatalar ve hızlı kazanımlar" tablosudur
(alt işler 0-a…0-i): `../IS-202611231152-tpao-geri-bildirim/01-analiz.md`. Kullanıcı kararları:
`../IS-202611231152-tpao-geri-bildirim/00-talep.md` (S-1…S-45, 3 tur).

## Triyaj kararı
- **İş türü:** özellik (içinde hatalar ve faktör/veri düzeltmeleri)
- **Yol:** tam akış — analiz ve İş Birimi incelemesi şemsiye işte yapıldı ve onaylandı; bu iş tasarımdan başlar.
- **Gerekçe:** emisyon faktörü ve hesap değişiyor (GHG Protokolü / IPCC), backend + carbon frontend etkileniyor.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — faktör verisi, yeniden hesaplama izi, `/emission/history/save` yetkisi
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: carbon)
- [ ] Admin paneli (`sustable-admin`) — yalnız yeniden hesaplama iş başlatma ekranı gerekiyorsa (0-i)
- [x] Excel / PDF / Word çıktısı — doğrulama Excel'inde yeniden hesaplama izi

## Kapsam dışı
- Dalga 1–3 (kırılımlı kayıt, taşımacılık, ısıl değer, NAICS, atık, geçmiş yıl).
- Diğer müşteriler için yeniden hesaplama/bilgilendirme (S-39), kilitli yıllar (S-38), geçmiş Excel kayıtları (S-45),
  ortaklık payı (S-43), platform geneli GWP 29,8 (S-37).
- 0-a TPAO dağıtımı: push/merge/dağıtım yalnız onay kapısı 2'de kullanıcı onayıyla; bu işte hazırlık yapılır.
- 0-h: TPAO'nun kaçak faktör kaynağı (S-30) gelmeden faktör değerleri değiştirilmez.

## Kullanıcı kararları (2026-11-23)
- **QA ortamı:** "Qa olarak sustable_prod üzerinde yap." → QA, backend'i `dev` profiliyle yerel `sustable_prod` kopyası
  üzerinde başlatabilir; V55–V57 ve veri migration'ları bu yerel DB'ye uygulanır (kullanıcı onaylı).
- **tpao dalı:** "Tpao dalına herhangi bir sey aktarma" → 0-a, G-8 ve G-14 bu işte yapılmaz; `tpao` dallarına hiçbir
  commit alınmaz. TPAO dağıtımı ayrıca kullanıcı isterse ele alınır.

- **Test yöntemi (2026-11-23):** Kullanıcı admin hesabını verdi (yalnız kullanıcı adı; parola sohbette yok). Kullanıcının
  sözü: "B ile devam edelim" → QA uygulamayı worktree'lerden `dev` profiliyle yerel `sustable_prod` üzerinde ayağa kaldırır
  (kullanıcının kendi sözü: "Qa olarak sustable_prod üzerinde yap."), ekran testlerini kullanıcı QA'nın kontrol listesiyle
  yapar, QA sonuçları rapora işler. İkinci şirket ve AUDITOR hesabı yok: KK-58 canlı 403 ve denetçi ekranı birim
  testleriyle sınırlı.

- **Test yöntemi değişikliği (2026-11-23):** Kullanıcı, testi QA'nın kendisinin yapmasını istedi ve admin hesabının
  parolasını sohbette verdi (dosyalara yazılmaz). QA, kontrol listesini yerel ortamda (localhost) tarayıcıyla koşar.

## Onay kapısı 2 (2026-11-23)
- Kullanıcının sözü: "Commit et (Önerilen)". Push ve merge yok.
- `sustable-backend` `c7b1fa39`, `sustable-frontend` `081bf5241` — dal `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme`.
- Merge öncesi açık: G-1 kullanım teyidi betiği TPAO ve ana canlıda çalıştırılıp flare kullanımı 0 doğrulanmalı (KK-148/149, B-1).

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | gerekmiyor | şemsiye işte onaylı |
| İş Birimi incelemesi | gerekmiyor | şemsiye işte yapıldı |
| ◆ Onay 1 | tamam | 2026-11-23 "Onayla, Dalga 0'ı aç" |
| Tasarım | tamam | E-1…E-5 + doğrulama Excel; 6 açık soru |
| Görev dağılımı | tamam | G-1…G-14; 8 uç, migration var |
| Geliştirme | tamam | G-1…G-7, G-9…G-13; G-8, G-14 kapsam dışı (kullanıcı kararı) |
| Test | tamam | tur 2: H-1…H-4 geçti; 22+2 kısmi+1 test edilemedi (veri yok), 0 kaldı |
| İnceleme | tamam | tur 3: kod onaylı; B-1 (G-1 teyidi) kullanıcıda; B-15 tpao out-of-order notu |
| ◆ Onay 2 | tamam | commit edildi (push/merge yok) |
| Kapanış | tamam | merge öncesi G-1 teyidi kullanıcıda |
