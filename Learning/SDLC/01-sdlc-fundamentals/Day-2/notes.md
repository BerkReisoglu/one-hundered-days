# Day 2 – Aşamalar Uçtan Uca

Bölüm 1 (SDLC Fundamentals)

---

## Giriş ve çıkış

Bir aşamanın çıkışı, sonrakinin girişidir. Buna handoff denir.

- **Requirements** — giriş: istek / problem. çıkış: net ihtiyaç listesi
- **Design** — giriş: ihtiyaç listesi. çıkış: nasıl yapılacak planı (ekran, akış, mimari not)
- **Implementation** — giriş: design planı. çıkış: çalışan kod
- **Testing** — giriş: çalışan kod. çıkış: test sonucu
- **Deployment** — giriş: testten geçmiş sürüm. çıkış: canlıdaki sürüm
- **Maintenance** — giriş: canlı yazılım ve geri bildirim. çıkış: düzeltme, iyileştirme

---

## Bitti ne demek

Design → Implementation: plan onaylıdır; geliştirici ne kodlayacağını bilir.

Testing → Deployment: kritik testler geçmiştir; sürüm canlıya uygundur.

---

## Roller

- PM/PO → Requirements
- Designer → Design
- Developer → Implementation
- QA → Testing
- DevOps → Deployment

Maintenance’te hepsi yeniden işin içine girer.

---

## Mini timeline: planlı mesaj

1. Request: planlı mesaj isteği gelir
2. Requirements: ihtiyacın netleşmesi; insanların bu özelliği kullanıp kullanmayacağı
3. Design: akış, ekran ve kodun kendisi değil, düzeni
4. Implementation: kodu yazmak veya değiştirmek
5. Testing: canlı öncesi ortamda denemek
6. Deployment: canlıya almak

Tek cümle: Aşama, girişi olan ve sonraki işe çıkış bırakan adımdır.
