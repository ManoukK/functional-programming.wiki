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

Toen kwam ik erachter dat mijn code nog korter kon. 
```
let mijnNaam = ("Manouk-Kappe")
  .replace('-', ' ');

console.log(mijnNaam);
```