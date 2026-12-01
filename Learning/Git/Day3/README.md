# Git — Day 3: Checking Status & History

**Track:** Git (MasterFabric Academy) · **Gün:** 3 / 16 · **Faz:** Checking Status & History

## Yapılan görevler

1. `git status` ile modified, staged ve untracked dosyalar aynı anda incelendi
2. `git log` ile commit geçmişi görüntülendi
3. `--oneline` ve `--graph` seçenekleri denendi

## Komutlar ve çıktı

Önce geçmişe ikinci bir commit eklendi, sonra üç farklı dosya durumu aynı anda oluşturuldu:

```bash
$ echo "notlar" > notes.txt
$ git add notes.txt
$ git commit -m "docs: add notes"
[main 47166a3] docs: add notes
 1 file changed, 1 insertion(+)
 create mode 100644 notes.txt

$ echo "ikinci satır" >> README.md    # modified
$ echo "yeni" > todo.txt              # untracked
$ echo "güncellendi" >> notes.txt
$ git add notes.txt                   # staged

$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   notes.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        todo.txt

$ git log
commit 47166a37400b7b4c7544235ac678c303e0668044 (HEAD -> main)
Author: Arda Güvendi <email gizlendi>
Date:   Tue Dec 1 18:52:52 2026 +0300

    docs: add notes

commit 6daa69588fd581d8fb37ea476439661daa3a59b2
Author: Arda Güvendi <email gizlendi>
Date:   Tue Dec 1 18:46:54 2026 +0300

    docs: add README

$ git log --oneline
47166a3 (HEAD -> main) docs: add notes
6daa695 docs: add README

$ git log --oneline --graph --all
* 47166a3 (HEAD -> main) docs: add notes
* 6daa695 docs: add README
```

## Öğrendiklerim

- **`git log` vs `git log --oneline`:** `git log` her commit'in tam hash'ini, yazarını, tarihini ve mesajını gösterir; kimin neyi ne zaman değiştirdiğini ararken kullanılır. `--oneline` sadece kısa hash ve başlığı tek satırda gösterir; geçmişe hızlı bakmak veya hash kopyalamak için kullanılır. `--graph --all` branch'leri çizgilerle gösterir.
- **Modified vs untracked:** `README.md` daha önce commit'lendiği için Git onu tanıyor ve değiştiğini fark ediyor (modified). `todo.txt` hiç eklenmediği için Git onu tanımıyor (untracked).
- **Dosyanın üç durumu:** untracked → (add) → staged → (commit) → kayıtlı; kayıtlı bir dosya değişince modified olur.

## Sözlük

- **`git status`:** Çalışma dizini ve staging area'nın durumunu gösterir.
- **`git log`:** Commit geçmişini gösterir.
