# 00 — Talep: IS-202611231152 tpao-geri-bildirim

- **Kaynak:** sohbet (TPAO'dan gelen e-posta + ekli Word dosyası "TPAO Sustable Notlar.docx")
- **Açılış tarihi:** 2026-11-23
- **Dal adı:** `feature/IS-202611231152-tpao-geri-bildirim` (şemsiye iş; alt işlere bölünürse her alt iş kendi dalını alır)

## Ham talep

Kullanıcı: "TPAO tarafından ekteki word dosyası ile birlikte aşağıdaki mail geldi. Bunu incele ve gerekli planları çıkar."

### E-posta (değiştirilmeden)
> Ahsen Hanım merhaba,
> İlgili toplantımıza istinaden hazırladığımız ve platform ile ilgili geri bildirimleri içeren dosyalar ekte yer almaktadır.
> Platformla ilgili yaptığımız geri bildirimler, upstream petrol ve doğalgaz sektöründe faaliyet gösteren Ortaklığımızın son 5 sene içindeki sera gazı emisyon raporlama süreçleriyle oluşan bilgi birikimi ve doğrulama süreçlerinde akredite doğrulayıcı kuruluşlardan alınan geri bildirimlere dayananarak oluşturulan sisteme dayanmaktadır.
> Sustable  kullanmayı istemekteki amacımız yoğun excel tablolarında zorlaşan data konsolidasyonunu sağlamak, toplanan verileri ilgili şablonlar aracılığıyla direkt olarak platforma aktarabilmek ve bu sayede hesaplamalarda insan hatasıyla oluşabilecek hataları gidermek, ve ayrıca geçmiş yıllara eit emisyonları anlık olarak görüp karşılaştırma yapabileceğimiz halde elimizin altında olmasını sağlamaktı. Şu aşamada genel olarak platformun istediğimiz detayda data girişine izin vermediğini ve mevcut şablonların sadece tek bir data girişine izin vermesi nedeniyle excel ile çalışmaya kıyasla çok hantal kaldığını farketmiş bulunuyoruz.
> Konuyla ilgilil geri dönüşlerinizi bekler, iyi çalışmalar dilerim.

### Word eki
Metnin tamamı (değiştirilmeden çıkarılmış hâli): [`ek-tpao-notlar.txt`](ek-tpao-notlar.txt). Başlıklar:

| # | Kategori | Talep özeti |
|---|---|---|
| T-1 | 1.1 Sabit yanma | Doğal gaz için kullanıcı girişli üst ısıl değer alanı |
| T-2 | 1.1 Sabit yanma | Motorin altında Excel şablonuyla çok kuyulu yükleme; kuyu adıyla ayrı görüntüleme |
| T-3 | 1.1 Flare | Flare emisyonu için veri giriş alanları (ham petrol ve doğal gaz faaliyetleri) |
| T-4 | 1.4 Kaçak emisyonlar | Aynı gaz türü altında Excel ile çok kayıt; her kayıt ayrı (envanter doğrulaması için) |
| T-5 | 1.4.2 Kaçak emisyonlar (petrol sektörü) | Demoda gösterilen ekranlar mevcut arayüzde yok; erişilebilir hâle getirilmeli |
| T-6 | 3.1 Yukarı yönlü taşımacılık | Ulaşım/taşıt/doluluk seçiminden sonra Excel ile çok kayıt; gemi/kara/hava bağımsız; sefer bazında ton-km |
| T-7 | 3.2 Aşağı yönlü taşımacılık | Sefer bazında ton-km; litre→ton dönüşümü; faaliyetler bağımsız hesap |
| T-8 | 3.3 Personel işe gidiş geliş | Gün sayısı, güzergâh, vardiya alanları |
| T-9 | 3.5 İş seyahatleri | Aktarmalı uçuş kırılımları; Excel ile çok kayıt; doğrudan km girişi |
| T-10 | 3.5 Konaklama | Kayıtları tüm bölgelere kopyalama, kopyayı düzenleme, güncelleme |
| T-11 | 4.1 / 4.2 / 4.5 | Hazır faaliyet/ürün kodlarını (ör. 325998) doğrudan kategori olarak seçip hesaplamada kullanma |
| T-12 | 4.3 Operasyon atıkları | Sondaj atığı, tank dibi çamuru gibi atık türleri |
| T-13 | 5.1 Satın alınan ürünlerin işlenmesi | Ham petrolü varil (bbl) ile girme; CO₂e otomatik hesaplanmıyor (hata) |
| T-14 | Karşılaştırma | Geçmiş yılların Kapsam 1/2/3 toplamlarını doğrudan girip karşılaştırma |

## Triyaj kararı
- **İş türü:** özellik (içinde hata niteliğinde kalemler var: T-5, T-13'ün CO₂e kısmı)
- **Yol:** tam akış
- **Gerekçe:** Birden çok emisyon kategorisinde hesaplama ve veri modeli değişiyor (GHG Protokolü / ISO 14064 etkisi),
  ortak bir "şablonla çok kayıt yükleme" ihtiyacı var, birden çok depo etkileniyor. Kullanıcı bu aşamada **plan**
  istiyor: bu iş önce analiz + İş Birimi incelemesi + onay kapısı 1'e kadar yürür; analiz kalemleri alt işlere
  (önceliklendirilmiş dalgalar) bölmeyi önerecek. Geliştirme alt işler üzerinden açılır.

## Etkilenen alanlar (ilk tahmin)
- [x] Backend (`sustable-backend`)
- [ ] Medya sunucusu (`media-sustable`)
- [ ] AI servisi (`sustable-ai`)
- [x] Frontend (`sustable-frontend`, uygulama: carbon)
- [x] Admin paneli (`sustable-admin`) — emisyon faktörü / atık türü / faaliyet kodu tanımları admin'deyse
- [x] Excel / PDF / Word çıktısı — Excel yükleme şablonları

## Kapsam dışı
- TPAO'ya gönderilecek yanıt e-postasının yazımı (istenirse ayrıca hazırlanır).
- Bu klasörde doğrudan geliştirme: onaydan sonra alt işlere bölünür.

## Onay kapısı 1 — kullanıcı yanıtları (2026-11-23)
- **Onay:** verilmedi. Kullanıcının sözü: "Analizi göremediğim için şuan bir geliştirme yapma. Analizi gördükten sonra başlayabilirsin."
  Kullanıcı `01-analiz.md`'yi okuyacak; geliştirme başlamaz.
- **S-1 (yeniden yükleme):** "Aynı excel içinde aynı kaynak ,tesis ve dönem varsa bunların toplamı faaliyet verisi olarak kabul edilip tek bir kayıt girilmesi gerekir."
  → Analizdeki Y-1 (kalem bazlı, toplamayan yükleme; IK-1…17) ve TPAO'nun T-2/T-4 talebiyle çelişebilir; kullanıcıyla netleştirilecek, sonra İş Analisti işleyecek.
  → **Netleşme (2026-11-23):** "Toplam tek kayıt olarak saklanırken kuyu/ekipman satırları da ayrıca görünsün mü?" sorusuna
  kullanıcı yanıtı: "Evet, kırılım da kalsın". Yani faaliyet verisi kaynak-tesis-dönem toplamı olarak tek kayıttır; Excel
  satırları (kuyu, ekipman vb.) bu kaydın kırılımı olarak saklanır ve görüntülenir.
- **S-42 (TPAO dağıtımı):** "Birlikte" — faktör düzeltmeleriyle birlikte dağıtılır.
- **S-37 (GWP 29,8):** "Sadece TPAO için uygulansın sistemde zaten buna benzer bir yapı bulunmaktadır." → platform geneli ayrı iş açılmaz.

## Kullanıcı kararları — 2. tur (2026-11-23)
Kullanıcının sözleri, değiştirilmeden:
- **S-44:** "eğer aynı kaynak,tesis ve dönem için tekrar yükleme yaparsa eski kayıt soft-delete şeklinde silinecektir."
- **S-45:** "geçmişteki kayıtlara dokunma."
- **S-3:** "Onerin geçerlidir." (onay toplu, dönem bazında)
- **S-4:** "Dönemi başına kanıt girmesi yeterli."
- **S-9:** "Tüm müşteriler görebilir."
- **S-20:** "TPAO ortamı şuan için geliştirme aşamasında. 1-2 haftada bir güncelleme geçilmektedir."
- **S-38:** "Kilitli yıllaradaki hatalı kayıtlar için bir işlem yapma."
- **S-39:** "buradaki D-1/D-2 hatayı daha net açıkla. Tam anlaşılmadı." → açık; Direktör açıklayacak.
- **S-40:** "Yeni tanımda kapat, mevcut kayıtları koru"
- **S-41:** "Elle girilen baz yıl geçmiş değerler CDP'de çıkmasın."
- **S-43:** "Bunu daha detaylı anlat." → açık; Direktör açıklayacak.

## Kullanıcı kararları — 3. tur (2026-11-23)
- **S-39:** "S-39 yapma bu veri henüz sistemde kimse tarafından hesaplanması." → Diğer müşteriler için yeniden
  hesaplama ve bilgilendirme yapılmaz; flare faktörleri henüz hiçbir müşteride kullanılmadı.
- **S-43:** "S-43 için şuan ortalık payını yapma TPAO'dan geri dönüş gelirse tekrar yeni bir iş açılır." → Ortaklık
  payı bu işin kapsamı dışında; TPAO'ya soru olarak gider, olumlu yanıt gelirse yeni iş açılır.

## Onay kapısı 1 — karar (2026-11-23)
- Kullanıcının sözü: "Onayla, Dalga 0'ı aç". `01-analiz.md` sürümü `onaylı`.
- Şemsiye iş; geliştirme dalga bazlı alt işlerde yürür. Tasarım, görev dağılımı, geliştirme, test, inceleme ve onay 2
  alt işlerde yapılır. Şemsiye iş, son dalga kapandığında kapanır.

## Akış durumu
Durum değerleri yalnız şunlardır: `bekliyor` · `sürüyor` · `tamam` · `gerekmiyor` · `takıldı`.
Ofis panosu (`ofis/pano/`) bu tabloyu okur; başka değer yazma.

| Adım | Durum | Not |
|---|---|---|
| Analiz | tamam | kullanıcı kararları işlendi (3. tur); 161 IK, 149 KK, 4 dalga |
| İş Birimi incelemesi | tamam | 15 D-n (hepsi işlendi), 11 Ö-n |
| ◆ Onay 1 | tamam | 2026-11-23 "Onayla, Dalga 0'ı aç" |
| Tasarım | gerekmiyor | alt işlerde (dalga bazlı) |
| Görev dağılımı | gerekmiyor | alt işlerde (dalga bazlı) |
| Geliştirme | sürüyor | Dalga 0 alt işi açıldı |
| Test | gerekmiyor | alt işlerde |
| İnceleme | gerekmiyor | alt işlerde |
| ◆ Onay 2 | gerekmiyor | alt işlerde |
| Kapanış | bekliyor | son dalga kapanınca |
