# Day 1 – SDLC Nedir

Bölüm 1 (SDLC Fundamentals)

---

## Tanım

SDLC, yazılımın fikirden yayına, yayından bakıma kadar geçirdiği aşamalı yoldur.

Yeni iş gelir, planlanır, kodlanır, test edilir, canlıya alınır. Yayın sonrası bakım sürer. Ekip bu düzende ilerler; iş görünür ve kontrollü kalır.

Kısa hali: fikir → yazılım → yayın → bakım.

---

## Altı aşama

1. **Requirements** — ihtiyaç ve istekler toplanır, netleşir
2. **Design** — nasıl yapılacağı çizilir; ekran, akış, parçalar
3. **Implementation** — kod yazılır veya değiştirilir
4. **Testing** — kod denenir; bozulup bozulmadığı kontrol edilir
5. **Deployment** — sürüm canlıya alınır, kullanıcıya çıkar
6. **Maintenance** — yayın sonrası bakım, düzeltme, iyileştirme

Design kod yazmak değildir. Deployment da kaynağa bağlamak değildir; canlıya çıkarmaktır.

---

## Örnek: WhatsApp

Özellik: gönder tuşuna uzun basınca planlı mesaj.

Bu tek aşamanın işi değil. İhtiyaç geldi → tasarlandı → kodlandı → test edildi → canlıya alındı → bakım sürüyor. Yeni özellik tüm döngüden geçer.

---

## Aşama atlanırsa

Her aşama atlanmadan yapılır. Biri eksikse iş yanlış oluşur veya hiç oluşmaz.

- **Requirements** yoksa işe başlanmaz; ne yapılacağı belirsizdir
- **Testing** atlanırsa canlıya riskli kod gider; güvenlik ve hata açığı büyür
- **Deployment** yoksa kullanıcıya çıkan yeni özellikten söz edilemez

Tek cümle: SDLC, yazılımı fikirden bakıma taşıyan düzenli yoldur; aşamalar atlanmaz.
