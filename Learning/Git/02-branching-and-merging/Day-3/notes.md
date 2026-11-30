# Day 3 – Branch, Merge, Conflict

Bölüm 2 (Branching & Merging) · Scenario 5 + 6 + 7  
Pratik: `Desktop/git-branch-practice`

---

## Scenario 5 – Branching

Ne yaptım:
- `feature-hello` branch’i oluşturdum
- O branch’e geçtim
- `feature.txt` ekleyip commit attım
- `log --graph --all` ile yan yolun main’den ayrıldığını gördüm

Aklımda kalan:
- Branch = yan yol; main’i bozmadan iş yapmak için
- `git branch isim` → oluşturur (geçmez)
- `git switch isim` → o yola geçer
- Commit hangi branch’teyse oraya yazılır

```bash
git branch feature-hello
git branch
git switch feature-hello
git log --oneline --graph --all
```

---

## Scenario 6 – Merging

Ne yaptım:
- `main`’e döndüm → `feature.txt` yoktu
- `git merge feature-hello` → Fast-forward ile birleşti
- Sonra `feature.txt` main’de de vardı

Aklımda kalan:
- Merge = yan yoldaki işi ana yola almak
- Fast-forward = main gerideyse sadece ileri sarar

```bash
git switch main
git merge feature-hello
ls
git log --oneline --graph --all
```

---

## Scenario 7 – Merge conflict

Ne yaptım:
- main ve feature’da `hello.txt`’i farklı yazıp commit ettim
- merge → conflict
- İşaretleri temizleyip metni seçtim
- `add` + `commit` ile bitirdim

Aklımda kalan:
- Conflict = aynı yerde çakışma; dosyayı düzelt → add → commit

```bash
git switch main
git merge feature-hello
git add hello.txt
git commit -m "Resolve merge conflict in hello.txt"
git log --oneline --graph --all
```

---

## Tek cümle

Branch’te çalış → main’e merge et → çakışırsa düzeltip bitir.
