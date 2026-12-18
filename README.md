# MMO item cooldown

Minecraft **1.21.11** (Fabric) için istemci taraflı cooldown HUD'u. Sunucuda MMO eşyalarının (ability/skill) bekleme sürelerini ekranında çubuk olarak gösterir; F10 ile yerleşimini, rengini, dilini ve görünümünü düzenleyebilirsin.

- Yalnızca istemci tarafı (client-only), sunucuya bir şey göndermez, makro/otomatik tıklama yapmaz.
- Ekranda debug satırı yoktur; içerik tamamen salt-okunurdur.
- Java 21+, Fabric Loader 0.20.x

## İndirme

En son sürüm: [GitHub Releases](https://github.com/ZeraCross/MMO-ITEMS-COOLDOWN-MOD/releases/latest) · [Modrinth](https://modrinth.com/mod/mmo-item-cooldown) (inceleme onayından sonra)

- `mmo-cooldown-hud-1.0.0.jar` → Modrinth App profilinin `mods` klasörüne at.
- `mmo-cooldown-hud-guncelleyici.zip` → arkadaşlar için otomatik güncelleyici (aşağıya bak).

## Arkadaşlar için otomatik güncelleme

1. Releases sayfasından `mmo-cooldown-hud-guncelleyici.zip` dosyasını indir ve bir klasöre çıkar.
2. `Guncelle.bat` dosyasına çift tıkla.
3. Güncelleyici en son sürümü **GitHub Releases**'ten indirir (olmazsa **Modrinth**'ten), SHA256'sını doğrular ve Modrinth profillerindeki eski jar'ın yerine atomik olarak koyar (yedek: `profiles\<profil>\mmocd-backup\`).
4. Minecraft açıksa jar'a dokunmaz; "oyunu kapatıp tekrar çalıştır" der.

İsteğe bağlı: `Guncelle.bat` dosyasına sağ tık → "Kısayol oluştur" → kısayolu masaüstüne taşı. Her güncellemeden sonra kısayola tıklamak yeterlidir.

## F10 düzenleyici

Oyun içinde **F10** (veya `/mmocd edit`):

- Çubukları sürükle, köşeden boyutlandır, tekerlekle ölçekle, ok tuşlarıyla 1 px kaydır (Shift: 10 px).
- Ctrl+tık ile çoklu seçim, Ctrl+Z geri al, Ctrl+C/V kopyala-yapıştır.
- Köşeye yerleştir, hizala, eşit aralıkla, ortala.
- **Dil** düğmesi: Minecraft 1.21.11'de bulunan tüm diller (141 kod: `en_us` + 140 dil dosyası) listelenir; F10 düzenleyici metinleri her dil için çevrilmiştir (tablo: `core/LangAll.java`; `en_ud` ters çevrilmiş İngilizce, `lol_us`/`tlh_aa`/`qya_aa`/`tok` gibi kurgu diller İngilizce). Seçim `config/mmo-cooldown-hud.json` içindeki `hud.language` alanında saklanır (boş = Minecraft dilini takip et).
- **Ayarlar** düğmesi: görünüm, renk paleti, hazır sesi, titreşim, PvP modu, kompakt mod vb.

## Yapılandırma

`config/mmo-cooldown-hud.json` — izlenen eşyalar, bekleme süreleri, renkler, yerleşimler ve dil burada tutulur. Dosyayı elle düzenledikten sonra oyun içinde `/mmocd reload` komutunu kullan.
