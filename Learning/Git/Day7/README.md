# Git — Day 7: Resolving Merge Conflicts

**Track:** Git (MasterFabric Academy) · **Gün:** 7 / 16 · **Faz:** Resolving Merge Conflicts

## Yapılan görevler

1. İki branch'te aynı dosyanın aynı satırı farklı değiştirilerek bilerek conflict oluşturuldu
2. `git status` ile conflict tespit edildi
3. Conflict'li dosya Notepad ile açılıp işaretler temizlendi, iki bilgi de korunarak çözüldü
4. `git add` ile çözüm işaretlendi, `git commit` ile merge tamamlandı

## Komutlar ve çıktı

### Conflict oluşturma

```bash
$ git switch -c feature/phone
$ printf "iletişim: 0555 123 45 67\n" > contact.txt
$ git commit -am "feat: add phone to contact"
[feature/phone 0a80470] feat: add phone to contact
 1 file changed, 1 insertion(+), 1 deletion(-)

$ git switch main
$ printf "iletişim: arda@ornek.com\n" > contact.txt
$ git commit -am "feat: add email to contact"
[main 21bc2f1] feat: add email to contact
 1 file changed, 1 insertion(+), 1 deletion(-)

$ git merge feature/phone
Auto-merging contact.txt
CONFLICT (content): Merge conflict in contact.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Conflict'i tespit etme

```bash
$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   contact.txt

$ cat contact.txt
<<<<<<< HEAD
iletişim: arda@ornek.com
=======
iletişim: 0555 123 45 67
>>>>>>> feature/phone
```

### Çözme ve merge'ü tamamlama

```bash
$ notepad contact.txt      # işaret satırları silindi, iki bilgi de tutuldu

$ cat contact.txt
iletişim: arda@ornek.com

iletişim: 0555 123 45 67

$ git add contact.txt
$ git commit -m "merge: resolve contact conflict"
[main a5753f3] merge: resolve contact conflict

$ git log --oneline --graph --all
*   a5753f3 (HEAD -> main) merge: resolve contact conflict
|\
| * 0a80470 (feature/phone) feat: add phone to contact
* | 21bc2f1 feat: add email to contact
|/
* 3ec70d4 fix: typo in README
*   312f677 merge: feature/login into main
...

$ git branch -d feature/phone
Deleted branch feature/phone (was 0a80470).
```

## Öğrendiklerim

- **Conflict ne zaman çıkar?** İki branch **aynı dosyanın aynı satırını** farklı şekilde değiştirdiğinde. Day 6'da iki taraf da değişmişti ama farklı dosyalarda; Git ikisini de otomatik aldı. Aynı dosyada farklı satırlar değişse de Git otomatik birleştirir.
- **Conflict işaretleri:** `<<<<<<< HEAD` ile `=======` arası mevcut branch'in (main) hali, `=======` ile `>>>>>>> feature/phone` arası gelen branch'in hali. Çözerken bu üç işaret satırı mutlaka silinmeli.
- **Çözdükten sonra neden `git add`?** Dosya son haline kavuştuğu için ekliyoruz; bozuk (işaretli) dosyayı eklemek istemeyiz. `git add`, Git'e "conflict çözüldü, son hali bu" demektir.
- **Vazgeçmek istersen:** `git merge --abort` merge'ü iptal edip her şeyi merge öncesine döndürür.

## Sözlük

- **Merge Conflict:** Git'in iki branch'i otomatik birleştiremediği, çakışan değişiklik durumu.
- **Conflict markers:** `<<<<<<<`, `=======`, `>>>>>>>` — Git'in çakışan bölgeyi işaretlediği satırlar.
- **`git merge --abort`:** Devam eden merge'ü iptal eder.
