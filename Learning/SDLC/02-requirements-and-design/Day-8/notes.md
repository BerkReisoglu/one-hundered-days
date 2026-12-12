# Day 8 – Practice Project and Review

Section 2 (Requirements & Design)

---

## Mini Spec (one-pager)

Problem: WhatsApp’ta internet yokken gönderilen mesaj, internet gelince o anın zamanıyla görünüyor; gerçek gönderim zamanı kayboluyor.

Users:
- message sender
- message receiver

User stories:
1. As a sender, I want the offline message to keep the real send time, so that the date stays correct when internet returns.
2. As a sender, I want to see the pending message with its intended time, so that I know when I wrote it.
3. As a receiver, I want to see the real send time after delivery, so that the chat order makes sense.
4. As a sender, I want no change to the message text, so that nothing extra is added when connectivity returns.
5. As a sender, I want failed time correction to be visible, so that I know if the stamp could not be kept.

Acceptance criteria:
- Internet yokken yazılan mesaj, bağlanınca gerçek yazılma zamanıyla görünür.
- Mesaj metnine ek açıklama eklenmez.
- Alıcı tarafında da aynı gönderim zamanı görünür.

Constraints:
- Business: mesaj içeriğine dokunulmayacak; ekstra açıklama eklenmeyecek
- Time: 3 day
- Legal: mesaj içeriği ve zaman damgası izinsiz üçüncü tarafa verilmez
- Technical: mevcut istemci ve sunucu zaman senkronu kullanılır; yeni uygulama açılmaz

---

## Design attachments

Context
- Users: person who send, person who view
- External systems: WhatsApp server, device clock / time sync, internet connection

Components
- UI: görünür bir değişiklik olmayacak
- API / Client: offline mesajın timestamp alanını taşıyan kısım düzenlenecek
- Database / local store: offline gönderim saati localStorage’a yazılır; online olunca bu tarihle gönderilir
- Job / sync: internet gelince bekleyen mesajı kayıtlı zaman damgasıyla iletir

---

## Review pass

Belirsiz: “API tekrardan yazılacak” çok genişti.

Düzeltme: Mesaj offline iken gönderilme saati localStorage’a kaydedilir; online olunca o tarihle gönderilir.

---

## Ready-to-Build check

- Problem net
- Mesaj metnine dokunulmayacağı net
- Offline zamanın localStorage’da tutulacağı net

Geliştirici temel niyeti tahmin etmeden başlayabilir.

Tek cümle: Mini spec, problem, story, constraint ve design’ı tek sayfada toplayıp build’e hazır hale getirir.
