name: llm-wiki
description: LLM tarafından sürekli inşa edilen ve güncellenen kalıcı, birikimli bir bilgi arşivi (persistent wiki) deseni.
---

# LLM Wiki — Kalıcı Bilgi Arşivi Deseni

## Çekirdek fikir

LLM'lerle belge çalışmanın standart yolu **RAG**'tir: belgeleri yüklersin, sorduğunda ilgili parçalar çekilir, cevap üretilir. Çalışır ama her sorguda bilgi sıfırdan keşfedilir. Hiçbir şey birikmez.

Bu skill **farklı bir yaklaşım** uygular: LLM seninle ham kaynaklar arasında **kalıcı bir wiki**yi artımlı olarak inşa eder ve bakımını yapar. Yeni kaynak eklediğinde ajan okur, çıkarımları tartışır, mevcut wiki'ye entegre eder, çelişkileri işaretler, sentezi güçlendirir.

**Kritik fark**: wiki, derlenmiş ve güncel tutulan **kalıcı, birikimli bir artefakt**tır. Çapraz-referanslar zaten oradadır. Her yeni kaynak ve her yeni soruyla wiki daha da zenginleşir.

## Rol dağılımı

| Sen | LLM |
|---|---|
| Kaynakları bulur ve toplar | Okur, özetler, dosyalar |
| Hangi soruları soracağını belirlersin | Çapraz-referansları korur |
| Analizi yönlendirirsin | Çelişkileri işaretler |
| Sonuçları okur, eleştirel düşünür | Bookkeeping (asla unutmaz, sıkılmaz) |

## Üç katman mimari

### 1. Ham kaynaklar (`raw/`)
Makaleler, PDF'ler, podcast notları — **asla değiştirilmez.**

### 2. Wiki (vault root)
LLM'in sahiplendiği markdown dosyaları. Özetler, varlık sayfaları, kavram sayfaları, sentez.

### 3. Şema (`CLAUDE.md`)
Ajana nasıl çalışacağını söyleyen doküman. **En kritik dosya.**

## Üç operasyon

### INGEST
Kaynağı okur → özet sayfası yazar → index günceller → çapraz-günceller → log'a ekler.

### QUERY
Wiki'ye soru sorarsın. Ajan ilgili sayfaları okur, sentezler. İyi cevaplar **yeni sayfa olarak geri dosyalanır**.

### LINT
Çelişkiler, stale claim'ler, orphan sayfalar kontrolü.

## Örnek vault yapısı

```
vault/
├── CLAUDE.md           # şema
├── index.md            # içerik kataloğu
├── log.md              # zamansal kayıt
├── raw/                # ham kaynaklar (DOKUNULMAZ)
├── sources/            # her ham kaynak için özet
├── entities/           # kişiler, ürünler, organizasyonlar
├── concepts/           # soyut kavramlar
├── decisions/          # kararlar ve gerekçeleri
└── syntheses/          # üst düzey sentez
```

## Neden çalışır

LLM'ler sıkılmaz, referansı güncellemeyi unutmaz, tek bir pass'te 15 dosyaya dokunabilir. **Wiki bakımlı kalır çünkü bakımın maliyeti neredeyse sıfırdır.**

## Hard rules

1. `raw/` immutable — ajan sadece okur
2. Her iddia kaynaklı
3. Çelişki silinmez, işaretlenir
4. Her operasyon log'lanır
5. Sayfa silinmez, archive edilir

---

**Alan-bağımsızdır**: yazılım projesi, doktora tezi, kitap kulübü, takım wiki'si — hepsi için aynı pattern.