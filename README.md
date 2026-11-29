# OdakOne

**Çok kanallı satış yapan perakendeciler için tek merkezden sipariş ve stok yönetimi.**

Trendyol, Hepsiburada, kendi web siten ve mağazan: hepsinin siparişi tek ekranda,
stoğu tek yerden, kargosu otomatik.

OdakOne, **Odak** ürün ailesinin bir parçasıdır. Mağaza içi satış tarafında aynı ailenin
**OdakPOS** ürünüyle birlikte çalışacak şekilde tasarlanır.

> Ürün geliştirme aşamasında. İlerleme için [Sürüm notları](CHANGELOG.md) dosyasına bakabilirsin.

---

## Hangi sorunu çözüyor?

Birden fazla kanalda satış yapan bir işletmenin her gün yaşadıkları:

- **Fazla satış:** Son ürün mağazada satılıyor ama pazaryerinde hâlâ "stokta" görünüyor. Sipariş
  iptal ediliyor, mağaza puanı düşüyor.
- **Dağınık siparişler:** Her kanalın paneli ayrı, siparişler Excel'e elle aktarılıyor.
- **Elle hazırlanan kargo:** Her siparişin adresi kargo firmasının sistemine tek tek yazılıyor.
- **Depoda hata:** Kâğıt listeyle toplama yapılıyor, yanlış ürün gönderiliyor, iade geliyor.
- **Görünmeyen veri:** "Hangi ürün kâr ettiriyor, hangisi rafta bekliyor?" sorusunun cevabı üç ayrı
  dosyaya dağılmış.

## OdakOne ne yapıyor?

```mermaid
flowchart LR
    TY[Trendyol] <--> OS
    HB[Hepsiburada] <--> OS
    WEB[Kendi web sitesi] <--> OS
    POS[Mağaza / OdakPOS] <--> OS
    OS((OdakOne<br/>tek stok<br/>tek sipariş listesi))
    OS <--> KRG[Kargo firmaları]
    OS <--> DEPO[Depo mobil uygulaması]
    OS <--> ERP[ERP / Nebim / muhasebe]
```

1. **Sipariş gelir.** Hangi kanaldan gelirse gelsin birkaç saniye içinde tek listede görünür.
2. **Stok her yerde düşer.** Son ürün satıldığında diğer bütün kanallarda otomatik olarak "tükendi" olur.
3. **Depo telefondan toplar.** Barkod okutularak toplanır; yanlış ürün okutulursa uygulama uyarır.
4. **Kargo kendiliğinden hazırlanır.** Etiket basılır, takip numarası pazaryerine iletilir.
5. **Muhasebe beklemez.** Satış ERP'ye ve muhasebeye otomatik işlenir.

## Kimler için?

- Ayda yüzlerce ile binlerce sipariş alan, birden fazla kanalda satan **KOBİ e-ticaret satıcıları**
- Hem mağazası hem online satışı olan, ERP kullanan **perakende zincirleri**
- Ürünü kendi müşterilerine sunmak isteyen **e-ticaret ajansları** (white-label)

---

## Teknik özet

| Alan | Teknoloji |
|---|---|
| Backend | .NET 10, ASP.NET Core Web API |
| Veritabanı | PostgreSQL (ana), SQL Server (ERP entegrasyonu: T-SQL, stored procedure) |
| Kimlik ve yetki | JWT, rotating refresh token, yetki tabanlı erişim |
| Yönetim paneli | Next.js, React, TypeScript, TanStack Query, Tailwind CSS |
| Mobil | React Native / Expo (depo uygulaması) |
| Mesajlaşma | RabbitMQ, transactional outbox, webhook'lar |
| Altyapı | Docker, GitHub Actions CI/CD, Linux ve Windows Server/IIS |
| Gözlemlenebilirlik | Serilog, Seq, health check |
| Test | xUnit, Testcontainers ile gerçek veritabanına karşı entegrasyon testleri |

### Öne çıkan mühendislik kararları

**Fazla satışa karşı stok eşzamanlılığı.** Birden fazla kanal aynı ürünün son adedini aynı anda
satmaya çalışabilir. Stok satırları optimistic concurrency ile korunuyor ve çakışan işlemler güncel
veriyle otomatik olarak yeniden deneniyor. Veritabanı kısıtları stoğun eksiye düşmesini ayrıca
engelliyor. Bu davranış, aynı anda 20 satış isteği gönderen bir testle doğrulanıyor.

