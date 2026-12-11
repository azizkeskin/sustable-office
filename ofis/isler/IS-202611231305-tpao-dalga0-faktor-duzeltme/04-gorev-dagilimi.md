# 04 — Görev Dağılımı: IS-202611231305 tpao-dalga0-faktor-duzeltme

Yazan: Proje Yöneticisi · Tarih: 2026-11-23 · Dayanak: `01-analiz.md` (kapsam tablosu),
`../IS-202611231152-tpao-geri-bildirim/01-analiz.md` (onaylı; KK/IK metinleri), `../IS-202611231152-tpao-geri-bildirim/02-is-birimi.md`,
`03-tasarim.md` (E-1…E-5, X-1)

## Dal ve worktree

- Dal: `feature/IS-202611231305-tpao-dalga0-faktor-duzeltme` — iki depoda da yerel taban dalından:
  - `sustable-backend` ← yerel `develmaster` · worktree `sustable-backend/.claude/worktrees/is-202611231305`
  - `sustable-frontend` ← yerel `develmaster` · worktree `sustable-frontend/.claude/worktrees/is-202611231305`
- `sustable-admin`, `sustable-ai`, `media-sustable`: **görev yok** (E-5 mevcut carbon ekranında; admin bu uçları çağırmıyor —
  `grep "emission/data\|emission-recalculation\|emission/history" sustable-admin/src` boş).
- 0-a hazırlığı (G-8, G-14) iş dalında değil, ayrı bir **yerel, push edilmeyen** hazırlık dalında yürür:
  `hazirlik/IS-202611231305-tpao`, yerel `tpao` dalından; worktree `<depo>/.claude/worktrees/is-202611231305-tpao`.
  Bu dal hiçbir uzak depoya gönderilmez; onay kapısı 2'den sonra gerçek birleştirmenin provasıdır.

## Açık soru kararları (03-tasarim.md)

| # | Soru | Karar | Gerekçe |
|---|---|---|---|
| 1 | Flare ve petrol sektörü kaçak seçenekleri ön yüzde nasıl ayırt edilir | **API işareti.** `/emission/data/step1` ve `/step2` öğelerine isteğe bağlı `kind` alanı eklenir (aşağıda sözleşme). Ön yüz kimlik önekine bakmaz. | Adım uçları bugün yalnız `{id, name}` döner (`IdNameDto`); `identifier` ön yüze hiç gelmiyor, önek kontrolü mümkün değil. Anlamsal alan, kimlik adlandırması değişse de ön yüzü kırmaz. |
| 2 | 5.1 Satılan Ürünlerin İşlenmesi'nde IPCC 2006 veritabanı | **Veritabanı listelenmeye devam eder; E-3'teki `info` Alert gösterilir.** `/emission/data/database` öğesi `newSourceClosed=true` döner, ön yüz bu durumda Adım 1'i sorgulamaz ve Alert'i gösterir. Kapatma adım/faktör düzeyinde bir "yeni tanımda seçilemez" bayrağıyla yapılır; mevcut kaynakların seçimi `includeId` ile listede kalır. | Veritabanı gizlenirse bu alt kategoride Tier 1 için hiç veritabanı kalmaz (`EMISSION_DATABASE_EMPTY` hatası, Tier listesi değişir) ve mevcut kaynakların veritabanı alanı boş görünür (E-3 uyarısı). Aynı mekanizma 4.1 "Ham Petrol (bbl)" (470) kapatması için de kullanılır; tek çözüm. |
| 3 | Yeniden hesaplama şirket-yıl mı platform mu | **Şirket-yıl başına mevcut talep kaydı** (`POST /emission-recalculation`), mevcut carbon ekranından. Platform düzeyinde iş, yeni ekran ya da admin ekranı **yok**. KK-118 talep detayındaki şirket-yıl özetiyle (önceki/yeni toplam, fark, yüzde) karşılanır; birden çok şirket-yıl varsa her biri ayrı talep ve G-1 raporu etkilenen şirket-yıl listesini verir. | Bu işte gerçek yeniden hesaplama yalnız 0-c taşımasında (kullanım varsa) doğar; 0-h değerleri S-30'a kadar değişmez, flare kullanımı beklenen 0 (S-39). Kullanım küçük; yeni ekran maliyeti gerekmez. G-1 sonucu 5'ten fazla şirket-yıl gösterirse karar PM'e döner. |
| 4 | Kilitli yıl talebi (KK-119, KK-145) | **Talep düzeyinde yeni son durum `SKIPPED_LOCKED`** (`EmissionRecalculationStatus`). Ayrıntı S-6 ve S-7'de. (2026-11-23 güncellemesi) | İA yanıtı: atlama iz bırakmalı, kayıt biçimi PM kararı. Talep zaten şirket-yıl başına (karar 3) olduğundan "şirket-yıl satırı" = talep satırı; ayrı alan ya da tablo gerekmez. Mevcut enum'da karşılayan değer yok (`FAILED` "iş durdu" anlamında ve hata/bildirim taşır; kalem düzeyi `SKIPPED` başka anlamda). Ön yüzün geçici olarak kullandığı ad korunur, ek iş doğmaz. |
| 5 | Excel'de çoklu hesaplama (KK-117) | İA yanıtı: tasarımdaki gibi yalnız **en son** yeniden hesaplama gösterilir; yeni **KK-150** → G-7. Sözleşme (X-1) değişmez. | İA, 2026-11-23. |
| 6 | Argüman 0 (KK-51) | İA yanıtı: 0 geçerli, uyarı yok. Görev değişmez. | İA, 2026-11-23. |

## API sözleşmesi

