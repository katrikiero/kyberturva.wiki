Lisätään AD-koneeseen itse rakennettu sisäinen sertifikaatti.

**Serfikaattia voidaan käyttää:**
* julkisen avaimen salaus (public key cryptography) (epäsymmetrinen salaus) [lisää suomeksi](https://fi.wikipedia.org/wiki/Julkisen_avaimen_salaus) tai [englanniksi](https://en.wikipedia.org/wiki/Public-key_cryptography)
* digitaaliset sertifikaatit (digital certificates)
* digitaaliset allekirjoitusominaisuudet (digital signature)

Sertifikaatilla voidaan varmistaa henkilön, laitteen tai palvelun identiteetti sitomalla se yksityiseen avaimeen (private key).

Aiheesta [Microsoftin sivuilla](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831740(v=ws.11))

Sertifikaattijärjestelmissä on aina [pääsertifikaattipalvelin](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/install-the-certification-authority) (Certification Authority).

**Ennen sertifikaattipalvelun lisäämistä, AD-kone pitää:**
* nimetä ja nimeä ei voi enää sen jälkeen muuttaa
* konfiguroida
* lisätä staattinen IP-osoite
* liittää kone domainiin

Ohjeet yllä olevien asetusten tekmiseen löytyy [Core network components](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide).

## Hajautusalgoritmi SHA-2

Sertifikaatit perustuvat hajautusalgoritmeihin. Microsoft on siirtynyt kokonaan SHA-1:stä SHA-2:een vuonna 2021. Lue lisää [SHA-2:sta](https://en.wikipedia.org/wiki/SHA-2) (Secure Hash Algorithm 2), joka koostuu kryptografisista hajautusalgoritmeistä (hashfunction). Sama suomeksi [täällä](https://fi.wikipedia.org/wiki/Hajautusalgoritmi).

AD-koneelle lisätään ensin uusi CA-ominaisuus:

![image](https://user-images.githubusercontent.com/111054270/203719913-e725c342-d1d0-4d56-8445-46d5fdc5f51c.png)

![image](https://user-images.githubusercontent.com/111054270/203720853-55b286bf-d624-4b19-a31c-8aa309366262.png)

![image](https://user-images.githubusercontent.com/111054270/203721241-aaa7a485-efa6-4d8b-bfb0-698a502e5bc3.png)

![image](https://user-images.githubusercontent.com/111054270/203721381-7815cf6d-0d2f-4c87-8883-576ad7e2d420.png)

![image](https://user-images.githubusercontent.com/111054270/203721470-2a5c8b69-7651-4a58-9541-3e4b94f822f6.png)

![image](https://user-images.githubusercontent.com/111054270/203721684-a5ecbcab-32e3-4496-b68c-49d2a260041c.png)

![image](https://user-images.githubusercontent.com/111054270/203721873-ab726838-996c-446e-a047-e8195d89b58d.png)

Sertifikaattien hallinta löytyy asennuksen jälkeen Tools-valikon alta:

![image](https://user-images.githubusercontent.com/111054270/203722248-9611fadd-e3d8-4f08-879d-a09f4e187121.png)

Template -kohdasta näkee, että mitä sertifikaatteja palvelu pystyy tällä hetkellä antamaan. Niitä saa lisättyä lisää klikkaamalla kansion päällä oikealla ja valitsemalla "mananage".

![image](https://user-images.githubusercontent.com/111054270/203722832-f0076f11-1d3b-4e73-b5d6-e0ad3b0ece5d.png)

Sertifikaattia voi hakea koneen omalla ohjelmalla:

![image](https://user-images.githubusercontent.com/111054270/203734634-6b72c82b-e7c5-4fff-b530-a84ae916cf08.png)

![image](https://user-images.githubusercontent.com/111054270/203735200-76628600-a668-4666-ba5f-ea8c2f8b5d51.png)

Löytyy myös selainpohjainen työkalu, jolla sertifikaatteja voidaan hallinnoida:

Microsoftin [Security](https://learn.microsoft.com/en-us/windows/security/) opiskelusivusto. 

