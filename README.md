# Galvadaužis

Nemokamas lietuviškas protmūšis: 6 turai, 60 klausimų, 60 taškų. Žaisti: <https://galvadauzis.ranonis.lt>

> **Dėmesio!** Šioje saugykloje yra visi klausimai ir atsakymai. Jei dar tik ketini žaisti, toliau neskaityk.

## Paleidimas

Svetainė statiška, jos nereikia kompiliuoti:

```sh
python3 -m http.server -d public
```

Tada atidaryk <http://localhost:8000>.

## Failai

- `public/zaisti.html` – skaidrės. Klausimai yra bloke `id="klausimai"` (JSON), juos rodo svetainė.
- `public/index.html`, `lyderiai.html`, `pateikti.html` – pradžia, lyderių lentelė ir rezultato pateikimas.
- `public/config.js` – „Google“ formos ir lentelės CSV nuorodos.
- `klausimai.md` – tie patys klausimai skaitymui. Keisdamas klausimą pataisyk abi vietas.

## Savo versija

Atidaryk skaidres, spausk **E**, pakeisk tekstą ar paveikslėlius ir įrašyk su **Ctrl+S**. Gausi vieną failą, kurį galima atidaryti ir be svetainės. Muzikinio turo ištraukoms vis tiek reikia interneto.

## Licencijos

- Kodas: [MIT](LICENSE).
- Klausimai, atsakymai ir atsakymų lapas: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.lt). Naudodamas nurodyk „Galvadaužis“ ir <https://galvadauzis.ranonis.lt>.

Šios licencijos **netaikomos** trečiųjų šalių kūriniams:

- Memai (`public/img/`): teisės priklauso jų autoriams.
- Foninė muzika (`public/audio/`): „Lobby Time“, „BossaBossa“, „Local Forecast - Slower“, „Easy Lemon“, „Cool Vibes“, Kevin MacLeod ([incompetech.com](https://incompetech.com)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Įrašai perkoduoti.
- Šriftai (`public/fonts/`): Anton, Bangers, Bungee, Dela Gothic One, Jersey 10, Rubik, Rubik Mono One, Titan One iš „Google Fonts“, [SIL Open Font License 1.1](https://openfontlicense.org).
- Muzikinio turo ištraukos: transliuojamos iš „Apple“, saugykloje jų nėra.
