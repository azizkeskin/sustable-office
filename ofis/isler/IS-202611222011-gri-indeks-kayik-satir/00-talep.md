# 00 — Talep: IS-202611222011 gri-indeks-kayik-satir

- **Kaynak:** sohbet (pilot iş; Linear kaydı yok)
- **Açılış tarihi:** 2026-11-22
- **Dal adı:** `feature/IS-202611222011-gri-indeks-kayik-satir`

## Ham talep
GRI içerik indeksi Word çıktısında yanlış satırlar: `sustable-backend/src/main/java/io/sustable/api/util/GriContentIndexUtils.java` içindeki `addYeni` metodunda döngü süzülmüş `items` listesi (identifier'ı `TOPIC_` ile başlamayanlar) üzerinde dönüyor ama `details.get(i)` okuyor. `details` içinde `TOPIC_` ile başlayan kategoriler `items`'tan önce geldiğinde indekse yanlış ya da kayık kategoriler yazılır, son öğeler atlanır. Beklenen: indeks her `items` öğesini bir kez ve doğru sırayla yazmalı; regresyon testi eklenmeli.

## Triyaj kararı
- **İş türü:** hata
- **Yol:** hızlı yol
- **Gerekçe:** Tek depo, tek metot; beklenen davranış belli (her `items` öğesi bir kez, sırayla). İş kuralı ve GRI içerik tanımı değişmiyor, yalnız yazdırma hatası düzeltiliyor; İş Birimi incelemesi gerekmiyor.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`)
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [ ] Frontend (`sustable-frontend`, uygulama: carbon / esg / ems / bank / foundation / resources / core)
- [ ] Admin paneli (`sustable-admin`)
- [x] Excel / PDF / Word çıktısı (GRI içerik indeksi Word; düzen değişmiyor)

## Kapsam dışı
- Word düzeni, birleştirme (merge) mantığı, sektör açıklaması seçimi değişmez.
- `addOncelikliKonular` içindeki benzer `TOPIC_` atlama kalıbı (filtre yalnız `3_1`/`3_2` aldığı için bugün zararsız) bu işte ele alınmaz.
- Frontend ve diğer depolar.
- QA yalnız backend testleriyle sınırlı: ekran değişmiyor, değişiklik tek util metodunda (hızlı yol 4. madde).

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Direktör kısa analiz (hızlı yol) |
| İş Birimi incelemesi | gerekmiyor | hızlı yol, standart etkisi yok |
| ◆ Onay 1 | takıldı | 2026-11-22: kullanıcı onay kapısında "Durdur" seçti; geliştirmeye geçilmedi |
| Tasarım | gerekmiyor | düzen değişmiyor |
| Görev dağılımı | gerekmiyor | hızlı yol |
| Geliştirme | gerekmiyor | iş onay 1'de durduruldu |
| Test | gerekmiyor | iş onay 1'de durduruldu |
| İnceleme | gerekmiyor | iş onay 1'de durduruldu |
| ◆ Onay 2 | gerekmiyor | iş onay 1'de durduruldu |
| Kapanış | tamam | 2026-11-22: kullanıcı "İşi kapat" dedi; kod değişikliği yok |
