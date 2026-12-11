# 00 — Talep: IS-202612032133 kategori3-tasima-parametreleri

- **Kaynak:** sohbet
- **Açılış tarihi:** 2026-12-03
- **Dal adı:** `feature/IS-202612032133-kategori3-tasima-parametreleri`
- **Worktree kodu:** `is-202612032133`

## Ham talep
> Aşağıdaki kategorilerde bulunan DEFRA’ya ait emisyon parametrelerinin kopyalanması gerekmektedir. 3.1 ve 3.2 de ton x km alınan değerler ayrı ayrı alınacaktır. 3.3.’de mevcut faaliyet verisi alınıp parametre sayıları eklenecektir.
>
> Kategori 3.1 – Yukarı Yönlü Taşımacılık ve Dağıtım
>
> * Mevcut sistemde ton-kilometre (ton-km) değeri tek bir toplam değer olarak girilebilmektedir. Bunun yerine, Excel şablonunda olduğu gibi her bir taşıma faaliyetine ilişkin ton-km değerinin ayrı ayrı girilebilmesine olanak sağlanması gerekmektedir.
> * Ton ve km ayrı ayrı olarak alınabilir, geliştirme yapılacaktır.
>
> Kategori 3.2 – Aşağı Yönlü Taşımacılık ve Dağıtım
>
> * Mevcut sistemde taşımacılık ve dağıtım faaliyetlerine ilişkin mesafe bilgileri yalnızca toplam ton-kilometre (ton-km) değeri üzerinden girilebilmektedir. Her bir taşıma işlemine ait ton-km değerinin ayrı ayrı girilebilmesine olanak sağlanması gerekmektedir.
> * Ton ve km ayrı ayrı olarak alınabilir, geliştirme yapılacaktır.
>
> Kategori 3.3 – Personel İşe Gidiş Gelişleri
>
> * Personel işe gidiş gelişlerinden kaynaklanan emisyonların hesaplanmasında, gün sayısı, güzergâh ve vardiya bilgilerinin girilebileceği alanlar bulunmamaktadır. Hesaplamaların daha doğru ve gerçekleştirilen faaliyetleri temsil edecek şekilde yapılabilmesi amacıyla söz konusu bilgilerin sisteme eklenmesi gerekmektedir.
> * 3.3’deki “Otobüs” kategorisindeki “Otobüs (Genel)” emisyon faktörünün bir kopyası alınarak “Otobüs (Genel)” yerien “Otobüs (Servis)” olarak isimlendirilecektir.
> * “Yolcu x km” yerine de “Vardiya Sayıları,Sefer(Km),Servise Binen Kişi Sayısı,Çalışma Günü” parametreleri alınacaktır.

## Triyaj kararı
- **İş türü:** özellik
- **Yol:** tam akış
- **Gerekçe:** Yeni faaliyet verisi girişi (ton ve km ayrı; servis için vardiya/sefer/kişi/gün parametreleri),
  yeni emisyon faktörü kopyası ("Otobüs (Servis)") ve emisyon hesabına etki var. Backend (faktör/parametre verisi,
  hesaplama) ve frontend (carbon giriş ekranı, Excel şablonu) birlikte etkileniyor. Hesap etkisi olduğu için
  İş Birimi dahil (ISO 14064-1 Kategori 3, GHG Protokolü Kapsam 3 Kat. 4/9/7).

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — emisyon faktörü/birim referans verisi (Flyway), hesaplama, Excel import
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: carbon) — faaliyet verisi giriş formu
- [ ] Admin paneli (`sustable-admin`)
- [x] Excel / PDF / Word çıktısı — Excel toplu giriş şablonu; ISO 14064 raporunda faaliyet verisi gösterimi (analiz karar verir)

## Kapsam dışı
- 3.1, 3.2 ve 3.3 dışındaki kategoriler.
- DEFRA dışındaki kaynaklara ait faktörler (talep yalnız DEFRA parametrelerinden söz ediyor; analiz netleştirir).
- Faktör değerlerinin güncellenmesi (yalnız kopya/yeni giriş biçimi; değerler aynı kalır).

## Onay kapısı 1 kararları (2026-12-03)
- **Onay:** Kullanıcının sözü: "Onayla" (2. tur).
- **1. tur:** S-2 = (a) yalnız Excel; S-3 = (a) gidiş-dönüş km; S-5 = (a) ayırt edici ad. Kullanıcı kopya kaynağı olarak
  şu CSV'leri verdi (`sustable-backend/src/main/resources/data/corporateEmissionData/indirectEmissions/transportationEmissions/`):
  3.1 `upstreamTransportation/defra_2025_yeni.csv` + `wttdefra_2025.csv`; 3.2 `downstreamTransportation/defra_2025_yeni.csv` +
  `wttdefra_2025.csv`; 3.3 `employeeCommutingTransportation/defra_2025_yeni.csv` + `wtt_defra_2024.csv`.
- **2. tur:** DEFRA 2026 değerleri (commit `95985d52`) üretimde yüklü: "Evet, üretimde yüklü". S-12 = kopyalar CSV
  değerlerini taşır. S-13: "Sadece 2025 ve sonrasını ekle. Sistem her zaman en son kaydı kullanması doğrudur."
  S-1, S-9, S-10, S-11 = önerilen (a) seçenekleri.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Onaylı: 48 IK, 37 KK, açık soru yok |
| İş Birimi incelemesi | tamam | 7 D, 9 Ö |
| ◆ Onay 1 | tamam | 2026-12-03 onaylandı (2. tur): "Onayla"; S-12 CSV değerleri, S-13 yalnız 2025+ |
| Tasarım | tamam | E-1…E-5, X-1…X-3; UX-1/2 PY, UX-3/4/5 İA |
| Görev dağılımı | tamam | 9 görev (BE G-1…G-5, FE G-6…G-9), sahipsiz KK yok |
| Geliştirme | tamam | BE 33 dosya, 2778 test geçti; FE 15 dosya, lint/tip temiz; sapma ERR605→ERR572 (PY güncelliyor) |
| Test | tamam | Tur 3: 39/39 KK geçti (canlı + entegrasyon testi); H-1 kapandı; tam tur worktree'de 2792/0 |
| İnceleme | tamam | Son kontrol onaylı; B-1…B-9, YB-1…YB-3, IDOR kapandı; hata kodları ERR577–579 (test/pcaf çakışması); SK-2/SK-3 BE'de |
| ◆ Onay 2 | tamam | 2026-12-04 "Commit et" (push yok); B-5…B-9 ve SK-2/3 düzeltildi; BE d5bdb837, FE 802966fdd |
| Kapanış | tamam | Commit yapıldı, push/merge yok; açık: O-1 (ayrı iş önerildi), alan çipleri sapma rengi, bulk-excel rol kısıtı |
