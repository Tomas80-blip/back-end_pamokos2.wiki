# Darbovietės valdymas

# Tikslas
Sukurti internetinę aplikaciją, kuri leis administruoti darbovietes ir jų darbuotojus. Naudojant Flask ir SQLAlchemy, aplikacija turės CRUD funkcionalumą darbovietėms ir darbuotojams. Sąsaja turės paprastą dizainą su HTML + CSS, o duomenys bus saugomi SQLite duomenų bazėje.

# 1. Sistemos funkcionalumas

# 1.1. Darboviečių valdymas
* Sąrašo peržiūra: Vartotojas mato visų darboviečių sąrašą.
* Naujos darbovietės pridėjimas: Leidžia įvesti pavadinimą, miestą, darbuotojų skaičių.
* Darbovietės redagavimas: Galima keisti pavadinimą, miestą ir darbuotojų skaičių.
* Darbovietės šalinimas: Galima ištrinti darbovietę tik tada, jei ji neturi darbuotojų.
# 1.2. Darbuotojų valdymas
* Sąrašo peržiūra: Vartotojas gali matyti visus darbuotojus ir jų darbovietę.
* Naujo darbuotojo pridėjimas: Leidžia įvesti vardą, pavardę, darbo poziciją ir priskirti darbovietę.
* Darbuotojo redagavimas: Leidžia keisti darbuotojo duomenis.
* Darbuotojo pašalinimas: Leidžia ištrinti darbuotoją iš duomenų bazės.
# 1.3. Papildomas funkcionalumas
* Paieška: Galimybė ieškoti darboviečių pagal pavadinimą ir miestą.
* Statistika: Kiekvienos darbovietės puslapyje rodomas darbuotojų skaičius.
# 2. Sistemos architektūra
* Backend: Flask su SQLAlchemy (ORM)
* Frontend: HTML + CSS
* Duomenų bazė: SQLite
# Duomenų modeliai
* Darbovietė: id, pavadinimas, miestas, darbuotoju_skaicius
* Darbuotojas: id, vardas, pavarde, pareigos, darboviete_id (ForeignKey)
# 3. Techniniai reikalavimai
# 3.1. Backend (Flask + SQLAlchemy)
* Flask aplikacija su darboviečių ir darbuotojų CRUD operacijomis.
* SQLAlchemy modeliai darboviečių ir darbuotojų valdymui.
* Užklausų optimizavimas (naudoti JOIN santykiams tarp darbuotojų ir darboviečių).
# API endpoint’ai:
* / – darboviečių sąrašas.
* /darboviete/<int:id> – darbovietės peržiūra.
* /prideti-darboviete – naujos darbovietės kūrimas.
* /redaguoti-darboviete/<int:id> – darbovietės redagavimas.
* /trinti-darboviete/<int:id> – darbovietės trynimas.
* /darbuotojai – darbuotojų sąrašas.
* /prideti-darbuotoja – naujo darbuotojo pridėjimas.
* /redaguoti-darbuotoja/<int:id> – darbuotojo redagavimas.
* /trinti-darbuotoja/<int:id> – darbuotojo šalinimas.
# 3.2. Frontend (HTML + CSS)
* HTML šablonai darboviečių ir darbuotojų peržiūrai, pridėjimui, redagavimui.
* CSS stilius:
     * Mygtukai: pridėti ( žalia ), redaguoti ( mėlyna ), ištrinti ( raudona ).
     * Lentelės darbuotojų ir darboviečių atvaizdavimui.
     * Formos duomenų įvedimui su tvarkingomis etiketėmis.