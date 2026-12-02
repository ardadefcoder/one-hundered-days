# Git — Day 6: Merging

**Track:** Git (MasterFabric Academy) · **Gün:** 6 / 16 · **Faz:** Merging

## Yapılan görevler

1. `main` branch'ine geçildi
2. `feature/login` branch'i `git merge` ile `main`'e birleştirildi (3-way merge)
3. Log ile merge commit'i ve değişikliklerin `main`'e geldiği doğrulandı
4. Bonus: Fast-forward merge denendi ve işi biten branch'ler silindi

## Komutlar ve çıktı

### 1) 3-way merge

```bash
$ git switch main
Already on 'main'

$ git merge feature/login -m "merge: feature/login into main"
Merge made by the 'ort' strategy.
 login.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt

$ ls
README.md  contact.txt  node_modules/  todo.txt
app.log    login.txt    notes.txt

$ git log --oneline --graph --all
*   312f677 (HEAD -> main) merge: feature/login into main
|\
| * 84a65e9 (feature/login) feat: add login page
* | adc0794 docs: add contact info
|/
* 24f4d34 chore: add .gitignore
* 84c0098 docs: update README and notes
* 47166a3 docs: add notes
* 6daa695 docs: add README
```

### 2) Fast-forward merge

```bash
$ git switch -c fix/typo
Switched to a new branch 'fix/typo'

$ echo "düzeltmez" >> README.md
$ git commit -am "fix: typo in README"
[fix/typo 3ec70d4] fix: typo in README
 1 file changed, 1 insertion(+)

$ git switch main
$ git merge fix/typo
Updating 312f677..3ec70d4
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

$ git log --oneline --graph --all
* 3ec70d4 (HEAD -> main, fix/typo) fix: typo in README
*   312f677 merge: feature/login into main
|\
| * 84a65e9 (feature/login) feat: add login page
* | adc0794 docs: add contact info
|/
* 24f4d34 chore: add .gitignore
...
```

### 3) Branch temizliği

```bash
$ git branch -d feature/login fix/typo
Deleted branch feature/login (was 84a65e9).
Deleted branch fix/typo (was 3ec70d4).

$ git branch
* main
```

## Öğrendiklerim

- **Neden ilk merge'de yeni commit oluştu, ikincide oluşmadı?** Belirleyici olan hedef branch'in (`main`) ilerleyip ilerlemediği. İlk merge'de `feature/login` açıldıktan sonra `main`'e de commit atılmıştı; iki hat ayrıldığı için Git iki ebeveynli bir **merge commit** oluşturdu. İkincide `main` hiç ilerlememişti; `fix/typo` doğrudan `main`'in devamıydı, bu yüzden Git sadece `main` etiketini ileri kaydırdı (**fast-forward**).
- **`git branch -d` commit'leri siler mi?** Hayır. Commit'ler merge ile `main`'in geçmişine girdi; silinen sadece branch etiketi. `-d` güvenli silmedir: merge edilmemiş commit varsa reddeder. `-D` zorla siler ve commit kaybı riski taşır.
- **Kısayollar:** `git switch -c` = oluştur + geç; `git commit -am` = takip edilen dosyalar için add + commit.

## Sözlük

- **`git merge`:** İki geliştirme geçmişini birleştirir.
- **Merge commit:** İki ebeveyni olan, iki hattı birleştiren commit.
- **Fast-forward:** Hedef branch ilerlemediyse yeni commit oluşturmadan etiketi ileri kaydırma.
- **`ort`:** Git'in varsayılan merge stratejisi.
