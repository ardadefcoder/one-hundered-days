# Git — Day 1: Initializing a Repository

**Track:** Git (MasterFabric Academy) · **Gün:** 1 / 16 · **Faz:** Initializing a Repository

## Yapılan görevler

1. Yeni proje klasörü oluşturuldu
2. Klasöre geçildi
3. `git init` ile repo başlatıldı
4. Gizli `.git` klasörü ile doğrulandı

> Not: Alıştırma, fork'un **dışında** ayrı bir klasörde (`~/git-practice`) yapıldı. Fork zaten bir Git reposu olduğu için içinde tekrar `git init` yapmak iç içe repo oluşturur.

## Komutlar ve çıktı

```bash
$ mkdir ~/git-practice
$ cd ~/git-practice
$ git init
Initialized empty Git repository in C:/Users/ggnoo/git-practice/.git/

$ ls -la
total 32
drwxr-xr-x 1 ggnoo 197609 0 Dec  1 18:35 ./
drwxr-xr-x 1 ggnoo 197609 0 Dec  1 18:35 ../
drwxr-xr-x 1 ggnoo 197609 0 Dec  1 18:35 .git/

$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

## Öğrendiklerim

- **`.git` silinirse ne olur?** `.git` klasörü projenin geçmiş kaydıdır. Silersen bütün commit'lerin, branch'lerin ve ayarların gider; ama dosyaların silinmez, klasör sıradan bir klasöre döner.
- **Var olan bir repoda neden tekrar `git init` yapılmaz?** İki farklı repo oluşur ve içteki repodaki commit'ler dışarıyı etkilemez. Dış repo içteki klasörün dosyalarını takip etmez, push edildiğinde o klasör boş görünür.

## Sözlük

- **`git init`:** Bulunduğun klasörde yeni bir Git reposu oluşturan komut.
- **Repository (repo):** Projenin dosyalarını ve tüm geçmişini tutan klasör.
