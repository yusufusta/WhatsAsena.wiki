**WhatsAsena nece qururlar?**
 
1. [Termux](https://play.google.com/store/apps/details?id=com.termux) ve ya [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243) yükleyek. eger pc’den edirsinizse; Powershell **admin** olarağ açaq.
 2. Kodlarımızı yapışdırağ;
  * Termux: `bash <(curl -L https://t.ly/qYqy)`
    * iOS: **iOS desteği gelmedi.**
    * Windows 10: `Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://gitlab.com/Quiec/whatsasena/-/raw/master/windows.ps1')`
 3. Eger size Y/N kimi suallar çıxsa hamısına Y yazın. Bütün emeliyyatlar problemsiz bitse qarşınıza bir QR kodu çıxacaq, bu QR kodunu WhatsApp programına oxutmağımız lazımdır. emelliyat ise çox asandır;
 • WhatsApp'ı açağ:
 • Yuxarıdakı 3 nöqteli düymeye klik’liyek.
 • WhatsApp Web seçek.
 • QR kodunu oxudağ.
 4. Sonra qabağınıza `ASENA;;;` ile başlayan uzun bir kod verecek. Bu AsenaDev komandası terefinden xüsusi olarağ hazırlanmış String Session'dur. Bunu kopyalayağ.
 5. [Bu](https://github.com/Quiec/WhatsAsena) adrese gedib çehrayı butona basağ
 6. Aldığınız kodu `ASENA_SESSION` bölümüne yapıştırağ. 
￼
 7. Heroku API Key ve App Name yaddan çıxarmayın. Güncelleme üçün şerttir. [Bunu Asenada nasıl aldığınızı bildiğiniz](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme)
 8. Deploy basağ ve biraz gözleyek
 9. Dyno açağ [(Bilmirsenizse buraya baxa bilersiniz!)](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme)
 10. Botunuz hazırdır! emrler haqqında bilgi almağ üçün `.asena` yaza bilersiniz. Unutmayın bot hele betadadır, xetaları & istekleri üçün [mene telegram üsdünden](https://t.me/fusuf) ya da [Destek grubuna](https://t.me/asenasupport) yazabilirsiniz. yaza bilersiniz.
 
![](https://i.hizliresim.com/tojBQj.png)