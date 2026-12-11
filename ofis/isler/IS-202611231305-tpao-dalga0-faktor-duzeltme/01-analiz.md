# 01 — Analiz: IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: Direktör (şemsiye analize yönlendirme) · Sürüm: onaylı

Bu işin analizi şemsiye işin onaylı analizidir: `../IS-202611231152-tpao-geri-bildirim/01-analiz.md`.
KK ve IK numaraları oradan gelir ve bağlayıcıdır; burada yeni numara üretilmez.

## Kapsam: Dalga 0 alt işleri ve KK'ler

| Alt iş | KK |
|---|---|
| 0-a TPAO ortamını güncelle (`3ed7da0a` ve sonrası; dağıtım onay kapısı 2'de) | KK-29, KK-147 |
| 0-b Kaçak emisyon etiketleri | KK-31 |
| 0-c 5.1 ham petrol (bbl, 470 faktörü, 4.1 kaydı, S-40) | KK-50, KK-51, KK-52, KK-76, KK-77, KK-79, KK-144 |
| 0-d Flare Tier 1 düzeltmesi (D-1, D-2) | KK-26, KK-27, KK-28, KK-65, KK-66, KK-75 |
| 0-e `/emission/history/save` şirket erişim denetimi | KK-58 |
| 0-f Frontend argüman zorunluluğu | KK-51 |
| 0-g Hacim bazlı flare (D-3 yöntem 1) | KK-67, KK-68, KK-71, KK-72 |
| 0-h Petrol sektörü kaçak faktörleri (S-30'a bağlı) | KK-30, KK-73, KK-74 |
| 0-i Kullanım teyidi, yeniden hesaplama izi | KK-116, KK-117, KK-118, KK-119, KK-120, KK-145, KK-148, KK-149, KK-150 |

Sıra (şemsiye analizden): 0-i kullanım teyidi (KK-120) → 0-d, 0-c, 0-h → 0-i iz/yeniden hesaplama → 0-a.
0-b, 0-e, 0-f, 0-g bağımsız.

## Tasarım soruları yanıtları

`03-tasarim.md` açık sorularından 4–6 (İş Analisti, 2026-11-23). Ayrıntı şemsiye analizdeki ilgili KK notlarında;
iş kuralı değişmedi.

- **4. Kilitli yıl (KK-119):** Kasıt, düzeltmenin o şirket-yıla uygulanacağı anda yılın kilitli olmasıdır. Yıl
  başlangıçta kilitliyse de, iş sürerken kilitlenirse de kayıtlar değişmez ve şirket-yıl KK-118 listesinde toplam
  değerleri olmadan "kilitli — atlandı" görünür. Bugünkü "talep açılamaz" hatası tek başına yetmez (iz bırakmaz);
  atlamanın kayıt biçimi Proje Yöneticisi kararıdır. Satır son durumdur: yeniden deneme, kilit açma, bildirim yok;
  kilit sonradan açılsa da otomatik yeniden hesaplama yok (KK-145, S-38). Şirket yöneticisinin olağan yeniden
  hesaplama talebinde kilitli yıl reddi değişmez. Tasarımdaki "Kilitli — atlandı" satırı ve `info` Alert bu
  anlamla uyumludur.
- **5. Excel'de birden çok yeniden hesaplama (KK-117):** D-15'e dayanarak yalnız **en son** yeniden hesaplama
  gösterilir (tasarımdaki gibi); Y = o yeniden hesaplamadan hemen önceki değer. İlk özgün değer ayrıca gösterilmez;
  önceki izler saklanır ve yeniden hesaplama detayında görünür. Yeni **KK-150** bu durumu sınar. İş Birimi'ne ayrıca
  gitmeye gerek yok.
- **6. Argümana 0 girilmesi (KK-51 / 0-f):** 0 geçerli değerdir; kabul edilir, uyarı gösterilmez. 0-f yalnız boş
  argümanı engeller. 0 için uyarı yeni bir iş kuralı olur, Dalga 0 kapsamında değildir; istenirse ayrı iş açılır.

## İnceleme netleştirmesi (07-inceleme B-2)

- **KK-51'in kg yolu (İş Analisti, 2026-11-23):** S-40 ("yeni tanımda kapat, mevcut kayıtları koru") ve S-45
  ("geçmişteki kayıtlara dokunma") kararlarıyla çözüldü; kullanıcıya yeni soru yok. 5.1 Ürün Kullanım Aşaması ›
  Ham Petrol'de **yeni kaynak tanımında** kg birimi seçilebilir kalır ve yalnız "Ham petrol miktarı (kg)" istenir;
  "Adet × kg" yeni tanımda listelenmez. Aynı miktar için emisyon eski "Adet 1 × kg" sonucuyla aynıdır. "Adet × kg"
  ile önceden tanımlanmış kaynakların kayıtları değişmez, yeniden hesaplanırsa aynı sonucu verir; bu kaynaklara yeni
  dönem verisi "Adet" ve "kg" ile girilmeye devam eder ve KK-51 onlar için aranmaz (IK-154 ile aynı varsayım).
  Ayrıntı şemsiye analizde IK-50 ve KK-51 notunda. Teknik biçim (ör. tek argümanlı kg birimi + eski birimin yeni
  tanıma kapatılması) Proje Yöneticisinindir.

## Açık sorular
- [ ] S-30 TPAO kaçak faktör kaynağı — kime: TPAO (0-h buna bağlı; yanıt gelmezse S-42 kararına göre "referans bekleniyor" notuyla açılır)