**Değiştirilemez stok defteri.** Stok doğrudan güncellenmiyor; her değişiklik geri alınamaz bir
hareket kaydı olarak yazılıyor. "Bu stok neden 3?" sorusunun cevabı her zaman var: kim, ne zaman,
hangi siparişle değiştirdi.

**Çok kiracılı veri izolasyonu.** Her müşteri firma yalnızca kendi verisini görebiliyor. İzolasyon üç
katmanda uygulanıyor: her sorguya otomatik eklenen filtre, yazma sırasında yapılan kontrol ve bunları
doğrulayan testler.

**Oturum güvenliği.** Kısa ömürlü access token'lar ve her kullanımda yenilenen refresh token'lar
kullanılıyor. Çalınmış bir token tekrar kullanılırsa o oturum tamamen sonlandırılıyor. Token'lar
veritabanında yalnızca hash olarak saklanıyor. Giriş denemelerine hız sınırı uygulanıyor.

**Secure by default.** Her uç nokta varsayılan olarak kimlik doğrulama gerektiriyor. Yetkiler rollere
değil izinlere bağlı. Hata cevapları standart formatta (RFC 9457) ve iç detay sızdırmıyor.

### Mimari

```mermaid
flowchart TB
    subgraph Clients[İstemciler]
        Panel[Yönetim paneli]
        Mobile[Depo mobil uygulaması]
    end
    subgraph Core[OdakOne API]
        Api[HTTP katmanı<br/>yetki, doğrulama, hata yönetimi]
        App[Uygulama katmanı<br/>kullanım senaryoları]
        Domain[Domain<br/>iş kuralları]
        Infra[Altyapı<br/>veritabanı, kimlik, entegrasyonlar]
    end
    Clients --> Api --> App --> Domain
    Infra --> App
    Infra --> PG[(PostgreSQL)]
    Infra --> Ext[Pazaryerleri, kargo, ERP]
```

---

## Yol haritası

| Faz | Kapsam | Durum |
|---|---|---|
| 1 | Temel: çok kiracılı yapı, kimlik doğrulama, katalog, stok defteri, CI | Tamamlandı |
| 2a | Siparişler: satış kanalları, sipariş durumları, stok rezervasyonu | Tamamlandı |
| 2b | Pazaryeri entegrasyonu (Trendyol) ve otomatik sipariş/stok senkronizasyonu | Tamamlandı |
| 2c | Yönetim panelinin ilk sürümü: özet, siparişler, stok, kanallar | Tamamlandı |
| 3a | Nebim V3 benzeri ERP: katalog ve stok hareketlerinin ERP'den alınması (SQL Server, T-SQL) | Tamamlandı |
| 3b | Online satışların ERP'ye yazılması, panelde ERP ekranı | Tamamlandı |
| 4a | Olay tabanlı anlık senkronizasyon: mesaj kuyruğu (RabbitMQ), transactional outbox, webhook'lar | Tamamlandı |
| 4b | Kargo entegrasyonu: etiket, takip numarası, takip numarasının pazaryerine bildirilmesi | Tamamlandı |
| 5a | Yönetim paneli: ürün, depo ve ekip yönetimi, panelden stok girişi | Tamamlandı |
| 5b | Raporlar, fazla satış ve hatalı mesaj ekranları | Tamamlandı |
| 6 | Depo mobil uygulaması (Expo): barkodla toplama, stok sorgu, mal kabul | Tamamlandı |
| 7 | Akıllı asistan, canlıya alma (Docker/Linux ve IIS/Windows Server) | Planlandı |

---

## Kaynak kod

OdakOne ticari bir üründür ve kaynak kodu **private** bir repoda tutulur.

İşe alım sürecindeysen ve kodu incelemek istiyorsan bana GitHub üzerinden ulaşabilirsin; sana
salt okuma erişimi tanımlarım. Ürünle ya da iş birliğiyle ilgileniyorsan yine aynı yoldan iletişime
geçebilirsin.

## Geliştirici

**Mert Katalioglu**, full stack geliştirici. GitHub profilim üzerinden ulaşabilirsin.

---

<sub>© 2026 Mert Katalioglu. Tüm hakları saklıdır. Bu repodaki içerik, açık kaynak lisansı olmadan
yayınlanmıştır; ayrıntılar için [LICENSE](LICENSE).</sub>
