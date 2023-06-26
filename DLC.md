# Analyseren
## User story
[Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier #9](https://github.com/fdnd-agency/buurtcampus-oost/issues/9)

## Data rendering
Ik ben eerst begonnen door te kijken naar de api voor de buurtcamous oost"
```json
{
  "stekjes": [
    {
      "aanmelddatum": "2023-02-07",
      "createdAt": "2023-03-28T13:56:59.763211+00:00",
      "giftig": "Licht giftig en irriterend voor huisdieren.",
      "id": "clfsbnshz7irm0aw67ey5uf0b",
      "landvanherkomst": "Indonesië",
      "naam": "Aglaonema 'Pink Princess'",
      "publishedAt": "2023-03-28T13:57:00.140837+00:00",
      "slug": "aglaonema-pink-princess",
      "updatedAt": "2023-03-28T13:56:59.763211+00:00",
      "verpotten": "Een keer in de 2-3 jaar, in de lente.",
      "voeding": "Van maart tot oktober één keer per maand.",
      "fotos": [
        {
          "height": 385,
          "width": 289,
          "original": "https://media.graphassets.com/RUd1CEa5R4iYNwVSajOX",
          "small": "https://media.graphassets.com/resize=fit:clip,width:500/RUd1CEa5R4iYNwVSajOX",
          "originalAsWebP": "https://media.graphassets.com/output=format:webp/RUd1CEa5R4iYNwVSajOX",
          "smallAsWebP": "https://media.graphassets.com/resize=fit:clip,width:500/output=format:webp/RUd1CEa5R4iYNwVSajOX"
        }
      ]
    },
```

op basis van deze info kon ik verder met het  indelen van de logica en welke technieken ik hiervoor nodig heb:

-homepage(ejs bestand om de gerenderde data te tonen, express voor de route verwerking, de REST Api om de data uit te halen)

-javascript bestand om data op te halen(het maken van routes, het aanspreken van de api, info ophalen/opslaan/versturen van api en het hosten van een port.)

## form
Voor de userstory moet ik een form maken waarmee de gebruiker een plantje kan plaatsen in de api. heb als eerst een control flow gemaakt om de structuur voor mijzelf helder te maken:
![WhatsApp Image 2023-06-26 at 11 56 45 AM](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/321ff563-c54d-4e2d-9901-d7903151b200)


de structuur is nu helder en op basis van de data die in de api staat heb ik de volgende input velden er uit kunnen halen:

-plant naam

-land van herkomst

-giftig

-verpotten

-verzorging

# Ontwerpen

## Basis design
Ik heb er voor gekozen om verder te werken met mijn basis ontwerp van de vorige sprint. Het enigste wat nieuw is wordt de form om een plantje toe te voegen.
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/43ac63d6-8871-4acf-b727-b8d59052c035)
Voor de stijling heb ik de huisstijl van plantswap aangehouden:
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/fcf68854-4920-45ec-8fa7-2d9d94e1afab)

## cards
Ik heb er wel voor gekozen om mijn cards opnieuw te ontwerpen omdat de tekst er niet mooi uit zag na een bepaalde lengte. om dit op te lossen heb ik gekozen voor een verticaal kaarje waar in de tekst meer ruimte heeft en de foto kleiner is.
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/cc7f4013-44bc-4983-bdfd-e6fff867ce5d)

# Bouwen

## opzet project
Ik start mijn webapplicatie door in de terminal deze lines te runnen:

* nmp init
* npm i ejs
* npm i express
* npm i nodemon
* npm i node-fetch

als alles geinstalleerd is dan voeg ik een .gitignore  bestand toe met inhoud:
* node modules

## routes
Er zijn 3 verschillende routes 
* homepage(get)
* nieuw stekje(get)
* nieuw stekje(post)

## Homepage get
```javascript
//route voor homepage
server.get("/", function (request, response) {
  // const url = 'https://api.buurtcampus-oost.fdnd.nl/api/v1/'
  // const query = 'stekjes'

  fetch(url + query)
    .then((response) => response.json())
    .then((data) => {
      response.render("index", {
        stekjes: data.stekjes,
      });
    })
    .catch((err) => console.error(err));
});
```
 voor de homepage rout(index.ejs) moet ik eerst de express server aanroepen om een route te maken die naar index.ejs gaat. daarnaast moet ik in de server.get ook de gegevens van de api ophalen met een fetch en dit meestruren naar de homepage zodat ik met behulp van ejs de data kan renderen voor het plantenoverzicht. Het tonen van de data doe ik door een de data in een foreach loop te runnen.

## nieuw stekje get
```javascript
server.get("/nieuw-stekje", (request, response) => {
  response.render("form.ejs");
});
```
Om er voor te zorgen dat je naar de form kan gaan moet een server.get functie maken die de form koppelt aan de /nieuw-stekje. hier in geef ik aan om de form.ejs bestand te gebruiken als file voor de route.

## nieuw stekje post
```javascript
server.post("/nieuw-stekje", (request, response) => {
  // Roep de API aan met de post methode
  const postUrl = url + "stekjes";


  postJson(postUrl, request.body).then((data) => {
    console.log(data);

    if (data.success) {
      response.redirect("/"); 
    } else {
      console.log("oops");
    }
  });
});
```

Het posten van de data naar de api zijn er 3 stappen:

-het ophalen van de form data
-connectie maken met de api
-versturen naar de api

