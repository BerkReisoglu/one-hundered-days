# Day 4 – SDLC Pratiği

Bölüm 1 (SDLC Fundamentals)

---

## Vaka

Fikir: bir işletmenin günlük duyuru ve etkinliklerini gösteren pazarlama sitesi.

Model: Agile veya Hybrid.

1. Agile ile daha hızlı aksiyon alınır.
2. İhtiyaç sürekli değişir; Waterfall buna uymaz.
3. Banka veya POS işlemi yoktur; hata bankadaki kadar büyük olmaz.
4. Her duyuru küçük bir iştir; biten parça hemen yayına alınıp sonucu görülür.
5. Hybrid de olur: marka, yasal metin ve iskelet baştan planlanır; günlük duyuru kısa döngüyle çıkar.

---

## Bu ürünün çıktıları

- Requirements: duyuru türleri, kim yayınlar, hangi sayfalar
- Design: ana sayfa ve duyuru taslağı, yayın akışı
- Implementation: sayfalar, duyuru ekleme, tarih gösterme
- Testing: yanlış tarih, boş duyuru, mobil görünüm
- Deployment: canlı adres, yayın notu
- Maintenance: eski duyuruyu kaldırma, bozuk bağlantı

---

## Risk

Risk: eski duyurunun kalması veya yanlış tarih.

Neden: etkinlik gününden başka bir tarih yazılırsa şirket maddi ve manevi zarar görür.

Azaltma: daha güçlü testler ve hatırlatıcılar.

En riskli aşama Testing’dir; yanlış tarih canlıya çıkmadan yakalanır. Eski duyurunun kalması Maintenance riskidir.

---

## Arkadaşa anlatım

SDLC, ekiplerin yazılımı birlikte, kayıtlı ve denetlenebilir biçimde yürütme yoludur. Döngü doğru tamamlansın diye aşamalar yazılır ve sırayla ilerlenir; karmaşa azalır.

Kısa hali: ihtiyaç yazılır, nasıl görüneceği çizilir, kodlanır, denenir, canlıya alınır, sonra bakımı sürer.

Tek cümle: Model seçilir, her aşamanın çıktısı bilinir, riskli yer testle ve hatırlatıcıyla tutulur.
