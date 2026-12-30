<p align="center">
  <img src="images/revaway.png" width="345" alt="RevaWay">
</p>

<p align="center">
  <strong>RevaWay 0.6.1 · Windows için ağ yönetimi ve bağlantı testi</strong><br>
  Bağlantı gecikmesini canlı izleyin, DNS ve DPI ayarlarınızı yönetin, web sitelerinin yanıt sürelerini ölçün.
</p>

<p align="center">
  <a href="https://github.com/DogukanBallioglu/RevaWay/releases/latest/download/RevaWay-Windows-x64.zip"><strong>Windows x64 için indir (.zip)</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DogukanBallioglu/RevaWay/releases/latest">Sürüm notları</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DogukanBallioglu/RevaWay/releases/latest/download/SHA256SUMS.txt">SHA-256</a>
</p>

![RevaWay Kontrol ekranında etkin profil, DNS sağlayıcısı ve ağ adaptörü](images/kontrol.png)

*Ekran görüntüleri simülasyon modunda alındı. Paket sayıları ve bağlantı süreleri örnek değerlerdir.*

## Projenin amacı ve kullanım sorumluluğu

RevaWay, Windows’ta bağlantı sorunlarını incelemek, DNS ve DPI ayarlarının etkilerini karşılaştırmak ve ağ teknolojilerini uygulamalı olarak öğrenmek amacıyla geliştirilen deneysel bir yazılım projesidir.

**RevaWay’i indirmek ve kullanmak tamamen isteğe bağlıdır.** Uygulama yönetici yetkisiyle çalışır. DNS değişiklikleri ve DPI denemeleri aynı bilgisayardaki diğer uygulamaların bağlantılarını da etkileyebilir. Kullanmadan önce mevcut ağ ayarlarınızı not alın. Yalnızca yönetmeye yetkili olduğunuz ağlarda, geçerli mevzuata ve ağın kullanım kurallarına uygun şekilde kullanın.

Yazılım olduğu gibi sunulur. Kesintisiz çalışma, belirli bir siteye erişim veya her ağda aynı sonuç garanti edilmez. Kullanıcı, seçtiği ayarların ve kullanımının sorumluluğunu üstlenir. Geliştirici, yürürlükteki hukukun izin verdiği ölçüde, kullanımdan doğabilecek bağlantı kesintileri, yapılandırma sorunları ve diğer zararlardan sorumluluk kabul etmez.

## 1. İndirin ve çalıştırın

1. Yukarıdaki **Windows x64 için indir** bağlantısından `RevaWay-Windows-x64.zip` dosyasını indirin.
2. ZIP dosyasına sağ tıklayıp **Tümünü ayıkla** seçeneğini kullanın. Önceki sürüm açıksa sistem tepsisindeki simgeden **Çıkış**’ı seçin.
3. Çıkardığınız klasörde **`RevaWay.exe`** dosyasını açın. `WebView2Loader.dll` ve `bin` klasörü aynı dizinde kalmalı.
4. Windows yönetici onayı ister. Uygulamanın ağ ayarlarını değiştirebilmesi ve WinDivert sürücüsünü yükleyebilmesi için bu izin gerekir.

> [!IMPORTANT]
> Uygulama imzasızdır. Paketi yalnızca bu sayfadaki sürüm bağlantısından indirin. Windows x64 ve [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) gerekir. WinDivert bileşenleri pakete dahildir.

<details>
<summary>İndirilen dosyanın bütünlüğünü nasıl kontrol ederim?</summary>

ZIP dosyasının bulunduğu klasörde PowerShell açın ve şu komutu çalıştırın.

```powershell
Get-FileHash .\RevaWay-Windows-x64.zip -Algorithm SHA256
```

Sonucun aynı sürüme ait `SHA256SUMS.txt` içindeki değerle eşleştiğini kontrol edin. Eşleşmiyorsa dosyayı çalıştırmayın.

</details>

