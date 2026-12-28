# Korix kurulum notu

## Korix nedir

Korix, bilgisayarındaki uygulamaları, işlemciyi, belleği, diski ve ağı gösteren gelişmiş bir görev yöneticisi. Telefonundan da bilgisayarına bakabilir, onu kilitleyebilir, kapatabilir ve evdeysen açabilirsin. Telefonunun ekranını bilgisayarında da gösterebilirsin. Hesap açman gerekmez.

Gerekenler:

- Windows 10 ya da 11 (64 bit) bir bilgisayar
- Telefon için Android 8 ya da üstü, 64 bit bir telefon ve kayıtlı bir parmak izi
- Eşleme sırasında telefon ile bilgisayarın aynı Wi-Fi ağında olması

İndirme adresi: [github.com/efelegendary/korix-surum/releases/latest](https://github.com/efelegendary/korix-surum/releases/latest)

**Korix zaten kuruluysa** yeniden kurma. Bilgisayarda ve telefonda Korix'in **Ayarlar** sayfasını açıp güncelle; telefonunu yeniden eklemen gerekmez.

## Bilgisayara kurulum

Korix henüz dijital imzalı olmadığı için Windows birkaç uyarı gösterir. Bunlar beklenen uyarılar; dosyayı yalnızca yukarıdaki adresten indir.

1. Sayfadan **KorixKurulum** ile başlayan .exe dosyasını indir. Chrome "yaygın olarak indirilmiyor" derse **Sakla**'yı seç.
2. Dosyayı çalıştır. Mavi "Windows kişisel bilgisayarınızı korudu" ekranı çıkarsa **Ek bilgi**'ye, sonra **Yine de çalıştır**'a bas.
3. Yönetici izni sorulur ve yayımcı "Bilinmeyen" görünür. **Evet** de.
4. Kurulum bitince Korix açılır ve 4 adımlı tanıtım ekranı gelir. Masaüstünde Korix simgesi oluşur.

Korix arka planda çalışır. Simgesi görev çubuğunda, saatin yanında durur. Pencereyi kapatsan da telefonun bağlanabilir.

Kablo çıkınca ya da ağın değişince Windows Güvenlik Duvarı Korix için izin sorabilir. Bu beklenen bir soru, programda sorun olduğu anlamına gelmez.

**Ev ağın Windows'ta "Özel" olmalı.** Windows yeni ağları çoğu zaman "Genel" sayar ve o zaman telefonun evden doğrudan bağlanamaz. Korix'te **Uzaktan açma** sayfası bunu gösterir. Düzeltmek için Windows'ta Ayarlar → Ağ ve İnternet → bağlantının özellikleri → **Özel ağ**'ı seç. Bunu yalnızca kendi ev ağında yap.

## Telefona kurulum

Korix şimdilik Play Store'da yok; uygulamayı aynı adresten APK olarak kuruyorsun.

1. Bilgisayarda Korix'te **Telefonlar → Telefon ekle → Telefona kur**'a bas ve çıkan QR kodu telefonunun kendi kamerasıyla okut; indirme sayfası açılır. İstersen adresi elle de açabilirsin. **.apk** ile biten dosyayı indir.
2. Dosyayı aç. Android, tarayıcının uygulama yüklemesine izin vermeni ister: izin ver ve geri dön.
3. Play Protect bir uyarı gösterirse **Ayrıntılar**'a, sonra **Yine de yükle**'ye dokun.

"Paket ayrıştırılamadı" hatası alırsan telefonun 32 bit olabilir; Korix o telefonlarda çalışmıyor.

## Telefonu bilgisayara ekleme

Bu adımı bir kez yaparsın; telefon ve bilgisayar aynı Wi-Fi ağında olmalı.

1. Bilgisayarda Korix'te **Telefonlar → Telefon ekle**'ye bas. Ekranda 2 dakika geçerli bir QR kod çıkar.
2. Telefonda Korix'i aç, **Kumanda**'yı seçip **Devam**'a dokun ve QR kodu okut. (Ev yardımcısı, evde sürekli şarjda duran eski bir telefon içindir.)
3. Telefon 6 haneli bir kod gösterir. Bu kodu bilgisayardaki pencereye yaz.
4. Telefon parmak izini ister. Telefonunda kayıtlı parmak izi yoksa Korix eklemen için ayarı açar. Kapatma, kilitleme gibi her komut bundan sonra parmak izinle onaylanır.

Telefona sonradan yeni bir parmak izi eklersen Korix'in anahtarı güvenlik gereği geçersiz olur. O zaman telefonu bilgisayara yeniden eklemen gerekir.

Bilgisayarı telefondan açmak (uyandırmak) için bilgisayarın kabloyla modeme bağlı olması ve birkaç ayarın açık olması gerekir. **Uzaktan açma** sayfası bunları tek tek kontrol eder.

## Telefonun ekranını bilgisayara yansıtma

1. Telefonda Korix'te bilgisayarının sayfasını aç ve **Ekranı yansıt**'a dokun.
2. Kalite **Otomatik** seçili gelir, öyle bırak ve **Parmak iziyle başlat**'a dokun.
3. Android izin isterse izin ver. "Ses kaydı" izni telefonda çalan sesi göndermek içindir, mikrofonun dinlenmez. Android 14 ve üstünde sorulursa **tüm ekranı** seç.
4. Görüntü bilgisayarda ayrı bir pencerede açılır. Durdurmak için telefondaki **Yansıtmayı durdur**'a dokun ya da bilgisayardaki pencereyi kapat.

Bilmen gerekenler:

- Bildirimler dahil ekranında ne varsa bilgisayarda görünür. Banka uygulamaları ve bazı video uygulamaları siyah çıkar.
- Telefon ya da bilgisayar kilitlenince yansıtma durur.
- Ses için Android 10 ya da üstü gerekir. Ses bilgisayardan çıkarken telefonunki kapanır.
- **Akıcı** kalite telefonu çok yorar; takılma ve gecikme artabilir. Sorun olursa Otomatik'e dön.
- Mobil veride ya da zayıf Wi-Fi'da görüntü bozulur. Bağlantı düzelince kalite birkaç saniyede geri gelir.
- Görüntünün çevresindeki boşluk siyahtır. Pencerenin başlığındaki güneş düğmesi açık renge, ay düğmesi siyaha çevirir. Düğmeyi görmüyorsan pencereyi genişlet.
- Korix yansıtması şimdiye kadar iki telefonda denendi (Samsung Galaxy A71 ve TECNO Spark 8C). Seninkinde renkler bozuksa, görüntü gelmezse ya da "Hata kodu" çıkarsa kodu ve telefonunun modelini bana yaz.
- "Bu bağlantıda yansıtma yapılamıyor" yazarsa telefonun ve bilgisayarın aynı ağda olduğuna, ağın da "Özel" olduğuna bak.
- "Bilgisayardaki Korix eski" yazarsa iki tarafı da güncelle.

## Güncelleme, kaldırma ve gizlilik

- **Güncelleme:** Korix günde bir kez yeni sürüm olup olmadığına bakar ve yalnızca haber verir. Sen "Güncelle" demeden hiçbir şey inmez. Bilgisayarda yönetici izni istenir. Bilgisayarda yeni sürümle sorun çıkarsa Ayarlar'dan önceki sürüme dönebilirsin.
- **Kaldırma:** Bilgisayarda Windows Ayarlar → Uygulamalar → Korix → Kaldır. Telefonda normal uygulama silme.
- **Gizlilik:** Ölçümler ve geçmiş yalnızca senin bilgisayarında saklanır; hesap yok. Evin dışındayken bağlantı ortak bir aktarma sunucusu üzerinden geçebilir, ama baştan sona şifrelidir; sunucu içeriği okuyamaz. Ekran görüntüsü bu sunucudan hiç geçmez ve Korix onu kaydetmez. Telefondaki QR okuyucu Google'ın ML Kit bileşenini kullanır; bu bileşen Google'a telefon modeli, Android ve Korix sürümü, kuruluma özel bir kimlik, süre ve hata kodu gibi tanı ve kullanım bilgileri gönderebilir ([Google'ın listesi](https://developers.google.com/ml-kit/android-data-disclosure)).
- **"Telefonlarını yeniden ekle" bildirimi:** Korix'in telefon listesi bozulmuş ve kurtarılamamış demektir. Bilgisayarda **Telefonlar → Telefon ekle** ile telefonunu yeniden ekle.
- **Korix kapanırsa:** Arka planda çökerse birkaç saniyede kendiliğinden yeniden açılır. Saatin yanındaki simgeden **Korix'ten çık** dersen kapalı kalır.
- **Sorun olursa:** Ekranın görüntüsünü, telefonunun modelini ve ne yaptığını bana yaz.
