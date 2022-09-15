# Käytetävyyden ylläpito

## Varmuuskopiot

Varmuuskopioinnin suunittelussa huomioitavaa:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen tehdään -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differenatiaalivarmistus (differential bakcup): kaikki edellisen varmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tiedostot varmistetaan ja merkitään varmistetuiksi.

## Palauttaminen

**Differentiaalistrategiassa** palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentiaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

**Inkrementaalivarmistuksessa** palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä, kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen defferentiaalivarmistuksen tekniikassa.

## Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistuten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:

1. Vikasietoisilla levysalijärjestelmillä -> **RAID** (Redundant Array of Inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (duplexing) Lisää [Raidista täällä](https://en.wikipedia.org/wiki/Standard_RAID_levels).

2. Ryvästämällä palvelimella (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication)

3. Tapahtumakäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD - Create, Update, Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta. Lisää [logeista täällä](https://en.wikipedia.org/wiki/Transaction_log).

Palautus: Täysvarmistus + viimeinen differentiaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistus median sisältö pitää myös verrata alkuperäiseen mediaan -> verify.