# Käytetävyyden ylläpito

##Varmuuskopiot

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