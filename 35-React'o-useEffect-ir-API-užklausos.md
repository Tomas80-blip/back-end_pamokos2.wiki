# React'o useEffect ir API užklausos
# 1. Kas yra `useEffect` ir kaip jis naudojamas?
`useEffect` yra React kablys (hook), leidžiantis atlikti šalutinius efektus komponentuose, pvz., duomenų užklausas, DOM atnaujinimus ar laikmačius.

Pagrindinė sintaksė:
```
import React, { useEffect } from "react";

function Pavyzdys() {
  useEffect(() => {
    console.log("Komponentas užsikrovė!");
  }, []);
  
  return <h1>Pavyzdys su useEffect</h1>;
}
```
**Paaiškinimas:**
* useEffect(() => { ... }, []) vykdomas tik kartą po pirmojo komponento užsikrovimo.
* Jei priklausomybių masyvas [] nėra nurodytas, useEffect bus vykdomas kiekvieną kartą, kai komponentas atsinaujina.

***

# 2. Komponento montavimas, atnaujinimas ir išmontavimas
# Trys pagrindiniai useEffect naudojimo atvejai:
1. **Montavimas (componentDidMount) – vykdomas tik kartą:**
```
useEffect(() => {
  console.log("Komponentas sumontuotas!");
}, []);
```
2. **Atnaujinimas (componentDidUpdate) – vykdomas kai priklausomybės pasikeičia:**
```
useEffect(() => {
  console.log("Reikšmė pasikeitė!");
}, [priklausomybe]);
```
3. **Išmontavimas (componentWillUnmount) – vykdomas kai komponentas pašalinamas:**
```
useEffect(() => {
  return () => {
    console.log("Komponentas išmontuotas!");
  };
}, []);
```

***

# 3. API duomenų užklausos naudojant fetch()
# API užklausos naudojant React ir Flask
Pirmiausia, sukursime Flask API, kuris grąžins duomenis React aplikacijai.

# Flask API (app.py):
```
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/api/vartotojai")
def get_vartotojai():
    vartotojai = [
        {"id": 1, "vardas": "Jonas", "amzius": 25},
        {"id": 2, "vardas": "Laura", "amzius": 30}
    ]
    return jsonify(vartotojai)

if __name__ == "__main__":
    app.run(port=5000)
```
# React komponentas, kuris kreipiasi į API (App.js):
```
import React, { useEffect, useState } from "react";

function Vartotojai() {
  const [vartotojai, setVartotojai] = useState([]);

  useEffect(() => {
    fetch("http://localhost:5000/api/vartotojai")
      .then((response) => response.json())
      .then((data) => setVartotojai(data))
      .catch((error) => console.error("Klaida gaunant duomenis:", error));
  }, []);

  return (
    <div>
      <h2>Vartotojų sąrašas</h2>
      <ul>
        {vartotojai.map((vartotojas) => (
          <li key={vartotojas.id}>{vartotojas.vardas}, {vartotojas.amzius} metų</li>
        ))}
      </ul>
    </div>
  );
}

export default function App() {
  return (
    <div>
      <Vartotojai />
    </div>
  );
}
```
**Paaiškinimas:**
* `fetch("http://localhost:5000/api/vartotojai")` siunčia GET užklausą į Flask API.
* `setVartotojai(data)` išsaugo gautus duomenis būsenoje.
* Sąrašas atvaizduojamas su `.map()` ciklu.

***

# 4. Praktika: komponentas, kuris gauna ir rodo duomenis iš API (JSONPlaceholder pavyzdys)
Galime naudoti viešą JSONPlaceholder API duomenų gavimui.
```
import React, { useEffect, useState } from "react";

function Postai() {
  const [postai, setPostai] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/posts?_limit=5")
      .then((response) => response.json())
      .then((data) => setPostai(data))
      .catch((error) => console.error("Klaida gaunant duomenis:", error));
  }, []);

  return (
    <div>
      <h2>Įrašai</h2>
      <ul>
        {postai.map((postas) => (
          <li key={postas.id}><strong>{postas.title}</strong>: {postas.body}</li>
        ))}
      </ul>
    </div>
  );
}

export default function App() {
  return (
    <div>
      <Postai />
    </div>
  );
}
```
**Paaiškinimas:**
* API adresas: `https://jsonplaceholder.typicode.com/posts?_limit=5`
* Gauti duomenys saugomi useState būsenoje.
* `.map()` atvaizduoja kiekvieną gautą įrašą sąraše.

***
* useEffect leidžia vykdyti šalutinius efektus, pvz., API užklausas.
* Galima valdyti montavimo, atnaujinimo ir išmontavimo efektus.
* fetch() naudojamas gauti duomenis iš API į React.
* Flask API gali būti naudojamas kaip duomenų šaltinis.

Tai pagrindiniai useEffect ir API užklausų principai React aplikacijose.