Tüm yollar `/api/v1` öneklidir (`RestPath.REST_V1_PATH`); ön yüz kodunda önek yazılmaz. Yanıtlar `RestResponse` içindedir.
Tüm değişiklikler **ekleyicidir** (yeni alan/parametre); kaldırılan alan yok. Bu uçları yalnız `platform/carbon` çağırıyor
(`grep -rn "emission/data/\|emission-recalculation\|emission/history" sustable-frontend/platform sustable-frontend/libs sustable-admin/src`).

### S-1 `GET /api/v1/emission/data/step1` (değişen)
- **Yetki:** değişmez (mevcut: kimlik doğrulanmış kullanıcı; faktör verisi şirketten bağımsız, IDOR yüzeyi yok).
- **İstek (query):** mevcut `emissionCategoryId` (Long, zorunlu), `emissionDatabaseId` (Long, zorunlu), `period` (String, ops.) +
  **`includeId` (Long, ops.)** — "yeni tanımda seçilemez" olarak kapatılmış olsa bile bu kimlikli öğe listede döner (mevcut kaynağın
  kendi seçimi). Yoksa kapalı öğeler listelenmez.
- **Yanıt:** `body.content[]` öğesi `{ id: Long, name: String, kind: String | null }`.
  `kind` değerleri: `OIL_GAS_FUGITIVE` (petrol sektörü kaçak kaynağı; bugün step1 kimliği `TPAO_FE_` ile başlayanlar), diğerleri `null`.
  Türetme backend'de tek yerde (ör. `EmissionStepKind` yardımcı sınıfı), kimlikten; yeni kolon zorunlu değil.
- **Hata kodları:** mevcut (`EMISSION_CATEGORY_NOT_FOUND`). Kapalı öğeler hata değil, listeden çıkar.
- **KK:** KK-31, KK-79, KK-144

### S-2 `GET /api/v1/emission/data/step2` (değişen)
- **Yetki:** değişmez.
- **İstek:** mevcut `step1Id` (Long), `period` (ops.) + **`includeId` (Long, ops.)** (S-1 ile aynı anlam).
- **Yanıt:** öğe `{ id, name, kind }`; `kind`: `FLARE_PRODUCTION` (ham petrol ve doğal gaz üretim bazlı flare),
  `FLARE_VOLUME` (yakılan gaz hacmi bazlı flare), diğerleri `null`.
- **KK:** KK-26, KK-52, KK-68, KK-71, KK-76

### S-3 `GET /api/v1/emission/data/step3`, `GET /api/v1/emission/data/step4` (değişen)
- **İstek:** mevcut parametreler + **`includeId` (Long, ops.)**. Yanıt gövdesi değişmez (`kind` yok).
- **Davranış (S-1…S-3 ortak):** bir adım öğesi, altında yeni tanımda seçilebilir en az bir faktör yoksa listelenmez
  (bugünkü `period` filtresiyle aynı `exists` deseni; `EmissionStep1Repository.findAllByEmissionCategoryAndEmissionDatabase_Id`).
  Step2…4 servisleri bugün filtresiz (`findById(...).getEmissionStep2s()`); aynı kural onlara da uygulanır.
- **KK:** KK-52, KK-76, KK-79, KK-144

### S-4 `GET /api/v1/emission/data/database` (değişen)
- **Yetki / istek:** değişmez.
- **Yanıt:** `EmissionDatabaseDto` öğesine **`newSourceClosed: boolean`** — istenen kategori için bu veritabanında yeni tanımda
  seçilebilir hiç faktör kalmadıysa `true`. Listeden çıkarılmaz; Tier listesi (`/tiers`) değişmez.
- **Ön yüz kuralı:** `newSourceClosed=true` ve kaynak yeni tanımsa (seçili `defaultValue` yok) Adım 1 sorgulanmaz, kırmızı
  snackbar yerine E-3 `info` Alert'i gösterilir. Mevcut kaynakta (`defaultValue` var) adımlar `includeId` ile yüklenir.
- **KK:** KK-79, KK-144

### S-5 `POST /api/v1/emission/history/save` (değişen — güvenlik)
- **Yetki:** `SustableConstants.USER_ROLES + " && @authenticationMethodService.hasAccessCompany(#items.![companyId])"`
  (listedeki **her** öğenin şirketine erişim; `hasAccessCompany(List<Long>)` zaten "hepsi" kuralıyla çalışıyor, boş liste `false`).
- **İstek / yanıt:** değişmez (`List<EmissionHistorySaveDto>` → `BooleanDto`).
- **Hata kodları:** erişimsiz şirket → 403 (Spring Security). Boş liste → 403.
- **Etki:** çağıran tek yer `platform/carbon/src/services/inventory/mutation/emission-history/save.ts`; kendi şirketini gönderdiği için
  davranış değişmez. Ön yüz görevi yok.
- **KK:** KK-58

### S-6 `POST /api/v1/emission-recalculation` (değişen)
- **Yetki:** değişmez — `ADMIN_ROLES && hasAccessCompany(#request.companyId)`.
- **İstek (`EmissionRecalculationCreateRequest`):** mevcut `companyId`, `year`, `categories`, `scheduledAt` +
  - `reasonType` — enum `EmissionRecalculationReasonType`: `FACTOR_CORRECTION` | `GWP_UPDATE` | `OTHER`; **zorunlu**
  - `reasonDescription` — String; **zorunlu**, kırpıldıktan sonra 5–500 karakter
- **Yanıt:** `201`, talep DTO'su (S-7).
- **Hata kodları:** iki yeni kod, `hata-kodu-ekle` skill'iyle bir sonraki boş numaradan (bugün son kod `ERR525`; birleştirme
  öncesi `develmaster`'da yeniden kontrol): "Yeniden hesaplama nedeni seçilmelidir", "Yeniden hesaplama açıklaması 5–500 karakter
  olmalıdır". Mevcut `ERR254`, `ERR441`…`ERR450` değişmez.
