# Linux notları

## W1 – Linux Fundamentals Part 1 (TryHackMe)

- `whoami` → hangi kullanıcıyım
- `echo "metin"` → metni ekrana yazar
- `ls` → klasördekileri listeler (`-a` gizlileri de, `-l` ayrıntılı)
- `cd klasor` → klasöre gir | `cd ..` üst klasör | `cd ~` ev dizini | `cd -` önceki klasör
- `cat dosya` → dosyanın içini gösterir
- `pwd` → hangi klasördeyim
- `find . -name "*.txt"` → dosya ara (yıldızlı aramada tırnak şart)
- `grep "kelime" dosya` → dosya içinde kelime ara
- `&` arka planda çalıştır | `&&` ilki başarılıysa ikinciyi çalıştır | `;` her durumda sırayla
- `>` dosyaya yaz (eskiyi siler) | `>>` dosyanın sonuna ekle
- Ctrl+C iptal | Tab otomatik tamamlama | ↑↓ komut geçmişi
- Terminalde kopyala/yapıştır: Ctrl+Shift+C / Ctrl+Shift+V

## W2 – OverTheWire Bandit 0-4 (3 Aralık 2026)

- 0→1: `ssh -p 2220 kullanici@sunucu` ile bağlanma; şifre yazarken ekranda görünmez
- 1→2: `-` adlı dosya → `cat ./-` veya tam yol. Tek başına `-`, cat için "klavyeden oku" demek
- 2→3: boşluk + baştaki tire → `cat "./--ad"` veya `cat -- "--ad"` veya Tab ile `\`
- 3→4: nokta ile başlayan dosya gizlidir → `ls -a`
- 4→5: `file ./*` ile hepsinin türüne bak, `ASCII text` olanı oku
- `ls -la` satırının ilk harfi: `-` dosya, `d` klasör. `cd` sadece klasöre girer
- Ders: `data` türündeki dosyayı `cat` ile açma; terminal bozulursa `reset`
- Tam yol `/`'dan başlar; göreli yol bulunduğun yerden (`.` / `..`)

**Açık kalan:** —