## 2. Kontrol ekranından bir profil seçin

**Kontrol → DPI Profili** menüsünden bir profil seçin ve **Başlat**’a basın. Çalışma süresi ve yakalanan paket sayısı üst bölümde görünür. **Durdur** ile motoru kapatabilirsiniz.

**DPI aktif** göstergesi motorun çalıştığını belirtir. Belirli bir siteye erişimi kontrol etmek için **Tanılama** sayfasını kullanın. Bu test motor kapalıyken de çalışır.

![Profiller sayfasında hazır seçenekler ve özel parça boyutu alanı](images/profiller.png)

**Profiller** sayfasında üç hazır seçeneği karşılaştırabilirsiniz. Özel bir değer kullanmak için 1–512 arasında bir tam sayı girin, **Kaydet**’e basın ve **Kontrol** ekranından **Özel**’i seçin. Motor çalışırken profil değiştirmek motoru yeniden başlatır.

> [!NOTE]
> DPI profilleri tüm ağ adaptörlerindeki trafiği etkileyebilir. Bu sürüm DNS sorgularını OpenDNS’e yönlendirmez.

### Canlı grafiği nasıl okurum?

**Kontrol** ekranındaki grafik son 60 saniyeyi gösterir. RevaWay seçilen adaptörün birincil IPv4 DNS sunucusunu ölçer. Art arda iki ICMP isteği yanıtsız kalırsa aynı sunucuya TCP 53 üzerinden bağlanmayı dener. Hedef veya yöntem değiştiğinde grafik sıfırlanır. Sağ üstteki duraklatma düğmesiyle ölçüme ara verebilirsiniz. Bu işlem DNS tercihinizi değiştirmez.

| Gösterge | Anlamı |
| --- | --- |
| Ping | ICMP yanıt süresi veya TCP bağlantısının kurulması için geçen süre (ms). |
| Jitter | Ardışık yanıt süreleri arasındaki farkların mutlak değerlerinin ortalaması (ms). |
| Kayıp | 900 ms içinde yanıt gelmeyen ICMP isteklerinin yüzdesi. TCP ölçümünde veya hiç ICMP yanıtı alınmadığında bu alanda çizgi görünür. |

Grafikteki değer DNS sunucusuna bağlantı süresidir. Bir web sitesinin yanıtını incelemek için **Tanılama** sayfasını kullanın.

## 3. DNS sağlayıcısını değiştirin

1. **Ağ Adaptörü** menüsünden ayarını değiştirmek istediğiniz bağlantıyı seçin.
2. Özel DNS kullanıyorsanız mevcut adreslerinizi not alın.
3. **DNS Sağlayıcı** menüsünden bir sağlayıcı seçin. RevaWay seçimi hemen uygular ve DNS önbelleğini temizler.

![Kontrol ekranında yukarı açılan DNS sağlayıcısı menüsü](images/dns.png)

**Otomatik (DHCP)** ağın verdiği DNS ayarlarını kullanır. RevaWay ilk değişiklik öncesinde adaptörün otomatik veya elle girilmiş IPv4 DNS ayarlarını yerel olarak `%APPDATA%\tr.agmerkezi.desktop\dns-restore.json` dosyasına kaydeder. **Durdur**, **Çıkış** veya kaldırma hazırlığı önceki ayarları geri yükler. DPI kapalıyken DNS değiştirdiyseniz **Geri yükle** düğmesini kullanın. Windows üzerinden sonradan yaptığınız değişiklikler korunur.

## 4. Bağlantıyı test edin ve ayarları karşılaştırın

**Tanılama** sayfasında **Sağlayıcıyı belirle → İzin ver** ile operatör adını gösterebilirsiniz. Bu seçenek açıkken sayfa açılışında ve test başlarken RevaWay `ipinfo.io/org` adresine bağlanır. IPinfo dış IP adresinizi görür. Bilgi simgesinden algılamayı kapatabilirsiniz. Testler için izin vermeniz gerekmez.

