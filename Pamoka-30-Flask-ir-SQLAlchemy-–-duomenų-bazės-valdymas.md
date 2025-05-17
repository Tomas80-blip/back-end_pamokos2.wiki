# Pamoka: Flask ir SQLAlchemy – duomenų bazės valdymas
# 1. Įvadas į Flask su SQLAlchemy
Šioje pamokoje išmoksime, kaip naudoti Flask kartu su SQLAlchemy duomenų bazių valdymui. SQLAlchemy leidžia dirbti su SQL duomenų bazėmis naudojant Python objektus (ORM).

# Pagrindinės sąvokos:
* ORM (Object-Relational Mapping) – leidžia dirbti su duomenų baze naudojant Python klases.
* SQLAlchemy – populiari ORM biblioteka Python kalboje.
* CRUD (Create, Read, Update, Delete) – pagrindiniai duomenų valdymo veiksmai.

***

# 2. Flask aplikacijos su SQLAlchemy
# db_app01.py: Bazinė duomenų bazės struktūra ir duomenų atvaizdavimas
Ši aplikacija:
* Sukuria SQLite duomenų bazę projektai.db.
* Apibrėžia Projektas modelį su laukais pavadinimas, kaina, sukurimo_data.
* Užkrauna visus projektus ir atvaizduoja juos per HTML šabloną.

```
from flask import Flask, render_template, request
from flask_sqlalchemy import SQLAlchemy
import datetime

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///projektai.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

class Projektas(db.Model):
    __tablename__ = "projektas"
    id = db.Column(db.Integer, primary_key=True)
    pavadinimas = db.Column(db.String)
    kaina = db.Column(db.Float)
    sukurimo_data = db.Column(db.DateTime, default=datetime.datetime.now)

with app.app_context():
    db.create_all()

@app.route("/")
def home():
    all_rows = Projektas.query.all()
    return render_template("index.html", projektas_rows=all_rows)

if __name__ == "__main__":
    app.run()
```
**Paaiškinimas:**
* Projektas klasė apibrėžia duomenų bazės lentelę projektas.
* db.create_all() sukuria lentelę, jei ji dar neegzistuoja.
* Projektas.query.all() užkrauna visus įrašus ir perduoda juos šablonui index.html.

***


# db_app02_filtravimas.py: Duomenų paieška pagal pavadinimą
Pridėta galimybė ieškoti projektų pagal jų pavadinimą naudojant ilike SQL užklausą.
```
@app.route("/")
def home():
    search_text = request.args.get("searchlaukelis")
    if search_text:
        filtered_rows = Projektas.query.filter(Projektas.pavadinimas.ilike(search_text+"%"))
        return render_template("index.html", projektas_rows=filtered_rows)
    else:
        all_rows = Projektas.query.all()
        return render_template("index.html", projektas_rows=all_rows)
```
**Paaiškinimas:**
* request.args.get("searchlaukelis") gauna paieškos tekstą iš URL parametrų.
* Projektas.query.filter(Projektas.pavadinimas.ilike(search_text+"%")) filtruoja projektus, kurių pavadinimas prasideda įvesta fraze.

***


# db_app03_apskaiciuojamas_laukas.py: Automatinis PVM apskaičiavimas
Pridėtas apskaičiuojamas laukas kaina_su_pvm, kuris grąžina kainą su 21% PVM.
```
class Projektas(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    pavadinimas = db.Column(db.String)
    kaina = db.Column(db.Float)
    sukurimo_data = db.Column(db.DateTime, default=datetime.datetime.now)

    @property
    def kaina_su_pvm(self):
        return round(self.kaina * 1.21)
```
**Paaiškinimas:**
* @property dekoratorius leidžia apskaičiuoti lauką kaina_su_pvm kiekvieną kartą, kai jis yra naudojamas.

***

# db_app04_visi_CRUD_veiksmai.py: Pilnas CRUD funkcionalumas
Pridėtas naujų projektų pridėjimas, redagavimas ir šalinimas.

#Projekto pridėjimas:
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
# Projekto šalinimas:
```
@app.route("/trinti-projekta/<int:project_id>", methods=["POST"])
def delete_project(project_id):
    one_project_row = Projektas.query.get(project_id)
    if one_project_row:
        db.session.delete(one_project_row)
        db.session.commit()
    return redirect(url_for("home"))
```
**Paaiškinimas:**
* db.session.add() – prideda naują įrašą į duomenų bazę.
* db.session.delete() – ištrina konkretų įrašą pagal ID.
* db.session.commit() – išsaugo pakeitimus duomenų bazėje.

# db_app5_su_css.py: Grafinio dizaino pridėjimas su CSS
Paskutinė aplikacijos versija papildyta HTML šablonais ir CSS stiliumi (index_css.html).
```
@app.route("/")
def home():
    all_rows = Projektas.query.all()
    return render_template("index_css.html", projektas_rows=all_rows)
```
**Paaiškinimas:**
* index_css.html – HTML šablonas su papildomais stiliaus elementais.
* Leidžia vizualiai gražiau atvaizduoti projektų sąrašą.

***

# 3. Išvados

* SQLAlchemy leidžia lengvai valdyti duomenų bazę Flask aplikacijose.
* CRUD funkcijos suteikia galimybę pridėti, peržiūrėti, redaguoti ir šalinti įrašus.
* Galima pridėti papildomus funkcionalumus, pvz., paiešką ar apskaičiuojamus laukus.