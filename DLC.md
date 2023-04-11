# Analyseren
Omdat het project een verbetering is van de vorige sprint heb ik niet veel geanalyseerd. 
# Ontwerpen

## Basis design
Ik heb er voor gekozen om verder te werken met mijn basis ontwerp van de vorige sprint.

img
## Form
Voor de form heb ik mij gehouden aan de styleguide. Er zit nu alleen een extra section bij die de gebruiker kan helpen met het identificeren van de plant
img

## cards
Ik heb er wel voor gekozen om mijn cards opnieuw te ontwerpen omdat de tekst er niet mooi uit zag na een bepaalde lengte. om dit op te lossen heb ik gekozen voor een verticaal kaarje waar in de tekst meer ruimte heeft en de foto kleiner is.
img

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
code snippet

In de server.get("/") haal ik de data uit de api op door dit te fetchen. als dit goed gegaan is kann ik die gegevens in een object meesturen naar de homepage view door dit mee te geven aan de render function.



