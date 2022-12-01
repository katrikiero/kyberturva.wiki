# Mikä

## Käynnistyslohkovirukset


## Virusohjelmat


## Makrovirukset

# Miten

## Siirrettävä media


## Sähköposti/internet-ohjelmistopalvelimet


## Verkkomadot

# Mitä

## Levittyy

## Tuhoaa

Virus voi kadottaa tiedostoja tai hakemistoja, riippuen siitä mitä virus on ohjelmoitu tekemään. Kryptovirus voi myös salata tiedostot ja niihin ei pääse enää kiinni. Näihin auttaa varmistukset, eli on aina oltava backup.

## Muuttaa

Virus voi sekoittaa tiedostoja, esim. vaihtaa sisältöjä dokumentista, muuttaa sopimusten summia tms.

## Vakoilee

Seuraa käyttäjän toimia koneella ja välittää sitä tietoa muualle tai käyttää hyväkseen. Virus toimii etähallinnan tavoin, eli se voi jopa ottaa käskyjä vastaan muualta.

# Tartunta

Virus aktivoituu vain ajettaessa. Aktivoitumisen jälkeen virus voi toimia taustaohjelmana. Virus suorittaa sen jälkeen toimintaansa ohjelmoituja tehtäviä samalla tavoin kuin mikä tahansa muu sovellus. Osa sovelluksista voi automaattisesti aktivoida viruksen.

# Viruksen havaitseminen

## Tiedostot ja keskusmuisti

Näiden havaitseminen perustuu merkkijonohakuun -> Jos pöpö on nimellä "minäolenpöpö", lähdetään skannausohjelmalla/virusohjelmalla hakemaan tälläistä merkkijonoa. Sovelluksissa on tietokanta, josta ne voidaan katsoa.

## Verkkoliikenne

Edellisen lisäksi poikkeavat liikennöivät sovellukset ja liikennöinti-protokollat.

# Hoito tartunnan jälkeen

## Puhdistus, disinfect

Pyrkii poistamaan virustartunnan tiedostosta varsinaista tietoa muuttamatta

Jos virus on aktivoitunut, sen poisto voi olla hankalaa ja se saattaa kaataa koko koneen. Jos esim. BIOS tai kiintolevy on saastunut, niiden puhidstus voi olla hankalaa. Osa viruksista piiloutuu järjestelmässä alueille, joista tiedostoja ei normaali tilanteissa voi poistaa.

Virukset voivat myös väistää hakuja, jolloin sitä on vaikea löytää.

Puhtaat asennusmediat ovat tärkeitä, jotta vältytään viruksilta ja kone voidaan esim. asentaa uudestaan.

# Haittaohjelmistot

Haittaohjelmistojen ja virusten välinen ero on häilyvä. Lähinnä jako johtuu historiallisista syistä. Haittaohjelmat olivat usein alkuaikoina kaupallisia sovelluksia

# Torjuntatekniikat

## Passiivinen

Sovelluksella suoritetaan tallenusmedioiden virustarkistus ajastetusti tai manuaalisesti

## Aktiivinen

Käytössä ohjelma, joka tarkkailee järjestelmässä tapahtuvia lataus/tallennus, eli esim. Windowsin oma torjunta

## Torjuntajärjestelmät

## Työasema / Palvelin

Virustorjuntasovellus asennettuna. Tunnistusmerkkijonot päivitetty ajantasalle. Koneella on tekstitiedostoloki, joka ottaa tiedon talteen ja ilmoittaa siitä.

## Keskitetty virustorjunta

Hallintapalvelin vastaa asennuksista sekä torjuntasovelluksen asetuksista. Tämä on parempi vaihtoehto isoille verkoille, joissa useita koneita. Hallintapalvelin ottaa hälytykset keskitetysti ja suorittaa tunnistusmerkkijonojen päivitykset keskitetysti. 

# Torjuntajärjestelmät

## Palvelinkohtainen virustorjunta

Sähköpostijärjestelmät analysoi tulevaa/lähtevää postia ja pyrkii estämään virusten leviämisen sähköpostin välityksellä.

## Palomuurit

Analysoidaan suoraan verkossa tapahtuvaa liikennettä ja pyritään estämään virusten tulo sisäverkkoon ulkopuolelta. 

# Keskitetyn virustorjunnan käyttö

Asennetaan F-Secure Policy Management Server: [F-Secure Policy Manager 15.30](https://www.withsecure.com/en/support/product-support/business-suite/policy-manager#download)

**Tuetut järjestelmät:**
Policy Management Server: Windows-palvelimet, Linux (Redhat, Suse, Debian)
Policy Management Console: Windows-palvelimet ja työasemat, Linux (Redhat, Suse, Debian), AutoDiscover pohjainen client asennus ei toimi

Spyware
Riskware
Malware
Quarantine
Endpoint detection
Eicar test file

* Virustorjuntaohjelmat

[F-secure](https://www.f-secure.com/fi) - Suomalainen

[Kaspersky](https://www.kaspersky.com/) - Venäjällä kehitetty, nykyään Sveitsissä
