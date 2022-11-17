## Kryprojärjestelmä eng. Cryptosystem

Kryptojärjestelmä on malli, joka salaa selkokielisen viestin lähettäjän päässä ja avaa sen vastaanottajan päässä. Kryptojärjestelmä koostuu algoritmeistä:

* yksi salausavaimen generointiin (encrypt)
* yksi viestin salaukseen
* yksi viestin purkamiseen (decryption)

Usein viesti ja salausavain luodaan samaan aikaan.

Kryptaus muuntaa tekstin ns. salatekstiksi (ciphertext), eli tavallinen selkokielinen teksti salataan matemaattisen algoritmin avulla.

![Kryptojärjestelmä](https://user-images.githubusercontent.com/111054156/202388019-bbe2b1cc-96c6-4a86-8536-a3fc91cae039.png)

(grafiikka @ffagerlund)

## Salausohjelmia

* [VeraCrypt](https://www.veracrypt.fr/en/Home.html) on avoimen lähdekoodin auditoitu ohjelma, paranneltu versio TrueCryptistä, toimii PC:llä ja Mac:lla ja sallii salattujen konttien (containers) teon.

* [BitLocker](https://en.wikipedia.org/wiki/BitLocker) on Windowsiin sisäänrakennettu levyjen salausohjelma, maksullinen.

* [Chiphershed](https://www.ciphershed.org/) on myös paranneltu versio TrueCryptistä, joka toimii vanhojen TrueCrypt -konttien kanssa, toimii Mac, PC ja Linux.

* [FileVault 2](https://support.apple.com/fi-fi/HT204837) on sisäänrakennettu Mac OSX Lioniin ja uudempiin, sallii vain koko levyn salauksen, maksullinen.

* [LUKS](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup) on avoimen lähdekoodin salausohjelma Linuxille, joka tukee monelaisia algoritmejä, mutta ei tarjoa paljon tukea muille järjestelmille.


Tämä tehtävä tehtiin yhdessä @ffagerlund kanssa.

Lähteet:

[Wikipedia](https://en.wikipedia.org/wiki/Cryptosystem)