# Day 1 – Init + Staging & Committing

MasterFabric Academy / **Bölüm 1 (Section 1 – Git Foundations)**  
Bu gün = Scenario 1 + Scenario 2  
(Bölüm 2 = Branching; ona geçince tempo ayrı konuşulacak.)

---

## Scenario 1 – Repo başlatmak

### Ne yaptım

- Yeni klasör: `Desktop/git-day1-practice`
- İçine girdim
- `git init` çalıştırdım
- `.git` oluştu → repo hazır

### Aklımda kalanlar

- Git, projenin geçmişini tutuyor. İlk adım: klasörü repo yapmak
- `git init` = “burayı takip etmeye başla”
- Gizli `.git` = Git’in kendi defteri
- `one-hundered-days` zaten repo; yeni işi `main`’de değil ayrı branch’te yap

### Komutlar

```bash
mkdir benim-proje
cd benim-proje
git init
ls -la
```

`.git` görüyorsan tamam.

---

## Scenario 2 – Staging & Committing

### Ne yaptım

Aynı pratik klasörde (`git-day1-practice`):

1. `hello.txt` oluşturdum → `echo "merhaba git" > hello.txt`
2. Dosya yokken `git add` denedim → hata
3. Dosyayı oluşturunca `git status` → untracked
4. `add` atlayıp commit denedim → nothing to commit, log boş
5. Doğru sıra: `git add hello.txt` → “Changes to be committed”
6. `git commit -m "Add hello.txt as first commit"` → `7b86077`
7. `git log --oneline` commit’i gösterdi

### Aklımda kalanlar

- Kayıt **2 adım**: önce seç (`add`), sonra sabitle (`commit`)
- `add` yoksa commit bir şey kaydetmez
- Her adımda `git status` bak
- Untracked = Git henüz umursamıyor
- Staged = bir sonraki commit’e girecek
- Commit = o anın snapshot’ı + mesaj

### Komutlar

```bash
cd ~/Desktop/git-day1-practice
echo "merhaba git" > hello.txt
git status
git add hello.txt
git status
git commit -m "Add hello.txt as first commit"
git log --oneline
```

### Kısa sözlük

- **Staging area:** commit’e koyacaklarımın sepeti
- **Commit:** sepeti tarihe mühürlemek
- **Commit message:** mühürün kısa açıklaması

---

## Sonraki gün (Day 2)

Hâlâ Bölüm 1 → Scenario 3 (status & history) + Scenario 4 (gitignore)
