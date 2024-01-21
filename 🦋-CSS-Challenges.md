Ik besloten om vanaf sprint 4 mijn aantekeningen van de CSS challenges in de wiki te documenteren.



# Challenge #5 | Lettertypes en andere typografie

3 manieren om fonts te importeren:

Web safe fonts
Font services
@font-face

Sommige fonts staan op alle computers, bijvoorbeeld 'Verdana', `Georgia`. 

Fallback font: fonts die dienen als backup; `Arial`, `sans-serif`. 

**Welke fonts is handig om te importeren?**: 
* Bold & de regular en daarvan ook de italic varianten zijn standaard.
* Regular font weight: 400
* Bold font weight: 700
* Handig om de font-family in de body te plaatsen.

Inspecteren --> Network --> Fonts: om een font van een bestaande website over te nemen

Beste font-bestand is een woff(2) bestand.

Font-squirrel: websfont generator woff/woff2 bestand te genereren naar een ttf bestand.  


# Challenge #6 | States van links en buttons

* Href = "pdf": moet eindigen op .pdf
* Href = "mailto": moet eindigen op .mailto

Verwijderd standaard styling. 
Appearance: none; 

button: focus-visible {...} --> alleen met tab focus. 

Dit hoort bij elkaar:

<label>
   email
    <input>
</label>

Caret kan je ook stylen!

input: valid --> input: invalid. 

form: valid button: button styling voor wanneer de form valid is. 


