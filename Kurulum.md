**WhatsAsena nasıl kurulur?**
1. [Termux](https://play.google.com/store/apps/details?id=com.termux) veya [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243) indirelim. Eğer pcden yapıyorsanız; Powershell açıp `Set-ExecutionPolicy RemoteSigned -scope CurrentUser
` ardından `Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')` kodunu yapıştıralım.
2. Kodlarımızı yapıştıralım;
    * Termux: `bash <(curl -L https://t.ly/qYqy)`
    * iOS: `apk update && apk add bash curl && curl -L -o whatsasena.sh https://t.ly/OtJ1 && chmod +x whatsasena.sh && bash whatsasena.sh`
    * Windows 10: `scoop update && scoop install nodejs --global && scoop install git && git clone https://github.com/quiec/whatsasena && cd whatsasena && npm install @adiwajshing/baileys && npm install chalk && node qr.js`
3. Tüm işlemler sorunsuz olursa karşınıza bir QR kodu çıkacaktır, bu QR kodunu WhatsApp uygulamasında okutmamız gerekmektedir. İşlem ise çok basit;
    * WhatsApp'ı açalım.
    * Yukarıdaki üç noktaya tıklayalım.
    * WhatsApp Web seçelim.
    * QR kodunu okutalım.
4. Ardından bize `ASENA;;;` ile başlayan bir uzun kod verecektir. Bu AsenaDev ekibi tarafından özel olarak tasarlanmış String Session'dır. Bunu kopyalayalım.
5. [Bu](https://github.com/Quiec/WhatsAsena) adrese gelip mor butona tıklayalım.
6. Aldığınız kodu `ASENA_SESSION` bölümüne yapıştıralım.
    ![Asena Session](https://i.hizliresim.com/NT6br6.png)
7. Heroku API Key ve App Name unutmayın. Güncelleme için şarttır. [Bunu Asenada nasıl aldığınızı bildiğiniz](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme) için geçiyorum.
8. Deploy basalım ve biraz bekleyelim.
9. Dyno açalım. [(Bilmiyorsan buraya bakabilirsin!)](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme)
10. Botunuz hazır! Komutlar hakkında bilgi almak için `.asena` yazabilirsiniz. Unutmayın bot hala betada hataları & istekler için [bana Telegram üzerinden](https://t.me/fusuf) ya da [Destek grubuna](https://t.me/asenasupport) yazabilirsiniz.

![](https://i.hizliresim.com/tojBQj.png)