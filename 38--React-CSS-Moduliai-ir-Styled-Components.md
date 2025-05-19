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
