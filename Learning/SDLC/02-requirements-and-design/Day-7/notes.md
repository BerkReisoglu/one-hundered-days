# Day 7 – High-Level Design and Architecture Sketch

Section 2 (Requirements & Design)

---

## Context diagram

Context diagram, sistemin dışındaki kişileri ve bağlandığı sistemleri gösterir.

Sistem: announcement site

Users:
- visitor: güncel duyuruyu ve tarihi görür
- site owner: manage page’den duyuru ekler ve kaldırır

External systems:
- database: duyuruları saklar
- email service: süresi geçen duyuru için owner’a bildirim gönderir
- hosting: sitenin üzerinde çalıştığı yer
- browser: ziyaretçinin siteye girdiği yer

---

## Component sketch

- UI: kullanıcının gördüğü ekran; mobil ve masaüstü farklı olabilir
- API: frontend’in backend ile konuştuğu uç
- Database: kalıcı kaydı tutar; ihtiyaca göre seçilir
- Job / timer: arka planda çalışan iş; süresi dolan duyuruyu kontrol edip listeden kaldırır

---

## Data sketch

- Announcement: title, text, start_time, end_time, status
- Owner: name, email, login
- EventDate: day, place

İlişki: bir Owner birden fazla Announcement yayınlar. Bir Announcement bir EventDate taşıyabilir.

---

## Trade-off

Karar: duyuruları database’e dinamik kaydetmek.

Reddedilen alternatif: statik sayfaya elle yazmak.

Neden: duyurular günlerce sitede kalabilir; owner değiştirebilmeli.

Tek cümle: Design, kim kullanır, hangi parçalar var, ne saklanır ve hangi seçimin nedeni nedir sorularını netleştirir.
