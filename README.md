<p align="center">
  <img src="images/revaway.png" width="345" alt="RevaWay">
</p>

<p align="center">
  <strong>Windows için ağ yönetimi ve bağlantı testi</strong><br>
  DNS sağlayıcınızı seçin, DPI profillerini yönetin ve bir web sitesine bağlanırken hangi adımın geciktiğini görün.
</p>

<p align="center">
  <a href="https://github.com/DogukanBallioglu/RevaWay-indir/releases/latest/download/RevaWay-Windows-x64.zip"><strong>Windows x64 için indir (.zip)</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DogukanBallioglu/RevaWay-indir/releases/latest">Sürüm notları</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DogukanBallioglu/RevaWay-indir/releases/latest/download/SHA256SUMS.txt">SHA-256</a>
</p>

![RevaWay Kontrol ekranında etkin profil, DNS sağlayıcısı ve ağ adaptörü](images/kontrol.png)

*Ekran görüntüleri simülasyon modunda alındı. Paket sayıları ve bağlantı süreleri örnek değerlerdir.*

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

**DPI aktif** göstergesi motorun çalıştığını belirtir. Belirli bir siteye erişimi kontrol etmek için **URL Testi**’ni kullanın. Bu test motor kapalıyken de çalışır.

![Profiller sayfasında hazır seçenekler ve özel parça boyutu alanı](images/profiller.png)

**Profiller** sayfasında üç hazır seçeneği karşılaştırabilirsiniz. Özel bir değer kullanmak için 1–512 arasında bir tam sayı girin, **Kaydet**’e basın ve **Kontrol** ekranından **Özel**’i seçin. Motor çalışırken profil değiştirmek motoru yeniden başlatır.

> [!NOTE]
> DPI filtresi tüm ağ adaptörlerinde çalışır. Etkinken UDP 53 DNS sorguları OpenDNS’e yönlendirilir. Bu durum yerel ağ adlarının çözülmesini etkileyebilir. Bu yönlendirmeyi istemiyorsanız DPI motorunu kapalı tutun.

## 3. DNS sağlayıcısını değiştirin

1. **Ağ Adaptörü** menüsünden ayarını değiştirmek istediğiniz bağlantıyı seçin.
2. Özel DNS kullanıyorsanız mevcut adreslerinizi not alın.
3. **DNS Sağlayıcı** menüsünden bir sağlayıcı seçin. RevaWay seçimi hemen uygular ve DNS önbelleğini temizler.

![Kontrol ekranında yukarı açılan DNS sağlayıcısı menüsü](images/dns.png)

**Otomatik (DHCP)** seçeneği ağın verdiği DNS ayarlarına döner. Önceden elle girilmiş adresleri geri getirmez. DPI motorunu durdurduğunuzda veya uygulamadan çıktığınızda Windows DNS tercihiniz korunur.

## 4. Bir web adresini test edin

**URL Testi** sayfasına `example.com` gibi bir adres yazın. **Enter**’a veya **Test et** düğmesine basın. Protokol girmezseniz RevaWay HTTPS kullanır.

![Örnek URL için DNS, TCP, TLS ve HTTP süreleri](images/url-testi.png)

| Aşama | Kontrol edilen işlem |
| --- | --- |
| DNS | Alan adı bir IP adresine çözülebiliyor mu? |
| TCP | Sunucuyla bağlantı kurulabiliyor mu? |
| TLS | Güvenli bağlantı kurulabiliyor mu? HTTP adreslerinde bu adım atlanır. |
| HTTP | Sunucu isteğe nasıl yanıt veriyor? |

**Denenmedi** yazan adımlara henüz ulaşılamamıştır. Önce **Başarısız** görünen ilk satıra bakın. Test tek bir `HEAD` isteği gönderir ve yönlendirmeleri takip etmez. Bazı siteler bu isteği reddettiği hâlde tarayıcıda açılabilir.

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

---

Bu depo RevaWay’in Windows paketlerini ve kullanım rehberini içerir. Önceki sürümlere [Sürümler](https://github.com/DogukanBallioglu/RevaWay-indir/releases) sayfasından ulaşabilirsiniz.

[WinDivert 2.2.2-A](https://reqrypt.org/windivert.html) bileşenleri LGPLv3 kapsamında dağıtılır. [WinDivert kaynak kodu](https://github.com/basil00/WinDivert/tree/v2.2.2) ve paketteki `bin/WinDivert-LICENSE.txt` dosyası lisans bilgilerini içerir.
