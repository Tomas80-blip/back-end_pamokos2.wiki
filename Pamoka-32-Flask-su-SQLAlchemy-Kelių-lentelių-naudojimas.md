# Pamoka: Flask su SQLAlchemy Kelių lentelių naudojimas 
# 1. Įvadas į kelių lentelių naudojimą
Kai aplikacijoje dirbame su sudėtingesniais duomenimis, dažnai reikia naudoti kelias tarpusavyje susijusias lenteles. Šiame konspekte išnagrinėsime, kaip sukurti dvi susijusias lenteles ir valdyti jų duomenis Flask aplikacijoje su SQLAlchemy.

# Pagrindinės sąvokos:
* Vienas su daug (One-to-Many) – viena pagrindinė lentelė gali turėti kelis susijusius įrašus.
* Užsienio raktas (Foreign Key) – laukas, jungiantis du skirtingų lentelių įrašus.
* Cascading Delete – leidžia ištrinti visus susijusius įrašus, kai ištrinama pagrindinė įrašų lentelė.

***

# 2. Flask aplikacija su dviem lentelėmis
# db_app6.py: Projektų ir atliktų darbų saugojimas
Ši aplikacija:
* Sukuria dvi lenteles: Projektas ir AtliktasDarbas.
* Apibrėžia ryšį „vienas projektas – daug darbų“.
* Leidžia pridėti projektus ir atliktus darbus.
```
from flask import Flask, render_template, request, redirect, url_for
from flask_sqlalchemy import SQLAlchemy
import datetime

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///projektai_2_lent.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

class Projektas(db.Model):
    __tablename__ = "projektas"
    id = db.Column(db.Integer, primary_key=True)
    pavadinimas = db.Column(db.String)
    kaina = db.Column(db.Float)
    sukurimo_data = db.Column(db.DateTime, default=datetime.datetime.now)
    atlikti_darbai = db.relationship("AtliktasDarbas", backref="projektas", cascade="all, delete-orphan")

class AtliktasDarbas(db.Model):
    __tablename__ = "atliktas_darbas"
    id = db.Column(db.Integer, primary_key=True)
    darbas = db.Column(db.String)
    samata = db.Column(db.Float)
    imone = db.Column(db.String)
    projektas_id = db.Column(db.Integer, db.ForeignKey("projektas.id"), nullable=False)

with app.app_context():
    db.create_all()
```
**Paaiškinimas:**
* Projektas turi lauką atlikti_darbai, kuris jungia projektą su atliktais darbais.
* AtliktasDarbas turi projektas_id su užsienio raktu (Foreign Key).
* cascade="all, delete-orphan" užtikrina, kad ištrynus projektą, bus ištrinti ir visi susiję darbai.

***

# 3. Duomenų valdymas aplikacijoje
# Pagrindinis puslapis su visų projektų atvaizdavimu (index_css.html)
```
{% for elem in projektas_rows %}
<tr>
    <td>{{ elem.id }}</td>
    <td>{{ elem.pavadinimas }}</td>
    <td>{{ elem.kaina }}</td>
    <td>{{ elem.kaina_su_pvm }}</td>
    <td><a href="/projektai/{{ elem.id }}">žiūrėti</a></td>
</tr>
{% endfor %}
```
**Paaiškinimas:**
* Atvaizduojami visi projektai.
* Nuoroda nukreipia į konkretaus projekto puslapį su atliktų darbų sąrašu.

# Vieno projekto puslapis su atliktų darbų sąrašu (vienas_projektas.html)
```
<ul>
    {% for job in one_project_row.atlikti_darbai %}
    <li>{{ job.darbas }} – {{ job.samata }} EUR ({{ job.imone }})</li>
    {% endfor %}
</ul>
```
**Paaiškinimas:**
* Ciklas {% for job in one_project_row.atlikti_darbai %} leidžia atvaizduoti visus darbų įrašus, susijusius su projektu.

# Naujo atlikto darbo įvedimo forma
```
<form action="" method="post">
    <p>Atliktas darbas:</p>
    <input type="text" name="laukelisdarbas">
    <p>Sąmata:</p>
    <input type="text" name="laukelissamata">
    <p>Įmonė:</p>
    <input type="text" name="laukelisimone">
    <input type="submit" value="Įrašyti atliktą darbą">
</form>
```
**Paaiškinimas:**
* Leidžia vartotojui įvesti naują atliktą darbą, kuris bus susietas su konkrečiu projektu.

***
# 4. Projektų valdymo funkcijos
# Projekto pridėjimas (/prideti-projekta):
```
@app.route("/prideti-projekta", methods=["GET", "POST"])
def new_project():
    if request.method == "POST":
        pavadinimas = request.form.get("laukelispavadinimas")
        kaina = float(request.form.get("laukeliskaina"))
        new_project_row = Projektas(pavadinimas, kaina)
        db.session.add(new_project_row)
        db.session.commit()
    return redirect(url_for("home"))
```
# Projekto šalinimas (/trinti-projekta/<id>):
```
@app.route("/trinti-projekta/<int:project_id>", methods=["POST"])
def delete_project(project_id):
    one_project_row = Projektas.query.get(project_id)
    if one_project_row:
        db.session.delete(one_project_row)
        db.session.commit()
    return redirect(url_for("home"))
```
# Atlikto darbo pridėjimas į konkretų projektą:
```
@app.route("/projektai/<int:project_id>", methods=["GET", "POST"])
def one_project(project_id):
    one_project_row = Projektas.query.get(project_id)
    if request.method == "POST":
        darbas = request.form.get("laukelisdarbas")
        samata = float(request.form.get("laukelissamata"))
        imone = request.form.get("laukelisimone")
        job_row = AtliktasDarbas(darbas, samata, imone, one_project_row.id)
        db.session.add(job_row)
        db.session.commit()
    return render_template("vienas_projektas.html", one_project_row=one_project_row)
```
**Paaiškinimas:**
* Pridėjus naują atliktą darbą, jis susiejamas su projektu pagal projektas_id.
* db.session.commit() išsaugo naują įrašą duomenų bazėje.

***
# 5. Išvados
* **Kelių lentelių naudojimas** leidžia modeliuoti sudėtingesnius duomenų ryšius.
* **Užsienio raktai** ir **relationship()** padeda išlaikyti duomenų integralumą.
* **CRUD operacijos** gali būti atliekamos ne tik pagrindinei lentelėi, bet ir susijusioms lentelėms.

Tai pagrindiniai principai, kuriuos studentai turi suprasti šioje pamokoje.