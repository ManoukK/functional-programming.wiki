Eerst heb ik het geprobeerd met mijn eigen naam: 
```
// Eerst de code los opgeschreven
//let mijnNaam = ("Manouk-Kappe"); 
//let mijnNaamLos = mijnNaam.split('-');
//let mijnNaamAanElkaar = mijnNaamLos.join(' ');

//console.log(mijnNaamAanElkaar); 

// Geprobeerd de code in 1 keer te schrijven
let mijnNaam = ("Manouk-Kappe")
    .split('-')
    .join(' ');

console.log(mijnNaam);
```
<br>
Toen kwam ik erachter dat mijn code nog korter kon. 

```
let mijnNaam = ("Manouk-Kappe")
  .replace('-', ' ');

console.log(mijnNaam);
```
<br>
Toen heb ik data gebruikt uit de survey. 

##### Note: dat soort data (lange data) laat je in met hoge "quotes" >`

```
let viezeString = ` (hier stond de hele lijst in maar die laat ik er nu even uit omdat het heel lang is) `

// Ik heb gesplitst op de enter omdat er ook beroepen waren met meerdere woorden zoals lerares aan de hva.
let stringOpsplitten = viezeString.split('\n');

console.log(stringOpsplitten);
```
<br>
Ik heb nu dit. het lukte me niet om eerst te splitten en daarna te replace en ik had het probleem dat hij elke keer de eerste character wel veranderd maar de rest daarna niet. Ook wil ik deze code korter schrijven want het is nu wel heel lang.

```
let viezeString = ` (hier stond de hele lijst in maar die laat ik er nu even uit omdat het heel lang is) `

let schoneString = viezeString
  .replace('-', 'niet ingevuld')
  .replace('nvt', 'niet ingevuld')
  .replace('', 'niet ingevuld')
  .replace(' ', 'niet ingevuld')
  .replace('/', 'niet ingevuld')
  .replace('N.v.t', 'niet ingevuld')
  .split('\n');

console.log(schoneString);
```

##### probleem opgelost 'eerste character wel veranderen, de rest niet'
Door de characters tussen / te zetten die je wilt veranderen en door daar een g achter te zetten verander je het globally. Met gi verander je het globally en is het niet hoofdletter gevoelig.
Door alles te veranderen doe je: 

```
.replace(/-/g, 'niet ingevuld')
```