# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Asiakasprofiilit)
* [Sidosryhmäkuva](Sidosryhmäkuva)
* [Asiakaspolku](Asiakaspolku)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tässä vaatimusmäärittelyssä keskitytään opinnäytetyön arviointityökalun vaatimusmäärittelyyn.  Opinnäytetyön arviointityökalu kehitetään, koska opinnäytetyön arviointia varten on olemassa varsin huonot ohjeet ja halutaan koota arviot yhteen paikkaan helposti saataville.



### Palvelukuvaus

Palvelu toimii web-selaimessa, palvelu on tehty opinnäytetyön arviointia varten. Opinnäytetyö ladataan palveluun opiskelijan toimesta, jota voi sitten eri arvioijat arvioida suoraan palvelussa, kun se on kerran sinne ladattu. Arvioijilla on mahdollisuus arvioida kaikkien opiskelijoiden töitä palvelussa, joille hän toimii arvioijana. Arviot koostetaan yhteen palvelussa yhteistä katselmointia varten. Palveluun kirjaudutaan opiskelijatunnuksilla. 


## Asiakastarina

[Linkki asiakastarinaan](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakastarina)


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Linkki asiakasprofiileihin](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit)


## Sidosryhmäkuva (Stakeholder map)

[Linkki sidosryhmäkuvaan](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Sidosryhm%C3%A4kuva)




## Asiakaspolku (Customer Journey)

[Linkki asiakaspolkuun](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakaspolku)



## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1. Työn lataaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1.-Ty%C3%B6n-lataaminen-palveluun)  
[Käyttötapaus 2. Kirjautuminen palveluun](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2.-Kirjautuminen-palveluun)  
[Käyttötapaus 3. Työn arviointi](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-3.-Ty%C3%B6n-arviointi)  
[Käyttötapaus 4. Arvioiden katselmointi](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-4.-Itsearvio-ja-tallentaminen)




![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VT001 | Arvioijan tulee ymmärtää arvosteluasteikon erot selvästi | Mikä osa-alue | Kuka vastaa | 
| VT002 | Arviointityökalun käyttö tulee olla ohjeistettu selvästi | Mikä osa-alue | Kuka vastaa | 
| VT003 | Onglematilanteissa palvelulla täytyy olla joku hallitsija kuka ohjeistaa käytössä. | Mikä osa-alue | Kuka vastaa | 
| VT004 | Arviointityökalussa olevat vaihtoehdot/arviointikohta täytyy olla selvästi esitetty | Mikä osa-alue | Kuka vastaa | 
| VT005 | Asiakas voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona | Mikä osa-alue | Kuka vastaa | 
| VT006 |  | Mikä osa-alue | Kuka vastaa | 
| VT007 | Käyttäjä voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona | Mikä osa-alue | Kuka vastaa | 
| VT008 | Käyttäjä voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona | Mikä osa-alue | Kuka vastaa | 
| VT009 | Käyttäjä voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona | Mikä osa-alue | Kuka vastaa | 
| VT010 | Käyttäjä voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
### Muut (other)
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VET001 | Arviointityökalun käyttö tulee olla helppoa | Suorituskyky | Kuka vastaa | 
| VET002 | Arviointityökalun käyttö tulee ohjeistaa bannereilla | Suorituskyky | Kuka vastaa | 
| VET003 | Arviointityökalu tulee olla käytettäväksi englanniksi sekä suomeksi | Suorituskyky | Kuka vastaa | 
| VET004 | Arviointityökaluun tulevan dokumentin tulee olla JAMK:in raportointipohjan mukainen dokumentti | Suorituskyky | Kuka vastaa | 
| VET005 | Sivuston tulee olla silmälle miellyttävä  | Suorituskyky | Kuka vastaa | 
    



### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VS001 | Arviointityökalun käyttö tulee olla varmistettu suurella käyttäjämäärällä | Suorituskyky | Kuka vastaa | 
| VS002 | Arviointityökalun sivun tulee lataantua vähintään 4:ssä sekunissa. | Suorituskyky | Kuka vastaa | 
 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VS001 | Opinnäytetyön arviointityökalun web-portaali tulee olla suojattu SSL- yhteydellä | Tietoturva | Kuka vastaa | 
| VS002 | Kirjautuminen palveluun tulee olla luotettavasta lähteestä, esim JAMK:in omilla tunnuksilla  | Tietoturva | Kuka vastaa | 




## Palvelu MockUp-prototyyppi



[Linkki MockUpiin](https://ninjamock.com/s/N28LJ)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


