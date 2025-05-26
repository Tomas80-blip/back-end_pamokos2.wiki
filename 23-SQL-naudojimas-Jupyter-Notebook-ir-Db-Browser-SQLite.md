# SQL naudojimas Jupyter Notebook ir Db Browser SQLite
# Įvadas
Norint naudoti SQL Jupyter Notebook aplinkoje, reikia įdiegti papildomą modulį ipython-sql. Tai galima padaryti naudojant komandą:
<pre><code>
pip install ipython-sql
</code></pre>
Alternatyviai, SQL užklausas galima vykdyti naudojant Db Browser for SQLite arba bet kurią kitą SQL duomenų bazės valdymo sistemą.

***
# SQL plėtinio įkėlimas ir duomenų bazės prijungimas
Prieš pradedant darbą, reikia užkrauti SQL plėtinį ir prijungti duomenų bazę:
<pre><code>
%load_ext sql
%sql sqlite:///cars.db
</code></pre>

Kiekvienai SQL užklausai reikia pridėti %%sql direktyvą, o Python komentarai šiame kontekste nėra leidžiami.

***

# Duomenų atrinkimas naudojant SELECT

# Filtravimas su BETWEEN ... AND

Šis filtras leidžia atrinkti reikšmes tam tikrame intervale, pvz., automobilius pagamintus tarp 1991 ir 1993 metų, kurių kaina viršija 20 000:

<pre><code>
%%sql
SELECT * FROM cars WHERE year BETWEEN 1991 AND 1993 AND price > 20000;
</code></pre>


***

# Filtravimas su IN
Galima filtruoti įrašus pagal konkretų reikšmių sąrašą, pvz., atrinkti automobilius, pagamintus konkrečiais metais:

<pre><code>
%%sql
SELECT * FROM cars WHERE year IN (1995, 2000, 2001);
</code></pre>

Arba atrinkti automobilius pagal gamintoją:
<pre><code>
%%sql
SELECT * FROM cars WHERE make IN ("Audi", "Ford");
</code></pre>

***
# Filtravimas su LIKE
Naudojamas, kai reikia ieškoti pagal dalinį atitikimą.

* A% – ieškos gamintojų, kurių pavadinimas prasideda A raide.
* _e% – ieškos gamintojų, kurių antra raidė yra e.
<pre><code>
%%sql
SELECT * FROM cars WHERE make LIKE "A%";
</code></pre>
<pre><code>
%%sql
SELECT * FROM cars WHERE make LIKE "_e%";
</code></pre>


***
# NULL reikšmės paieška
Jei norime atrinkti tik tas eilutes, kuriose spalvos stulpelis neturi reikšmės (NULL):

<pre><code>
%%sql
SELECT * FROM cars WHERE color IS NULL;
</code></pre>

# Kombinuotos sąlygos su AND, OR, NOT
* AND reikalauja, kad abi sąlygos būtų tenkinamos.
* OR reikalauja, kad bent viena sąlyga būtų tenkinama.
* NOT paneigia sąlygą.

<pre><code>
%%sql
SELECT * FROM cars WHERE make = "Ford" AND price > 40000;
</code></pre>

<pre><code>
%%sql
SELECT * FROM cars WHERE make = "Ford" OR year > 2012;
</code></pre>
<pre><code>
%%sql
SELECT * FROM cars WHERE color NOT IN ("Violet", "Turquoise", "Crimson");
</code></pre>

***

# Duomenų rikiavimas
# ORDER BY
Rikiuoti pagal kainą didėjančia tvarka:

<pre><code>
%%sql
SELECT * FROM cars ORDER BY price;
</code></pre>

Rikiuoti mažėjančia tvarka:
```
%%sql
SELECT * FROM cars ORDER BY price DESC;
```
***
# COLLATE NOCASE – neatsižvelgia į didžiąsias ir mažąsias raides
<pre><code>
%%sql
SELECT * FROM cars WHERE make = "toyota" COLLATE NOCASE;
</code></pre>

***
# Teksto operacijos
# Teksto sujungimas (|| operatorius)
<pre><code>
%%sql
SELECT "Gamintojas: " || make, model FROM cars;
</code></pre>
Pervadinti sujungtą stulpelį naudojant AS:
<pre><code>
%%sql
SELECT "Gamintojas: " || make AS "Gamintojas", model FROM cars;
</code></pre>

***
# Skaičiavimai SQL užklausose
# Amžiaus apskaičiavimas

<pre><code>
%%sql
SELECT make, model, 2022 - year AS "age" FROM cars;
</code></pre>
# Kainos be PVM apskaičiavimas
<pre><code>
%%sql
SELECT make, model, price, round(price / 1.21, 2) AS "be PVM" FROM cars;
</code></pre>

***
# Grupavimas ir agregavimo funkcijos
Dažniausiai naudojamos grupavimo funkcijos:

* AVG() – vidurkis
* COUNT() – eilučių skaičius
* MAX() – didžiausia reikšmė
* MIN() – mažiausia reikšmė
* SUM() – suma

<pre><code>
%%sql
SELECT MIN(price), MAX(price), AVG(price) FROM cars;
</code></pre>

Automobilių kiekis pagal gamintoją:

<pre><code>
%%sql
SELECT make, count(*) FROM cars GROUP BY make;
</code></pre>

Brangiausios spalvos pagal didžiausią kainą:

<pre><code>
%%sql
SELECT color, max(price), make, model FROM cars GROUP BY color ORDER BY price DESC;
</code></pre>

***

# Sudėtingesnės užklausos su filtravimu ir grupavimu

Atrenkami brangiausi kiekvieno gamintojo automobiliai, išskyrus tam tikrus gamintojus:

<pre><code>
%%sql
SELECT make, model, year, MAX(price) AS "maxas" FROM cars WHERE make NOT IN ("Toyota", "Mercury", "Volvo") GROUP BY make ORDER BY year;
</code></pre>

Pridedame papildomą filtrą HAVING, kuris atrenka tik automobilius pigesnius nei 80 000:

<pre><code>
%%sql
SELECT make, model, year, MAX(price) AS "maxas" FROM cars WHERE make NOT IN ("Toyota", "Mercury", "Volvo") GROUP BY make HAVING maxas < 80000 ORDER BY year;
</code></pre>

***

# Išvados
* SQL leidžia efektyviai manipuliuoti duomenimis naudojant įvairius filtrus (`WHERE`,`IN`, `LIKE`, `BETWEEN` ir kt.).
* `ORDER BY` leidžia rikiuoti duomenis, o `GROUP BY` – atlikti grupavimo operacijas.
* Agregavimo funkcijos (`SUM`, `AVG`, `MAX`, `MIN`) padeda atlikti statistinius skaičiavimus.
* Kombinuotos sąlygos su `AND`, `OR`, `NOT` leidžia vykdyti sudėtingesnes užklausas.
* SQL sintaksė yra intuityvi, tačiau reikia atidžiai pasirinkti užklausų vykdymo eiliškumą.





