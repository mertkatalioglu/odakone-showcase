# Sürüm notları

Sürümler [Semantic Versioning](https://semver.org/lang/tr/) kurallarını izler.

## [0.6.0] - Geliştiriliyor - Faz 6: Depo mobil uygulaması

### Eklenenler
- Depo personeli için telefon uygulaması (Android ve iOS, Expo ile)
- Barkodla sipariş toplama: her ürün okutulur, yanlış ürün anında uyarı ve titreşimle reddedilir
- Hem telefon kamerası hem de el terminalleri ve Bluetooth barkod okuyucular desteklenir
- Toplama kuyruğu: yarım kalan siparişler önce, sonra en eski sipariş önce
- Toplamaya başlayınca sipariş panelde "Toplanıyor" görünür; aynı siparişi iki kişi almaz
- Telefon kilitlense ya da bağlantı kopsa bile toplanan ürünler kaybolmaz
- Toplama bitince tek dokunuşla paketleme ve kargo etiketi oluşturma
- Barkodla stok sorgulama: ürün hangi depoda kaç adet, ne kadarı siparişe ayrılmış
- Mal kabul: irsaliye numarasıyla ürün okutarak stok girişi; aynı ürünü tekrar okutmak adedi artırır
- Cihaz çalıştığı depoyu hatırlar
- Oturum bilgisi telefonun güvenli kasasında saklanır; çıkış yapınca sunucuda da kapanır

## [0.5.0] - Geliştiriliyor - Faz 5: Yönetim panelinin tamamlanması

### Eklenenler: Raporlar, fazla satış ve hatalı mesajlar (Faz 5b)
- Satış raporu: ciro, sipariş sayısı, ortalama sepet, ortalama kargoya verme süresi, iptaller
- Günlük ciro grafiği (satış olmayan günler dahil) ve tablo görünümü; hazır dönemler ya da istenen tarih aralığı
- Kanallara göre satış ve en çok satan ürünler
- Rafta bekleyen stok: belirli bir süredir satmayan ürünler ve bağladığı değer; yeni gelen ürünler hariç
- Günler Türkiye saatine göre sayılır: gece yarısından sonra verilen sipariş doğru güne yazılır
- Fazla satış ekranı: rafta olmayan ama siparişe söz verilen ürünler ve bekleyen siparişler, en yeniden eskiye
- Hatalı mesajlar ekranı: tamamlanamayan entegrasyon işleri, hatanın sebebiyle birlikte
- Sebep giderilince tek tıkla yeniden gönderme (yalnızca başarısız olan iş tekrar çalışır) ya da kapatma
- Menüde dikkat isteyen işler için sayı rozetleri
- Ciro rakamlarını yalnızca yetkili roller görür

### Düzeltilenler
- Sürekli hata veren bir entegrasyon işi, yeni mesaj kuyruğu sürümlerinde (RabbitMQ 4.3+) sonsuza kadar yeniden deneniyordu; artık birkaç denemeden sonra hatalı mesajlara ayrılıyor

### Eklenenler: Ürün, depo ve ekip yönetimi (Faz 5a)
- Ürünler ekranı: arama (ad, marka, SKU, barkod), pasif ürünleri gösterme
- Panelden ürün ekleme: renk ve beden varyantları, SKU, barkod ve fiyat tek formda
- Ürün detayı: bilgileri düzenleme, varyant ekleme ve düzenleme, varyantı ya da ürünü pasifleştirme ve geri alma
- Panelden stok girişi: mal kabul, iade, çıkış ve sayım düzeltmesi; belge numarası ve notla
- Ürün sayfasında depo bazında stok ve son stok hareketleri
- Depolar ekranı: depo ekleme, yeniden adlandırma, pasifleştirme; satış kanalının ya da ERP'nin kullandığı depo yanlışlıkla kapatılamaz
- Stok ekranında depo filtresi
- Ekip ekranı: kişi ekleme, rol değiştirme, pasifleştirme
- Pasifleştirilen kişi giriş yapamaz ve açık oturumları kapanır
- Hesap sahibi korunur: rolü değiştirilemez, hesabı kapatılamaz; kimse kendi hesabını kilitleyemez

## [0.4.0] - Geliştiriliyor - Faz 4: Olay tabanlı altyapı ve kargo

### Eklenenler: Kargo entegrasyonu (Faz 4b)
- Kargo hesabı tanımlama; bilgiler şifreli saklanır
- Siparişten tek tıkla kargo etiketi: takip numarası alınır, sipariş kargoya verilir, stok düşer
- Termal etiket yazıcılar için ZPL etiket (Türkçe karakter desteği ve takip numarası barkodu)
- Aynı sipariş için ikinci kez etiket istenirse yeni gönderi açılmaz; çift tıklama çift masraf çıkarmaz
- Gönderiler otomatik takip edilir; teslim edilen sipariş kendiliğinden "Teslim edildi" olur
- Trendyol siparişlerinde takip numarası Trendyol'a otomatik bildirilir
- Geliştirme ve demo için kargo simülatörü (Yurtiçi, Aras, MNG entegrasyonları sırada)

### Eklenenler: Anlık senkronizasyon (Faz 4a)
- Stok değiştiği anda pazaryerlerine gönderilir; birkaç dakika beklemek gerekmez
- Kargolanan sipariş anında ERP'ye yazılır
- Pazaryeri webhook'ları desteklenir: yeni sipariş haber verildiği anda içe aktarılır
- Webhook'lar gizli anahtarla doğrulanır; içeriğine güvenilmez, veri her zaman pazaryeri API'sinden okunur
- Mesaj kuyruğu (RabbitMQ): her iş kendi kuyruğunda, hata veren mesajlar kaybolmaz, incelenmek üzere ayrılır
- Değişiklik ve bildirim aynı anda kaydedilir: hiçbir değişiklik bildirimsiz kalmaz, hiçbir bildirim hayali olmaz
- Zamanlanmış tam senkronizasyon güvenlik ağı olarak çalışmaya devam eder

## [0.3.0] - Geliştiriliyor - Faz 3: ERP entegrasyonu

### Eklenenler: Online siparişlerin ERP'ye yazılması ve ERP ekranı (Faz 3b)
- Kargolanan online siparişler fatura ve muhasebe için otomatik olarak ERP'ye satış siparişi olarak yazılır
- Her sipariş ERP'de tam olarak bir kez bulunur; bağlantı kopsa veya sistem yeniden başlasa bile kopya oluşmaz
- ERP'nin reddettiği bir sipariş (ör. ERP'de olmayan ürün) diğerlerini durdurmaz, raporlanır
- Sipariş detayında ERP sipariş numarası görünür
- Panelde ERP ekranı: bağlantıyı test etme, ERP depolarını eşleştirme, katalog/stok/sipariş senkronizasyonu ve geçmişi
- Stok ekranında fazla satış durumundaki ürünler işaretlenir