Web adresi alanına `example.com` gibi bir adres yazın. **Enter**’a veya **Test et** düğmesine basın. Protokol girmezseniz RevaWay HTTPS kullanır.

![Örnek URL için DNS, TCP, TLS ve HTTP süreleri](images/url-testi.png)

| Aşama | Kontrol edilen işlem |
| --- | --- |
| DNS | Alan adı bir IP adresine çözülebiliyor mu? |
| TCP | Sunucuyla bağlantı kurulabiliyor mu? |
| TLS | Güvenli bağlantı kurulabiliyor mu? HTTP adreslerinde bu adım atlanır. |
| HTTP | Sunucu isteğe nasıl yanıt veriyor? |

**Denenmedi** yazan adımlara henüz ulaşılamamıştır. Önce **Başarısız** görünen ilk satıra bakın. Test IPv4 ve IPv6 üzerinden ayrı `HEAD` istekleri gönderir ve yönlendirmeleri takip etmez. Bazı siteler bu isteği reddettiği hâlde tarayıcıda açılabilir.

Sağ paneli aşağı kaydırarak seçili DNS sunucusuna yapılan 10 ölçümün sonuçlarını ve DPI paket sayaçlarını görebilirsiniz.

![Bağlantı kalitesi ve DPI sayaçları](images/baglanti.png)

### Ayarları karşılaştır

1. Aynı alana sorgu parametresi içermeyen bir HTTPS adresi girin. Hassas bilgiler içeren bağlantıları kullanmayın.
2. **Ayarları karşılaştır → Analizi başlat** ile önce mevcut ayarları sınayın. Test sırasında Windows DNS ayarı ve DPI profili geçici olarak değişebilir. Ağ bağlantısını değiştirmeyin.
3. Gerekirse hazır profiller ve DNS seçenekleri sırayla denenir. İlk iki başarılı HTTP 2xx yanıtını veren alternatif önerilir. Analiz tamamlanınca veya iptal edildiğinde önceki ayarlara dönülür.
4. **Doğrula ve uygula** ile öneriyi tekrar sınayın. İki başarılı yanıtın ardından aynı adrese 30 saniyede altı HTTPS isteği gönderilir. Mevcut ayarlar ilk iki denemede çalışıyorsa kararlılık testi doğrudan bu ayarlarla yapılır.

![Örnek karşılaştırmada altı denemeden dördü başarılı ve önceki ayarlar geri yüklenmiş](images/kararlilik.png)

| Kararlılık | Başarılı istek | Önerilen ayarlar |
| --- | --- | --- |
| Kararlı | 6/6 | Etkin kalır |
| Dalgalı | 1–5/6 | Önceki ayarlara dönülür |
| Başarısız | 0/6 | Önceki ayarlara dönülür |

Her isteğin zaman aşımı dört saniyedir. Kararlılık değerlendirmesi test edilen adres ve ölçüm süresiyle sınırlıdır.

## 5. Hata kayıtlarını inceleyin

**Kayıtlar → Hata** filtresiyle başarısız işlemleri bulun. **Kopyala** yalnızca görünen satırları panoya alır. Destek talebine eklemeden önce alan adlarını ve kişisel bilgileri kontrol edin. **Temizle** listedeki tüm kayıtları siler.

![Kayıtlar sayfasında zaman damgaları ve işlem filtreleri](images/kayitlar.png)

## 6. Başlangıç ve kapanış davranışını ayarlayın

![Ayarlar sayfasında başlangıç tercihleri ve WinDivert dosyalarının durumu](images/ayarlar.png)

| Ayar | Etkisi |
| --- | --- |
| Windows ile başlat | Windows oturumu açıldığında RevaWay’i başlatmayı dener. |
| Kapatınca sistem tepsisine küçült | Pencereyi kapattığınızda uygulama arka planda çalışmaya devam eder. Tamamen kapatmak için tepsiden **Çıkış**’ı seçin. |
| Uygulama açılınca son profili otomatik başlat | RevaWay açıldığında son seçilen DPI profilini çalıştırır. |

