<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <strong>Türkçe</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> için iki kişilik co-op modu. Bir kafe, ortak kasa.<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0"><strong>1.0 Public Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip"><img width="31%" src="../.github/assets/download-tr.svg" alt="İndir ICS2_Multiplayer_1.0.zip"></a>
  <a href="#gereksinimler-ve-kurulum"><img width="31%" src="../.github/assets/play-tr.svg" alt="Nasıl oynanır"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#özellikler">Özellikler</a> · <a href="#kontroller">Kontroller</a> · <a href="#kayıtlar">Kayıtlar</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Hata bildir</a> · <a href="RELEASE_NOTES.md">1.0 sürüm notları</a>
</p>

> [!IMPORTANT]
> **1.0.0 · UDP 27880** — İki oyuncu da aynı sürümü kurmalı. Kayıtları yedekleyip boş bir yuvada başlayın. Uyku ve yeniden bağlantı sonrası oda sahibinin kontrolleri kilitlenebilir. Oyun içi menü Rusçadır.

## Gereksinimler ve kurulum

[İndirme · **ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip)

- İki ayrı Windows/Steam Internet Cafe Simulator 2 kurulumu, BepInEx 5, aynı mod sürümü.
- Oyunu kapatın; güncellemeden önce çok oyunculu kayıtları yedekleyin ve eski DLL'yi plugins klasörü dışına taşıyın.
- Arşivdeki BepInEx klasörünü `windows_content` içindeki `Internet Cafe Simulator 2.exe` yanına birleştirin. Tek DLL varsa şu konuma yerleştirin: `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Yalnızca bir kopya bırakın.
- **Oda sahibi:** ana menüde «Сетевая игра» (çok oyunculu) → «Создать комнату» (oda oluştur). Kayıt yuvası, karakter, takma ad, port ve isteğe bağlı şifre, PvP ve çarpışma ayarlarını seçin. «Открыть комнату» ile odayı açıp dünya kurulumunu tamamlayın.
- **Misafir:** «Сетевая игра» → «Подключиться» (bağlan). Sahibin IPv4 adresini, aynı portu ve varsa şifreyi yazın. Karakter seçip «Войти в кафе хоста» ile katılın. Kendi kafesini yüklemek gerekmez.
- Çıkmadan önce eldeki nesneleri bırakın, birlikte uyuyun ve gün değişimi ile kayıt işleminin tamamlanmasını bekleyin.

### Ağ bağlantısı

Varsayılan port: `27880/UDP`. Yerel ağda sahibin yerel IPv4'ünü, Porthole gibi ortak sanal ağda ise o ağdaki IPv4'ünü kullanın. `127.0.0.1` yalnız aynı bilgisayardaki iki işlem içindir. Mod Porthole'u kendisi kurmaz ve trafiği şifrelemez; güvenilir ağ kullanın, portu herkese açık internete açmayın.

## Özellikler

Aşağıdaki mekaniklerde 1.0 ağ mantığı bulunur; bazı işlemleri yalnız oda sahibi yürütür. Her senaryo test edilmiş değildir.

### Oda ve oyuncular
- Doğrudan bağlantı, isteğe bağlı şifre, özel UDP portu, protokol uyumluluk kontrolü, bağlantı/gecikme/oyuncu sayısı göstergeleri. Zaman aşımında bir otomatik yeniden bağlanma denemesi; oda kapatma ve misafirin menüye dönmesi.
- Sahibin dünyası, misafirde geçici bellek kopyası. Ortak duraklatmayı sahibi yönetir; misafir dünyayı durdurmadan menüyü açabilir.
- Takma adlar, 3B önizlemeli 12 karakter, kayıtlı seçim ve oyun içi model değiştirme. Görüş yönü, hareket, çömelme, yumruk, jest, elde taşınan eşya, asansörde konum, engel arkasında gizlenen isim.
- İsteğe bağlı oyuncu çarpışması ve dost ateşi, ayrı sağlık, darbe tepkisi, nakavt, iyileşme ve NPC etkileşimleri.
- Ortak uyku ve hazır durumu; günün ilerlemesi için her iki oyuncu onaylar.

### Kafe ve müşteriler
- Ortak para, satın alma ve gelir; sahibi işlemleri doğrular, desteklenen istek kimlikleri tekrarlı işlem riskini azaltır.
- Kafe açma/kapama, tabela, garaj kapısı, ışık ve elektrik paneli.
- PC oturumu talepleri, süre, uzatma, kabul/ret, istasyon tahsisi ve doluluk.
- Müşteri ödemeleri, bildirimler, bahşiş ve ödeme yapmadan ayrılan müşteri durumu/zamanlayıcısı; yorumlar ve puanlar.
- Oyun siparişi, disk teslimi, ödeme; yemek siparişi, hazır olma kontrolü, servis, kabul/iptal ve ödeme.

### Mobilya, ekipman ve alışveriş
- Nesneleri alma, taşıma, fırlatma, yerleştirme; konum/dönüş ve eldeki eşyanın durumu, girişte yerleşimin geri yüklenmesi.
- Masa, sandalye, monitör, kasa, klavye, fare, TV, konsol ve kontrolcü; ekipmanın masalarla bağlantısı.
- Catch Up arcade makineleri: örnek kimliği, sabit konum, sahip ile liste eşleştirme, elektrik kesildiğinde hizmetin durması.
- Fiziksel ve ikinci el mağazaları, ortak stok ve ürün yenileme; Zamazor sepeti, sipariş, teslimat kuyruğu, kutular ve açma.
- Atıştırmalık ve içecek otomatları, oyun koşullarına bağlı madencilik ekipmanı alımı; kafe ve kayıtlı nesne kimlikleri.

### Yönetim, ilerleme ve çalışanlar
- Yönetim PC'si, pencere durumları, uygulama indirme, oyun satın alma, tarifeler, antivirüs tarama/temizleme, Premium ve otomatik istek kabulü.
- Test edilen oyun sürümünde 28 beceri ağacı düğümü ve 5 yükseltilebilir yetenek bulunan iki ilerleme sistemi; puan, seviye, kilit ve sahibi tarafından doğrulanan satın almalar.
- Yükseltmeler, dekor/kaplama, LED rengi, işçi işe alma/çıkarma ve iş günleri; ikinci kafe, ek kabinler, ışık, yönetici.
- Oyun içi madenciler, çiftlikler, ekran kartları ve güç; müzik çalar parça seçimi, tekrar ve rastgele çalma.

### Şehir, günlük hayat ve görevler
- Sahibin yönettiği NPC'ler: doğma, hareket, dönüş, animasyon, sağlık ve eylemler; hareket yumuşatma, gecikmede yedek konum ve istasyon yollarının kurtarılması.
- Kedi, köpek, deve; soyguncu, ekipman hırsızlığı, bombacı, patlama, yangın ve söndürme.
- Zaman, gün, hava, sıcaklık; yağmur gösterimi oyuncunun çatı altında olmasını hesaba katar.
- Kapılar, nakavt sonrası ev kapısı, asansör/kat/kapılar; PC, kapı, fan, klima ve canlıların mesafeye bağlı bazı sesleri.
- Kir, temizlik, koku ve sprey; klima manuel/otomatik ayarı, fan ve oda sıcaklıkları.
- Mutfak kapakları, fırın/pizza, ekmek/tost makinesi, kahve makinesi, sürahi ve fincan doldurma.
- Ev yükseltmeleri, buzdolabı ve eşin iş/para/ruh hali gibi aile durumları; eğitim ve bazı şehir görevleri, aşamalar, işaretler.

### Mini oyunlar
- Blackjack: ortak dağıtıcı, ayrı eller ve kararlar, ortak kasadan bahis, sahibin hesapladığı sonuç.
- At yarışı: ortak yarış ve kazanan, basış başına oyun içi $100, at başına ortak $1.000 sınır, sahibi tarafından ödeme.
- Kulüp slot makineleri: makaralar ve doluluk; tüm ödeme senaryoları doğrulanmadı. Tüm bahisler yalnızca oyun parasıdır.

## Kontroller
- **E:** bağlama bağlı oyun etkileşimi (satın alma, ödeme, yemek, disk veya bahis).
- **Esc:** oyun menüsü; sahibi ortak duraklatabilir.
- **F8:** co-op paneli: rol, bağlantı, ping, para, NPC, asansör, sipariş, mobilya; bekleyen PC isteği, karakter/model değiştirme, rapor kaydetme ve çıkış.

## Kayıtlar

Sahip için üç ayrı çok oyunculu yuva, yeni dünya veya tek oyunculu ilerlemenin ayrı kopyası; ilk testte boş yuva önerilir.

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

Dosyalar `coop-1.save`–`coop-3.save`. Dolu yuva açıldığında `.save.bak` güncellenir. Oda açılmadan silme işlemi `.deleted-….bak` kopyasını saklar. Kurtarmak için oyunu kapatın, mevcut dosyayı başka yere alın, yedeği `coop-N.save` adıyla kopyalayın. Tek oyunculu `save-data.save` dosyasına yazmayın. Sürüm geri alırken iki oyuncu da aynı eski DLL'ye, gerekirse sahibi eski kayıt yedeğine dönmeli.

## Test durumu

Proje notlarına göre iki yerel oyun işlemiyle yapılan testlerde son farenin eşzamanlı alımı tek ürün ve $152 harcama, dört Catch Up makinesi yeniden girişte aynı konum, elektrik kesilince oturumların durması, uykudan sonra gün/para/35 eşya eşleşmesi, sonraki girişte 37 eşya/$14.736/125 stok kalemi, 19 saniyelik kopmadan sonra otomatik dönüş, zorlanan at yarışı bitişinde tek ödeme ve oda kapanışında menüye dönüş gözlendi. Satın alma testinde E girişi, diğer çoğu senaryoda test kodu kullanıldı.

Uzun Porthole oturumları, gecikme, eşya taşırken kopma, uzak NPC ve hayvanlar, elle kutu açma/yerleştirme, doğal at yarışı bitişi, ev kapısı, animasyon ve ses hâlâ test ediliyor. Unity aydınlatma/nesne boşaltma hatalarının modla ilgisi bilinmiyor. Steam eşleştirmesi, dört kişi veya rekabet modu yoktur.

## Sorun giderme ve hata bildirimi

Menü görünmüyorsa BepInEx ve DLL yolunu; bağlantı olmuyorsa aynı sürüm, IPv4, UDP port, parola ve ortak ağı kontrol edin. [Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) üzerinden sürüm, roller, ağ, oyun günü, adımlar ve her oyuncunun gördüğü sonucu bildirin. Her iki bilgisayardan `BepInEx/LogOutput.log` ve F8 raporu `BepInEx/ICS2Coop_RuntimeDump.txt` ekleyin. Adres, parola ve kişisel bilgileri temizleyin.

ICS2 Multiplayer, yapay zekâ destekli geliştirilmiş (vibe coding) gayriresmî bir topluluk modudur; temel oyun gereklidir ve oyun dosyaları içermez.

## Geliştiriciler

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)
