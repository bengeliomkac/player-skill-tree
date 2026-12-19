# Player Skill Tree — Dark Realm Edition

## Yeni özellikler
- Tamamen koyu/siyah RPG arayüzü.
- Her beceri dalı için Noob → Beginner → Intermediate → Advanced → Pro → God rank yolu.
- Her dalda 5 ayrı boss, rakip adı, meydan okuma koşulu ve boss zafer geçmişi.
- Boss zaferleri XP boost vermez; rank ilerlemesi tamamlanan beceriler ve meydan okumalarla açılır.
- Piyano dalına nota okuma laboratuvarı eklendi: C4–C5, C5–C6, C3–C4 ve C2–C3 aralıkları.
- Nota laboratuvarında porte üzerinde rastgele nota gösterilir; doğru cevap, deneme ve doğruluk kaydedilir.
- Eski v2 kayıtları aynı localStorage anahtarıyla korunur; yeni boss ve nota istatistikleri otomatik eklenir.
- PWA çevrimdışı çalışma, görevler, XP, skill unlock, achievement ve JSON yedekleme özellikleri korunur.

## GitHub Pages'e güncelleme
1. ZIP'i çıkar.
2. İçindeki `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` ve `README.txt` dosyalarını mevcut GitHub deposunun ana dizinine yükle.
3. Aynı isimli dosyaların üzerine yazmayı onayla ve commit et.
4. GitHub Pages aynı URL'de yeni sürümü yayınlar. İlk yenilemede internet bağlantısı açık olsun.
5. Telefonda uygulamayı tamamen kapatıp tekrar aç; gerekirse sayfayı yenile.

## Önemli
- İlerleme aynı cihazın tarayıcısında localStorage ile saklanır. Site verilerini temizlemek ilerlemeyi silebilir; Export backup ile yedek al.
- Eski v2 kayıtları korunur; yeni eklenen piyano görevleri ve boss kayıtları eski ilerlemeyi silmez.
- Kol dalındaki meydan okumalar güvenli teknik ve sürdürülebilir gelişime dayanır. Gerçek bilek güreşi maçı zorunlu değildir; ağrıya veya zorlayıcı rekabete girme.
