# Player Skill Tree — PWA

## İçerik
- Çevrimdışı açılabilen PWA
- Skill tree, XP cüzdanı, level ve achievement sistemi
- Görev panosu: görev tamamlayıp XP kazanma
- Skill düğümlerini XP harcayarak açma; eksik XP miktarını görme
- Özel görev ekleme ve görev ödülünü belirleme
- İlerleme tarayıcıda (localStorage) saklanır
- JSON yedek alma / geri yükleme
- Özel beceri ekleme
- Rubik, butterfly knife, satranç, pen spinning, piyano, yazma, programlama, Japonca, İngilizce, oyun, mantık, yaratıcılık ve kol kuvveti dalları

## Android'de kurulum
PWA'nın yüklenebilmesi için HTTPS üzerinden yayınlanması gerekir. En kolay ücretsiz yöntem GitHub Pages:

1. GitHub'da hesap aç veya giriş yap.
2. Yeni bir public repository oluştur. Örn. `player-skill-tree`.
3. ZIP'i çıkar ve içindeki `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` dosyalarını repository'nin ana dizinine yükle.
4. Repository → Settings → Pages bölümüne gir.
5. Build and deployment altında `Deploy from a branch` seç; branch `main`, folder `/(root)` olsun ve Save'e bas.
6. Birkaç dakika sonra GitHub Pages'in verdiği HTTPS adresini Android Chrome'da aç.
7. Chrome menüsünden `Uygulamayı yükle` veya `Ana ekrana ekle` seçeneğine dokun.

## Veri güvenliği
- Tamamlanan görevler bu cihazdaki tarayıcıda tutulur.
- Tarayıcı verilerini temizlemek veya site verilerini silmek ilerlemeyi silebilir.
- Ara sıra uygulamadaki `Export backup` düğmesiyle JSON yedeği indir.
- Başka telefona geçerken aynı dosyayı `Import backup` ile içe aktar.

## Not
Bu paket bir web uygulamasıdır; GitHub Pages'e yüklemeden önce bilgisayarda `index.html` dosyasını açarak temel arayüzü deneyebilirsin. PWA kurulumu ve çevrimdışı önbellek için HTTPS gerekir.
