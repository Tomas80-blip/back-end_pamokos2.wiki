# Darbas su keliomis SQL lentelėmis
# Įvadas
Dažniausiai duomenų bazėje yra ne viena, o kelios tarpusavyje susijusios lentelės. Norint gauti reikalingus duomenis, reikia jungti lenteles naudojant skirtingus metodus, tokius kaip JOIN arba WHERE sąlygas.

# Lentelių peržiūra
Norint peržiūrėti, kokios lentelės yra duomenų bazėje, galima naudoti šią SQL komandą:
<pre><code>
%%sql
SELECT name, sql FROM sqlite_master WHERE name NOT LIKE "sqlite%";
</code></pre>
Pvz., radome tris lenteles: car, company, person.

# Duomenų peržiūra iš atskirų lentelių

<pre><code>
%%sql
SELECT * FROM person LIMIT 8;
</code></pre>

<pre><code>
%%sql
SELECT * FROM car LIMIT 8;
</code></pre>

<pre><code>
%%sql
SELECT * FROM company;
</code></pre>

***
# Lentelių jungimas naudojant WHERE
Vienas iš būdų sujungti lenteles yra naudojant WHERE, tačiau tai yra senesnis metodas.

<pre><code>
%%sql
SELECT * FROM person, car WHERE person.car_id=car.id;
</code></pre>

Patikriname, kurie žmonės neturi priskirtų automobilių:

<pre><code>
%%sql
SELECT * FROM person WHERE car_id IS NULL;
</code></pre>

Sujungiame visas tris lenteles:

<pre><code>
%%sql
SELECT * FROM person, car, company
WHERE person.car_id=car.id AND person.company_id=company.id;
</code></pre>

Norint gauti tik reikalingus stulpelius, naudojama tokia sintaksė:

<pre><code>
%%sql
SELECT person.first_name, person.last_name, person.email, car.make, car.model, car.plate, company.name
FROM person, car, company
WHERE person.car_id=car.id AND person.company_id=company.id;
</code></pre>

Jei lentelėse yra tokie patys stulpelių pavadinimai, būtina nurodyti lentelės pavadinimą.

***
# Lentelių jungimas naudojant JOIN

JOIN komanda leidžia aiškiau ir efektyviau jungti lenteles. Pirmiausia sujungiame person ir car lenteles:

<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
JOIN car ON person.car_id=car.id;
</code></pre>
Galima rikiuoti pagal gamintoją:
<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
JOIN car ON person.car_id=car.id
ORDER BY make;
</code></pre>
Sujungiame visas tris lenteles ir rikiuojame pagal kompanijos pavadinimą:

<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
JOIN car ON person.car_id=car.id
JOIN company ON person.company_id=company.id
ORDER BY name;
</code></pre>

Filtruojame tik „Ford“ automobilius:

<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
JOIN car ON person.car_id=car.id
JOIN company ON person.company_id=company.id
WHERE make="Ford"
ORDER BY name;
</code></pre>

***

# Grupavimas ir skaičiavimai
Suskaičiuojame, kiek žmonių dirba kiekvienoje kompanijoje:
<pre><code>
%%sql
SELECT name, COUNT() AS "people"
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name
ORDER BY people DESC;
</code></pre>

Filtruojame kompanijas, kuriose dirba daugiau nei 3 žmonės:

<pre><code>
%%sql
SELECT name, COUNT() AS "people"
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name
HAVING people > 3;
</code></pre>

Suskaičiuojame, kiek automobilių priklauso kiekvienai kompanijai:

<pre><code>
%%sql
SELECT name, COUNT(person.car_id)
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name;
</code></pre>

Filtruojame tik tas kompanijas, kurios turi daugiau nei 2 automobilius:

<pre><code>
%%sql
SELECT name, COUNT() AS "autos"
FROM person
JOIN company ON person.company_id=company.id
JOIN car ON person.car_id=car.id
GROUP BY name
HAVING autos > 2
ORDER BY COUNT() DESC;
</code></pre>

***
# JOIN variantai
# INNER JOIN

Standartinis jungimas, kai jungiamos tik atitinkančios eilutės iš abiejų lentelių:
<pre><code>
%%sql
SELECT * FROM person JOIN car ON person.car_id=car.id;
</code></pre>

# LEFT JOIN
Iš kairės (person) lentelės pateikiamos visos eilutės, o iš dešinės (car) – tik tos, kurios turi atitikmenį:

<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
LEFT JOIN car ON person.car_id=car.id
ORDER BY make;</code></pre>

Sujungiame LEFT JOIN su INNER JOIN:

<pre><code>
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
LEFT JOIN car ON person.car_id=car.id
INNER JOIN company ON person.company_id=company.id
ORDER BY last_name;
</code></pre>

***

# JOIN vizualizacija

![image](https://github.com/user-attachments/assets/cbc2edaa-ac64-42aa-90ab-fed44592809b)

***
# Išvados

* JOIN leidžia jungti kelias lenteles ir lengviau analizuoti duomenis nei naudojant atskiras užklausas.
* INNER JOIN jungia tik tas eilutes, kurios turi atitinkamas reikšmes abiejose lentelėse.
* LEFT JOIN išlaiko visas eilutes iš pirmosios (kairiosios) lentelės, net jei antrojoje (dešiniojoje) lentelėje nėra atitikmenų.
* GROUP BY ir agregavimo funkcijos (COUNT, AVG) leidžia analizuoti duomenų pasiskirstymą.
* Norint išgauti daugiau informacijos, galima naudoti papildomus filtrus WHERE, HAVING ir ORDER BY.