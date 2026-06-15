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

Docker desktop tai compose täytyy olla asennettuna.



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

### `npm check:all`
Ajaa kaikki testit (e2e, integraatio, yksikkö), lintit ja healthcheckin.

### MongoDB compass
Voi tutkailla lokaalin tietokannan sisältöä kivemmalla UI:lla.

### PWA testaus, build simulating... (draft)
npm run build --> npm run preview.