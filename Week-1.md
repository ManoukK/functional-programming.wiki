## dag 00/11/19
#### Wat heb ik vandaag gedaan?

#### Wat ging er goed?

#### Wat ging er minder goed?


## Maandag 04/11/19
#### Wat heb ik vandaag gedaan?
- Vandaag zijn we begonnen met een nieuwe opdracht en heb ik nagedacht over mijn concept. Mijn concept tot nu toe is: een wereld kaart met lijnen uit de landen die in de collectie staan. Hoe dikker hoe meer objecten. Alle lijnen stromen naar Nederland, waar ze nu staan. Zo kan je snel zien in welke landen het museum het meest geïnteresseerd was/is. 
- Ik heb het artikel gelezen over leesbare code schrijven: https://www.freecodecamp.org/news/the-junior-developers-guide-to-writing-super-clean-and-readable-code-cd2568e08aae/
- Laurens heeft voor de klas uitgelegd wat functional programming is. Ik denk dat ik het wel begrijp maar zou het nog wel lastig vinden het zelf te schrijven. 

#### Exacte data die ik ga gebruiken
- ik moet een query schrijven die alle landen ophaalt waar de objecten vandaan komen en die verteld hoeveel objecten er onder dat land vallen. 


#### Wat ging er goed?
- Concept bedenken ging in het begin even moeilijk maar ik vind dat ik wel nu een heel leuk idee heb om uit te werken. 

#### Wat ging er minder goed?
- Ik denk dat functional programming lastig gaat worden voor mij (überhaupt programmeren :P ) maar hoe en wat Laurens deed begreep ik wel en ik begreep ook waarom hij het deed. 

## Dinsdag 05/11/19
#### Wat heb ik vandaag gedaan?
- Ik heb gespeeld met data opschonen. 
- Ik heb mijn concept gepitcht  en bijgewerkt. 
- We hebben veel klassikale uitleg gekregen over het opschonen van data, higher order functions en over functional programming. Daarbij konden we voor meer uitleg een aantal filmpjes kijken dus dat wil ik deze dagen ook nog even doen. 

#### Wat ging er goed?
- Het concept pitchen ging goed. Ik kreeg wat feedback op de interactie. Want ik wilde eerst dat als je op een land klikt dat je dan een top X te zien krijgt van de topstukken uit dat land maar Cindy vertelde dat juist die topstukken vaak al in het museum staan en dat het dus interessanter is om de ondergewaardeerde stukken te tonen. En daar was ik het wel mee eens dus dat neem ik mee. 
- Data opschonen ging goed. Ik wil alleen nog dat het me lukt om data op te schonen via een function i.p.v losse methods zoals .remove 

#### Wat ging er minder goed?
- Ik kwam bij de stand-up erachter dat het de bedoeling was dat ik een function zou schrijven om mijn data op te schonen dus dat moet/ga ik morgen doen.

## woensdag 06/11/19
#### Wat heb ik vandaag gedaan?
- Ik heb de query die ik nodig heb voor mijn concept. Dankzij Ivo!

```
# let op: geeft aantal van unieke combinaties van ?landLabel
SELECT ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:spatial ?plaats .

 # geef het label van het land waar de plaats ligt
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
  
} GROUP BY ?landLabel
ORDER BY DESC(?choCount)
```
- Ik heb mijn wiki van gister en vandaag ingevuld. 

#### Wat ging er goed?

#### Wat ging er minder goed?