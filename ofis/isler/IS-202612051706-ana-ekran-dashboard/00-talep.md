# 00 — Talep: IS-202612051706 Ana ekran (Dashboard) — Açılış Sayfası

- **Kaynak:** sohbet (ek: `kaynak/Açılış Sayfası.docx`, metin `kaynak/acilis-sayfasi.txt`, görseller `kaynak/image1..8`)
- **Açılış tarihi:** 2026-12-05
- **Dal adı:** `feature/dashboard` (mevcut dal; backend ve frontend'de aynı ad. Eski adı `water`, develmaster ile 2026-12-05'te birleştirildi.)
- **Worktree'ler:** `sustable-backend/.claude/worktrees/feature-dashboard`, `sustable-frontend/.claude/worktrees/feature-dashboard`

## Ham talep
`feature/dashboard` dalındaki genel Dashboard yapısını `Açılış Sayfası.docx` dokümanındaki 7 User Story'ye
göre güncelle:

1. Sustable Ana Ekran (üst bar, karşılama, yıl seçici, Detaylı Analiz butonu, Hızlı Erişim ≤6 ürün,
   Temel Göstergeler ≤4 KPI, Grafikler sınırsız + sürükle-bırak + boyutlandırma)
2. Panoyu Düzenle / Hızlı Erişim
3. Panoyu Düzenle / Göstergeler
4. Panoyu Düzenle / Grafikler
5. Detaylı Analiz
6. App Launcher / Ürün Seçimi (Engine, Navigator, Manager, Radar serileri)
7. Lokasyon Görünümü ve Kart Konumlandırma

Kısıtlar (kullanıcının isteminden):
- **Veri Girişçisi** rolünün tek birleşik menü yapısı ve yönlendirmesi bozulmayacak; ürünleri ayrı listeleyen
  yeni bileşenler bu rolde koşullu çalışacak.
- Tüm içerik kullanıcının seçili organizasyondaki yetkisiyle sınırlı. Holding kullanıcısı holding ile bağlı
  şirketler arasında geçebilir. Pano, grafik, kayıtlı filtre tercihleri **kullanıcı + organizasyon**,
  Lokasyon Görünümü ayrıca **+ lokasyon** bazında saklanır.
- Ayrıştırılmış su ayak izi modülü (Water Engine) tüm veri kaynaklarına bağlanır.
- MUI Minimal; kartlar gölgesiz, ince çerçeveli, yuvarlatılmış köşeli; tam responsive.

Görsel ile yazılı kabul kriteri çeliştiğinde **yazılı KK** esas alınır:
- Hızlı Erişim en fazla 6 ürün; "Tüm Ürünler" butonu ürün seçim panelini açar.
- Lokasyon Görünümü veri kartları adet sınırsız, ürünlerden otomatik beslenir, manuel veri girişi yok.
- Grafikler sekmesinde de alan görünürlüğü anahtarı bulunur.

İstenen çalışma sırası: mevcut kod analizi → mimari ve uygulama planı → onay → adım adım geliştirme.
Eksik backend uç noktası varsa varsayım yerine adapter/arayüz tanımlanıp açıkça belirtilir.

## Triyaj kararı
- **İş türü:** özellik
- **Yol:** tam akış
- **Gerekçe:** 7 User Story, yeni ekranlar, yeni tercih saklama ve medya yükleme altyapısı; backend ve frontend birlikte.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`)
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: foundation / core, ortak `libs`)
- [ ] Admin paneli (`sustable-admin`)
- [x] Excel / PDF / Word çıktısı (Detaylı Analiz dışa aktarma)

## Kapsam dışı
- "Tümünü Yönet" bağlantısı ve ürün yönetimi ekranı (kullanıcı kararı 2026-12-05).
- Energy Manager: lisans modülü olmadığı için gizli kalır.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | 01-analiz.md: 72 KK (KK-59 kaldırıldı), teknik plan, 4 faz |
| İş Birimi incelemesi | gerekmiyor | UI/pano işi; standart hesabı değişmiyor |
| ◆ Onay 1 | tamam | 2026-12-05 kullanıcı onayı; tüm fazlar feature/dashboard dalında |
| Tasarım | gerekmiyor | Dokümandaki ekran görselleri tasarım kaynağı |
| Görev dağılımı | tamam | 04: Faz 1, 2a, 2b, 3 ve 4 sözleşmeleri onaylı (Fable incelemeleri işlendi) |
| Geliştirme | tamam | Faz 1, 2a, 2b, 3, 4 tamam (05) |
| Test | tamam | Faz 1, 2a, 2b, 3, 4 yerel e2e geçti (06; KK-51 indirme ve KK-73 girişçi 2026-12-06) |
| İnceleme | tamam | Faz 1–4: Fable + yetki-denetcisi, bulgular düzeltildi (07); 4'te D3–D5 küçük bulgular sonraki tura |
| ◆ Onay 2 | tamam | Faz 1–4 commit edildi (4: BE ff459ba3 + ders f2251a45, FE d3fe7e712; kullanıcı onayı 2026-12-06 "kalan fazları onay beklemeden tamamla"); 2026-12-06 kullanıcı isteğiyle BE `test` (1f5de9ee) ve FE `develop` (5cff11114) birleştirilip push edildi; develmaster bekliyor |
| Kapanış | tamam | 2026-12-06: yerel sunucular durduruldu; ders `sustable-backend/tasks/lessons.md`; açık: push/merge, D3–D5 küçük bulgular, mobilde tesis seçici |
