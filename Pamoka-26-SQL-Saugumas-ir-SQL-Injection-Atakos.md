# SQL Saugumas ir SQL Injection Atakos
# Įžanga į SQL Injection atakas
SQL Injection (SQL injekcija) – tai viena iš labiausiai paplitusių ir pavojingų saugumo spragų internetinėse sistemose, kurios naudoja duomenų bazes. Šios atakos metu piktavalis gali įvesti kenksmingą SQL kodą į įvesties laukus, siekdamas manipuliuoti duomenų baze.

SQL injekcijos metu galima:

* Apeiti autentifikaciją
* Išgauti jautrią informaciją
* Pakeisti ar ištrinti duomenis
* Perimti pilną duomenų bazės kontrolę
Dažniausiai SQL injekcijos atakos įvyksta, kai programuotojai nesaugoja vartotojų įvesties duomenų ir tiesiogiai įterpia juos į SQL užklausas.

# SQL Injection demonstracija
# Lentelės sukūrimas
<pre><code>
import sqlite3
conn = sqlite3.connect(":memory:")
c = conn.cursor()

query = """CREATE TABLE IF NOT EXISTS user(
    id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
    username TEXT NOT NULL,
    password TEXT NOT NULL,
    email TEXT NOT NULL
);
"""

with conn:
    c.execute(query)

with conn:
    c.execute("INSERT INTO user VALUES(NULL, 'adomas', '123456', 'adas@gmail.com');")
    c.execute("INSERT INTO user(username, password, email) VALUES('tomas', 'asdfgh', 'tomas@gmail.com');")
    c.execute("INSERT INTO user(username, password, email) VALUES('romas', '987654', 'romas@gmail.com');")
</code></pre>

# SQL užklausa be apsaugos

<pre><code>
inp_username = input("Įveskite username: ")
inp_password = input("Įveskite slaptažodį: ")

query = f"SELECT * FROM user WHERE user.username='{inp_username}' AND user.password='{inp_password}';"

with conn:
    c.execute(query)
    res = c.fetchall()<pre><code></code></pre>
    if res:
        print("Jūsų profilio duomenys yra:")
        print(res)
    else:
        print(f"Vartotojas {inp_username} neegzistuoja arba neteisingas slaptažodis")
</code></pre>

# SQL Injection ataka
Vartotojas gali įvesti: ' OR True;-- ir sistema grąžins visus vartotojus.

<pre><code>
inp_username = "' OR True;--"
inp_password = ""

query = f"SELECT * FROM user WHERE user.username='{inp_username}' AND user.password='{inp_password}';"

with conn:
    print("=>>>>> ", query)
    c.execute(query)
    res = c.fetchall()
    print("Jūsų profilio duomenys yra:", res)
</code></pre>

# SQL Injection apsauga naudojant parametrizuotas užklausas
<pre><code>
inp_username = input("Įveskite username: ")
inp_password = input("Įveskite slaptažodį: ")

with conn:
    c.execute("SELECT * FROM user WHERE user.username=? AND user.password=?;", (inp_username, inp_password))
    res = c.fetchall()
    if res:
        print("Jūsų profilio duomenys yra:")
        print(res)
    else:
        print(f"Vartotojas {inp_username} neegzistuoja arba neteisingas slaptažodis")
</code></pre>
# Apsaugos rezultatas

Įvedus "' OR True;--"   daugiau negrąžinami visi vartotojai, nes užklausa apsaugota nuo injekcijos.

Tokiu būdu galime užtikrinti didesnį saugumą ir apsaugoti sistemą nuo SQL Injection atakų.


