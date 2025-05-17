# React įvadas: Komponentai ir JSX sintaksė
# 1. Kaip įsidiegti React?
React galima įdiegti keliais būdais, tačiau populiariausias yra naudojant create-react-app.

# React įdiegimas su create-react-app
1. Įsitikinkite, kad turite įdiegtą Node.js (node -v komanda terminale).
2. Atidarykite terminalą ir vykdykite komandą:
```
npx create-react-app mano-projektas
```
3. Pereikite į projekto aplanką:
```
cd mano-projektas
```
4. Paleiskite aplikaciją:
```
npm start
```
5. Naršyklėje atsidarys `http://localhost:3000`, kur bus matomas naujai sukurtas React projektas.

***
# 2. Kas yra React ir kaip jis veikia?
React yra JavaScript biblioteka, kuri leidžia kurti vartotojo sąsajas naudojant komponentinę architektūrą.
# React pagrindiniai principai:
* **Deklaratyvumas** – vietoje tiesioginio DOM manipuliavimo naudojamas virtualus DOM.
* **Komponentinė architektūra** – aplikacija suskirstoma į mažesnius komponentus.
* **Vienpusis duomenų srautas** – tėviniai komponentai perduoda duomenis vaikiniams per props.

React veikia naudojant virtualų DOM, kuris atnaujina tik pasikeitusias vartotojo sąsajos dalis, taip optimizuodamas našumą.

***

# 3. JSX sintaksė ir jos ypatumai
JSX (JavaScript XML) leidžia rašyti HTML sintaksę tiesiogiai JavaScript kode.

# JSX pagrindai:
```
const element = <h1>Sveiki atvykę į React!</h1>;

```
SX kodas yra paverčiamas į React.createElement funkciją:

```
const element = React.createElement('h1', null, 'Sveiki atvykę į React!');
```
# JSX ypatybės:
* Visi elementai turi būti uždaryti:
```
<img src="logo.png" alt="Logo" />
```
* JS kodą galima naudoti JSX viduje:
```
const vardas = "Jonas";
const element = <h1>Sveiki, {vardas}!</h1>;
```
* Klasės atributas pavadinamas className:
```
<div className="container">Turinys</div>
```

***
# 4. Komponentai ir jų kūrimas
React aplikacijos yra sudarytos iš komponentų. Komponentai gali būti funkciniai arba klasės.

# Funkciniai komponentai
Funkciniai komponentai yra paprastesni ir dažniausiai naudojami su `props.`
```
function Pasisveikinimas(props) {
  return <h1>Sveiki, {props.vardas}!</h1>;
}
```
Naudojimas:
```
<Pasisveikinimas vardas="Jonas" />
```
# Klasės komponentai
Klasės komponentai leidžia naudoti būseną (`state`), tačiau moderniuose projektuose dažniausiai naudojamos funkcijos su `useState`.

```
import React, { Component } from 'react';

class Pasisveikinimas extends Component {
  render() {
    return <h1>Sveiki, {this.props.vardas}!</h1>;
  }
}
```
Naudojimas:
```
<Pasisveikinimas vardas="Jonas" />
```

***
# 5. Props: duomenų perdavimas į komponentus
Props (properties) leidžia perduoti duomenis iš tėvinio komponento vaikiniam.

Pavyzdys:
```
function Produktas(props) {
  return (
    <div>
      <h2>{props.pavadinimas}</h2>
      <p>Kaina: {props.kaina}€</p>
    </div>
  );
}
```
Naudojimas:
```
<Produktas pavadinimas="Telefonas" kaina={599} />
```

***

# 6. Praktika: paprastas komponentas su props
Sukurkime komponentą, kuris priima **vardą** ir **amžių** per props ir juos atvaizduoja.

```
function Vartotojas(props) {
  return (
    <div>
      <h3>Vartotojas: {props.vardas}</h3>
      <p>Amžius: {props.amzius}</p>
    </div>
  );
}
```
Naudojimas App.js faile:

```
function App() {
  return (
    <div>
      <Vartotojas vardas="Jonas" amzius={25} />
      <Vartotojas vardas="Laura" amzius={30} />
    </div>
  );
}
```

***

# 7. Išvados
* React leidžia kurti dinamiškas vartotojo sąsajas naudojant komponentus.
* JSX leidžia rašyti HTML struktūrą JavaScript kode.
* Props suteikia galimybę perduoti duomenis tarp komponentų.

Tai yra pagrindiniai React principai, kuriuos reikia suprasti pradedant dirbti su šia biblioteka.



















