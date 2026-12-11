# 00 — Talep: IS-202612041519 bekleyen-onay-govde-ve-tur

- **Kaynak:** sohbet (IS-202612041225 incelemesi `07-inceleme.md` kapsam dışı gözlemleri G-2 ve G-3)
- **Açılış tarihi:** 2026-12-04
- **Dal adı:** `feature/IS-202612041519-bekleyen-onay-govde-ve-tur` (yerel `develmaster`'dan)
- **Worktree kodu:** `is-202612041519`

## Ham talep
> Ofis akışıyla (hata, hızlı yol; `/ofis` skill'i) `PendingEmissionApprovalService` içindeki iki önceden var olan
> sorunu ele al; dal yerel `develmaster`'dan.
> 1) G-2: Gövdesiz `POST /api/v1/pending-emission/{id}/approve` isteği `approveRequest.getApprovalReason()` (~443.
> satır) yüzünden NPE/500 veriyor. Beklenen: gövde isteğe bağlıysa null güvenli işlenmeli, değilse 400 doğrulama
> hatası.
> 2) G-3: `savePending` aynı tesis/kaynak/yıl için farklı türdeki (aylık↔yıllık) BEKLEYEN kaydı kullanıcıya
> bildirmeden REJECTED yapıyor. Davranışın bilinçli olup olmadığını İş Analisti/kullanıcıyla netleştir; korunacaksa
> yanıtta bildirilsin (IS-202612041225'teki `replacedEmissions` desenine bak), değilse kural düzeltilsin.
> Bitti sayılır: entegrasyon testleri, `docs/PENDING_EMISSION_APPROVAL_API.md` güncel, tam `mvn -o test` temiz,
> inceleme ve kullanıcı onayıyla commit.

## Triyaj kararı
- **İş türü:** hata
- **Yol:** hızlı yol (Direktör kısa analiz yazar; İş Birimi, UI/UX ve Proje Yöneticisi atlanır)
- **Gerekçe:** G-2 belgelenmiş sözleşmeye (gövde isteğe bağlı) aykırı bir NPE; G-3 hesap kuralını değil bekleyen
  kaydın yaşam döngüsünü ilgilendiriyor. G-3 kararı FE bildirimi gerektirirse iş tam akışa geçer.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — `PendingEmissionApprovalService`, `PendingCompanyEmissionRepository`
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [ ] Frontend (`sustable-frontend`, uygulama: carbon) — yalnız G-3 kararı "bildir" olursa
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı

## Kapsam dışı
- G-1 (aynı istekte yıllık + aylık → NPE): ayrı iş `IS-202612041518-yillik-aylik-ayni-istek`.
- G-4 (ay metni "03" / "3" biçim farkı).
- Onaylı kayıt tarafındaki değiştirme kuralı ve bildirimi (IS-202612041225).

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol: 4 IK, 6 KK; G-3 "Farklı türe dokunma", eski kayıt "CANCELLED" |
| İş Birimi incelemesi | gerekmiyor | Hesap kuralı değişmiyor |
| ◆ Onay 1 | tamam | 2026-12-04 "Onayla" |
| Tasarım | gerekmiyor | |
| Görev dağılımı | gerekmiyor | Hızlı yol, tek depo |
| Geliştirme | tamam | Tur 2: B-1 kararı "Eski kurala dön" (analiz rev. 2); B-3…B-7, T2-1, H-1…H-3; test 9/9, tam tur 2747/0 (Direktör, ön planda) |
| Test | tamam | Yalnız backend (ekran yok). Tur 2: KK-1…KK-5, KK-7 geçti (KK-6 kalktı); H-3'te list/my HTTP rol kontrolü testi yok (engel değil) |
| İnceleme | tamam | Tur 2 onaylandı: kritik/önemli 0; B-2 (1225/1518 ile merge çakışması) birleştirme notu `05-gelistirme-backend.md`'de |
| ◆ Onay 2 | tamam | 2026-12-04 "Commit et" (push yok) |
| Kapanış | tamam | BE 6e302cfb; push/merge yok. Birleştirme sırası önerisi 1225 → 1518 → bu dal (B-2). Kapsam dışı: emission_compare çift sayım şüphesi, "birlikte beklemez" için DB kısıtı yok |
