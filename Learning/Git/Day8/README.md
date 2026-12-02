# Git — Day 8: Connecting to a Remote

**Track:** Git (MasterFabric Academy) · **Gün:** 8 / 16 · **Faz:** Connecting to a Remote

## Yapılan görevler

1. GitHub'da boş bir repo oluşturuldu (`ardadefcoder/git-practice`, README/.gitignore/license olmadan)
2. `git remote add` ile yerel repo GitHub'daki repoya bağlandı
3. `git remote -v` ve `git ls-remote` ile bağlantı doğrulandı
4. Bonus: Fork'a orijinal repoyu gösteren `upstream` remote'u eklendi

## Komutlar ve çıktı

### Alıştırma reposunu bağlama

```bash
$ cd ~/git-practice
$ git remote -v
# (boş — henüz remote yok)

$ git remote add origin https://github.com/ardadefcoder/git-practice.git

$ git remote -v
origin  https://github.com/ardadefcoder/git-practice.git (fetch)
origin  https://github.com/ardadefcoder/git-practice.git (push)

$ git ls-remote origin
# (boş ama hatasız — repo boş, bağlantı çalışıyor)
```

### Bonus: Fork'a upstream ekleme

```bash
$ cd ~/one-hundered-days
$ git remote -v
origin  https://github.com/ardadefcoder/one-hundered-days.git (fetch)
origin  https://github.com/ardadefcoder/one-hundered-days.git (push)

$ git remote add upstream https://github.com/masterfabric/one-hundered-days.git

$ git remote -v
origin    https://github.com/ardadefcoder/one-hundered-days.git (fetch)
origin    https://github.com/ardadefcoder/one-hundered-days.git (push)
upstream  https://github.com/masterfabric/one-hundered-days.git (fetch)
upstream  https://github.com/masterfabric/one-hundered-days.git (push)
```

- `origin` → kendi fork'um; push buraya yapılır.
- `upstream` → MasterFabric'in orijinal reposu; yeni dersler ve düzeltmeler buradan çekilir.

## Öğrendiklerim

- **`git remote add` sonrası GitHub'da bir şey görünür mü?** Hayır. Komut sadece yerel `.git/config` dosyasına remote'un adını ve adresini yazar; internete hiçbir şey göndermez. GitHub'daki repo boş kalır. Göndermek `git push` ile yapılır.
- **`origin` özel bir komut mu?** Hayır, sadece bir isim — remote adresinin kısaltması. Gelenek olarak ana remote'a `origin`, fork'lanan orijinal repoya `upstream` denir.
- `(fetch)` ve `(push)` satırları: aynı remote'tan çekme ve gönderme adresleri (genelde aynıdır).

## Sözlük

- **`git remote`:** Remote bağlantılarını yönetir (`-v` ile adresleri gösterir).
- **Remote:** Başka bir makinede (genelde sunucuda) barındırılan repo.
- **origin:** Ana remote'a verilen geleneksel isim.
- **upstream:** Fork'lanan orijinal repoya verilen geleneksel isim.
- **`git ls-remote`:** Remote'taki branch ve tag'leri listeler; bağlantıyı test etmek için kullanılabilir.