Om te beginnen heb ik in de form tag als action de index.js bestand aangeroepen. als de gebruiker klikt op versturen word de submit knop getriggerd waardoor de data in een request gestopt word. om die data op te halen heb in binnen in de server.post een request.body aangeropen en dit in een variable gezet zodat dit als een pakketje meestuurd kan worden naar de postJson functie. In de post json functie word de data mee gegeven in een soort van template samen met de type(in mijn geval een post action.). Als de connectie klopt dan word de data verstuurd en komt het in de api te staan, zo niet dan krijg je een error message in de console.

## progressive enhancement]

Omdat ik de userstory "[Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier #9](https://github.com/fdnd-agency/buurtcampus-oost/issues/9)" heb gekozen moest ik een op de form progressive enhancement toepassen.Ik dat op de volgende manier toegepast.
1. html
```html
<form method="post" action="/nieuw-stekje" class="form-code">

<label>Plant naam:<br/></label>
 <input name="naam" id="naam" required autocomplete="send naam" type="text">
  
 <label>Gifig:<br/></label>
 <input name="giftig" id="giftig"  required autocomplete="send giftig" type="text">
   
 <label>Land van herkomst:<br/></label>
 <input name="landvanherkomst" id="landvanherkomst" autocomplete="send landvanherkomst" type="text">
   
 <label>Verpotten:<br/></label>
 <input name="verpotten" id="verpotten" autocomplete="send verpotten" type="text">
   
 <label>Voeding:<br/></label>
 <input name="voeding" id="voeding" autocomplete="send voeding" type="text">
   
   
  <p class="form-box"><button class="form-button"type="submit">Plaats stekje
  </button></p>
</form>
```
2. css
```css
 .form-code {
    background-color: #D6D6E1;
    display: flex;
    flex-direction: column;
    text-align: center;
    width: 40%;
    height: 30em;
    margin: auto;
    margin-top: 10em;
    padding: 5em;
    border-radius: 5px;
  }

  label{
    text-align: left;
    margin-left: 7em ;
  }
   input,
   textarea {
    width: 60%;
    flex-direction: row;
    text-align: center;
    align-self: center;
    padding: 10px 10px;
    margin: 1em 0;
    box-sizing: border-box;
    border: 1px solid  #333467;
    border-radius: 5px;
    resize: none;
  }
 
 
  .form-code input:focus-visible {
      outline: 2px solid #333467;
      border-radius: 3px;
  }
 
  .form-code textarea:focus-visible {
    outline: 2px solid #333467;
    border-radius: 3px;
  }
 
   .form-button {
      background-color: #333467;
      border: none;
      color: white;
      padding: 16px 32px;
      text-decoration: none;
      border-radius: 5px;
      cursor: pointer;
    }
 
    .form-box {
      align-self: center;
      text-align: center;
      font-family: arial;
      color: #515183;
    }
```
3. javascript en fetchen
```javascript
// Handel het versturen van het formulier af
server.post("/nieuw-stekje", (request, response) => {
  // Roep de API aan met de post methode
  const postUrl = url + "stekjes";


  postJson(postUrl, request.body).then((data) => {
    console.log(data);

    if (data.success) {
      response.redirect("/"); 
    } else {
      console.log("oops");
    }
  });



});

async function postJson(postUrl, body) {
      return await fetch(postUrl, {
        method: 'post',
        body: JSON.stringify(body),
        headers: { 'Content-Type': 'application/json' },
      })
        .then((response) => response.json())
        .catch((error) => error)
    }
```
bron:[progressive enhancement form](https://www.bram.us/2022/04/22/progressive-enhancement-and-html-forms-use-formdata/)


##  Code

-[index.js](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/blob/main/index.js)

-[index.ejs](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/blob/main/views/index.ejs)

-[form.ejs](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/blob/main/views/form.ejs)

# Intergreren

## Vercel
Om je project live te zetten op vercel moet je project in een api map zijn, dit omdat vercel alleen de bestanden pakt in de api folder. na dit uitgeprobeerd te hebben lukde het mij nogsteeds niet om het te deployen. daarnaast heb ik ook de node versie geupdrade naar v16 wat ook voor conflicten zorgde ivm de engine die toegvoeg moest worden in de package.json zodat vercel weet op wat voor versie jouw app draait. ik heel veel geprobeerd net als node/packages updaten en gespeeld met de structuur van de mappen(ivm de api folder voor vercel) waardoor alles rommelig is geworden.
![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/de35b1da-5e9e-4678-b6bf-a7520e8671a3)

### fix voor vercel
Ik heb samen met een docent gekeken en er waren een aantal punten waardoor mijn code lokaal ook niet meer werkt:

-node versie is v16 maar de engine wilt tussen de 14 en 15

-[type module wordt niet meer support in node v16. dit moet uit de package.json gehaald worden](https://weekendprojects.dev/posts/fixing-syntaxerror-unexpected-token-export/)

-import wordt niet gesupport

-[node fetch was v3 maar moet v2 zijn ](https://stackoverflow.com/questions/70820079/error-err-require-esm-require-of-es-module-not-supported)

-[bij node v16 moet je de path ophalen uit een npm package](https://flaviocopes.com/fix-dirname-not-defined-es-module-scope/)

-export  is undefined

Ik heb mijn nmp package daarom verwijderd en opnieuw geinstaleers na dat ik in de package.json de goede versions heb gezet. Voor de export error heb ik er voor gekozen om de functie in de server.post te zetten ipv het te exporteren uit de fetchWrapper.js.

## cyclic
Omdat cyclic voornamelijk gemaakt is voor javascript gebaseerde applicaties. Daarom ging het deployen in een keer goed.Een nadeel van cyclic is dat je maar 1 project gratis kan hosten

# Testen
## lighthouse
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/5cebb662-67dd-4e37-8756-5fc73f5ed13d)