### Eklenenler: Nebim V3 benzeri ERP entegrasyonu (Faz 3a)
- SQL Server üzerinde çalışan ERP'ye bağlantı; bağlantı bilgisi kaydedilmeden önce doğrulanır ve şifreli saklanır
- ERP depolarını OdakOne depolarıyla eşleştirme (merkez depo, mağazalar)
- Ürün kartları, varyantlar, barkodlar ve fiyatlar ERP'den otomatik alınır; yalnızca değişenler
- Mağaza satışları, mal kabulleri ve sayımlar ERP'den stok hareketi olarak gelir; her hareket tam olarak bir kez işlenir
- OdakOne'ın ERP'ye yazdığı satışlar geri okunmaz, stok iki kez düşmez
- Mağazada satılan ürün online siparişe ayrılmışsa sistem durmaz, "fazla satış" uyarısı olarak işaretler
- ERP ve pazaryerleri aynı turda senkronize edilir: mağazadaki satış birkaç dakika içinde Trendyol stoğuna yansır
- Geliştirme ve demo için Nebim V3 benzeri ERP simülatörü (stored procedure'ler, örnek veri, mağaza hareketleri)

## [0.2.0] - Geliştiriliyor - Faz 2: Siparişler ve pazaryeri entegrasyonu

### Eklenenler: Yönetim paneli (Faz 2c)
- Web paneli: özet, siparişler, stok ve satış kanalları ekranları
- Özet ekranı: bugünkü siparişler, bekleyen işler ve kritik stok tek bakışta
- Sipariş detayı: ürünler, teslimat bilgisi, zaman çizelgesi; duruma ve yetkiye göre değişen aksiyon butonları
- Kanallar ekranından Trendyol'u bağlama, "şimdi senkronize et" ve senkronizasyon geçmişi
- Listeler kendiliğinden yenilenir; pazaryerinden gelen siparişler sayfa yenilenmeden görünür
- Güvenli tarayıcı oturumu: uzun ömürlü oturum anahtarı JavaScript'in erişemediği bir çerezde tutulur

### Eklenenler: Trendyol entegrasyonu (Faz 2b)
- Trendyol mağazasını satıcı numarası ve API anahtarlarıyla bağlama; anahtarlar kaydedilmeden önce doğrulanır
- API anahtarları şifreli saklanır ve hiçbir ekranda geri gösterilmez
- Siparişler birkaç dakikada bir otomatik içe aktarılır, istenirse "şimdi senkronize et" ile anında
- Trendyol'da iptal edilen sipariş OdakOne'da da iptal edilir, ayrılan stok serbest kalır
- Satılabilir stok (rafta olan eksi siparişlere ayrılan) Trendyol'a otomatik gönderilir; yalnızca değişenler
- Tanınmayan ürün içeren sipariş diğerlerini engellemez; ürün eklenince kendiliğinden içe aktarılır
- Senkronizasyon geçmişi: ne geldi, ne gitti, ne hata verdi
- Trendyol erişilemezse otomatik yeniden deneme; birden fazla sunucuda aynı kanal iki kez işlenmez
- Gerçek hesap olmadan deneme ve demo için Trendyol simülatörü

### Eklenenler: Siparişler (Faz 2a)
- Satış kanalları: Trendyol, Hepsiburada, web sitesi, mağaza (OdakPOS) ve elle girilen siparişler
- Kanal bazında varsayılan depo
- Sipariş oluşturma; aynı kanal siparişi iki kez gelirse kopya oluşmaz
- Sipariş durumları: onaylandı, toplanıyor, paketlendi, kargoda, teslim edildi, iptal, beklemede
- Sipariş gelince stok rezervasyonu: ürün rafta kalır ama başka kanala satılamaz
- Stok yetersizse sipariş beklemeye alınır, stok gelince tek tıkla onaylanır
- Kargoya verilince stok otomatik düşer ve stok defterine sipariş numarasıyla işlenir
- İptalde rezervasyon otomatik serbest kalır
- Sipariş zaman çizelgesi: her adımı kimin, ne zaman yaptığı
- Depo personeli siparişleri hazırlayıp kargolayabilir, ama oluşturamaz ve iptal edemez

## [0.1.0] - 2026-11-28 - Faz 1: Temel

### Eklenenler
- Self-servis firma kaydı ve sahip hesabı oluşturma
- Çok kiracılı yapı: her firma yalnızca kendi verisini görür
- Giriş, oturum yenileme ve çıkış; çalınmış token tespiti
- Roller (sahip, yönetici, operasyon, depo personeli) ve izin tabanlı erişim
- Ekip yönetimi: firmaya kullanıcı ekleme
- Ürün kataloğu: ürünler, varyantlar (renk/beden), SKU ve barkod
- Depo tanımları
- Stok hareketleri (giriş, satış, iade, düzeltme) ve depo bazında anlık stok
- Düşük stok sorgulama
- Eşzamanlı satışlarda fazla satışa karşı koruma
- API dokümantasyonu, sağlık kontrolü uç noktaları, yapılandırılmış loglama
- Docker ile tek komutla çalıştırma, otomatik test ve derleme hattı (CI)
