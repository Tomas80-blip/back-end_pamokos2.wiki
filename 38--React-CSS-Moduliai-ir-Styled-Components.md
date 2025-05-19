# CSS Moduliai ir Styled Components React'e

# CSS Moduliai
# Kas yra CSS moduliai?
CSS moduliai yra būdas stilizuoti React komponentus taip, kad stiliai būtų izoliuoti ir netrukdytų kitiems komponentams. Tai leidžia išvengti konfliktų tarp CSS klasių ir užtikrina geresnę struktūrą didesniuose projektuose.

# Kaip naudoti CSS modulius?
Sukurkite `.module.css` failą, pavyzdžiui: `MyComponent.module.css`.
Importuokite jį į React komponentą ir priskirkite klases.
Naudokite stilius kaip objekto savybes.

**Pavyzdys:**

_`MyComponent.module.css`_
```
.container {
  background-color: lightblue;
  padding: 20px;
  border-radius: 5px;
}
```
_`MyComponent.jsx`_
```
import styles from './MyComponent.module.css';

function MyComponent() {
  return (
    <div className={styles.container}>
      <h2>CSS Moduliai React'e</h2>
    </div>
  );
}

export default MyComponent;
```
# CSS modulių privalumai
* **Lokalūs stiliai** – kiekvienas komponentas turi savo stilius.
* **Automatinis pavadinimų sugeneravimas** – React sugeneruoja unikalius klasių pavadinimus.
* **Lengva palaikyti** – nereikia jaudintis dėl CSS konfliktų.

***
# Styled Components
# Kas yra Styled Components?
Styled Components yra CSS-in-JS biblioteka, leidžianti rašyti CSS tiesiogiai JavaScript faile ir naudoti juos kaip komponentus.

# Kaip naudoti Styled Components?
1. Įdiekite styled-components biblioteką:
```
npm install styled-components
```
2. Importuokite `styled` iš bibliotekos.
3. Sukurkite ir naudokite stilizuotus komponentus.

**Pavyzdys:**
```
import styled from 'styled-components';

const Container = styled.div`
  background-color: lightblue;
  padding: 20px;
  border-radius: 5px;
`;

function MyComponent() {
  return (
    <Container>
      <h2>Styled Components React'e</h2>
    </Container>
  );
}

export default MyComponent;
```
# Styled Components privalumai
* **Dinaminių stilių palaikymas** – galima perduoti props ir keisti stilius.
* **Nereikia atskirų CSS failų** – visi stiliai aprašomi komponentuose.
* **Lengvas temų valdymas** – galima sukurti globalias temas ir naudoti `ThemeProvider`.

***

# Papildomi būdai naudoti CSS React'e
# Paprastas CSS naudojimas React'e
Be CSS modulių ir Styled Components, galima naudoti tradicinius CSS failus:
1. Sukurkite `App.css` failą:
```
.container {
  background-color: lightblue;
  padding: 20px;
  border-radius: 5px;
}
```
2. Importuokite jį į `App.jsx`:
```
import './App.css';

function App() {
  return (
    <div className="container">
      <h2>Paprastas CSS React'e</h2>
    </div>
  );
}

export default App;
```
# Inline stiliai React'e

React'e galima naudoti ir inline stilius:
```
function MyComponent() {
  const style = {
    backgroundColor: 'lightblue',
    padding: '20px',
    borderRadius: '5px'
  };

  return (
    <div style={style}>
      <h2>Inline Stiliai</h2>
    </div>
  );
}
```
**Privalumai:**
* Greitas ir paprastas būdas pritaikyti stilius.
* Galima naudoti dinamiškus duomenis.

**Trūkumai:**
* Sudėtingesni stiliai tampa nepatogūs.
* Negalima naudoti hover efektų be papildomų sprendimų.

***

# Išvada
* **CSS moduliai** puikiai tinka dideliems projektams su daug komponentų.
* **Styled Components** leidžia rašyti stilius tiesiogiai komponentuose ir naudoti dinaminį stilizavimą.
* **Paprastas CSS ir inline stiliai** yra alternatyvūs būdai, tačiau jie turi savo apribojimus.

Kuriant React projektus, rekomenduojama naudoti CSS modulius arba Styled Components, nes jie suteikia geriausią struktūrą ir lengvą priežiūrą.
