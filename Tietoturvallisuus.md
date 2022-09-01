# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu kolme eri osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys/saavutettavuus (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös:
4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation) pitää olla lokiseuranta, jotta näkee esim. ketä on nähnyt tai tallentanut tietoja

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. Käyttöoikeuksien hallinta tehdään tiedosto - tai tietokantakohtaisesti. 

## Eheys
Tiedot ovat paikkansa pitäviä  ja liittyvät toisiinsa oikealla tavalla. 

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi aikaa. Tämä on hyvin tilannesidonnaista - esim. sairaalassa puhutaan joskus jopa sekunneista.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään, että kuka tietojärjestelmiä käyttää ja voidaan osoittaa, että kuka teki muutoksia tiedostoihin tai katseli niitä. Tietosuojalaki Suomessa perustuu EU:n tietosuojalakiin. Luotettava tunnistautuminen vaatisi nykyään pankkitunnistautumisen, mutta tämä ei ole käytössä esim. kaikissa verkkokaupoissa. Lokijärjestelmät ja sähköinen tunnistus, autentikaatio (Authentication).

# Riskienhallinta
Tietoturvallisuuden ylläpito on osa riskienhallintaa. Siihen kuuluu riskien tunnistaminen (etsiminen), niiden vaikutusten arviointi (mitä vaikuttaa jos vahinko tapahtuu)

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit, potentiaaliset riskit ja tulevaisuus eli uhkakuvat.

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys

Todennäköisyyksiä pitää arvioida tilastojen ja datan perusteella. Miten useasti riski todennäköisesti realisoituu.

* Äärimmäisen harvoin 1 pistettä
* n. viiden vuoden sisällä 2 pistettä
* 1-2 vuoden välein 3 pistettä
* Useammin 4 pistettä

![riskienhallintakaavio](https://user-images.githubusercontent.com/111054270/187872569-e9cd176c-2a2d-48b3-9cd1-7928eb437566.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat, eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla.

* Hyväksytään riski, eli otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* Pienennetään riskiä tekemällä varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi-> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n 
tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa kolmen vuoden välein kilpailutettava operaattori.

![rasekonverkonkaavio drawio](https://user-images.githubusercontent.com/111054270/187894694-53277a9d-20c4-4ef8-92bd-b7e721d57788.png)

# Riskikartoitus

Tehtävänä on lähteä oman ryhmän kanssa miettimään riskejä:
* Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?
* Mihin tietoturvallisuuden osa-alueisiin se vaikuttaisi?
 
Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.

Teimme ryhmän kanssa Mind Mapin, joka löytyy toisen ryhmäläisen Githubista: https://github.com/eeroleppalehto/Kyberturvallisuus/blob/main/docs/Pictures/TietoturvaMindMap.png