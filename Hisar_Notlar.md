# PoliSoft Teklif & Yenileme Veritabanı Hiyerarşisi

Bu doküman, `fncAltTeklifKaydet` fonksiyonu, `pysdonem` tablosu, `fnc_get_surecdurumu` fonksiyonu ve `vwpolice` view'i üzerinden çıkarılan **teklif kayıt anatomisi**, **satış durumu mantığı** ve **raporlama hiyerarşisini** özetler.

---

## 1. Teklif Kayıt Hiyerarşisi (`fncAltTeklifKaydet`)

### 1.1. Merkez Tablo (Kayıt Başlangıcı)
Her şey **`pyshareket`** tablosuna yeni bir satır atılmasıyla başlar (`poz = 5`). Bu satırdan dönen `AUTO_INCREMENT` ID (**`hid` / `intHareketID`**), geri kalan tüm alt tabloları birbirine bağlayan anahtardır.

### 1.2. Kaynak Poliçe Bağlantısı (`yer`, `pid` ve `epid` Kuralı)
`pyshareket` ve `pysdonem` kayıtlarının hangi poliçeye ait olduğu `yer` kolonuna göre ikiye ayrılır:

* **`yer = 0` (`pid` dolu, genelde `epid = 0`):** İç poliçe (`police.poli_id`) — pratikte **yenileme / mevcut portföy** üzerinden çalışılan teklif.
* **`yer = 1` (`epid` dolu, genelde `pid = 0`):** Dış poliçe (`dispolice.id`) — pratikte **dış poliçe / yeni iş (transfer)** üzerinden çalışılan teklif.

### 1.3. `hid` Üzerinden Bağlanan Alt Tablolar
Oluşan `intHareketID` (`hid`), aynı anda şu gruplara dağılır:

| Tablo Grubu | Tablo Adı | Bağlantı Anahtarı | Görevi |
| :--- | :--- | :--- | :--- |
| **Branş / Kaynak** | **`phdetay`** | `phdetay.hid = pyshareket.id` | Ara branşı (`arabrans`) ve türediği ana hareketi (`ohid`) tutar. |
| **Şirket Seçimi** | **`pysteklif`** | `pysteklif.hid = pyshareket.id` | Temsilcinin yetkili olduğu sigorta şirketlerini (`skod`) bağlar. |
| **Fiyat Kuyruğu** | **`ops_havuz`** | `ops_havuz.hid = pyshareket.id` | Otomatik teklif/fiyat çalışması için aktif şirketleri kuyruğa atar. |
| **Teklif İçeriği** | **`tk_teminat` / `tk_indirim` / `tk_aciklama`** | `.hid = pyshareket.id` | Teklifin genel/standart teminat, indirim ve açıklamalarını tutar. |
| **Şirket İçeriği** | **`ops_ptt` / `ops_pit` / `ops_pat`** | `.hid = pyshareket.id` | Aynı teminat, indirim ve açıklamaların şirket (`skod`) bazlı karşılıklarını tutar. |

### 1.4. Kaynak Tekliften Veri Taşıma (Son Adım)
* Fonksiyon son olarak **`phdetay.ohid`** (`pKaynakHareketID`) üzerinden eski/ana teklifteki bazı özel değerleri (`ops_nesne` eşleşmesiyle) bulur ve yeni açılan `hid`'in `tk_teminat`, `tk_indirim`, `ops_ptt` ve `ops_pit` satırlarını **`UPDATE`** eder.

---

## 2. Raporlama & Satış Durumu Hiyerarşisi (`pysdonem` Merkezli)

> **Not:** `fncAltTeklifKaydet` sadece alt teklif açma adımını yapar; içinde **poliçeleşme (satış) detayı yoktur**. Poliçeleşme takibi için **`pysdonem`** ve **`police` (`yeniid`)** kullanılır.

### 2.1. Çıkış Tablosu: `pysdonem`
* **Primary Key:** `(pid, donem, epid, yer)` — dönem başına her poliçe/dış poliçe için **tek satır** tutar.
* **İndexler:** `donem`, `poz`, `yer`, `pid`, `epid`, `temsilci`, `aktif`, `pozisyon` vb.
* **Önemli Kolonlar:**
  * `poz` / `pozisyon`: Süreç ve satış statüsü.
  * `pdskod` / `pdpno` / `pdzno` / `pdyno`: Poliçeleşen şirketin kodu, poliçe no, zeyil no ve yenileme no bilgileri
