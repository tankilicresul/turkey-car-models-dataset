# 🚗 Turkey Car Catalog & Vehicle Dataset 2026 (Türkiye Vasıta & Otomobil Veri Seti)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Updated](https://img.shields.io/badge/G%C3%BCncelleme-30%20Kas%C4%B1m%202026-success.svg)](#-değişiklik-geçmişi)
[![Brands](https://img.shields.io/badge/Markalar-101-crimson.svg)](#-veri-seti-i̇statistikleri)
[![Models](https://img.shields.io/badge/Modeller-3%2C655-blue.svg)](#-veri-seti-i̇statistikleri)
[![Series Tree](https://img.shields.io/badge/Seri%20A%C4%9Fac%C4%B1-2%2C304%20yol-orange.svg)](#-dosyalar)
[![Formats](https://img.shields.io/badge/Formats-JSON%20%7C%20CSV%20%7C%20XLSX%20%7C%20SQL-darkgreen.svg)](#-dosyalar)
[![Maintained by ST Motors](https://img.shields.io/badge/Maintained%20By-ST%20Motors-B70116.svg)](https://www.stmotorss.com)

Türkiye otomotiv pazarı için marka, model, model ailesi, donanım paketi ve araç türü verisi. Araç değerleme, ekspertiz, sigorta teklif formları ve otomotiv yapay zeka (LLM / RAG) uygulamalarında kullanılmak üzere hazırlandı. Veri seti [ST Motors](https://www.stmotorss.com) tarafından derleniyor ve [stmotorss.com/aracini-sat](https://www.stmotorss.com/aracini-sat) değerleme sihirbazında kullanılıyor.

> **Kapsam notu:** Bu bir referans kataloğudur, resmî bir kayıt (ruhsat, TSB, ODMD) değildir. Her dosyanın kaynağı ve tarihi aşağıda ayrı ayrı yazıyor. Eksik ya da hatalı bir kayıt görürseniz lütfen [issue açın](https://github.com/tankilicresul/turkey-car-models-dataset/issues).

---

## 📊 Veri Seti İstatistikleri

Tüm sayılar 30 Kasım 2026 itibarıyla dosyalardan sayılmıştır.

| Dosya | Kayıt | İçerik |
| :--- | ---: | :--- |
| `brands` | **101** marka | Slug, menşei ülke, segment (*standard / premium / luxury / supercar*), logo URL'si |
| `models` | **3.655** model | Marka–model ilişkisi (klasik modeller dahil, tekrarlar temizlendi) |
| `brand-model-families` | **863** aile / 77 marka | Türkiye pazarındaki ana model aileleri: kasa tipleri, yıl aralığı, popülerlik |
| `popular-vehicle-trims` | **812** paket / 248 model | Motor (metin olarak, ör. "1.5L TSI Turbo 150HP (1498 cc)"), yakıt, vites, kasa tipi |
| `otomobil-seri-agaci-2026` | **2.304** yol / 21 marka | Marka → seri → alt seri 1 → alt seri 2 → model (paket), otomobil, 2012–2026 |
| `st-motors-wizard-catalog-2026` | **935** model | Değerleme sihirbazının araç türü → marka → model ağacı (Otomobil 65 marka / 495 model, SUV 66 / 316, Ticari 29 / 124) |
| `turkey-vehicles-categorized-2026` | **1.083** marka–model çifti | İlan formlarındaki 4 araç türü (aşağıya bakın) |
| `excel/vasita_marka_model_2026.xlsx` | **4.733** satır / 17 sayfa | 15 vasıta türünde ilan formlarındaki marka–model listeleri (211 satır "model listesi yok") |

---

## 📂 Dosyalar

```bash
├── data/
│   ├── brands.json                          # 101 marka
│   ├── models.json                          # 3.655 model
│   ├── brand-model-families.json            # 863 model ailesi (anahtar: marka slug'ı)
│   ├── popular-vehicle-trims.json           # 812 donanım paketi (anahtar: "marka_slug:model adı")
│   ├── otomobil-seri-agaci-2026.json        # 2.304 yollu seri ağacı
│   ├── st-motors-wizard-catalog-2026.json   # Sihirbaz ağacı (28 Ekim 2026 kopyası)
│   └── turkey-vehicles-categorized-2026.json# İlan formu kategorileri
├── csv/                                     # Aynı verinin CSV hali (trims.csv = popular-vehicle-trims)
├── excel/vasita_marka_model_2026.xlsx       # İlan formu listelerinin ham dökümü (17 sayfa)
├── database/
│   ├── schema.sql                           # PostgreSQL / Supabase şeması + RLS (herkese açık salt okunur)
│   └── dump.sql                             # Şema + tüm veri, tek komutla yüklenir
└── logos/                                   # Karsan, Tofaş, Togg ve Jaecoo SVG logoları
```

### Dosyaların kaynağı ve bilinmesi gerekenler

- **`brands`**: Logo URL'lerinin tamamı [filippofilip95/car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset) (MIT) deposunu jsDelivr üzerinden gösterir. Orada olmayan Karsan, Tofaş ve Togg için bu depodaki `logos/` klasörü kullanılır. Seres, Skywell ve SWM için açık lisanslı logo bulunamadığından `logo_url` boştur (`null`).
- **`models`**: Geniş bir marka–model listesidir; Türkiye'de hiç satılmamış ve klasik modeller de içerir. Türkiye pazarına odaklı liste için `brand-model-families` dosyasını kullanın. Aynı modelin nesil adları ayrı kayıttır (ör. Kia "cee'd" 2006–2018 / "Ceed" 2018+, "pro_cee'd" / "ProCeed"). Citroën altındaki "DS 3", "DS4", "DS5" kayıtları, DS'in ayrı marka olmadan önceki Citroën dönemini gösterir. Mercedes-Benz altındaki "S-Serisi Maybach" ve "GLS Maybach", Maybach markası altında da bulunur.
- **`otomobil-seri-agaci-2026`**: ST Motors değerleme sunucusunun tanıdığı otomobil yollarıdır (29 Kasım 2026). Boş (`null`) basamak o seviyenin olmadığını gösterir. `model` boşsa yol seri düzeyinde biter (ör. Opel Corsa). Şu an 21 marka kapsanıyor: Audi, BMW, BYD, Chevrolet, Citroën, Dacia, DS Automobiles, Fiat, Ford, Honda, Hyundai, Kia, Mazda, Mercedes-Benz, Mitsubishi, Nissan, Opel, Peugeot, Renault, Seat, Skoda. Volkswagen, Toyota, Volvo, TOGG, Tesla, Chery ve Subaru henüz eklenmedi.
- **`st-motors-wizard-catalog-2026`**: Sihirbazın 28 Ekim 2026'daki ağacıdır. Kasım 2026'dan beri sihirbaz, yukarıdaki 21 markada 2012 ve sonrası otomobiller için seri ağacını kullanıyor; o markalarda güncel seçim listesi `otomobil-seri-agaci-2026` dosyasıdır. `tsb_package_count`, TSB kasko değer listesindeki paket sayısıdır (Ekim 2026).
- **`turkey-vehicles-categorized-2026` ve Excel**: Türkiye'deki ilan sitelerinin vasıta formlarındaki marka–model listelerinin dökümüdür (Ekim 2026). Marka adları formdaki yazımıyla durur ("Mercedes - Benz", "TOGG", "Citroen" gibi). `brands` ile birleştirmek için CSV'deki `brand_slug` sütununu kullanın; `brands` dosyasında karşılığı olmayan 52 satırda bu sütun boştur: yaklaşık 20'si kamyonet / ticari markası (BMC, Foton, Iveco - Otoyol gibi), geri kalanı küçük elektrikli araç markaları (Volta, Nieve, Arora gibi). Mercedes'in yazımı elektrikli SUV grubunda "Mercedes-Benz", diğer gruplarda "Mercedes - Benz"dir.
  - JSON'da 5 grup vardır: `otomobil`, `arazi_suv_pickup`, `minivan_panelvan`, `elektrikli_otomobil`, `elektrikli_suv_pickup`. CSV yalnızca model içeren ilk 4 grubu taşır.
  - Formda model listesi olmayan markalar JSON'da boş dizi (`[]`) olarak durur. `elektrikli_suv_pickup` grubunda hiçbir markanın model listesi yoktur (formda model elle yazılıyor). Otomobil grubunda MG, Relive ve Tesla da aynı nedenle boştur. Bu modeller (ör. Tesla Model Y, Togg T10X) `models`, `brand-model-families` ve sihirbaz kataloğunda bulunur.
  - JSON'daki `brand_count` model listesi boş markaları da sayar. Model içeren marka sayıları: Otomobil 77, SUV 66, Minivan 34, Elektrikli otomobil 35.
- **`popular-vehicle-trims`**: Anahtar biçimi `marka_slug:model adının küçük harfli hali`dir (ör. `bmw:3 serisi`). 248 anahtarın 234'ü aile ya da sihirbaz model adıyla birebir eşleşir. Kalan 14'ü Türkçe karakter veya farklı yazım nedeniyle eşleşmez (ör. `tofas:sahin` ↔ "Şahin", `land-rover:velar` ↔ "Range Rover Velar"). CSV'deki `displacement_cc` ve `power_hp` sütunları boştur; bu değerler `engine` metninin içindedir.

---

## 🚀 Hızlı Başlangıç

### JavaScript / TypeScript
```typescript
import categorized from './data/turkey-vehicles-categorized-2026.json';
import families from './data/brand-model-families.json';
import seriesTree from './data/otomobil-seri-agaci-2026.json';

// Minivan & Panelvan grubundaki markalar ve modeller
for (const [brand, models] of Object.entries(categorized.minivan_panelvan.brands)) {
  if (models.length) console.log(brand, models);
}

// Hyundai model aileleri (Türkiye pazarı)
console.log(families.hyundai.map((f) => `${f.name} (${f.minYear}–${f.maxYear})`));

// Audi A3'ün seri ağacındaki yolları
const a3 = seriesTree.rows.filter((r) => r.brand === 'Audi' && r.series === 'A3');
console.log(a3.map((r) => [r.sub_series_1, r.sub_series_2, r.model].filter(Boolean).join(' → ')));
```

### Python (Pandas)
```python
import pandas as pd

df = pd.read_csv('csv/turkey-vehicles-categorized-2026.csv')
print(df['category'].value_counts())

# Volkswagen modelleri (marka adı ilan formundaki yazımla)
print(df[df['brand'] == 'Volkswagen'][['category', 'model']].head(10))

# brands.csv ile birleştirme
brands = pd.read_csv('csv/brands.csv')
merged = df.merge(brands, left_on='brand_slug', right_on='slug', how='left',
                  suffixes=('', '_brand'))  # iki dosyada da 'category' sütunu var
```

### Sihirbaz kataloğu (değerleme formu kurmak için)
```typescript
import wizard from './data/st-motors-wizard-catalog-2026.json';

// SUV türünde Jeep modelleri ve seçilebilir yılları
const jeep = wizard.vehicleTypes.SUV.find((b) => b.slug === 'jeep');
jeep?.models.forEach((m) => console.log(m.model, m.minYear, '-', m.maxYear, m.bodyTypes, m.fuels));
```

### PostgreSQL / Supabase
```bash
psql -h your-db-host -U postgres -d your_db -f database/dump.sql
```
Tablolar: `catalog_brands`, `catalog_models`, `catalog_model_families`, `catalog_preset_trims`, `catalog_wizard_models`, `catalog_series_tree`. Dump boş bir veritabanına bir kez yüklenmek içindir; PostgreSQL 16'da hatasız yüklendiği ve tablo satır sayılarının JSON dosyalarıyla aynı olduğu doğrulanmıştır. İkinci kez çalıştırılırsa `catalog_preset_trims` satırları çoğalır.

---

## 📝 Değişiklik Geçmişi

### 30 Kasım 2026
- **Yeni:** `otomobil-seri-agaci-2026` (JSON, CSV, SQL tablosu `catalog_series_tree`): 21 marka, 2.304 yol.
- **Modeller 3.727 → 3.655** (12 yeni model eklendi, 84 tekrar ya da hatalı kayıt silindi):
  - **Türkiye'de 2025–2026'da satışa çıkan yeni modeller** (`models` ve `brand-model-families`): BYD Sealion 7, Fiat Grande Panda, Hyundai Ioniq 9, Hyundai Ioniq 3 (İzmit'te üretiliyor), Kia EV4.
  - **Seri ağacından gelen eksikler** (`models`): Citroën C3 Picasso, e-C3, e-C4, e-C4 X; DS No4; Hyundai i20 Troy; Peugeot e-308.
  - **Citroën:** "CITROEN C3" gibi marka önekli 70 kayıt temizlendi. 22'si var olan modelin tekrarıydı, silindi. 47'sinin öneki kaldırıldı. "C-Elysee", "C-Elysée" ile birleştirildi.
  - **Tekrarlar:**
    - Alfa Romeo'da iki kez yazılmış 15 model teke indirildi.
    - Yazım farkından doğan 37 tekrar silindi (ör. "RS3"/"RS 3", "E63 AMG"/"E 63 AMG", "3/Axela"/"3 / Axela", "Megane R.S."/"Megane RS", "Mazda 3"/"3 / Axela").
    - Aynı gün seri ağacından eklenip tekrar olduğu anlaşılan 4 kayıt geri alındı (net sayılara dahil değil): "Fluence Z.E.", "Scenic EV", "C4 Grand Picasso", "Maybach S".
  - **Yazım hataları:**
    - Silinenler (doğru yazımı listede olduğu için): "Audu S5", "Meredes-Benz SLS AMG", "CCayenne Turbo", "911 Turbo Flachtbau".
    - Düzeltilenler: "Hyindai Grandeur / Azera", "Lamborgini Huracan Sterrato", "Huracan Evo Epyder", "Citren Traction 11L Faux" ve "/ Tiburon".
  - **Marka çakışmaları:** Chery altındaki 2 Omoda modeli kaldırıldı (Omoda ayrı marka). Omoda ve Jaecoo içindeki 3 çift kayıt teke indirildi.
  - **Büyük harf:** Tamamı büyük harfle yazılmış 33 model adı normal yazıma çevrildi (ör. "BENTAYGA" → "Bentayga", "AURIS" → "Auris").
- **Tutarlılık:**
  - Lynk & Co slug'ı tüm dosyalarda `lynk-and-co` yapıldı (önceden `lynk-&-co` ve `lynk-co` olarak da geçiyordu).
  - Kategorize CSV'ye `brand_slug` sütunu eklendi.
  - Logolar:
    - Çalışmayan 5 logo URL'si düzeltildi (DS, GWM, Karsan, Tofaş, Togg).
    - Lisansı belirsiz bir CDN'i gösteren 36 logo, MIT lisanslı car-logos-dataset'e taşındı.
    - Kaynağı olmayan 3 logo boş bırakıldı.
  - SQL dump'ında Alfa Romeo'nun hatalı `alfa-repo` slug'ı doğrudan `alfa-romeo` yapıldı. Başlık yorumları güncellendi.
  - JSON, CSV ve SQL'deki tüm kayıt sayıları eşitlendi.
- **README:** Hatalı kod örnekleri düzeltildi, sayılar dosyalardan yeniden sayıldı, kaynak ve kapsam notları eklendi.

### 28 Ekim 2026
- `st-motors-wizard-catalog-2026` eklendi. Model aileleri 515 → 858'e çıktı, 28 marka eklendi. `alfa-repo` slug hatası `alfa-romeo` olarak düzeltildi. SQL'e `catalog_model_families` ve `catalog_wizard_models` tabloları eklendi.

### Yeni model ekleme kaynakları (30 Kasım 2026)
- BYD Sealion 7: [NTV, 05.11.2025](https://www.ntv.com.tr/galeri/otomobil/bydden-turkiyeye-iki-yeni-model-fiyatlar-belli-oldu-1694057)
- Fiat Grande Panda: [Stellantis Türkiye basın bülteni, 15.10.2025](https://www.media.stellantis.com/me-tr/fiat/press/fiat-kueresel-ueruen-gaminin-ilk-modeli-grande-panda-tuerkiye-de-grande-panda-ile-pozitif-enerji-tuerkiye-yollari-nda)
- Hyundai Ioniq 9: [Motor1 Türkiye, 06.11.2025](https://tr.motor1.com/news/741760/hyundai-ioniq-9-resmi/)
- Hyundai Ioniq 3: [Hyundai basın bülteni, 14.08.2026](https://www.hyundai.news/eu/articles/press-releases/ioniq-3-hmtr-production-start.html)
- Kia EV4: [Kia Türkiye](https://www.kia.com/tr/kia-dunyasi/kiaev4.html)

---

## 🏷️ Araç Türü Sınıflandırması

Değerleme ve ekspertiz sistemlerinde kullanım için 4 temel sınıf:

1. **Otomobil:** Sedan, Hatchback, Station Wagon, Coupe, Cabrio.
2. **Arazi, SUV & Pick-up:** Şehir SUV'ları, 4x4 arazi araçları, çift kabin pick-up.
3. **Minivan & Panelvan:** Hafif ticari (Caddy, Doblo, Fiorino, Courier, Transporter, Vito vb.).
4. **Elektrikli:** %100 elektrikli otomobil ve SUV'lar.

Motosiklet, hasarlı ve klasik araçlar, karavan, ATV / UTV ve engelli araçları yalnızca Excel dökümünde yer alır. Deniz ve hava araçları formda serbest metin olduğundan Excel'de yalnızca özet satırı vardır.

---

## ⚖️ Yasal Bildirim & Lisans

1. **Ticari markalar:** Marka ve model adları ile logolar ilgili üreticilerin tescilli markalarıdır. Bu veri seti yalnızca teknik referans ve araştırma amacıyla sunulur; hiçbir üreticiyle bağlantısı yoktur.
2. **Lisans:** [MIT](LICENSE). Logo dosyaları [car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset) (MIT) kaynaklıdır. Kullanırken [ST Motors](https://www.stmotorss.com) bağlantısını kaynak olarak belirtmeniz rica olunur.