**DPI bileşenleri** bölümünde **Hazır** yazması dosyaların bulunduğunu gösterir. **Eksik** görürseniz ZIP dosyasının tamamını çıkardığınızdan emin olun.

**Durdur** DPI işlemini sonlandırır ve yedeklenen DNS ayarlarını geri yükler. Sistem tepsisindeki **Çıkış** uygulamayı kapatır ve bu klasörden yüklenen WinDivert sürücüsünü başka bir uygulama kullanmıyorsa durdurmayı dener.

## 7. RevaWay’i kaldırın veya güncelleyin

1. **Ayarlar → RevaWay’i kaldır** seçeneğini açın.
2. **Kaldırmaya hazırla** düğmesine basın. RevaWay iki otomatik başlatma seçeneğini kapatır, DPI işlemini sonlandırır ve WinDivert kullanımını kontrol eder.
3. **RevaWay kaldırılmaya hazır** mesajını gördüğünüzde **Çıkış**’ı seçin. Uygulama kapandıktan sonra yalnızca ZIP’ten çıkardığınız RevaWay klasörünü silin.

![Ayarlar ekranında kaldırma onayı ve Vazgeç düğmesi](images/kaldirma.png)

Dosyalar otomatik silinmez. Kayıtlı uygulama tercihleri korunur. Geçici DNS değişiklikleri geri alınır. WinDivert kullanımdaysa ilgili uygulamayı kapatıp **Tekrar dene**’yi seçin. Sürücü kullanımı doğrulanamazsa RevaWay sürücüyü zorla durdurmaz.

**Eski sürümden güncelliyorsanız** sistem tepsisinden **Çıkış**’ı seçin ve yeni ZIP’i ayrı bir klasöre çıkarın. Eski klasördeki `WinDivert64.sys` kilitliyse Windows ile otomatik başlatmayı kapatıp bilgisayarı yeniden başlatın. RevaWay’i açmadan önce eski klasörü silin.

## Bilinen sınırlamalar

- Bu Windows x64 sürümü imzasızdır. Tüm operatörlerde ve modemlerde denenmemiştir. Otomatik karşılaştırma ve DNS geri yükleme akışının tamamı gerçek ağ değişiklikleriyle uçtan uca doğrulanmamıştır.
- HTTPS testi yalnızca girilen adresin yanıtını ölçer. Yönlendirme, oturum açma, sesli görüşme ve uygulamanın diğer servisleri ayrıca kontrol edilmelidir. Bazı siteler HEAD isteklerini reddeder.
- IPv6 altyapısı olmayan bir ağda IPv4 çalışırken IPv6 testi başarısız olabilir. Ping yanıtı alınamaması tek başına internet kesintisi anlamına gelmez.
- VPN, ortak altyapı ve tarayıcının güvenli DNS ayarları sonuçları etkileyebilir. Sağlayıcı adı dış IP adresinin bağlı olduğu ağı gösterir ve aboneliğinizdeki şirketten farklı olabilir.
- Eski sürümlerden kalan yedeksiz DNS ayarları kurtarılamaz. Adaptör çevrimdışıysa yeniden bağlandıktan sonra **Geri yükle** seçeneğini kullanın.

---

Bu depo RevaWay’in Windows paketlerini ve kullanım rehberini içerir. Önceki sürümlere [Sürümler](https://github.com/DogukanBallioglu/RevaWay/releases) sayfasından ulaşabilirsiniz.

[WinDivert 2.2.2-A](https://reqrypt.org/windivert.html) bileşenleri LGPLv3 kapsamında dağıtılır. [WinDivert kaynak kodu](https://github.com/basil00/WinDivert/tree/v2.2.2) ve paketteki `bin/WinDivert-LICENSE.txt` dosyası lisans bilgilerini içerir.
