# Ką reikia padaryti prieš keliant projektą į GitHub

Prieš įkeliant savo projektą į GitHub, įsitikinkite, kad atlikote šiuos žingsnius:

# 1. Prijunkite projektą prie GitHub repozitorijos
* Sukurkite naują repozitoriją GitHub platformoje.
* Savo projekte terminale įvykdykite:

<pre><code>
git init
git remote add origin https://github.com/vartotojo-vardas/jusu-repozitorija.git
git add .
git commit -m "Initial commit"
git push -u origin master
</code></pre>
# 2. Sukurkite .gitignore failą
* Į jį įtraukite visus failus ir katalogus, kurių nereikia kelti į GitHub. Pavyzdys:

<pre><code>
__pycache__/
*.pyc
.env
node_modules/
venv/
</code></pre>

# 3. Sukurkite requirements.txt
Jame turi būti visos bibliotekos, kurias naudojote projekte. Sukurti galima su komanda:

<pre><code>
pip freeze > requirements.txt
</code></pre>

# 4. Paruoškite README.md failą
Šiame faile turi būti:
* Projekto pavadinimas ir trumpas aprašymas
* Technologijos, kurios buvo naudotos (pvz. Python, Flask, Django, React ir pan.)
* Instrukcija, kaip paleisti projektą savo kompiuteryje

# Pavyzdys:

<pre><code>
## Projekto paleidimas

1. Atsisiųskite repozitoriją:
</code></pre>

git clone https://github.com/vartotojo-vardas/jusu-repozitorija.git cd jusu-repozitorija

<pre><code>
2. Sukurkite virtualią aplinką:
</code></pre>

python -m venv venv source venv/bin/activate # Windows naudokite: venv\Scripts\activate

<pre><code>
3. Įidiekite reikalingas bibliotekas:
</code></pre>

pip install -r requirements.txt

<pre><code>

4. Paleiskite projektą (priklausomai nuo projekto tipo):
- Flask: `python app.py`
- Django: `python manage.py runserver`
</code></pre>

***

Jei reikia, gali būti pateikiami atskiri šablonai pagal konkretaus tipo projektą (Flask, Django).