# Git — Day 5: Branching

**Track:** Git (MasterFabric Academy) · **Gün:** 5 / 16 · **Faz:** Branching

## Yapılan görevler

1. `git branch` ile yeni bir branch oluşturuldu (`feature/login`)
2. `git switch` ile yeni branch'e geçildi
3. Yeni branch'te commit atıldı
4. `main`'e dönülüp orada da ayrı bir commit atıldı; `git log --graph` ile ayrılan geçmiş görüntülendi

## Komutlar ve çıktı

```bash
$ git branch
* main

$ git branch feature/login
$ git switch feature/login
Switched to branch 'feature/login'

$ git branch
* feature/login
  main

$ echo "login sayfası" > login.txt
$ git add login.txt
$ git commit -m "feat: add login page"
[feature/login 84a65e9] feat: add login page
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt

$ git switch main
Switched to branch 'main'

$ ls
README.md  app.log  node_modules/  notes.txt  todo.txt
# login.txt yok — feature/login branch'inde duruyor

$ echo "iletişim sayfası" > contact.txt
$ git add contact.txt
$ git commit -m "docs: add contact info"
[main adc0794] docs: add contact info
 1 file changed, 1 insertion(+)
 create mode 100644 contact.txt

$ git log --oneline --graph --all
* adc0794 (HEAD -> main) docs: add contact info
| * 84a65e9 (feature/login) feat: add login page
|/
* 24f4d34 chore: add .gitignore
* 84c0098 docs: update README and notes
* 47166a3 docs: add notes
* 6daa695 docs: add README
```

İki hat `24f4d34` commit'inden ayrılıyor: `main` ve `feature/login` artık farklı yönlerde ilerliyor.

## Öğrendiklerim

- **`main`'e geçince `login.txt` neden kayboldu?** Branch'te oluşturulan dosya `main`'e gitmez. Dosya silinmedi; `feature/login` branch'indeki commit'te duruyor. `git switch` çalışma klasörünü geçilen branch'in son haline göre değiştirir.
- **Neden doğrudan `main`'de çalışılmaz?** Branch'ler `main`'i bozmadan deneme yapmaya ve hata yapabilmeye izin verir. Ayrıca birden fazla kişi paralel çalışabilir ve `main` her zaman çalışır durumda kalır; branch'teki kod incelendikten sonra `main`'e birleştirilir.
- **Branch nedir?** Bir commit'i gösteren hafif bir etiket; dosya kopyalamadığı için anında oluşur.

## Sözlük

- **`git branch`:** Branch'leri listeler, oluşturur veya siler.
- **`git switch`:** Branch'ler arasında geçiş yapar (yeni ve daha anlaşılır komut).
- **`git checkout`:** Branch değiştirme veya dosya geri yükleme için kullanılan eski komut.
- **Branch:** Bağımsız bir geliştirme hattı.
- **HEAD:** Şu an üzerinde bulunduğun commit/branch'i gösteren işaretçi.
