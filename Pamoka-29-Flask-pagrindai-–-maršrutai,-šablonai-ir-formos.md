# Flask pagrindai – maršrutai, šablonai ir formos
# 1. Įvadas į Flask
Flask yra lengvas Python žiniatinklio programavimo karkasas, kuris leidžia greitai kurti internetines aplikacijas.

# Pagrindinės Flask savybės:
* Paprastas ir lengvai išmokstamas
* Minimalistinė struktūra
* Palaiko Jinja2 šablonų sistemą
* Integracija su HTML formomis

***

2. Flask aplikacijų kodas
# f01_hello_world.py
Šiame faile sukuriama paprasčiausia Flask aplikacija su keliais maršrutais.

<pre><code>
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello World from my first Flask webApp!!!\nHOMEPAGE"

@app.route("/news")
def news():
    return "Čia pagrindinis naujienų puslapis"

@app.route("/news/<int:item>")
def news_item(item):
    return f"Čia naujiena NR {item}"

@app.route("/<text>")
def any_route(text):
    return f"Jūs surinkote maršrutą {text} Jokio resurso čia nėra"

if __name__ == "__main__":
    app.run()
</code></pre>

**Paaiškinimas:**
* @app.route("/") – nustato pagrindinį maršrutą (homepage).
* @app.route("/news") – apibrėžia naujienų puslapį.
* @app.route("/news/<int:item>") – leidžia per URL perduoti naujienos numerį.
* @app.route("/<text>") – leidžia įvesti bet kokį tekstą ir grąžinti jį atgal.

# f02_html.py
Šis failas demonstruoja, kaip Flask gali grąžinti HTML turinį tiesiogiai iš Python funkcijų.

<pre><code>
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return
    <h1>Homepage</h1>
    <p>Hello World!!!</p>
    <p><a href='/verslas'>pereiti į verslo skyrių</a></p>
</code></pre>

**Paaiškinimas:**
* render_template("index.html") – nurodo naudoti HTML šabloną.
* names_for_template – perduoda Python sąrašą į HTML šabloną.