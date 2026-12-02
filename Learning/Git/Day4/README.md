# Git — Day 4: Ignoring Files

**Track:** Git (MasterFabric Academy) · **Gün:** 4 / 16 · **Faz:** Ignoring Files

## Yapılan görevler

1. Repo köküne `.gitignore` dosyası oluşturuldu
2. Log dosyaları, gizli bilgiler (`.env`) ve bağımlılık klasörü (`node_modules/`) için pattern eklendi
3. `git status` ile ignore edilen dosyaların artık untracked listesinde görünmediği doğrulandı
4. Bonus: Zaten takip edilen bir dosyanın `.gitignore`'a eklenince ne olduğu denendi

## Komutlar ve çıktı

```bash
$ git add README.md notes.txt
$ git commit -m "docs: update README and notes"
[main 84c0098] docs: update README and notes
 2 files changed, 2 insertions(+)

$ echo "hata" > app.log
$ echo "API_KEY=gizli123" > .env
$ mkdir node_modules && echo "x" > node_modules/lib.js

$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .env
        app.log
        node_modules/
        todo.txt

$ printf "*.log\n.env\nnode_modules/\n" > .gitignore
$ cat .gitignore
*.log
.env
node_modules/

$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        todo.txt

$ git add .gitignore
$ git commit -m "chore: add .gitignore"
[main 24f4d34] chore: add .gitignore
 1 file changed, 3 insertions(+)
 create mode 100644 .gitignore
```

### Bonus: Takip edilen dosyayı ignore etmek

```bash
$ echo "notes.txt" >> .gitignore
$ echo "yeni not" >> notes.txt
$ git status
On branch main
Changes not staged for commit:
        modified:   .gitignore
        modified:   notes.txt

Untracked files:
        todo.txt
```

`notes.txt` ignore listesinde olmasına rağmen hâlâ `modified` görünüyor.

## Öğrendiklerim

- **`.env` neden ignore edilmeli?** `.env` içinde API key ve şifre gibi gizli bilgiler olur; repoya girerse herkes erişebilir. Commit'lendikten sonra silinse bile geçmişte kalır, bu yüzden key'in iptal edilip yenilenmesi gerekir.
- **`.gitignore` sadece untracked dosyaları etkiler.** Git'in zaten takip ettiği bir dosyayı ignore listesine eklemek onu takipten çıkarmaz. Takipten çıkarmak için `git rm --cached <dosya>` kullanılır; bu dosyayı diskten silmez, sadece Git'in takibinden çıkarır.
- Bonus değişiklikler `git restore .gitignore notes.txt` ile geri alındı.

## Sözlük

- **`.gitignore`:** Git'in hangi dosya ve klasörleri görmezden geleceğini belirten dosya.
- **Pattern:** `*.log` gibi, birden fazla dosyayı eşleyen kalıp (`*` = herhangi bir karakter dizisi, sonda `/` = klasör).
- **`git rm --cached`:** Dosyayı diskte bırakıp Git'in takibinden çıkarır.
