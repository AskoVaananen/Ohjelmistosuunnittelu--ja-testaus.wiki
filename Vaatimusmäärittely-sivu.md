# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tässä vaatimusmäärittelyssä keskitytään opinnäytetyön arviointityökalun vaatimusmäärittelyyn.  Opinnäytetyön arviointityökalu kehitetään, koska opinnäytetyön arviointia varten on olemassa varsin huonot ohjeet ja halutaan koota arviot yhteen paikkaan helposti saataville.



### Palvelukuvaus

Palvelu toimii web-selaimessa, palvelu on tehty opinnäytetyön arviointia varten. Opinnäytetyö ladataan palveluun opiskelijan toimesta, jota voi sitten eri arvioijat arvioida suoraan palvelussa, kun se on kerran sinne ladattu. Arvioijilla on mahdollisuus arvioida kaikkien opiskelijoiden töitä palvelussa, joille hän toimii arvioijana. Arviot koostetaan yhteen palvelussa yhteistä katselmointia varten. Palveluun kirjaudutaan opiskelijatunnuksilla. 

### Vaatimusmäärittelyn tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Asko Väänänen


## Asiakastarina

### Yleinen asiakastarina

* (1) Opiskelija kirjautuu arviointijärjestelmään ja lataa työnsä esille arvioijille. 
* (2) Työ lähtee arvioitavaksi useampaan paikkaan, työn lataaja lähettää kutsun ennalta määritetyille arvioijille.   Arviointia varten on olemassa arviointipohja palvelussa johon kliksutellaan osuva arvio työstä.
* (3) Opinnäytetyöntekijä tekee itsearvion ja tallentaa sen palveluun.
* (4) Vertainen arvioi työn ja tallentaa arvionsa palveluun.
* (5) 1. ohjaaja tekee arvion ja tallentaa sen palveluun.
* (6) 2. ohjaaja tekee arvion ja tallentaa sen palveluun.
* (7) Opinnäytetyön tilaaja tekee arvion ja tallentaa sen palveluun.
* (8) Nyt ollaan saatu kaikki arviot työstä ja sen jälkeen palvelu laskee keskiarvon arvioista ja 1. arvioija voi tarkastella koostetta arvioista.
* (9) Arvio on valmis kokousta varten.

[Linkki muihin asiakastarinoihin](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakastarina)


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Matti Vahtokari](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#matti-vahtokari)   
[Tiina Jylhä](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#tiina-jylh%C3%A4)  
[Magnus Wilsten](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#magnus-wilsten)  
[Donald Wilcot](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#donald-wilcot)  
[Mooses Virtanen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#mooses-virtanen)  
[Maisa Turunen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakasprofiilit#maisa-turunen)




## Sidosryhmäkuva (Stakeholder map)

[Sidosryhmäkuva](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Sidosryhm%C3%A4kuva)




## Asiakaspolku (Customer Journey)

[Linkki asiakaspolkuun](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Asiakaspolku)



## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1. Työn lataaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-1.-Ty%C3%B6n-lataaminen-palveluun)  
[Käyttötapaus 2. Kirjautuminen palveluun](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-2.-Kirjautuminen-palveluun)  
[Käyttötapaus 3. Työn arviointi](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-3.-Ty%C3%B6n-arviointi)  
[Käyttötapaus 4. Arvioiden koostaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/K%C3%A4ytt%C3%B6tapaus-4.-Itsearvio-ja-tallentaminen)

![General Use Case](http://i.imgur.com/eAw4gwS.jpg)

## Touchpoint

![Touchpoint](http://i.imgur.com/XbT3p7Q.png)




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| VT001 | Arvioijan tulee ymmärtää arvosteluasteikon erot selvästi. | Toiminnallinen |
| VT002 | Arviointityökalun käyttö tulee olla ohjeistettu selvästi. | Toiminnallinen |
| VT003 | Onglematilanteissa palvelulla täytyy olla joku hallitsija, kuka ohjeistaa käytössä. | Toiminnallinen |
| VT004 | Arviointityökalussa olevat vaihtoehdot/arviointikohdat täytyy olla selvästi esitetty. | Toiminnallinen |
| VT005 | Asiakas voi itse ladata arvioitavan työn palveluun .doc tai .pdf päätteisenä tiedostona. | Toiminnallinen |
| VT006 | Työtä ladattaessa tulee määrittää arvioijat tunnuksen perusteella. | Toiminnallinen |  
| VT007 | Työtä ei voi arvioida kuin arvioijat, joilla on oikeus työn arviointiin. | Toiminnallinen | 
| VT008 | Opiskelija ei voi nähdä kuin oman arvionsa. | Toiminnallinen | 
| VT009 | Ohjaavat opettajat (arvioijat) näkee ainoastaan arviot. | Toiminnallinen |
| VT010 | Palvelusta tulee olla saatavilla arviot koostetta varten arviointien jälkeen. | Toiminnallinen |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
### Muut (other)
| Id | Vaatimuksen kuvaus | kategoria |  
|:-:|:-:|:-:|
| VET001 | Arviointityökalun käyttö tulee olla helppoa | Ei-toiminallinen |  
| VET002 | Arviointityökalun käyttö tulee ohjeistaa bannereilla | Ei-toiminallinen | 
| VET003 | Arviointityökalu tulee olla käytettäväksi englanniksi sekä suomeksi | Ei-toiminallinen | 
| VET004 | Arviointityökaluun tulevan dokumentin tulee olla JAMK:in raportointipohjan mukainen dokumentti | Ei-toiminallinen |
| VET005 | Sivuston tulee olla silmälle miellyttävä  | Ei-toiminallinen | 
    



### Suorituskyky (Performance)


| Id | Vaatimuksen kuvaus | kategoria | 
|:-:|:-:|:-:|
| VS001 | Arviointityökalun käyttö tulee olla varmistettu suurella käyttäjämäärällä | Suorituskyky | 
| VS002 | Arviointityökalun sivun tulee lataantua vähintään 4:ssä sekunissa. | Suorituskyky | 
 


### Tietoturva


| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| VS001 | Opinnäytetyön arviointityökalun web-portaali tulee olla suojattu SSL- yhteydellä | Tietoturva | 
| VS002 | Kirjautuminen palveluun tulee olla luotettavasta lähteestä, esim JAMK:in omilla tunnuksilla  | Tietoturva | 



## Palvelu MockUp-prototyyppi



[Linkki MockUpiin](https://ninjamock.com/s/N28LJ)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | 
| :-: | :-: | 
| [Työn lataaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-1.-Ty%C3%B6n-lataaminen) | 1 | 
| [Työn arvioiminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-2.-Opinn%C3%A4ytety%C3%B6n-arviointi) | 1 | 
| [Arvioiden koostaminen](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Ominaisuus-3.-Arvioiden-koostaminen) | 2 | 



# Testauksen vaatimukset (Testing requirements)

### Testaus

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| [TTID001](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Testitapaus-1.-Ty%C3%B6n-lataaminen-palveluun) | Työn lataaminen |
| [TTID002](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Testitapaus-2.-Arviointiprosessi) | Arvion antaminen (Itseisarvio) |
| [TTID003](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Testitapaus-2.-Arviointiprosessi) | Arvion antaminen (Ohjaajien arviot) |
| [TTID004](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Testitapaus-2.-Arviointiprosessi) | Arvion antaminen (Tilaajan arvio)| 
| [TTID005](https://github.com/AskoVaananen/Ohjelmistosuunnittelu--ja-testaus/wiki/Testitapaus-3.-Koosteen-paikkaansapit%C3%A4vyys.) | Koosteen paikkaansapitävyys | 




