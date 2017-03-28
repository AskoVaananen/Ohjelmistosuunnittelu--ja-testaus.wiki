### Testitapaus ID  : TTID001

  * Testitapauksen suunnittelija: Väänänen Asko
  * Testitapauksen hyväksyjä: Väänänen Asko
  * Luontipvm : 28.3.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Asko Väänänen - testitapaus luotu

### Testitapauksen kuvaus

Tarkistetaan, että dokumentin lataaminen palveluun onnistuu (.Doc .Pdf)

### Testin tavoite

Työ on onnistuneesti ladattu palveluun ja se on avoinna arviointia varten.

### Lähde testille

Testi on suunniteltu [ominaisuuden 1. Työn lataaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-1.-Ty%C3%B6n-lataaminen) pohjalta ja sitä koskevista vaatimuksista.



### Alkutilanne (Pre-state): 

* Työn lataajan täytyy olla kirjautunut palveluun ja opinnäytetyö on hyväksytty arviointia varten (versio 1.00.)

### Testiaskeleet (Test Steps)



| Askel | Odotettu tulos |
|:-:|:-:|
| 1.Klikataan Lataa työ välilehteä | Aukeaa sivu josta voi valita opinnäytetyön, näyttää vain .Doc ja .Pdf päätteiset tiedostot. | 
| 2.Valitaan työ tiedostoista ja klikataan confirm. | Työ tulee palveluun näkyviin (esikatselu valitusta työstä.) | 
| 3.Klikataan Lataa työ varmistusta. | Työ latautuu palveluun ja ilmoittaa bannerilla onnistuneesta latauksesta. |
| 4.Valitaan työlle arvioijat pudotusvalikosta. | Arvioijat tulee aktiiviseksi. |
 
### Huomioitava testin aikana

* Huomio 1: Raportin tulee olla .Doc tai .Pdf päätteinen, muuten työ ei saa latautua palveluun.
* Huomio 2: Esikatselu ladattavasta työstä (nimi) tulee olla esikatseltavana ennen työn latausta.
* Huomio 3: Työlle määritetään vain oikeat arvioijat ja muilla ei ole oikeutta arvioida työtä.

### Testin lopputilanne (End-State)

Raportin lähetys onnistuu sekä .Doc ja .Pdf päätteisillä tiedostoilla. Ilmoitukset arvioijille avoinna olevasta työstä onnistuu. Työ on avoinna arviointia varten.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Testi onnistuu vaatimusten mukaan.
* FAIL: -