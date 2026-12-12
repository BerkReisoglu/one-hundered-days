# Day 5 – Gathering and Clarifying Needs

Section 2 (Requirements & Design)

---

## Discovery questions

Örnek: işletmenin günlük duyuru ve etkinlik sitesi.

1. Kullanıcıların çoğu siteye girince ilk neye ulaşmak ister?
2. Kullanıcıların çoğu ilk neye tıklar?
3. Kullanıcıların ulaşmakta zorlandığı bir adres var mı?
4. Siteyi kim kullanır?
5. Günlük duyuru neden lazım, bugün bu iş nasıl yapılıyor?
6. Etkinlikte tarih, yer ve bilet bilgisi zorunlu mu?
7. Eski duyuru ne zaman görünmez olmalı?
8. Duyuruyu kim yayınlar, onay gerekir mi?
9. Site telefonda da okunmalı mı?
10. İş bitmiş sayılması için kullanıcı neyi yapabilmeli?

---

## Problem vs Solution

Problem, kullanıcının yaşadığı sıkıntıdır. Premature solution, ihtiyaç net değilken seçilen teknolojidir.

- Problem: ziyaretçi bugünün etkinlik tarihini göremiyor
- Problem: eski duyuru ekranda kalıyor, insanlar yanlış güne geliyor
- Problem: işletme sahibi yeni duyuruyu kendi ekleyemiyor
- Premature solution: siteyi React ile yazmak
- Premature solution: duyuruları MongoDB’de tutmak

---

## Constraints

Constraint, işi sınırlayan koşuldur. Özellik isteği veya teknoloji tarifi değildir.

- Business: duyuruyu yalnızca site sahibi yayınlar
- Time: 1 hafta
- Legal: ziyaretçiden kişisel veri toplanmaz
- Technical: site mevcut hosting üzerinde kalır

---

## Ambiguous requirement

“Siteyi daha hızlı yap” net değildir. Önce sorulur:

1. Hangi sayfalarda çalışma yapılacak?
2. Yavaşlık sorgulama sırasında mı oluyor?
3. Hız problemi kanıtlı mı, yoksa kullanıcının internetinden mi geliyor?
4. Hızlı ne demek, sayfa kaç saniyede açılmalı?

Tek cümle: Requirement, çözümü seçmeden önce problemi, constraint’i ve belirsiz isteği netleştirmektir.
