<div align="center">

<a href="https://galvadauzis.ranonis.lt"><img src="docs/virselis.webp" alt="Galvadaužis: 6 turai, 60 klausimų, 60 taškų" width="100%"></a>

# Galvadaužis

**Nemokamas lietuviškas protmūšis draugams, šeimai ar kolegoms**

[![Publikavimas](https://github.com/PijusRan/galvadauzis/actions/workflows/deploy.yml/badge.svg)](https://github.com/PijusRan/galvadauzis/actions/workflows/deploy.yml)
[![Kodas: MIT](https://img.shields.io/badge/kodas-MIT-5B2BFF)](LICENSE)
[![Klausimai: CC BY 4.0](https://img.shields.io/badge/klausimai-CC_BY_4.0-F0085F)](https://creativecommons.org/licenses/by/4.0/deed.lt)

### [▶ Žaisti](https://galvadauzis.ranonis.lt) &nbsp;·&nbsp; [🖨 Atsakymų lapas](https://galvadauzis.ranonis.lt/atsakymu_lapas.pdf)

</div>

> [!WARNING]
> Šioje saugykloje yra visi klausimai ir atsakymai. Jei dar tik ketini žaisti, failų neatidarinėk.

## Turai

| | Turas | Kas laukia |
|:-:|---|---|
| 1 | **Apšilimas** | Labai trumpi ir lengvi klausimai |
| 2 | **Ar žinojai?** | Bendros žinios, papasakotos istorijomis |
| 3 | **Grandinėlė** | Kiekvienas atsakymas nuo ankstesnio skiriasi viena raide |
| 4 | **Lietuviškas turas** | Lietuvos istorija, kultūra ir žmonės |
| 5 | **Skaičių turas** | Skaičius slypi atsakyme |
| 6 | **Muzikinis turas** | Klausimai su muzikinėmis užuominomis |

Kiekviename ture yra 10 klausimų po 1 tašką.

<table>
<tr>
<td width="33%"><img src="docs/turai.webp" alt="Šešių turų skaidrė"></td>
<td width="33%"><img src="docs/grandinele.webp" alt="Grandinėlės turo pradžia"></td>
<td width="33%"><img src="docs/muzika.webp" alt="Muzikinio turo pradžia"></td>
</tr>
</table>

## Ką moka skaidrės

- ⏱ 60 sekundžių laikmatis kiekvienam klausimui
- 🎤 Vedėjo langas su atsakymais ir paaiškinimais
- 🎵 Foninė muzika ir ištraukos muzikiniam turui
- ✏️ Klausimų ir paveikslėlių redagavimas tiesiog naršyklėje
- 💾 Savos versijos įrašymas į vieną failą

| Klavišas | Veiksmas |
|:-:|---|
| <kbd>→</kbd> / <kbd>←</kbd> | Pirmyn / atgal |
| <kbd>V</kbd> | Vedėjo langas |
| <kbd>F</kbd> | Visas ekranas |
| <kbd>O</kbd> | Visos skaidrės |
| <kbd>P</kbd> | Muzikinė užuomina |
| <kbd>M</kbd> / <kbd>N</kbd> | Išjungti muziką / kita daina |
| <kbd>E</kbd> | Redagavimas |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Įrašyti savo versiją |

## Savo versija

Atidaryk skaidres, spausk <kbd>E</kbd>, pakeisk tekstą ar paveikslėlius ir įrašyk su <kbd>Ctrl</kbd> + <kbd>S</kbd>. Gausi vieną failą, kurį galima atidaryti ir be svetainės. Muzikinio turo ištraukoms vis tiek reikia interneto.

## Kūrėjams

Svetainė statiška, jos nereikia kompiliuoti:

```sh
git clone https://github.com/PijusRan/galvadauzis.git
cd galvadauzis
python3 -m http.server -d public
```

Tada atidaryk <http://localhost:8000>. Šakoje `main` pakeistas `public/` turinys publikuojamas automatiškai.

| Failas | Paskirtis |
|---|---|
| `public/zaisti.html` | Skaidrės; klausimai yra bloke `id="klausimai"` (JSON) |
| `public/index.html` | Pradžios puslapis |
| `klausimai.md` | Tie patys klausimai skaitymui; keisdamas klausimą pataisyk abi vietas |
| `docs/` | Šio aprašymo paveikslėliai |

## Licencijos

- **Kodas:** [MIT](LICENSE).
- **Klausimai, atsakymai ir atsakymų lapas:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.lt). Naudodamas nurodyk „Galvadaužis“, Pijus Ranonis ir <https://galvadauzis.ranonis.lt>.

<details>
<summary>Trečiųjų šalių kūriniai, kuriems šios licencijos netaikomos</summary>

- **Memai** (`public/img/`, matomi ir `docs/`): teisės priklauso jų autoriams.
- **Foninė muzika** (`public/audio/`): „Lobby Time“, „BossaBossa“, „Local Forecast - Slower“, „Easy Lemon“, „Cool Vibes“, Kevin MacLeod ([incompetech.com](https://incompetech.com)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Įrašai perkoduoti.
- **Šriftai** (`public/fonts/`): Anton, Bangers, Bungee, Dela Gothic One, Jersey 10, Rubik, Rubik Mono One, Titan One iš „Google Fonts“, [SIL Open Font License 1.1](https://openfontlicense.org).
- **Muzikinio turo ištraukos:** transliuojamos iš „Apple“, saugykloje jų nėra.

</details>

<div align="center">

Sukūrė **Pijus Ranonis**

</div>
