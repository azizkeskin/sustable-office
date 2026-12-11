# 00 — Talep: TECH-513 vakifbank-gelistirmeler-2

- **Kaynak:** Linear `TECH-513` "Vakıfbank Geliştirmeler-2" (Urgent, proje ESG, açan: Kübra Durapli, 2026-11-26)
- **Açılış tarihi:** 2026-11-26
- **Dal adı:** `feature/TECH-513-vakifbank-gelistirmeler-2` (genel kalemler, `develmaster` tabanlı). Yalnız
  `vakifbank` dalında bulunan e-posta şablonları için ikinci dal önerisi: `01-analiz.md` §Dal stratejisi.

## Ham talep
Linear açıklaması (görseller hariç, değiştirilmeden; 10. madde issue'da yok):

1- Metin yazdırma bölümü biraz yavaş çalışıyor. Bunu hızlandırmak için bir geliştirme yapılabilir mi? (Birkaç dakikayı geçti.)
   [Görsel: app.sustable.com/esg/com/3/ai/efr — "Rapor Hakkında" bölümü, Sustable AI butonu]

2- Taslak metinleri birleştirme bölümü, metinleri çok fazla değiştirmeden birleştiriyor. (Bu ileride bilgi tekrarına yol açar mı?)
   [Görsel: "deneme taslak" alt başlığı, "Taslakları birleştir" butonu]

3- "GRI Ek Sorular" alanına eklenen tablo oluşturma özelliğinin, "Rapor Bölümleri" altındaki metin ile veri gönderimi bölümüne de entegre edilmesini rica ederiz. İlgili güncelleme için örnek görselleri aşağıda bulabilirsiniz. (Paydaşlara iletilen rapor bölümüne basit tablo oluşturma eklenebilir mi?)
   [Görseller: GRI Ek Sorular editöründe tablo ikonu var; Rapor Bölümleri 6.1 "Metin" editöründe yok]

4- Yetkililere iletilen e-postalarda yer alan "Müdürümüz" ifadesinin "Yöneticimiz" şeklinde güncellenmesini rica ederiz.

5- Yetkililerin de sistem üzerinden gerekli değişiklikleri yapabilmeleri adına, yetkililere gönderilen e-postalara sisteme erişim butonunun eklenmesi gerekmektedir.

6- Veri girişleri tamamlanmadan rapor iletilmeye çalışıldığında, eksik veya kaydedilmemiş verilerin ilgili başlıklarıyla birlikte gösterildiği bir uyarı penceresinin görüntülenmesini rica ederiz. (Zorunlu sorularda çıkıyor, opsiyonellerde de çıkmasını istiyorlar.)

7- Birimlere gönderilen veri toplama ve hatırlatma e-postalarında aşağıdaki iletişim bilgilerimizin yer almasını rica ederiz:
   1. Elif Güner – Elif.GUNER@vakifbank.com.tr
   2. Hatice Kübra Tekatlı - HaticeKubra.TEKATLI@vakifbank.com.tr
   3. Kaan Efe Kara - KaanEfe.KARA@vakifbank.com.tr

8- Birimlere iletilen veri toplama ve hatırlatma e-postalarının "Yüksek Öncelikli" olarak işaretlenmesini ve renkli görünümle gönderilmesini rica ederiz.

9- Yapay zeka modülünün, girdi olarak sağlanan tüm verileri hala eksiksiz biçimde metne aktarmadığı gözlemlenmiştir. Konunun incelenerek giderilmesini rica ederiz. (Örneğin bir cevapta "ERTA" kelimesi yazmasına rağmen metin yazdırırken eklememiş.)

11- Birimler tarafından iletilen veriler üzerinde tarafımızca değişiklik yapılması durumunda, "Paydaşlar" ekranı üzerinden birimlerin ilk gönderdiği orijinal verilere erişim sağlanıp sağlanamadığı konusunda bilgi paylaşmanızı rica ederiz.

## Triyaj kararı
- **İş türü:** özellik (şemsiye; içinde hata niteliğinde kalemler var: 9, kısmen 2)
- **Yol:** tam akış; kalemler iki faza bölünür (`01-analiz.md` §Plan)
- **Gerekçe:** Dört kod yeri (backend, frontend, sustable-ai, `vakifbank` müşteri dalı), AI istem/çıktı
  davranışı, paydaş formunda yeni davranış ve veri saklama (11) kararları var.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`) — EFR istemleri, paydaş e-postaları, (11) gönderim kopyası
- [ ] Medya sunucusu (`media-sustable`)
- [x] AI servisi (`sustable-ai`) — 1: çıktı sınırı, log seviyesi, ölçüm
- [x] Frontend (`sustable-frontend`, uygulama: esg) — 3: bölüm editörü, 6: gönderim diyaloğu, (11) görünüm
- [ ] Admin paneli (`sustable-admin`)
- [x] Excel / PDF / Word çıktısı — 3: bölümdeki tablonun Word'e basılması (mevcut yol destekliyor, doğrulanacak)

## Kapsam dışı
- 1'de Gemini/SaaS'a özgü hızlandırma (kullanıcı kararı: yalnız banka).
- TSRS'ye özel bir istek yok; TSRS ikizleri yalnız ortak koddan geçtiği ölçüde değişir.
- Şirket tarafı EFR kart editörünün (Quill) TipTap'e taşınması (3'te yalnız paydaş portalı; karar bekliyor).
- 10. madde issue'da yok.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Direktör ön analizi; kullanıcı kararları §Kararlar; 8 "renkli" ve 10. madde bankada açık |
| İş Birimi incelemesi | gerekmiyor | Kullanıcı analizi doğrudan onayladı; istem değişiklikleri incelemede ayrıca bakılır |
| ◆ Onay 1 | tamam | 2026-11-26, kullanıcı: "Onayla, başla" (Faz 0 + Faz 1) |
| Tasarım | tamam | `03-tasarim.md` (Faz 2: 11, 3, 5) |
| Görev dağılımı | tamam | `04-gorev-dagilimi.md` (Faz 1 G-1…G-6; Faz 2 G-7…G-13) |
| Geliştirme | tamam | Faz 2: G-7, G-8, G-9, G-11, G-12, G-13 (G-10 "düşüyor" → G-13 yapıldı); yetki denetimi G-12 küçükler düzeltildi |
| Test | tamam | Faz 2: KK-6/7/8, KK-15/16, G-13 (ESG) tarayıcıda; KK-14 testle (71/0); H-2 + G-5 düzeltiliyor; TSRS EFR kartı veri yok |
| İnceleme | tamam | Faz 2: yetki denetimi G-11/G-12 temiz (küçükler düzeltildi); Fable P-1…P-5, P-7, P-8 düzeltildi; P-6, P-9 bilinen sınır |
| ◆ Onay 2 | tamam | Kullanıcı: "Önce QA, sonra commit". Commit'ler: BE 7e325fa7, BE-MAIL da1224ee, AI 8766a2d, FE a19c30438; push yok; Faz 2 (kullanıcı: "Commit et"): BE ceb5a3ee, BE-MAIL e393a990, FE 7422c91f5 |
| Kapanış | sürüyor | Yerel merge tamam (2026-11-26), push yok. Geri bildirim turu (2026-11-27, Linear yorumu): madde 2-3 tablo koruma ve 6 gönderim penceresi düzeltildi; Fable R-1…R-10 (R-5 bilinçli, R-7 ertelendi), QA geçti (H-3 düzeltildi, TSRS seçmeli test edilemedi); commit: BE 4a368f70, FE d3ed7fa39 ; yerel merge (2026-11-27): BE develmaster e220085d, prod aafb0c42, vakifbank a1dc0186 (tam tur 2849/0); FE develmaster eab53217f, main 351db9cec, vakifbank 1f4c57f31 (esg 1735/1735). Push yok. 5 ve 8 yalnız `vakifbank` dalında (test ortamında yok). Geri bildirime Linear cevabı yazıldı (2026-11-27). FE develmaster → develop birleşip push edildi (2504a505b). Geri bildirim turu 2 (2026-11-27, Kübra: madde 6 kısmi kayıt yapılamıyor): kullanıcı kararıyla zorunlu soruda kısmi kayıt serbest (BE+FE, ESG+TSRS), boş satır yazılmaz; Fable tur 2 onay (R2-1/5/6/9 düzeltildi); BE 998/0, FE esg 1738/1738; commit: BE 97169cc4, FE 36113a111; yerel merge: BE develmaster 47f186f3, prod c6a1ccd1, vakifbank 21fa9d4b (paydaş turu 1104/0); FE develmaster 7ff45adfa, main e955e21a2, vakifbank ba06ee615 (esg 1748/1748). Test ortamı (2026-11-30): iş dalı BE test 87dc648d (paydaş turu 998/0), FE develop ad64184db (esg 1738/1738) olarak birleşip push edildi. develmaster push edildi (2026-11-30): BE 47f186f3, FE 7ff45adfa (AI master zaten origin'de). TECH-513 iş dalları (BE/FE/AI, BE mail dalı) ve worktree'leri silindi. prod/main/vakifbank push edilmedi. Açık: BE test dalı ve diğer pushlar, 8b, banka soruları |
