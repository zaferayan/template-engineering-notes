# ADR Yazma Pratikleri (Taslak)

## Giriş

ADR, teknik kararın sadece sonucunu değil o karara neden gidildiğini de
kalıcı hale getirir. Özellikle ekip büyüdüğünde ve karar sahipleri değiştiğinde,
"neden böyle yaptık?" sorusunun cevabı ADR içinde bulunur.

## Ana Fikir

İyi bir ADR kısa, karar odaklı ve doğrulanabilir olmalıdır. Okuyan kişi 5 dakika
içinde bağlamı anlayıp kararın etkisini değerlendirebilmelidir.

## Taslak Notlar

- Problem cümlesi ölçülebilir olmalı (ör. p95 1200 ms, hata oranı %2.3).
- Karar öncesi alternatifler artı/eksi ile mutlaka listelenmeli.
- Kararın kapsamı net yazılmalı: hangi servisleri etkiliyor, hangilerini etkilemiyor.
- Sonuç bölümünde geri dönüş maliyeti ve operasyonel etkiler belirtilmeli.
- ADR dosya adları sıralı olmalı (`0001-...`, `0002-...`) ve tarihle eşlenmeli.

## Örnek ADR iskeleti

1. Context: Problem, etki, mevcut metrikler
2. Options: En az 2 alternatif ve trade-off'lar
3. Decision: Seçilen yaklaşım ve kapsam
4. Consequences: Beklenen kazanım, riskler, rollback planı

## Sonraki adımlar

- Takım için 30 dakikalık ADR yazım oturumu planla.
- Son 3 büyük kararı geriye dönük ADR formatına geçir.
