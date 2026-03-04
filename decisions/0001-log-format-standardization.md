# Standardize work log format

## Context

Platform ekibinde bug çözüm notları Slack, Notion ve kişisel dosyalara dağınık
durumdaydı. Son 2 sprintte benzer checkout ve ödeme hataları tekrar açıldı,
çünkü önceki kök neden ve çözüm adımları kolay bulunamadı.

## Options

- Serbest format ve araç bağımsız not tutma
- Tek klasör altında serbest Markdown notları
- Klasör bazlı ayrılmış sabit Markdown şablonları (daily/problems/architecture/decisions)

## Decision

Klasör bazlı ayrılmış sabit Markdown şablonları kullanılacak.

Kararın kapsamı:

- Günlük iş akışı `daily/YYYY-MM-DD.md` formatında tutulacak.
- Sorun çözümü kayıtları `problems/` altında kök neden odaklı yazılacak.
- Mimari öğrenimler `architecture/` altında biriktirilecek.
- Önemli teknik kararlar ADR formatıyla `decisions/` altında tutulacak.

## Consequences

- Artı: Geçmiş sorunlara geri dönüş süresi kısalacak, onboarding hızlanacak.
- Artı: Sprint review ve post-mortem hazırlığı için güvenilir kaynak oluşacak.
- Eksi: Takımın şablon disiplinine alışması için ilk 1-2 sprint takip gerekecek.
- Eksi: Çok kısa işler için ek yazım maliyeti hissedilebilir.
