# Ratikka APP
# Implementation-of-browser-side-applications
# README — React (Vite) — nopea pystytys

---

## Esivaatimukset

* **Node.js** (LTS) ja `npm`.

  * Tarkista asennus: `node -v` ja `npm -v`
* **Git** (suositeltava)

---

## Asennus (uusi projekti)

1. Luo projekti Vite-työkalulla:

```bash
npm create vite@latest my-app -- --template react
```

2. Siirry projektikansioon ja asenna riippuvuudet:

```bash
cd my-app
npm install
```

---

## Kehityspalvelin (päivittäinen kehitys)

Käynnistä kehityspalvelin:

```bash
npm run dev
```

Oletuksena Vite ilmoittaa osoitteen (esim. `http://localhost:5173`). Avaa selain siihen.

---

## Tuotantorakenne ja esikatselu

Rakenna tuotantoversio:

```bash
npm run build
```

Esikatsele tuotantopakettia paikallisesti:

```bash
npm run preview
```

Tuotantorakenne sijaitsee `dist/`-kansiossa.

---

## Ympäristömuuttujat

* Käytä tiedostoja `.env`, `.env.development`, `.env.production` tarpeen mukaan.
* Vite-asiakaspuolen muuttujat tulee nimetä `VITE_`-alkuisiksi (esim. `VITE_API_URL`).
* Älä commitoi arkaluonteisia arvoja — lisää `.env` `.gitignore`-iin.

---

## Git — nopea aloitus

```bash
git init
# Lisää .gitignore: node_modules/, dist/, .env
git add .
git commit -m "Initial commit: setup Vite + React"
```

---

## Yleisimmät ongelmat — pikaohje

* **`npm` ei löydy**: asenna Node.js tai tarkista PATH
* **Porttikonflikti**: aja `npm run dev -- --port 3001` tai vapauta portti
* **Ympäristömuuttujat eivät päivity**: käynnistä dev-palvelin uudelleen

---

## Lisävinkit (työelämässä hyödyllistä)

* Lisää `README`-projektiin projektin kuvaus, riippuvuuksien versiovaatimukset ja yhteystiedot
* Käytä CI:tä (esim. GitHub Actions) build/test pipelineen
* Lisää ESLint/Prettier, jos haluat yhtenäisen koodityylin (ei pakollista tässä READMEssä)
