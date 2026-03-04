# React useEffect içinde stale closure

## Context

Yönetim panelindeki sipariş listesinde kullanıcılar durum filtresini hızlı
değiştirdiğinde eski sonuçlar ekrana geri geliyordu. Hata özellikle düşük ağ
kalitesinde daha sık gözlemlendi.

## Problem

`useEffect` içinde tetiklenen istekler yarış durumuna giriyor, eski istek daha
geç dönüp yeni state'i ezebiliyordu.

## Investigation

- Chrome DevTools Network üzerinden istek sırası ve dönüş süreleri izlendi.
- `status`, `page`, `sort` değişimlerinde kaç istek üretildiği loglandı.
- Effect bağımlılık listesi ve `fetchOrders` fonksiyonunun yaşam döngüsü incelendi.
- React Strict Mode altında çift render davranışı doğrulandı.

## Root Cause

- `fetchOrders` callback'i ilk render'daki filtre değerlerini closure içinde tuttu.
- Ayrıca önceki istek iptal edilmediği için yavaş yanıtlar yeni sonucu overwrite etti.

## Solution

- Effect bağımlılıkları `status`, `page`, `sort` ile netleştirildi.
- Her istek için `AbortController` kullanılarak önceki çağrı iptal edildi.
- Sonuç state'i güncellenmeden önce aktif istek kimliği doğrulandı.

## Verification

- Playwright senaryosunda filtre 10 kez hızlı değiştirildi, sonuçlar tutarlı kaldı.
- 3G throttling ile manuel testte eski verinin geri gelmediği doğrulandı.
- Sentry'de ilgili ekran için "stale list render" uyarısı 24 saat içinde gözlenmedi.

## Lessons Learned

- İptal edilmeyen ağ istekleri, doğru dependency listesine rağmen UI tutarsızlığı yaratabilir.
- Liste ekranlarında "latest request wins" kuralı açıkça uygulanmalı.

## Tags

react, hooks, useEffect, abortcontroller, race-condition
