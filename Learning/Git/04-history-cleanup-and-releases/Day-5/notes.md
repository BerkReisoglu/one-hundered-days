# Day 5 – Rebase, Cherry-pick, Stash, Tag

Bölüm 4 (History Cleanup & Releases) · Scenario 13 + 14 + 15 + 16

---

## Scenario 13 – Interactive rebase

Paylaşmadan önce commit geçmişini toparlarım. Küçük commit’ler tek, anlaşılır bir kayda iner.

- `git rebase -i` son commit’leri düzenlememe yarar
- Squash, birkaç commit’i birleştirir
- Eski bir commit mesajını da değiştirebilirim
- Çoktan push ettiğim commit’te bunu yapmam. Geçmişi değiştirir

```bash
git rebase -i HEAD~3
```

---

## Scenario 14 – Cherry-pick

Bütün branch’i merge etmem. Tek bir commit’i alır, bulunduğum dala uygularım.

- Başka daldaki commit’i seçerim
- `git cherry-pick` sadece onu bu dala yazar
- Küçük bir düzeltmeyi öteki dala taşımak için

```bash
git cherry-pick commit
```

---

## Scenario 15 – Stash

İşin yarısındayken başka dala geçmem gerekir. Yarım işi commit etmem.

- `git stash` commit’lenmemiş değişikliği kenara alır
- Çalışma alanı son commit’e döner, dal değiştiririm
- `git stash pop` kenara aldığını geri getirir ve stash’ten siler

```bash
git stash
git stash pop
```

---

## Scenario 16 – Tag

Önemli bir commit’e kalıcı işaret koyarım. Sürüm budur. Branch gibi ilerlemez, o commit’te kalır.

- `git tag` işareti koyar
- `v1.0` gibi bir ad veririm
- Açıklamalı tag’e mesaj da yazılır
- Tag’i ayrıca push ederim, ekip görsün

Pratik:
- Bir commit’e `v1.0` koydum
- Açıklamalı tag için `-a` ve mesaj kullandım
- `git tag` ile listeye baktım
- Tag commit’le birlikte gitmez, onu ayrıca push ettim

```bash
git tag v1.0
git tag -a v1.0 -m "v1.0"
git tag
git push origin v1.0
```

Tek cümle: Rebase ile geçmişi temizlerim, cherry-pick ile tek commit taşırım, stash ile yarım işi kenara alırım, tag ile sürümü işaretlerim.
