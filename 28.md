# Užduoties aprašymas
Jūs turite sukurti paprastą bibliotekos sistemą, kurioje būtų galima valdyti knygas ir skaitytojus. Turite įgyvendinti duomenų bazės modelius, ryšius tarp lentelių, bei suteikti galimybę pridėti, keisti ir šalinti duomenis naudojant konsolę.

***

# 1. Duomenų bazės modeliai
Sukurkite duomenų bazės struktūrą su šiomis lentelėmis:

1. **Knygos (books)**
    * id (pirminis raktas, autogeneruojamas)
    * title (knygos pavadinimas, unikalus)
    * author (autorius)
    * year_published (leidimo metai)
    * available (Boolean – ar galima skolintis)
2. **Skaitytojai (readers)**
    * id (pirminis raktas, autogeneruojamas)
    * name (skaitytojo vardas)
    * email (el. paštas, unikalus)
3. **Skaitytojų paskolintos knygos (borrowed_books)**
    * id (pirminis raktas, autogeneruojamas)
    * book_id (užsienio raktas į books.id)
    * reader_id (užsienio raktas į readers.id)
    * borrowed_at (data, kada paimta knyga)
    * return_due_date (grąžinimo terminas)

**Santykiai:**
* One-to-Many ryšys tarp Skaitytojų ir Skaitytojų paskolintų knygų.
* One-to-Many ryšys tarp Knygų ir Skaitytojų paskolintų knygų.

***


# 2. Programos funkcionalumas
Sukurkite Python programą, kuri leistų per konsolę atlikti šias operacijas:
* Pridėti naują knygą
* Pridėti naują skaitytoją
* Paskolinti knygą skaitytojui (jei ji prieinama)
* Atnaujinti knygos informaciją (pvz., pakeisti pavadinimą ar autorių)
* Pašalinti skaitytoją arba knygą (su visais susijusiais duomenimis)
* Parodyti visų knygų sąrašą su jų būkle
* Parodyti visų paskolintų knygų sąrašą

**Papildomi apribojimai:**
* Negalima leisti paskolinti jau paskolintos knygos.
* El. paštas turi būti unikalus (naudoti constraints).

***


# 3. SQL Injection Apsauga
Užtikrinkite, kad vartotojo įvestis nėra pažeidžiama SQL Injection atakoms (naudokite bind parameters vietoj tiesioginių SQL užklausų).

***

# 4. Užduoties atlikimas
1. Sukurkite duomenų bazę naudodami SQLAlchemy
2. Parašykite Python skriptą, kuris leidžia atlikti duomenų modifikavimą per konsolę
3. Išbandykite pridėti, atnaujinti ir pašalinti duomenis per terminalą

***

# Papildoma užduotis (jei liks laiko)
* Pridėti funkcionalumą, kuris rodo, kiek laiko knyga jau yra paskolinta.
* Implementuoti funkciją, kuri leidžia matyti skaitytojo paskolintų knygų istoriją.

***

**Patarimai:**
* Naudokite session.query() metodus vietoje tiesioginių SQL užklausų.
* Testuokite programą mažais žingsniais – pirmiausia sukurkite lenteles, tada pridėkite duomenų įrašus, o galiausiai testuokite jų modifikavimą per konsolę.

Sėkmės! 🚀