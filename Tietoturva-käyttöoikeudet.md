**Hakemisto -oikeudet** oletuksena periytyvät.

**Käyttäjäkohtaiset oikeudet:**
Maksimissaan Modify
Yleensä Read & Execute (Excecute tarvitaan, jotta tiedoston saa auki, sen on tiedoston suorittamista/excecute)

## Salasanojen kryptaus

Käyttäjien salasanat kryptataan yksisuuntaisella kaavalla, eli sitä ei ole mahdollisuutta selvittää matemaattisesti. Ainoa tapa on "pommittaa", eli käydä esim.  softalla läpi kaikki mahdolliset salasanat, esim. [L0phtCrack](https://en.wikipedia.org/wiki/L0phtCrack).

Katso myös Rainbow table [täältä](https://en.wikipedia.org/wiki/Rainbow_table).

cat /etc/shadow ja cat etc/psswd - näkee salasanat

## Salasanapalvelut

Erilaisilla salasanapalveluilla voi hallita suuria määriä salasanoja, esim. [KeePass](https://keepass.info/).

Esim. oikeuksista:

Hallinto RX
Varasto RXWD
Administrator FC

Kielto vahvempi, kuin käyttöoikeuden anto, eli jos hakemistoon on estetty kielto kaikilta (everyone), mutta Hallinnolle on annettu oikeudet, niin kielto on aina voimassa. Kieltoa harvoin tarvitaan.

## Salasanat serverit

Serverien kasauksessa salasanat dokumentoidaan. Ne voidaan helposti luoda esim. KeePass generaattorilla ja tallentaa.

Näkymä tietokantapalvelimen Computer Management/SQL Server -kohdasta:

![image](https://user-images.githubusercontent.com/111054270/199685483-59b358d9-894c-47f6-aeaf-82ee016bda15.png)

Tietokantapalvelimien tunnuksien ei kannata toimia tavallisten käyttäjien koneilla.

## Kirjoja

Kevin Mitnick
Petteri Järvinen
Mika Vainio ja Mika Hakala / Docendo

## Levyjen kryptaus

[BitLocker](https://en.wikipedia.org/wiki/BitLocker)

PGP
[Pretty Good Privacy](https://en.wikipedia.org/wiki/Pretty_Good_Privacy)

Lue lisää:
[Tehtävä](https://sites.google.com/site/tietoturva54321/kryptaus/tietojen-salaaminen-kryptaamalla)


**Tunnus/kone - tiedostot/hakemistot**

Serverit ja koneet, jotka liitetty samaan verkkoon. Myös Domain Controlleri, joka "eri lokerossa"

![image](https://user-images.githubusercontent.com/111054270/198207430-f3a20809-440f-419c-a5ce-34c6206f0c7d.png)

![image](https://user-images.githubusercontent.com/111054270/198207494-d4cf3c57-8064-4b95-847d-a44aa6e14ede.png)

**Ryhmät - tietokanta**

Ryhmät muodostuvat työtehtävien tai organisaation rakenteen mukaan. Oikeudet kannattaa antaa ryhmälle, ei yksittäiselle tekijälle. Erilaisia ryhmiä voivat olla mm. osastot, paikkakunnat, käyttöoikeustasot (esim. admins), ohjelimistokohtaiset käyttäjät jne...

![image](https://user-images.githubusercontent.com/111054270/198207379-e567b22e-6e15-4a09-8825-0e1d685a125f.png)

Tietokantapalvelimen löytyvät mm. Computer Management -alla:
![image](https://user-images.githubusercontent.com/111054270/198219638-083c6a2f-4aff-4043-a73e-76dc3eae6f51.png)


Roolit - www-sivusto

Kaikissa AD -koneissa asetukset löytyvät Group Policy Management -alta.

![image](https://user-images.githubusercontent.com/111054270/199669773-f26be7a9-d9bc-4a05-8e70-f13b92de39e6.png)

![image](https://user-images.githubusercontent.com/111054270/199669839-f78f9ec0-a3ca-40c6-a2fb-37b7669f9b18.png)
