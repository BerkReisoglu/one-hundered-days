# Day 6 – User Stories and Acceptance Criteria

Section 2 (Requirements & Design)

---

## User stories

User story, ihtiyacı kullanıcının ağzından yazar: As a … I want … so that …

1. As a site user, I want buttons to be easy to see and click, so that I can open an announcement without struggling.
2. As a site owner, I want to open the manage page easily, so that I can add an announcement without struggling.
3. As a visitor, I want to see today's event date, so that I go on the correct day.
4. As a visitor, I want expired announcements to disappear, so that I do not follow an old event.
5. As a site owner, I want to add a new announcement myself, so that the page stays current.

---

## Acceptance criteria

Acceptance criteria, story’nin bittiğini kontrol eden şartlardır.

Story: site sahibi duyuru ekleyebilsin
- Site sahibi manage sayfasını açınca yeni duyuru paneli görünür.
- Panel doldurulup kaydedilince duyuru sitede çıkar.

Story: duyuru belirli süre sayfada kalsın
- Süresi dolmamış duyuru sayfada görünür.
- Süre bitince duyuru listeden kalkar.

---

## Split the epic

Epic, tek seferde bitmeyecek kadar büyük iştir. Küçük story’lere bölünür.

Büyük iş: duyuru sitesini kurmak.

1. Duyurunun zamanlama kuralları: timer, start time, end time
2. Duyurunun görsel design’ı ve konumu
3. Owner’ın duyuruyu belirlediği ekran ve backend
4. Ziyaretçinin güncel duyuruları listede görmesi

---

## Priority

Önce kullanıcı değeri ve risk yüksek olan gelir.

1. Ziyaretçi bugünün tarihini görsün
2. Süresi geçen duyuru kalksın
3. Site sahibi yeni duyuru ekleyebilsin
4. Butonlar kolay görülsün ve tıklansın
5. Site sahibi manage sayfasına kolay ulaşsın

Tek cümle: User story isteği yazar, acceptance criteria bitişi kontrol eder, büyük iş küçük parçalara bölünüp önceliklenir.
