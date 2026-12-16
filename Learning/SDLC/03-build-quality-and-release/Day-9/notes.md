# Day 9 – Implementation Discipline

Section 3 (Build, Quality & Release)

---

## Slice work

Story: offline message keeps the real send time.

- API / Client: offline saati localStorage’a yazar; online olunca o tarihle gönderir
- UI: offline mesajı pending olarak gösterir
- Tests: offline/online senaryosu kontrol edilir
- Docs: offline zamanın nasıl tutulduğu kısa notlanır

---

## Branch mentality

- Branch: offline-messages
- Commits: küçük kayıtlar — localStorage, online gönderim, test
- Review / merge: gözden geçirilir; sorun yoksa main’e merge edilir

---

## Definition of Done (coding)

- Tests: offline senaryosu kontrol edildi
- Lint / format: kod kuralları ve biçim kontrolünden geçti
- Reviewed: gözden geçirildi
- Documented: süreç rapor haline getirildi

---

## Spike vs Build

Önce spike, sonra build.

Neden: kodu yazmadan önce kısa araştırma ile daha sağlam bir yol seçilir.

Tek cümle: Implementation, küçük dilimler, net DoD ve gerektiğinde spike ile ilerler.
