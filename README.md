# claude-fenerbahce

Claude masaüstü uygulaması için sarı-lacivert tema modu.

> **Claude düşünürken tribün susmasın.**

https://github.com/user-attachments/assets/e49578f2-cf03-471e-9357-acbcddbee0c9

## Ne yapar

- **Tema:** Lacivert-sarı renkler; arka planda arma, forma çizgileri ve stadyum ışıkları.
- **5 yıldız:** Context penceresi doldukça armanın üstündeki yıldızlar yanar; her %20'de bir yıldız.
- **Maç kartı:** Sıradaki maç, maç sırasında canlı skor ve dakika, bitince birkaç saat sonuç. Süper Lig, Avrupa kupaları ve Türkiye Kupası.
- **Marş:** Claude cevap yazarken `assets/mars.mp3` çalar, cevap bitince durur. `/mars` sesi kapatıp açar.

## Kurulum

1. Repoyu klonla.
2. İstersen kendi `mars.mp3` dosyanı `assets/` klasörüne koy. Arma ilk açılışta [Wikipedia'dan](https://en.wikipedia.org/wiki/File:Fenerbah%C3%A7e.svg) kendiliğinden çekilir ([ayrıntılar](assets/README.md)).
3. `~/.claude/settings.json` dosyasına klasörün yolunu ekle:
   ```json
   "env": { "CLAUDE_CODE_PLUGIN_DIRS": "C:\\yol\\claude-fenerbahce" }
   ```
4. Claude'u tamamen kapatıp aç.

Fenerbahçe Spor Kulübü ile bağlantısı yoktur; arma ve marş repoda yer almaz.

---

**English:** A navy-and-yellow theme mod for the Claude desktop app: crest in the backdrop, five stars that light up as the context window fills, a live Fenerbahçe match card, and your own `assets/mars.mp3` playing while Claude answers (`/mars` toggles it). Add the folder to `CLAUDE_CODE_PLUGIN_DIRS` in `~/.claude/settings.json` and restart. Not affiliated with Fenerbahçe SK.
