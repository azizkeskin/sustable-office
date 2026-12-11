# 00 — Talep: IS-202612041521 kat3-acik-konular

- **Kaynak:** sohbet (IS-202612032133 kapanışından devreden iki açık konu; başlatan oturumun görevi)
- **Açılış tarihi:** 2026-12-04
- **Dal adı:** `feature/IS-202612041521-kat3-acik-konular`
- **Taban dalı:** `feature/IS-202612032133-kategori3-tasima-parametreleri` (o iş henüz `develmaster`'da değil;
  BE d5bdb837, FE 802966fdd). Süren işle ilgili olduğu için dal kuralının istisnası uygulanır.
- **Worktree kodu:** `is-202612041521`

## Ham talep
> Ofis akışıyla (hızlı yol) IS-202612032133 kapanışında açık kalan iki küçük konuyu ele al.
> 1) carbon emisyon hesap ekranındaki alan çiplerinde sapma rengi: koşul `argNDeviationPercent != null` sapma 0
>    iken de renk/uyarı veriyor olabilir; gerçek davranışı doğrula ve yalnız anlamlı sapmada renklensin.
> 2) Toplu Excel uç noktasındaki rol kısıtı `hasAnyRole('ROLE_DATA_ENTRY_ORGANIZATION','ROLE_DATA_ENTRY_COMPANY')`:
>    şirket yöneticisi gibi rollerin erişememesi kasıtlı mı, `yetki-denetcisi` ile incele ve kuralı kullanıcıya
>    sorarak netleştir.
> Bitti sayılır: kural kararları kullanıcıdan alınmış, testler ve inceleme tamam, kullanıcı onayıyla commit.

## Triyaj kararı
- **İş türü:** hata (1) + küçük iş / karar (2)
- **Yol:** hızlı yol
- **Gerekçe:** (1) mevcut davranış tasarımdan (E-3: uyarı rengi yalnız eşik aşılınca) farklı, kapsam tek ekran.
  (2) yetki kuralı kullanıcı kararına bağlı; karar kısıtı korumaksa kod değişmez. Hesap ve standart etkisi yok.

## Etkilenen alanlar (ilk tahmin)
- [ ] Backend (`sustable-backend`) — yalnız (2) genişletme yönünde karar verilirse ya da (1) için alan bazlı bayrak seçilirse
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: carbon) — hesap sonucu tablosu alan çipleri
- [ ] Admin paneli (`sustable-admin`)
- [ ] Excel / PDF / Word çıktısı

## Kapsam dışı
- Sapma hesabının kendisi (yüzde formülü, eşik, normalizasyon) değişmez.
- O-1 (IS-202612032133'te ayrı iş önerilen konu).

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | Hızlı yol; 8 KK; yetki-denetcisi: bulk-excel kısıtı büyük ihtimalle kasıtlı (ea678db1) |
| İş Birimi incelemesi | gerekmiyor | Hesap/standart etkisi yok |
| ◆ Onay 1 | tamam | 2026-12-04: S-1 "Backend alan bayrağı (Önerilen)", S-2 "Olduğu gibi kalsın (Önerilen)" |
| Tasarım | gerekmiyor | Hızlı yol (E-3 kuralı geçerli) |
| Görev dağılımı | gerekmiyor | Hızlı yol; sözleşme `01-analiz.md` "API sözleşmesi" |
| Geliştirme | tamam | BE 4 kod + 2 test + 3 doküman (yama Direktör'ce uygulandı, kullanıcı onayıyla: hook alt ajanın worktree yazmasını engelledi); FE 1 dosya |
| Test | tamam | 8/8 KK geçti; BE 51 hedefli + 151 geniş test yeşil; canlı ekran: ortam engeli (:4204 başka oturumda), KK-1/2/6 test + kod okumasıyla |
| İnceleme | tamam | Onaylı (fable/high): kritik 0, önemli 0, küçük 6 isteğe bağlı; yetki bulgusu yok |
| ◆ Onay 2 | tamam | 2026-12-04 "Commit et (Önerilen)" (push yok); BE f1df3788, FE 30bff5d6d |
| Kapanış | tamam | Commit yapıldı, push/merge yok; dal IS-202612032133 dalının üstünde, birlikte merge edilmeli; küçük notlar B-1…B-6 `07-inceleme.md` (isteğe bağlı) |
