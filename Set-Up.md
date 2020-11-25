**How to set up Whatsasena?**
1. [Termux](https://play.google.com/store/apps/details?id=com.termux) or download [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243) if you using pc; Powershell run as **administrator**.
2. Paste the codes;
    * Termux: `bash <(curl -L https://t.ly/qYqy)`
    * iOS: **There is no support for IOS**
    * Windows 10: `Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://gitlab.com/Quiec/whatsasena/-/raw/master/windows.ps1')`
3. If it asks questions like `Y/N` please type `Y` If all transactions done successfully, you will see a QR code., you need to scan this QR code in the WhatsApp. Process is so simple;
    * Open the WhatsApp.
    * Click on the 3 dots above.
    * Choose Whatsapp Web.
    * Scan the QR code.
4. It will give us long code that starts with `ASENA ;;;`. This String Session specially designed by the `AsenaDev` team. Copy this.
5. Click [This](https://github.com/Quiec/WhatsAsena) link and click the purple button.
6. Paste the code you received into the `ASENA_SESSIONS` section.
    ![Asena Session](https://i.hizliresim.com/NT6br6.png)
7. Don't forget Heroku API Key and App Name. Requires for update. And also language: for English must write `EN`. [I'm passing this because you know how to get this from the `asena`](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme)
8. Press the `Deploy` button and wait a little.
9. Turn on Dyno. [(Click here if you don't know!)](https://github.com/Quiec/AsenaUserBot/wiki/Kurulum-(Eski)#botu-herokuya-deploy-etme)
10. Your bot is ready! Type `.asena` to get information about commands. Don't forget, the bot still in beta. For errors and requests, you can write to me on [Telegram](https://t.me/fusuf) or [Our Support Group](https://t.me/asenasupport)

![](https://i.hizliresim.com/tojBQj.png)

## Translated by @DevXenon 
#### @DevXenon Tarafından Çevrildi.