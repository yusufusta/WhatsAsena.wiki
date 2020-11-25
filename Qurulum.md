WhatsAsena necə qurular?
 1. Termux və ya iSH yükləyək. Əgər pc’dən edirsinizsə; Powershell admin olarağ açaq.
 2. Kodlarımızı yapışdırağ;
 • Termux: `bash <(curl -L https://t.ly/qYqy)`
 • iOS: iOS desteyi gelmeyib.
 • Windows 10: `Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://gitlab.com/Quiec/whatsasena/-/raw/master/windows.ps1')`
 3. Əgər sizə Y/N kimi suallar çıxsa hamısına Y yazın. Bütün əməliyyatlar problemsiz bitsə qarşınıza bir QR kodu çıxacaq, bu QR kodunu WhatsApp programına oxutmağımız lazımdır. Əməlliyat isə çox asandır;
 • WhatsApp'ı açağ:
 • Yuxarıdakı 3 nöqtəli düyməyə klik’liyək.
 • WhatsApp Web seçək.
 • QR kodunu oxudağ.
 4. Sonra qabağınıza (ASENA;;;) ilə başlayan uzun bir kod verəcək. Bu AsenaDev komandası tərəfindən xüsusi olarağ hazırlanmış String Session'dur. Bunu kopyalayağ.
 5. Bu adrese gedib çəhrayı butona basağ
 6. Aldığınız kodu ASENA_SESSION bölümünə yapıştırağ. 
￼
 7. Heroku API Key ve App Name yaddan çıxarmayın. Güncelleme üçün şərttir. Bunu Asenada necə aldığınızı bildiyniz üçün keçirəm.
 8. Deploy basağ və biraz gözləyək
 9. Dyno açağ (Bilmirsənizsə bura baxa bilərsiniz!)
 10. Botunuz hazırdır! Əmrlər haqqında bilgi almağ üçün .asena yaza bilərsiniz. Unutmayın bot hələ betadadır, xətaları & istekleri üçün mənə Telegram üstünden ya da Dəstək grubuna yaza bilərsiniz.
 ◦