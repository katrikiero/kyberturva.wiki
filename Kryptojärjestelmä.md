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

* [VeraCrypt](https://www.veracrypt.fr/en/Home.html) on avoimen lähdekoodin auditoitu ohjelma, improves on TrueCrypt, works on Mac and PC, and allows creation of encrypted containers

* Bitlocker on Windowsiin sisäänrakennettu levyjen salausohjelma, maksullinen.

* Ciphershed is another TrueCrypt fork, works with old TrueCrypt containers, is slow with updates, and works on Mac, PC, and Linux

* FileVault 2 is built into Mac OSX Lion and later, only allows full disk encryption, and is not open source

* LUKS is an open-source option for Linux, supports multiple algorithms, but does not offer much support for non-Linux systems


Tämä tehtävä tehtiin yhdessä @ffagerlund kanssa.

Lähteet:

[Wikipedia](https://en.wikipedia.org/wiki/Cryptosystem)