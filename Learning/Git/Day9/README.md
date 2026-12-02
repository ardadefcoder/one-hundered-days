# Git — Day 9: Pushing Changes

**Track:** Git (MasterFabric Academy) · **Gün:** 9 / 16 · **Faz:** Pushing Changes

## Yapılan görevler

1. `git push -u origin main` ile yerel commit'ler GitHub'a yüklendi
2. Yeni bir branch (`feature/about`) oluşturulup `git push -u` ile remote'a gönderildi
3. `git branch -vv` ve `git branch -a` ile yerel/remote eşleşmeleri incelendi
4. GitHub'da `.gitignore`'daki dosyaların (`.env`, `app.log`, `node_modules/`) yüklenmediği doğrulandı

Repo: https://github.com/ardadefcoder/git-practice

## Komutlar ve çıktı

### main'i ilk kez gönderme

```bash
$ git push -u origin main
Enumerating objects: 33, done.
Counting objects: 100% (33/33), done.
Delta compression using up to 20 threads
Compressing objects: 100% (22/22), done.
Writing objects: 100% (33/33), 2.72 KiB | 347.00 KiB/s, done.
Total 33 (delta 9), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (9/9), done.
To https://github.com/ardadefcoder/git-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

### Yeni branch'i gönderme

```bash
$ git switch -c feature/about
$ echo "hakkımda sayfası" > about.txt
$ git add about.txt
$ git commit -m "feat: add about page"
[feature/about 205dfaa] feat: add about page
 1 file changed, 1 insertion(+)
 create mode 100644 about.txt

$ git push -u origin feature/about
...
remote: Create a pull request for 'feature/about' on GitHub by visiting:
remote:      https://github.com/ardadefcoder/git-practice/pull/new/feature/about
To https://github.com/ardadefcoder/git-practice.git
 * [new branch]      feature/about -> feature/about
branch 'feature/about' set up to track 'origin/feature/about'.
```

### Eşleşmeleri inceleme

```bash
$ git branch -vv
* feature/about 205dfaa [origin/feature/about] feat: add about page
  main          a5753f3 [origin/main] merge: resolve contact conflict

$ git branch -a
* feature/about
  main
  remotes/origin/feature/about
  remotes/origin/main
```

### GitHub kontrolü

`main` üzerinde 11 commit ve şu dosyalar görünüyor: `.gitignore`, `README.md`, `contact.txt`, `login.txt`, `notes.txt`.
🔒 `.env`, `app.log`, `node_modules/` GitHub'da **yok** — `.gitignore` çalışıyor. `todo.txt` de hiç commit'lenmediği için yok.

## Öğrendiklerim

- **`-u` ne işe yarar?** Yerel branch ile remote branch arasında kalıcı bir eşleşme (upstream/tracking) kurar. Bir kez yapıldıktan sonra o branch için sadece `git push` (ve `git pull`) yazmak yeterli; `origin main` yazmaya gerek kalmaz.
- **`remotes/origin/main` yerel `main`'den farklı mı?** Evet. `remotes/origin/main`, GitHub'daki `main`'in **son temas anındaki** (push/fetch) yerel bir kopyası — salt okunur bir yer imi. Canlı değildir; biri GitHub'a push ederse ben `fetch` yapana kadar güncellenmez. Yerel `main` ve `origin/main` farklı commit'leri gösterebilir.
- Push sonrası GitHub, yeni branch için doğrudan Pull Request açma linki veriyor.

## Sözlük

- **`git push`:** Yerel commit'leri remote'a yükler.
- **`-u` / `--set-upstream`:** Yerel branch'i remote branch'e bağlar.
- **Tracking branch:** Bir remote branch'i takip eden yerel branch.
- **`remotes/origin/<branch>`:** Remote branch'in yereldeki son bilinen kopyası.
- **`git branch -vv`:** Branch'leri takip ettikleri remote ile gösterir. **`-a`:** yerel + remote tüm branch'ler.
