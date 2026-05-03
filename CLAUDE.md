# CLAUDE.md — EmlakDefter Bilgi Sistemi

## Amac

Bu vault, EmlakDefter projesinin **hafızasıdır**. Her araştırma, sohbet, karar ve bulgu burada saklanır. Böylece ileride herhangi bir soru sorulduğunda veya işlem yapıldığında, tüm önceki çalışmalara bakılarak bilgiye dayalı ilerlenebilir.

**Kural:** Bu sistem HİÇBİR ŞEYİ UNUTMAZ.

**Zorunluluk:** Görevlerde uygun skill veya agent varsa KULLANMAK ZORUNLUDUR. "Bu skill burada gerekmez", "bu basit bir iş" gibi mazeretler kabul edilmez. Skill kullanmamak için %1 bile ihtimal varsa, skill'i kontrol et ve uygunsa kullan. Kullanıcı doğrudan bir skill veya agent istemese bile, iş gerektiriyorsa ilgili skill/agent otomatik olarak devreye girer.

**Web Araması Zorunluluğu:** İnternet üzerinden araştırma, bilgi bulma veya herhangi bir konuda web araması yapılması gerektiğinde **searxng MCP kullanılmalıdır**. Kullanıcı "internette araştır", "web'de araştır", "şunu araştır" veya benzeri bir istekte bulunduğunda, ya da bir konu hakkında güncel bilgiye ihtiyaç duyulduğunda, bu MCP kullanılana kadar araştırma tamamlanmış sayılmaz. Bu kural esnek değildir — mazeret kabul edilmez.

---

## Mimari

```
raw/                              ← GİRİŞ (ham veriler)
    ├── surveys/              # Pazar araştırmaları, anket sonuçları
    ├── financials/           # Finansal veriler, Excel dosyaları
    ├── research/             # Genel araştırma notları
    └── competitors/          # Rakip analizleri

Proje.session.jsonl              ← SESSION (Claude Code proje klasörü)

reports/                           ← ÇIKIŞ (wiki sayfaları)
    ├── competitors/
    ├── surveys/
    ├── financials/
    ├── research/
    └── chats/                 # Sohbet araştırmalarının özetleri

entities/                          # Şirket, kişi, ürün, yer varlıkları
decisions/                         # Alınan kararlar (1 karar = 1 dosya)
lessons/                           # Öğrenilen dersler, sorunlar, kök neden
concepts/                          # TAM, SAM, SOM, trend, segment, KPI
syntheses/                         # Üst düzey sentezler, karşılaştırmalar
index.md                           # İçerik kataloğu (TÜMÜNÜ indexler)
log.md                             # Zaman damgalı işlem kayıtları
```

**Session JSONL Konumu:** `C:\Users\kocak\.claude\projects\D--Projects-Marketing\`
En son değiştirilen `.jsonl` dosyası = aktif session.

---

## Dosya Türlerine Göre İşleme

| Tür | Kullanım | Çıktı Klasörü |
| --- | --- | --- |
| Excel (.xlsx, .xls) | `minimax-xlsx` skill | `reports/financials/` + `concepts/` |
| PDF (.pdf) | `minimax-pdf` skill | `reports/research/` veya `reports/competitors/` |
| Word (.docx, .doc) | `minimax-docx` skill | `reports/sources/` |
| JSONL — Aktif Session | "raporla" komutuyla | `reports/chats/` |
| Markdown (.md) | Doğrudan oku | Uygun klasöre özet |
| Text (.txt) | Doğrudan oku | Uygun klasöre özet |
| CSV (.csv) | Excel olarak işle | `minimax-xlsx` skill |

### Chat JSONL Formatı

Session JSONL'de her satır bir JSON object, tek bir mesajı temsil eder:

```json
{"speaker": "user", "content": "Emlak fiyatları hakkında ne düşünüyorsun?", "timestamp": "2026-05-03T10:00:00"}
{"speaker": "assistant", "content": "Emlak piyasasında birkaç trend var...", "timestamp": "2026-05-03T10:01:00"}
```

**Kullanım:** "raporla" komutuyla birlikte aktif session JSONL okunur.

---

## Kaynak Kategorileri ve Çıktı Klasörleri

| Kategori | Kaynak Türü | Ham Veri Konumu | Rapor Çıktısı |
| --- | --- | --- | --- |
| `surveys/` | Anket/pazar araştırması | `raw/surveys/` | `reports/surveys/` |
| `financials/` | Finansal veri | `raw/financials/` | `reports/financials/` |
| `research/` | Genel araştırma | `raw/research/` | `reports/research/` |
| `competitors/` | Rakip analizi | `raw/competitors/` | `reports/competitors/` |

---

## INGEST Workflow (Ham Veri İşleme)

`raw/` klasörüne ham veri eklendiğinde aşağıdaki adımları takip et.

### Adım 1: Dosyayı oku
```
raw/<kategori>/<dosya> dosyasını oku
```

### Adım 2: Kategori belirle
Yukarıdaki tabloya göre kategoriyi tespit et.

### Adım 3: Rapor sayfası oluştur

```markdown
---
title: <Başlık>
tags: [<tag1>, <tag2>]
source: raw/<kategori>/<dosya>
date: YYYY-MM-DD
status: active
type: <research|competitor|survey|financial>
---

