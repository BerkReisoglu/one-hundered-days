# Day 2 – Scenario 3 ve 4 notlarım

Bölüm 1 (Git Foundations) · pratik: `Desktop/git-day1-practice`

---

## Scenario 3 – Status ve history

Ne yaptım:
- Log'a baktım, tek commit vardı: `7b86077`
- `--oneline` ve `--graph` denedim (graph şimdilik tek yıldız)
- `hello.txt`'e bir satır ekledim, status **modified** dedi (add etmedim)

Aklımda kalan:
- `status` → şu anki durumu gösterir
- `log` → geçmişi gösterir
- Değiştirdim ama add yoksa "not staged" yazar
- Status her karışınca bakılacak komut gibi

```bash
git status
git log --oneline
git log --oneline --graph
echo "ikinci satir" >> hello.txt
git status
```

---

## Scenario 4 – Ignore

Ne yaptım:
- `app.log` yaptım (içine geçici log)
- `.gitignore` açıp `*.log` yazdım
- Status'ta `app.log` kayboldu → Git görmezden geldi
- `.gitignore` untracked duruyor
- `hello.txt` hâlâ modified (eski iş, ignore'la alakası yok)

Aklımda kalan:
- Log / secret / gereksiz dosyaları Git'e sokmayız
- `.gitignore` = ilgili dosyayı (veya kalıbı) Git'in görmemesini sağlar
- `*.log` demek: tüm .log'lar
- Dosya klasörde durur, Git takip etmez

```bash
echo "gecici log" > app.log
echo "*.log" > .gitignore
git status
ls
```

Checkpoint'te kendi cümlelerim:
1. init → repo açar
2. add hazırlık, commit kaydeder
3. status durum, log geçmiş
4. gitignore → Git görmesin diye (app.log'u ignore ettik)