- **500 karakter sınırı:** sunucu tarafında kırpılmış uzunluk 5–500 (kolon `varchar(500)`, V-7); tek hata kodu ikisini de kapsar.
  Ön yüz alanı `maxLength=500` ile sınırlar ve kendi "en fazla 500 karakter" metnini gösterebilir (yalnız istemci; ayrı hata kodu yok).
- **Kilitli yıl (KK-119, KK-145):** `reasonType = FACTOR_CORRECTION` ve şirket-yıl CARBON kilitliyse talep **reddedilmez**: kayıt
  doğrudan `status = SKIPPED_LOCKED`, `finishedAt = şimdi` ile saklanır, Quartz işi planlanmaz, hiçbir emisyon satırı okunmaz/yazılmaz,
  yanıt `201` ve S-7 DTO'su (`status: "SKIPPED_LOCKED"`). `GWP_UPDATE` / `OTHER` için bugünkü `DATA_PERIOD_LOCKED` reddi **değişmez**
  (şirket yöneticisinin olağan talebi). Diğer ön kontroller (aktif talep, birim dönüşümü) kilit kontrolünden önce aynen çalışır.
- **Geriye uyumluluk:** alanlar zorunlu olduğu için backend ve carbon **birlikte** dağıtılır (tek çağıran carbon).
- **KK:** KK-116, KK-119, KK-145

### S-7 `GET /api/v1/emission-recalculation?companyId&page&size` ve `GET /api/v1/emission-recalculation/{id}?companyId` (değişen)
- **Yetki:** değişmez (`ADMIN_AND_COMPANY`; `{id}` talep şirkete ait olmalı, değilse `ERR441`).
- **Yanıt (`EmissionRecalculationDto`) ek alanları:**
  | Alan | Tür | Not |
  |---|---|---|
  | `reasonType` | enum \| null | eski talepler `null` → ön yüzde "—" |
  | `reasonDescription` | String \| null | |
  | `oldTotal` | BigDecimal \| null | tCO₂e; şirket-yılın uygulama öncesi toplamı |
  | `newTotal` | BigDecimal \| null | tCO₂e; uygulama sonrası toplam |
  | `difference` | BigDecimal \| null | `newTotal − oldTotal` |
  | `differencePercent` | BigDecimal \| null | `difference / oldTotal × 100`, 2 ondalık; `oldTotal = 0` ise `null` |
  Dört toplam alanı yalnız `status ∈ {COMPLETED, COMPLETED_WITH_ERRORS}` iken dolu, aksi hâlde `null`.
  **Toplamın tanımı:** şirket-yılın (tüm kategoriler) envanter toplamıyla aynı kapsam — envanter ekranı ve doğrulama Excel'inin
  kullandığı tanım (WTT ve onay bekleyen kayıtlar için de aynı kural). Uygulama aşamasında, aynı transaction içinde ölçülür ve
  talepte saklanır (anlık görüntü; sonraki veri girişleri değiştirmez).