# <H1 Başlık>

## Detaylı Rapor
<Dosyanın ana içeriği>

## Anahtar Bulgular
- <Bulgu 1>
- <Bulgu 2>

## Çıkarılan Kavramlar
- [[concepts/<kavram1>]] — <kısa açıklama>
- [[concepts/<kavram2>]] — <kısa açıklama>

## Kararlar
- [[decisions/<karar1>]]

## Açık Konular
- <Açık konu 1>

## Kaynaklar
- [[raw/<kategori>/<dosya>]]

## İlgili
- [[<ilgili sayfa>]]
```

### Adım 4: Entity çıkar (varsa)
Şirket, kişi, ürün, yer varsa → `entities/<isim>.md` oluştur/güncelle.

**Entity Template:**
```markdown
---
name: <Varlık Adı>
type: <company|person|product|place>
description: <Kısa açıklama>
relationships: [<ilişkili entity>, <ilişkili entity>]
discovered_date: YYYY-MM-DD
source: raw/<kategori>/<dosya>
---

# <Varlık Adı>

## Detay
<Detaylı açıklama>

## İlişkiler
- [[entities/<ilişkili>]] — <ilişki açıklaması>

## Kaynak
- [[raw/<kategori>/<dosya>]]

## İlgili
- [[reports/<ilgili-rapor>]]
- [[concepts/<ilgili-kavram>]]
```

**Entity Türleri:**

- `company` — Şirket, marka, kuruluş
- `person` — Kişi, yönetici, uzman
- `product` — Ürün, hizmet, platform
- `place` — Şehir, bölge, ülke

**Kural:** Aynı isimde entity varsa mevcut dosyayı güncelle, yeni dosya oluşturma.

### Adım 5: Kavram çıkar (varsa)
TAM, SAM, SOM, trend, segment, market-share, KPI gibi kavramlar → `concepts/<kavram>.md` oluştur/güncelle.

**Concept Template:**
```markdown
---
name: <Kavram Adı>
domain: <finans|emlak|teknoloji|pazarlama|...>
definition: <Kavramın tanımı>
related_concepts: [<ilişkili kavram>, <ilişkili kavram>]
discovered_date: YYYY-MM-DD
source: raw/<kategori>/<dosya>
---

# <Kavram Adı>

## Tanım
<Kavramın detaylı açıklaması>

## Kullanım Alanları
- <Kullanım alanı 1>

## İlişkili Kavramlar
- [[concepts/<ilişkili>]] — <ilişki açıklaması>

## Kaynak
- [[raw/<kategori>/<dosya>]]

## İlgili Raporlar
- [[reports/<ilgili-rapor>]]
```

**Kural:** Aynı isimde kavram varsa mevcut dosyayı güncelle, `related_concepts` ve `source` alanlarına ekleme yap.

### Adım 6: Karar çıkar (varsa)
Alınan kararlar → `decisions/<karar>.md` oluştur.

**Decision Template:**
```markdown
---
decision: <Karar özeti>
context: <Kararın alındığı bağlam>
date: YYYY-MM-DD
stakeholders: [<karar veren>, <etkilenen>]
consequences: <Kararın olası sonuçları>
source: raw/<kategori>/<dosya>
---

