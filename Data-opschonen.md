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