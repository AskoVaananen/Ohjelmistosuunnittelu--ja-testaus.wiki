### Testitapaus ID  : TTID002, TTID003, TTID004

  * Testitapasten suunnittelija: Väänänen Asko
  * Testitapausten hyväksyjä: Väänänen Asko
  * Luontipvm : 28.3.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Asko Väänänen - testitapaus luotu

### Testitapausten kuvaus

1. Tarkistetaan, että itsearvion suorittaminen onnistuu latauksen jälkeen.
2. Tarkistetaan, että ohjaajat voivat arvioida työn.
3. Tarkistetaan, että tilaaja voi arvioida työn.

### Testien tavoitteet

#### 1. Tarkistetaan, että itsearvion suorittaminen onnistuu latauksen jälkeen.

Itsearvion suorittaminen onnistuu ja arvio kirjataan järjestelmään.

#### 2. Tarkistetaan, että ohjaajat voivat arvioida työn.
1. Ohjaaja ja 2. Ohjaaja arvioivat työn ja arviot kirjataan järjestelmään.  
#### 3. Tarkistetaan, että tilaaja voi arvioida työn.
Tilaaja arvioi työn ja arvio kirjataan järjestelmään.

### Lähde testille

Testi on suunniteltu [ominaisuuden 2. Työn arviointi](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-1.-Ty%C3%B6n-arviointi) pohjalta ja sitä koskevista vaatimuksista sekä käyttötapauksista.



### Alkutilanne (Pre-state): 

* Palvelun täytyy olla aktiivinen ja työn täytyy olla ladattu palveluun arviointia varten. Arvioijien on täytynyt saada kutsut arviointia varten. Arvioijilla täytyy olla toimivat tunnukset.

### Testiaskeleet (Test Steps)



| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Klikataan arvioi työ välilehteä | Aukeaa sivu, jossa on saatavilla pudotusvalikossa arvioitavana olevat työt.  | 
| 2. Valitaan työ valikosta ja klikataan ok. | Työ tulee esikatseluun (eli mikä on valittu aktiiviseksi) | 
| 3. Klikataan arvioi työ | Selain siirtyy uudelle sivulle jossa näkyy työn tiedot, sekä arviointi kohdat. |
| 4. Arvioidaan työ ohjeiden mukaisesti ja oikeudenmukaisesti. | Arviointityökaluun tulee pallukoita valittujen arvioiden kohdalle. |
| 5. Painetaan "tallenna arvio" varmennetta | Palvelu näyttää ilmoituksen onnistuneesta arvioinnista |
 
### Huomioitava testin aikana

* Huomio 1: Arviointi tulee olla mahdollista vain oikeudet saaneille henkilöille
* Huomio 2: Pudotusvalikossa ei saa näkyä kuin arvioijalle avoinna olevat työt.
* Huomio 3: Arvio ei saa tallentua jos kaikkia kohtia ei ole täytetty.

### Testin lopputilanne (End-State)

1. Itsearviointi onnistuu ja arvio tallentuu palveluun.
2. Ohjaajille tulee näkyviin kaikki opinnäytetyöt.
3. Tilaajan antama arvio onnistuu ja arvio tallentuu palveluun.


### Testin "tuomio"/tulos (Pass/Fail Criteria):
#### 1. Tarkistetaan, että itsearvion suorittaminen onnistuu latauksen jälkeen.
* Tulos: PASS: Työn arviointi onnistuu ja tallentuu palveluun.
#### 2. Tarkistetaan, että ohjaajat voivat arvioida työn.
* Tulos: FAIL: Pudotusvalikossa näkyy liikaa töitä arvioitavaksi.
#### 3. Tarkistetaan, että tilaaja voi arvioida työn. 
* Tulos: PASS: Työn arviointi onnistuu ja tallentuu palveluun