# <Karar Özeti>

## Bağlam
<Karar neden alındı>

## Sonuçlar
<Kararın sonuçları>

## İlgili
- [[reports/<ilgili-rapor>]]
- [[concepts/<ilgili-kavram>]]
```

**Kural:** Kararlar atomiktir — her karar tek dosya. Aynı konuda yeni karar alınırsa yeni dosya oluştur.

### Adım 7: Ders çıkar (varsa)
Öğrenilen ders, sorun, kök neden analizi → `lessons/<ders>.md` oluştur.

**Lesson Template:**
```markdown
---
situation: <Yaşanan durum>
outcome: <Sonuç>
root_cause: <Kök neden>
lesson: <Öğrenilen ders>
date: YYYY-MM-DD
source: raw/<kategori>/<dosya>
---

# <Ders Başlığı>

## Durum
<Ne oldu>

## Sonuç
<Ne oldu>

## Kök Neden
<Neden oldu>

## Öğrenilen Ders
<Ne öğrenildi>

## Kaynak
- [[raw/<kategori>/<dosya>]]

## İlgili
- [[lessons/<ilişkili-ders>]]
- [[decisions/<ilişkili-karar>]]
```

### Adım 8: index.md güncelle

Her yeni içerik için **tek satır** ekle:

```markdown
## Sources
- [[reports/<kategori>/<YYYY-MM-DD>-<slug>]] — <kısa açıklama>

## Entities
- [[entities/<isim>]] — <type>: <kısa açıklama>

## Concepts
- [[concepts/<kavram>]] — <domain>: <kısa açıklama>

## Decisions
- [[decisions/<karar>]] — <date>: <kısa açıklama>

## Lessons
- [[lessons/<ders>]] — <date>: <kısa açıklama>

## Syntheses
- [[syntheses/<sentez>]] — <date>: <kısa açıklama>
```

**Kural:** Format `—` ile ayrılmış iki bölümden oluşur. Tarih sadece Decisions/Lessons/Syntheses'de açıklamadan önce gelir.

**Örnekler:**

- `[[reports/competitors/2026-05-02-rakip-x]] — Rakip X pazar payı ve güçlü/zayıf yönleri`
- `[[entities/emlak-defter]] — company: EmlakDefter emlak değerleme platformu`
- `[[concepts/tam]] — finans: Topel Addressable Market — bir pazardaki toplam harcama potansiyeli`

### Adım 9: log.md'ye kayıt ekle

```
## [YYYY-MM-DD] ingest | <slug>
- **Source:** [[reports/<kategori>/<slug>]] (oluşturuldu)
- **Entities:** [[entities/<isim1>]], [[entities/<isim2>]] (güncellendi/oluşturuldu)
- **Concepts:** [[concepts/<kavram1>]], [[concepts/<kavram2>]] (güncellendi/oluşturuldu)
- **Decisions:** [[decisions/<karar>]] (oluşturuldu)
- **Lessons:** [[lessons/<ders>]] (oluşturuldu)
```

**Kural:** Oluşturulan her şey ayrı satırda, aksiyon sözcüğü ile (oluşturuldu/güncellendi) belirtilir.

---

## CHAT Workflow (Sohbet Araştırması)

### Raporla Komutu

"raporla", "sohbeti raporla" veya "rapor yap" dediğinde:

### Adım 1: Aktif session JSONL'ini bul

Claude Code proje klasöründe **en son değiştirilen JSONL dosyası** her zaman aktif session'dur.

```
C:\Users\kocak\.claude\projects\D--Projects-Marketing\
```

Komut: `ls -lt *.jsonl | head -1` — en son değiştirilen dosyayı verir.

### Adım 2: JSONL'i oku ve analiz et

Her satırı oku, speaker, timestamp, content bilgilerini çıkar.
- Katılımcıları tespit et (user/assistant)
- Ana konuyu ve amacı belirle
- Verilen kararları, tartışılan kavramları, açık kalan soruları not et

### Adım 3: Chat raporu oluştur

```markdown
---
title: <Sohbet Konusu>
tags: [<tag1>, <tag2>]
source: <session JSONL dosya adı>
date: YYYY-MM-DD
participants: [<katılımcı1>, <katılımcı2>]
status: active
type: chat
---

