# Git — Day 2: Staging & Committing

**Track:** Git (MasterFabric Academy) · **Gün:** 2 / 16 · **Faz:** Staging & Committing

## Yapılan görevler

1. Yeni bir dosya oluşturuldu (`README.md`)
2. `git add` ile staging area'ya eklendi
3. `git commit` ile geçmişe kaydedildi
4. Açık ve anlamlı bir commit mesajı yazıldı (`docs: add README`)

## Komutlar ve çıktı

```bash
$ cd ~/git-practice
$ echo "Git Practice" > README.md

$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)

$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it

$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md

$ git commit -m "docs: add README"
[main (root-commit) 6daa695] docs: add README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

$ git log --oneline
6daa695 (HEAD -> main) docs: add README
```

## Öğrendiklerim

- **`git add` ile `git commit` farkı:** `git add` kaydedilecek değişiklikleri seçip staging area'ya koyar. `git commit` ise staging'deki değişikliklerin fotoğrafını çekip **yerel** geçmişe kaydeder. Commit internete hiçbir şey yüklemez; GitHub'a göndermek `git push` ile yapılır.
- **Neden `"update"` kötü bir commit mesajı?** Neyin değiştiğini söylemiyor. Neyi değiştirdiğini yazarsan geçmiş daha anlaşılır olur. `docs:` gibi bir önek de değişikliğin türünü gösterir (`feat`, `fix`, `docs`, `chore`).
- **Ekstra:** Windows'taki `LF will be replaced by CRLF` uyarısı zararsızdır; Git satır sonlarını işletim sistemine göre otomatik çevirir.

## Sözlük

- **`git add`:** Çalışma dizinindeki değişiklikleri staging area'ya ekler.
- **`git commit`:** Staging area'daki değişiklikleri repo geçmişine kaydeder.
- **Staging Area:** Commit'ten önce değişikliklerin hazırlandığı ara alan.
- **Commit:** Projenin belirli bir andaki fotoğrafı.
