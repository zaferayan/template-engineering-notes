# Cache stratejileri

## Overview

E-ticaret checkout servisinde fiyatlandırma ve kargo tahmini hesaplarını
hızlandırmak için iki katmanlı cache yaklaşımı kullanılır:

- Uygulama içi kısa ömürlü L1 cache (in-memory)
- Paylaşımlı Redis L2 cache

## Ne zaman kullanılmalı?

- Aynı kullanıcıdan kısa sürede benzer quote istekleri geliyorsa
- Hesaplama maliyeti yüksek, doğruluk toleransı saniye seviyesindeyse
- Veritabanı CPU kullanımında zirve saatlerde baskı oluşuyorsa

## Ne zaman kullanılmamalı?

- Stok gibi anlık doğruluğun kritik olduğu alanlarda
- Invalidation kuralı domain seviyesinde tanımlanamıyorsa
- Düşük trafik ve düşük hesaplama maliyeti olan endpoint'lerde

## Avantajlar

- p95 yanıt süresinde belirgin düşüş
- Veritabanı sorgu sayısında ve maliyetinde azalma
- Trafik sıçramalarında daha stabil servis davranışı

## Dezavantajlar

- Invalidasyon karmaşıklığı ve bakım maliyeti
- Yanlış anahtar tasarımında veri karışma riski
- Redis bağımlılığı nedeniyle ek operasyonel yük

## Trade-offs

TTL arttıkça performans kazanımı yükselir ancak fiyat güncelliği riski artar.
Checkout servisinde bu denge, 120 saniye TTL ve ürün fiyat güncellemesi olayında
anahtar bazlı invalidation ile kurulmuştur.

## Gotchas

- Cache anahtarına `currency` ve `tenantId` eklenmezse yanlış quote dönebilir.
- JSON serialization sırası değişirse aynı input için farklı key üretilebilir.
- Cache miss fırtınasını önlemek için jitter'lı TTL ve request coalescing düşünülmeli.

## References

- Redis docs: key design and expiration
- AWS Builders Library: caching challenges
- Martin Fowler: Cache-Aside pattern
