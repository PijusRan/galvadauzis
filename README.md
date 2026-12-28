<div align="center">

<a href="https://galvadauzis.ranonis.lt"><img src="docs/virselis.webp" alt="Galvadaužis: 6 turai, 60 klausimų, 60 taškų" width="100%"></a>

# Galvadaužis

**Nemokamas lietuviškas protmūšis draugams, šeimai ar kolegoms**

[![Publikavimas](https://github.com/PijusRan/galvadauzis/actions/workflows/deploy.yml/badge.svg)](https://github.com/PijusRan/galvadauzis/actions/workflows/deploy.yml)
[![Kodas: MIT](https://img.shields.io/badge/kodas-MIT-5B2BFF)](LICENSE)
[![Klausimai: CC BY 4.0](https://img.shields.io/badge/klausimai-CC_BY_4.0-F0085F)](https://creativecommons.org/licenses/by/4.0/deed.lt)

<a href="https://galvadauzis.ranonis.lt"><img src="docs/mygtukas-zaisti.svg" alt="Žaisti" height="60"></a>
&nbsp;
<a href="https://galvadauzis.ranonis.lt/atsakymu_lapas.pdf"><img src="docs/mygtukas-lapas.svg" alt="Atsakymų lapas" height="60"></a>

[Turai](#turai) · [Kaip žaisti](#kaip-žaisti) · [Skaidrės](#ką-moka-skaidrės) · [Savo versija](#savo-versija) · [Kūrėjams](#kūrėjams) · [Licencijos](#licencijos)

</div>

> [!WARNING]
> Šioje saugykloje yra visi klausimai ir atsakymai. Jei dar tik ketini žaisti, failų neatidarinėk.

## Turai

6 turai, kiekviename – 10 klausimų po 1 tašką.

<table>
<tr>
<td width="33%" valign="top"><img src="docs/turas-1.webp" alt="1 turo skaidrė"><br><b>1. Apšilimas</b><br>Labai trumpi ir lengvi klausimai</td>
<td width="33%" valign="top"><img src="docs/turas-2.webp" alt="2 turo skaidrė"><br><b>2. Ar žinojai?</b><br>Bendros žinios, papasakotos istorijomis</td>
<td width="33%" valign="top"><img src="docs/turas-3.webp" alt="3 turo skaidrė"><br><b>3. Grandinėlė</b><br>Kiekvienas atsakymas nuo ankstesnio skiriasi viena raide</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="docs/turas-4.webp" alt="4 turo skaidrė"><br><b>4. Lietuviškas turas</b><br>Lietuvos istorija, kultūra ir žmonės</td>
<td width="33%" valign="top"><img src="docs/turas-5.webp" alt="5 turo skaidrė"><br><b>5. Skaičių turas</b><br>Skaičius slypi atsakyme</td>
<td width="33%" valign="top"><img src="docs/turas-6.webp" alt="6 turo skaidrė"><br><b>6. Muzikinis turas</b><br>Klausimai su muzikinėmis užuominomis</td>
</tr>
</table>

## Kaip žaisti

1. **Pasiruoškite.** Pasidalykite į komandas ir atspausdinkite [atsakymų lapus](https://galvadauzis.ranonis.lt/atsakymu_lapas.pdf).
2. **Įjunkite.** Atidarykite [skaidres](https://galvadauzis.ranonis.lt) dideliame ekrane ir įjunkite garsą.
3. **Žaiskite.** Pirmas paspaudimas paleidžia 60 sekundžių laikmatį, antras atidaro kitą klausimą. Telefonai lieka kišenėse.
4. **Tikrinkite.** Atsakymai rodomi pasibaigus visam turui. Daugiausia taškų surinkusi komanda laimi.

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
- **Šriftai** (`public/fonts/`, „Titan One“ įterptas ir į `docs/*.svg`): Anton, Bangers, Bungee, Dela Gothic One, Jersey 10, Rubik, Rubik Mono One, Titan One iš „Google Fonts“, [SIL Open Font License 1.1](https://openfontlicense.org).
- **Muzikinio turo ištraukos:** transliuojamos iš „Apple“, saugykloje jų nėra.

</details>

<div align="center">

<a href="https://galvadauzis.ranonis.lt"><img src="docs/parasas.svg" alt="Galvadaužis. Sukūrė Pijus Ranonis" width="100%"></a>

</div>
