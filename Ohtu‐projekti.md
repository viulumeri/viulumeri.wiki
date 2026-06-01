
# Ryhmän käytänteet

## Tapaamiset
Maanantai ja Keskiviikko IRL: Klo 12.15

**Seuraava asiakastapaaminen: 4.6. klo 10 tilassa A319**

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
* Pushataan user story dev-branchiin vasta kun se on toteutettu definition of donen määrittelemällä tasolla (eli myös testattu)
* Dev push vaatii 1 tarkistajan
* Keskiviikkona dev-branch mergetään mainiin sitten, kun kaikki toimii
* Kommentit monimutkaisiin funktioihin
* Commit muoto: iso alkukirjain, käskymuoto, englanniksi, 50 merkki maksimi, jos haluaa pidemmän, välirivi sitten "body" (jatketaan samanlaisella commit-tyylillä)
* Pull Request muoto: saman tyylinen kuin commit (englanniksi)