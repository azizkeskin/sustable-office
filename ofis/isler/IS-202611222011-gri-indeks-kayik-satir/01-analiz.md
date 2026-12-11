# 01 — Analiz: IS-202611222011 gri-indeks-kayik-satir

Yazan: IT Direktörü (hızlı yol kısa analizi) · Sürüm: taslak

## Amaç
ESG raporundan alınan GRI içerik indeksi Word çıktısında, bir alt kategoriye ait konu satırları yanlış ya da kayık
yazılıyor ve son konular atlanabiliyor. İndeks her konuyu bir kez ve doğru sırayla göstermelidir.

## Mevcut durum
`GriContentIndexUtils.createWord` → `addYeni(griTable, answers, sectorType)` her ESG kategorisi (ECONOMIC,
ENVIRONMENTAL, SOCIAL, ESG_SECTOR) için çağrılır. Metot cevaplardan `EsgQuestionCategory` listesini (cevap sırasıyla,
sıralanmadan) çıkarır, alt kategoriye göre gruplar (`details`), sonra `TOPIC_` ile başlayanları süzerek `items` listesini
kurar. Döngü `for (int i = 0; i < items.size(); i++)` ama öğe `details.get(i)` ile okunur (yaklaşık satır 218–223).
`details` içinde `TOPIC_` kategorileri `items`'tan önce ya da araya düştüğünde: (a) `TOPIC_` kategorisi satıra yazılır,
(b) gerçek kategoriler bir kaydırılır, (c) `details` sonundaki `items.size()` sonrası öğeler hiç yazılmaz.
Satır oluşturma (`i < items.size() - 1`) zaten `items` boyutuna göre; satır sayısı doğru, içerik yanlış.

## Kabul kriterleri
- **KK-1:** Bir alt kategorinin `details` listesinde `TOPIC_` ile başlayan kategoriler `items` öğelerinden önce ya da
  arada olduğunda, indeksin o bölümündeki konu satırları (sütun 1) tam olarak `items` öğelerinin metinleridir, `details`
  içindeki göreli sırayla.
- **KK-2:** Hiçbir `TOPIC_` kategorisi `addYeni` tarafından konu satırına yazılmaz.
- **KK-3:** `items` öğelerinin her biri bir kez yazılır; son öğe atlanmaz, tekrar eden satır olmaz; satır sayısı
  `items.size()` kadardır (`items` boşsa bugünkü davranış korunur: başlık satırı tek kalır).
- **KK-4:** `TOPIC_` kategorisi olmayan alt kategorilerde çıktı bugünküyle aynıdır (sektöre özel açıklama seçimi dahil).
- **KK-5:** Yukarıdaki durumu (`TOPIC_` önde/arada) üreten ve düzeltmeden önce kırılan bir regresyon birim testi
  eklenir; `sustable-backend` derlemesi ve ilgili testler geçer.

## Veri etkisi
- Tablo/alan değişikliği yok, migration yok, hesaplama etkisi yok. Yalnız Word çıktısının içeriği düzelir.

## Uç durumlar
- Alt kategoride yalnız `TOPIC_` kategorileri var (`items` boş).
- Tüm kategoriler `TOPIC_` değil (değişiklik öncesiyle aynı çıktı).
- Sektöre özel `additionalSectorInfo` olan kategori `TOPIC_`'ten sonra geliyor (doğru öğenin açıklaması seçilmeli).

## İş planı
1. Backend: döngü `items.get(i)` okusun (ya da eşdeğer, `items` üzerinde dönen yapı); regresyon testi.
2. QA: backend testleri (ekran yok).
3. Kod incelemesi.

## Açık sorular
- (yok)
