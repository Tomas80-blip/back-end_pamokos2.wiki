# SQL Santykiai: One-to-Many ir Many-to-Many
# Įvadas
Duomenų bazėse dažnai pasitaiko atvejai, kai reikia susieti duomenis naudojant ryšius tarp lentelių. SQLAlchemy leidžia patogiai valdyti tokius ryšius Python programose. Šiame dokumente apžvelgsime vienas-daugeliui (one-to-many) ir daug-daugeliui (many-to-many) ryšių kūrimą ir naudojimą.

***

# One-to-Many ryšys
Vienas-daugeliui (One-to-Many) ryšys reiškia, kad viena lentelės eilutė gali turėti kelias susijusias eilutes kitoje lentelėje. Pavyzdžiui, viena komanda (Team) gali turėti daug programuotojų (Coder).

Lentelių kūrimas

<pre><code>
from sqlalchemy import Column, create_engine, Integer, String, ForeignKey
from sqlalchemy.orm import declarative_base, relationship

engine = create_engine("sqlite:///one_to_many.db")
Base = declarative_base()

class Coder(Base):
    __tablename__ = "coder"
    id = Column(Integer, primary_key=True)
    first_name = Column(String(20))
    last_name = Column(String(20))
    age = Column(Integer)
    xp_years = Column(Integer)
    team_id = Column(Integer, ForeignKey("team.id"))
    team = relationship("Team", back_populates="coders")

class Team(Base):
    __tablename__ = "team"
    id = Column(Integer, primary_key=True)
    name = Column(String)
    description = Column(String)
    coders = relationship("Coder", back_populates="team")

Base.metadata.create_all(engine)
</code></pre>
