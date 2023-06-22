# Analyseren
## User story
[Als buurtbewoner wil ik een stekje kunnen toevoegen met behulp van een formulier #9](https://github.com/fdnd-agency/buurtcampus-oost/issues/9)

## Data rendering
Ik ben eerst begonnen door te kijken naar de api voor de buurtcamous oost"

![image](https://github.com/NBadeloe/server-side-rendering-server-side-website/assets/48018083/11b2daba-dc99-4188-bfed-bbb4b3c8a66d)

op basis van deze info kon ik verder met het  indelen van de logica en welke technieken ik hiervoor nodig heb:

-homepage(ejs bestand om de gerenderde data te tonen, express voor de route verwerking, de REST Api om de data uit te halen)

-javascript bestand om data op te halen(het maken van routes, het aanspreken van de api, info ophalen/opslaan/versturen van api en het hosten van een port.)

## form
Voor de userstory moet ik een form maken waarmee de gebruiker een plantje kan plaatsen in de api. heb als eerst een control flow gemaakt om de structuur voor mijzelf helder te maken:
![](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/71609910-68fe-44a0-b061-b24f9129e805)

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
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/69d66d9f-c7e5-4f99-b0b1-3f9253d89f7a)
 voor de homepage rout(index.ejs) moet ik eerst de express server aanroepen om een route te maken die naar index.ejs gaat. daarnaast moet ik in de server.get ook de gegevens van de api ophalen met een fetch en dit meestruren naar de homepage zodat ik met behulp van ejs de data kan renderen voor het plantenoverzicht. Het tonen van de data doe ik door een de data in een foreach loop te runnen.

## nieuw stekje get
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/691d017d-bd65-4fad-872f-8dba0c9893b4)
Om er voor te zorgen dat je naar de form kan gaan moet een server.get functie maken die de form koppelt aan de /nieuw-stekje. hier in geef ik aan om de form.ejs bestand te gebruiken als file voor de route.

## nieuw stekje post
![image](https://github.com/NBadeloe/the-web-is-for-everyone-interactive-functionality/assets/48018083/906dc4fb-2362-475f-9e7f-07bcbfad21a0)
Het posten van de data naar de api zijn er . stappen:
-het ophalen van de form data
- connectie maken met de api
-versturen naar de api

Om te beginnen heb ik in de form tag als action de index.js bestand aangeroepen. als de gebruiker klikt op versturen word de submit knop getriggerd waardoor de data in een request gestopt word. om die data op te halen heb in binnen in de server.post een request.body aangeropen en dit in een variable gezet zodat dit als een pakketje meestuurd kan worden naar de postJson functie. In de post json functie word de data mee gegeven in een soort van template samen met de type(in mijn geval een post action.). Als de connectie klopt dan word de data verstuurd en komt het in de api te staan, zo niet dan krijg je een error message in de console.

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





