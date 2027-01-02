<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <strong>Türkçe</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · En fazla 4 oyuncu · Ortak kasa<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4"><strong>1.3.4 Preview</strong></a> · Windows x64 / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.3.4/ICS2_Multiplayer_1.3.4.zip"><img width="31%" src="../.github/assets/download-tr.svg" alt="İndir ICS2_Multiplayer_1.3.4.zip"></a>
  <a href="#gereksinimler-ve-kurulum"><img width="31%" src="../.github/assets/play-tr.svg" alt="Nasıl oynanır"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#özellikler">Özellikler</a> · <a href="#kontroller">Kontroller</a> · <a href="#kayıtlar">Kayıtlar</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Hata bildir</a> · <a href="RELEASE_1.3.4.md">1.3.4 sürüm notları</a>
</p>

> [!IMPORTANT]
> Kayıtları yedekleyin ve boş bir ortak oyun yuvası seçin.

Dört kişiye kadar oynanabilen, ücretsiz ve resmî olmayan topluluk modu. Her oyuncunun kendi Steam lisansı, çevrimiçi Steam istemcisi ve aynı **1.3.4.0** sürümü olmalıdır. Menü Rusçadır.

### 1.3.4 · Public Preview

En fazla üç arkadaşınla oyna. Ekran kartı tak, birlikte BTC üret ve kurucu tarafından belirlenen kurdan işlem yap. Işıklar, tamamlanan görevler ve ofis seviyeleri geri yüklenir. Eldeki ekipmanın satışını oda sahibi doğrular.

## Gereksinimler ve kurulum

1. Her bilgisayarda da Internet Cafe Simulator 2’yi Steam üzerinden açıp kapatın. [Windows x64 için BepInEx 5.4.23.6](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) arşivini çalıştırılabilir dosyanın yanındaki `windows_content` klasörüne çıkarın. Ana menüye gelip oyundan çıkın.
2. Eski eklentileri plugins klasöründen çıkarın. Mod arşivindeki `BepInEx` klasörünü oyundakiyle birleştirin. Yalnızca bir `BepInEx/plugins/ICS2Coop/ICS2Coop.dll` kalsın.
3. **Сетевая игра → Steam** seçin. Oda sahibi **Создать комнату** ile boş bir yuva seçip şifre belirler. Varsayılan **Друзья** yalnızca Steam arkadaşları içindir. **Открыть комнату** ile odayı açıp **Esc → Сетевая игра → Копировать код комнаты** ile kodu kopyalayın. Kodu ve şifreyi özel olarak paylaşın.
4. Misafir **Подключиться** ekranında kodu ve şifreyi girip **Войти в кафе хоста** düğmesine basar. Listede görünmek için oda sahibi açılıştan önce **Публичная** seçer ve şifre içermeyen bir ad yazar. Misafir **Список комнат Steam → Обновить** ile listeyi yeniler, şifreyi girip **Войти** seçer.
5. UDP / Porthole için tüm oyuncular elle mod değiştirir. Aynı güvenilir ağda oda sahibinin IPv4 adresini ve UDP 27880 bağlantı noktasını kullanın. UDP trafiği şifrelenmez. F8 de paneli açar.

## Özellikler

Aşağıdaki mekaniklerde 1.3.4 ağ mantığı bulunur; bazı işlemleri yalnız oda sahibi yürütür. Her senaryo test edilmiş değildir.

### Oda ve oyuncular
- **UDP** · Doğrudan bağlantı, isteğe bağlı şifre, özel UDP portu, protokol uyumluluk kontrolü, bağlantı/gecikme/oyuncu sayısı göstergeleri. Zaman aşımında bir otomatik yeniden bağlanma denemesi; oda kapatma ve misafirin menüye dönmesi.
- Sahibin dünyası, misafirde geçici bellek kopyası. Ortak duraklatmayı sahibi yönetir; misafir dünyayı durdurmadan menüyü açabilir.
- Takma adlar, 3B önizlemeli karakter, kayıtlı seçim ve oyun içi model değiştirme. Görüş yönü, hareket, çömelme, yumruk, jest, elde taşınan eşya, asansörde konum, engel arkasında gizlenen isim.
- İsteğe bağlı oyuncu çarpışması ve dost ateşi, ayrı sağlık, darbe tepkisi, nakavt, iyileşme ve NPC etkileşimleri.
- Ortak uyku ve hazır durumu; günün ilerlemesi için tüm oyuncular onaylar.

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

Dosyalar `coop-1.save`–`coop-3.save`. Dolu yuva açıldığında `.save.bak` güncellenir. Oda açılmadan silme işlemi `.deleted-….bak` kopyasını saklar. Kurtarmak için oyunu kapatın, mevcut dosyayı başka yere alın, yedeği `coop-N.save` adıyla kopyalayın. Tek oyunculu `save-data.save` dosyasına yazmayın. Sürüm geri alırken tüm oyuncular aynı eski DLL'ye, gerekirse sahibi eski kayıt yedeğine dönmeli.

## Test durumu

Steam üzerinden dört bilgisayarla test henüz doğrulanmadı. Yeni kontrol çantadan satışları kapsamıyor. Kayıt oda sahibinde kalır ve oda sahipliği devredilemez.

## Geliştiriciler

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)

[v1.3.4](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4) · [v1.2](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.2) · [v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
