# Sürüm notları

Sürümler [Semantic Versioning](https://semver.org/lang/tr/) kurallarını izler.

## [0.2.0] - Geliştiriliyor - Faz 2a: Siparişler

### Eklenenler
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
