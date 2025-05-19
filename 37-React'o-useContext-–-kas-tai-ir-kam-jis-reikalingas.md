# useContext – kas tai ir kam jis reikalingas?
# Kas yra useContext?
useContext yra React hook'as, leidžiantis pasiekti ir naudoti globaliai bendrinamą būseną bet kuriame komponente be papildomo `props drilling` (perdavimo per `props`).

# Kam jis reikalingas?
* Palengvina duomenų perdavimą per gilią komponentų hierarchiją.
* Leidžia valdyti bendrinamą būseną be papildomo sudėtingumo.
* Dažnai naudojamas kartu su `React.createContext()`.

# Kaip veikia `useContext`?
1. Sukuriame kontekstą:
```
import { createContext } from "react";

const ThemeContext = createContext("light"); // numatytoji reikšmė
```

2. Suteikiame konteksto reikšmę:
```
import { ThemeContext } from "./ThemeContext";

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <ChildComponent />
    </ThemeContext.Provider>
  );
}
```

3. Panaudojame useContext vaiko komponente:
```
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

function ChildComponent() {
  const theme = useContext(ThemeContext);
  return <p>Esama tema: {theme}</p>;
}
```
Kada naudoti `useContext`?
* Kai reikia bendrinti duomenis tarp kelių komponentų (pvz., tema, kalba, autentifikacijos būsena).
* Kai `props drilling` tampa per sudėtingas.
* Kai nereikia sudėtingos būsenos valdymo, kaip su `Redux`.

***
# Būsenos dalijimasis tarp komponentų
# Problema: kaip dalintis būsena tarp komponentų?
* Perduoti per `props` (props drilling) – tinkama, kai komponentų medis nėra gilus.
* Naudoti `useContext` – geriau, kai reikia pasiekti duomenis iš bet kurios komponento dalies.
* Naudoti būsenos valdymo biblioteką (Redux, Zustand) – kai būsena tampa sudėtinga.

Pavyzdys su `useContext`
```
import { createContext, useState, useContext } from "react";

const CountContext = createContext();

function CountProvider({ children }) {
  const [count, setCount] = useState(0);
  return (
    <CountContext.Provider value={{ count, setCount }}>
      {children}
    </CountContext.Provider>
  );
}

function Counter() {
  const { count, setCount } = useContext(CountContext);
  return (
    <div>
      <p>Skaičius: {count}</p>
      <button onClick={() => setCount(count + 1)}>Didinti</button>
    </div>
  );
}

function App() {
  return (
    <CountProvider>
      <Counter />
    </CountProvider>
  );
}
```

***
# Redux (jei reikia sudėtingesnės būsenos valdymo)
# Kas yra Redux?
Redux – populiari būsenos valdymo biblioteka, leidžianti centralizuotai valdyti būseną visoje aplikacijoje.

# Pagrindiniai konceptai
1. Store – centrinė vieta, kur laikoma būsena.
2. Actions – apibrėžia, kokie veiksmai keicia būseną.
3. Reducers – funkcijos, kurios atnaujina būseną pagal gautą veiksmą (`action`).
4. Dispatch – naudojamas veiksmams išsiųsti į `reducer`.

# Redux naudojimo pavyzdys
```
import { configureStore, createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; },
    decrement: (state) => { state.value -= 1; }
  }
});

export const { increment, decrement } = counterSlice.actions;
export const store = configureStore({ reducer: { counter: counterSlice.reducer } });
```

***

# Praktika: Sukurti programėlę su globalia būsena

# Užduotis

Sukurkite programėlę, kurioje:
* Bus globali būsena su `useContext`.
* Vartotojas galės įvesti tekstą viename komponente ir matyti jį kitame.

# Sprendimas
1. Sukuriame kontekstą (`TextContext.js`)

```
import { createContext, useState } from "react";

export const TextContext = createContext();

export function TextProvider({ children }) {
  const [text, setText] = useState("");

  return (
    <TextContext.Provider value={{ text, setText }}>
      {children}
    </TextContext.Provider>
  );
}
```

2. Teksto įvedimo komponentas (`TextInput.js`)

```
import { useContext } from "react";
import { TextContext } from "./TextContext";

function TextInput() {
  const { setText } = useContext(TextContext);

  return (
    <input
      type="text"
      placeholder="Įveskite tekstą"
      onChange={(e) => setText(e.target.value)}
    />
  );
}

export default TextInput;
```