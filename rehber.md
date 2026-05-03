# EmlakDefter Vault — Kullanım Rehberi

Bu rehber, bu vault ile Claude Code arasında nasıl verimli çalışılacağını anlatır.

---

## Temel Kavram

| Kavram | Açıklama |
|--------|----------|
| **raw/** | Ham verilerin konulduğu klasör (PDF, Excel, Word, vs.) |
| **reports/** | İşlenmiş wiki sayfaları — Claude Code'un ürettiği raporlar |
| **entities/** | Şirket, kişi, ürün, yer varlıkları |
| **concepts/** | TAM, SAM, SOM, KPI, trend gibi kavramlar |
| **decisions/** | Alınan kararlar |
| **lessons/** | Öğrenilen dersler, sorunlar |
| **syntheses/** | Birden fazla kaynaktan yapılan sentezler |
| **index.md** | Tüm içeriğin kataloğu |
| **log.md** | Yapılan işlemlerin zaman damgalı kaydı |

---

## 1. Araştırma Yapma

### Konuşma Sırasında Araştırma

Herhangi bir konuda bilgi gerektiğinde direkt sor:

```
"Rakip analizi için Sahibinden'ı araştır"
"Emlak fiyatları hakkında güncel veri bul"
"Türkiye'de emlak piyasası 2026 trendlerini araştır"
```

**Önemli:** Web araması gerektiğinde `searxng MCP` otomatik olarak devreye girer. Bu zorunludur.

### Derinlemesine Araştırma

Uzun süreli araştırma için:

```
"X konusunda kapsamlı bir araştırma yapalım"
```

Bu sohbeti bitirdiğinde "raporla" komutuyla tüm konuşma rapora dönüşür.

---

## 2. Dışarıdan Veri Ekleme

### Ham Veri Klasörüne Koy

1. PDF, Excel, Word dosyanı `raw/` klasörüne uygun alt klasöre koy:
   - `raw/surveys/` — Pazar araştırmaları, anket sonuçları
   - `raw/financials/` — Finansal veriler
   - `raw/research/` — Genel araştırma notları
   - `raw/competitors/` — Rakip analizleri

2. Claude Code'a haber ver:

```
"raw/surveys/ klasörüne emlak_anketi_2026.pdf dosyası ekledim, işle"
```

3. Claude Code otomatik olarak:
   - Dosyayı okur
   - Rapor oluşturur (`reports/surveys/`)
   - Entity, concept, decision, lesson çıkarır
   - index.md ve log.md'yi günceller

---

## 3. Sohbet Araştırmasını Raporlaştırma

### Adım 1: Araştırma Sohbeti Yap

Normal şekilde konuş, sor, tartış:

```
"Emlak sektöründe pazar fırsatlarını konuşalım"
```

### Adım 2: Raporla

Sohbet bitiminde veya istediğinde:

```
"raporla"
"sohbeti raporla"
"rapor yap"
```

Claude Code:
1. Aktif session JSONL'ini okur
2. Sohbet özetini `reports/chats/` klasörüne yazar
3. Entity, concept, decision, lesson çıkarır
4. index.md ve log.md'yi günceller

---

## 4. Bilgi Sorgulama (Neye İhtiyacın Var?)

### Doğrudan Sor

```
"EmlakDefter için daha önce ne kararlar aldık?"
"TAM/SAM/SOM hesaplamaları nerede var?"
"Sahibinden hakkında ne biliyoruz?"
"Hangi emlak trendlerini konuştuk?"
```

Claude Code:
1. index.md'yi okur
2. İlgili sayfaları bulur
3. Sentez cevap verir, kaynaklara referans verir

### Yeni Bilgi Bulunursa

Eğer sorulan konu hakkında yeterli bilgi yoksa, araştırma yapar:

```
"TAM/SAM/SOM hesaplamaları hakkında bilgi yok, araştırayım mı?"
```

---

## 5. Rapor Üretme

### Belge Türüne Göre

| Tür | Komut | Çıktı |
|-----|-------|-------|
| PDF rapor | "Emlak analizi PDF'ini oluştur" | minimax-pdf skill |
| Excel analizi | "Maliyet analizini Excel'de yap" | minimax-xlsx skill |
| Word belgesi | "Teklif dökümanı hazırla" | minimax-docx skill |
| Sunum | "Prezentasyon hazırla" | pptx-generator skill |

### Örnek Komutlar

```
"Emlak pazarı raporunu PDF olarak oluştur"
"Finansal projeksiyonları Excel'e dök"
"Investor deck için sunum hazırla"
"Rakip analizi dökümanını Word olarak yaz"
```

---

## 6. Karar ve Ders Kaydetme

### Karar Almak

```
"Platform seçimi için karar verdik: Sahibinden ile devam edeceğiz"
```

Claude Code otomatik olarak `decisions/` klasörüne kaydeder.

### Ders Çıkarmak

Bir hata veya öğrenilen ders olduğunda:

```
"Bugün şunu öğrendik: Anket soruları yeterince spesifik değilmiş"
```

Claude Code otomatik olarak `lessons/` klasörüne kaydeder.

---

## 7. Sentez Oluşturma

Birden fazla raporu birleştirmek için:

```
"Emlak pazarı hakkında tüm araştırmalarımızı sentezle"
"Tek bir raporda Türkiye emlak piyasası analizini birleştir"
```

Claude Code:
1. İlgili raporları bulur
2. Karşılaştırma tablosu oluşturur
3. `syntheses/` klasörüne kaydeder

---

## 8. Obsidian'da Görüntüleme

Vault'u Obsidian'da aç:

1. Obsidian'ı aç
2. `d:\Projects\Marketing` klasörünü vault olarak seç
3. Artık tüm wiki sayfalarına erişebilirsin

### Obsidian Özellikleri

- **Graph View**: Sayfalar arası ilişkileri görselleştirir
- **Backlinks**: Bir sayfaya kimler referans vermiş gör
- **Tags**: Konuları filtrele

---

## 9. Önemli Kurallar

### Zorunluluklar

1. **Skill/Agent Kullanımı:** Uygun skill veya agent varsa KULLANILMALIDIR. "Bu basit iş" mazereti kabul edilmez.

2. **Web Araması:** İnternetten bilgi gerektiğinde `searxng MCP` KULLANILMALIDIR.

3. **Kaynak Referansı:** Her iddia bir kaynağa referans vermelidir (ham veri için `[[raw/...]]`, sohbet için session referansı).

4. **Çapraz Referans:** Yeni bilgi eklerken mevcut sayfalarla bağlantı kur.

### Çalışma Prensibi

```
raw/ klasörüne veri → Claude Code okur → reports/ wiki sayfaları oluşur
Sohbet → "raporla" → reports/chats/ özetlenir
index.md ve log.md güncellenir
```

---

## 10. Hızlı Komut Listesi

| İşlem | Komut Örneği |
|-------|--------------|
| Araştırma yap | "Emlak piyasası trendlerini araştır" |
| Ham veri ekle | "raw/competitors/ klasörüne X.pdf ekledim" |
| Raporlaştır | "raporla" / "sohbeti raporla" |
| Sorgula | "Hangi kararlar aldık?" / "X hakkında ne biliyoruz?" |
| Sentez yap | "Tüm emlak verilerini birleştir" |
| Belge oluştur | "PDF rapor hazırla" / "Excel analizi yap" |
| Karar kaydet | "Şunu kararlaştırdık: ..." |
| Ders kaydet | "Şunu öğrendik: ..." |

---

## 11. Örnek İş Akışı

### Senaryo: Emlak Pazarı Araştırması

**1. Sohbet başlat:**
```
"Emlak sektöründe pazar fırsatlarını araştıralım"
```

**2. Araştırma yap (searxng MCP otomatik):**
```
"Türkiye emlak piyasası büyüklüğü nedir?"
"Rakip platformları araştır"
```

**3. Sohbeti bitir ve raporla:**
```
"tamam yeter, raporla"
```

**4. Sonuç:**
- `reports/chats/2026-05-03-emlak-arastirma.md` oluşur
- Entity, concept, decision, lesson çıkarılır
- index.md ve log.md güncellenir

### Senaryo: Dış Veri Analizi

**1. PDF koy:**
`raw/competitors/sahibinden_analizi.pdf` dosyasını klasöre koy.

**2. Haber ver:**
```
"raw/competitors/ klasörüne sahibinden analizi PDF'i ekledim"
```

**3. Otomatik işlenir:**
- Rapor `reports/competitors/`a yazılır
- Entity'ler çıkarılır (Sahibinden A.Ş.)
- Concept'ler çıkarılır (market-share, vs.)

---

## Sorun Yaşarsan

1. **"Doğru dosyayı bulamıyorum"** → index.md'ye bak
2. **"Eskiden konuştuklarımı hatırlamıyor"** → "raporla" komutunu kullan
3. **"Yeni bilgi eklemek istiyorum"** → raw/ klasörüne koy ve haber ver
4. **"Tam rapor istiyorum"** → Hangi tür? (PDF/Excel/Word) belirt

---

## İletişim Formatı

Claude Code ile konuşurken net ol:

- **İşlem istemek:** "Yap" veya "Oluştur" ile başla
- **Bilgi istemek:** Soru sor
- **Araştırma istemek:** "Araştır" veya "İncele" ile başla
- **Kayıt istemek:** "Şunu kaydet" veya "Şöyle bir karar aldık" de

**Örnekler:**
- "Emlak fiyatları hakkında araştırma yap ve raporla"
- "raw/financials/ klasörüne gelen Excel'i analiz et"
- "Sahibinden için competitor analizi PDF'i oluştur"
- "Mevcut tüm kararlarımızı listele"