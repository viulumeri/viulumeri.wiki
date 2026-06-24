# Dev Setup

## Hommat tulille

Projektin juuressa `npm install`.

Luo `server/`-kansioon _.env-example_ mukainen _.env_ tiedosto ja aseta tarvittavat muuttujat.

Huom. `RESEND_API_KEY` ja `MUSIC_DIR` ovat pakollisia sovelluksen toimivuuteen.

Better authille voi generoida arvon [täällä](https://www.better-auth.com/docs/installation) (kohta 2 - generate secret).

eli:

```bash
npm install
cp server/.env-example server/.env
```

Dev ympäristön voi pystyttää yhdellä komennolla `npm run dev`

Tämä käynnistää tietokannan, serverin ja clientin Docker-containereissa.

Docker desktop tai compose täytyy olla asennettuna/päällä



***

(Vanha tapa) Avaa kolme terminaalia (edelleen projektin juuressa kaikki):
- MongoDB käynnistyy komennolla `docker compose up -d` ja sammuu `docker compose down`.
- Serveri käynnistyy komennolla `npm run dev --workspace=server`.
- Client käynnistyy komennolla `npm run dev --workspace=client`.


## Tietokannan nollaus

Tietokannan voi tyhjentää ja containerit pysäyttää komennolla `npm run dev:reset`


***

(vanha tapa)
`docker compose down -v` (poistaa volumet)


## Deviin pushaus

Aja juuressa `npm run healthcheck`, sen pitäisi huomata TS-errorit. (Tämä vois olla tulevaisuudessa automatisoitu pre-push hook).

## Hyödyllisiä softia ja komentoja

### `npm run help`
Näyttää saatavilla olevat komennot

### `npm run check:all`
Ajaa healthcheckin, lintit, palvelimen yksikkö- ja integraatiotestit sekä E2E-testit.
Huom. Windowsilla palvelimen yksikkö- ja integraatiotestit voivat epäonnistua, vaikka Docker-kontit olisivat käynnissä. Tämä johtuu siitä, että Node-testit suoritetaan omalla koneella paikallisen `npm`:n kautta. Osa testikomennoista käyttää Unix-tyylisiä ympäristömuuttujia, jotka eivät aina toimi suoraan Windowsin komentoriveillä.

### MongoDB compass
Voi tutkailla lokaalin tietokannan sisältöä kivemmalla UI:lla.

### Client komennot
#### `npm run build`
Käytä ennen käyttöönottoa tai kun haluat testata vain tuotantoversiossa näkyvää toimintaa. Komento suorittaa TypeScript-tarkistukset ja luo tuotantoversion tiedostot `dist/`-kansioon. 

#### `npm run preview`
Käytä komennon `npm run build` jälkeen, kun haluat ajaa rakennettua sovellusta paikallisesti. Tämä on hyödyllistä tuotantoversion toiminnan tarkistamiseen, erityisesti PWA-ominaisuuksien kuten service workerien, offline-välimuistin, sovelluksen asennuskehotteen sekä manifestin ja ikonien testaamiseen.
Huom. muista vaihtaa .env tiedoston portit

### Server komennot
#### `npm run build`
Käytä ennen käyttöönottoa tai kun haluat tarkistaa, että backendin TypeScript-koodi kääntyy oikein. Komento kääntää TypeScript-tiedostot JavaScriptiksi yleensä `dist/`-kansioon.

#### `npm start`
Käytä komennon `npm run build` jälkeen, kun haluat ajaa käännettyä backendia. Tämä vastaa enemmän tuotantoympäristöä kuin `npm run dev`.