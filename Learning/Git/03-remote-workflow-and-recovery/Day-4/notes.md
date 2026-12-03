# Day 4 – Remote, Push, Pull, Clone, Undo

Bölüm 3 (Remote Workflow & Recovery) · Scenario 8 + 9 + 10 + 11 + 12

---

## Scenario 8 – Remote

Bilgisayarımdaki repo ile GitHub’daki kopya bir rumuzla bağlı. O rumuza remote denir.

- `git remote add` yerel repoyu uzak repoya bağlar
- `git remote -v` bağı gösterir
- `origin` benim GitHub kopyam

```bash
git remote add origin adres
git remote -v
```

---

## Scenario 9 – Push

Commit’i remote’a ben yüklerim. Ekip görür, ortak projeye katkım böyle gider.

- `git push` yerel commit’i remote’a gönderir
- Yeni branch’i de push edince o dal ekibe açılır

```bash
git push
git push origin dal-adi
```

---

## Scenario 10 – Pull

Ekip remote’a yazdıkça ben de alırım. Güncel kalmazsam resmi eksik görürüm.

- `git pull` yeniyi indirir ve bulunduğum dala merge eder

```bash
git pull
```

---

## Scenario 11 – Clone

Var olan bir işe sıfırdan başlamam. Kopyasını alırım.

- `git clone` dosyaları, branch’leri ve geçmişi indirir
- Remote bağını da kendisi kurar

```bash
git clone adres
```

---

## Scenario 12 – Undo

Hatayı iki türlü geri alırım.

- `git reset` dosyayı staging’den çıkarır, ya da dalı eski commit’e alır
- `git revert` eski commit’in tersini yeni bir commit yapar
- Daha paylaşmadıysam reset. Ekibe gittiyse revert

```bash
git reset
git revert
```

Tek cümle: Remote ile bağlanırım, push ile veririm, pull ile alırım, clone ile işe girerim, yanılırsam reset ya da revert.
