
# Ryhmän käytänteet

## Tapaamiset
Maanantai ja Keskiviikko IRL: Klo 12.15

**Asiakastapaamiset torstaisin klo 12**

Tiistai ja Perjantai (Etä dailies, discord): Klo 12.15


## Scrum Masterin tehtävät
1. Dailien vetäminen
2. Sprint ja product backlogien tarkistaminen
3. Puheenjohtajan rooli asiakastapaamisessa
4. Kommunikoi asiakkaan kanssa
5. Katsoo, että asiat etenevät

## Definiton of Done (DoD)
* Testit tehtynä ja menee läpi
    - End-to-end -testit
    - Integraatiotestit
    - Yksikkötestit
    - CI menee läpi
* Hyväksymiskriteerit täytetty
* Vaatimukset on analysoitu ja suunniteltu (määritelty)
* Integroitu
* Koodi pushattu Mainiin
* Koodaus täytettävä sovitut koodauskäytänteet

# Koodikäytänteet

* Koodi ja kommentit englanniksi
* Nimet suurilla kirjaimilla, sanat yhdessä
* Lint tulos yli 7
* Käytetään feature brancheja, pushataan dev-branchiin
* Keskiviikkona dev-branch mergetään mainiin sitten, kun kaikki toimii
* Kommentit monimutkaisiin funktioihin
* Commit muoto: iso alkukirjain, käskymuoto, englanniksi, ei pistettä loppuun, 50 merkkiä maksimi, jos haluaa pidemmän, välirivi sitten "body" (jatketaan samanlaisella commit-tyylillä)

# Pull Request -käytänteet

* User storysta tehdään PR dev-branchiin vasta, kun se on toteutettu DoD määrittelemällä tasolla (eli myös testattu)
* Pull requestin otsikossa noudatetaan samaa muotoa kuin commit-viesteissä
* Jos CI ei mene läpi
  * Tarkistukset voi ajaa lokaalisti:
    * Projektin rootissa: `npm run check:all`
  * Tai yksitellen paikallisesti seuraavilla komennoilla:
    * Healthcheck rootissa: `npm run healthcheck`
    * Testit serverissä: `npm run test`
    * Lint serverissä: `npm run lint`
    * Lint clientissa: `npm run lint`
    * Testit e2e-kansiossa: `npm run test`
* Kun CI menee läpi ja Copilotin tekemät ehdotukset on käyty läpi, pyydetään katselmointia tiimiläisiltä
* deviin mergeäminen vaatii, että yksi tiimiläinen on katselmoinut PR:n
* Kun yksi tiimiläinen on hyväksynyt PR:n, sen voi mergetä deviin
* **Jos PR on odottanut katselmointia vähintään yhden arkipäivän, sen saa vapaasti katselmoida kuka vain tiimiläinen**

# Pull requestien katselmoijat

Vasemmalla sen nimi, kenen koodia katselmoidaan ja oikealla katselmoijien nimet, joista jompikumpi katselmoi. Suluissa käyttäjänimet Githubissa.

* Kasperi (kasperikpnn): Tiina (tiinasor), Alex (aleveste)
* Alex (aleveste): Tiina (tiinasor), Vili (veliblesku)
* Alexander (alexalgrund): Kasperi (kasperikpnn), Alex (aleveste)
* Bryn (Brynde): Alexander (alexalgrund), Kasperi (kasperikpnn)
* Edvin (A5Beef): Vili (veliblesku), Bryn (Brynde)
* Tiina (tiinasor): Edvin (A5Beef), Alexander (alexalgrund)
* Vili (veliblesku): Edvin (A5Beef), Bryn (Brynde)