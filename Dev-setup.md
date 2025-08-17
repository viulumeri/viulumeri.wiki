# Dev Setup

## Hommat tulille

Projektin juuressa `npm install`.

Luo `server/`-kansioon _.env-example_ mukainen _.env_ tiedosto ja aseta tarvittavat muuttujat. Better authille voi generoida arvon [täällä](https://www.better-auth.com/docs/installation) (kohta 2 - generate secret).

Luo juureen kansio _data/_.

eli:

```bash
npm install
mkdir data
cp server/.env-example server/.env
```

Avaa kolme terminaalia (edelleen projektin juuressa kaikki).

MongoDB käynnistyy komennolla `docker compose up -D` ja sammuu `docker compose down`.

Serveri käynnistyy komennolla `npm run dev --workspace=server`.

Client käynnistyy komennolla `npm run dev --workspace=client`.


## Tietokannan nollaus

Sammuta serveri ja MongoDB-kontti.

Juuressa poista/tyhjennä data-kansio esim:
```bash
rm -rf data
mkdir data
```

## Deviin pushaus

Aja juuressa `npm run healthcheck`, sen pitäisi huomata TS-errorit.