- **Kilitli yıl durumu (KK-119, KK-145) — sabit:** `EmissionRecalculationDto.status` alanına yeni enum değeri
  **`SKIPPED_LOCKED`** (`EmissionRecalculationStatus`; son durum, `isActive() = false`). Hem liste (`GET ?companyId&page&size`,
  sayfa içeriğinde) hem detay (`GET /{id}`) aynı alanla döner; yeni alan yok.
  - **Ne zaman:** yalnız `reasonType = FACTOR_CORRECTION` taleplerde — (a) oluşturma anında yıl kilitliyse (S-6); (b) iş başlarken
    (`startFailure` kilit kontrolü) ya da hesap bitip uygulamaya geçerken (`enterApplyPhase`) yıl kilitlenmişse. (b)'de bugün `FAILED`
    üretilen yol bu talepler için `SKIPPED_LOCKED` olur; `reasonType` `GWP_UPDATE`/`OTHER`/`null` (eski talepler) için `FAILED` değişmez.
  - **Alanlar:** `oldTotal`, `newTotal`, `difference`, `differencePercent` = **`null`** (yukarıdaki "yalnız COMPLETED*" kuralı gereği).
    `errorMessage` = `null` (kilit bir hata değil; ön yüz kendi `info` Alert'ini gösterir). `deletable = false`, `cancellable = false`.
    Sayaçlar: (a)'da hepsi 0; (b)'de hesaplanmış sayılar kalabilir ama `changedCount` yazılan satır olmadığından 0'a çekilir.
  - **Kalemler (S-8):** (a)'da kalem yok. (b)'de `CALCULATED` kalemler `SKIPPED` yapılır (yazılmadı); `APPLIED` kalem oluşmaz.
  - **Bildirim yok:** `SKIPPED_LOCKED` için `EmissionRecalculationNotifier` çağrılmaz (uygulama içi ve e-posta); kilit açma talebi ya da
    bekleyen düzeltme kaydı oluşmaz; kilit sonradan açılsa da otomatik yeniden çalıştırma yok (KK-145).
  - **Veri:** kolon `status varchar(30)`, CHECK kısıtı yok → migration gerekmez. `ux_emission_recalc_active` yalnız
    `SCHEDULED/RUNNING` kapsar; `SKIPPED_LOCKED` aynı şirketin yeni talebini engellemez.
  - **Ön yüz:** `LOCKED_SKIPPED_STATUS = "SKIPPED_LOCKED"` ve `status.SKIPPED_LOCKED` locale anahtarı sözleşmeyle aynı; "geçici" notu kalkar.
- **KK:** KK-116, KK-118, KK-119, KK-145

### S-8 `GET /api/v1/emission-recalculation/{id}/items?companyId&status&page&size` (değişen)
- **Yetki:** değişmez.
- **Yanıt (`EmissionRecalculationItemDto`) ek alanları:** `oldEmissionConstantName`, `newEmissionConstantName` (String, istek diline göre
  yerelleştirilmiş faktör adı — adım zinciri adı; `constantChanged=false` ise ön yüz "—" gösterir). Mevcut `oldTotal/newTotal` değişmez.
- **KK:** KK-116, KK-77

### Dosya çıktısı (API değişmez): ISO 14064 doğrulama Excel'i
- Uç ve dosya adı değişmez (`CompanyEmissionExcelOrchestrator` → `Iso14064VerificationExcelUtils`). Düzen 03-tasarım X-1:
  "Emisyon Hesaplamaları" sayfasına Y–AD "Yeniden Hesaplama İzi" grubu; kaynak, kaydın **son uygulanmış** (`APPLIED`)
  yeniden hesaplama öğesi ve talebidir. Hacim bazlı flare satırlarında G/H (yakılan hacim, m³) dolu; flare ve petrol sektörü
  kaçak satırlarında S (GWP › CH₄) = 29,8; J/L/N/P birimleri E-2 faktör birimleri.
- Birden çok yeniden hesaplamada hangi "önceki" değerin gösterileceği 03-tasarım açık soru 5'e bağlı; G-7 bu sürümde "son
  uygulanan" ile çalışır, yanıta göre değişebilir.
- **KK:** KK-117, KK-72, KK-75, KK-27, KK-74

## Veri değişiklikleri

| # | Değişiklik | Tür | Mevcut veriye etki | Görev |
|---|---|---|---|---|
| V-1 | "Yeni tanımda seçilemez" bayrağı (öneri: `emission_constant.new_source_selectable boolean not null default true`; yeri backend kararı, S-1…S-4 davranışı sabit) | Flyway şema | Varsayılan `true`; hiçbir mevcut seçim değişmez | G-2 |
| V-2 | Flare satırları (`sabit_yanma_tpao.csv`): doğal gaz CO₂/CH₄ yer değişimi (D-1), ham petrol birim/dönüşüm (D-2), tr/en adlar ("Flare — …", `ACTIVITY_ENGLISH` kaymasının düzeltilmesi), argüman adları, birim etiketleri, referans metni (KK-66 kalıbı); yeni hacim bazlı satır (birim kimliğinde `_GWP_2980_` **zorunlu**, aksi hâlde CH₄ 27,0 ile hesaplanır) | CSV + checksum taşıma Flyway'i (`migrations.md` "Uygulanmış CSV'yi değiştirmek") + yeni CSV anahtarı | S-39: flare kullanımı beklenen 0 → mevcut kayıt etkilenmez. G-1 sonucu >0 ise **D-1/D-2 değer değişikliği uygulanmaz** (KK-149) | G-3 |
| V-3 | 5.1 Ürün Kullanım Aşaması ham petrol bbl birimi; ham petrol seçeneklerinde "Adet" argümanının kaldırılması (arg0 = miktar); "bll" → "bbl" | CSV + checksum taşıma | Kg birimli mevcut ham petrol kayıtlarında arg1 kaldırılırsa geçmiş kayıtların argümanları değişmemeli (S-45) — yalnız yeni girişler | G-4 |
| V-4 | 4.1 CUSTOM_TIER1 "Ham Petrol (bbl)" (470 kgCO₂e/bbl) ve 5.1 Satılan Ürünlerin İşlenmesi › IPCC 2006 yanma faktörleri (88 satır, kategori `PROCESSING_OF_SOLD_PRODUCTS_FUEL`) → V-1 bayrağıyla **kapatılır, silinmez** | Flyway veri | Mevcut kaynak ve kayıtlar değişmez, yeni dönem verisi girilebilir (IK-154, KK-144); kilitli yıllardaki kayıtlar eski faktöre bağlı kalır | G-4 |
| V-5 | 4.1 ham petrol bbl kullanan kaynakların 5.1 Ürün Kullanım Aşaması bbl zincirine taşınması (IK-76, KK-77) — **yalnız G-1 kullanım bulursa** üretimde etkili olur; mekanizma her durumda yazılır (test ortamında örnek kayıtla) | Java `DataMigration` (+ `data_init_history` V-script'i) | Kilitli (CARBON) şirket-yılların kayıtları taşınmaz (S-38). Taşınan kayıtlar yeniden hesaplanır (S-6 talebi, `FACTOR_CORRECTION`); önceki faktör izde 470 faktörü olarak görünmeli | G-4 |
| V-6 | Petrol sektörü kaçak (`sizinti_tpao_2.csv`, iki kopyası: `fugitiveEmission/` ve `stationaryEmission/` — hangisinin yüklendiği G-5'te doğrulanır): en adları, birim etiketi yazımı (m³), argüman adları; referans "ref1" yerine "referans bekleniyor" notu. **Faktör değerleri, dönüşüm ve birim anlamı değişmez** (S-30) | CSV + checksum taşıma | Değer değişmediği için yeniden hesaplama yok | G-5 |
| V-7 | `emission_recalculation_request`: `reason_type varchar(32) null`, `reason_description varchar(500) null`, `old_total numeric null`, `new_total numeric null`. `emission_recalculation_item`: önceki/yeni faktör özeti anlık görüntüsü (öneri `old_factor_summary text`, `new_factor_summary text`; Excel AB sütunu) | Flyway şema | Eski talepler `null` | G-7 |

**Faktör düzeltme kuralı (V-2…V-6 için bağlayıcı):** kullanımı olabilecek bir faktörün değeri **yerinde UPDATE ile değiştirilmez**;
düzeltilmiş değer yeni faktör satırı (yeni id) olarak eklenir, eski satır silinmez ama yeni tanımda ve yeniden hesaplamada
seçilmez. Aksi hâlde KK-116'nın "önceki faktör"ü kaybolur ve kilitli yıllardaki kayıtlar sessizce değişmiş faktöre bağlanır.
Adım/birim kimlikleri (`identifier`) değiştirilmez (bağlı kaynaklar korunur). Yalnız metin (ad, etiket, referans) yerinde güncellenebilir.

**Migration sırası:** V-1 → V-2…V-6 (veri) → V-7. Sürüm numarası yazım anında `ls src/main/resources/db/migration/common | sort -V | tail`
ile seçilir (bugün son `V54`); birleştirmeden önce `develmaster`'daki yeni numaralarla çakışma yeniden kontrol edilir.
Flyway SQL'leri açılışta `DataMigrationRunner`'dan **önce** çalışır; her veri migration'ı iki yolu da doğru işlemeli:
(a) CSV'yi eski hâliyle yüklemiş ortam (`develmaster`/`test`/`prod`: satırları düzelt + checksum'ı tam önceki sha'dan taşı),
(b) CSV'yi hiç yüklememiş ortam (`tpao`: `sabit_yanma_tpao_2`, `sizinti_tpao_2`, `purchase_goods_tpao` anahtarları `V21_55` ile
`checksum=null` gelir ve düzeltilmiş CSV yüklenir; SQL düzeltmesi satır bulamaz, sorun değil).

## Görevler

### Backend — `backend-developer` — `sustable-backend`

| # | Görev | Bağımlılık | KK |
|---|---|---|---|
| G-1 | **Kullanım teyidi (0-i, ilk görev).** Salt okuma SQL betiği `docs/sql/is-202611231305-kullanim-teyidi.sql` (yalnız `SELECT`; `BEGIN TRANSACTION READ ONLY; … ROLLBACK;` ile sarılı). Şirket bazında (şirket adı, kimliği, yıl, CARBON kilidi) sayılar: (1) doğal gaz ve ham petrol flare adım zincirine bağlı silinmemiş `company_emission` kayıtları, onay bekleyen kayıtlar ve kaynak tanımları; (2) 4.1 `PG_FUEL_CRUDE_OIL` (470) kullanımı; (3) `TPAO_FE_*` kullanımı; (4) `PROCESSING_OF_SOLD_PRODUCTS_FUEL` › IPCC 2006 kaynak sayısı (bilgi). Betik yalnız ajanın kendi yerel/dev veritabanında denenir. **Canlı ortamlara (TPAO, ana canlı/prod, test) ajan bağlanmaz**; betik `05-gelistirme-backend.md`'ye eklenir, Direktör kullanıcıdan salt okunur bir veritabanı kullanıcısıyla (ya da yetkili kişi tarafından) TPAO ve ana canlı ortamda çalıştırılmasını ister; sonuçlar `05-gelistirme-backend.md`'ye işlenir. `local` profil (AWS RDS'e bağlanır) kullanılmaz. Karar kapısı: (1) her ortamda 0 → flare için yeniden hesaplama/bildirim yok (KK-148); (1) > 0 → G-3'ün D-1/D-2 değer değişikliği durur, şirket bazında sayılar kullanıcıya gider (KK-149). (2) ve (3) sonucu G-4 taşımasını ve G-7 kapsamını belirler. | — | KK-120, KK-148, KK-149 |
| G-2 | **Adım API'si sözleşmesi (S-1…S-4) ve V-1.** `kind` (step1 `OIL_GAS_FUGITIVE`, step2 `FLARE_PRODUCTION`/`FLARE_VOLUME`), `includeId` (step1…4), `newSourceClosed` (database), "yeni tanımda seçilemez" bayrağı ve step1…4 filtreleri. Ön yüzü beklettiği için backend'in ilk kodlama görevi. Birim testleri: kapalı öğe listelenmez, `includeId` ile döner, `kind` doğru. | G-1 betiği hazır (sonuç beklenmez) | KK-26, KK-31, KK-52, KK-68, KK-71, KK-76, KK-79, KK-144 |
| G-3 | **Flare verisi (0-d, 0-g; V-2).** D-1 yer değişimi; D-2 ham petrol birim/dönüşüm — motorun bu satırı nasıl okuduğu (`StationaryDataInitializer.init_tpao` çarpanın 1'e sabitlenmesi) doğrulanır; adlar E-2 tablosu (tr/en, "Flare" ile başlar, "Default"/"bbl › bbl"/"kg/Tj"/"Tüketimi" görünmez, Adım 3 "Varsayılan/Default" kalır); argüman adları; faktör birimi ve referans metni (KK-66 kalıbı; tablo no S-22'ye bağlı); hacim bazlı satır (2,0 / 0,012 / 0,000023 kg/m³, `_GWP_2980_`). Hesap testleri KK-28, KK-65, KK-67 değerleriyle. Doğrulama Excel'inde G/H ve S sütunu kontrolü. Faktör düzeltme kuralına uyar. | G-2; **D-1/D-2 değer değişikliği G-1 sonucuna bağlı** | KK-26, KK-27, KK-28, KK-65, KK-66, KK-67, KK-72, KK-75, KK-149 |
| G-4 | **5.1 ham petrol (0-c; V-3, V-4, V-5).** Hatanın yeniden üretilmesi ve kök nedenin rapora yazılması; 5.1 Ürün Kullanım Aşaması bbl birimi (KK-50 beklenen değeri S-26'ya bağlı); "Adet" argümanının kaldırılması; "bbl" etiketi; 470 ve `PROCESSING_OF_SOLD_PRODUCTS_FUEL` IPCC yanma faktörlerinin V-1 ile kapatılması; 4.1 → 5.1 taşıma `DataMigration`'ı (sahip şirketleri log'a ve rapora yazar; kilitli yılları atlar; taşınan şirket-yıllar için S-6 talebinin açılması G-7 hazır olduktan sonra elle — karar 3). | G-2; taşıma G-1 (2) sonucuna göre; iz G-7 | KK-50, KK-51, KK-52, KK-76, KK-77, KK-79, KK-144 |
| G-5 | **Petrol sektörü kaçak verisi (0-h kısmi; V-6).** En adları (E-1 veri tablosu), birim etiketi yazımı, argüman adlarında birim parantezi, referans "referans bekleniyor" notu. **Faktör değerleri, dönüşüm (0,45, 0,0129), birim anlamı ve iletim hattı satırının yapısı S-30 yanıtı gelmeden değiştirilmez.** Hangi CSV kopyasının yüklendiği doğrulanır. Hesabın `FugitiveEmissionCalculateService` `TPAO_` yönlendirmesiyle CH₄ 29,8 kullandığı testle gösterilir. | G-2 | KK-30 (kısmi), KK-31 (veri), KK-73 (kısmi), KK-74 (kısmi), KK-75, KK-147 |
| G-6 | **`/emission/history/save` erişim denetimi (0-e; S-5).** `@PreAuthorize` güncellemesi + entegrasyon testi (erişimsiz şirket kimliği → 403, karışık liste → 403, kendi şirketi → 200). `yetki-denetcisi` incelemesine girer. | — | KK-58 |
| G-7 | **Yeniden hesaplama izi (0-i; S-6, S-7, S-8, V-7, Excel).** Neden alanları ve doğrulaması, yeni hata kodları, şirket-yıl toplam anlık görüntüsü, öğe faktör adları/özetleri, ISO 14064 doğrulama Excel'i Y–AD sütunları (X-1), mesajlar `text-message{,_tr}.properties`, `docs/EMISSION_RECALCULATION_API.md` güncellemesi. Yeniden hesaplama işinin bildirim davranışı değişmez; flare için iş açılmaz (KK-148). Kilitli yıl: `EmissionRecalculationStatus.SKIPPED_LOCKED` ve S-6/S-7'deki davranış (oluşturmada, başlangıçta ve uygulamaya geçişte; bildirim yok). Excel'de yalnız en son yeniden hesaplama (KK-150). | G-2 (aynı worktree, çakışmasın diye sonra) | KK-116, KK-117, KK-118, KK-119, KK-145, KK-150, KK-77 (iz), KK-148 |
| G-8 | **0-a TPAO hazırlığı (yalnız prova).** Yerel `tpao`'nun dağıtılan sürümle aynı olduğu doğrulanır (`git fetch` yalnız okuma amaçlı; fark varsa Direktöre). Hazırlık dalı/worktree'sinde `develmaster` + iş dalı `tpao`'ya yerel olarak birleştirilir; `tpao`'ya özgü yapılandırma (`application-{default,dev,prod}.properties`, `db/migration/tpao/`) korunur; derleme ve testler; Flyway listesi: `tpao`'da en yüksek `V21_54`, gelen tüm sürümler daha büyük olmalı (`tpao`'nun `application-default.properties`'inde `out-of-order` **yok**); `data_init_history` yolu (b) doğrulanır; `3ed7da0a`'nın ve sonraki 169 commit'in getirdiği diğer değişiklikler listelenir. **Push, merge, dağıtım yok** — onay kapısı 2'de kullanıcı onayıyla. | G-2…G-7 tamam | KK-29, KK-147 |

### Frontend — `frontend-developer` — `sustable-frontend` (`platform/carbon`)

| # | Görev | Bağımlılık | KK |
|---|---|---|---|
| G-9 | **E-1 kaçak emisyon etiketleri (0-b).** `fugitive-emission.tsx` etiketleri seçili Adım 1 öğesinin `kind === "OIL_GAS_FUGITIVE"` değerine göre; seçim öncesi nötr `sourceType`; locale anahtarları `common/emission-form.ts` (tr/en). Salt okunur hesap diyaloğunda aynı kural. ISO rapor tablosu başlıkları bu işte değişmez (KK-31 form adımlarıyla sınırlı). | S-1 sözleşmesi (G-2'yi beklemez; mock ile) | KK-31 |
| G-10 | **E-2 flare uyarıları (0-d, 0-g).** Adım 2 `kind` değerine göre `flareDoubleCountingWarning` (`warning`, tüm flare) ve `flareProductionBasisWarning` (`info`, yalnız `FLARE_PRODUCTION`); sıra ve 8 px boşluk; kaynak tanımı ve hesap diyaloğunda. "Flare" aramasının üç seçeneği döndürdüğü ve "Default" adının `isDefault` ile yanlışlıkla gizlenmediği (en arayüz) G-3 verisiyle doğrulanır. Kaynak bazlı "Excel indir" (`activity-data-source-table.tsx`) arg sütunu başlığının argüman adını taşıdığı kontrol edilir. | S-2; veri doğrulaması G-3 | KK-26, KK-27, KK-68, KK-71, KK-72 |
| G-11 | **E-3 5.1 ham petrol ve kapalı faktörler (0-c).** Tüm adım/veritabanı girdilerinde (`components/emission-form/inputs/{database,step1…step4}.tsx` ve bunları kullanan `views/simulation/view/add-scenario-dialog.tsx`, `components/ghg-source/download-excel-dialog.tsx`, hesap diyaloğu) `defaultValue` varsa `includeId` gönderilir; `newSourceClosed=true` + yeni tanımda Adım 1 sorgulanmaz, E-3 `info` Alert'i (tr/en) gösterilir, kırmızı snackbar gösterilmez. Ham petrolde tek sayı sütunu (argüman listesi veriden; G-4 verisiyle doğrulanır). | S-1…S-4; veri doğrulaması G-4 | KK-51, KK-52, KK-79, KK-144 |
| G-12 | **E-4 argüman zorunluluğu (0-f).** `calculate-form/index.tsx`'te atılan `schema.shape(...)` sonucunun kullanılması ve `validate` hatasının yakalanması; boş hücre işareti (`cellClassName`, tooltip), tek `error` snackbar, negatif kontrolü; `argRequired`, `argRequiredCell`, `argNegative` anahtarları. Argüman 0 için uyarı **yok** (03-tasarım açık soru 6, İş Analisti'nde). | — (bağımsız) | KK-51 |
| G-13 | **E-5 yeniden hesaplama ekranı (0-i).** `services/emission-recalculation` tipleri (S-6…S-8 alanları); talep diyaloğuna `reasonType` (`RHFSelect`) ve `reasonDescription` (5–500); listede "Neden" sütunu; detay özet kartına neden, önceki/yeni toplam, fark, yüzde fark (`null` → "—"); öğe tablosuna önceki/yeni faktör sütunları; "tCO2e" → "tCO₂e"; `list.description` ek cümlesi. "Kilitli — atlandı" durumu (`status = "SKIPPED_LOCKED"`, S-7) ve Alert'i (KK-119, KK-145). | S-6…S-8 | KK-116, KK-118, KK-119, KK-145 |
| G-14 | **0-a TPAO hazırlığı (yalnız prova).** Hazırlık dalında `develmaster` + iş dalı yerel `tpao`'ya birleştirilir (`tpao` uzakta 262 commit önde, 60 geride); `config/tpao/{prod,test}` ve `tpao`'ya özgü değişiklikler korunur; carbon `tpao` yapılandırmasıyla derlenir/lint. **Push, merge, dağıtım yok.** | G-9…G-13 tamam | KK-29, KK-147 |

### Admin, AI, Medya
Görev yok (gerekçe: Dal ve worktree bölümü).

## Paralel çalışma ve sıra

```
Gün 1  ┌ G-1 (betik) ──► [kullanıcı/yetkili kişi betiği TPAO + ana canlı ortamda salt okuma çalıştırır] ──► karar kapısı
       ├ G-6 (bağımsız)
       └ FE: G-9, G-10, G-11, G-12, G-13 sözleşmeye göre paralel başlar (mock veriyle)
Sonra  G-2 ──► G-3, G-4, G-5 (veri; aynı worktree'de sırayla, birbirinden bağımsız) ──► G-7
       FE veri doğrulamaları: G-10 ← G-3, G-11 ← G-4, G-13 ← G-7 uçları
Son    G-8 (backend tpao provası) ∥ G-14 (frontend tpao provası)  ──► QA ──► inceleme ──► ◆ Onay 2
```

- Sözleşme bu belgeyle sabittir; frontend backend'i beklemez. Backend görevleri tek ajan ve tek worktree'de yürüdüğü için
  "paralel" sıra bağımsızlığı anlamındadır; önerilen sıra: G-1 → G-6 → G-2 → G-3 → G-4 → G-5 → G-7 → G-8.
- **Karar kapısı (G-1):** flare kullanımı > 0 çıkarsa G-3'ün D-1/D-2 değer değişikliği durur, Direktör kullanıcıya gider (KK-149);
  diğer görevler sürer. G-1 sonucu onay kapısı 2'den önce zorunludur.
- 0-h'nin değer kısmı (KK-30 sayısal sonuç, KK-73'ün gerçek referansı, KK-74'ün birim anlamı) S-30 yanıtına kadar bu işte **açık kalır**;
  S-42 kararı gereği kaynaklar "referans bekleniyor" notuyla açılır.
- Dağıtım sırası (onay kapısı 2'den sonra, kullanıcı onayıyla): iş dalı → `develmaster`; `develmaster` → `tpao` (backend ve frontend
  birlikte; S-6 zorunlu alanları nedeniyle ayrı dağıtılamaz); TPAO'nun 1–2 haftalık düzenli güncellemesine bağlanır (S-20).

## KK → görev kontrol tablosu

| KK | Görev(ler) | Not |
|---|---|---|
| KK-26 | G-2, G-3, G-10 | |
| KK-27 | G-3, G-10 | |
| KK-28 | G-3 | beklenen değer S-22'ye bağlı |
| KK-29 | G-8, G-14 | dağıtım onay 2'de |
| KK-30 | G-5 | **kısmi**: sayısal değer S-30'a bağlı |
| KK-31 | G-9, G-5, G-2 | |
| KK-50 | G-4 | beklenen değer S-26'ya bağlı |
| KK-51 | G-4, G-11, G-12 | |
| KK-52 | G-2, G-4, G-11 | |
| KK-58 | G-6 | |
| KK-65 | G-3 | |
| KK-66 | G-3 | tablo no S-22'ye bağlı |
| KK-67 | G-3 | |
| KK-68 | G-2, G-10 | |
| KK-71 | G-2, G-10 | |
| KK-72 | G-3, G-10 | |
| KK-73 | G-5 | **kısmi**: gerçek referans S-30 |
| KK-74 | G-5 | **kısmi**: birim anlamı S-30 |
| KK-75 | G-3, G-5 | |
| KK-76 | G-2, G-4 | |
| KK-77 | G-4, G-7 | |
| KK-79 | G-2, G-4, G-11 | |
| KK-116 | G-7, G-13 | test ortamında örnek kayıtla |
| KK-117 | G-7 | en son yeniden hesaplama (İA, soru 5) |
| KK-118 | G-7, G-13 | |
| KK-119 | G-7, G-13 | `SKIPPED_LOCKED` (S-6, S-7) |
| KK-120 | G-1 | |
| KK-144 | G-2, G-4, G-11 | |
| KK-145 | G-7, G-13 | `SKIPPED_LOCKED`; bildirim yok |
| KK-147 | G-5, G-8, G-14 | |
| KK-148 | G-1, G-7 | |
| KK-149 | G-1, G-3 | |
| KK-150 | G-7 | X-1; önceki izler S-8 detayında |

Sahipsiz KK yok. Her görev en az bir KK karşılıyor.

## Riskler / açık sorular

- **Canlı veri erişimi (G-1):** ajanlar hiçbir canlı ortama bağlanmaz; betik yalnız `SELECT` içerir ve `READ ONLY` transaction'da
  çalışır. Büyük `company_emission` tablosunda sorgular kümelenmiş sayım (`group by company`) olmalı, satır dökümü değil; yoğun
  saat dışında çalıştırılması önerilir. `local` profil AWS RDS'e gider — kullanılmaz.
- **`tpao` birleştirmesi büyük (backend 169, frontend 60 commit geride):** "`3ed7da0a` ve sonrası" fiilen `develmaster`'ın tamamını
  TPAO'ya taşır (ör. Vakıfbank işlerinin kodu, V21_55…V54 migration'ları). G-8 bu listeyi çıkarır; kullanıcı onay 2'de bunu
  bilerek onaylamalı. `tpao` yapılandırma dosyalarında çakışma beklenir.
- **CSV checksum ve iki ortam yolu:** yanlış checksum taşıması uygulamanın açılmasını engeller (`DataMigrationRunner`). (a) ve (b)
  yolları G-3…G-5'te testle doğrulanmalı.
- **Faktörün yerinde güncellenmesi** KK-116'nın önceki faktör izini ve kilitli yıl kayıtlarının bütünlüğünü bozar → "Faktör
  düzeltme kuralı" bağlayıcı. Yeniden hesaplamanın faktör seçiminin "yerine geçilmiş" satırı dışlaması G-7'de test edilmeli.
- **Şirket başına tek aktif talep** (`ux_emission_recalc_active`): 0-c taşımasında aynı şirketin birden çok yılı varsa talepler sırayla
  açılır; elle takip gerekir. Talebi açacak hesap (şirket yöneticisi ya da Sustable'ın şirkete erişimli yönetici hesabı) Direktör
  tarafından kullanıcıyla netleştirilmeli.
- **Taşıma (V-5) ve kilit:** kilitli yıllardaki 470'li kayıtlar taşınmaz ve 470 faktörüne bağlı kalır (S-38) — bilinçli sonuç.
- **Geriye uyumluluk:** S-6'daki zorunlu alanlar eski carbon sürümünü kırar → backend ve frontend aynı güncellemede.
- **Çok kiracılı veri:** faktör değişiklikleri ortak IPCC verisindedir, tüm müşterilere yansır (S-9, KK-147); S-39 gereği bildirim yok.
  G-1 ana canlı ortamı da kapsamalıdır.
- **IDOR:** S-5 kapatılıyor. `includeId` yalnız ortak faktör adımını yeniden listeler, şirket verisi döndürmez — risk yok; yine de
  `yetki-denetcisi` incelemesine G-6 ile birlikte girer.
- **Migration/hata kodu numarası çakışması:** paralel dallar `V55` ve `ERR526`'yı alabilir; birleştirmeden önce yeniden kontrol.
- **Dış bağımlılıklar:** S-22 (TPAO; KK-28, KK-66), S-26 (İş Birimi; KK-50), S-30 (TPAO; KK-30, KK-73, KK-74). Yanıt gelmezse bu
  KK'ler "kısmi/beklemede" olarak QA raporuna yazılır; KK değişikliği İş Analisti üzerinden.
- **İş Analisti'ndeki açık sorular 4, 5, 6:** yanıtlandı ve işlendi (bkz. "Açık soru kararları" ve Değişiklik kaydı 2026-11-23 #2).
- **`SKIPPED_LOCKED` kapsamı `reasonType`'a bağlı:** `FACTOR_CORRECTION`'ı talep açan kullanıcı seçer; şirket yöneticisi bu nedeni
  seçerek kilitli yıl için ret yerine "kilitli — atlandı" kaydı alabilir. Veri değişmediği ve bildirim olmadığı için zararsız kabul
  edildi; İA'nın "olağan talepte ret değişmez" kuralının nedene göre ayrıştırıldığı QA'da açıkça sınanmalı (GWP_UPDATE/OTHER → ret).
  Farklı bir ayrım (ör. rol) istenirse İA/Direktör'e döner.
- **Yeni enum değeri:** `EmissionRecalculationStatus`'u `switch` ile kullanan yerler (bildirim başlığı `title(status)`, Excel/rapor
  metinleri) yeni değeri ele almalı; G-7 `grep` ile kontrol eder. Admin ve diğer `platform/*` uygulamaları bu ucu çağırmıyor.
- **Eksik gördüğüm KK (İş Analisti'ne):** S-1…S-4'teki "mevcut kaynağın kapatılmış seçimi kaynak detayında ve hesap diyaloğunda boş
  görünmez" davranışı KK-144'ün "kayıt kabul edilir" ifadesinde örtük; ayrı bir KK ile açıkça test edilmesi önerilir.

## Değişiklik kaydı

| Tarih | Neden | Etkilenen görevler |
|---|---|---|
| 2026-11-23 | İlk sürüm; 03-tasarım açık soruları 1, 2, 3 karara bağlandı | — |
| 2026-11-23 #2 | İA 03-tasarım açık soru 4–6 yanıtları; frontend sözleşme sapması bildirimi (05-gelistirme-frontend, kilitli yıl durum değeri). Kilitli yıl için `EmissionRecalculationStatus.SKIPPED_LOCKED` sabitlendi (S-6 oluşturma davranışı, S-7 alan/null toplamlar/bildirim yok); açıklama 5–500 sınırı S-6'da netleştirildi; KK-150 G-7'ye bağlandı. Migration gerekmez. | G-7 (yeni enum değeri ve davranış), G-13 (değer onaylandı, "geçici" notu kalkar; kod değişikliği beklenmez) |
