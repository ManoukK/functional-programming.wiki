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

## Opnieuw begonnen met een andere lijst
Ik had een lijst met prijzen die ik op mijn favoriete lijstje had gezet. Ik wilde weten hoe duur het was als ik alles wilde kopen en toen dacht ik "Hey! Dat zijn we nu aan het leren" Dus heb ik voor deze lijst data gekozen. 

Eerst had ik de lijst gesplit door .split te gebruiken. Toen wilde ik alle komma's veranderen naar punten omdat ik dacht dat ik dan numbers kreeg in plaats van strings(dit moest voor .split gebeuren, waarom weet ik nog niet). Toen ik in de console typeof deed kreeg ik alsnog string terug als resultaat. Via .map heb ik van alle strings een number gemaakt. 

```
var lijst = `1,65
2,25
1,35
1,95
1,49
1,65
2,99
1,95
1,95
1,35
2,75
1,45
1,85
2,95
2,49
2,49
2,95`

//vervangt de komma's naar punten 
.replace(/,/g, '.')

//het is nu nog 1 lange string en nu zeg ik dat bij elke enter het moet splitten in meerdere strings
.split('\n')

//de items in de array waren eerst strings maar ik wil het in nummers
//note: als het goed is kan dit ook met parseInt
.map(Number)

//de waardes in een array zijn nu nog strings
console.log(typeof lijst[0])
```

Vervolgens wilde ik alle nummers bij elkaar optellen. Ik probeerde dit: zie voorbeeld hier onder. Alleen dat was niet wat ik wilde. 

```
//https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Array/map

const lijstOpgeteld = lijst.map(x => x + x);
```
Dit werkte niet dus probeerde ik zelf een function te schrijven. Die zag er zo uit: zie voorbeeld hieronder. Wat ik wilde doen was dat als de array meer dan 0 items bevatte, dat het zou lopen door array item 0 op zou tellen bij array item 1. Dit werkte ook niet dus ben ik naar Laurens gegaan. 

```
lijst[0] = item1;
lijst[1] = item2;
var newLijst = lijst;

lijst.map({
  if (newLijst.length > 0) {
    let antwoord = item1 + item2;
    console.log(antwoord);
    return antwoord;
  } 
  else if () {
  console.log(newLijst);
  return newLijst;
  }
})
```