# Sürüm notları

Sürümler [Semantic Versioning](https://semver.org/lang/tr/) kurallarını izler.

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
