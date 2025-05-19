# React Router pagrindai
# Kas yra React Router?
React Router yra bibliotekos React aplikacijoms, leidžiančios kurti ir valdyti maršrutus.

# Pagrindiniai konceptai:
* `BrowserRouter` – pagrindinis komponentas, kuris įgalina maršrutų valdymą naudojant HTML5 istoriją.
* `Routes` – komponentas, kuriame aprašomi visi maršrutai.
* `Route` – komponentas, apibrėžiantis konkretų maršrutą.
* `Link` ir `NavLink` – naudojami navigacijai tarp puslapių.

**Pavyzdys:**
```
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Home from "./Home";
import About from "./About";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```
# Navigacija tarp puslapių
# `Link` ir `NavLink`

Navigacijai naudojami `Link` ir `NavLink` komponentai vietoje `<a>` tagų, kad puslapis neperkrautųsi.

```
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <Link to="/">Pagrindinis</Link>
      <Link to="/about">Apie mus</Link>
    </nav>
  );
}
```
NavLink leidžia keisti stilių aktyviam puslapiui:
```
import { NavLink } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <NavLink to="/" className={({ isActive }) => (isActive ? "active" : "")}>Pagrindinis</NavLink>
      <NavLink to="/about" className={({ isActive }) => (isActive ? "active" : "")}>Apie mus</NavLink>
    </nav>
  );
}
```
# Dinaminiai URL parametrai
Kartais reikia perduoti duomenis per URL, pavyzdžiui, puslapio ID.
```
import { useParams } from "react-router-dom";

function UserProfile() {
  let { id } = useParams();
  return <h2>Vartotojo ID: {id}</h2>;
}
```
Apibrėžiant maršrutą:
```
<Route path="/user/:id" element={<UserProfile />} />
```
Naršyklės adresų juostoje `http://localhost:3000/user/5` atvaizduos: „Vartotojo ID: 5“.

# Praktika: Sukurti mažą aplikaciją su keliais puslapiais
Sukursime paprastą aplikaciją su trimis puslapiais:
1. Pagrindinis puslapis (`/`)
2. Apie mus (`/about`)
3. Vartotojo profilis (`/user/:id`)
# Struktūra:
```
project/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   ├── UserProfile.jsx
│   ├── App.jsx
│   ├── index.js
```
# Kodas:

`Navbar.jsx`
```
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <Link to="/">Pagrindinis</Link>
      <Link to="/about">Apie mus</Link>
    </nav>
  );
}
export default Navbar;
```
`Home.jsx`
```
function Home() {
  return <h1>Pagrindinis puslapis</h1>;
}
export default Home;
```
`About.jsx`
```
function About() {
  return <h1>Apie mus</h1>;
}
export default About;
```
UserProfile.jsx
```
import { useParams } from "react-router-dom";

function UserProfile() {
  let { id } = useParams();
  return <h1>Vartotojo ID: {id}</h1>;
}
export default UserProfile;
```
`App.jsx`
```
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Home from "./components/Home";
import About from "./components/About";
import UserProfile from "./components/UserProfile";

function App() {
  return (
    <BrowserRouter>
      <Navbar />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:id" element={<UserProfile />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```
# Papildomi pavyzdžiai
# Peradresavimas naudojant `useNavigate`
```
import { useNavigate } from "react-router-dom";

function Home() {
  const navigate = useNavigate();
  return (
    <div>
      <h1>Pagrindinis puslapis</h1>
      <button onClick={() => navigate("/about")}>
        Eiti į Apie mus
      </button>
    </div>
  );
}
export default Home;
```
Paleidus projektą ir naršant tarp puslapių, bus matoma dinaminė navigacija su React Router!


