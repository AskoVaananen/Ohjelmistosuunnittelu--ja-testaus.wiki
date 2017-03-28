### Testitapaus ID  : TTID005

  * Testitapauksen suunnittelija: Väänänen Asko
  * Testitapauksen hyväksyjä: Väänänen Asko
  * Luontipvm : 28.3.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Asko Väänänen - testitapaus luotu

### Testitapauksen kuvaus

Tarkistetaan, että annettujen arvioiden perusteella palvelu antaa oikean kokoanisarvosanan.

### Testin tavoite

Koosteen kokonaisarvosana on oikea pohjautuen annettuihin yksilöarvioihin.

### Lähde testille

Testi on suunniteltu [ominaisuuden 3. Avioiden koostaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-3.-Arvioiden-koostaminen) pohjalta ja sitä koskevista vaatimuksista.



### Alkutilanne (Pre-state): 

* Kaikkien on täytynyt jättää arviot testattavasta opinnäytetyöstä, muuten kokonaisarvion antaminen ei ole mahdollista. Testityön tulee olla ladattu palveluun. 

### Testiaskeleet (Test Steps)



| Askel | Odotettu tulos |
|:-:|:-:|
| 1. Arvioijat tekevät arvion työstä (ohjaajat antavat kaikista arvosanan 3, itsearvio kaikista 2, tilaajan arvio kaikista 4. | Arviot tallentuvat palveluun ja 1. ohjaaja klikata "Kooste arvioista" kohtaa | 
| 2. 1.ohjaaja klikkaa "Kooste arvioista" kohtaa | Palveluun avautuu ikkuna jossa näkyy kaikkien arvioijien antamien arvioiden arvosana ja kokonaisarvosana | 
| 3. Lasketaan keskiarvot (3,2 ja 4) yhteen ja jaetaan arvioiden määrällä. | Laskettu tulos vastaa palvelun laskemaa tulosta. |

 
### Huomioitava testin aikana

* Huomio 1: Täytyy ottaa huomioon mahdolliset painotukset arvosanoissa.


### Testin lopputilanne (End-State)

Arvosana on oikein ja palvelu laskee arvosanan tarkasti arvioiden perusteella.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Testi onnistuu vaatimusten mukaan.
* FAIL: -