# React: useState kablys ir būsenos valdymas
# 1. Kas yra `useState` ir kaip jis naudojamas?
`useState` yra vienas iš pagrindinių React kablių (hooks), leidžiantis komponentams valdyti vidinę būseną. Jis dažniausiai naudojamas funkciniuose komponentuose vietoje `this.state`, kuris buvo naudojamas klasiniuose komponentuose.

useState pagrindinė sintaksė:
```
import React, { useState } from "react";

function Pavyzdys() {
  const [reiksme, setReiksme] = useState("Pradinė reikšmė");
  
  return (
    <div>
      <p>{reiksme}</p>
      <button onClick={() => setReiksme("Nauja reikšmė")}>Keisti</button>
    </div>
  );
}
```
**Paaiškinimas:**
* `useState("Pradinė reikšmė")` nustato pradinę reikšmę.
* `setReiksme("Nauja reikšmė")` atnaujina būseną.
* Paspaudus mygtuką, nauja reikšmė atsiranda ekrane.

***
# 2. Mygtuko paspaudimu keičiama būsena
Būsenos valdymas gali būti naudojamas ne tik tekstui keisti, bet ir skaičiavimams atlikti.

# Skaitiklio su mygtuku pavyzdys:
```
import React, { useState } from "react";

function Skaiciuokle() {
  const [skaicius, setSkaicius] = useState(0);

  return (
    <div>
      <h1>{skaicius}</h1>
      <button onClick={() => setSkaicius(skaicius + 1)}>Padidinti</button>
      <button onClick={() => setSkaicius(skaicius - 1)}>Sumažinti</button>
    </div>
  );
}

export default Skaiciuokle;
```
**Paaiškinimas:**
* useState(0) nustato pradinę reikšmę 0.
* Mygtukai didina ir mažina reikšmę, iškviesdami setSkaicius su nauja reikšme.

***
# 3. Formų valdymas su useState
Kai dirbame su formomis, dažnai reikia valdyti įvedamus duomenis realiu laiku.

# Forma su useState:
```
import React, { useState } from "react";

function Registracija() {
  const [vardas, setVardas] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Įvestas vardas: ${vardas}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>Vardas:
        <input
          type="text"
          value={vardas}
          onChange={(e) => setVardas(e.target.value)}
        />
      </label>
      <button type="submit">Pateikti</button>
    </form>
  );
}

export default Registracija;
```
**Paaiškinimas:**
* useState("") saugo įvestą tekstą.
* onChange={(e) => setVardas(e.target.value)} atnaujina būseną kiekvieną kartą, kai vartotojas įveda tekstą.
* Paspaudus „Pateikti“, rodomas alert su įvestu vardu.

***
# 4. Praktika: skaitiklis su „+” ir „-” mygtukais
Sukurkime praktinį skaitiklio pavyzdį, kuris turi tiek didinimo, tiek mažinimo funkcijas.
```
import React, { useState } from "react";

function Skaitiklis() {
  const [skaicius, setSkaicius] = useState(0);

  return (
    <div>
      <h2>Skaičius: {skaicius}</h2>
      <button onClick={() => setSkaicius(skaicius + 1)}>+</button>
      <button onClick={() => setSkaicius(skaicius - 1)}>-</button>
    </div>
  );
}

export default function App() {
  return (
    <div>
      <Skaitiklis />
    </div>
  );
}
```
**Paaiškinimas:**
* + mygtukas padidina reikšmę vienetu.
* - mygtukas sumažina reikšmę vienetu.
* Visa logika įgyvendinta su useState.

***
# 5. Išvados
* useState leidžia valdyti komponentų būseną funkciniuose komponentuose.
* Būseną galima keisti paspaudus mygtukus.
* Formų įvedimo laukus galima valdyti naudojant useState.
* Praktinis pavyzdys su skaitikliu parodo, kaip naudoti useState dinamiškai keičiant reikšmę.