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

* Äärimmäisen harvoin 0 pistettä
* n. viiden vuoden sisällä 1 pistettä
* 1-2 vuoden välein 2 pistettä
* Useammin 3 pistettä

![riskienhallintakaavio](https://user-images.githubusercontent.com/111054270/187872569-e9cd176c-2a2d-48b3-9cd1-7928eb437566.png)
