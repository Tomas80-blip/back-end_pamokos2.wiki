# Flask projekto diegimas i Render

***
# Žingsnis 1 – Flask projekto paruošimas

# 1.1 Sukurk projekto aplanką ir failus
```
mkdir mano_flask_projektas
cd mano_flask_projektas
python -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
pip install Flask gunicorn
```
Sukurk failą `app.py` su turiniu:
```
from flask import Flask, render_template
app = Flask(name)
@app.route('/')
def home():
return render_template('index.html')
if name == 'main':
app.run()
```
Sukurk aplanką `templates/` ir failą `index.html`:
```
<!DOCTYPE html>
<html>
<head><title>Flask veikia</title></head>
<body>
    <h1>Sveiki! Flask aplikacija veikia!</h1>
</body>
</html>
```

***
# Žingsnis 2 – Paruošk diegimui reikalingus failus
# 2.1 `requirements.txt`
```
pip freeze > requirements.txt
```
# 2.2 `Procfile` (be plėtinio)
```
web: gunicorn app:app
```
# 2.3 `runtime.txt`
```
python-3.11.6
```

***

# Žingsnis 3 – Git ir GitHub
```
git init
git add .
git commit -m "Pradinis Flask projektas"
git remote add origin https://github.com/tavovartotojas/projektas.git
git push -u origin master
```
`.gitignore:`
```
env/
__pycache__/
*.pyc
*.sqlite3
```

***

# Žingsnis 4 – Projekto diegimas į Render

1. Nueik į https://render.com/ ir prisijunk per GitHub.

2. Spausk "New +" > "Web Service"

3. Pasirink savo GitHub repozitoriją

4. Nustatyk:
```

Parametras                         Reikšmė
                                  
Build Command                      pip install -r requirements.txt
Start Command                      gunicorn app:app
Environment                        Python
Branch                             master/main
```
5. Spausk "Create Web Service".

***

# Žingsnis 5 – Rezultatas
Po kelių minučių Render sukurs veikiantį URL, pvz.:
```
https://mano-flask-projektas.onrender.com
```
Tavo Flask aplikacija veikia!


***

# Papildoma: slapti kintamieji naudojant .env
1. Įidiek:
```
pip install python-dotenv
```
2. Sukurk `.env`:
```
SECRET_KEY=labai_slapta
```
3. `app.py:`
```
from dotenv import load_dotenv
import os

load_dotenv()
app.secret_key = os.getenv("SECRET_KEY")
```
4. Render platformoje pridėk `Environment > Add Environment Variable: SECRET_KEY`.

***
# Santrauka failų
```

Failas                                  Paskirtis
                                       
app.py                                  Flask serverio paleidimas
templates/                              HTML šablonai
requirements.txt                        Reikalingi Python paketai
Procfile                                Startavimo instrukcija Render
runtime.txt                             Python versijos nurodymas
.env                                    Slaptų reikšmių saugojimas

```

***