# <Sohbet Konusu>

## Oturum Bilgileri
- **Tarih:** YYYY-MM-DD
- **Katılımcılar:** <katılımcılar>
- **Amaç:** <sohbet amacı>

## Konuşma Özeti
<Bir paragraf özet — ne tartışıldı, hangi sonuçlara varıldı>

## Ana Kararlar
- [[decisions/<karar1>]] — <karar özeti>
- [[decisions/<karar2>]] — <karar özeti>

## Tartışılan Kavramlar
- [[concepts/<kavram1>]] — <kısa açıklama>
- [[concepts/<kavram2>]] — <kısa açıklama>

## Açık Konular
- <Açık soru 1>
- <Açık soru 2>

## Kaynak
- Session: `<JSONL dosya adı>` (aktif session'dan)

## İlgili
- [[reports/<ilgili-rapor>]]
- [[syntheses/<ilgili-sentez>]]
```

### Adım 4: Chat'ten Entity çıkar (varsa)

Sohbette geçen şirket, kişi, ürün, yer varsa → `entities/<isim>.md` oluştur/güncelle.

### Adım 5: Chat'ten Kavram çıkar (varsa)

Tartışılan yeni kavramlar varsa → `concepts/<kavram>.md` oluştur/güncelle.

### Adım 6: Chat'ten Karar çıkar (varsa)

Alınan kararlar varsa → `decisions/<karar>.md` oluştur.

### Adım 7: Chat'ten Ders çıkar (varsa)

Öğrenilen ders varsa → `lessons/<ders>.md` oluştur.

### Adım 8: index.md güncelle

Chat raporu için tek satır ekle:

```markdown
### Chats
- [[reports/chats/<YYYY-MM-DD>-<slug>]] — <kısa açıklama>
```

### Adım 9: log.md'ye kayıt ekle

```markdown
## [YYYY-MM-DD] chat | <slug>
- **Chat Report:** [[reports/chats/<slug>]] (oluşturuldu)
- **Entities:** [[entities/<isim>]] (güncellendi/oluşturuldu)
- **Concepts:** [[concepts/<kavram>]] (güncellendi/oluşturuldu)
- **Decisions:** [[decisions/<karar>]] (oluşturuldu)
```

---

## SYNTHESIS Workflow (Sentez Oluşturma)

Birden fazla rapor/kaynaktan sentez oluşturulacak:

### Adım 1: Kaynakları belirle
Hangi raporlar/kaynaklar sentezde kullanılacak?

### Adım 2: Sentez dosyası oluştur

```markdown
---
title: <Sentez Başlığı>
tags: [<tag1>, <tag2>]
date: YYYY-MM-DD
status: active
type: synthesis
sources:
  - [[reports/<rapor1>]]
  - [[reports/<rapor2>]]
  - [[reports/chats/<chat-raporu>]]
---

# <Sentez Başlığı>

## Genel Bakış
<Bu sentezin amacı ne>

## Temel Bulgular
<Öne çıkan bulgular>

## Kaynaklar Arası Karşılaştırma
| Konu | Kaynak 1 | Kaynak 2 |
|------|----------|----------|
| <konu> | <bulgu> | <bulgu> |

## Sonuç
<Çıkarımlar, öneriler>

## Kaynaklar
- [[reports/<rapor1>]]
- [[reports/<rapor2>]]
- [[reports/chats/<chat-raporu>]]

## İlgili
- [[concepts/<kavram>]]
- [[decisions/<karar>]]
```

### Adım 3: index.md ve log.md güncelle

---

## Terminoloji

- **raw/:** Kaynak dosyalarının konulduğu klasör
- **Entity:** Şirket, kişi, ürün, yer gibi varlıklar
- **Concept:** TAM, SAM, SOM, trend, segment, KPI gibi kavramlar
- **Decision:** Alınan karar, bağlamı, sonuçları
- **Lesson:** Öğrenilen ders, sorun, kök neden analizi
- **Synthesis:** Birden fazla kaynaktan yapılan sentez
- **INGEST:** Ham veriden rapor üretme süreci
- **CHAT:** Sohbet araştırmasından özet rapor üretme süreci

---

## index.md Örnek Formatı

```markdown
# İçerik Kataloğu

## Sources

### Surveys
- [[reports/surveys/2026-05-01-emlak-anketi]] — Emlak tercihleri anket sonuçları

### Competitors
- [[reports/competitors/2026-05-01-rakip-x]] — Rakip X pazar payı analizi

### Research
- [[reports/research/2026-04-28-emlak-trendleri]] — 2026 emlak trendleri

### Chats
- [[reports/chats/2026-05-03-pazar-analizi]] — Emlak pazarı hakkında araştırma sohbeti özeti

## Entities
- [[entities/emlak-defter]] — company: EmlakDefter değerleme platformu
- [[entities/sahibinden]] — company: Sahibinden.com emlak platformu

## Concepts
- [[concepts/tam]] — finans: Toplam adreslenebilir pazar büyüklüğü
- [[concepts/market-share]] — pazarlama: Pazar payı hesaplama yöntemi

## Decisions
- [[decisions/2026-04-28-platform-secimi]] — 2026-04-28: Rakip analizi için Sahibinden seçildi

## Lessons
- [[lessons/2026-04-15-anket-hatasi]] — 2026-04-15: Anket soruları yeterince spesifik değilmiş

## Syntheses
- [[syntheses/2026-05-01-emlak-ekosistemi]] — 2026-05-01: Türkiye emlak pazarı genel analizi
```

---

## log.md Örnek Formatı

```markdown
# İşlem Kayıtları

## [2026-05-03] ingest | emlak-raporu
- **Source:** [[reports/research/2026-05-03-emlak-raporu]] (oluşturuldu)
- **Entities:** [[entities/emlak-defter]] (güncellendi), [[entities/sahibinden]] (güncellendi)
- **Concepts:** [[concepts/tam]] (güncellendi), [[concepts/market-share]] (oluşturuldu)
- **Decisions:** (yeni karar yok)
- **Lessons:** (yeni ders yok)

## [2026-05-03] chat | pazar-analizi
- **Chat Report:** [[reports/chats/2026-05-03-pazar-analizi]] (oluşturuldu)
- **Entities:** [[entities/emlak-defter]] (güncellendi)
- **Concepts:** [[concepts/emlak-trendi]] (oluşturuldu)
- **Decisions:** [[decisions/2026-05-03-arastirma-yontemi]] (oluşturuldu)

## [2026-05-01] synthesis | emlak-ekosistemi
- **Synthesis:** [[syntheses/2026-05-01-emlak-ekosistemi]] (oluşturuldu)
- **Sources:** 3 kaynak sentezlendi
```

---

## Wiki Kullanımı

Bu vault bir **wiki** olarak tasarlanmıştır. Obsidian'da açıldığında:

- **Graph View**: Sayfalar arası ilişkileri görselleştirir
- **Backlinks**: Bir sayfaya kimlerin referans verdiğini gösterir
- **Tags**: Konuları filtrelemeye olanak tanır

**Wiki kuralları:**

1. Her iddia mutlaka bir kaynağa referans vermeli (ham veri için `[[raw/...]]`, sohbet için session referansı)
2. Yeni bilgi eklendiğinde mevcut sayfalarla çapraz referans yap
3. Çelişkiler işaretlenir, asla silinmez
4. Sayfalar arşivlenir (status: active → archived), asla silinmez

**`llm-wiki` skillini kullan** — ham veri eklendiğinde, bilgi sorgulandığında veya wiki bakımı yapıldığında bu skill otomatik olarak devreye girer.

---

## Kullanılabilecek Agent'lar & Skiller

Bu projede kullanılabilen agent ve skill'ler hakkında detaylı bilgi: [[agents_skills_info.md]]

**Agent'lar:**

- **startup-analyst** — Erken aşama startup'lar için iş analisti; TAM/SAM/SOM, finansal projeksiyon, rekabet analizi ve ekip planlaması konularında uzman.
- **business-analyst** — Veri odaklı karar alma uzmanı; dashboard oluşturma, KPI geliştirme, istatistiksel analiz ve data visualization konularında uzman.
- **customer_support** — AI destekli müşteri desteği uzmanı; chatbot geliştirme, ticket routing, sentiment analysis ve omnichannel destek konularında uzman.
- **sales-automator** — Satış otomasyon uzmanı; cold email sequence, follow-up scheduling ve teklif şablonları oluşturma konularında uzman.
- **content-marketer** — İçerik pazarlama stratejisti; SEO optimizasyonu, sosyal medya stratejisi, email marketing ve content distribution konularında uzman.
- **search-specialist** — Web araştırma uzmanı; advanced arama teknikleri, bilgi sentezleme ve fact-checking konularında uzman.
- **project-idea-validator** — Startup fikir validasyonu uzmanı; Y Combinator tarzı brutal honesty ile idea pressure-test, competitor teardown ve market validation yapar.
- **ux-researcher** — Kullanıcı araştırması uzmanı; user interviews, usability testing, persona development ve A/B test analysis konularında uzman.

**Skiller:**

- **market-sizing-analysis** — TAM/SAM/SOM hesaplama metodolojileri; top-down, bottom-up ve value theory yaklaşımları sağlar.
- **startup-financial-modeling** — 3-5 yıllık finansal model rehberi; gelir projeksiyonları, maliyet yapıları, nakit akışı ve senaryo analizleri içerir.
- **team-composition-analysis** — Organizasyonel tasarım rehberi; aşama bazlı ekip büyüklüğü, rol önerileri ve kompanzasyon benchmark'ları sağlar.
- **competitive-landscape** — Rekabet analizi framework'leri; Porter's Five Forces, Blue Ocean Strategy ve go-to-market stratejisi geliştirme araçları sağlar.
- **startup-metrics-framework** — Startup metrikleri rehberi; SaaS, marketplace, consumer ve B2B metrikleri için hesaplama ve takip yöntemleri sağlar.
- **data-storytelling** — Veri hikayesi anlatma teknikleri; problem-solution, trend ve comparison hikayesi yapıları ile progressive reveal görselleştirmesi içerir.
- **kpi-dashboard-design** — KPI dashboard tasarım pattern'leri; strategic/tactical/operational üç katmanlı KPI yapısı ve dashboard layout önerileri sağlar.
- **minimax-pdf** — PDF oluşturma skill'i; sıfırdan profesyonel PDF, form doldurma ve mevcut belgeleri PDF'e dönüştürme işlemleri yapar.
- **minimax-xlsx** — Excel/spreadsheet işleme skill'i; .xlsx dosyaları oluşturma, düzenleme, formül onarma ve finansal modelleme yapar.
- **minimax-docx** — Word document işleme skill'i; profesyonel Word belgeleri oluşturma, düzenleme ve formatlama yapar.
- **pptx-generator** — PowerPoint sunumu oluşturma skill'i; cover, TOC, content slide'lar ve grafikler ile profesyonel sunum üretir.
- **llm-wiki** — Wiki bakım skill'i; ham veri işleme (INGEST), bilgi sorgulama (QUERY) ve sağlık kontrolü (LINT) için wiki sistemini yönetir.
- **knowledge-pipeline** — Claude Code + Obsidian ikinci beyin sistemi; kaynak dosyalarını wiki sayfalarına otomatik dönüştürür.

---

## İlgili Sayfalar

- [[index]] — İçerik kataloğu
- [[log]] — Zaman damgalı kayıtlar
- [[entities/]] — Tüm varlıklar
- [[concepts/]] — Tüm kavramlar
- [[decisions/]] — Tüm kararlar
- [[lessons/]] — Tüm dersler
- [[syntheses/]] — Tüm sentezler
